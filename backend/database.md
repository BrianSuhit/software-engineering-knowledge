## Qué problema resuelve

Guardar datos en listas o diccionarios de Python en memoria sirve para probar al principio, pero se borra todo cada vez que reiniciás el servidor. Una base de datos aporta persistencia, orden y capacidad de consulta para que la información sobreviva y pueda escalar.

## Relacionales (SQL) vs. No Relacionales (NoSQL)

Relacionales (SQL): Organizan los datos en tablas con columnas tipadas y se conectan entre sí mediante identificadores (claves primarias). Permiten hacer consultas cruzadas y cumplen principios ACID para cuidar la consistencia e integridad en transacciones (ej. PostgreSQL, MySQL, SQLite).

No Relacionales (NoSQL): Guardan documentos independientes con estructura tipo JSON (claves y valores anidados), sin exigir relaciones rígidas entre tablas. Son muy rápidas y flexibles cuando los datos no dependen unos de otros, aunque mantener relaciones complejas se vuelve más difícil (ej. MongoDB).

## Cómo se conecta FastAPI a SQL (SQLModel)

FastAPI no te obliga a usar una base en particular, pero su guía oficial usa SQLModel (construido sobre SQLAlchemy y Pydantic) porque un mismo modelo sirve para validar datos y mapear tablas.

Local vs. Producción: Podés arrancar con SQLite (un único archivo integrado en Python, sin instalar un servidor aparte) y luego pasar a PostgreSQL cambiando la URL de conexión.

### Las 3 piezas centrales:

Engine (create_engine): Un único objeto global que administra las conexiones hacia la base de datos. (En SQLite se pasa check_same_thread=False para permitir múltiples hilos por petición).

Session (Depends con yield): Mantiene los cambios en memoria durante una petición y usa el engine para confirmar (commit) o consultar datos. Se inyecta una sesión limpia por cada request.

Creación y migraciones: SQLModel.metadata.create_all(engine) crea las tablas al arrancar en desarrollo; en producción se usan herramientas de migración como Alembic.

## Separación de modelos

En lugar de usar una sola clase para todo, se usa herencia para separar la tabla de los modelos de entrada/salida:

Base: Campos compartidos por todos los modelos (los que necesitan búsquedas rápidas llevan index=True).

Tabla (table=True): Representa la tabla real en SQL; suma el id (primary_key=True) y campos privados o internos.

Create (entrada): Solo los campos que puede mandar el cliente; el id siempre lo genera la base o el backend, nunca el cliente.

Update (actualización parcial): Campos opcionales (None por defecto) para usar en PATCH junto con exclude_unset=True.

Public (salida): Define exactamente qué se devuelve en el JSON, ocultando datos sensibles o internos.