**Estado inicial:**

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
    merge feature/login id: "Merge"
    commit id: "G" tag: "📍HEAD | main"
```

**Explicación**:

- Cada círculo rellenado es un commit (A, B, C, etc.).
- "📍HEAD | main": Indica que **HEAD** está en la rama main (commit G).
- feature/login: Rama separada con commits C y D.

---

# Git checkout

## Cambiar de commit

```bash
git checkout D # Entrar en detached HEAD
# Ahora HEAD apunta directamente al commit D (no a una rama)
```

**Nuevo Estado**:

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature/login
    checkout feature/login
    commit id: "C"
    commit id: "D" tag: "📍HEAD (detached)" tag: "feature"
    checkout main
    commit id: "E"
    commit id: "F"
    merge feature/login id: "Merge"
    commit id: "G" tag: "main"
```

**Cambios**:
- Ahora HEAD es detached y apunta directamente al commit D (no a una rama)
- Si ejecutas git status, verás: "HEAD detached at D"

## Hacer nuevos commits desde HEAD detached

```bash
git add . && git commit -m "Commit en detached"
# Nuevo commit que no pertenece a ninguna rama. Si cambias de rama, se perderá.
```

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature/login
    checkout feature/login
    commit id: "C"
    commit id: "D" tag: "📍HEAD (detached)" tag: "feature"
    commit id: "H-staged" type: HIGHLIGHT
    checkout main
    commit id: "E"
    commit id: "F"
    merge feature/login id: "Merge"
    commit id: "G" tag: "main"
```

**¡Problema!**: El nuevo commit (H) no está en ninguna rama. Si cambias de rama, se perderá.

### Recuperar commits en HEAD detached

```bash
git branch new-branch  # Crea una rama en el commit actual (H, en este caso)

git switch new-branch  # Mueve HEAD a la rama new-branch

# Así "guardamos" el commit H en una rama nueva
```

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature/login
    checkout feature/login
    commit id: "C"
    commit id: "D" tag: "feature"
    branch new-branch
    checkout new-branch
    commit id: "H-staged" tag: "📍HEAD | new-branch"
    checkout main
    commit id: "E"
    commit id: "F"
    merge feature/login id: "Merge"
    commit id: "G" tag: "main"
```

**Ahora**:

- HEAD está seguro en new-branch.
- El commit H ya no se perderá.

**Reglas de Oro en Detached HEAD**

1. **🚫 Nunca commits importantes**  
   Evita hacer commits críticos en estado detached HEAD sin antes crear una rama.
2. **🔍 Verifica tu estado**  
   Siempre ejecuta `git status` para confirmar si estás en detached HEAD.
3. **🆘 Solución rápida** (si ya hiciste commit) 
   Convierte tu commit huérfano en una rama segura:
   ```bash
   git switch -c new-branch  # Crea una rama en el commit actual y mueve el HEAD a esa rama, preservando así tus cambios
   ```
4. **💾 Recuperación de emergencia**  
Si perdiste commits en detached HEAD:

   ```bash
   git reflog # Muestra el historial completo de acciones. Busca el hash del commit perdido
   # NOTA: toma en cuenta que si rescatas un commit, automáticamente rescatas a todos sus ancestros.

   # Recuperar commit perdido en una nueva rama:
   git branch rama-rescate <hash-perdido>  # Crea rama en el commit deseado. 
   git switch rama-rescate # Vuelve al estado seguro
   ```

## Diagrama de flujo

```mermaid
flowchart TD
    A([Start]) --> n3["Estado inicial: HEAD en main"]
    n3 --> n1["git checkout D"]
    n1 --> n2["Ahora HEAD es detached (en commit D)"]
    n2 --> B{"¿Nuevo commit desde HEAD detached?"}
    
    B -->|Sí| C["Commits huérfanos (no pertenencen a ninguna rama).Si cambias de rama, se perderán."]
    C --> n5["La solución es crear una nueva rama en el commit actual y luego mover HEAD a la nueva rama: git branch new-branch + git checkout new-branch"]
    n5 --> n6["Los commits ahora están seguros en new-branch"]
    
    B -->|No| D["Sin cambios"]
    D --> n7["Es seguro cambiar de rama: git checkout main"]
    
    %% Estilos
    classDef question fill:#f9f,stroke:#333;
    classDef action fill:#bbf,stroke:#333;
    class B question
    class n1,n2,n5,n6,n7 action
```

---

# Git reset

## Deshacer commits

**Estado inicial:**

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
    merge feature/login id: "Merge"
    commit id: "G" tag: "📍HEAD | main"
