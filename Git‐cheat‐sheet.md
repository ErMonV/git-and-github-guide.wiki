FYI: [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf)

<details>
<summary>📥 INSTALLATION & GUIS</summary>

With platform specific installers for Git, GitHub also provides the ease of staying up-to-date with the latest releases of the command line tool while providing a graphical user interface for day-to-day interaction, review, and repository synchronization.

- **GitHub for Windows**  
  https://windows.github.com  
- **GitHub for Mac**  
  https://mac.github.com  

For Linux and Solaris platforms, the latest release is available on the official Git web site. 

- **Git for All Platforms**  
  http://git-scm.com  
</details>

---

<details>
<summary>⚙️ SETUP</summary>

Configuring user information used across all local repositories

`git config --global user.name "[firstname lastname]"`  
:red_circle: Set a name that is identifiable for credit when review version history  
:large_blue_circle: Establece un nombre identificable para crédito al revisar el historial de versiones

`git config --global user.email "[valid-email]"`  
:red_circle: Set an email address that will be associated with each history marker  
:large_blue_circle: Establece un correo electrónico asociado a cada marcador de historial

`git config --global color.ui auto`  
:red_circle: Set automatic command line coloring for Git for easy reviewing  
:large_blue_circle: Configura colores automáticos en la línea de comandos para facilitar la revisión
</details>

---

<details>
<summary>🚀 SETUP & INIT</summary>

Configuring user information, initializing and cloning repositories

`git init`  
:red_circle: Initialize an existing directory as a Git repository  
:large_blue_circle: Inicializa un directorio existente como repositorio Git

`git clone [url]`  
:red_circle: Retrieve an entire repository from a hosted location via URL  
:large_blue_circle: Obtiene un repositorio completo desde una ubicación alojada mediante URL
</details>

---

<details>
<summary>📸 STAGE & SNAPSHOT</summary>

Working with snapshots and the Git staging area

`git status`  
:red_circle: Show modified files in working directory, staged for your next commit  
:large_blue_circle: Muestra archivos modificados en el directorio de trabajo, preparados para el próximo commit

`git add [file]`  
:red_circle: Add a file as it looks now to your next commit (stage)  
:large_blue_circle: Añade un archivo en su estado actual al área de staging

`git reset [file]`  
:red_circle: Unstage a file while retaining the changes in working directory  
:large_blue_circle: Quita un archivo del área de staging manteniendo los cambios

`git diff`  
:red_circle: Diff of what is changed but not staged  
:large_blue_circle: Muestra diferencias de lo cambiado pero no preparado

`git diff --staged`  
:red_circle: Diff of what is staged but not yet committed  
:large_blue_circle: Muestra diferencias de lo preparado pero no confirmado

`git commit -m "[descriptive message]"`  
:red_circle: Commit your staged content as a new commit snapshot  
:large_blue_circle: Confirma los cambios preparados como un nuevo snapshot
</details>

---

<details>
<summary>🌿 BRANCH & MERGE</summary>

Isolating work in branches, changing context, and integrating changes

`git branch`  
:red_circle: List your branches. A * will appear next to the currently active branch  
:large_blue_circle: Lista tus ramas. Un * aparecerá junto a la rama activa actual

`git branch [branch-name]`  
:red_circle: Create a new branch at the current commit  
:large_blue_circle: Crea una nueva rama en el commit actual

`git checkout`  
:red_circle: Switch to another branch and check it out into your working directory  
:large_blue_circle: Cambia a otra rama y actualiza tu directorio de trabajo

`git merge [branch]`  
:red_circle: Merge the specified branch's history into the current one  
:large_blue_circle: Fusiona el historial de la rama especificada con la actual

`git log`  
:red_circle: Show all commits in the current branch's history  
:large_blue_circle: Muestra todos los commits en el historial de la rama actual
</details>

---

<details>
<summary>🔍 INSPECT & COMPARE</summary>

Examining logs, diffs and object information

`git log`  
:red_circle: Show the commit history for the currently active branch  
:large_blue_circle: Muestra el historial de commits para la rama activa actual

