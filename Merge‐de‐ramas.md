# Fusionar Cambios: git merge

## Tabla de Contenidos

1. [¿Qué es un Merge?](#1-qué-es-un-merge)
2. [Tipos de Merge](#2-tipos-de-merge)
   - 2.1 [Fast-Forward Merge](#a-fast-forward-merge)
   - 2.2 [Merge con Commit de Fusión](#b-merge-con-commit-de-fusión)
   - 2.3 [Merge con Conflictos](#c-merge-con-conflictos)
3. [El Flujo de Trabajo en Equipo: Centralizado vs Fork](#3-el-flujo-de-trabajo-en-equipo-centralizado-vs-fork)
4. [Pasos para Hacer un Merge Local](#4-pasos-para-hacer-un-merge-local-escenario-centralizado)
   - 4.1 [Actualizar rama local](#paso-1-actualiza-tu-rama-local)
   - 4.2 [Fusionar la rama](#paso-2-fusiona-la-rama-en-la-rama-actual)
   - 4.3 [Resolver conflictos](#paso-3-resuelve-los-conflictos-manualmente-si-los-hay)
   - 4.4 [Subir cambios y limpiar](#paso-4-sube-los-cambios-y-limpia)
5. [Buenas Prácticas](#5-buenas-prácticas)
6. [Comandos Clave](#6-comandos-clave)
7. [Alternativas al Merge: rebase & cherry-pick](#7-alternativas-al-merge-rebase--cherry-pick)

---

## 1. ¿Qué es un Merge?

Un **merge** (fusión) combina los cambios de una rama con otra, integrando el historial de commits. Es fundamental para trabajar con equipos y mantener un código organizado. 

---

## 2. Tipos de Merge

### A. Fast-Forward Merge 

Ocurre cuando la rama de destino (ej: `main`) no tiene nuevos commits después de que se creó la rama a mergear (ej: `feature/login`).  Por ello no hay manera de que ocurran conflictos.

**Ejemplo**:  

```bash
git switch main
git merge feature/login  # Git mueve `main` al último commit de `feature` (sin conflicto)
```

```mermaid
gitGraph
	commit id: "A"
	commit id: "B"
	branch feature/login
	checkout feature/login
	commit id: "C"
	commit id: "D" tag: "feature"
	checkout main
	merge feature/login id: "Fast-Forward Merge" tag: "📍HEAD | main"
```
    
### B. Merge con Commit de Fusión

Cuando ambas ramas tienen cambios nuevos (la rama destino avanzó después de que creaste tu rama), Git crea un **nuevo commit de merge** que une ambos historiales.

**Ejemplo**:  

```bash
git switch main
git merge feature/login --no-ff  # Fuerza un commit de merge (recomendado para equipo)
```

```mermaid
gitGraph
	commit id: "A"
	commit id: "B"
	branch feature/login
	checkout feature/login
	commit id: "C"
	commit id: "D" tag: "feature"
	checkout main
	commit id: "E"
	merge feature/login id: "Merge Commit" tag: "📍HEAD | main"
```

### C. Merge con Conflictos

Si los cambios en ambas ramas modifican las mismas líneas de código, Git pide resolverlos manualmente.  

```mermaid
gitGraph
	commit id: "A"
	commit id: "B"
	branch feature/login
	checkout feature/login
	commit id: "C"
	commit id: "D" tag: "feature"
	checkout main
	commit id: "E"
	merge feature/login id: "Merge conflict" 
	commit id: "New-Commit: resolución manual" tag: "📍HEAD | main"
```

---
## 3. El Flujo de Trabajo en Equipo: Centralizado vs Fork

Cuando trabajas en equipo, es vital entender **quién es el dueño del código y dónde se hace el merge final**. No es lo mismo trabajar en un repositorio donde tienes permisos de escritura, que contribuir a un proyecto open-source o de otra área de la empresa donde no los tienes.

### Escenario A: Centralizado (Tienes permisos en el `origin`)

Este es el flujo tradicional en muchas empresas pequeñas o equipos cerrados. Todos los desarrolladores clonan el mismo repositorio original y tienen permisos para subir ramas directamente a él (haciendo `push` a `origin`).

**El flujo paso a paso:**
1. **Sincronizas tu `main` local** con el servidor: `git switch main` y `git pull origin main`.
2. **Creas tu rama de trabajo**: `git switch -c feature/login`.
3. **Trabajas, commiteas y subes tu rama al servidor**: `git add .`, `git commit -m "..."`, `git push origin feature/login`.
4. **Fusionas localmente**: Te mueves a `main` (`git switch main`), te aseguras de tener lo último (`git pull origin main`) y fusionas tu rama (`git merge feature/login`).
5. **Subes el resultado final**: `git push origin main`.
6. *(Opcional)* Creas un Merge Request en la web desde tu rama hacia `main` para que otro compañero revise tu código antes de fusionarlo.

> **Nota:** En este flujo, el merge final puede ocurrir en tu computadora (paso 4) o en la nube (paso 6), dependiendo de las reglas de la empresa.

---

### Escenario B: Fork (El estándar en la industria)

Este es el flujo que **debes usar cuando NO tienes permisos de escritura en el repositorio original**. Ocurre cuando haces un Fork. Tú tienes tu propia copia en la nube (tu `origin`), pero el repositorio de la empresa o del proyecto original vive en otro lugar (lo llamaremos `upstream`).

**La regla de oro:** En este flujo, **NUNCA hagas merge de tu rama de trabajo hacia tu `main` local**. Tu `main` local debe ser un espejo exacto de `upstream/main` para no ensuciar tu copia. El merge final siempre lo hace el administrador en la nube.

**El flujo paso a paso:**

1. **Sincroniza tu `main` local con el original `upstream/main` (no con tu fork `origin/main`):**
   Te aseguras de tener lo último que la empresa subió al proyecto original.
   ```bash
   git switch main
   git pull upstream main
   ```

2. Crea tu rama de trabajo desde ese main actualizado
   ```bash
   git switch -c feature/nueva-funcionalidad
   ```

3. Trabaja, haz commits y sube tu rama a TU fork (tu origin)
   ```bash
   git add .
   git commit -m "Feat: nueva funcionalidad"
   git push origin feature/nueva-funcionalidad
   ```
   Nota: Aquí subes la rama a tu fork para respaldarla y compartirla.

4. **NO hagas merge local**. En su lugar, ve a la interfaz web (GitLab o GitHub) y crea un Merge Request (o Pull Request).
   - Source branch: ´feature/nueva-funcionalidad´ (de tu fork).
   - Target branch: ´main (del upstream, el repositorio original)´.

5. **Revisión y Aprobación**: Tus compañeros revisan tu código directamente en la web. Si hay cambios, los haces en tu rama local, haces push de nuevo, y la web se actualiza automáticamente.

6. **El Merge final en la nube**: El administrador del proyecto hace clic en "Merge" en la web. GitLab/GitHub fusiona tu código en el main del upstream. Tú no haces nada en tu consola para este paso.

7. **Sincroniza tu main local** (Limpieza final):
Una vez aprobado, tu main local se quedó atrás. Debes actualizarlo:
   ```bash
   git switch main
   git pull upstream main
   ```
      (Y opcionalmente, borras tu rama local y remota porque ya cumplió su ciclo).

      > ⚠️ **¿Por qué es un error hacer merge local a main en un Fork?**
      > Si tú haces git merge feature/nueva-funcionalidad estando en main local, tu main local tendrá commits que el upstream/main no tiene. Cuando intentes hacer git pull upstream main, Git se quejará de que los historiales han divergido. Mantener tu main local limpio y espejo del original te ahorra dolores de cabeza.

## 4. Pasos para Hacer un Merge Local (Escenario Centralizado)

*Nota: Si trabajas con Fork, el merge final se hace en la interfaz web, no en tu consola.*

### Paso 1: Actualiza tu rama local

Inicialmente estamos en otra rama (por ejemplo, en feature/login):

```mermaid
gitGraph
	commit id: "A"
	commit id: "B" tag: "main"
	branch feature/login
	checkout feature/login
	commit id: "C"
	commit id: "D" tag: "📍HEAD | feature"
```

Antes de fusionar, debes actualizar la rama receptora (main) con los últimos cambios del servidor:

```bash
git switch main # Cambia a la rama main
```

```mermaid
gitGraph
	commit id: "A"
	commit id: "B" tag: "📍HEAD | main"
	branch feature/login
	checkout feature/login
	commit id: "C"
	commit id: "D" tag: "feature"
```

Sincroniza con el repositorio remoto:

```bash
# Opción 1: Forma explícita:
git pull origin main  
# Equivale a: git fetch origin main + git merge origin/main

# Opción 2: Forma abreviada (si ya configuraste el upstream)
git pull
```

```mermaid
gitGraph
	commit id: "A"
	commit id: "B"
	branch feature/login
	checkout feature/login
	commit id: "C"
	commit id: "D" tag: "feature"
	checkout main
	commit id: "E"
	commit id: "F"
	commit id: "G" tag: "📍HEAD | main"
```

### Paso 2: Fusiona la rama en la rama actual

```bash
# Opción 1: Merge con Fast-Forward (si es posible)
git merge feature/login # FF por defecto

# Opción 2: Merge explícito SIN Fast-Forward (siempre crea commit de merge)
git merge --no-ff feature/login
```

En el caso particular del diagrama del historial que estamos tomando de ejemplo, dado que ambas ramas tienen cambios nuevos, Git crea un nuevo commit de merge que una los historiales, es decir, un merge EXPLÍCITO (SIN Fast-Forward):

```mermaid
gitGraph
	commit id: "A"
	commit id: "B"
	branch feature/login
	checkout feature/login
	commit id: "C"
	commit id: "D" tag: "feature"
	checkout main
	commit id: "E"
	commit id: "F"
	commit id: "G" tag: "📍HEAD | main"
	merge feature/login id: "No Fast-Forward Merge"
```

> 💡 ¿Se abrió un editor de texto (Vim, Nano, VSCode)?
> Es normal. Esto ocurre porque Git necesita que confirmes el mensaje del **commit de merge**. Sigue estas instrucciones según tu caso:

**Caso A: Si NO HUBO conflictos (Merge Exitoso)**

1. El editor se abre solo para que confirmar el mensaje. Verás un mensaje pre-escrito por Git (e.g., `Merge branch 'feature/login'`).

2. **Para ACEPTAR el mensaje por defecto:**

    - En **Vim**: Presiona `ESC`, luego escribe `:wq` y pulsa `Enter`.
    - En **Nano**: Presiona `Ctrl+O`, luego `Enter`, y luego `Ctrl+X`.
    - En **VSCode**: Cierra la pestaña y confirma que quieres guardar.

3.  El merge se completará inmediatamente.

4.  *Consejo: Para evitar que se abra el editor y aceptar el mensaje automáticamente, usa el flag `--no-edit`:*

    ```bash
    git merge --no-ff feature/login --no-edit
    ```

**Caso B: Si HUBO conflictos (Merge Fallido / Pausado)**

Git te lo informará claramente en la terminal **ANTES** de abrir el editor, con un mensaje como `CONFLICT (content): Merge conflict in <file>`. 
**¡No edites el mensaje de commit todavía!**

1. El editor se abrirá, pero el proceso de merge está **incompleto**.

2. **Cierra el editor inmediatamente** (en Vim, con `:q!` para salir sin guardar).

3. Ve a **Paso 3** para resolver los conflictos manualmente.

4. *Usar `--no-edit` en este caso NO evitará los conflictos*.

### Paso 3: Resuelve los Conflictos Manualmente (si los hay)  

Este paso es solo necesario si `git merge` reportó conflictos.

1.  **Identifica los archivos con conflictos:**

    ```bash
    git status
    ```

    - Busca la sección `Unmerged paths:` y los archivos marcados como `both modified`.

2.  **Edita los archivos conflictivos:**

    - Abre cada archivo listado en `git status`.

    - Encontrarás marcadores especiales que muestran las diferencias:

      ```plaintext
      <<<<<<< HEAD
      Cambios realizados en la rama actual (main).
      =======
      Cambios realizados en la rama que estás fusionando (feature/login).
      >>>>>>> feature/login
      ```

    - **Decide qué código conservar** (el tuyo, el de la otra rama, o una combinación de ambos).

    - **Elimina todos los marcadores** (`<<<<<<<`, `=======`, `>>>>>>>`) y deja el código como debe quedar definitivamente.

    - Guarda los archivos.

3.  **Finaliza el merge:**

    - Marca cada archivo conflictivo como resuelto usando `git add`:

      ```bash
      git add archivo_resuelto_1.txt archivo_resuelto_2.txt
      # o
      git add . # Para agregar todos los archivos modificados
      ```

    - **Ejecuta `git commit` para finalizar el merge:**

      ```bash
      git commit
      ```

    - Se abrirá el editor de nuevo con un mensaje predeterminado para el commit de merge. Simplemente ciérralo guardando (como en el **Caso A** del Paso 2). Git creará el commit de merge final, uniendo oficialmente las historias.

```mermaid
gitGraph
	commit id: "A"
	commit id: "B"
	branch feature/login
	checkout feature/login
	commit id: "C"
	commit id: "D" tag: "feature"
	checkout main
	commit id: "E"
	commit id: "F"
	commit id: "G"
	merge feature/login id: "No Fast-Forward Merge"
	commit id: "New-Commit" tag: "📍HEAD | main"
```

### Paso 4: Sube los cambios y limpia

Una vez que el merge se completó con éxito en tu computadora, el historial local de `main` tiene commits nuevos (incluyendo el commit de merge). Ahora debes subir esos cambios a tu repositorio remoto y hacer limpieza.

> 💡 **Aclaración importante sobre la palabra "upstream"**:
> En Git, "upstream" tiene dos significados que pueden confundirse:
> 1. **El remoto llamado `upstream`**: El repositorio original de la empresa (del cual hiciste el Fork).
> 2. **El "upstream" de seguimiento (tracking)**: La rama remota a la que tu rama local está "casada" o vinculada por defecto.
> El flag `-u` en el comando de abajo se refiere al **significado 2** (vincula tu `main` local con tu `origin/main`). No tiene nada que ver con el repositorio de la empresa.

**Subir cambios al remoto:**

```bash
# Opción 1: Push con seguimiento (tracking)
git push -u origin main
# El flag -u (o --set-upstream) establece el vínculo entre tu rama local "main" 
# y la rama remota "main" de tu Fork (origin).
# Gracias a esto, en el futuro solo tendrás que escribir "git push" o "git pull"
# y Git sabrá a dónde ir, sin necesidad de repetir "origin main".

# Opción 2 (Si ya estableciste el seguimiento previamente con -u):
git push
```

**Eliminación segura de ramas:**
Como tu rama ´feature/login´ ya fue fusionada y sus cambios ya están a salvo en main, es hora de borrarla para mantener el repositorio limpio.

```bash
# 1. Primero eliminar la rama remota (en tu Fork)
git push origin --delete feature/login

# 2. Luego eliminar la rama local (esto solo funciona si Git detecta que ya está mergeada)
git branch -d feature/login

# Eliminación forzada (Úsalo solo si estás 100% seguro)
git branch -D feature/login  # ¡Cuidado! Si la rama no estaba mergeada, pierdes los cambios
```

```mermaid
gitGraph
	commit id: "A"
	commit id: "B"
	commit id: "E"
	commit id: "F"
	commit id: "G"
	commit id: "New-Commit" tag: "📍HEAD | main"
```

> 💡 ¿Por qué borrar la rama?
> En equipos de trabajo, mantener ramas viejas acumula "basura" en el repositorio y confunde a otros desarrolladores. Una vez que el código está en main, la rama cumplió su propósito.

---

## 5. Buenas Prácticas

1. **Mergea solo cuando esté listo**: Nunca merges código no probado. 

2. Siempre usa --no-ff en merges importantes: Evita merges invisibles (siempre crea un commit de fusión).  

   ```bash
   git merge --no-ff feature/login
   ```

3. Sincroniza antes de mergear:

   ```bash
   # Sincroniza tu rama local con el remoto:
   git pull origin main # 'git pull' si ya se estableció el upstream

   # Alternativa con rebase (para historial lineal):
   git pull --rebase origin main # 'git pull --rebase' si ya se estableció el upstream
   ```

4. Elimina ramas mergeadas:

   - Reduce desorden en el repositorio

   - Evita confusiones futuras

      ```bash
     # Eliminación segura de ramas:
     # 1. Primero eliminar rama remota (si existe)
     git push origin --delete feature/login
     
     # 2. Luego eliminar rama local (solo si está mergeada)
     git branch -d feature/login
     # Eliminación forzada (si tiene cambios no mergeados)
     git branch -D feature/login  # ¡Cuidado! Pierdes cambios no mergeados
     ```

   > ⚠️ **Precaución**: Solo elimina ramas después de:

      - Haber hecho merge a la rama principal

      - Confirmar que todos los cambios están integrados

      - Asegurarte que nadie más está trabajando en esa rama

5. Usa mensajes descriptivos:

   ```bash
   git merge --no-ff feature/login -m "FEAT: Merge login authentication system"
   ```

---

## 6. Comandos Clave

### Merge

| Comando | Descripción | Notas |
|---------|-------------|-------|
| `git merge <rama>` | Fusiona una rama con la actual | Usa fast-forward si es posible |
| `git merge --no-ff <rama>` | Fuerza creación de commit de merge | Recomendado para mantener historial |
| `git merge --abort` | Cancela merge en caso de conflictos | Restaura estado anterior |

### Sincronización

| Comando | Descripción | Notas |
|---------|-------------|-------|
| `git push -u origin <rama>` | Sube cambios y establece upstream | El `-u` configura tracking |
| `git pull origin <rama>` | Obtiene y fusiona cambios | No establece tracking permanente |

### Limpieza de Ramas

| Comando | Descripción | Notas |
|---------|-------------|-------|
| `git push origin --delete <rama>` | Elimina rama remota | Alternativa: `git push origin :<rama>` 
| `git branch -d <rama>` | Elimina rama local mergeada | Verifica con `git branch --merged` |
| `git branch -D <rama>` | Fuerza eliminación de rama local | ¡Pérdida de cambios no mergeados! 

### Diagnóstico

| Comando                           | Descripción                        | Notas                     |
| --------------------------------- | ---------------------------------- | ------------------------- |
| `git log --graph --oneline --all` | Muestra historial visual           | Útil para ver merges      |
| `git diff <rama1>..<rama2>`       | Compara cambios entre ramas        | Previo a merge            |
| `git show --stat HEAD`            | Muestra detalles del último commit | Verifica commits de merge |

---

## 7. Alternativas al Merge: rebase & cherry-pick

- **`git rebase`**: Reorganiza el historial (para una línea de tiempo limpia).  

- **`git cherry-pick`**: Copia commits específicos de una rama a otra.  

Para más información respecto a ambos comandos, constulta [aquí](https://github.com/ErMonV/git-and-github-guide/wiki/Otros%E2%80%90comandos%E2%80%90de%E2%80%90git).

---

> ⚠️ **Advertencia**:  

Evita `git push --force` después de un merge, ya que reescribe el historial (peligroso en equipo).