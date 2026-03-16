# 🧠 Git — Todo lo que necesitas saber

> Guía completa de Git en español, desde cero hasta nivel avanzado.  
> Creado por **Blake Dev | Nayeli Paitan** 💜👨🏻‍💻

---

## 📋 Tabla de contenidos

1. [¿Qué es Git?](#-qué-es-git)
2. [Instalación](#-instalación)
3. [Configuración inicial](#-configuración-inicial)
4. [Conceptos clave](#-conceptos-clave)
5. [Comandos esenciales](#-comandos-esenciales)
6. [Trabajando con ramas](#-trabajando-con-ramas)
7. [Repositorios remotos](#-repositorios-remotos)
8. [Flujo de trabajo profesional](#-flujo-de-trabajo-profesional)
9. [Deshacer cambios](#-deshacer-cambios)
10. [Git stash](#-git-stash)
11. [Etiquetas (Tags)](#-etiquetas-tags)
12. [Reescribir historial](#-reescribir-historial)
13. [Resolución de conflictos](#-resolución-de-conflictos)
14. [Archivo .gitignore](#-archivo-gitignore)
15. [Alias útiles](#-alias-útiles)
16. [Git con SSH](#-git-con-ssh)
17. [Buenas prácticas](#-buenas-prácticas)
18. [Hoja de referencia rápida](#-hoja-de-referencia-rápida)

---

## 🔍 ¿Qué es Git?

Git es un **sistema de control de versiones distribuido** creado por Linus Torvalds en 2005. Permite registrar los cambios en tu código a lo largo del tiempo, colaborar con otros desarrolladores y volver a cualquier versión anterior.

### Git vs GitHub

| | Git | GitHub |
|---|---|---|
| **Qué es** | Herramienta local | Plataforma en la nube |
| **Corre en** | Tu computadora | Internet |
| **Para qué** | Gestionar versiones | Alojar y colaborar |
| **Precio** | Gratis y open source | Freemium |

> **Analogía:** Git es como el motor de un auto, GitHub es la autopista donde circula.

---

## 📦 Instalación

### Linux (Debian/Ubuntu)
```bash
sudo apt update
sudo apt install git
```

### macOS
```bash
brew install git
# Si no tienes Homebrew: https://brew.sh
```

### Windows
Descarga el instalador en: https://git-scm.com/download/win

### Verificar instalación
```bash
git --version
# git version 2.47.0
```

---

## ⚙️ Configuración inicial

Antes de tu primer commit, configura tu identidad. Git la usa para identificar quién hizo cada cambio.

```bash
# Tu nombre (aparece en cada commit)
git config --global user.name "Tu Nombre"

# Tu email (debe coincidir con el de GitHub)
git config --global user.email "tuemail@email.com"

# Editor por defecto (VS Code recomendado)
git config --global core.editor "code --wait"

# Nombre de rama principal por defecto
git config --global init.defaultBranch main

# Ver toda la configuración
git config --list

# Ver un valor específico
git config user.name
```

> Las opciones `--global` aplican a todos tus proyectos. Usa `--local` para configurar solo el proyecto actual.

---

## 🧩 Conceptos clave

### Los 3 estados de un archivo

```
Working Directory  →  Staging Area  →  Repository
  (modificado)          (preparado)      (guardado)
       │                    │                │
   git add             git commit         historial
```

| Estado | Descripción |
|--------|-------------|
| **Untracked** | Git no lo conoce todavía |
| **Modified** | Tiene cambios sin preparar |
| **Staged** | Preparado para el próximo commit |
| **Committed** | Guardado en el historial |

### El archivo .git
Al ejecutar `git init`, se crea una carpeta oculta `.git` que contiene todo el historial, configuración y metadatos del repositorio. **Nunca la elimines manualmente.**

### SHA-1 / Hash
Cada commit tiene un identificador único de 40 caracteres hexadecimales (ej: `a1b2c3d4e5f6...`). Puedes usar los primeros 7 caracteres en la mayoría de los comandos.

---

## 🛠️ Comandos esenciales

### Inicializar un repositorio

```bash
# Crear repo desde cero
mkdir mi-proyecto
cd mi-proyecto
git init

# Clonar un repo existente
git clone https://github.com/usuario/repositorio.git

# Clonar en una carpeta con nombre diferente
git clone https://github.com/usuario/repo.git mi-carpeta
```

### Ver estado

```bash
# Estado completo
git status

# Estado compacto
git status -s
# M  = modified | A = added | ?? = untracked
```

### Preparar cambios (Staging)

```bash
# Agregar un archivo específico
git add archivo.html

# Agregar todos los archivos .css
git add *.css

# Agregar todo
git add .

# Agregar de forma interactiva (seleccionar partes)
git add -p

# Quitar un archivo del staging (sin perder cambios)
git restore --staged archivo.html
```

### Guardar cambios (Commit)

```bash
# Commit con mensaje en línea
git commit -m "feat: agrega formulario de login"

# Agregar y commitear en un paso (solo archivos ya rastreados)
git commit -am "fix: corrige bug en navbar"

# Abrir editor para mensaje largo
git commit

# Modificar el último commit (¡solo si no lo has subido!)
git commit --amend -m "mensaje corregido"
```

#### Formato recomendado para mensajes (Conventional Commits)

```
tipo(alcance): descripción corta

Descripción larga opcional.

Closes #123
```

| Prefijo | Cuándo usarlo |
|---------|---------------|
| `feat` | Nueva funcionalidad |
| `fix` | Corrección de bug |
| `docs` | Solo documentación |
| `style` | Formato, espacios (sin cambio de lógica) |
| `refactor` | Refactorización sin feat ni fix |
| `test` | Agregar o modificar tests |
| `chore` | Tareas de mantenimiento |

### Ver historial

```bash
# Historial completo
git log

# Una línea por commit
git log --oneline

# Con diagrama de ramas
git log --oneline --graph --all

# Últimos N commits
git log -5

# Ver cambios de cada commit
git log -p

# Buscar por autor
git log --author="Juan"

# Buscar por mensaje
git log --grep="login"

# Entre fechas
git log --after="2024-01-01" --before="2024-12-31"
```

### Ver diferencias

```bash
# Cambios no preparados (working dir vs staging)
git diff

# Cambios preparados (staging vs último commit)
git diff --staged

# Diferencia entre dos commits
git diff abc1234 def5678

# Diferencia entre ramas
git diff main feature/login
```

---

## 🌿 Trabajando con ramas

Las ramas permiten trabajar en paralelo sin afectar el código principal.

### Comandos de ramas

```bash
# Ver ramas locales
git branch

# Ver ramas locales y remotas
git branch -a

# Crear una rama
git branch feature/login

# Cambiar a una rama
git checkout feature/login

# Crear y cambiar en un paso (forma moderna)
git switch -c feature/login

# Cambiar a rama existente (forma moderna)
git switch main

# Eliminar rama (solo si ya fue mergeada)
git branch -d feature/login

# Eliminar rama forzado
git branch -D feature/login

# Renombrar rama actual
git branch -m nuevo-nombre
```

### Fusionar ramas (Merge)

```bash
# Estando en main, fusionar feature/login
git switch main
git merge feature/login

# Merge sin fast-forward (crea commit de merge siempre)
git merge --no-ff feature/login

# Abortar un merge en conflicto
git merge --abort
```

### Rebase

```bash
# Rebase de feature sobre main (reescribe historial)
git switch feature/login
git rebase main

# Rebase interactivo (últimos 3 commits)
git rebase -i HEAD~3

# Abortar rebase
git rebase --abort

# Continuar después de resolver conflicto
git rebase --continue
```

> **⚠️ Regla de oro:** Nunca hagas rebase de ramas públicas/compartidas. Solo en ramas locales propias.

---

## 🌐 Repositorios remotos

### Gestionar remotos

```bash
# Ver remotos configurados
git remote -v

# Agregar un remoto
git remote add origin https://github.com/usuario/repo.git

# Cambiar URL de un remoto
git remote set-url origin https://github.com/usuario/nuevo-repo.git

# Eliminar un remoto
git remote remove origin
```

### Subir y bajar cambios

```bash
# Subir rama al remoto (primera vez)
git push -u origin main

# Subir cambios (después del -u)
git push

# Subir rama nueva
git push origin feature/login

# Bajar cambios (fetch + merge)
git pull

# Solo descargar sin fusionar
git fetch origin

# Bajar y hacer rebase en lugar de merge
git pull --rebase

# Eliminar rama remota
git push origin --delete feature/login
```

### Clonar con profundidad

```bash
# Clonar solo el último commit (más rápido)
git clone --depth 1 https://github.com/usuario/repo.git
```

---

## 🔄 Flujo de trabajo profesional

### Git Flow (el más usado en equipos)

```
main          ←── producción estable
  └── develop ←── integración de features
        ├── feature/login
        ├── feature/dashboard
        └── hotfix/bug-critico
```

```bash
# 1. Crear rama desde develop
git switch develop
git switch -c feature/nueva-funcionalidad

# 2. Trabajar y commitear
git add .
git commit -m "feat: implementa autenticación"

# 3. Actualizar con develop antes de merge
git fetch origin
git rebase origin/develop

# 4. Push y abrir Pull Request en GitHub
git push origin feature/nueva-funcionalidad
```

### GitHub Flow (más simple, para CI/CD)

```bash
# 1. Crea rama desde main
git switch -c feature/mi-feature

# 2. Commits
git commit -m "feat: ..."

# 3. Push y abre PR
git push origin feature/mi-feature

# 4. Review → merge → delete branch
```

---

## ↩️ Deshacer cambios

```bash
# Descartar cambios en working directory (¡irreversible!)
git restore archivo.html

# Descartar TODOS los cambios no guardados
git restore .

# Quitar del staging (sin perder cambios)
git restore --staged archivo.html

# Revertir un commit (crea un nuevo commit que deshace)
git revert abc1234

# Mover HEAD hacia atrás (¡peligroso en remoto!)
git reset --soft HEAD~1   # deshace commit, mantiene staging
git reset --mixed HEAD~1  # deshace commit y staging (default)
git reset --hard HEAD~1   # deshace todo (¡IRREVERSIBLE!)

# Recuperar commits "perdidos" con reset --hard
git reflog                 # ver historial de movimientos de HEAD
git reset --hard abc1234  # volver al commit deseado
```

> **Diferencia clave:**
> - `git revert` → seguro para ramas compartidas (no reescribe historial)
> - `git reset` → solo para ramas locales (reescribe historial)

---

## 📦 Git stash

Guarda cambios temporalmente sin hacer commit.

```bash
# Guardar cambios actuales
git stash

# Guardar con descripción
git stash push -m "trabajo en progreso: login"

# Ver lista de stashes
git stash list

# Aplicar el último stash (lo mantiene en la lista)
git stash apply

# Aplicar y eliminar de la lista
git stash pop

# Aplicar un stash específico
git stash apply stash@{2}

# Eliminar un stash
git stash drop stash@{0}

# Eliminar todos los stashes
git stash clear

# Ver contenido de un stash
git stash show -p stash@{0}
```

---

## 🏷️ Etiquetas (Tags)

Usadas para marcar versiones de lanzamiento.

```bash
# Tag ligero
git tag v1.0.0

# Tag anotado (recomendado, incluye metadata)
git tag -a v1.0.0 -m "Primera versión estable"

# Tag en un commit específico
git tag -a v0.9.0 abc1234

# Ver todos los tags
git tag

# Ver detalles de un tag
git show v1.0.0

# Subir un tag al remoto
git push origin v1.0.0

# Subir todos los tags
git push origin --tags

# Eliminar tag local
git tag -d v1.0.0

# Eliminar tag remoto
git push origin --delete v1.0.0
```

---

## 📝 Reescribir historial

> ⚠️ **Solo en ramas locales que no has subido.**

```bash
# Modificar el último commit
git commit --amend

# Rebase interactivo (últimos 3 commits)
git rebase -i HEAD~3
```

En el editor interactivo puedes usar:

| Acción | Descripción |
|--------|-------------|
| `pick` | Mantener el commit tal cual |
| `reword` | Cambiar el mensaje |
| `edit` | Pausar para editar el commit |
| `squash` | Combinar con el commit anterior |
| `fixup` | Como squash pero descarta el mensaje |
| `drop` | Eliminar el commit |

---

## ⚔️ Resolución de conflictos

Ocurren cuando dos ramas modificaron la misma línea de un archivo.

### Cómo se ve un conflicto

```
<<<<<<< HEAD (tus cambios)
const color = "azul";
=======
const color = "rojo";
>>>>>>> feature/colores (cambios entrantes)
```

### Pasos para resolver

```bash
# 1. Ver archivos en conflicto
git status

# 2. Abrir el archivo y editar manualmente
#    (elimina las marcas <<<, ===, >>> y deja el código correcto)

# 3. Marcar como resuelto
git add archivo-resuelto.js

# 4. Continuar el merge/rebase
git merge --continue
# o
git rebase --continue

# Usar herramienta visual
git mergetool
```

### Estrategias al hacer pull

```bash
# Usar merge (default)
git pull --no-rebase

# Usar rebase (historial más limpio)
git pull --rebase

# Solo fast-forward (falla si hay divergencia)
git pull --ff-only
```

---

## 🙈 Archivo .gitignore

Indica a Git qué archivos **no** debe rastrear.

```bash
# Crear .gitignore en la raíz del proyecto
touch .gitignore
```

### Ejemplos comunes

```gitignore
# Dependencias
node_modules/
vendor/

# Variables de entorno (¡nunca subas esto!)
.env
.env.local
.env.production

# Builds
dist/
build/
*.min.js

# Logs
*.log
logs/

# Sistema operativo
.DS_Store         # macOS
Thumbs.db         # Windows
desktop.ini

# IDEs
.vscode/
.idea/
*.swp

# Caché
.cache/
.parcel-cache/
```

```bash
# Verificar si un archivo está ignorado
git check-ignore -v archivo.log

# Forzar agregar un archivo ignorado (cuando realmente lo necesitas)
git add -f archivo-especial.log

# Si ya subiste archivos que ahora quieres ignorar
git rm --cached archivo.env
echo "archivo.env" >> .gitignore
git commit -m "chore: deja de rastrear .env"
```

> Genera `.gitignore` para tu stack en: https://gitignore.io

---

## ⚡ Alias útiles

Crea atajos para comandos largos.

```bash
# Configurar alias globales
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.sw switch
git config --global alias.br branch
git config --global alias.lg "log --oneline --graph --all --decorate"
git config --global alias.undo "reset --soft HEAD~1"
git config --global alias.unstage "restore --staged"
git config --global alias.last "log -1 HEAD"

# Uso
git st           # git status
git lg           # log bonito con gráfico
git undo         # deshace el último commit
git unstage .    # saca todo del staging
```

---

## 🔐 Git con SSH

Más seguro y cómodo que HTTPS (no pide contraseña).

```bash
# 1. Generar clave SSH
ssh-keygen -t ed25519 -C "tuemail@email.com"

# 2. Agregar al agente SSH
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

# 3. Copiar clave pública
cat ~/.ssh/id_ed25519.pub
# Pega este valor en GitHub → Settings → SSH Keys

# 4. Verificar conexión
ssh -T git@github.com
# Hi usuario! You've successfully authenticated.

# 5. Clonar con SSH (en lugar de HTTPS)
git clone git@github.com:usuario/repositorio.git

# Cambiar remote de HTTPS a SSH
git remote set-url origin git@github.com:usuario/repositorio.git
```

---

## ✅ Buenas prácticas

### ✔️ Haz esto

- Commits pequeños y frecuentes con un solo propósito
- Mensajes descriptivos siguiendo Conventional Commits
- Una rama por funcionalidad o bug
- Actualiza tu rama con `main` antes de hacer PR
- Usa `.gitignore` desde el inicio del proyecto
- Revisa con `git diff` antes de cada commit
- Protege la rama `main` con reglas en GitHub

### ✖️ Evita esto

- Commitear archivos `.env` o credenciales
- Usar mensajes como "fix", "cambios", "wip" sin contexto
- Hacer `git push --force` en ramas compartidas
- Commits gigantes con docenas de archivos cambiados
- Dejar ramas viejas sin eliminar
- Hacer `git reset --hard` sin entender las consecuencias

---

## 📌 Hoja de referencia rápida

```bash
# ═══ SETUP ═══════════════════════════════════════
git config --global user.name "Nombre"
git config --global user.email "email@email.com"

# ═══ INICIO ══════════════════════════════════════
git init                        # nuevo repo
git clone <url>                 # clonar repo

# ═══ CICLO BÁSICO ════════════════════════════════
git status                      # ver estado
git add .                       # preparar todo
git add <archivo>               # preparar archivo
git commit -m "mensaje"         # guardar

# ═══ HISTORIAL ════════════════════════════════════
git log --oneline --graph       # log visual
git diff                        # ver cambios
git show <hash>                 # ver commit

# ═══ RAMAS ════════════════════════════════════════
git branch                      # listar ramas
git switch -c <rama>            # crear y cambiar
git switch <rama>               # cambiar
git merge <rama>                # fusionar
git branch -d <rama>            # eliminar

# ═══ REMOTO ═══════════════════════════════════════
git remote add origin <url>     # agregar remoto
git push -u origin main         # subir primera vez
git push                        # subir cambios
git pull                        # bajar cambios
git fetch                       # solo descargar

# ═══ DESHACER ════════════════════════════════════
git restore <archivo>           # descartar cambios
git restore --staged <archivo>  # quitar del staging
git revert <hash>               # revertir commit
git reset --soft HEAD~1         # deshacer commit

# ═══ STASH ════════════════════════════════════════
git stash                       # guardar temp
git stash pop                   # recuperar

# ═══ TAGS ═════════════════════════════════════════
git tag -a v1.0.0 -m "v1.0.0"  # crear tag
git push origin --tags          # subir tags
```

---

## 📚 Recursos recomendados

| Recurso | URL |
|---------|-----|
| Documentación oficial | https://git-scm.com/doc |
| Pro Git (libro gratis) | https://git-scm.com/book/es/v2 |
| GitHub Skills | https://skills.github.com |
| Learn Git Branching | https://learngitbranching.js.org |
| Conventional Commits | https://conventionalcommits.org |
| Generador .gitignore | https://gitignore.io |

---

<div align="center">

Hecho con ❤️ por **Blake Dev | Nayeli Paitan** 💜👨🏻‍💻

¿Encontraste un error? Abre un issue o manda un PR.

</div>