`git log branchB..branchA`  
:red_circle: Show the commits on branchA that are not on branchB  
:large_blue_circle: Muestra los commits en branchA que no están en branchB

`git log --follow [file]`  
:red_circle: Show the commits that changed file, even across renames  
:large_blue_circle: Muestra los commits que cambiaron un archivo, incluso renombres

`git diff branchB...branchA`  
:red_circle: Show the diff of what is in branchA that is not in branchB  
:large_blue_circle: Muestra diferencias entre lo que está en branchA y no en branchB

`git show [SHA]`  
:red_circle: Show any object in Git in human-readable format  
:large_blue_circle: Muestra cualquier objeto de Git en formato legible
</details>

---

<details>
<summary>🛤️ TRACKING PATH CHANGES</summary>

Versioning file removes and path changes

`git rm [file]`  
:red_circle: Delete the file from project and stage the removal for commit  
:large_blue_circle: Elimina el archivo del proyecto y prepara su eliminación

`git mv [existing-path] [new-path]`  
:red_circle: Change an existing file path and stage the move  
:large_blue_circle: Cambia la ruta de un archivo y prepara el movimiento

`git log --stat -M`  
:red_circle: Show all commit logs with indication of any paths that moved  
:large_blue_circle: Muestra todos los logs de commit indicando rutas movidas
</details>

---

<details>
<summary>🚫 IGNORING PATTERNS</summary>

Preventing unintentional staging or commiting of files

```
logs/
.notes
pattern/
```


:red_circle: Save a file with desired patterns as .gitignore with either direct string matches or wildcard globs.  
:large_blue_circle: Guarda un archivo con los patrones deseados como .gitignore usando coincidencias directas o comodines.

`git config --global core.excludesfile [file]`  
:red_circle: System wide ignore pattern for all local repositories  
:large_blue_circle: Patrón de ignorar para todos los repositorios locales
</details>

---

<details>
<summary>🔄 SHARE & UPDATE</summary>

Retrieving updates from another repository and updating local repos

`git remote add [alias] [url]`  
:red_circle: Add a git URL as an alias  
:large_blue_circle: Añade una URL de Git como alias

`git fetch [alias]`  
:red_circle: Fetch down all the branches from that Git remote  
:large_blue_circle: Obtiene todas las ramas del repositorio remoto

`git merge [alias]/[branch]`  
:red_circle: Merge a remote branch into your current branch to bring it up to date  
:large_blue_circle: Fusiona una rama remota con tu rama actual para actualizarla

`git push [alias] [branch]`  
:red_circle: Transmit local branch commits to the remote repository branch  
:large_blue_circle: Transmite commits locales a la rama del repositorio remoto

`git pull`  
:red_circle: Fetch and merge any commits from the tracking remote branch  
:large_blue_circle: Obtiene y fusiona commits de la rama remota rastreada
</details>

---

<details>
<summary>⏪ REWRITE HISTORY</summary>

Rewriting branches, updating commits and clearing history

`git rebase [branch]`  
:red_circle: Apply any commits of current branch ahead of specified one  
:large_blue_circle: Aplica commits de la rama actual sobre la rama especificada

`git reset --hard [commit]`  
:red_circle: Clear staging area, rewrite working tree from specified commit  
:large_blue_circle: Limpia el área de staging, reescribe el árbol de trabajo desde el commit especificado
</details>

---

<details>
<summary>📦 TEMPORARY COMMITS</summary>

Temporarily store modified, tracked files in order to change branches

`git stash`  
:red_circle: Save modified and staged changes  
:large_blue_circle: Guarda cambios modificados y preparados temporalmente

`git stash list`  
:red_circle: List stack-order of stashed file changes  
:large_blue_circle: Lista en orden de pila los cambios guardados

`git stash pop`  
:red_circle: Write working from top of stash stack  
:large_blue_circle: Recupera los cambios más recientes guardados

`git stash drop`  
:red_circle: Discard the changes from top of stash stack  
:large_blue_circle: Descarta los cambios más recientes guardados
</details>