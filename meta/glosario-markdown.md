# Glosario de Markdown

Referencia breve de Markdown y de las funciones adicionales usadas por Foam y Obsidian.

## Encabezados

Usa `#` al inicio de una linea. La cantidad de almohadillas determina el nivel.

```markdown
# Titulo principal
## Titulo de nivel 2
### Titulo de nivel 3
#### Titulo de nivel 4
##### Titulo de nivel 5
###### Titulo de nivel 6
```

Solo debe haber un `#` en el documento. Usa `##`, `###` y los niveles inferiores para organizar las secciones.

## Parrafos y saltos de linea

Un parrafo es una o mas lineas continuas separadas por una linea en blanco.

```markdown
Este es el primer parrafo.

Este es el segundo parrafo.
```

Para forzar un salto de linea sin crear otro parrafo, termina la linea con dos espacios o usa una etiqueta HTML:

```markdown
Primera linea  
Segunda linea
```

## Enfasis

```markdown
*Texto en cursiva*
_Texto en cursiva_

**Texto en negrita**
__Texto en negrita__

***Texto en cursiva y negrita***
~~Texto tachado~~
```

*Texto en cursiva*

**Texto en negrita**

~~Texto tachado~~

## Citaciones

Usa `>` para una cita. Se pueden anidar otras citas dentro.

```markdown
> Una cita.
>
> > Una cita anidada.
```

## Listas

### Lista desordenada

El guion `-` es el formato mas consistente.

```markdown
- Primer elemento
- Segundo elemento
  - Elemento anidado
  - Otro elemento anidado
- Tercer elemento
```

* Asteriscos `*` y signos `+` tambien crean listas en Markdown basico.
* Para mantener consistencia, usa `-`.

### Lista ordenada

```markdown
1. Primer elemento
2. Segundo elemento
   1. Elemento anidado
   2. Otro elemento anidado
3. Tercer elemento
```

### Lista de tareas

```markdown
- [ ] Tarea pendiente
- [ ] Otra tarea
- [x] Tarea completada
```

- [ ] Tarea pendiente
- [x] Tarea completada

## Lineas horizontales

Se puede crear una linea horizontal con tres o mas guiones.

```markdown
---
```

Para evitar confusiones con un encabezado de tipo Setext, una linea horizontal debe estar separada por lineas en blanco.

---

## Codigo

### Codigo dentro de una linea

Usa comillas simples invertidas.

```markdown
Ejecuta `python app.py` en la terminal.
```

Ejecuta `python app.py` en la terminal.

### Bloque de codigo

Usa tres comillas simples invertidas antes y despues del bloque.

````markdown
```python
def sumar(a, b):
    return a + b
```
````

```python
def sumar(a, b):
    return a + b
```

El nombre del lenguaje permite activar el resaltado de sintaxis. Ejemplos comunes:

- `text`
- `bash`
- `python`
- `javascript`
- `typescript`
- `json`
- `yaml`
- `sql`
- `html`
- `css`

### Bloque indentado

Tambien se puede crear un bloque indentando cada linea con cuatro espacios:

```markdown
    codigo sin procesar
```

## Enlaces

### Enlace externo

```markdown
[Texto visible](https://example.com)
[Texto visible](https://example.com "Titulo opcional")
```

### Enlace interno con ruta

```markdown
[Introduccion](introduccion.md)
```

### Enlace de referencia

```markdown
[Python][python]

[python]: python/python.md "Documentacion de Python"
```

### Enlace automatico

```markdown
<https://example.com>
```

## Imagenes

Una imagen usa la misma sintaxis que un enlace, pero con `!` delante.

```markdown
![Texto alternativo](ruta/a/imagen.png)
![Texto alternativo](ruta/a/imagen.png "Titulo opcional")
```

El texto alternativo debe describir brevemente el contenido de la imagen.

## Tablas

Usa tuberias `|` para separar columnas y tres guiones como minimo para definir el encabezado.

```markdown
| Nombre | Lenguaje | Tipo |
|---|---|---|
| Python | Python | Dinamico |
| TypeScript | JavaScript | Tipado |
```

| Nombre | Lenguaje | Tipo |
|---|---|---|
| Python | Python | Dinamico |
| TypeScript | JavaScript | Tipado |

