# Versionado de código (Control de Versiones)

Un **Sistema de Control de Versiones (VCS)** registra cada cambio realizado en los archivos de un proyecto a lo largo del tiempo. Permite ver qué se modificó, quién lo hizo, cuándo ocurrió y volver a versiones anteriores si algo falla.

En la práctica, funciona como la **memoria técnica del equipo**: no es un simple *backup*, sino un diario de decisiones que mantiene la **trazabilidad** entre lo que se pidió, el código que se escribió y lo que se verificó.

#### Git vs. GitHub

* **Git (local):** es un sistema de control de versiones distribuido, gratuito y *open source* que corre en tu computadora y guarda el historial completo de cambios.
* **GitHub (remoto):** es un servidor Git en la red donde se hospedan repositorios para tener respaldo y colaborar con otras personas sobre el mismo proyecto.

#### Cómo funciona el flujo básico

1. **Tres zonas locales:** editás archivos en el **Directorio de Trabajo** (*Working Directory*), seleccionás qué querés guardar en el **Área de Preparación** (*Staging Area* con `git add`) y confirmás la versión en el **Repositorio** (con `git commit`).
2. **Commits:** cada confirmación guarda tu identidad y un mensaje que explica qué y por qué se cambió.
3. **Ramas (** **branches** **):** son líneas de tiempo independientes para desarrollar funciones, corregir errores o hacer pruebas sin romper la rama principal; cuando terminás, se fusionan (`git merge`).

---

# Comandos de Git y GitHub

## 1. Flujo básico y manejo de archivos locales

| Comando | Acción |
| :--- | :--- |
| `git init` | Inicializa un nuevo repositorio local de Git en el directorio actual. |
| `git status` | Muestra el estado del repositorio (archivos sin seguimiento, modificados o preparados para confirmar). |
| `git add [filename]` | Agrega un archivo específico al seguimiento de Git y lo pasa al área de preparación (*Staging Area*). |
| `git add` | Prepara cambios modificados en el área de preparación antes de confirmar (también marca conflictos como resueltos). |
| `git commit -m "mensaje"` | Confirma los cambios preparados y los guarda en el historial del repositorio con un mensaje descriptivo. |
| `git log` | Muestra el historial de confirmaciones registradas (hash, autor, fecha y mensaje). |
| `git diff` | Muestra las diferencias entre el directorio de trabajo y la última versión confirmada. |
| `git diff HEAD <archivo>` | Compara el estado actual de un archivo específico contra el último commit (`HEAD`). |

## 2. Repositorios remotos y GitHub

| Comando | Acción |
| :--- | :--- |
| `git clone [url]` | Descarga y copia un repositorio remoto existente en la máquina local. |
| `git remote` | Lista los nombres de los repositorios remotos configurados (por ejemplo, `origin`). |
| `git remote -v` | Lista los repositorios remotos configurados junto con sus URLs. |
| `git remote add [nombre] [url]` | Vincula un nuevo repositorio remoto con un alias (por ejemplo, `origin`). |
| `git remote rm [nombre]` | Elimina la configuración de un repositorio remoto del proyecto local. |
| `git push [nombre-remoto] [rama]` | Sube las confirmaciones locales a la rama indicada del repositorio remoto. |
| `git push -u <remote> <remote_branch>` | Sube la rama al remoto y establece el seguimiento (*tracking*) entre la rama local y la remota. |
| `git push -u <remote> <local_branch>:<remote_branch>` | Sube una rama local específica hacia una rama remota con otro nombre y configura el seguimiento. |
| `git pull [nombre-remoto] [rama]` | Descarga los cambios del repositorio remoto y los fusiona en la rama local actual. |
| `git branch -v` | Muestra las ramas locales con el hash y el mensaje de su último commit. |
| `git branch -vv` | Muestra las ramas locales junto con la rama remota a la que están vinculadas. |

## 3. Ramas (Branches) y fusiones

