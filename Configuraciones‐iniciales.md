# ⚙️ Configuraciones Iniciales

## Tabla de Contenidos
1. [Configuración Inicial de Git](#️-configuración-inicial-de-git)
2. [Crear tu Primer Repositorio](#-cómo-crear-tu-primer-repositorio)
3. [Ciclo de Vida de un Archivo](#ciclo-de-vida-de-un-archivo)
4. [Conectar con GitHub](#-cómo-conectar-con-github-o-similar)
   - 4.1. [Crear y Usar Nuevo Repositorio](#para-crear-y-usar-un-nuevo-repositorio)
   - 4.2. [Clonar Repositorios Existentes](#clonar-repositorios-existentes)

---

## ⚙️ Configuración Inicial de Git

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

## 🚀 Cómo Crear tu Primer Repositorio

1. Crear Working Directory en local
   ```bash
   mkdir mi-proyecto
   cd mi-proyecto
   ```

2. Inicializar repositorio Git
   ```bash
   git init # Crea un directorio .git donde se almacena el historial
   ```
   - Si es necesario, renombrar la rama principal:
      ```bash
      git branch -m main  # Cambia de 'master' a 'main'
      ```

3. Crear primer archivo en Working Directory local
   ```bash
   # Ejemplo para Windows
   New-Item README.md
   ```

   Nota: A partir de aquí, puedes hacer otras modificaciones en el repositorio si así lo deseas, tal como editar el archivo.

   3.1. Ver estado del repositorio
      ```bash
      git status
      ```

4. Agregar archivos al área de staging
   ```bash
   # git add README.md
   
   # o para agregar todos los archivos:
   git add .
   ```

5. Hacer primer commit (guardar cambios en el historial de commits del repositorio)
   ```bash
   git commit -m "Primer commit: agregar README"
   ```
   5.1. Ver historial de commits
      ```bash
      git log
      ```

## Ciclo de vida de un archivo

```mermaid
flowchart TD
    A(["✨ File en Working Directory (cambios no stageados 🚨)"]) --"📥 git add"--> B["🟢 File pasa a Staging Area con sus respectivas modificaciones (preparado para commit)"]
    B --"💾 git commit -m 'mensaje'"--> C["🔶 File va al Repositorio (guardado en historial de commits)"]
    C --"✏️ Editar archivo"--> A

    %% Estilos mejorados
    style A fill:#E1F5FE,stroke:#039BE5,stroke-width:2px
    style B fill:#E8F5E9,stroke:#43A047,stroke-width:2px
    style C fill:#FFF9C4,stroke:#FFD600,stroke-width:2px
    
    classDef start fill:#C8E6C9,stroke:#2E7D32,stroke-width:2px
    class A start
```

```mermaid
flowchart TD
	A["Untracked file (e.g., a new file)"] --"git add"--> B["Staged"]
	B --"git commit"--> C["Committed"]
	D["Modified file"] --"git add"--> B
```
   
## 🔗 Cómo Conectar con GitHub (o similar)

### ❗❗❗ Necesitas realizar primero la [Configuración SSH](https://github.com/ErMonV/Git-GitHub-Notes/wiki/Configuracion%E2%80%90SSH) para interactuar con repositorios privados en GitHub (o hacer push/pull de forma segura)

### Para crear y usar un nuevo repositorio:

1. Crear repositorio remoto (a menos que te vayas a conectar a un repositorio ya existente y clonarlo. Esto se explica más adelante):
   - Ve a [GitHub.com](https://github.com/) y haz clic en "+ New repository"
   - Completa la información del repositorio
   - Sigue los pasos para inicializar repositorio local que vimos anteriormente
      - No inicialices con README si ya lo creaste localmente

2. Conectar repositorio local con repositorio remoto por primera vez

   - Agregar origen remoto (cambia la URL por la tuya, ya sea en formato HTTPS o SSH)

      ```bash
      # HTTPS (pide credenciales):
      git remote add origin https://github.com/usuario/repo.git
      # SSH (requiere clave configurada):
      git remote add origin git@github.com:usuario/repo.git
      
      # Configura una conexión con un repositorio remoto (solo guarda el URL del repositorio)
      # Se usa este comando cuando creas un repo local y quieres conectarlo a uno remoto por primera vez
      # No sube cambios (para eso necesitas git push)
      # ❗❗❗ No establece upstream automáticamente (eso lo hace git push -u origin main).
      ```
         
   - Ver remotos configurados
      ```bash
      git remote -v # Este comando lista los repositorios remotos configurados y sus URLs.
      ```

3. Subir cambios a la rama (establecer upstream solo para el primer push)
   
   ```bash
   git push -u origin main # Sube los commits de main local a origin/main

   # ❗❗❗ Ahora sí, se establece la relación de tracking (upstream) entre la rama local main y la rama remota origin/main
   # Es -u lo que configura tu rama local (main) para que "rastree" automáticamente la rama remota (origin/main).
   # ❗❗❗ Esto permite que en el futuro solo necesites usar git push o git pull sin especificar la rama remota.
   ```

### Clonar repositorios existentes:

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
   
2. Entrar al directorio clonado del proyecto
   ```bash
   cd repositorio
   ```
   ⚠️ Primeras acciones recomendadas:
      - Ver todas las ramas (locales y remotas)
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
      - Crear una rama nueva para trabajar (buena práctica):
         ```bash
         git checkout -b mi-rama

         # Nunca trabajes directamente en main/master (para no romper el código estable)
         # Aísla tus cambios en una rama específica para esa funcionalidad/arreglo
         # Facilita el control de versiones y la revisión de código
         # Permite trabajar en múltiples features simultáneamente sin conflictos
         ```
   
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