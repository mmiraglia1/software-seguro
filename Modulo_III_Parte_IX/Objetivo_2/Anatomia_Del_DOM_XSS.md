# Anatomía del DOM XSS

## ¿Por qué es invisible para los WAF/IPS?

La principal diferencia entre el XSS tradicional (Reflejado o Almacenado) y el DOM-Based XSS radica en **dónde se ejecuta la vulnerabilidad**. En el XSS tradicional, el payload malicioso viaja al servidor (en un parámetro GET, POST o en la base de datos) y el servidor lo devuelve en la respuesta HTML. Un WAF (Web Application Firewall) o IPS puede inspeccionar ese tráfico HTTP y bloquear el payload antes de que llegue o salga del servidor.

Sin embargo, en el **DOM-Based XSS**, el servidor nunca ve el payload. Todo el flujo malicioso ocurre del lado del cliente (en el navegador de la víctima). 

## El rol del fragmento `#` en la URL

La clave de esta invisibilidad está en cómo los navegadores manejan el **Fragmento de URL** (todo lo que va después del símbolo `#`). Por especificación del protocolo HTTP, **el navegador no envía el fragmento al servidor**. 

Si un atacante construye una URL maliciosa como:
`https://ejemplo.com/#<img src=x onerror=alert(1)>`

El navegador realiza la petición HTTP a `https://ejemplo.com/` y **omite todo lo que está después del `#`**. Por lo tanto, el WAF o IPS nunca ve el script malicioso porque este nunca viaja por la red hacia el servidor; se queda puramente en la barra de direcciones del cliente.

## ¿Qué sucede cuando JS procesa `location.hash` de forma insegura?

Aunque el servidor no ve el payload, la página web suele tener código JavaScript que sí lo lee para realizar acciones dinámicas (ej. navegación interna, cargar un artículo, mostrar un mensaje). 

El ataque ocurre cuando el desarrollador toma el valor del fragmento de la URL usando propiedades como `location.hash` o `document.URL` y lo inserta en el DOM (Document Object Model) utilizando funciones peligrosas conocidas como **"sumideros" (sinks)**.

Si el código hace esto:
```javascript
// Código vulnerable en el navegador
document.getElementById('contenido').innerHTML = location.hash.substring(1);
```

El navegador leerá el fragmento (`<img src=x onerror=alert(1)>`), lo interpretará como HTML en lugar de texto plano, y ejecutará el código malicioso al intentar cargar la imagen inexistente.

## Conclusión y Mitigación

Los WAF/IPS fallan contra el DOM XSS porque son ciegos al tráfico post-`#`. Para mitigar esta vulnerabilidad, la defensa no puede depender del firewall perimetral, sino de las prácticas seguras de desarrollo frontend:

*   **Evitar sumideros peligrosos:** Nunca usar `innerHTML`, `document.write` o `eval()` con datos controlados por el usuario.
*   **Usar métodos seguros:** Utilizar `textContent` o `innerText` (que tratan la entrada estrictamente como texto) en lugar de `innerHTML`.
*   **Sanitización en el cliente:** Si es estrictamente necesario renderizar HTML dinámico, usar librerías de sanitización como **DOMPurify**.
*   **Frameworks modernos:** Frameworks como React, Angular o Vue escapan el contenido por defecto, previniendo este tipo de ataques de forma nativa.