# ⚙️ Configuraciones Iniciales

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
   git config --global init.default branch main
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

### Opción 1: Inicializar repositorio local

1. Crear carpeta para el proyecto
   ```bash
   mkdir mi-proyecto
   cd mi-proyecto
   ```

2. Inicializar repositorio Git
   ```bash
   git init
   ```

3. Crear primer archivo
   ```bash
   New-Item README.md
   ```

   Nota: A partir de aquí, puedes hacer otras modificaciones en el repositorio si así lo deseas, tal como editar el archivo.

4. Ver estado del repositorio
   ```bash
   git status
   ```

5. Agregar archivos al área de staging
   ```bash
   git add README.md
   
   # o para agregar todos los archivos:
   git add .
   ```

6. Hacer primer commit
   ```bash
   git commit -m "Primer commit: agregado README"
   ```
   
### Opción 2: Clonar repositorio existente

❗❗❗ NOTA: Para interactuar con repositorios privados en GitHub (o hacer push/pull de forma segura), necesitas realizar la [Configuración SSH](https://github.com/ErMonV/Git-GitHub-Notes/wiki/Configuracion%E2%80%90SSH)

1. Copiar URL desde GitHub/GitLab/Bitbucket
   ```bash
   git clone [URL-del-repositorio]
   ```
   
2. Entrar al directorio del proyecto
   ```bash
   cd repositorio
   ```
   
## 🔗 Cómo Conectar con GitHub (o similar)

❗❗❗ NOTA: Para interactuar con repositorios privados en GitHub (o hacer push/pull de forma segura), necesitas realizar la [Configuración SSH](https://github.com/ErMonV/Git-GitHub-Notes/wiki/Configuracion%E2%80%90SSH)

1. Crear repositorio remoto
   - Ve a [GitHub.com](https://github.com/) y haz clic en "+ New repository"
   - Completa la información del repositorio
   - Sigue los pasos para inicializar repositorio local que vimos anteriormente
      - No inicialices con README si ya lo creaste localmente

2. Conectar repositorio local con remoto por primera vez

   - Agregar origen remoto (cambia la URL por la tuya)

      ```bash
      git remote add origin https://github.com/tu-usuario/tu-repo.git
      ```
         
   - Ver remotos configurados
      ```bash
      git remote -v
      ```

3. Subir cambios (solo para el primer push)

   Subir cambios a la rama main
   
   ```bash
   git push -u origin main
   ```
   
   ❗❗❗ NOTA: En futuros pushes solo necesitarás: 
   ```bash
   git push
   ```