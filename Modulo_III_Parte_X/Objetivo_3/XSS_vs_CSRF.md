# XSS vs CSRF: Comparación Técnica Directa

Aunque tanto el Cross-Site Scripting (XSS) como el Cross-Site Request Forgery (CSRF) utilizan el navegador de la víctima como vector de ataque, sus mecánicas operativas son fundamentalmente opuestas. Se podría decir que uno ataca al usuario para afectar el sitio, mientras que el otro ataca el sitio aprovechando la confianza del usuario.

Aquí está la diferencia técnica fundamental:

## 1. Cross-Site Scripting (XSS)
*   **Mecánica:** El atacante logra inyectar y **ejecutar código JavaScript malicioso** dentro del navegador de la víctima, en el contexto del dominio vulnerable.
*   **¿Quién actúa?** El navegador de la víctima ejecuta código controlado por el atacante.
*   **Fallo de seguridad:** Falta de validación y codificación de las entradas del usuario (Output Encoding).
*   **Objetivo:** Robar la sesión (cookies sin HttpOnly), suplantar la identidad de la víctima en tiempo real, capturar teclas (keylogging), o realizar acciones en nombre del usuario.
*   **Confianza explotada:** El usuario confía en el sitio web legítimo, pero el sitio le está entregando código malicioso.

## 2. Cross-Site Request Forgery (CSRF)
*   **Mecánica:** El atacante engaña al navegador de la víctima para que **envíe una petición HTTP legítima** al servidor vulnerable (donde la víctima tiene una sesión activa). El atacante no inyecta ni ejecuta código en el navegador.
*   **¿Quién actúa?** El navegador de la víctima actúa ciegamente, enviando la cookie de sesión automáticamente al servidor.
*   **Fallo de seguridad:** Falta de validación del origen de la petición (ausencia de tokens Anti-CSRF o cabeceras `Origin`/`Referer`).
*   **Objetivo:** Forzar acciones no deseadas que cambian el estado (ej. transferir dinero, cambiar contraseña, realizar una compra). El atacante no puede leer la respuesta del servidor.
*   **Confianza explotada:** El sitio web confía en el navegador del usuario, porque la petición viene con una cookie válida, sin importar de dónde se originó la petición.

## Diferencia Fundamental (El Resumen)
*   En **XSS**, el atacante tiene el control del **código** que se ejecuta en el cliente. Es un problema de **inyección**.
*   En **CSRF**, el atacante no tiene control del código, solo obliga al navegador a **enviar peticiones** a un servidor. Es un problema de **falta de autenticación de origen**.

| Característica | XSS | CSRF |
| :--- | :--- | :--- |
| **Vector** | Inyección de Script | Petición HTTP forjada |
| **Ejecuta código** | Sí (JavaScript) | No |
| **Requiere interacción** | Variable (a veces ninguna) | Sí (clic en enlace/carga de página) |
| **Falla en** | Validación de entrada | Validación de origen / Tokens |
| **Impacto principal** | Robo de sesión / Suplantación | Acciones no autorizadas |

## ¿Cómo interactúan?
Es importante notar que un XSS exitoso puede anular las protecciones de un CSRF. Si un atacante ya ejecutó un XSS, puede usar el JavaScript para leer el Token Anti-CSRF de la página y luego enviar la petición forjada de forma válida, saltando así la defensa del CSRF.