```

```bash
git reset --hard E  # Mueve HEAD y main a E
```

**Cambios**:

- HEAD y main ahora apuntan al commit E.
- Los commits F y G quedan **obsoletos** (se pierden si no hay otras referencias).

```mermaid
gitGraph
	commit id: "A"
	commit id: "B"
	branch feature/login
	checkout feature/login
	commit id: "C"
	commit id: "D" tag: "feature"
	checkout main
	commit id: "E" tag: "📍HEAD | main"
	commit id: "F-obsolete" type: REVERSE
	commit id: "G-obsolete" type: REVERSE
```

**¿Qué Pasa con los Commits Obsoletos?**

- Si **no hay otras ramas** que referencien F o G, Git los eliminará eventualmente.
- Para recuperarlos:
   ```bash

   git reflog  # Encuentra el hash de los commits perdidos

   # Recuperar commit perdido en nueva rama:
   git branch rama-rescate G  # Crea rama en el commit G.
   
   ```

Al rescatar el commit G, **F no se pierde** porque **G depende de F** (y ahora `rama-rescate` apunta a G). Es decir, si rescatas G, automáticamente traes a todos sus ancestros (incluyendo F).    

```mermaid
gitGraph
	commit id: "A"
	commit id: "B"
	branch feature/login
	checkout feature/login
	commit id: "C"
	commit id: "D" tag: "feature"
	checkout main
	commit id: "E" tag: "📍HEAD | main"
	branch rama-rescate
	checkout rama-rescate
	commit id: "F-rescatada"
	commit id: "G-rescatada" tag: "rama-rescatada"
```

**HEAD** sigue donde estaba (main en este caso), a menos que hagas:

   ```bash
   git switch rama-rescate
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
	commit id: "E" tag: "main"
	branch rama-rescate
	checkout rama-rescate
	commit id: "F-rescatada"
	commit id: "G-rescatada" tag: "📍HEAD | rama-rescatada"
```

## Diferencias entre git reset --soft, --mixed y --hard

### git reset --soft \<hash\>

**Estado inicial:**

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
    merge feature/login id: "Merge"
    commit id: "G" tag: "📍HEAD | main"
```

Suponiendo que \<hash\> es B:

```bash
git reset --soft B
```

**Qué hace**:

1. **Mueve HEAD y la rama actual** (ej. `main`) al commit `B`:
   - El historial se "reescribe": ahora `main` apunta a `B` (los commits posteriores `E`, `F` y `G` quedan huérfanos, pero no se borran inmediatamente).
   - HEAD siempre sigue a la rama actual (en este caso, `main`). 
1. **Conserva todos los cambios** (`E → G`) en el **Staging Area**:
    - Los cambios que estaban en `G` (respecto a `B`) aparecen como "listos para commit" en el en el Staging Area (`git status` los mostrará en verde).
2. **No toca el Working Directory**:
    - Tus archivos en disco quedan **igual que antes del reset** (no hay pérdida de trabajo).

```mermaid
gitGraph
    commit id: "A"
    commit id: "B" tag: "📍HEAD | main"
    branch feature/login
    checkout feature/login
    commit id: "C"
    commit id: "D" tag: "feature"
    checkout main
    commit id: "E" type: REVERSE
    commit id: "F" type: REVERSE
    commit id: "G" type: REVERSE
```

```bash
git commit -m "Nuevo commit mejorado"  # Recombinas los cambios (ahora en staging)
```

```mermaid
gitGraph
    commit id: "A"
    commit id: "B" tag: "📍HEAD | main"
    branch feature/login
    checkout feature/login
    commit id: "C"
    commit id: "D" tag: "feature"
    checkout main
	commit id: "Commit-mejorado"
```

### git reset --mixed \<hash\>

El **estado inicial** es el mismo. De igual manera suponemos que \<hash\> es B:

```bash
git reset --mixed B # Es el modo por defecto de git reset
# Los cambios de G ahora están en tu directorio de trabajo (no stageados)
```

**Qué hace**:
1. **Mueve HEAD y la rama actual** (ej. `main`) al commit `B` (igual que `--soft`):
2. **Borra los cambios del commit `G` del Staging Area**, pero los **conserva en el Working Directory** (archivos modificados).
3. **No toca los archivos en disco**: Tus cambios de `G` quedan como modificaciones no stageadas (`git status` los muestra en rojo).

```bash
git add .    # Vuelve a stagear los cambios que quieres conservar
git commit -m "Nuevo commit"  # Recombinas los cambios de forma selectiva
```

### git reset --hard \<hash\<

El **estado inicial** es el mismo. De igual manera suponemos que \<hash\> es B:

```bash
git reset --hard B # Descartar TODOS los cambios locales y volver al commit B:
```

**Qué hace**:

1. **Mueve HEAD y la rama actual** (ej. `main`) al commit `B`.
2. **Borra absolutamente todo**:
    - Los cambios en el **Staging Area** (archivos stageados).
    - Los cambios en el **Working Directory** (archivos modificados pero no commitidos).
