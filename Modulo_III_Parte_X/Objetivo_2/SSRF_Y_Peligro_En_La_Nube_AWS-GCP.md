# SSRF y el Peligro en la Nube (AWS)

## ¿Qué es el SSRF en este contexto?
Una vulnerabilidad de Server-Side Request Forgery (SSRF) ocurre cuando un atacante logra manipular a un servidor web para que este realice peticiones HTTP a destinos que el atacante no puede alcanzar directamente. En entornos Cloud, esto es catastrófico porque el servidor tiene acceso a la red interna del proveedor.

## La dirección mágica: `169.254.169.254`
En Amazon Web Services (AWS), la dirección IP `169.254.169.254` es un servicio especial llamado **Instance Metadata Service (IMDS)**. Se trata de una API interna accesible únicamente desde la propia instancia EC2. Su función es entregar información sobre la instancia y su configuración.

Si el atacante encuentra un SSRF y fuerza al servidor a hacer un `GET` a `http://169.254.169.254/latest/meta-data/iam/security-credentials/`, el servidor le estará pidiendo a AWS sus propias credenciales de acceso.

## ¿Qué información altamente sensible espera extraer el atacante?
El atacante busca específicamente **Credenciales de IAM (Identity and Access Management) temporales**. El servicio de metadatos devuelve un JSON con:

1. **Access Key ID:** El identificador de la clave.
2. **Secret Access Key:** La clave secreta para firmar peticiones.
3. **Token de sesión:** Necesario para validar las credenciales temporales.

Además, puede extraer:
*   **User Data:** Scripts de inicialización (a veces contienen contraseñas de bases de datos o llaves SSH hardcodeadas).
*   **Instance Profile ARN:** Para saber qué permisos (roles) tiene el servidor.
*   **Datos de red:** IPs privadas y nombres de host internos.

## ¿Por qué es catastrófico?
Con estas credenciales temporales en su poder, el atacante ya no está limitado al servidor web; ahora tiene acceso programático a la cuenta de AWS. Dependiendo del rol asignado a la instancia, el atacante puede:
*   Leer, modificar o borrar datos en buckets de **S3**.
*   Escalar privilegios creando nuevos usuarios IAM.
*   Acceder a bases de datos **RDS** internas.
*   Moverse lateralmente por toda la infraestructura de la víctima usando la AWS CLI.

## Mitigación
La defensa definitiva (introducida por AWS en 2019) se llama **IMDSv2**. Requiere que el cliente realice una petición `PUT` inicial con un token para obtener un identificador de sesión; como el SSRF tradicional solo permite hacer peticiones `GET` simples, IMDSv2 bloquea este ataque. Además, se debe aplicar el principio de menor privilegio a los roles de IAM de las instancias y bloquear el tráfico hacia la IP `169.254.169.254` a nivel de firewall del servidor.