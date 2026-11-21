# Navegando entre Ramas y Commits: git checkout vs switch vs reset

## Tabla de Contenidos

1. [Introducción](#introduccion)
2. [Git checkout](#git-checkout)
   - 2.1. [Cambiar de commit](#cambiar-de-commit)
   - 2.2. [Hacer nuevos commits desde HEAD detached](#hacer-nuevos-commits-desde-head-detached)
   - 2.3. [Diagrama de flujo](#diagrama-de-flujo-de-git-checkout)
3. [Git reset](#git-reset)
   - 3.1. [Deshacer commits](#deshacer-commits)
   - 3.2. [Diferencias entre git reset --soft, --mixed y --hard](#diferencias-entre-git-reset---soft---mixed-y---hard)
      - 3.2.1. [--soft](#git-reset---soft-hash)
      - 3.2.2. [--mixed](#git-reset---mixed-hash)
      - 3.2.3. [--hard](#git-reset---hard-hash)
   - 3.3. [Tabla comparativa](#tabla-comparativa-de-los-modos-de-git-reset)
   - 3.4. [Diagrama de flujo](#diagrama-de-flujo-de-git-reset)
4. [Ciclo de vida de archivos](#ciclo-de-vida-de-un-archivo-en-git-working-directory--staging--repositorio)
5. [Git switch](#git-switch)
   - 5.1. [Resumen comparativo](#resumen-git-switch-vs-git-checkout-vs-git-reset)
   - 5.2. [Tabla comparativa](#tabla-comparativa)
   - 5.3. [Recomendaciones](#cuándo-usar-cada-uno)
6. [HEAD local vs HEAD remoto](#head-local-vs-head-remoto)

---

## Introducción

**Estado inicial:**

```mermaid
---
config:
  theme: 'base'
---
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

## Git checkout y Git switch

### Cambiar de commit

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
- Ahora HEAD es detached y apunta directamente al commit D (no a una rama).
- Si ejecutas git status, verás: "HEAD detached at D".

### Recuperación de nuevos commits desde HEAD detached

Si HEAD se encuentra en estado *detached* (desprendido) e inmediatamente después creas un nuevo commit, este **no pertenecerá a ninguna rama**. El commit existe en el historial de Git, pero al no haber una referencia (rama) que lo apunte, quedará huérfano. Si cambias de rama, ese commit quedará "suelto" y tarde o temprano el recolector de basura de Git lo eliminará (a menos que lo rescates con `reflog`).

```bash
git add . && git commit -m "Commit en detached"
# Nuevo commit que no pertenece a ninguna rama. Si cambias de rama, se perderá.
# HEAD (detached) apunta al nuevo commit sin rama
```

💡 **Al ejecutar git commit, se abrirá tu editor de texto para que escribas el mensaje del commit. Esto es normal y esperado. Simplemente escribe tu mensaje y cierra el editor para completar la operación.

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
#### Recuperar commits en estado HEAD detached (desprendidos de una rama)

Para evitar perder el commit H, debes crear una referencia que lo apunte. El comando git branch new-branch crea una rama que apuntará a donde HEAD apunte en ese momento (en este caso, al commit H-staged).

Al crear esta rama, el commit queda "anclado" o ligado a ella y ya no se perderá. Sin embargo, HEAD sigue apuntando directamente al commit y no a una rama, por lo que seguimos en estado detached.

```bash
git branch new-branch  # Crea una rama en el commit actual (ancla el commit)
```
Ahora, aunque el commit ya está a salvo gracias a la rama que acabamos de crear, tenemos que salir del estado HEAD detached y volver a una rama. Es una cuestión de comodidad y seguridad, no de preservar el commit:

```bash
# Opción moderna (recomendada):
git switch new-branch

# Opción clásica:
git checkout new-branch
```

El cambio conceptual:
- Antes: HEAD → commit H (directamente, estado detached).
- Después: HEAD → rama new-branch → commit H (indirectamente, a través de la rama).

El commit al que apunta HEAD no cambia (sigue siendo H). Lo que cambia es a través de qué apunta: antes era un commit suelto, ahora es una rama. Eso es lo que te saca del estado detached.

A partir de ahora, si haces un nuevo commit, la rama new-branch avanzará con él. (En estado detached, HEAD avanzaría solo, sin rama, volviendo a dejar el commit huérfano).

💡 Atajo (todo en un solo paso): Si acabas de hacer el commit en detached y quieres crear la rama y moverte a ella de golpe, puedes usar:

```bash
git switch -c new-branch  # (o git checkout -b new-branch)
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
- El commit H-staged (o H) ya no se perderá.

**Reglas de Oro en Detached HEAD**

1. **🚫 Nunca commits importantes**  
Evita hacer commits críticos en estado detached HEAD sin antes crear una rama.

2. **🔍 Verifica tu estado**  
Siempre ejecuta git status para confirmar si estás en detached HEAD.

3. **🆘 Solución rápida** (si ya hiciste commit)
Convierte tu commit huérfano en una rama segura. Ambos comandos hacen exactamente lo mismo (crean la rama en el commit actual y mueven el HEAD a ella):

   ```bash
   # Con switch
   git switch -c new-branch

   # Con checkout:   
   git checkout -b new-branch
   ```
4. **💾 Recuperación de emergencia**  
Si perdiste commits en detached HEAD:

   ```bash
   git reflog # Muestra el historial completo de acciones. Busca el hash del commit perdido
   # NOTA: toma en cuenta que si rescatas un commit, automáticamente rescatas a todos sus ancestros.

   # Recuperar commit perdido en una nueva rama:
   git branch rama-rescate <hash-perdido>  # Crea rama en el commit deseado. 
   git switch rama-rescate # Vuelve al estado seguro
   ```

### Diagrama de flujo de git checkout

```mermaid
---
config:
  theme: neutral
  look: neo
---
flowchart TD
    A([Start]) --> B["Estado inicial: HEAD en main"]
    B --> C["git checkout D"]
    C --> D["Ahora HEAD es detached (en commit D)"]
    D --> E{"¿Nuevo commit desde HEAD detached?"}
    
    E -->|Sí| F["Commits huérfanos (no pertenencen a ninguna rama).Si cambias de rama, se perderán."]
    F --> G["La solución es crear una nueva rama en el commit actual y luego mover HEAD a la nueva rama: git branch new-branch + git checkout new-branch"]
    G --> H["Los commits ahora están seguros en new-branch"]
    
    E -->|No| D["Sin cambios"]
    D --> I["Es seguro cambiar de rama: git checkout main"]
    
    %% Estilos avanzados
    style A fill:#FF5252,stroke:#D50000,stroke-width:4px,color:white
    style B fill:#651FFF,stroke:#0100CA,stroke-width:4px,color:white  
    style C fill:#FFD600,stroke:#FF6D00,stroke-width:4px,color:black
    style D fill:#00C853,stroke:#005005,stroke-width:4px,color:white
    style E fill:#FF4081,stroke:#C60055,stroke-width:4px,color:white
    style F fill:#304FFE,stroke:#0026CA,stroke-width:4px,color:white
    style G fill:#FFAB00,stroke:#FF6D00,stroke-width:4px,color:black
    style H fill:#00B8D4,stroke:#0088A3,stroke-width:4px,color:white
    style I fill:#FF3D00,stroke:#DD2C00,stroke-width:4px,color:white

    %% Líneas gruesas y colores vibrantes
    linkStyle default stroke:#FA1446,stroke-width:4px
```

---

## Git reset

### Deshacer commits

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

### Diferencias entre git reset --soft, --mixed y --hard

#### git reset --soft \<hash\>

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

💡 **Nota**: El comando `git commit` abrirá tu editor de texto configurado (Vim, Nano, VSCode, etc.) para que escribas el mensaje del commit. Simplemente escribe tu mensaje, guarda y cierra el editor para completar la operación.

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

#### git reset --mixed \<hash\>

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

💡 **Nota**: Al igual que con `--soft`, el comando `git commit` abrirá tu editor para que escribas el mensaje del commit. Esta es una interacción estándar en Git.

#### git reset --hard \<hash\>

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

**⚠️ ¡Peligro!**:
- **Pérdida permanente**: Todos los cambios posteriores a `B` (stageados o no) **se eliminan del disco**.
- **Solo para historial no compartido**: git reset --hard es un comando local; si ya hiciste git push, el reset no borra nada del remoto (GitHub sigue intacto), pero tu rama local quedará por detrás o divergente respecto al remoto. Por eso, si después intentas git push, será rechazado (non-fast-forward), porque subir B como nuevo main borraría E, F y G del remoto y Git no permite eso por defecto. Para deshacer cambios ya publicados, lo recomendable es git revert (crea un commit que deshace, sin borrar historia); si la rama es solo tuya, podrías forzar con git push --force-with-lease, pero es peligroso en ramas compartidas.

**Cómo recuperarte si lo usaste por error**:

```bash    
git reflog  # Encuentra el hash de E, F o G (el commit perdido)
git branch rama-rescate abc123  # Usa el hash del commit perdido para recuperar el commit en una nueva rama
```

#### Tabla comparativa de los modos de git reset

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

#### Diagrama de flujo de git reset

```mermaid
---
config:
  theme: neutral
  look: neo
---
flowchart TD
    A["Estado inicial: HEAD en G (último commit al momento)"] --> B["git reset B: mueve HEAD (y la ubicación de la rama actual) al commit B"]
    B --> C["git reset --soft B"] & D["git reset --mixed B"] & E["git reset --hard B"]
    C --> F["Cambios se conservan en Working Directory y en Staging"]
    D --> G["Cambios se conservan en Working Directory, pero se eliminan de Staging"]
    E --> H["Cambios se eliminan de Staging y Working Directory"]
    F --> I["Listo para un nuevo: git commit"]
    G --> J["Es necesario hacer: git add + git commit"]
    H --> K["Los cambios se pierden para siempre (a menos que uses un git reflog)"]

    %% Estilos avanzados

    %% 1. Define una clase de estilo
    classDef mismoColorC fill:#FFD600,stroke:#FF6D00,stroke-width:4px,color:black 
    classDef mismoColorD fill:#00C853,stroke:#005005,stroke-width:4px,color:white  
    classDef mismoColorE fill:#FF4081,stroke:#C60055,stroke-width:4px,color:white 
    
    %% 2. Aplica la clase a los nodos
    class C,F,I mismoColorC
    class D,G,J mismoColorD
    class E,H,K mismoColorE

    style A fill:#FF5252,stroke:#D50000,stroke-width:4px,color:white 
    style B fill:#651FFF,stroke:#0100CA,stroke-width:4px,color:white  

    %% Líneas gruesas y colores vibrantes
    linkStyle default stroke:#FA1446,stroke-width:4px
```

### Ciclo de vida de un archivo en Git: Working Directory → Staging → Repositorio

```mermaid
---
config:
  theme: neutral
  look: neo
---
flowchart TD
    A(["✨ File en Working Directory (cambios no stageados 🚨)"]) --"📥 git add"--> B["🟢 File pasa a Staging Area con sus respectivas modificaciones (preparado para commit)"]
    B --"💾 git commit -m 'mensaje'"--> C["🔶 File va al Repositorio (guardado en historial de commits)"]
    C --"✏️ Editar archivo"--> A

    %% Estilos avanzados
    style A fill:#FF5252,stroke:#D50000,stroke-width:4px,color:white
    style B fill:#651FFF,stroke:#0100CA,stroke-width:4px,color:white
    style C fill:#FFD600,stroke:#FF6D00,stroke-width:4px,color:black
    
    classDef start fill:#C8E6C9,stroke:#2E7D32,stroke-width:2px
    class A start

    %% Líneas gruesas y colores vibrantes
    linkStyle default stroke:#FA1446,stroke-width:4px
```

```mermaid
---
config:
  theme: neutral
  look: neo
---
flowchart TD
    A["Untracked file (e.g., a new file)"] --"git add"--> B["Staged"]
    B --"git commit"--> C["Committed"]
    D["Modified file"] --"git add"--> B

    %% Estilos avanzados
    style A fill:#FF5252,stroke:#D50000,stroke-width:4px,color:white
    style B fill:#651FFF,stroke:#0100CA,stroke-width:4px,color:white
    style C fill:#FFD600,stroke:#FF6D00,stroke-width:4px,color:black
    style D fill:#00C853,stroke:#005005,stroke-width:4px,color:white

    %% Líneas gruesas y colores vibrantes
    linkStyle default stroke:#FA1446,stroke-width:4px
```

---

## git switch vs git checkout vs git reset

Los tres comandos pueden parecer similares al principio, pero tienen propósitos muy distintos. Entender qué hace cada uno es clave para no cometer errores que afecten al historial.

#### **1. git switch**

- **Qué hace**:
    - Cambia entre **ramas** (ej: `git switch main`).
    - Crea y cambia a una rama nueva (`git switch -c nueva-rama`).
- **Diferencia clave**:
    - Especializado **solo para cambiar ramas** (más seguro y claro que `git checkout`).
    - No permite manipular commits individuales (para eso usa `git checkout <commit>`).

#### **2. git checkout**

- **Qué hace**:
    - Cambia ramas (**igual que `switch`**).
    - **Desplaza HEAD a un commit específico** (entra en _detached HEAD_):
        ```bash
        git checkout abc123  # HEAD apunta al commit abc123 (no a una rama).
        ```
    - Restaura archivos del repositorio al Working Directory (`git checkout -- archivo.txt`).
        
- **Diferencia clave**:
    - Es un **"navaja suiza"** (hace muchas cosas, lo que puede confundir).
    - `git switch` y `git restore` fueron creados para reemplazar sus funciones principales.

#### **3. git reset**
- **Qué hace**:
    - **Mueve HEAD y la rama actual** a un commit anterior (reescribe el historial).
    - Tres modos:
        - `--soft`: Conserva cambios en **Staging** (listos para commit).
        - `--mixed` (default): Conserva cambios en **Working Directory**.     
        - `--hard`: **Borra todo** (Staging + Working Directory).
            
- **Diferencia clave**:
    - **No cambia entre ramas**, sino que **modifica el historial** de la rama actual.

### **Tabla Comparativa**

|Comando|Cambia ramas|Desplaza HEAD a commit|Restaura archivos|Reescribe historial|
|---|---|---|---|---|
|`git switch`|✅ Sí|❌ No|❌ No|❌ No|
|`git checkout`|✅ Sí|✅ Sí (detached HEAD)|✅ Sí|❌ No|
|`git reset`|❌ No|✅ Sí (en misma rama)|❌ No|✅ Sí|

### **¿Cuándo usar cada uno?**

- Para **cambiar de rama**: `git switch` (recomendado) o `git checkout`.    
- Para **explorar commits viejos**: `git switch --detach <hash>` o `git checkout <hash>`.
- Para **deshacer commits locales**: `git reset --soft/--mixed`.
- Para **descargar archivos del repositorio**: `git restore` (o `git checkout -- archivo`).

👉 **Regla mnemotécnica**:

- `switch` → Solo ramas. 
- `checkout` → Ramas + commits + archivos.
- `reset` → Borrar/reescribir commits.
- `restore` → Solo archivos (el reemplazo moderno de la parte de archivos de checkout).

---

## HEAD Local vs HEAD Remoto

Aunque ambos se llamen "HEAD", representan conceptos distintos con propósitos distintos.

### Comportamiento de HEAD en local
- **HEAD local** es **dinámico**: se mueve constantemente para indicar dónde estás parado.
- Cambia con cada una de estas acciones:
  - `git switch` / `git checkout`
  - `git reset`
  - `git commit`
  - `git merge` / `git rebase`
- **Propósito**: Es tu marcador de posición de trabajo actual. Indica sobre qué rama (o commit, si está en *detached*) se aplicarán los próximos cambios.

### Comportamiento de HEAD en remoto (`origin/HEAD`)
- **`origin/HEAD`** es una **referencia simbólica** que vive en tu repositorio local.
- **Apunta** a la rama por defecto del repositorio remoto (normalmente `main` o `master`).
- **No cambia** automáticamente cuando tú creas ramas locales.
- **Propósito**: Es un "faro" informativo que te dice cuál es la rama principal del proyecto en el servidor.

### Ejemplo visual
```
En local:
HEAD → dummy1  (porque hiciste `git switch dummy1`)

En remoto:
origin/HEAD → origin/master (apunta a la rama principal del remoto)
origin/dummy1 existe como referencia remota, pero origin/HEAD no apunta ahí
```

### ¿Por qué esta diferencia?
- **HEAD local**: Responde a *"¿Dónde estoy trabajando ahora mismo?"*.
- **origin/HEAD**: Responde a *"¿Cuál es la rama principal de ese repositorio remoto?"*.

Son conceptos diferentes. El local se mueve contigo; el remoto es una etiqueta fija que te indica la rama oficial del proyecto.

> ⚠️ **Nota importante**: Aunque decimos que `origin/HEAD` es "estático", **no es inmutable**. Puede cambiar si el administrador del repositorio remoto cambia la rama por defecto en GitLab/GitHub (por ejemplo, de `master` a `main`). Al hacer `git fetch`, Git actualizará `origin/HEAD` para reflejar el nuevo estándar del servidor.