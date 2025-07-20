# Guía de Instalación y Configuración de Git y GitHub

## 🤓 Comandos básicos de terminal
Es importante primero conocer los [comandos básico de terminal](https://github.com/ErMonV/Git-GitHub-Notes/wiki/Comandos%E2%80%90basicos%E2%80%90de%E2%80%90terminal).

## 📌 Requisitos principales

### 🔹 Instalar Git (obligatorio)
- **Para qué sirve**: Control de versiones desde terminal
- **Descarga oficial**: [git-scm.com](https://git-scm.com/)

---

## 🛠️ Herramientas Opcionales (recomendadas)

### 1. Terminal Mejorada

#### 🔹 PowerShell 7
- **Ventajas**:
  - Más rápido y moderno que Git Bash
  - Autocompletado inteligente para comandos Git
  - Soporte para Oh My Posh y Terminal-Icons
- **Descarga**: [PowerShell 7](https://aka.ms/powershell-release?tag=stable)

### 2. Editor de Código con Soporte Git

#### 🔹 Visual Studio Code (VS Code)
- **Ventajas**:
  - Integración nativa con Git (commits, ramas, conflictos)
  - Extensión Git Graph para visualización avanzada
- **Descarga**: [code.visualstudio.com](https://code.visualstudio.com/)

### 3. Personalización de Terminal

#### 🔹 Oh My Posh (Terminal bonita y funcional)
- **Ventajas**:
  - Muestra la rama actual, cambios y estado del repo
  - Temas personalizables (ej: M365, Agnoster)
- **Guías de instalación**:
  - 📽 **Tutorial rápido**: [TikTok](https://vm.tiktok.com/ZMHgrVpwc/)
  - 📜 **Documentación oficial**: [ohmyposh.dev](https://ohmyposh.dev/docs/installation/windows)
  - 🎨 **Iconos para terminal**: [Terminal-Icons](https://www.powershellgallery.com/packages/Terminal-Icons/0.9.0)

### 4. Herramientas Visuales para Git (GUI)

#### 🔸 Git Graph (Extensión de VS Code)
- **Ventajas**:
  - Historial interactivo de commits
  - Manejo de ramas con un clic
- **Instalación**: Buscar "Git Graph" en VS Code o [descargar](https://marketplace.visualstudio.com/items?itemName=mhutchie.git-graph)

#### 🔸 GitKraken (Para equipos)
- **Ventajas**:
  - Interfaz drag-and-drop para conflictos
  - Integración con GitHub/GitLab
- **Descarga**: [gitkraken.com](https://www.gitkraken.com/)

---

## 📚 Recursos Adicionales

- 🎓 **Curso recomendado (Gratis)**: [Hello Git by MoureDev](https://github.com/mouredev/hello-git) (Ideal para principiantes)
- 📋 **Cheat Sheet de comandos Git**: [PDF](https://training.github.com/downloads/es_ES/github-git-cheat-sheet.pdf)

---

## ⚙️ Configuración Inicial de Git (Opcional)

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


## 🚀 Crear tu Primer Repositorio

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

1. Copiar URL desde GitHub/GitLab/Bitbucket
   ```bash
   git clone [URL-del-repositorio]
   ```
   
2. Entrar al directorio del proyecto
   ```bash
   cd repositorio
   ```
   
## 🔗 Conectar con GitHub (o similar)

1. Crear repositorio remoto
   - Ve a [GitHub.com](https://github.com/) y haz clic en "+ New repository"
   - Completa la información del repositorio
   - Sigue los pasos para inicializar repositorio local que vimos anteriormente
      - No inicialices con README si ya lo creaste localmente

2. Conectar repositorio local con remoto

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