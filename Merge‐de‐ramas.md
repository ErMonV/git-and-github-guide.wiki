# Fusionar Cambios: git merge

## Tabla de Contenidos

1. [¿Qué es un Merge?](#1-qué-es-un-merge)
2. [Tipos de Merge](#2-tipos-de-merge)
   - 2.1 [Fast-Forward Merge](#a-fast-forward-merge)
   - 2.2 [Merge con Commit de Fusión](#b-merge-con-commit-de-fusión)
   - 2.3 [Merge con Conflictos](#c-merge-con-conflictos)
3. [Pasos para Hacer un Merge](#3-pasos-para-hacer-un-merge)
   - 3.1 [Actualizar rama local](#paso-1-actualiza-tu-rama-local)
   - 3.2 [Fusionar la rama](#paso-2-fusiona-la-rama-en-la-rama-actual)
   - 3.3 [Resolver conflictos](#paso-3-resuelve-conflictos-si-los-hay)
   - 3.4 [Subir cambios y limpiar](#paso-4-sube-los-cambios-y-limpia)
4. [Buenas Prácticas](#4-buenas-prácticas)
5. [Comandos Clave](#5-comandos-clave)
6. [Alternativas al Merge: rebase & cherry-pick](#6-alternativas-al-merge)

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

Cuando ambas ramas tienen cambios nuevos, Git crea un **nuevo commit de merge** que une los historiales.  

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
	merge feature/login id: "Fast-Forward Merge" tag: "📍HEAD | main"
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

## 3. Pasos para Hacer un Merge 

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

Observa los commits de la rama main antes de sincronizar con el repositorio remoto.

Antes de fusionar las ramas (paso 2), pasamos a la rama main y jalamos los cambios desde el repositorio remoto:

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

```bash
# Sincroniza con el repositorio remoto:

# Opción 1: Forma explícita:
git pull origin main  
# Esto equivale a ejecutar secuencialmente:
# 1. git fetch origin main   → Descarga únicamente los cambios de la rama main del repositorio remoto (origin) (sin fusionar)
# 2. git merge origin/main  → Fusiona los cambios de la rama remota (origin/main) en tu rama local actual

# Opción 2: Forma abreviada (si previamente configuraste upstream)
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
# No crea commit de merge, Git simplemente mueve el puntero de la rama destino hacia adelante.
git merge feature/login # FF por defecto

# Opción 2: Merge explícito SIN Fast-Forward (siempre crea commit de merge)
git merge --no-ff feature/login
```

En el caso particular del diagrama del historial que estamos tomando de ejemplo, dado que ambas ramas tienen cambios nuevos, Git crea un nuevo commit de merge que una los historiales, es decir, un merge EXPLÍCITO SIN Fast-Forward:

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

**💡 ¿Al hacer git pull (git fetch + git merge) o git merge se abrió un editor de texto (Vim, Nano, VSCode)? Es normal.**
Esto sucede porque Git necesita que confirmes el mensaje para el **commit de merge**. Simplemente:

1.  **Si no hay conflictos:** El editor se abre con un mensaje pre-escrito. Ciérralo guardando el archivo para aceptarlo.
    *   En **Vim**: Presiona `ESC`, luego escribe `:wq` y pulsa `Enter`.
    *   En **Nano**: Presiona `Ctrl+O`, luego `Enter`, y luego `Ctrl+X`.
    *   En **VSCode**: Cierra la pestaña y confirma que quieres guardar.

2.  **Si hay conflictos:** Git te lo indicará antes. El editor se abrirá para el mensaje, pero primero debes resolver los conflictos manualmente en tus archivos, hacer `git add .` y luego `git commit`.

**Para aceptar el mensaje por defecto sin abrir el editor**, usa:
```bash
git merge --no-ff feature/login --no-edit
```

### Paso 3: Resuelve Conflictos (si los hay)  
1. Git marca los archivos conflictivos:  

   ```bash
   git status  # Muestra archivos con "both modified"
   ```
   
2. Edita los archivos (busca `<<<<<<<`, `=======`, `>>>>>>>`).  

3. Marca como resueltos:  

   ```bash
   git add archivo_resuelto.txt
   git commit  # Git genera un mensaje automático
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
	commit id: "G"
	merge feature/login id: "No Fast-Forward Merge"
	commit id: "New-Commit" tag: "📍HEAD | main"
```

### Paso 4: Sube los cambios y limpia

```bash
# Subir cambios al remoto:

# Opción 1: Push con seguimiento de upstream
git push -u origin main
# El flag -u establece la relación de tracking para futuros pushes/pulls

# Opción 2 (Si ya existe upstream configurado):
git push

# Eliminación segura de ramas:

# 1. Primero eliminar rama remota (si existe)
git push origin --delete feature/login

# 2. Luego eliminar rama local (solo si está mergeada)
git branch -d feature/login
# Eliminación forzada (si tiene cambios no mergeados)
git branch -D feature/login  # ¡Cuidado! Pierdes cambios no mergeados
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

---

## 4. Buenas Prácticas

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
   **⚠️ Precaución**: Solo elimina ramas después de:
      - Haber hecho merge a la rama principal
      - Confirmar que todos los cambios están integrados
      - Asegurarte que nadie más está trabajando en esa rama

5. Usa mensajes descriptivos:
   ```bash
   git merge --no-ff feature/login -m "FEAT: Merge login authentication system"
   ```

---

## 5. Comandos Clave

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

## 6. Alternativas al Merge: rebase & cherry-pick

- **`git rebase`**: Reorganiza el historial (para una línea de tiempo limpia).  
- **`git cherry-pick`**: Copia commits específicos de una rama a otra.  

Para más información respecto a ambos comandos, constulta [aquí](https://github.com/ErMonV/git-and-github-guide/wiki/Otros%E2%80%90comandos%E2%80%90de%E2%80%90git).

---

**⚠️ Advertencia**:  
Evita `git push --force` después de un merge, ya que reescribe el historial (peligroso en equipo).