# El Arte de la Evasión de Filtros (WAF Bypass)

## ¿Por qué esta defensa es inútil?

Crear un filtro que simplemente busque y elimine las cadenas `<script>` y `</script>` es un enfoque de "lista negra" (Blacklisting). Esta técnica es inútil por varias razones fundamentales:

1. **El ecosistema HTML/JS es inmenso:** Existen decenas de etiquetas HTML y atributos que permiten ejecutar JavaScript sin necesidad de usar la etiqueta `<script>`.
2. **Manejadores de eventos (Event Handlers):** Los navegadores modernos permiten ejecutar código cuando ocurre un evento (como un error de carga de imagen o pasar el mouse por encima).
3. **Bypass del filtro por anidación:** Si el filtro elimina la palabra exacta, un atacante puede anidarla. Por ejemplo, si envía `<scr<script>ipt>`, el filtro elimina la etiqueta interna `<script>`, pero deja el texto resultante `<script>` intacto, logrando la ejecución.

## Payloads de evasión (Sin usar `<script>`)

Aquí tienes tres ejemplos clásicos de cómo un atacante logra ejecutar código sin la etiqueta bloqueada:

### 1. Usando el evento `onerror` en una imagen

El navegador intentará cargar la imagen; al no encontrarla (src=x), dispara el evento `onerror` que ejecuta el código.

    <img src="x" onerror="alert('XSS')">

### 2. Usando el evento `onload` en un SVG

Los gráficos vectoriales (SVG) permiten ejecutar código cuando el elemento termina de cargar.

    <svg onload="alert('XSS')">

### 3. Usando el protocolo `javascript:` en un enlace

Aunque requiere que la víctima haga clic, es un vector sumamente efectivo que no usa etiquetas de script.

    <a href="javascript:alert('XSS')">Hacé clic aquí</a>

## Conclusión

La única forma correcta de mitigar el XSS no es intentar adivinar qué payloads maliciosos puede inventar un atacante (lista negra), sino aplicar una **codificación de salida contextual (Output Encoding)** estricta (lista blanca). Esto asegura que cualquier carácter ingresado por el usuario se renderice como texto plano y nunca se interprete como código HTML o JavaScript ejecutable.