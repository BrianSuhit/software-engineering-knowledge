# Convenciones y estilo

Reglas compartidas para escribir código legible y consistente en equipo. Aunque no cambian la ejecución del programa, reducen la fricción al leer código ajeno y facilitan el mantenimiento a largo plazo.

---

## Nomenclatura

Cada lenguaje tiene su estándar para escribir identificadores:

- **`snake_case`:** Palabras en minúscula separadas por guion bajo (`calcular_total`, `usuario_activo`). Es el estándar en Python para variables, funciones y módulos.

- **`camelCase`:** Primera palabra en minúscula y las siguientes con inicial mayúscula (`calcularTotal`, `usuarioActivo`). Es la norma en JavaScript, TypeScript y Java para variables, funciones y métodos.

- **`PascalCase`:** Todas las palabras empiezan en mayúscula (`ValidadorCuit`, `UsuarioService`). Se usa de forma generalizada para clases, tipos e interfaces.

- **`UPPER_SNAKE_CASE`:** Todo en mayúsculas con guiones bajos (`MAX_INTENTOS`, `API_BASE_URL`). Se usa para constantes y valores de configuración fijos.

- **`kebab-case`:** Minúsculas con guiones medios (`mi-componente.ts`, `validar-cuit`). No se usa en variables por el signo `-`, pero es estándar en nombres de archivos web, carpetas, URLs y clases CSS.

## Formato y estructura visual

- **Indentación:** Define la jerarquía de bloques mediante espacios o tabulaciones. En Python se usan 4 espacios por nivel; en JavaScript y TypeScript suelen usarse 2 espacios.

- **Longitud de línea y saltos:** Mantener líneas acotadas (entre 80 y 100 caracteres) y separar bloques lógicos con líneas en blanco.

- **Orden de imports:** Agrupar primero la librería estándar, luego las dependencias externas y al final los módulos propios del proyecto.

## Semántica y diseño del código

- **Verbos para funciones y métodos:** Expresan acciones (`obtener_usuario()`, `validar_formato()`).

- **Sustantivos para variables y clases:** Representan entidades o datos (`lista_precios`, `ClienteHttp`).

- **Booleanos como preguntas:** Dejan claro que devuelven verdadero o falso (`es_valido`, `tiene_permiso`, `isValid`, `hasPermission`).

- **Privacidad por convención:** En Python, un guion bajo inicial (`_helper_interno`) indica que el elemento es interno del módulo o clase aunque siga siendo técnicamente accesible.

## Guías y herramientas habituales

En la práctica no se memorizan todas las reglas a mano: se siguen guías oficiales y se automatizan con linters (analizan reglas y errores) y formateadores (ordenan el código automáticamente):

- **Python:** Guía oficial `PEP 8` + Ruff o Black.
- **JavaScript / TypeScript:** Guías como Airbnb JavaScript Style Guide + Prettier (formato) y ESLint (reglas y errores).
- **Java:** Google Java Style Guide.