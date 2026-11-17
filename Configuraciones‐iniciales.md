# Configuraciones Iniciales, Creación de Repositorio Local y Conexión con Repositorio Remoto

## Tabla de Contenidos  
1. [Configuración inicial de Git](#%EF%B8%8F-configuración-inicial-de-git)  
2. [Crear repositorio local](#-crear-repositorio-local)  
3. [Ciclo de vida de un archivo](#%EF%B8%8F-ciclo-de-vida-de-un-archivo)  
4. [Conexión con repositorio remoto de GitHub](#-conexión-con-repositorio-remoto)  
   - 4.1. [Configuración de Git con autenticación SSH](#1-configuración-de-git-con-autenticación-ssh)  
   - 4.2. [Configurar conexión con el remoto](#2-configurar-conexión-con-el-remoto)  
      - 4.2.1. [Crear y usar nuevo repositorio](#21-crear-y-usar-un-nuevo-repositorio)  
      - 4.2.2. [Clonar y usar repositorio existente](#22-clonar-y-usar-un-repositorio-existente)  
   - 4.3. [Buena práctica: trabajar en otras ramas](#3-%EF%B8%8F-buena-práctica-crear-rama-de-trabajo)  
   - 4.4. [Buena práctica: mantenimiento post-fusión](#4-%EF%B8%8F-buena-práctica-mantenimiento-post-fusión)  

---

## ⚙️ Configuración inicial de Git

1. Configurar tu nombre de usuario en Git a nivel global (para todos tus repositorios).

   ```bash
   git config --global user.name "Tu Nombre"
   ```

2. Configuración que define el email asociado a tus commits en Git.
   
   ```bash
   git config --global user.email "tu@email.com"
   ```

3. Establecer 'main' como rama por defecto
   
   ```bash
   git config --global init.defaultBranch main
   ```

4. Otras configuraciones recomendadas:

   - Habilitar colores en la terminal

      ```bash
      git config --global color.ui auto
      ```
   
   - Configurar editor preferido (VS Code en este caso)

      ```bash
      git config --global core.editor "code --wait"
      ```

   - Verificar configuración

      ```bash
      git config --list
      ```
---

## 🚀 Crear repositorio local

1. Crear Working Directory en local

   ```bash
   mkdir mi-proyecto
   cd mi-proyecto
   ```

2. Inicializar repositorio Git

   ```bash
   git init # Crea un directorio .git donde se almacena el historial
   ```

3. Si es necesario, renombrar la rama principal:

   ```bash
   git branch -m main  # Cambia de 'master' a 'main'
   ```

4. Crear archivo en Working Directory local

   ```bash
   # Ejemplo para Windows
   New-Item README.md
   ```

   Nota: A partir de aquí, puedes hacer otras modificaciones en el repositorio si así lo deseas, tal como editar el archivo.

   - ⚠️ Buenas prácticas: Revisar el estado del repositorio local

      ```bash
      git status
      ```

5. Agregar archivos al área de staging

   ```bash
   # git add README.md
   
   # o para agregar todos los archivos:
   git add .
   ```

6. Hacer commit (guardar cambios en el historial de commits del repositorio)

   ```bash
   git commit -m "Primer commit: agregar README"
   ```

   5.1. Ver historial de commits

      ```bash
      git log
      ```
---

## ♻️ Ciclo de vida de un archivo

```mermaid
---
config:
  theme: neutral
  look: neo
---
flowchart TD
    A(["✨ File en Working Directory (cambios no stageados 🚨)"]) -- 📥 git add --> B["🟢 File pasa a Staging Area con sus respectivas modificaciones (preparado para commit)"]
    B -- "💾 git commit -m 'mensaje'" --> C["🔶 File va al Repositorio (guardado en historial de commits)"]
    C -- ✏️ Editar archivo --> A
    
    %% Estilos avanzados
    style A fill:#FF5252,stroke:#D50000,stroke-width:4px,color:white
    style B fill:#651FFF,stroke:#0100CA,stroke-width:4px,color:white  
    style C fill:#FFD600,stroke:#FF6D00,stroke-width:4px,color:black
    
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

## 🔗 Conexión con repositorio remoto

### 1. _**Configuración de Git con Autenticación SSH**_
❗❗❗ Es necesaria para interactuar con repositorios privados en GitHub (o hacer push/pull de forma segura).
Para más información visita: [Configuración de Git con Autenticación SSH](https://github.com/ErMonV/Git-GitHub-Notes/wiki/Configuracion%E2%80%90SSH)

---

### 2. _**Configurar conexión con el repositorio remoto de GitHub**_

### 2.1. _**Crear y usar un nuevo repositorio**_

1. Crear repositorio remoto (a menos que te vayas a conectar a un repositorio ya existente y clonarlo. Esto se explica más adelante):
   - Ve a [GitHub.com](https://github.com/) y haz clic en "+ New repository"
   - Completa la información del repositorio
   - Si aún no lo has hecho, sigue los pasos que vimos anteriormente para inicializar el repositorio local
   - ⚠️ No inicialices con README, .gitignore o LICENSE (para evitar conflictos)

2. Conectar repositorio local con repositorio remoto por primera vez

   - Agregar origen remoto (cambia la URL por la tuya, ya sea en formato HTTPS o SSH)

      ```bash
      # Opción 1: HTTPS (pide credenciales):
      git remote add origin https://github.com/usuario/repo.git
      # Opción 2: SSH (requiere clave configurada):
      git remote add origin git@github.com:usuario/repo.git
      
      # git remote configura una conexión con un repositorio remoto (solo guarda el URL del repositorio)
      # Este comando se usa cuando creas un repo local y quieres conectarlo a uno remoto por primera vez
      # No sube cambios (para eso necesitas git push)
      # ❗❗❗ Además, no establece upstream automáticamente (eso lo hace git push -u origin main).
      ```
         
   - ⚠️ Buenas prácticas: Se recomienda revisar los remotos configurados para:
      - Verificar que la URL remota se configuró correctamente.
      - Confirmar que los endpoints (fetch/push) apuntan al repositorio deseado.

      ```bash
      git remote -v # Este comando lista los repositorios remotos configurados y sus URLs.
      ```

3. ⚠️ Si el nuevo repositorio remoto está vacío ve directo al paso 4.

   Por otro lado, si el repositorio remoto ya contiene archivos (por ejemplo, el README.md que se crea opcionalmente al crear el repositorio) y tu repositorio local también tiene archivos, sigue este proceso para fusionar ambos historiales sin perder tus archivos locales:

   3.1. Descarga las referencias del remoto sin modificar tus archivos aún:

   ```bash
   git fetch origin
   ```
   - Qué hace: se comunica con el repositorio remoto (origin) y actualiza tus referencias remotas (por ejemplo, origin/main). No modifica tus archivos locales ni tu historial.
   - Para qué sirve:
     - Ver qué cambios nuevos hay en el remoto.
     - Prepararte para decidir si fusionar (git pull) o no.
   - Es la opción segura para inspeccionar qué hay nuevo en GitHub antes de mezclarlo con tu trabajo.

   3.2. Fusiona los historiales permitiendo que no estén relacionados:

   ```bash
   git pull origin main --allow-unrelated-histories # Es un atajo de fetch + merge
   ```

   - git pull descarga y fusiona automáticamente los cambios remotos en tu rama actual. Es un atajo de fetch + merge.
   - La opción --allow-unrelated-histories es necesaria porque tu repositorio local y el remoto tienen historiales independientes (no comparten un commit ancestro común). Sin ella, Git rechazaría la fusión.
   - Esto preservará tus archivos locales y traerá el README.md remoto.
   
   💡 Nota: Git puede abrir tu editor de texto para que confirmes el mensaje de commit automático de la fusión. Si ocurre, guarda y cierra el editor para aceptar el mensaje por defecto.

   3.3. Resuelve conflictos si Git te lo pide y luego confirma los cambios:
   
   Si hay conflictos, edítalos manualmente y luego:

   ```bash
   git add .
   git commit
   ```

   3.4. Sube los cambios fusionados al remoto (y omite el paso 4):

   ```bash
   git push -u origin main
   ```

4. Subir cambios a la rama (establecer upstream solo para el primer push)
   
   ```bash
   git push -u origin main # Sube los commits de main local a origin/main

   # ❗❗❗ El flag -u (o --set-upstream) vincula tu rama local con la remota, permitiendo futuros git push/pull sin especificar rama. Tu rama local (main) ahora "rastrea" automáticamente la rama remota (origin/main).
   ```

   - ⚠️ Buenas prácticas: revisar el historial:

      ```bash
      git log --oneline --graph --all  # Debe mostrar ambos historiales fusionados
      ```

      - Verifica que el historial local y remoto coincidan (confirma que el push se realizó correctamente).

      - Visualiza la estructura de ramas y commits, incluyendo los remotos (útil para detectar inconsistencias).

      - Confirma fusiones (ej: si usaste --allow-unrelated-histories, muestra el commit de merge).

---

### 2.2. _**Clonar y usar un repositorio existente**_

1. Copiar URL desde GitHub/GitLab/Bitbucket (ya sea en formato HTTPS o SSH)

   ```bash
   git clone [URL-del-repositorio]
   
   # Descarga una copia completa del repositorio remoto a tu máquina local, incluyendo:
   # - Todos los archivos del proyecto
   # - Todo el historial de commits
   # - Todas las ramas (aunque solo se checkout la rama principal)
   
   # Configuración automática que realiza:
   # 1. Guarda la URL del repositorio remoto bajo el nombre origin: "origin = https://github.com/usuariio/mi-proyecto.git"
   # 2. Crea una rama local idéntica a la rama principal del remoto (main/master)
   # 3. ❗❗❗ Configura el upstream (relación de seguimiento) entre:
   #    - Tu rama local principal (main/master)
   #    - La rama remota correspondiente (origin/main o origin/master)
   
   # ❗❗❗ Beneficio clave:
   # Al tener el upstream configurado automáticamente, puedes usar directamente:
   # - git pull (sin especificar origen/rama)
   # - git push (después del primer push con -u)
   ```

   - Si el repositorio remoto a clonar tiene un tamaño inusual puedes reducir el tiempo de descarga y el espacio del repositorio clonando solo el historial más reciente:

      ```bash
      git clone --depth 1 [URL]  # Solo clona el historial más reciente

      # Para recuperar el historial completo después:
      git fetch --unshallow
      ```
   
2. Entrar al directorio clonado del proyecto

   ```bash
   cd repositorio
   ```

   ⚠️ Buenas prácticas: Primeras acciones recomendadas:
      - Visualizar todas las ramas (locales y remotas)

         ```bash
         git branch -a

         # Te muestra el panorama completo del repositorio
         # Las ramas remotas aparecen como remotes/origin/nombre-rama
         # Ayuda a identificar en qué rama debes trabajar (normalmente main/master o ramas de desarrollo)
         ```

      - Configurar la rama principal (si no se hizo automáticamente):

         ```bash
         git checkout main  # o "master" según el repositorio

         # Asegura que estás trabajando en la rama base correcta (evita modificar accidentalmente otras ramas)
         # Previene el estado "detached HEAD" (que ocurre si accidentalmente haces checkout directamente a un commit)
         # Sincroniza tu copia local con la rama principal remota
         ```

      - Sincronizar cambios recientes:

         ```bash
         git pull # ❗❗❗ Dado lo explicado anteriormente, ya no necesitas hacer git pull origin main la primera vez

         # Actualiza tu rama local con los últimos cambios del remoto (evita conflictos posteriores)
         # Como el clone ya configuró el upstream, no necesitas especificar origen/rama
         # Especialmente importante si otros colaboradores han subido cambios después de que clonaste
         ```

      - [Crear una rama nueva para trabajar](#3-buena-práctica-crear-rama-de-trabajo)  
   
3. Subir cambios a la rama:

   - Para rama principal existente (main/master):

      ```bash
      git push
      # ❗❗❗ Dado lo explicado anteriormente, ya no necesitas hacer git push -u origin main la primera vez
      # Funciona gracias al upstream configurado por clone
      ```

   - Para ramas nuevas (como mi-rama):

      ```bash
      # Primer push (establece upstream):
      git push -u origin mi-rama
      # Pushes posteriores:
      git push
      ```

   - ⚠️ Buenas prácticas: revisar el historial:

      ```bash
      git log --oneline --graph --all  # Debe mostrar ambos historiales fusionados
      ```
---

### 3. _**⚠️ Buena práctica: Crear rama de trabajo**_

Ahora que tu `main` está sincronizada y estable en el remoto, la **mejor práctica** es crear una rama nueva para trabajar, especialmente si planeas hacer cambios experimentales o añadir nuevas funcionalidades. Aquí está el flujo recomendado:

1. **Crea una rama nueva** (desde `main` local, que ya está sincronizada con el remoto):

   ```bash
   git checkout -b feature/nueva-funcionalidad  # Crea y cambia a la rama
   # "feature/nueva-funcionalidad" es el nombre de una SOLA rama. Es una convención de nomenclatura para organizar mejor las ramas.
   ```

   - **Convención de nombres**: Usa prefijos como `feature/`, `fix/`, o `docs/` para organizar (ej: `feature/search-algorithm`).

2. **Trabaja en tu rama y haz commits**:

   ```bash
   git add .
   git commit -m "Implementa búsqueda binaria"
   ```

3. **Sube la nueva rama al remoto por primera vez**:

   ```bash
   git push -u origin feature/nueva-funcionalidad  
   # El flag `-u` vincula la nueva rama local (feature/nueva-funcionalidad) con el repositorio remoto.
   ```

   - **Nota**: Desde el segundo push, solo necesitarás `git push`.
   - La rama remota se crea automáticamente con el mismo nombre que la local.

4. **Cuando termines, haz merge con `main`**:

   - Opción A - **Merge directo (solo para proyectos personales)**:

      Consulta [aquí](https://github.com/ErMonV/Git-GitHub-Notes/wiki/Merge%E2%80%90de%E2%80%90ramas#3-pasos-para-hacer-un-merge) los pasos para hacer un merge

      ```bash
      git switch main # Cambia a la rama main
      git fetch --all  # (Opcional) Actualiza todas las ramas remotas en tu local. Úsalo si trabajas con múltiples ramas remotas (ej: main, develop, staging) y necesitas ver el estado completo del repositorio remoto
      git pull origin main  # Asegura que el main esté al día

      git merge feature/nueva-funcionalidad # Fusiona la nueva rama en la rama actual
      ```

   - Opción B - **Pull Request (recomendado)**: Crea un **Pull Request (PR)** en GitHub para revisar los cambios con los miembros de tu equipo antes de fusionar.

---
### 4. _**⚠️ Buena práctica: Mantenimiento post-fusión**_

1. **Después de fusionar** (hacer merge) con `main`:

   - **En la remota**:  

     ```bash
     git push origin --delete feature/nombre-rama # Borra la rama remota del repo en origin
     # O la versión corta:
     git push origin :feature/nombre-rama
     ```

   - **En la local**:  

     ```bash
     git branch -d feature/nombre-rama  # Borra la rama local (solo si está fusionada)
     git branch -D feature/nombre-rama  # Fuerza borrado (si no está fusionada)
     ```

2. **Si usas Pull Requests (PR) en GitHub**:  
   - GitHub ofrece un botón **"Delete branch"** al mergear el PR.  
   - **Habilita la opción automática** en ajustes del repo:  
     *Settings > General > Pull Requests > "Automatically delete head branches"*.

3. **Verifica ramas obsoletas**:  

   ```bash
   git fetch --prune origin  # Sincroniza y borra referencias locales de ramas remotas eliminadas.
   ```

#### ✅ **Beneficios Clave**  
1. **Al trabajar con ramas (`feature/`, `fix/`, etc.)**:  
   - 🛡️ **`main` siempre estable**: Solo contiene código probado y fusionado.  
   - 🔄 **Trabajo aislado**: Si falla tu rama, `main` no se afecta.  
   - 👥 **Colaboración eficiente**: Permite revisiones via Pull Requests (PRs). 
2. **Al borrar ramas fusionadas**:  
   - 🧟 **Evita "ramas zombie"**: Elimina ramas remotas/locales sin uso.  
   - 🧹 **Reduce confusión**: Menos ramas = más claridad en el repositorio.  
   - 💾 **Optimiza espacio** (aunque el impacto es mínimo en Git).   

#### ⚠️ **Qué Evitar**  
- **Trabajar directamente en `main`**: Riesgo de romper el código estable.  
- **Fusionar sin revisar**: Siempre usa PRs para validar cambios.  
- **Borrar ramas útiles**:  
  - Si otros colaboradores las usan.  
  - Si son ramas de larga vida (ej: `dev`, `staging`).  
