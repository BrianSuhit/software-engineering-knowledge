# Flet

Herramienta de Python para construir aplicaciones web, de escritorio y móviles desde un mismo código, sin escribir HTML, CSS ni JavaScript. Aprovecha capacidades de renderizado de Flutter por debajo, pero toda la lógica y la interfaz se escriben en Python y permite empaquetar y distribuir ejecutables (.exe), apps de escritorio y móviles.

---

## Cómo funciona por debajo

- **Página y controles:** La interfaz se construye componiendo controles (`Text`, `Row`, `Column`, `Container`, `Stack`) dentro de un objeto `ft.Page`.

- **Actualización automática:** Flet sincroniza los cambios en pantalla de forma automática al finalizar `main()` o cada manejador de eventos (`on_click`, `on_change`), sin requerir `page.update()` manual en cada paso.

- **Imperativo o declarativo:** Permite modificar propiedades de controles directamente o derivar la interfaz desde el estado mediante `@ft.observable`, `@ft.component` y `ft.use_state`.

- **Loop único de asyncio:** Toda la aplicación corre sobre un mismo event loop; las operaciones lentas o llamadas a APIs deben ser `async` para no bloquear la interfaz.

- **Navegación y rutas:** El manejo de múltiples pantallas se resuelve con `page.route` y `page.views` junto a `on_route_change` y `on_view_pop`.

- **Deploy multiplataforma:** Con la CLI se compila y empaqueta la aplicación para escritorio (`.exe`, macOS, Linux), móvil (Android, iOS) o web.

---

## Comandos básicos

```bash
uv add flet
uv run flet create mi_app    # Crea la estructura inicial del proyecto
uv run flet run               # Ejecuta la app con hot reload (escritorio)
uv run flet run --web         # Ejecuta la app en navegador
uv run flet build windows     # Compila ejecutable / app para la plataforma elegida
uv run flet pack main.py      # Empaqueta como ejecutable independiente (.exe)
```

## Ejemplo de controles

```python
import flet as ft  # Importa Flet para crear la interfaz.


def main(page: ft.Page):
    # Texto e inputs
    titulo = ft.Text("Título", size=24)  # Muestra un texto con tamaño de fuente 24.
    campo = ft.TextField(label="Etiqueta")  # Permite ingresar una línea de texto.
    area = ft.TextField(label="Mensaje largo", multiline=True)  # Permite ingresar varias líneas.
    slider = ft.Slider(min=0, max=10)  # Permite elegir un valor entre 0 y 10.
    interruptor = ft.Switch(label="Activar")  # Activa o desactiva una opción.
    check = ft.Checkbox(label="Acepto")  # Representa una opción de sí o no.
    selector = ft.Dropdown(
        options=[
            ft.dropdown.Option("A"),
            ft.dropdown.Option("B"),
        ]
    )  # Permite elegir una opción de una lista desplegable.
    archivo = ft.FilePicker()  # Abre el selector de archivos del dispositivo.

    # Alertas y carga
    alerta = ft.SnackBar(content=ft.Text("Operación exitosa"))  # Muestra un aviso breve.
    modal = ft.AlertDialog(title=ft.Text("Confirmar"))  # Crea una ventana de diálogo.
    cargando = ft.ProgressRing()  # Indica que una operación está en curso.
    progreso = ft.ProgressBar()  # Muestra el progreso de una operación.

    # Evento
    def al_cliquear(e):
        titulo.value = campo.value  # Cambia el título por el texto ingresado.

    boton = ft.Button("Ejecutar", on_click=al_cliquear)  # Ejecuta la función al hacer clic.

    # Layout y navegación
    fila = ft.Row(controls=[campo, boton])  # Ordena el campo y el botón en una fila.
    columna = ft.Column(
        controls=[titulo, fila, area, slider, interruptor, check, selector]
    )  # Ordena los controles verticalmente.
    caja = ft.Container(content=columna, padding=20)  # Agrupa el contenido y agrega espacio interior.
    lista = ft.ListView(controls=[caja])  # Permite desplazar el contenido si no cabe en pantalla.
    superpuesto = ft.Stack(controls=[lista, cargando])  # Superpone controles en la misma zona.
    pestanas = ft.Tabs(
        tabs=[
            ft.Tab(text="Pestaña 1", content=ft.Text("Contenido 1")),
            ft.Tab(text="Pestaña 2", content=ft.Text("Contenido 2")),
        ]
    )  # Organiza el contenido en pestañas.
    lateral = ft.NavigationRail(
        destinations=[ft.NavigationRailDestination(label="Inicio")] # Crea una barra de navegación lateral.
    )  
    menu_desplegable = ft.NavigationDrawer(controls=[ft.Text("Menú")])  # Crea un menú lateral desplegable.

    page.add(superpuesto)  # Agrega este control a la página para mostrarlo.


ft.run(main)  # Inicia la aplicación y muestra la interfaz.
```