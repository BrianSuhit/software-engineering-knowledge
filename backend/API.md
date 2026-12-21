## Qué es

Una API es el contrato (o interfaz) que define cómo se comunican el cliente y el servidor para intercambiar datos, habitualmente en formato JSON sobre el protocolo HTTP.

## Rutas y por dónde viajan los datos

Path / Endpoint: Es la parte final de la URL a partir de la primera / (por ejemplo /items/foo o /users) y sirve para separar recursos y responsabilidades. Cuando la API crece, las rutas se agrupan por tema en routers (por ejemplo users y products).

Las 3 vías de entrada de datos:

Path: Parámetros dentro de la ruta para identificar un recurso puntual y obligatorio (como un ID: /users/1).

Query: Parámetros al final de la URL (tras ? y encadenados con &) para filtros u opciones variables o no obligatorias.

Body: Estructuras de datos más grandes que viajan en JSON, lo habitual al crear o actualizar datos (POST o PUT).

## CRUD y Verbos HTTP

Cada operación básica sobre un recurso se mapea a un método HTTP estándar:

POST: Create — crear datos nuevos.

GET: Read — leer datos.

PUT: Update — actualizar datos existentes.

DELETE: Delete — borrar datos.

(Otros menos frecuentes: PATCH, OPTIONS, HEAD, TRACE).

Respetar esta convención es clave porque los navegadores e intermediarios de red asumen cómo se comporta cada verbo (por ejemplo, nunca usar GET para crear o borrar).

## Códigos de estado HTTP (Status Codes)

Indican en la respuesta cómo salió la petición según su rango (2xx éxito, 3xx redirecciones, 4xx error del cliente, 5xx error del servidor):

200 (OK): La petición salió bien.

201 (Created): Salió bien y se creó un recurso nuevo (estándar en POST).

204 (No Content): Salió bien pero no hay contenido que devolver (muy usado en DELETE).

400 (Bad Request): Error controlado en los datos o la lógica del pedido.

404 (Not Found): El recurso o la ruta no existe.

405 (Method Not Allowed): El verbo HTTP usado no está soportado en esa ruta.

422 (Unprocessable Entity): Falló la validación del formato o tipos de entrada.

500 (Internal Server Error): Fallo interno inesperado del servidor (nunca debe lanzarse a mano).

## Reglas de diseño en producción

Caché de GET: Los navegadores suelen guardar una copia local de las respuestas GET. Si se repite el mismo pedido, puede resolverse desde la caché local sin llegar al servidor.

Idempotencia: Garantizar que repetir una misma petición no duplique efectos. GET es idempotente por defecto; POST no lo es, por lo que en acciones críticas (como publicar un post) requiere una clave de idempotencia por acción para evitar duplicados.

Paginación y filtros: Nunca devolver listas enormes de golpe. Se devuelven por partes (paginación por páginas, por cursores o con parámetros como offset y limit) y filtradas por Query para no saturar el servidor ni la red.

CORS (Cross-Origin Resource Sharing): Cuando un frontend en el navegador habla con un backend en otro origen (distinto protocolo, dominio o puerto, incluso dentro de localhost), el navegador bloquea el pedido por seguridad a menos que el servidor habilite explícitamente los orígenes, métodos y headers permitidos.

## Subnodos

- [[fastAPI|FastAPI]]