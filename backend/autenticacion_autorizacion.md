## Autenticación vs. Autorización

Autenticación (¿quién sos?): Verifica la identidad del usuario (por ejemplo, en el login con usuario y contraseña).

Autorización (¿qué podés hacer?): Depende de la autenticación previa para permitir o bloquear operaciones según el usuario y su estado.

Regla general: Las rutas de login y registro son públicas; el resto de los endpoints protegidos validan primero la identidad y los permisos.

## Contraseñas seguras (Hashing)

Nunca guardar texto plano: Si se filtra la base de datos, las contraseñas quedarían expuestas.

Hashing irreversible: Transforma la contraseña en una cadena ilegible que no se puede revertir. Para validar el ingreso, se vuelve a aplicar el hash a la contraseña recibida y se compara contra el guardado en la base. En FastAPI se implementa habitualmente con pwdlib.

## El flujo estándar: OAuth2 + Bearer + JWT

Cada pieza cumple un rol distinto en el intercambio:

OAuth2 (el flujo): Es la especificación que define cómo el cliente envía sus credenciales (vía formulario con OAuth2PasswordRequestForm) a una ruta de login (ej. /token) y recibe un JSON con access_token y "token_type": "bearer".

Bearer (cómo viaja el token): Es el esquema estándar de envío ("al portador"). Significa que, en lugar de mandar usuario y contraseña en cada petición, el cliente envía el token en el header HTTP: Authorization: Bearer <token>

JWT — JSON Web Token (el token en sí): Es el formato compacto y firmado (por ejemplo con PyJWT) que codifica datos del usuario (como el campo sub) y una fecha de expiración. Cuando llega una petición, el servidor lo decodifica con su clave secreta y algoritmo para verificar que sea válido y no haya vencido.

## Validación en rutas protegidas (Depends y modelos)

Cadena de dependencias (Depends): Se centraliza la seguridad una sola vez y se reutiliza en cualquier endpoint:

OAuth2PasswordBearer busca el header Authorization: Bearer <token> y extrae el token.

get_current_user decodifica el JWT y busca al usuario en la base.

get_current_active_user verifica que la cuenta no esté deshabilitada.

Separación de modelos: Se mantiene un modelo interno con la contraseña hasheada (UserInDB) y un modelo público (User) sin ese campo para nunca exponer la contraseña en las respuestas de red.

Códigos de estado clave en seguridad

401 Unauthorized: Falta el token, el formato Bearer es incorrecto o el JWT es inválido/expirado (por especificación incluye el header WWW-Authenticate: Bearer).

400 Bad Request: Usuario o contraseña incorrectos en el login, o usuario inactivo/deshabilitado.