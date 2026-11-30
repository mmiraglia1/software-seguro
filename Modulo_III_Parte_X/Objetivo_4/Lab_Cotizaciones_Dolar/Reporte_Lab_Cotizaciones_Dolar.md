# Laboratorio "Cotizaciones Dólar" (Ataque SSRF)

## Contexto del Desafío
El laboratorio nos presenta una aplicación web desarrollada por un amigo que, según él, implementó "programación segura". La app muestra cotizaciones del dólar consultando APIs externas. Además, nos revela un dato clave: existe un servicio interno en la ruta `/config/security` que solo es accesible desde `localhost` (para "mayor seguridad") y que escucha en un puerto desconocido dentro del rango 4000 al 6000. Nuestro objetivo es llegar a esa configuración sin tener acceso directo al servidor.

## 1. Análisis Inicial y Detección del Vector
Al inspeccionar el código fuente de la página, vemos que las cotizaciones se cargan mediante peticiones JavaScript al endpoint `/check-stock` enviando un JSON con una URL:

```json
{"url": "https://dolarapi.com/v1/dolares/oficial"}
```

El backend toma esa URL y la consulta del lado del servidor. Esta es la firma clásica de una vulnerabilidad **SSRF (Server-Side Request Forgery)**. Si el servidor no valida adecuadamente la URL, podemos forzarlo a realizar peticiones hacia su propia red interna (en este caso, hacia el `localhost`).

## 2. Primeras Pruebas y Descubrimiento de la Lista Negra (Blacklist)
Intentamos apuntar directamente al servicio interno:
```json
{"url": "http://localhost:4000/config/security"}
```
La aplicación respondió con un error controlado: `{"error": "El dominio localhost no está permitido"}`.

Al probar con otros puertos, el error era idéntico. Esto confirma que existe un filtro (WAF o validación en el backend) que busca la palabra "localhost" y bloquea la petición antes de intentar conectarse.

## 3. Evasión del Filtro (Bypass)
El filtro implementado es una **lista negra basada en texto**. Sabemos que en redes existen múltiples formas de representar la dirección IP de loopback (127.0.0.1). Probamos evadir el filtro con variaciones semánticas:

*   `http://127.0.0.1:5000/config/security` -> **Bloqueado** ("No se permiten IPs directas").
*   `http://127.1:5000/config/security` (formato abreviado) -> **Permitido** (El servidor intenta conectarse).
*   `http://2130706433:5000/config/security` (formato decimal) -> **Permitido**.
*   `http://0x7f000001:5000/config/security` (formato hexadecimal) -> **Permitido**.
*   `http://[::1]:5000/config/security` (IPv6) -> **Permitido**.

El filtro es ineficaz porque el backend solo bloquea la cadena exacta "127.0.0.1" o "localhost", pero no comprende que `127.1` es la misma dirección. Para nuestro escaneo, decidimos usar `127.1`.

## 4. Explotación: Escaneo de Puertos (Port Sweeping)
Sabiendo que podemos usar `127.1`, necesitamos encontrar el puerto exacto entre el 4000 y el 6000. Al intentar conectarnos a puertos cerrados, el servidor devuelve un código 503 (Service Unavailable). 

Para automatizar esto, preparamos un ataque de fuerza bruta con **Burp Suite Intruder** sobre el cuerpo JSON de la petición:
*   **Posición del Payload:** En el puerto de la URL: `{"url": "http://127.1:§4000§/config/security"}`
*   **Tipo de ataque:** Sniper.
*   **Payloads:** Números secuenciales del 4000 al 6000.

*(Alternativamente, se puede hacer con un script de JavaScript en la consola, aprovechando que no hay restricciones CORS, agrupando las respuestas por tamaño o código HTTP para filtrar el ruido).*

## 5. Hallazgo de los Servicios Internos
Tras procesar las 2001 peticiones, el escaneo arrojó dos resultados anómalos frente a la respuesta masiva de error 503:

1.  **Puerto 5000:** Devolvió un código `404 Not Found` con tecnología Flask/Werkzeug. Hay un servicio vivo, pero esa no es la ruta.
2.  **Puerto 5001:** Devolvió un código `200 OK` con el siguiente JSON:
```json
{
  "allowed_origins": ["http://localhost:5000"],
  "api_key": "bff48bf153224fbfdb8f6cc898cd7bb1",
  "enable_2fa": false,
  "encryption_method": "AES-256",
  "jwt_algorithm": "HS256",
  "password_min_length": 8,
  "session_timeout": 3600
}
```

¡Bingo! El puerto 5001 albergaba el servicio interno "ultra seguro" y nos estaba entregando su configuración crítica, incluyendo la **API Key**.

**Resultado / Flag:** `bff48bf153224fbfdb8f6cc898cd7bb1`

## 6. Conclusiones y Remediación
Esta vulnerabilidad demuestra por qué la seguridad por oscuridad (ocultar puertos o confiar en que "solo es local") es insuficiente. 

*   **Causa Raíz:** SSRF combinado con una validación de URL defectuosa (basada en Blacklist).
*   **Impacto:** Acceso no autorizado a servicios internos, filtración de credenciales y configuración sensible.
*   **Mitigación:**
    1.  Implementar una **Whitelist** estricta de URLs permitidas (solo los dominios de las APIs de cotización).
    2.  Resolver la IP del dominio antes de hacer la petición y validar que no pertenezca a rangos de red privados (Loopback, 169.254.x.x, 10.x.x.x, 192.168.x.x).
    3.  Nunca confiar únicamente en listas negras de strings; el espacio de representaciones de una IP es demasiado amplio.
    4.  El servicio interno (puerto 5001) debería requerir autenticación (API Key o mTLS) aunque esté escuchando solo en localhost.

## 7. Análisis de Severidad (CVSS v3.0)

Para calificar la criticidad de esta vulnerabilidad, se aplicó el estándar CVSS v3.0, obteniendo un vector de **8.6 (Alta)**.

**Vector CVSS:** `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:N`

### Justificación de las métricas:

*   **AV:N (Attack Vector: Network):** La vulnerabilidad es explotable de forma remota a través de internet mediante peticiones HTTP al endpoint `/check-stock`, sin necesidad de acceso físico o red local.
*   **AC:L (Attack Complexity: Low):** No se requieren condiciones especiales para explotar el fallo. El bypass de la lista negra (usar `127.1` en lugar de `localhost`) es trivial y no requiere un timing específico ni una preparación compleja.
*   **PR:N (Privileges Required: None):** El atacante no necesita estar autenticado en la aplicación para enviar el payload. El endpoint que procesa la URL es de acceso público.
*   **UI:N (User Interaction: None):** El atacante interactúa directamente con el servidor vulnerable; no requiere la participación ni el engaño de un usuario legítimo.
*   **S:C (Scope: Changed):** El impacto trasciende el componente vulnerable original (la aplicación web pública). La explotación rompe el límite de seguridad y permite interactuar con un componente interno (el servicio en el puerto 5001) que debería estar aislado.
*   **C:H (Confidentiality: High):** Se logra el acceso a información altamente sensible que estaba protegida, incluyendo la configuración interna, el algoritmo de encriptación y una API Key crítica.
*   **I:N (Integrity: None):** El vector explotado (un GET a `/config/security`) permite la lectura de datos, pero no se alteró ni modificó ninguna configuración en el servicio interno.
*   **A:N (Availability: None):** La explotación no afecta la disponibilidad del sistema ni de los servicios internos.