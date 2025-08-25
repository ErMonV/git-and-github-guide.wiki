# Más Allá de lo Básico: Stash, Diff, Tags y Más

## Tabla de Contenidos

1. [git stash: Guardar cambios no commitados temporalmente](#git-stash-guardar-cambios-no-commiteados-temporalmente)
2. [git diff: Comparar cambios](#git-diff-comparar-cambios)
3. [git tag](#git-tag)
4. [Ignorar archivos (.gitignore)](#ignorar-archivos-gitignore)
5. [Historial gráfico de commits](#historial-gráfico-de-commits)

---

## git stash: Guardar cambios no commitados temporalmente

### ¿Para Qué Sirve?
`git stash` es un comando de Git que **guarda temporalmente cambios no commitados** (tanto en el _Working Directory_ como en el _Staging Area_) para que puedas limpiar tu directorio de trabajo sin perder tu progreso.

Es especialmente útil cuando:

1. **Necesitas cambiar de rama rápidamente** pero tienes cambios sin commitear que no quieres perder.
    
2. **Debes hacer un pull/merge/fetch** y Git te dice _"Cambios locales serían sobrescritos"_.
    
3. **Quieres probar algo temporalmente** sin afectar tu trabajo actual.

```bash
git stash                    # Guarda cambios (incluyendo staged)
git stash -u                 # Guarda cambios + archivos no trackeados
git stash -m "Mensaje"       # Guarda con mensaje descriptivo

git stash list               # Lista todos los stashes
git stash show               # Muestra cambios del último stash
git stash show -p            # Muestra cambios en formato patch

git stash apply              # Aplica el último stash (sin borrar)
git stash pop                # Aplica y ELIMINA el último stash
git stash apply stash@{1}    # Aplica un stash específico

git stash drop stash@{0}     # Borra un stash específico
git stash clear              # Borra TODOS los stashes
```

### ¿Cómo Funciona Internamente?

- Git guarda los cambios en una **pila (stack) temporal** donde cada stash se almacena como **dos commits especiales**:

    - Un commit para los cambios del _Working Directory_

    - Un commit para los cambios del _Staging Area_ (_index_)

- Estos commits se unen mediante un merge commit en la referencia `refs/stash`.
    
- Puedes tener **múltiples stashes** y recuperarlos cuando los necesites.

### Estructura interna del stash

Cuando ejecutas `git stash`, Git crea esta estructura:

```bash
*   abc123 (refs/stash) On [branch]: WIP on master: [mensaje]  <-- Merge commit que une ambos estados
|\  
| * def456 index on [branch]: [hash-commit] [mensaje]          <-- Estado del STAGING (cambios en staging area)
|/  
* d161f4c (HEAD -> [branch]) [mensaje]                         <-- Commit original
```

**Cómo funciona realmente**:

1. Git crea `def456`: Commit con solo los cambios del staging area.
   - NO es una rama nueva - es un commit normal cuyo padre es `d161f4c`.

2. Git crea `abc123`: Commit con todos los cambios del working directory (staged + unstaged).

3. Git establece la relación: Hace que `abc123` sea un merge commit que tiene como padres:

   - `def456` (commit del staging)

   - `d161f4c` (commit original)

4. Git actualiza la referencia. Apunta `refs/stash` al merge commit `abc123`.

El hecho de que Git distinga entre cambios staged y unstaged, permite que al aplicar el stash (`pop`/`apply`) Git sepa exactamente:

- Qué archivos deben volver al staging area

- Qué archivos deben volver al working directory.

**Los mensajes explicados**:

- refs/stash: Referencia especial donde Git guarda los stashes

- On [branch]: Indica desde qué rama se hizo el stash

- WIP: "Work In Progress" - Trabajo en progreso

- index on [branch]: Commit que preserva el estado del staging area

_❗❗❗ El stash NO va sobre ninguna rama. El stash existe en un "espacio especial" de Git._

_❗❗❗ El stash se guarda en refs/stash (no en refs/heads/nombre-rama como las ramas)._

_❗❗❗ Los commits del stash no pertenecen a ninguna rama. No son parte de la historia de ningún branch. Son commits "flotantes" que solo existen por la referencia refs/stash._

### ⚠️ Resolución de Conflictos al Aplicar Stash

Cuando aplicas un stash con `git stash pop` o `git stash apply`, pueden ocurrir conflictos si los cambios del stash entran en conflicto con el estado actual de tu código. Git no simplemente reemplaza lo que hay en el stash en tu working directory, sino que realmente ocurre un **merge implícito entre tres puntos**:

```bash
         COMMIT BASE     ← Punto común de partida (commit original desde el que se hizo el stash)
      /              \
     /                \
   STASH        COMMIT ACTUAL (Tu HEAD y working directory actual)
     \                /
      \              /
       MERGE RESULT ← El resultado que Git intenta crear. El conflicto ocurre aquí.
```

Git intenta fusionar automáticamente estos tres estados (BASE, STASH y ACTUAL). El conflicto se produce específicamente cuando los cambios en STASH y los cambios en ACTUAL modifican la misma parte de un archivo de maneras diferentes, partiendo ambas del mismo punto BASE. Git no puede decidir automáticamente qué cambios deben prevalecer, por lo que requiere una resolución manual.

**Flujo para resolver conflictos**:

1. **Git detecta conflictos** y te lo indica
2. **Resuelve manualmente** los archivos en conflicto (busca marcadores `<<<<<<<`, `=======`, `>>>>>>>`)
3. **Agrega los archivos resueltos** al staging area:

   ```bash
   git add <archivos-resueltos>
   ```
4. **Finaliza el proceso** con un commit:

   ```bash
   git commit -m "Resuelve conflictos del stash aplicado"
   ```

**Alternativas**:
- Si quieres abortar la operación:

  ```bash
  git merge --abort
  git reset --hard
  ```
- Para aplicar sin eliminar el stash (por si necesitas intentarlo de nuevo):

  ```bash
  git stash apply
  ```

---

## git diff: Comparar cambios

### ¿Para Qué Sirve?

`git diff` es una **herramienta de comparación** en Git que muestra las diferencias entre:  
- **Cambios en tu Working Directory** (archivos modificados pero no stageados).  
- **Cambios en el Staging Area** (archivos stageados con `git add` pero no commitados).  
- **Diferentes commits, ramas o tags**.

Esencialmente, **te ayuda a entender qué se modificó** antes de hacer `git add`, `git commit` o `git push`.

### 1. Ver cambios no stageados _(Working Directory vs Staging Area)_

```bash
git diff
```

- Muestra **qué líneas se agregaron (`+`) o quitaron (`-`)** en archivos modificados.
    
- Útil para revisar tus cambios antes de pasarlos al Staging Area (`git add`).

### 2. Ver cambios stageados _(Staging Area vs último commit)_

```bash
git diff --staged
```

- Compara los cambios a los que ya les hiciste `git add` con el último commit.
    
- Te ayuda a confirmar qué se incluirá en el próximo `git commit`.

### 3. Comparar entre commits o ramas

```bash
git diff commitA commitB    # Compara 2 commits específicos  
git diff main..feature     # Compara ramas 'main' y 'feature'  
git diff HEAD~2 HEAD       # Compara el commit actual con 2 commits atrás  
```

- Ideal para ver **qué cambió entre versiones o branches**.

### 4. Ver cambios en un archivo específico

```bash
git diff archivo.txt        # Cambios no stageados en ese archivo  
git diff --staged archivo.txt  # Cambios stageados en ese archivo   
```

---

## git tag

### ¿Para Qué Sirve?

Los **tags** en Git son **marcadores estáticos** que se usan para señalar puntos importantes en el historial de commits.
Permiten:

1. **Marcar releases/lanzamientos**
    
    - Ejemplo: `v1.2.0` (versión estable), `beta-0.9` (versión de prueba).
        
    - 📌 _Los tags son la forma estándar de gestionar versiones en proyectos_.
        
2. **Referenciar commits específicos de forma permanente**
    
    - Un tag siempre apuntará al mismo commit (a diferencia de las ramas, que avanzan).
        
    - Útil para volver a versiones anteriores sin depender de hashes de commits.
        
3. **Firmar versiones (con tags anotados)**
    
    - Permiten incluir metadatos: autor, fecha, mensaje y firma GPG (para seguridad).
        
4. **Integración con CI/CD y despliegues**
    
    - Muchas herramientas (GitHub Actions, Docker, etc.) usan tags para automatizar despliegues.

```bash
# Creación de tags:
git tag v1.0.0           # Tag ligero (sin metadatos)
git tag -a v1.0.0 -m "Versión estable inicial" -m "Detalles adicionales del release"  # Tag anotado (con mensaje, autor, fecha)

# Moverse a un tag (modo detached HEAD)
git checkout v1.0.0

# Crear rama desde un tag
git checkout -b nueva-rama v1.0.0

# Listar tags
git tag  # Muestra todos los tags
git show v2.1.0  # Inspeccionar un tag. Muestra detalles del commit y metadatos

# Subir tags al repositorio remoto
git push origin v2.1.0  # Sube un tag específico
git push --tags         # Sube TODOS los tags locales

# Borrar un tag
git tag -d v1.0.0          # Elimina tag localmente
git push origin --delete v1.0.0  # Elimina tag en remoto
```

---

## Ignorar archivos (.gitignore)

### ¿Qué es?  

El archivo **`.gitignore`** le indica a Git qué archivos o carpetas **no debe rastrear** ni incluir en los commits. Es esencial para evitar subir al repositorio archivos innecesarios o sensibles (como contraseñas, archivos temporales o dependencias).

### ¿Cómo Crear y Usar `.gitignore`?

1. **Crear el archivo**
   En la raíz de tu proyecto:
   Ejemplo de `.gitignore`:

   ```bash
   touch .gitignore  # Crea el archivo
   code .gitignore   # Ábrelo con VS Code (o usa nano/vim)
   ```

2. Reglas básicas de sintaxis:
   
|**Patrón**|**Ejemplo**|**Explicación**|
|---|---|---|
|`*.ext`|`*.log`|Ignora todos los archivos con esa extensión.|
|`nombre/`|`node_modules/`|Ignora toda la carpeta.|
|`!archivo`|`!config.env.example`|Excepción (no ignores este archivo).|
|`# Comentario`|`# Ignorar backups`|Líneas que Git no procesa.|

3. Ejemplo de contenido:

```plaintext
# Ignorar archivos de sistema
.DS_Store
Thumbs.db

# Ignorar dependencias y builds
node_modules/
dist/
*.exe

# Excepción: No ignorar este archivo de configuración ejemplo
!config.env.example

# Ignorar logs
*.log
```

### ¿Qué Tipos de Archivos Debes Ignorar?

- **Dependencias**: `node_modules/`, `vendor/`, `.venv/`.
    
- **Archivos generados**: `*.log`, `*.tmp`, `*.exe`.
    
- **Configuraciones locales**: `.env`, `secrets.json`.
    
- **Archivos de IDE/Editor**: `.vscode/`, `.idea/`.

### ⚠️ Errores Comunes y Soluciones

- **¿Git ya está rastreando un archivo?**  
    Primero elimínalo del repositorio:
    ```bash
    git rm --cached archivo.txt  # Lo quita de Git pero lo mantiene en disco
    ```

---

## Historial gráfico de commits

### ¿Para Qué Sirve?

El comando **`git log --graph`** muestra el historial de commits **en forma de árbol gráfico**, lo que permite visualizar claramente:  
- **Ramas (branches)** y cómo se dividen o fusionan.  
- **Merge commits** (uniones entre ramas).  
- **TAGS** (versiones marcadas).  
- **El orden cronológico** de los commits.

Es especialmente útil para **entender la estructura de un proyecto con múltiples ramas** y ver cómo evolucionó el código.

###  ¿Cuándo Usarlo?

1. **Antes de hacer `merge` o `rebase`** → Para ver cómo están relacionadas las ramas.
    
2. **Para depurar conflictos** → Entender qué cambios se fusionaron y cuándo.
    
3. **Auditar el historial** → Ver el flujo de trabajo del equipo.


```bash
git log --graph # Sintaxis básica. Muestra el historial gráfico

git log --graph --oneline # Muestra cada commit en una línea (más compacto).
git log --graph --all # Incluye todas las ramas (incluso las remotas si hay `fetch` previo).
git log --graph --decorate # Resalta ramas, tags y HEAD con colores.
git log --graph -n 10 # Limita a los últimos 10 commits.
git log --graph --author="Nombre" # Filtrar por autor

```

### Ejemplo visual de salida

```bash
git log --graph --oneline --all --decorate
```

```plaintext
*   a1b2c3d (HEAD -> main, origin/main) Merge branch 'feature/login'
|\  
| * d4e5f6g (feature/login) Add user authentication
| * e7f8h9i Update login form
|/  
* b2c3d4e Fix navbar bug
* c3d4e5f Initial commit
```

**Cómo Interpretarlo:**

- **`*`**: Representa un commit.
    
- **Líneas `|` o `\` / `/`**: Indican fusiones (merge) o ramificaciones (branch).
    
- **`(HEAD -> main)`**: Muestra la rama actual y su último commit.
    
- **`(origin/main)`**: La versión en el repositorio remoto.

### Alias
**Puedes utilizar alias útiles** para ahorrar tiempo (agregar esto al `~/.gitconfig`):

```bash
[alias]
    lg = log --graph --oneline --decorate --all
```

Luego se usa así:

```bash
git lg
```