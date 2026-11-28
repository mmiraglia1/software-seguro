# Automatización vs Explotación Manual (sqlmap)

## ¿Por qué sqlmap no es la bala de plata?
sqlmap es una herramienta increíblemente potente para ataques genéricos y masivos, pero automatiza el proceso asumiendo comportamientos estándar. Si la aplicación rompe ese estándar, el escáner fallará. Aquí hay dos escenarios técnicos del mundo real donde un atacante manual con Burp Suite triunfa mientras sqlmap se rinde:

### 1. Inyecciones SQL de Segundo Orden (Second-Order SQLi)
En este escenario, la vulnerabilidad no se manifiesta en la misma petición donde se inyecta el código. El atacante envía un payload malicioso en un campo (ej. al registrar un nombre de usuario: `admin' UNION SELECT...`). El servidor lo guarda en la base de datos de forma segura. Sin embargo, la inyección se ejecuta cuando **otra funcionalidad** lee ese dato (ej. cuando un administrador exporta la lista de usuarios a un PDF o al hacer login).

- **Por qué falla sqlmap:** sqlmap analiza la respuesta inmediata de la petición que está atacando. Si el servidor guarda el dato y devuelve un "Usuario creado exitosamente", sqlmap asume que no hay inyección y abandona.
- **Cómo lo hace un humano:** El pentester mapea el flujo de la aplicación. Inyecta el payload en el registro, y luego intercepta la petición del panel de administración (usando Burp) para ver si el dato malicioso se ejecutó en ese segundo contexto.

### 2. Firmas Criptográficas (HMAC) o Tokens Anti-CSRF por Petición
Muchas APIs modernas o aplicaciones financieras firman cada parámetro o generan tokens únicos para evitar manipulaciones. Por ejemplo: `id=1&hash=md5(id + secreto)`. Si alteras el `id`, el `hash` deja de ser válido y el servidor rechaza la petición.

- **Por qué falla sqlmap:** sqlmap intentará inyectar en el parámetro `id`, pero romperá el hash. Al recibir un `403 Forbidden` o un error, sqlmap asumirá que el parámetro no es inyectable o que hay un WAF, sin entender el mecanismo subyacente.
- **Cómo lo hace un humano:** Un pentester descubre el algoritmo de firma (analizando el JavaScript o la lógica de la app) y usa extensiones de Burp (como *Hackvertor* o *Python Scripter*) para **re-firmar** el payload automáticamente en cada petición. Así, inyecta el payload SQL, recalcula el hash y el servidor lo acepta como válido.

## Conclusión
Las herramientas automatizadas son excelentes para encontrar el "bajo-hanging fruit" (lo fácil de encontrar). Sin embargo, la lógica de negocio, los flujos de múltiples pasos y los mecanismos de seguridad personalizados (como firmas o tokens) requieren la capacidad de abstracción, análisis de contexto y creatividad de un pentester manual.