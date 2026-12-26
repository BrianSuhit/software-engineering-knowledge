# Software Factory

Notas sobre metodologías de desarrollo de software y las etapas del Ciclo de Vida del Desarrollo de Software (SDLC).

---

## Tipos de Metodologías de Desarrollo

Organizan cómo se planifica, construye y entrega el software.

### 1. Cascada (Waterfall — Metodología estructurada)

- **Enfoque:** Proceso lineal y secuencial; cada etapa debe completarse antes de pasar a la siguiente.
- **Documentación:** Exhaustiva en cada fase.
- **Cuándo conviene:** Proyectos con requisitos fijos y bien definidos desde el inicio.
- **Limitación:** Difícil adaptarse a cambios una vez avanzado el proyecto.

### 2. Ágil (Agile)

- **Enfoque:** Proceso iterativo e incremental, con entregas frecuentes y funcionales.
- **Dinámica:** Colaboración continua con el cliente y adaptación rápida ante cambios. Es el enfoque más usado en la industria actual.

- **Manifiesto Ágil (2001) — 4 valores fundamentales:**  
  - Individuos e interacciones sobre procesos y herramientas.
  - Software funcionando sobre documentación extensiva.
  - Colaboración con el cliente sobre negociación contractual.
  - Respuesta ante el cambio sobre seguir un plan.

#### Frameworks Ágiles principales

* **Scrum:** Trabajo organizado en ciclos cortos llamados **Sprints** (2 a 4 semanas).  
  * **Flujo:** `Product Backlog` → `Sprint Planning` → `Sprint` (`Daily Standup` diaria) → `Sprint Review`.
  * **Roles:**  
    * *Product Owner:* Define las prioridades y el valor del producto.
    * *Scrum Master:* Facilita el proceso y elimina obstáculos.
    * *Development Team:* Equipo autoorganizado que construye el producto.
* **Kanban:** Flujo visual de trabajo en tablero (ej. *Por Hacer* → *En Progreso* → *En Revisión* → *Completado*).  
  * **Principios:** Visualizar el trabajo, limitar el trabajo en progreso (WIP) y mejorar continuamente.

---

## Etapas del Ciclo de Vida del Software (SDLC)

Proceso estructurado que guía un sistema desde la idea inicial hasta su mantenimiento. Cada etapa produce entregables que alimentan a la siguiente.

### 1. Planificación

* **Qué conlleva:**  
  * Análisis de viabilidad técnica y económica.
  * Estimación de costos y tiempos.
  * Identificación de riesgos.
  * Definición del alcance del proyecto y asignación de recursos.
* **Entregables:** Plan del Proyecto, Informe de Viabilidad, Cronograma inicial.
* **Roles:** Project Managers, Stakeholders, Equipo Técnico.

### 2. Requerimientos

* **Qué conlleva:** Relevamiento y documentación de lo que el sistema debe cumplir:  
  * **Requisitos Funcionales:** Qué debe hacer el sistema (acciones del usuario, reglas de negocio, flujos de trabajo).
  * **Requisitos No Funcionales:** Cómo debe comportarse (rendimiento y velocidad, seguridad y privacidad, escalabilidad, usabilidad).
* **Entregable principal:** Documento de Especificación de Requisitos de Software (**SRS**).

### 3. Diseño del Sistema

* **Qué conlleva:**  
  * **Diseño de Alto Nivel (HLD):** Arquitectura del sistema, tecnologías a usar, base de datos y módulos principales.
  * **Diseño de Bajo Nivel (LLD):** Lógica de componentes, APIs y endpoints, estructuras de datos y flujos internos.
* **Entregables:** Documento de Diseño (**DDS**, plano técnico del sistema) y prototipos.

### 4. Desarrollo

* **Qué conlleva:** Materializar el diseño en código:  
  * Elección del lenguaje de programación según el proyecto.
  * Control de versiones con **Git**.
  * Aplicación de estándares, convenciones de código y buenas prácticas.
  * Revisiones de código (*Code Review*) e integración frecuente (*CI/CD*).
* **Entregable:** Sistema funcional (código + base de datos).

### 5. Pruebas (Testing)

* **Qué conlleva:** Validar que el software funcione correctamente y prevenir errores costosos (corregir un bug en producción es 100x más caro que en desarrollo).  
  * **Unitarias:** Prueban funciones individuales.
  * **Integración:** Verifican que los módulos funcionen juntos.
  * **Sistema:** Evalúan el sistema completo.
  * **Aceptación:** Validan que cumple con los requisitos del cliente.
* **Entregables:** Informes de pruebas y sistema validado.

### 6. Despliegue (Deploy)

* **Qué conlleva:** Poner el software disponible para los usuarios finales:  
  * Configuración de servidores.
  * Migración de datos.
  * Capacitación a usuarios finales.
* **Entregable:** Sistema en producción y usuarios capacitados.

### 7. Mantenimiento

* **Qué conlleva:** Sostener y evolucionar el sistema una vez en producción:  
  * **Correctivo:** Corregir errores encontrados.
  * **Adaptativo:** Ajustar el sistema a nuevos entornos.
  * **Perfectivo:** Mejorar funcionalidades existentes.
  * **Preventivo:** Anticipar problemas futuros.
* **Entregable:** Sistema actualizado y en óptimo funcionamiento.

---

## IA en el SDLC

La Inteligencia Artificial actúa como un **co-colaborador** que acelera el trabajo y asiste en distintas etapas del desarrollo, pero no reemplaza al desarrollador.

## Qué automatiza o modifica la IA

### 1. Desarrollo y Prototipado

* **Velocidad de prototipado:** La colaboración humano-IA acelera la creación inicial de soluciones.
* **Autocompletado en tiempo real:** Herramientas integradas en el IDE (como **GitHub Copilot**) sugieren y completan código mientras se programa.
* **Generación, edición y refactorización:** Modelos generativos (**ChatGPT**, **Claude**) e IDEs con IA nativa (**Cursor**, **Windsurf**) permiten generar código, editar o refactorizar proyectos completos.
* **Debugging:** Asistencia para explicar errores y ayudar a corregir fallas en el código.

### 2. Pruebas (Testing) y Revisión de Código

* **Testing automático:** Herramientas como **Codium** generan pruebas automáticas para validar el software.
* **Code Review automatizado:** Herramientas como **SonarQube AI** y **Copilot PR Review** revisan el código y detectan problemas antes de integrarlo.

>*(Además, dentro de las aplicaciones finales, la IA automatiza procesos repetitivos sin intervención humana, como filtros de spam, detección de fraude o atención 24/7 con chatbots).*


## Qué NO reemplaza (Rol Humano)

Aunque la IA automatiza la escritura, el testeo y la revisión de código, la intervención humana sigue siendo central por tres razones:

1. **Supervisión crítica:** La IA puede cometer errores; el desarrollador debe revisar y decidir si el código generado es correcto, eficiente y ético.
2. **Empatía y comprensión del problema:** El software lo usan personas dentro de organizaciones. Sin entender la necesidad real del usuario, un código sin errores técnicos igual fracasa.
3. **Responsabilidad algorítmica:** La responsabilidad profesional recae sobre el desarrollador, no sobre la máquina. Si el sistema automatizado falla o excluye a alguien, responde el humano que firmó el código.