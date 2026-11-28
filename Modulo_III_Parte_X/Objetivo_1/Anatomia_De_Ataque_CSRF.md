# Anatomía de un Ataque CSRF (Cross-Site Request Forgery)

## Flujo exacto de un ataque CSRF exitoso

El objetivo del atacante es lograr que la víctima ejecute una acción no deseada en una aplicación web donde tiene una sesión activa. El flujo ocurre en los siguientes pasos:

1. **Autenticación de la víctima:** La víctima inicia sesión en la aplicación vulnerable (ej. el banco). El servidor le responde con una cookie de sesión (`sessionid`) que el navegador guarda.
2. **Visita al sitio malicioso:** Sin cerrar sesión, la víctima navega a un sitio web controlado por el atacante (ej. a través de un enlace en un correo o un foro).
3. **Petición oculta (Trigger):** El sitio malicioso contiene código oculto (un formulario auto-enviado o una petición `fetch`) que apunta al banco y ejecuta una acción sensible (ej. `POST /transferir-dinero` con los datos del atacante).
4. **El navegador actúa ciegamente:** El navegador de la víctima realiza la petición al banco. Debido a que el destino es el banco, **el navegador adjunta automáticamente la cookie de sesión** válida de la víctima en la cabecera HTTP.
5. **El servidor se confunde:** El servidor del banco recibe la petición, verifica la cookie, ve que es válida, y procesa la transferencia. No distingue que la petición fue originada en un sitio malicioso y no por la propia víctima.

## ¿Por qué ocurre este fallo de seguridad?
El fallo radica en la **confianza excesiva del servidor en las cookies automáticas** y en un descuido del diseño de la aplicación al no validar el origen de la petición. Los navegadores están diseñados para enviar cookies asociadas a un dominio específico cada vez que se hace una petición a ese dominio, sin importar *desde qué sitio* se originó la petición. Si el servidor carece de mecanismos adicionales (como Tokens Anti-CSRF o validación estricta de la cabecera `Origin`), acepta la petición como legítima.

## Mitigación radical con el atributo de cookie `SameSite`
El atributo `SameSite` es una directiva de seguridad que se configura en la cookie y que le dice al navegador si debe o no enviar esa cookie cuando la petición se origina en un sitio cruzado (Cross-Site). Sus dos valores principales detienen los ataques CSRF:

### 1. `SameSite=Strict` (El más seguro)
La cookie **solo** se envía si la petición se origina desde el mismo sitio (mismo dominio). 
*   **Comportamiento:** Si el usuario hace clic en un enlace desde un correo o sitio externo hacia el banco, la cookie no se envía y el usuario aparecerá deslogueado hasta que navegue internamente. Es una mitigación total contra CSRF, pero puede afectar la usabilidad (UX).

### 2. `SameSite=Lax` (El estándar moderno)
La cookie se envía en navegaciones de nivel superior (como hacer clic en un enlace para ir al sitio), pero **no** se envía en peticiones de fondo (AJAX, `fetch`) ni en formularios POST provenientes de otros dominios.
*   **Comportamiento:** Mitiga el CSRF para las acciones peligrosas (que suelen usar `POST`), pero permite que el usuario que hace clic en un enlace desde Google siga manteniendo su sesión activa al llegar a la página.

**Conclusión:** Configurar las cookies de sesión con `SameSite=Lax` o `SameSite=Strict` detiene la gran mayoría de ataques CSRF. Como defensa en profundidad, el servidor siempre debe implementar también tokens Anti-CSRF (sincronizados por sesión) y validar los métodos HTTP (rechazando `GET` para acciones que modifican estado).