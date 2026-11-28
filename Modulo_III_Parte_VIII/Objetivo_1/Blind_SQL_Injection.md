# El Arte de la Inyección Ciega (Blind SQLi)

## ¿Qué es una Inyección Ciega?
En una Inyección SQL tradicional, el atacante ve el resultado de la consulta o un mensaje de error detallado directamente en la pantalla. En la Inyección Ciega (Blind SQLi), la aplicación esconde esa información; el atacante solo obtiene respuestas genéricas (como un "Cargando..." o una página en blanco). Sin embargo, el atacante aún puede extraer datos formulando preguntas de "Verdadero o Falso" a la base de datos. 

Existen dos técnicas principales para hacer esto:

## 1. Boolean-Based Blind (Basada en booleanos)
Esta técnica se basa en **observar diferencias visuales o de estado** en la respuesta del servidor. El atacante envía una inyección que obliga a la base de datos a evaluar una condición lógica (ej. `AND 1=1` o `AND 1=2`).

- Si la condición es **Verdadera**, la aplicación responde de una manera específica (ej. muestra el producto, devuelve un 200 OK, o tarda un poco más en cargar).
- Si la condición es **Falsa**, la aplicación responde diferente (ej. "Producto no encontrado", devuelve un 404, o muestra una página en blanco).
*Ejemplo:* `id=1' AND (SELECT SUBSTRING(database(),1,1))='a'--`
Si la página carga normalmente, sabemos que la primera letra de la base de datos es 'a'.

## 2. Time-Based Blind (Basada en tiempo)
A veces, la aplicación devuelve exactamente la misma pantalla sin importar si la condición es verdadera o falsa. Aquí entra el Time-Based. En lugar de buscar cambios visuales, el atacante **mide el tiempo de respuesta**.

- El atacante inyecta una función que obliga al servidor a "dormir" (esperar) durante X segundos solo si la condición es verdadera.
- Si la condición es **Verdadera**, el servidor se bloquea 5 segundos antes de responder. Si es **Falsa**, responde inmediatamente.
*Ejemplo:* `id=1' AND IF((SELECT SUBSTRING(database(),1,1))='a', SLEEP(5), 0)--`
Si el navegador tarda 5 segundos en recibir el "Cargando...", sabemos que la letra es 'a'.

## ¿Cómo se extrae un nombre letra por letra?
El atacante (o una herramienta automatizada como SQLmap) realiza un proceso iterativo y sistemático llamado **ataque de fuerza bruta por inferencia**:

1. **Adivinar la longitud:** Primero, se pregunta si la longitud del nombre de la base de datos es igual a 1, 2, 3, etc., hasta dar con el número exacto (`LENGTH(database())=10`).
2. **Adivinar los caracteres:** Una vez conocida la longitud, se aísla cada letra usando la función `SUBSTRING`. 
3. **Búsqueda binaria (ASCII):** En lugar de probar la 'a', 'b', 'c'... el atacante convierte la letra a su valor numérico ASCII y hace preguntas como: *"¿El valor ASCII de la primera letra es mayor a 100?"*. Según la respuesta (booleana o por tiempo), va dividiendo el abecedario a la mitad, encontrando la letra exacta en muy pocos intentos (usualmente 7 u 8 preguntas por letra).

## Conclusión
La pantalla genérica de "Cargando..." no detiene al atacante; solo lo obliga a cambiar de canal de comunicación. Ya no "lee" la respuesta en la pantalla, sino que "escucha" el comportamiento del servidor (si la página cambia levemente o si tarda en responder). La clave de la mitigación no es ocultar los errores, sino el uso estricto de **consultas parametrizadas** (Prepared Statements) para que los datos del usuario nunca se interpreten como código SQL.