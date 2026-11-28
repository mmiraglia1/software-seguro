# El Espejismo del Cifrado en el Cliente (Frontend Encryption)

## ¿Dónde reside el fallo fundamental de diseño?
La afirmación de los arquitectos es una **falsa sensación de seguridad** (Security Theater). El fallo fundamental radica en romper el principio de **"nunca confiar en el cliente"** (Zero Trust). 

Si el navegador (el cliente) es capaz de cifrar el payload antes de enviarlo, significa que el código JavaScript contiene la lógica de cifrado y, lo más importante, **la clave criptográfica**. Como el atacante tiene control total sobre su entorno (el navegador), puede inspeccionar el código, extraer la clave y realizar el proceso inverso. 

El cifrado en tránsito ya está garantizado por HTTPS (TLS). Cifrar los datos "extra" en el frontend solo ofusca el tráfico contra herramientas automatizadas básicas, pero no detiene a un atacante con acceso a Burp Suite, ya que la clave para descifrar está en la mano del propio atacante.

## Pasos tácticos del atacante para evadir la protección

Un atacante experimentado puede evadir este control de dos formas principales:

### Método A: El ataque de ida y vuelta (Reversing)
1. **Análisis del JavaScript:** El atacante inspecciona los archivos `.js` de la aplicación y encuentra la función de cifrado (usualmente usando librerías como CryptoJS) y la clave secreta (hardcodeada o generada localmente).
2. **Interceptación:** Captura la petición en Burp Suite. El payload se ve como un texto incomprensible (ej. `U2FsdGVkX1+...`).
3. **Desencriptación:** Usa la clave extraída (junto con un script en Python o una extensión como *Burp Crypto*) para descifrar el payload fuera del navegador.
4. **Manipulación:** Modifica los valores en texto plano (ej. cambia el monto de la transferencia de 10 a 10.000).
5. **Re-cifrado:** Vuelve a cifrar el payload modificado usando la misma clave y el mismo algoritmo.
6. **Envío:** Envía el nuevo payload cifrado al servidor. El backend lo recibe, lo descifra, ve que el formato criptográfico es válido y procesa la transacción fraudulenta.

### Método B: Bypass de la lógica (Hook/Breakpoints)
En lugar de lidiar con la criptografía, el atacante ataca antes de que se aplique:
1. **Intercepción en el navegador:** El atacante usa las Herramientas de Desarrollador (F12) o la extensión *DOM Invader* de Burp Suite.
2. **Punto de interrupción (Breakpoint):** Coloca un breakpoint en el código JS justo antes de que se ejecute la función de cifrado.
3. **Modificación en memoria:** Cambia el valor de la variable (el monto) directamente en la memoria del navegador.
4. **Ejecución:** Deja que el código continúe. El JavaScript tomará el valor modificado, lo cifrará y lo enviará al servidor.

## Conclusión
El cifrado en el frontend no es un control de seguridad, es una medida de ofuscación. La única forma segura de manejar datos financieros es **validar y recalcular todo del lado del servidor**. El backend debe ignorar los totales enviados por el cliente y verificar los límites lógicos y saldos reales en la base de datos antes de procesar cualquier transacción, sin importar si el payload llegó cifrado o no.