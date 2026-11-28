# La Única Mitigación Definitiva (Prepared Statements)

## ¿Por qué fallan las listas negras y el escape?
- **Listas negras (Blacklists):** Intentan bloquear palabras como `SELECT`, `UNION` o `OR`. Son ineficaces porque el lenguaje SQL es inmenso; el atacante puede usar codificaciones alternativas (URL encoding, hex), cambiar mayúsculas/minúsculas, usar comentarios (`/**/`) o funciones alternativas para evadir el filtro.
- **Escapado de comillas:** Consiste en duplicar comillas simples (`'` a `''`). Falla en entornos con codificaciones de caracteres exóticas (ej. inyección de byte ancho/GBK), donde un atacante puede inyectar un carácter que "rompe" el escape y vuelve a habilitar la comilla simple.

## ¿Cómo funciona una Consulta Parametrizada (Prepared Statement)?
La clave de esta técnica es que **separa la lógica (el código SQL) de los datos (el input del usuario)** a nivel arquitectónico. Ocurre en tres fases en el motor de la base de datos:

1. **Preparación (Parseo y Compilación):** El desarrollador envía una plantilla SQL con marcadores de posición (ej. `SELECT * FROM usuarios WHERE id = ?`). El motor de la base de datos analiza, compila y optimiza esta consulta, creando un plan de ejecución. **En este punto, el motor ya sabe exactamente cuál es la estructura de la consulta.**
2. **Vinculación (Binding):** La aplicación envía los valores reales ingresados por el usuario por un canal separado y se los asigna a los marcadores de posición (`?`).
3. **Ejecución:** El motor de la base de datos ejecuta el plan ya compilado, insertando los valores como **datos puros**.

## ¿Por qué neutraliza por completo cualquier intento de inyección?
Porque **el input del usuario nunca se concatena a la cadena SQL**. 

Si el atacante envía el payload clásico `1' OR '1'='1`, el motor de la base de datos no lo lee como una instrucción lógica (`OR`). Lo lee literalmente como un texto: buscará el registro cuyo `id` sea exactamente la cadena de texto `"1' OR '1'='1"`. Como ese ID no existe en la base de datos, la consulta simplemente no devolverá resultados, pero la estructura de la consulta no se verá alterada.

Al estar la estructura pre-compilada, es matemáticamente imposible que los datos de entrada modifiquen el árbol de ejecución de la consulta. No importa qué caracteres, comillas o comandos SQL envíe el atacante; siempre serán tratados como simples valores (strings o números) y nunca como código ejecutable.

## Conclusión
Las listas negras y el escapado son parches reactivos que intentan adivinar qué input es malicioso. Los Prepared Statements son una mitigación estructural: no necesitan adivinar, porque el diseño del motor de base de datos garantiza por defecto que los datos jamás se confundan con el código. Es la única solución definitiva.