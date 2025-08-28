# Domina Git: Stash, Diff, Tags y Más

## 📑 Tabla de Contenidos

1. [🗃 git stash: Guardar cambios no commitados temporalmente](https://github.com/ErMonV/git-and-github-guide/wiki/Otros%E2%80%90comandos%E2%80%90de%E2%80%90git/_edit#-git-stash-guardar-cambios-no-commitados-temporalmente)  
2. [🔍 git diff: Comparar cambios](https://github.com/ErMonV/git-and-github-guide/wiki/Otros%E2%80%90comandos%E2%80%90de%E2%80%90git/_edit#-git-diff-comparar-cambios)  
3. [🏷 git tag](https://github.com/ErMonV/git-and-github-guide/wiki/Otros%E2%80%90comandos%E2%80%90de%E2%80%90git/_edit#-git-tag)  
4. [🍒 git cherry-pick](https://github.com/ErMonV/git-and-github-guide/wiki/Otros%E2%80%90comandos%E2%80%90de%E2%80%90git/_edit#-git-cherry-pick)  
5. [🔄 git rebase](https://github.com/ErMonV/git-and-github-guide/wiki/Otros%E2%80%90comandos%E2%80%90de%E2%80%90git/_edit#-git-rebase)  
6. [🚫 Ignorar archivos (.gitignore)](https://github.com/ErMonV/git-and-github-guide/wiki/Otros%E2%80%90comandos%E2%80%90de%E2%80%90git/_edit#-ignorar-archivos-gitignore)  
7. [🌳 Historial gráfico de commits](https://github.com/ErMonV/git-and-github-guide/wiki/Otros%E2%80%90comandos%E2%80%90de%E2%80%90git/_edit#-historial-gr%C3%A1fico-de-commits)

---

## 🗃 git stash: Guardar cambios no commitados temporalmente

### ¿Para Qué Sirve?
`git stash` es un comando de Git que **guarda temporalmente cambios no commitados** (tanto en el _Working Directory_ como en el _Staging Area_) para que puedas limpiar tu directorio de trabajo sin perder tu progreso.

Es especialmente útil cuando:

1. **Necesitas cambiar de rama rápidamente** pero tienes cambios sin commitear que no quieres perder.
    
2. **Debes hacer un pull/merge/fetch** y Git te dice _"Cambios locales serían sobrescritos"_.
    
3. **Quieres probar algo temporalmente** sin afectar tu trabajo actual.

```bash
git stash                    # Guarda cambios (incluyendo aquellos en el Staging Area)
git stash -u                 # Guarda cambios + archivos no trackeados
git stash -m "Mensaje"       # Guarda con mensaje descriptivo

git stash list               # Lista todos los stashes
git stash show               # Muestra cambios del último stash
git stash show -p            # Muestra cambios en formato patch

git stash apply              # Aplica el último stash (sin borrar)
git stash pop                # Aplica y ELIMINA el último stash
git stash apply stash@{1}    # Aplica un stash específico (sin borrarlo)

git stash drop stash@{0}     # Borra un stash específico
git stash clear              # Borra TODOS los stashes
```

**💡 Al aplicar un stash (`git stash apply` o `git stash apply`), Git recrea los cambios. Si el stash incluye cambios que fueron previamente stageados (`git add`), `git stash apply` intentará preservar ese estado de staging. Este proceso puede abrir el editor si es necesario crear un commit durante la resolución de conflictos.**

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

❗❗❗ _El stash NO va sobre ninguna rama. El stash existe en un "espacio especial" de Git._

❗❗❗ _El stash se guarda en refs/stash (no en refs/heads/nombre-rama como las ramas)._

❗❗❗ _Los commits del stash no pertenecen a ninguna rama. No son parte de la historia de ningún branch. Son commits "flotantes" que solo existen por la referencia refs/stash._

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

## 🔍 git diff: Comparar cambios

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

## 🏷 git tag

### ¿Para Qué Sirve?

Los **tags** en Git son **marcadores estáticos** que se usan para señalar puntos importantes en el historial de commits.
Permiten:

1. **Marcar releases/lanzamientos**
    
    - Ejemplo: `v1.2.0` (versión estable), `beta-0.9` (versión de prueba).
        
    - _Los tags son la forma estándar de gestionar versiones en proyectos_.
        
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

## 🍒 git cherry-pick

### ¿Para Qué Sirve?

`git cherry-pick` permite **traer uno o varios commits específicos de otra rama** y aplicarlos en la rama actual.  
A diferencia de `merge` o `rebase`, no integra toda la historia: solo **copias commits puntuales** que te interesan.

Casos típicos de uso:

1. **Corregir un bug en otra rama**  
    → El fix está en `develop`, pero también lo necesitas en `main`.
    
2. **Reutilizar una mejora**  
    → Un commit hecho en una feature branch también es útil en otra.
    
3. **Evitar merges grandes**  
    → Tomas solo los cambios necesarios, no todo el historial.

### Ejemplo básico

```bash
# Estar en la rama destino
git checkout main

# Aplicar un commit específico de otra rama
git cherry-pick abc1234
```

Esto copiará el commit `abc1234` (de cualquier rama) y lo aplicará como **un nuevo commit** en tu rama actual.

### Casos prácticos

- **Varios commits a la vez:**
    

```bash
git cherry-pick hash1 hash2 hash3
```

- **Rango de commits:**
    

```bash
git cherry-pick A..B   # Toma commits desde A (excluido) hasta B (incluido)
git cherry-pick A^..B  # Incluye A también
```

### ⚠️ Conflictos en Cherry-pick

Al igual que con `merge` o `stash apply`, pueden aparecer conflictos si el commit modificado toca las mismas partes de código que tu rama actual.

Flujo de resolución:

```bash
# Git avisa de los conflictos y entonces:
# 1. Procede a editar archivos y resolverlos
# 2. Marcarlos como resueltos
git add nombre-del-archivo

# 3. Continuar el cherry-pick
git cherry-pick --continue

# Si quieres abortar el proceso
git cherry-pick --abort
```

💡 **Nota**: El paso `git cherry-pick --continue` abrirá el editor para confirmar el mensaje del nuevo commit. Si deseas aceptar el mensaje por defecto, simplemente guarda y cierra el editor.

### Diferencia con merge/rebase

- `merge`: Trae **todo el historial** de otra rama.
    
- `rebase`: Reescribe una rama sobre otra (muchos commits).
    
- `cherry-pick`: Copia **solo commits puntuales**.

### Pro tip

Puedes usar `-x` para que el mensaje de commit incluya la referencia al commit original (útil para auditoría):

```bash
git cherry-pick -x abc1234
# Mensaje generado: "commit ... (cherry picked from commit abc1234)"
```

---

## 🔄 git rebase

### ¿Para qué sirve?

`git rebase` **reaplica** una secuencia de commits sobre otra base.  
En lugar de crear un _merge commit_, reescribe la historia para que parezca lineal.

**Cuándo usarlo:**

- Mantener una historia limpia y lineal (especialmente en ramas de feature).
    
- Actualizar tu feature con los últimos cambios de `main` sin generar merges.
    
- Combinar (squash) varios commits “ruidosos” en uno más significativo.

### Rebase vs Merge (idea general)

- **merge**: conserva la historia tal cual, añade un _merge commit_.
    
- **rebase**: reescribe la historia, “como si” hubieras partido de la base nueva desde el inicio.
    
#### Diagrama comparativo

```mermaid
gitGraph
  commit id: "A"
  commit id: "B"
  branch feature
  checkout feature
  commit id: "f1"
  commit id: "f2"
  checkout main
  commit id: "C"
  %% MERGE: crea un commit de merge
  merge feature tag: "merge"
```

```mermaid
gitGraph
  commit id: "A"
  commit id: "B"
  commit id: "C"
  branch feature
  checkout feature
  commit id: "f1'"
  commit id: "f2'"
  %% REBASE: reescribe f1,f2 sobre C (historia lineal)
  %%  Los commits originales `f1` y `f2` quedan huérfanos (pero no se muestran en el gráfico) porque `feature` ahora apunta a sus nuevas copias (`f1'`, `f2'`). Ahora la rama `feature` parece haber nacido después de `C`. 
```

### Rebase básico (actualizar una feature desde main)

```bash
# Estar en la rama feature
git checkout feature

# Reaplicar commits de feature encima de main
git rebase main
```

**Qué pasa:** Git toma tus commits de `feature` y los vuelve a aplicar “encima” del último commit de `main`.

### Conflictos durante rebase

Si hay conflictos:

```bash
# 1) Edita archivos y resuélvelos
git add archivos-resueltos

# 2) Continúa el rebase
git rebase --continue

# Para saltar un commit problemático
git rebase --skip

# Para abortar y volver al estado anterior
git rebase --abort
```

### Rebase de un rango específico (`--onto`)

Cuando quieres mover **solo un subconjunto de commits** de una rama a otra base (sin traer todo), usa `--onto`.

```bash
git rebase --onto nueva-base upstream rama
```

- **upstream**: límite inferior del rango (lo _excluido_). Es decir, hasta dónde corto.
    
- **rama**: la rama cuyos commits (alcanzables desde `rama` pero **no** desde `upstream`) se re-aplicarán. Es decir, qué rama contiene los commits a mover.
    
- **nueva-base**: dónde se re-aplican esos commits.
    
En la práctica, el rango que se re-aplica es **`upstream.. rama`** (excluye `upstream`, incluye lo que está en `rama`).

👉 Traducción al español:  
**“Toma los commits de `rama` que están después del commit `upstream` y pégalos encima de `nueva-base`”**.
    
### Ejemplo 1

#### 1) Estado inicial

```mermaid
gitGraph
  commit id:"A"
  commit id:"x1"
  commit id:"B"
  branch exp
  checkout exp
  commit id:"e1"
  commit id:"e2" tag:"exp"
  checkout main
  commit id:"M1"
  commit id:"M2" tag:"main"
```

👉 Observa que:

- Aquí `exp` nació en `B` y avanzó con dos commits (`e1`, `e2`).  
- `main` avanzó hasta `M2`.  
- Queremos **cortar después de `B`** y solo llevar `e1` y `e2` a `main`.

#### 2) Comando

```bash
# Opción A: operando sobre la rama nombrada (sin cambiar de HEAD)
git rebase --onto main B exp

# Opción B: haciendo checkout a exp y usando la forma de 2 argumentos
git checkout exp
git rebase --onto main B
```

👉 Traducción al español:  
**“Toma los commits de `exp` que están después del commit `B` y pégalos encima de `main`”**.

#### 3) Estado después del rebase

```mermaid
gitGraph
  commit id:"A"
  commit id:"x1"
  commit id:"B"
  checkout main
  commit id:"M1"
  commit id:"M2" tag:"main"
  branch exp
  checkout exp
  commit id:"e1'"
  commit id:"e2'" tag:"exp"
```

Los commits originales `e1`, `e2` quedan fuera del camino (no referenciados por ninguna rama), pero puedes verlos en `reflog` si los necesitas.

👉 Observa que:

- `exp` ahora apunta a las copias nuevas `e1'`, `e2'` basadas en `M2`.
- `main` **no** se mueve.
- Los commits originales `e1`, `e2` quedan fuera del camino (no referenciados por ninguna rama), pero puedes verlos en `reflog` si los necesitas.

El flujo del ejemplo 1 luce igual a un **rebase normal**. Para que se aprecie la **potencia real de `--onto`**, lo ideal es mostrar un caso donde cortas una parte intermedia de la rama y dejas commits atrás.

#### 4) (Opcional) Adelantar `main` con fast-forward

```bash
git checkout main
git merge --ff-only exp
```

Resultado (historia lineal compartida):

```mermaid
gitGraph
  commit id:"A"
  commit id:"x1"
  commit id:"B"
  commit id:"M1"
  commit id:"M2"
  commit id:"e1'" 
  commit id:"e2'" tag:"main, exp"

```

### Ejemplo 2

#### 1) Estado inicial

```mermaid
gitGraph
  commit id:"A"
  commit id:"B"
  branch exp
  checkout exp
  commit id:"e1"
  commit id:"e2"
  commit id:"e3" tag:"exp"
  checkout main
  commit id:"M1"
  commit id:"M2" tag:"main"
```

👉 Observa que:

- Aquí `exp` nació en `B` y avanzó con tres commits (`e1`, `e2`, `e3`).  
- `main` avanzó hasta `M2`.  
- Queremos **cortar después de `e1`** y solo llevar `e2`, `e3` a `main`.

#### 2) Comando

```bash
# Opción A: operando sobre la rama nombrada (sin cambiar de HEAD)
git rebase --onto main e1 exp
```

👉 Traducción al español:  
**“Toma los commits de `exp` que están después del commit `e1` (o sea `e2`, `e3`) y pégalos encima de `main`”**.

#### 3) Estado después del rebase

```mermaid
gitGraph
  commit id:"A"
  commit id:"B"
  branch exp
  checkout exp
  commit id:"e1" tag:"(e1 sigue en exp antiguo)"
  checkout main
  commit id:"M1"
  commit id:"M2" tag:"main"
  branch expNew
  checkout expNew
  commit id:"e2'"
  commit id:"e3'" tag:"exp"
```

👉 Observa que:

- `e1` se quedó en el pasado (no se movió).
    
- `exp` ahora apunta a las nuevas copias `e2'`, `e3'` basadas en `M2`.

- Los commits originales `e2`, `e3` quedan fuera del camino (no referenciados por ninguna rama), pero puedes verlos en `reflog` si los necesitas.
    
- Esto **no es posible con un rebase normal**; solo con `--onto` puedes cortar la historia a partir de un commit intermedio.

### Más sobre rebase

#### Rebase interactivo (limpiar historia)

Útil para **reordenar**, **squashear** o **editar** mensajes antes de publicar.

```bash
# Reescribir los últimos 5 commits de tu rama actual
git rebase -i HEAD~5
```

💡 Se abrirá tu editor de texto configurado (Vim, Nano, VSCode, etc.). Verás una lista de commits y acciones como:

- `pick` (usar tal cual)
    
- `reword` (cambiar mensaje)
    
- `edit` (pausar para modificar contenido)
    
- `squash` (combinar commit con el anterior y juntar mensajes)
    
- `fixup` (combinar y descartar mensaje)

Si usas reword o edit, Git te abrirá el editor nuevamente para que escribas los nuevos mensajes.

Para abortar el rebase interactivo sin hacer cambios, simplemente cierra el editor sin guardar (en Vim, con :q!).    

**Tip (auto-squash):**

```bash
# Marca commits como fixup/squash en sus mensajes (e.g., "fixup!: Ajuste X")
git rebase -i --autosquash HEAD~5
```

#### Mantener tu fork/feature actualizado con `pull --rebase`

Evita _merge commits_ automáticos al sincronizar:

```bash
# Config global: que 'git pull' haga rebase por defecto
git config --global pull.rebase true

# O por comando puntual
git pull --rebase
```

#### Integración con `cherry-pick`

- Usa `rebase -i` para ordenar/depurar commits y `cherry-pick` para traer fixes específicos.
    
- `rebase` te ayuda a **limpiar secuencias**; `cherry-pick` te ayuda a **traer commits puntuales**.

### Buenas prácticas y seguridad

- **No reescribas historia publicada** (commits ya _pusheados_ y usados por otros).  Si necesitas hacerlo, coordina con el equipo o usa `--force-with-lease` al empujar:
    
    ```bash
    git push --force-with-lease
    ```
    
- Para ramas locales de trabajo, `rebase` es ideal para mantener un historial claro.
    
- Si algo sale mal: **`git reflog`** te permite recuperar estados anteriores.
    
    ```bash
    git reflog          # Encuentra el estado previo al rebase
    git reset --hard <hash_anterior>
    ```

### Mini cheat-sheet de rebase

```bash
# Rebase simple de tu rama sobre main
git checkout feature && git rebase main

# Rebase interactivo (limpieza)
git rebase -i HEAD~N
git rebase -i --autosquash HEAD~N

# Resolver conflictos
git rebase --continue
git rebase --skip
git rebase --abort

# Rebase de un rango sobre otra base
git rebase --onto nueva-base upstream rama

# Pull sin merge commits
git pull --rebase
```

---

## 🚫 Ignorar archivos (.gitignore)

Consulta la [Lista oficial de plantillas por lenguaje en GitHub](https://github.com/github/gitignore).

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

## 🌳 Historial gráfico de commits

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