3. **Reescribe el historial**: Los commits posteriores a `B` (`E`, `F` y `G` en tu ejemplo) quedan huérfanos (pero temporales en `reflog`).

**¡Peligro!**:
- **Pérdida permanente**: Todos los cambios posteriores a `B` (stageados o no) **se eliminan del disco**.
- **Solo para uso local**: Nunca lo uses si ya hiciste `git push` (reescribe el historial remoto).

**Cómo recuperarte si lo usaste por error**:

```bash    
git reflog  # Encuentra el hash de E, F o G (el commit perdido)
git branch rama-rescate abc123  # Usa el hash del commit perdido para recuperar el commit en una nueva rama
```

### Tabla comparativa de los modos de git reset

| Modo               | HEAD & Branches | Staging Area (Index) | Working Directory | Commits Posteriores       | Uso Típico                          | Peligro |
|--------------------|----------------|----------------------|------------------|--------------------------|-------------------------------------|---------|
| `--soft <commit>`  | ✅ Los mueve        | ✅ **Conserva**       | ✅ Conserva       | ➡ Huérfanos (`reflog`)   | Rehacer commits (`git commit --amend`) | Bajo    |
| `--mixed <commit>` | ✅ Los mueve        | ❌ **Borra**          | ✅ Conserva       | ➡ Huérfanos (`reflog`)   | Reorganizar cambios (`git add` selectivo) | Medio   |
| `--hard <commit>`  | ✅ Los mueve        | ❌ **Borra**          | ❌ **Borra**      | ➡ Huérfanos (`reflog`)   | Descartar **todo** localmente        | ⚠️ Alto  |

**Notas clave**:  
- `--mixed` es el modo por defecto (si no especificas).  
- **Huérfanos**: Los commits posteriores al objetivo (`<commit>`) quedan accesibles solo via `git reflog` por ~30 días.  
- **Working Directory**: Archivos modificados pero no commitidos/stageados.  
- **⚠️ `--hard`**: Elimina cambios **sin confirmación**. ¡Usar con cuidado!  


**¿Dónde están los commits "borrados" (huérfanos)?**

Git **nunca borra nada inmediatamente**. Los commits "borrados" siguen en el repositorio, pero:
   - Están "huérfanos" (ninguna rama o HEAD los apunta).
   - Se eliminarán definitivamente cuando ejecutes 
      ```bash 
      git gc # Elimina commits huérfanos
      ```

### Diagrama de flujo de git reset

```mermaid
flowchart TD
    A["Estado inicial: HEAD en G (último commit al momento)"] --> N1["git reset B: mueve HEAD (y la ubicación de la rama actual) al commit B"]
    N1 --> B["git reset --soft B"] & C["git reset --mixed B"] & D["git reset --hard B"]
    B --> E["Cambios se conservan en Working Directory y en Staging"]
    C --> F["Cambios se conservan en Working Directory, pero se eliminan de Staging"]
    D --> G["Cambios se eliminan de Staging y Working Directory"]
    E --> H["Listo para un nuevo: git commit"]
    F --> I["Es necesario hacer: git add + git commit"]
    G --> J["Los cambios se pierden para siempre (a menos que uses un git reflog)"]
    style B fill:#BBDEFB
    style C fill:#FFF9C4
    style D fill:#FFCDD2
```

## Ciclo de vida de un archivo en Git: Working Directory → Staging → Repositorio

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature/login
    checkout feature/login
    commit id: "C"
    commit id: "D"
    checkout main
    commit id: "E"
    commit id: "F"
    commit id: "G"tag: "HEAD en main"
```
```mermaid
flowchart TD
    A(["✨ New-File creado (guardado en Working Directory)"]) --"📥 git add"--> B["🟢 Pasa a Staging Area (New-File preparado para commit)"]
    B --"💾 git commit -m 'mensaje'"--> C["🔶 Pasa al Repositorio (New-File guardado en historial de commits)"]
    C --"✏️ Editar archivo"--> D["🔴 Cambios solo en Working Directory (cambios modificados no stageados 🚨)"]
    D --"📥 git add"--> B

    %% Estilos mejorados
    style A fill:#E1F5FE,stroke:#039BE5,stroke-width:2px
    style B fill:#E8F5E9,stroke:#43A047,stroke-width:2px
    style C fill:#FFF9C4,stroke:#FFD600,stroke-width:2px
    style D fill:#FFEBEE,stroke:#EF5350,stroke-width:2px

    classDef start fill:#C8E6C9,stroke:#2E7D32,stroke-width:2px
    class A start
