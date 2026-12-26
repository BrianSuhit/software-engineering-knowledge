# Software Engineering

> Base técnica estructurada bajo primeros principios para entender cómo funciona cada pieza antes de escalar a abstracciones más complejas.

## Demostración

### Vista Previa
![Vista previa del espacio de conocimiento en Foam](meta/foam.png)

## Contexto

Este proyecto lo hice para ordenar mi cabeza, agilizar mi proceso de aprendizaje y evitar el burnout ante tanta información disponible.

La toma de decisiones se basó en cuatro ideas:

- Evitar que todo lo que veo y vi en la facu termine olvidado en un Drive, sin otro objetivo más que aprobar materias.
- Entender que la facultad por sí sola no alcanza frente a la velocidad de la industria, y que aprender cada tecnología desde cero es ineficaz y poco productivo. La idea es apalancarme en esos fundamentos para que saltar entre distintos frameworks, herramientas o lenguajes sea más natural. Por ejemplo, en vez de anotar HTML y CSS por separado, lo armé como fundamentos de frontend.
- Prevenir la atrofia cognitiva: si siento que delegar demasiado en la IA hace que empiece a olvidar cómo funciona algo, siempre puedo volver a las bases en este knowledge.
- Llevar un registro de todo lo que aprendo para, con el tiempo, poder mirar atrás y ver todo el recorrido.

> «Lo que de raíz se aprende nunca del todo se olvida» — Séneca



## Stack Tecnológico
- **Formato principal:** Markdown
- **Organización:** Notas separadas en carpetas temáticas.
- **Navegación:** Enlaces wiki entre notas, compatibles con Foam y Obsidian.
- **Contenido técnico:** Explicaciones, patrones y fragmentos de código de distintas tecnologías.

## Estructura del Proyecto
```text
software-engineering-knowledge/
├── README.md                                      # Presentación y guía de inicio del repositorio
├── index.md                                       # Índice principal
├── ai-engineering/
│   ├── agentic ai.md                              # IA agéntica
│   ├── ai-augmented development.md                # Desarrollo aumentado con IA
│   ├── ai-engineering.md                          # Índice de temas de AI Engineering
│   ├── context engineering.md                     # Ingeniería de contexto
│   ├── evals.md                                    # Evaluación de sistemas con IA
│   ├── guardrails.md                              # Guardrails para sistemas de IA
│   ├── llm.md                                      # Modelos de lenguaje
│   ├── mcp.md                                      # Model Context Protocol
│   ├── observation and tracing.md                 # Observabilidad y trazabilidad
│   ├── prompt engineering.md                      # Ingeniería de prompts
│   ├── que es ai engineering.md                   # Introducción a AI Engineering
│   ├── rag.md                                      # Retrieval-Augmented Generation
│   └── skills.md                                   # Skills de agentes
├── backend/
│   ├── API.md                                      # APIs, rutas, CRUD y códigos HTTP
│   ├── autenticacion_autorizacion.md               # Autenticación y autorización
│   ├── backend.md                                  # Índice de temas de Backend
│   ├── database.md                                # Bases de datos y acceso desde FastAPI
│   └── fastAPI.md                                  # Desarrollo de APIs con FastAPI
├── deploy/
│   ├── deploy.md                                  # Índice de despliegue
│   └── docker.md                                  # Contenedores y Docker
├── fundamentos/
│   ├── fundamentos de software.md                 # Conceptos y componentes del software
│   ├── software-factory.md                        # Ciclo de vida y procesos de desarrollo
│   └── versionado de codigo.md                    # Control de versiones con Git y GitHub
├── fundamentos-de-lenguaje/
│   ├── convenciones.md                            # Convenciones y estilo de código
│   ├── fundamentos-de-lenguaje.md                 # Paradigmas, tipado y ejecución
│   └── python/
│       ├── entornos virtuales.md                  # Entornos virtuales
│       ├── estructuras de datos nativas.md         # Estructuras de datos de Python
│       ├── funciones.md                           # Funciones
│       ├── librerias.md                           # Índice de librerías
│       ├── manejo de errores y excepciones.md      # Excepciones y manejo de errores
│       ├── modulos.md                             # Índice de módulos de la biblioteca estándar
│       ├── poo.md                                 # Programación orientada a objetos
│       ├── pydantic.md                            # Validación de datos con Pydantic
│       ├── python.md                              # Introducción e índice de Python
│       ├── sentencias de control y bucles.md      # Condicionales y bucles
│       ├── sintaxis básica, variables y operadores.md # Sintaxis, variables y operadores
│       ├── testing.md                             # Pruebas con Python
│       ├── libreria/
│       │   ├── folium.md                          # Mapas con Folium
│       │   └── pydpf.md                           # Lectura de archivos PDF
│       └── modulos/
│           ├── base64.md                          # Codificación Base64
│           ├── math.md                            # Operaciones matemáticas
│           ├── pathlib.md                         # Rutas y archivos con pathlib
│           └── re.md                              # Expresiones regulares
├── frontend/
│   ├── flet.md                                    # Aplicaciones con Flet
│   ├── frontend.md                                # Conceptos e índice de Frontend
│   └── streamlit.md                               # Aplicaciones con Streamlit
└── meta/
    ├── ai-aug-dev.jpg                             # Imagen de apoyo sobre desarrollo aumentado con IA
    └── glosario-markdown.md                       # Referencia de Markdown y enlaces de Foam
```

## Quickstart (Cómo correrlo en local)

Este repositorio es una base de conocimiento en Markdown; no requiere instalar dependencias ni ejecutar una aplicación.

### 1. Clonar el repositorio

```bash
git clone https://github.com/BrianSuhit/software-engineering-knowledge.git
cd software-engineering-knowledge
```

### 2. Instalar Foam y abrir el repositorio

Instalá la extensión **Foam for VS Code** desde la vista de Extensiones de VS Code. Luego abrí la carpeta clonada en VS Code para navegar las notas y sus enlaces wiki con Foam.

### 3. Empezar por el índice

Abrí `index.md` y seguí los enlaces a los temas del repositorio.
