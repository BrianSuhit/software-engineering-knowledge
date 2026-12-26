# Frontend

Es la **capa de presentación** de un sistema: todo lo que corre del lado del usuario (navegador, app móvil, escritorio, etc.) y con lo que la persona interactúa de forma directa.

Su responsabilidad es **mostrar información y capturar acciones**, nunca guardar los datos centrales ni ejecutar las reglas críticas del negocio (eso vive en el Backend).

---

## Las 3 responsabilidades separadas

Más allá de la herramienta o framework que uses, toda interfaz se apoya en tres capas conceptuales que conviene mantener ordenadas:

- **Estructura:** Qué elementos existen en pantalla y cómo se organizan (textos, botones, formularios, listas, contenedores).

- **Presentación (Estilos y Layout):** Cómo se ve y se distribuye visualmente cada elemento (tamaños, colores, espaciados, alineación).

- **Comportamiento (Interacción):** Qué pasa cuando el usuario toca algo, envía un formulario o llegan datos nuevos.

## Cómo funciona cualquier Frontend

Sin importar el framework, la mecánica se repite siempre igual:

1. **Composición por piezas:** La pantalla no se arma como un bloque gigante, sino combinando piezas más pequeñas y reutilizables (componentes, widgets o controles) ordenadas en una jerarquía padre–hijo.

2. **Eventos e interacción:** La interfaz espera acciones del usuario (clics, escritura, envíos) y dispara funciones de respuesta (callbacks o manejadores de eventos).

3. **Actualización de la vista:** Cuando cambian los datos o ocurre una interacción, la pantalla se vuelve a dibujar para reflejar la información actual.

4. **Comunicación con el Backend:** El Frontend es el actor activo que inicia las peticiones hacia la API:

   - Envía solicitudes (verbo + ruta + datos) y, si hay seguridad, adjunta las credenciales o tokens en la cabecera.

   - Interpreta la respuesta del servidor (éxito, error de validación, sesión inválida) para mostrar el resultado o avisar al usuario.

   - Maneja los tiempos de espera (estados de carga) para que la pantalla no parezca congelada mientras responde el servidor.

---

## Framework de fronted

- [[streamlit|Streamlit]]
- [[flet|Flet]]

