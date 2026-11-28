# Defensa en Profundidad contra XSS (Encoding y CSP)

Para mitigar definitivamente el riesgo de Cross-Site Scripting (XSS), un arquitecto de seguridad no debe depender de una sola solución. El enfoque correcto es la **Defensa en Profundidad (Defense in Depth)**, combinando la prevención a nivel de código con una capa de contención a nivel de infraestructura/navegador.

Aquí te explico cómo funcionan estas dos capas:

## 1. Output Encoding (Codificación de Salida)
Esta es la defensa principal y debe implementarse a nivel de código (backend o frontend). Consiste en convertir los caracteres especiales que tienen un significado en HTML (como `<`, `>`, `"`, `'`, `&`) en sus correspondientes entidades HTML seguras (ej. `<` se convierte en `&lt;` y `>` en `&gt;`).

**¿Cómo funciona?**
Si un atacante inyecta `<script>alert(1)</script>`, el motor de plantillas o el framework (como React, Angular o Django) aplica la codificación antes de enviar el HTML al navegador. El navegador recibe `&lt;script&gt;alert(1)&lt;/script&gt;` y lo renderiza como **texto plano visible** para el usuario, en lugar de interpretarlo como código ejecutable. Es fundamental que la codificación sea **contextual**: no es lo mismo codificar para el cuerpo del HTML (HTML Entity), para un atributo (Attribute Encoding) o para un bloque de JavaScript (JS Encoding).

## 2. Content Security Policy (CSP)
CSP es una cabecera HTTP (`Content-Security-Policy`) que actúa como un "cinturón de seguridad" a nivel del navegador. Le indica explícitamente al navegador de dónde tiene permitido cargar y ejecutar recursos (scripts, imágenes, estilos, etc.).

**¿Cómo funciona?**
En lugar de confiar en que el código no tiene fallas, el servidor configura una política estricta. Por ejemplo, una directiva como:
`Content-Security-Policy: default-src 'self'; script-src 'self' https://apis.google.com`

Esto le dice al navegador: *"Solo ejecutá scripts que provengan de mi propio dominio o de Google"*. Si un atacante logra inyectar un payload (ya sea reflejado, almacenado o DOM XSS) que intenta cargar un script desde `http://hacker.com/malware.js`, el navegador **bloqueará la ejecución** automáticamente, aunque el HTML haya sido inyectado.

## ¿Por qué se complementan?
*   **El Encoding** previene que el ataque ocurra en primera instancia (el código malicioso nunca se renderiza).
*   **El CSP** actúa como una red de contención si el Encoding falla (por un error humano, un bug en una librería de terceros o un bypass de ofuscación). 

La combinación de ambas técnicas garantiza que, incluso si una capa falla, la otra impedirá que el atacante logre ejecutar código malicioso en el navegador de la víctima.