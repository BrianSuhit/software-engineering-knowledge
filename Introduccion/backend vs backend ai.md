## Backend vs. Backend + AI

- **Backend tradicional:** Recibe peticiones, aplica reglas deterministas, valida entradas y lee o escribe en una base de datos. Ante la misma entrada y el mismo estado, responde siempre igual.
- **Backend + AI (AI Engineering):** Es construir ese mismo software tradicional conectándole modelos de lenguaje (LLMs) ya entrenados mediante APIs, sin programar redes neuronales ni entrenar modelos desde cero.

La diferencia clave es que un LLM **no es determinista** como una base de datos: predice la siguiente palabra más probable. Por eso, cuando sumás IA, la arquitectura de backend importa todavía más: necesitás validar salidas con esquemas estrictos, manejar peticiones lentas de forma asíncrona para no trabar el servidor, controlar el contexto y prever reintentos.