```

---

# Git switch

## **Resumen: git switch vs git checkout vs git reset**

### **1. git switch**

- **Qué hace**:
    
    - Cambia entre **ramas** (ej: `git switch main`).
        
    - Crea y cambia a una rama nueva (`git switch -c nueva-rama`).
        
- **Diferencia clave**:
    
    - Especializado **solo para cambiar ramas** (más seguro y claro que `git checkout`).
        
    - No permite manipular commits individuales (para eso usa `git checkout <commit>`).
        

### **2. git checkout**

- **Qué hace**:
    
    - Cambia ramas (**igual que `switch`**).
        
    - **Desplaza HEAD a un commit específico** (entra en _detached HEAD_):
        
        bash
        
        git checkout abc123  # HEAD apunta al commit abc123 (no a una rama).
        
    - Restaura archivos del repositorio al Working Directory (`git checkout -- archivo.txt`).
        
- **Diferencia clave**:
    
    - Es un **"navaja suiza"** (hace muchas cosas, lo que puede confundir).
        
    - `git switch` y `git restore` fueron creados para reemplazar sus funciones principales.
        

### **3. git reset**

- **Qué hace**:
    
    - **Mueve HEAD y la rama actual** a un commit anterior (reescribe el historial).
        
    - Tres modos:
        
        - `--soft`: Conserva cambios en **Staging**.
            
        - `--mixed` (default): Conserva cambios en **Working Directory**.
            
        - `--hard`: **Borra todo** (Staging + Working Directory).
            
- **Diferencia clave**:
    
    - **No cambia entre ramas**, sino que **modifica el historial** de la rama actual.

## **Tabla Comparativa**

|Comando|Cambia ramas|Desplaza HEAD a commit|Restaura archivos|Reescribe historial|
|---|---|---|---|---|
|`git switch`|✅ Sí|❌ No|❌ No|❌ No|
|`git checkout`|✅ Sí|✅ Sí (detached HEAD)|✅ Sí|❌ No|
|`git reset`|❌ No|✅ Sí (en misma rama)|❌ No|✅ Sí|

## **¿Cuándo usar cada uno?**

- Para **cambiar de rama**: `git switch` (recomendado) o `git checkout`.
    
- Para **explorar commits viejos**: `git checkout <hash>`.
    
- Para **deshacer commits locales**: `git reset --soft/--mixed`.
    
- Para **descargar archivos del repositorio**: `git restore` (o `git checkout -- archivo`).
    

👉 **Regla mnemotécnica**:

- `switch` → Solo ramas.
    
- `checkout` → Ramas + commits + archivos.
    
- `reset` → Borrar/reescribir commits.



---
---
---

# EXTRA

### **`git restore` vs `git checkout -- archivo`**

Ambos comandos restauran archivos a un estado anterior, pero con diferencias clave:

### **1. `git restore` (Recomendado en Git moderno)**

**Qué hace**:

- Restaura archivos desde el **Staging Area** o el **último commit** al Working Directory.
    
- Diseñado para reemplazar el uso ambiguo de `git checkout -- archivo`.
    

#### **Casos de uso**:

|Comando|Descripción|
|---|---|
|`git restore archivo.txt`|Descarta cambios en el Working Directory (lo vuelve igual al último commit).|
|`git restore --staged archivo.txt`|Quita el archivo del Staging Area (pero mantiene cambios en Working Directory).|
|`git restore --source=HEAD~2 archivo.txt`|Trae la versión del archivo desde 2 commits atrás.|

**Ejemplo**:

```bash
# Descarta cambios locales en 'archivo.txt' (lo iguala al último commit):
git restore archivo.txt

# Quita 'archivo.txt' del Staging (pero guarda los cambios):
git restore --staged archivo.txt
```

### **2. `git checkout -- archivo` (Legacy)**

**Qué hace**:

- Descarta cambios en el **Working Directory** (igual que `git restore archivo`).
    
- **No puede sacar archivos del Staging** (para eso se usa `git reset HEAD archivo` o `git restore --staged`).
    

#### **Ejemplo**:

```bash
# Descarta cambios en 'archivo.txt' (como git restore):
git checkout -- archivo.txt
```

### **🔍 Diferencias Clave**:

|Característica|`git restore`|`git checkout -- archivo`|
|---|---|---|
|**Quitar del Staging**|✅ `--staged`|❌ (Requiere `git reset`)|
|**Restaurar versiones antiguas**|✅ `--source=<commit>`|❌|
|**Recomendado**|✅ (Git 2.23+)|⚠️ (Legacy)|

### **📌 ¿Cuándo usar cada uno?**

1. **Para descartar cambios locales**:

```bash
git restore archivo.txt      # Moderno
git checkout -- archivo.txt  # Legacy (funciona igual)
```
    
2. **Para sacar archivos del Staging**: 

```bash
git restore --staged archivo.txt  # Moderno
git reset HEAD archivo.txt        # Alternativa
```

3. **Para recuperar versiones antiguas**:

```bash
git restore --source=HEAD~2 archivo.txt  # Trae versión de 2 commits atrás
```