Se puede controlar la alineacion:

```markdown
| Izquierda | Centro | Derecha |
|:---|:---:|---:|
| texto | texto | texto |
```

## Escapar caracteres

Usa una barra invertida `\` antes de un caracter que Markdown podria interpretar como formato.

```markdown
\*No es cursiva\*
\#No es un titulo
\[Texto literal\]
```

Caracteres que se pueden escapar:

```text
\   `   *   _   { }   [ ]   ( )   #   +   -   .   !
|   >   ~
```

## Comentarios HTML

Los comentarios no aparecen renderizados.

```markdown
<!-- Comentario visible solo en el editor -->
```

## HTML dentro de Markdown

Muchos renderizadores permiten HTML, aunque la sintaxis no es portable en todos los entornos.

```markdown
<details>
  <summary>Mostrar mas</summary>

  Contenido oculto.
</details>

<br>
```

<details>
  <summary>Mostrar mas</summary>

  Contenido oculto.
</details>

## Notas al pie

La compatibilidad depende del renderizador.

```markdown
Este texto tiene una nota al pie.[^1]

[^1]: Contenido de la nota al pie.
```

## Definiciones

La sintaxis de listas de definiciones no forma parte de Markdown basico y necesita soporte adicional.

```markdown
Python
: Lenguaje de programacion.

Markdown
: Lenguaje ligero de marcado.
```

## Enlaces wiki de Foam y Obsidian

Foam usa principalmente enlaces wiki para conectar notas.

```markdown
[[nombre-del-archivo]]
[[nombre-del-archivo|Texto visible]]
[[nombre-del-archivo#Titulo]]
[[nombre-del-archivo#Titulo|Texto visible]]
```

- `[[nombre-del-archivo]]`: enlace a otra nota.
- `[[nombre-del-archivo|Texto visible]]`: cambia el texto mostrado.
- `[[nombre-del-archivo#Titulo]]`: enlaza a un encabezado.
- `[[nombre-del-archivo#Titulo|Texto visible]]`: combina texto visible y encabezado.
- Las referencias internas permiten que el grafo de backlinks muestre las conexiones entre notas.

## Embeds

En Obsidian y en algunos renderizadores compatibles, `!` delante de un enlace wiki permite incrustar una nota o archivo.

```markdown
![[otra-nota]]
![[imagen.png]]
![[documento.pdf#page=2]]
```

## Etiquetas

Foam y Obsidian permiten etiquetar notas.

```markdown
#python
#ai
#backend/api
```

Las etiquetas ayudan a filtrar y organizar notas. El caracter `#` en el contenido de una linea puede interpretarse como un encabezado solo al inicio de la linea, precedido por espacios opcionales.

## Metadata de la nota

El frontmatter se escribe al inicio del archivo entre dos bloques `---`.

```markdown
---
title: Nombre de la nota
tags:
  - python
  - markdown
aliases:
  - Nombre alternativo
---
```

No todas las propiedades son compatibles con todos los plugins o renderizadores.

## Callouts

Algunos entornos basados en Markdown, como Obsidian, permiten callouts.

```markdown
> [!NOTE]
> Informacion importante.

> [!WARNING]
> Advertencia relevante.

> [!TIP]
> Consejo util.
```

> [!NOTE]
> Informacion importante.

En GitHub, los avisos tienen otro formato basado en citas especiales.

## Resumen rapido

| Elemento | Sintaxis |
|---|---|
| Titulo | `# Texto` |
| Subtitulo | `## Texto` |
| Negrita | `**Texto**` |
| Cursiva | `*Texto*` |
| Tachado | `~~Texto~~` |
| Codigo en linea | `` `codigo` `` |
| Bloque de codigo | Tres comillas invertidas |
| Lista | `- Elemento` |
| Lista numerada | `1. Elemento` |
| Tarea | `- [ ] Tarea` |
| Cita | `> Texto` |
| Enlace | `[Texto](url)` |
| Imagen | `![Alt](ruta)` |
| Linea horizontal | `---` |
| Enlace wiki | `[[Nota]]` |
| Enlace wiki con texto | `[[Nota\|Texto]]` |
| Etiqueta | `#etiqueta` |
