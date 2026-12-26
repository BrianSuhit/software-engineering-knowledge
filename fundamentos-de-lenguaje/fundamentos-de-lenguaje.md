# fundamentos de lenguaje

Herramientas formales para expresar instrucciones que una máquina puede ejecutar. Más allá de la sintaxis, los lenguajes se diferencian por cómo traducen el código, cómo validan los tipos de datos y cómo organizan la lógica.

---

## Compilado vs. interpretado

Define cómo pasa el código fuente a instrucciones que entiende el procesador.

- **Compilado:** Un compilador traduce todo el código fuente a código máquina antes de ejecutarlo y genera un binario ejecutable. Al no traducir en tiempo real, ofrece mayor rendimiento y detecta errores de sintaxis o tipos antes de correr el programa. Ejemplos: C, C++, Go, Rust.

- **Interpretado:** Un intérprete lee y ejecuta el código fuente instrucción por instrucción en tiempo de ejecución, sin generar un binario previo. Permite iterar rápido y correr el mismo código en distintos sistemas mientras tengan el intérprete instalado, a costa de menor velocidad de ejecución. Ejemplos: Python, JavaScript, Ruby.

- **Híbrido o con máquina virtual:** Combina ambos pasos. El código se compila primero a un formato intermedio llamado bytecode y luego una máquina virtual lo interpreta o compila al vuelo mientras corre. Ejemplos: Java sobre la JVM, C# sobre .NET.

## Tipado estático, dinámico, fuerte y débil

Define en qué momento se verifica y fija el tipo de dato de una variable.

- **Tipado estático:** El tipo de cada variable se define o infiere y se comprueba en tiempo de compilación, antes de ejecutar el programa. Si hay tipos incompatibles, el código no compila. Facilita mantener proyectos grandes y detectar errores temprano. Ejemplos: Java, Go, TypeScript, C#.

- **Tipado dinámico:** Las variables no tienen un tipo fijo declarado; el tipo pertenece al valor y se evalúa recién cuando el programa está corriendo. Da más flexibilidad para escribir código rápido, pero los errores de tipo aparecen en tiempo de ejecución. Ejemplos: Python, JavaScript.

- **Tipado fuerte vs. débil:** Define qué tan estricto es el lenguaje al operar tipos distintos. En tipado fuerte, como Python o Java, no mezcla tipos incompatibles sin una conversión explícita; en tipado débil, como JavaScript, realiza conversiones implícitas de forma automática.

## Paradigmas de programación

Es el modelo con el que el lenguaje estructura la solución de un problema. Muchos lenguajes modernos son multiparadigma, pero suelen tener uno dominante.

- **Imperativo:** Describe paso a paso cómo cambia el estado del programa mediante secuencias, condicionales y bucles. Ejemplos: C, Pascal.

- **Orientado a objetos:** Organiza el código en torno a objetos que agrupan datos y comportamiento, apoyándose en encapsulamiento, herencia y polimorfismo. Ejemplos: Java, C#.

- **Funcional:** Trata el cálculo como evaluación de funciones, priorizando datos inmutables y evitando modificar estado externo. Ejemplos: Haskell, Elixir.

- **Declarativo:** Indica qué resultado se quiere obtener en lugar de detallar el paso a paso de cómo lograrlo. Ejemplos: SQL, HTML.

---

## Lenguajes

- [[python|Python]]
- Java
- JavaScript

## Notas relacionadas

- [[convenciones|Convenciones y estilo]]
- SOLID
- Patrones de diseno
