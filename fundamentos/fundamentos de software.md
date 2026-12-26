# Software Engineering

## Cómo funciona un sistema de software hoy

El software moderno no suele construirse como un bloque único donde todo vive mezclado. Se diseña dividiendo responsabilidades en partes desacopladas que colaboran entre sí.

Separar estas piezas permite que el sistema sea más fácil de mantener, escalar o modificar: podés cambiar una parte o sumar una nueva interfaz sin tener que reescribir toda la lógica desde cero.

## Componentes principales

Más allá del lenguaje o la tecnología elegida, la mayoría de las aplicaciones actuales se organizan en dos grandes capas conectadas por un puente:

**Frontend (capa de presentación / cliente):** Es la interfaz con la que interactúa el usuario final, sin importar el dispositivo o tecnología (navegador, app móvil, escritorio, etc.). Su trabajo es mostrar información y capturar las acciones de la persona; no guarda los datos centrales ni ejecuta las reglas críticas del negocio.

**Backend (capa de lógica y datos / servidor):** Es la parte que corre por detrás y sostiene al sistema. Ahí viven las reglas de negocio, las validaciones, la seguridad, la persistencia en bases de datos y la integración con servicios externos (como modelos de IA, si el proyecto los utiliza).

**Comunicación entre partes (API):** Como ambas capas están separadas y pueden estar hechas en tecnologías completamente distintas, necesitan un contrato común para dialogar e intercambiar datos de forma ordenada.

> Usuario ──▶ Frontend (Presentación) ◀── Contrato (API) ──▶ Backend (Lógica, Seguridad, Datos)

## Cómo se construye en un entorno profesional

Escribir software que funcione en equipo y a lo largo del tiempo requiere algo más que tirar código:

**Metodología y ciclo de vida (Software Factory / SDLC):** En un entorno profesional, el desarrollo sigue etapas ordenadas —desde entender el requerimiento y diseñar hasta probar, desplegar y mantener—, evitando el trabajo improvisado.

**Trabajo en equipo y versionado:** Para que varias personas programen en paralelo sin pisar cambios ajenos y conservando un historial seguro, se utilizan sistemas de control de versiones.

**Buenas prácticas y diseño:** No alcanza con que el programa ande; se aplican principios y patrones de diseño para que el código sea legible, mantenible y fácil de extender sin romper lo que ya existe.