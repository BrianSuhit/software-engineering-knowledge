# Streamlit

Herramienta exclusiva de Python para construir interfaces web directamente desde un script, sin escribir HTML, CSS ni JavaScript. Pensada para prototipos rápidos, dashboards de datos y aplicaciones de IA.

---

# Cómo funciona por debajo

- **Ejecución lineal por rerun:** Cada vez que el usuario interactúa con un widget, Streamlit vuelve a ejecutar el script de Python de arriba hacia abajo y actualiza en el navegador solo lo que cambió.

- **Memoria entre ejecuciones (st.session_state):** Como el script corre desde cero en cada interacción, los datos que necesiten sobrevivir entre clics o recargas se guardan en st.session_state.

- **Caché y control de recarga:**

    - @st.cache_data y @st.cache_resource evitan volver a ejecutar cargas pesadas de datos o conexiones en cada rerun.

    - st.form agrupa inputs para que el script no se re-ejecute hasta presionar el botón de envío.

    - @st.fragment aísla una sección de la pantalla para re-ejecutar solo ese bloque sin correr toda la app.

- **Multipágina:** Las vistas se centralizan en el archivo principal usando st.Page y st.navigation.

---

# Comandos básicos

```bash
uv add streamlit
uv run streamlit run app.py
```

```python
import streamlit as st

# --- TEXTO Y TÍTULOS ---
st.title("Título principal")  # Título grande H1
st.header("Subtítulo")  # Encabezado H2
st.subheader("Sección")  # Encabezado H3
st.write("Texto común o datos")  # Imprime texto, diccionarios, dataframes o variables

# --- INPUTS DE USUARIO ---
texto = st.text_input("Etiqueta")  # Campo para escribir texto corto
archivo = st.file_uploader("Subí tu archivo", type=["csv", "pdf", "txt"])
area = st.text_area("Mensaje largo")  # Campo para párrafos o prompts
numero = st.number_input("Número", 0, 100)  # Entrada numérica
slider = st.slider("Selector deslizable", 0, 10)  # Slider con rango
opcion = st.selectbox("Elegí uno", ["A", "B"])  # Menú desplegable
tilde = st.checkbox("Acepto términos")  # Casilla de verificación (True/False)
boton = st.button("Ejecutar")  # Botón que devuelve True al cliquear

# --- MENSAJES DE ESTADO / ALERTAS ---
st.success("Operación exitosa")  # Caja verde de confirmación
st.warning("Cuidado con esto")  # Caja amarilla de advertencia
st.error("Ocurrió un error")  # Caja roja de fallo
st.info("Dato informativo")  # Caja azul de información
with st.spinner("Cargando..."):  # Indicador mientras espera una respuesta
    pass

# --- ESTRUCTURA Y LAYOUT ---
st.sidebar.write("Barra lateral")  # Manda cualquier elemento al panel izquierdo
col1, col2 = st.columns(2)  # Divide la pantalla en columnas
tab1, tab2 = st.tabs(["Pestaña 1", "Pestaña 2"])  # Separa contenido en solapas
```