| Comando | Acción |
| :--- | :--- |
| `git branch` | Lista las ramas locales e indica con `*` la rama activa (`HEAD`). |
| `git branch <NAME>` | Crea una nueva rama local sin mover el puntero `HEAD` de la rama actual. |
| `git branch -M main` | Renombra la rama actual a `main`. |
| `git checkout <NAME>` | Cambia el puntero `HEAD` a la rama especificada para trabajar en ella. |
| `git checkout -b <NAME>` | Crea una nueva rama y cambia el puntero `HEAD` hacia ella en un solo paso. |
| `git branch -d <NAME>` | Elimina una rama local si sus cambios ya fueron fusionados. |
| `git branch -D <NAME>` | Fuerza el borrado de una rama local aunque tenga cambios sin fusionar. |
| `git branch --unset-upstream` | Desvincula el seguimiento de una rama local respecto a una rama remota eliminada. |
| `git merge <NAME>` | Fusiona los cambios de la rama `<NAME>` dentro de la rama activa actual. |
| `git merge --abort` | Cancela una fusión en curso cuando hay conflictos sin resolver. |

## 4. Deshacer cambios e historial

| Comando | Acción |
| :--- | :--- |
| `git commit --amend -m <mensaje>` | Sobreescribe el último commit para incorporar cambios preparados y cambiar su mensaje. |
| `git commit --amend --no-edit` | Incorpora los cambios preparados al último commit manteniendo el mensaje original. |
| `git restore <archivo>` | Descarta los cambios no confirmados de un archivo en el directorio de trabajo. |
| `git restore --staged <archivo>` | Quita un archivo del área de preparación y devuelve los cambios al directorio de trabajo. |
| `git checkout -- <archivo>` | Descarta los cambios no preparados de un archivo en el directorio de trabajo. |
| `git reset <HASH>` | Mueve el historial hacia atrás hasta el commit indicado, deshaciendo los commits posteriores. |
| `git reset HEAD~<N>` | Deshace los últimos `N` commits manteniendo las modificaciones en los archivos. |
| `git reset --soft` | Mueve el historial hacia atrás conservando los cambios de los commits eliminados en el área de preparación. |
| `git reset --mixed` | Opción por defecto de `reset`: conserva los cambios en el directorio de trabajo (sin preparar). |
| `git reset --hard` | Descarta por completo los commits eliminados y todas las modificaciones en el directorio de trabajo. |
| `git revert <HASH>` | Crea un nuevo commit que revierte los cambios de un commit anterior sin borrar el historial. |

## 5. Trabajo temporal (Stash)

| Comando | Acción |
| :--- | :--- |
| `git stash` | Guarda temporalmente los cambios no confirmados en una pila y limpia el directorio de trabajo. |
| `git stash save <comentario>` | Guarda los cambios temporales en el tope de la pila con un comentario identificador. |
| `git stash list` | Muestra el listado de todos los stashes guardados en la pila. |
| `git stash pop` | Aplica los cambios del último stash al directorio de trabajo y lo elimina de la pila. |
| `git stash apply <STASH>` | Aplica los cambios de un stash específico sin eliminarlo de la pila. |
| `git stash drop <STASH>` | Elimina de la lista el stash especificado. |

---

# Flujo de inicio rápido propuesto por GitHub

Al crear un repositorio vacío en GitHub, la plataforma ofrece dos secuencias de comandos en consola: una para inicializar un proyecto nuevo desde cero y otra para vincular un repositorio local ya existente. El primer comando (`echo`) pertenece a la terminal del sistema para crear el archivo inicial `README.md`, mientras que los siguientes configuran Git y envían la primera versión al servidor remoto:

```
echo "# tio-ejemplo-2021" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/FlorenciaRodriguez/tio-ejemplo-2021.git
git push -u origin main

```

Si el repositorio local ya existe y cuenta con historial, GitHub indica omitir la inicialización y ejecutar directamente la vinculación y el envío hacia la rama principal:

```
git remote add origin https://github.com/FlorenciaRodriguez/tio-ejemplo-2021.git
git branch -M main
git push -u origin main

```

En estas secuencias, `git branch -M main` renombra la rama actual a `main`, mientras que `origin` es el nombre convencional que Git utiliza por defecto para identificar al repositorio remoto principal.