# Ramp Up de Visual Studio Code — Mi setup personalizado (Paso a paso)

**Objetivo:** dejar VS Code exactamente como te gusta **rápido**, entender lo básico de la **interfaz y comandos**, y tener un plan de **recuperación** cuando reinstales.

---

## 🗂️ Índice

1. **Preparación inicial**
    1. Instalación de extensiones esenciales
    2. Configuración básica (`settings.json`)
    3. Extras (Peacock, Pets, CodeSnap)
        
2. **Flujo diario de trabajo**
    1. Al comenzar el día
    2. Durante la edición
    3. Al terminar la sesión
        
3. **Interfaz de Visual Studio Code**
    1. Barra superior (Title Bar y Menú)
    2. Barra lateral izquierda (Activity Bar)
    3. Panel lateral (Sidebar)
    4. Editor (Editor Group)
    5. Barra superior del editor (Tabs y Breadcrumbs)
    6. Panel inferior (Panel Bar)
    7. Barra inferior (Status Bar)
    8. Minimap
    9. Paleta de comandos
    10. Extensiones y personalización
        
4. **Activity Bar (barra izquierda) en detalle**
    1. Run and Debug (Ejecución y Depuración)
    2. Source Control (Git)
        
5. **Shortcuts**
    - Comandos esenciales (para teclado SPANISH MX)
    - ¿Qué es realmente la paleta de comandos?
        
6. **¿Cómo abrir tu proyecto?**
    1. Open Folder
    2. Open Workspace
        
7. **Temas por aprender más adelante**
    1. Emmet
    2. Snippets

---

## ⚙️ Preparación inicial

1. **Instala tus extensiones esenciales** (usa tu lista de extensiones que encontrarás más adelante en esta guía).

- Opción 1: `Ctrl + Shift + X` para abrir **Extensions** e instalar manualmente.
    
- Opción 2: Instalar con `code --install-extension nombre-de-la-extension` desde PowerShell.
    
2. **Establece tus configuraciones**
	1. `Ctrl + Shift + P` → _Preferences: Open Settings (JSON)_
	2. Pegar el `settings.json` de esta guía
    
---

### 1. 📦 Instalación de extensiones esenciales

#### Opción 1: `Ctrl + Shift + X` para abrir **Extensions** e instalar manualmente.
    
#### Opción 2: Instalación (PowerShell/Windows).

**Instalación (PowerShell/Windows):**

```bash
code --install-extension nombre-de-la-extension # Reemplazar con cada uno de los nombres de la lista
```

**Lista (copia/pega IDs en el comando anterior):**

```bash
# Python Esencial
ms-python.python
ms-python.vscode-pylance
ms-python.debugpy
ms-python.vscode-python-envs

# Inteligencia Artificial
github.copilot
github.copilot-chat
visualstudioexptteam.vscodeintellicode
visualstudioexptteam.intellicode-api-usage-examples

# Git & Control de Versiones
eamodio.gitlens
mhutchie.git-graph

# Temas & UI
benjaminbenais.copilot-theme
whizkydee.material-palenight-theme
johnpapa.vscode-peacock
oderwat.indent-rainbow
tonybaloney.vscode-pets

# Markdown & Documentación
yzhang.markdown-all-in-one
bierner.markdown-mermaid
aaron-bond.better-comments

# Productividad
christian-kohler.path-intellisense
esbenp.prettier-vscode
adpyke.codesnap
kisstkondoros.vscode-gutter-preview

# Base de Datos
mtxr.sqltools
mtxr.sqltools-driver-sqlite

# Colaboración
ms-vsliveshare.vsliveshare
```

---

### 2. ⚙️ Configuración básica `settings.json`

1. Corre `Ctrl + Shift + P`, escribe "_Preferences: Open Settings (JSON)_" y da click.
    
2. Pega lo siguiente en tu archivo `settings.json`:

```json
{
    // Desactiva las notas de la versión al actualizar VS Code
    "update.showReleaseNotes": false,

    // Extensión Python: Completa automáticamente los paréntesis en funciones
    "python.analysis.completeFunctionParens": true,
    
    // SQLTools: Usa Node.js como runtime para la extensión SQL
    "sqltools.useNodeRuntime": true,

    // Terminal: Establece PowerShell como terminal por defecto en Windows
    "terminal.integrated.defaultProfile.windows": "PowerShell",
    
    // Editor: Habilita sugerencias rápidas en strings y comentarios
    "editor.quickSuggestions": {
        "strings": "on",      // Sugerencias dentro de cadenas de texto
        "comments": "on"      // Sugerencias dentro de comentarios
    },
    
    // Editor: Autocompletado con tabulador - completa con Tab cuando hay sugerencias
    "editor.tabCompletion": "on",
    
    // Editor: Efecto de expansión en el parpadeo del cursor - el cursor se expande y contrae
    "editor.cursorBlinking": "expand",
    
    // Editor: Edición vinculada (edita simultáneamente tags HTML/XML de apertura y cierre)
    "editor.linkedEditing": true,
    
    // Editor: Líneas guía verticales en las columnas 100 (dos líneas)
    "editor.rulers": [100, 100],
    
    // Editor: Desplazamiento suave al navegar por el código - animación al hacer scroll
    "editor.smoothScrolling": true,

    // Editor: Resaltado de línea actual - resalta toda la línea donde está el cursor
    "editor.renderLineHighlight": "all",

    // Git: Fetch automático de cambios remotos - actualiza automáticamente el repositorio
    "git.autofetch": true,

    // Archivos: Guardado automático cuando cambias de ventana - guarda al cambiar de aplicación
    "files.autoSave": "onWindowChange",
    
    // Archivos: Excluir estos tipos de archivos y carpetas del explorador
    "files.exclude": {
        "**/.git": true,          // Carpeta .git de control de versiones
        "**/.svn": true,          // Carpeta .svn de Subversion
        "**/.hg": true,           // Carpeta .hg de Mercurial
        "**/.DS_Store": true,     // Archivos de metadatos de macOS
        "**/Thumbs.db": true      // Archivos de miniaturas de Windows
    },

    // Workbench: Tema de color oscuro moderno - tema visual de VS Code
    "workbench.colorTheme": "Default Dark Modern",

    // Workbench: Tema de iconos de archivos - Seti icon theme para iconos de archivos
    "workbench.iconTheme": "vs-seti",

    // Peacock: Configuración de colores para diferenciar proyectos
    "peacock.surpriseMeFromFavoritesOnly": true,      // Solo usar colores favoritos
    "peacock.affectTitleBar": true,                   // Aplicar color a la barra de título
    "peacock.affectActivityBar": true,                // Aplicar color a la barra de actividad
    "peacock.affectStatusBar": true,                  // Aplicar color a la barra de estado
    "peacock.favoriteColors": [                       // Lista de colores favoritos predefinidos
    { "name": "Forest Green",   "value": "#1B2E25" }, // Verde bosque oscuro
    { "name": "Teal Dark",      "value": "#062020" }, // Verde azulado oscuro
    { "name": "Midnight Blue",  "value": "#181C36" }, // Azul medianoche
    { "name": "Plum Dark",      "value": "#27172E" }, // Ciruela oscuro
    { "name": "Maroon Deep",    "value": "#271011" }  // Granate profundo
    ],

    // CodeSnap: Configuración para capturas de código
    "codesnap.transparentBackground": true,           // Fondo transparente en capturas
    "codesnap.boxShadow": "rgba(0, 0, 0, 0.4) 5px 10px 20px", // Sombra del recuadro
    "codesnap.containerPadding": "20px",              // Relleno interno del contenedor

    // VSCode Pets: Configuración de la mascota virtual
    "vscode-pets.petSize": "medium",                  // Tamaño mediano de la mascota
    "vscode-pets.petColor": "white",                  // Color blanco para la mascota
    "vscode-pets.throwBallWithMouse": true,           // Lanzar pelota con el ratón

    // Markdown: Configuración de la extensión Markdown
    "markdown.extension.toc.updateOnSave": false,     // No actualizar TOC automáticamente al guardar
    "markdown.extension.toc.orderedList": true        // Usar listas ordenadas en la tabla de contenido
}
```

---

### 📦 Extras (Peacock, Pets, CodeSnap)

**Peacock (colores por proyecto)**

Cada que abras un proyecto en una nueva ventana, se sugiere realizar:

```text
Ctrl + Shift + P → "Peacock: Change to Favorite Color"
```

Para cambiar el color de cada ventana y diferenciar los proyectos.

**Markdown All in One (actualizar tabla de contenido)**

Al terminar de documentar algo en markdown, se sugiere agregar una tabla de contenido (TOC):

```text
Ctrl + Shift + P → "Markdown All in One: Update Table of Contents"
```

Para corregir o actualizar la tabla de contenidos (TOC) manualmente cuando tú lo decidas.

**CodeSnap (capturas de código)**

```text
Ctrl + Shift + P → "CodeSnap: Take Snapshot"
```

**VSCode Pets (mascota)**

```text
Ctrl + Shift + P → "VSCode Pets: Create Pet"
```

---

## 🎮 Flujo diario de trabajo

### 🟢 Al comenzar el día

1. **Abrir tu proyecto**: Selecciona `file` -> `Open folder...` (o bien, pulsa `Ctrl + K` seguido inmediatamente de `Ctrl + O`) para seleccionar la carpeta raíz de tu proyecto. Esto cargará todos los archivos en el explorador de VS Code.

2. **Abrir la terminal integrada**: presiona `Ctrl + ñ`. Aquí correrás tus comandos sin salir de VS Code.

3. **Activar entorno virtual de Python**:

* En **Linux/Mac (venv)**: `source .venv/bin/activate`

* En **Windows (venv)**: `.venv\Scripts\activate`

* En **Anaconda**: `conda activate mi_entorno`

   ![Virtual environment anaconda](https://github.com/ErMonV/git-and-github-guide/blob/main/images/vs‐code‐guide/pic2.png)

De esta manera aseguras que trabajas con las librerías correctas de tu proyecto.

4. **Probar tu código rápidamente**: abre la Paleta de Comandos (`Ctrl + Shift + P`), escribe *Run Python File* y ejecútalo para verificar que todo funciona.

### ✏️ Durante la edición

1. **Editar código**: escribe y, si lo tienes, aprovecha GitHub Copilot para sugerencias.

2. **Guardar cambios**: `Ctrl + S`. Recuerda que tu configuración ya aplica formateo automático.

3. **Depuración cuando sea necesario**: coloca breakpoints con `F9` y corre el debugger con `F5` para analizar paso a paso.

4. **Usar la Paleta de Comandos**: si olvidas un atajo, `Ctrl + Shift + P` es tu “Google interno” para acceder a cualquier acción.

### 🔴 Al terminar la sesión

1. **Guardar todo lo abierto**: `Ctrl + K` luego `S` guarda todos los archivos en pestañas.

2. **Cerrar pestañas activas**: `Ctrl + W`.

3. **Cerrar la ventana de VS Code**: `Ctrl + Shift + W` para terminar tu sesión de trabajo.

💡 Consejo: repite este flujo siempre que uses VS Code y en pocos días lo tendrás memorizado de forma natural.

---

## Interfaz de VS Code explicada

![VS code interface](https://github.com/ErMonV/git-and-github-guide/blob/main/images/vs‐code‐guide/pic3.png)

### Barra superior (Title Bar y Menú)

![VS code interface](https://github.com/ErMonV/git-and-github-guide/blob/main/images/vs‐code‐guide/pic3-2.png)

- **Title Bar**: en la parte más arriba. Ahí ves el nombre del archivo abierto, la ruta y botones estándar (minimizar, maximizar, cerrar).
    
- **Menú principal**: (Archivo, Editar, Ver, Ejecutar, Terminal, Ayuda, etc.). Aquí están todas las funciones clásicas:
    
    - **Archivo** → abrir, guardar, cerrar proyectos.
        
    - **Editar** → copiar, pegar, buscar, reemplazar.
        
    - **Ver** → mostrar/ocultar paneles, dividir la vista.
        
    - **Ejecutar** → correr programas y depurar.
        
    - **Terminal** → abrir terminal integrada.
        
    - **Ayuda** → documentación, versión, atajos.

### Barra lateral izquierda (Activity Bar)

La columna con íconos. Permite cambiar entre secciones principales:

- **Explorer (archivos)**: muestra la estructura de carpetas y archivos del proyecto.

   ![Explorer](https://github.com/ErMonV/git-and-github-guide/blob/main/images/vs‐code‐guide/pic4.png)
    
- **Search (buscar)**: búsqueda de texto en todos los archivos.

   ![Search](https://github.com/ErMonV/git-and-github-guide/blob/main/images/vs‐code‐guide/pic5.png)
    
- **Source Control (control de versiones)**: integración con Git y repositorios.

   ![Source control](https://github.com/ErMonV/git-and-github-guide/blob/main/images/vs‐code‐guide/pic6.png)
    
- **Run and Debug (ejecución y depuración)**: iniciar programas con puntos de ruptura.

   ![Run and debug](https://github.com/ErMonV/git-and-github-guide/blob/main/images/vs‐code‐guide/pic7.png)
    
- **Extensions (extensiones)**: instalar plugins para añadir funcionalidades (Python, themes, etc.).

   ![Extensions](https://github.com/ErMonV/git-and-github-guide/blob/main/images/vs‐code‐guide/pic1.png)
    
👉 Puedes añadir o quitar íconos según lo que uses más.

### Sidebar / Panel lateral

Depende de lo que abras en la barra de actividad:

- Si tienes abierto **Explorer**, ves tus carpetas y archivos.
    
- Si seleccionas **Search**, aparece el buscador global.
    
- Si seleccionas **Git**, aparece el panel para commits, branches, etc.

### Editor (Editor Group)

![Editor](https://github.com/ErMonV/git-and-github-guide/blob/main/images/vs‐code‐guide/pic8.png)

Es el área principal, donde escribes el código.

- Se pueden abrir múltiples archivos en pestañas.
    
- Puedes **dividir en columnas** (vertical/horizontal) para ver varios archivos a la vez.
    
- Cada archivo muestra resaltado de sintaxis según el lenguaje detectado.

### Barra superior del editor (Breadcrumbs y Tabs)

![Tabs](https://github.com/ErMonV/git-and-github-guide/blob/main/images/vs‐code‐guide/pic9.png)

- **Tabs**: pestañas de los archivos abiertos.
    
- **Breadcrumbs** (opcional, arriba del editor): muestra la ruta del archivo actual y permite navegar entre carpetas/clases/funciones.

### Panel inferior (Panel / Panel Bar)

![Panel inferior](https://github.com/ErMonV/git-and-github-guide/blob/main/images/vs‐code‐guide/pic10.png)

Aquí se muestran herramientas de apoyo:

- **Terminal integrada** → puedes ejecutar comandos sin salir de VS Code.
    
- **Problemas (Problems)** → lista errores y advertencias detectados.
    
- **Output** → salida de programas, compiladores o extensiones.
    
- **Debug Console** → resultados mientras depuras código.

### Barra inferior (Status Bar)

![Barra inferior](https://github.com/ErMonV/git-and-github-guide/blob/main/images/vs‐code‐guide/pic11.png)

La franja azul en la parte de abajo:

- Muestra información del archivo actual:
    
    - Lenguaje detectado (Python, C++, HTML…).
        
    - Rama de Git en la que estás.
        
    - Errores o advertencias.
        
    - Espacios o tabulaciones (indentación).
        
    - Codificación de caracteres (UTF-8).
        
    - Línea y columna donde está el cursor.
        
- También aparecen botones de extensiones activas.

### Minimap (Mapa de código)

![Minimap](https://github.com/ErMonV/git-and-github-guide/blob/main/images/vs‐code‐guide/pic12.png)

A la derecha del editor, una vista reducida de todo tu archivo.  
Sirve para navegar rápidamente en archivos largos.

### Command Palette (Paleta de Comandos)

![Command palette](https://github.com/ErMonV/git-and-github-guide/blob/main/images/vs‐code‐guide/pic13.png)

Con **Ctrl + Shift + P** (o Cmd en Mac), aparece una caja de búsqueda para ejecutar cualquier comando de VS Code sin navegar por menús.

### Extensiones y personalización

- VS Code es minimalista por defecto.
    
- Puedes instalar extensiones para nuevos lenguajes, depuradores, themes, linters, etc.
    
- Todo se gestiona desde el ícono de **Extensions** en la Activity Bar.

### 📌 En resumen:

- **Arriba** → menú principal.
    
- **Izquierda** → íconos de navegación (archivos, búsqueda, Git, extensiones).
    
- **Centro** → editor de código.
    
- **Abajo** → barra de estado + panel de herramientas (terminal, problemas).
    
- **Derecha** → minimapa de código.
    
---

## Activity Bar (barra izquierda) en detalle

### 🐍 Run and Debug (Ejecución y Depuración)

La pestaña **Run and Debug** (ícono de ▶️ con un insecto 🐞) es donde puedes **ejecutar** tu programa y **depurarlo paso a paso**.  
Está pensada para ayudarte a entender qué hace tu código en tiempo real.

#### 1. Iniciar depuración rápidamente

- Haz clic en el botón **Run and Debug**.
    
- Si es la primera vez, VS Code te preguntará qué entorno usar → elige **Python**.
    
- Por defecto, correrá el archivo abierto (`Python: Current File`).
    
👉 Esto equivale a ejecutar tu archivo con un depurador activado, mucho más poderoso que solo usar "Run Python File".

#### 2. Configuración (`launch.json`)

El archivo `.vscode/launch.json` te permite personalizar cómo se ejecuta el programa.

Ejemplo mínimo:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Python: Archivo actual",
      "type": "python",
      "request": "launch",
      "program": "${file}",
      "console": "integratedTerminal"
    }
  ]
}
```

- `"program": "${file}"` → ejecuta el archivo abierto.
    
- `"console": "integratedTerminal"` → usa la terminal integrada de VS Code.

Puedes tener varias configuraciones (por ejemplo: archivo actual, tests unitarios, Flask/Django, etc.) y elegir cuál correr desde un menú desplegable.

#### 3. Paneles principales del depurador

![Debug panel](https://github.com/ErMonV/git-and-github-guide/blob/main/images/vs‐code‐guide/pic14.png)

Cuando corres en modo debug, se activa una **barra flotante** y el **panel lateral** muestra 4 secciones clave:

- **Variables** → muestra el valor de todas las variables en el alcance actual (local/global).
    
- **Watch** → puedes escribir expresiones personalizadas para monitorearlas en vivo (`len(lista)`, `x > 10`).
    
- **Call Stack** → indica la pila de llamadas: en qué función estás y cómo llegaste ahí.
    
- **Breakpoints** → lista de todos tus puntos de interrupción (puedes activarlos/desactivarlos).

#### 4. Comandos esenciales de depuración

Con teclas rápidas o la barra flotante:

- **F9** → Añadir/Quitar breakpoint en la línea.
    
- **F5** → Iniciar o continuar depuración.
    
- **F10 (Step Over)** → Ejecuta la siguiente línea **sin entrar** a las funciones.
    
- **F11 (Step Into)** → Entra dentro de la función que se llama en esa línea.
    
- **Shift + F11 (Step Out)** → Sale de la función actual y vuelve al nivel superior.
    
- **Shift + F5** → Detener la depuración.
    
- **Ctrl + Shift + F5** → Reiniciar el programa desde cero.

#### 5. Tipos de breakpoints

- **Normales** → detienen la ejecución en la línea marcada.
    
- **Condicionales** → se activan solo si se cumple una condición (`x == 5`).
    
- **Logpoints** → en lugar de detener, imprimen un mensaje en consola (muy útil para debug sin `print()`).

👉 Se configuran con clic derecho sobre el breakpoint.

#### 6. Debug interactivo con input

El debug funciona también con programas que piden datos al usuario:

```python
def procesar_edad(edad):
    if edad < 0: return "Edad inválida"
    elif edad < 18: return "Menor de edad"
    elif edad < 65: return "Adulto"
    else: return "Adulto mayor"

def main():
    while True:
        edad = int(input("Ingresa tu edad (0 para salir): "))
        if edad == 0:
            break
        print(procesar_edad(edad))

if __name__ == "__main__":
    main()
```

Si pones breakpoints dentro del ciclo, puedes inspeccionar cómo cambia `edad` en cada iteración.

#### 7. Herramientas adicionales

- **Debug Console (Ctrl + Shift + Y)** → ejecutar comandos de Python mientras depuras.
    
- **Hover sobre variables** → al pasar el mouse sobre una variable, aparece su valor actual.
    
- **pdb en Debug Console** → usar comandos del depurador de Python (`p variable`, `c`, `n`).

#### 📌 **En resumen**:

- **Run and Debug** es el corazón de la depuración en VS Code.
    
- Te permite **parar en puntos clave, inspeccionar variables y ejecutar paso a paso**.
    
- Es más eficiente que usar `print()` porque ves el estado interno del programa en vivo.

---

### 🌱 Source Control (Git)

La pestaña **Source Control** te permite trabajar con Git sin salir de VS Code.  
El ícono es una ramita con bolitas (🌱).

#### 1. Inicializar repositorio

- Si tu proyecto aún no está en Git, verás un botón **Initialize Repository**.
    
- Al dar clic, VS Code ejecuta:
    
    ```bash
    git init
    ```
    
- Se crea una carpeta oculta `.git` donde se guarda el historial. 

#### 2. Área de cambios (Changes)

![Source control changes](https://github.com/ErMonV/git-and-github-guide/blob/main/images/vs‐code‐guide/pic15.png)

Cuando modificas archivos aparecen en **Changes**.

- Un **M** (Modified) indica que cambiaste un archivo.
    
- Un **U** (Untracked) indica archivo nuevo sin seguimiento.
    
- Un **D** (Deleted) indica archivo borrado.
    
Puedes:

- Dar clic en `+` → **Stage Changes** (añade el archivo al área de preparación).
    
- Dar clic en `-` → **Unstage** (lo quitas del área).
    
- Dar clic en el archivo → ver diferencias línea por línea (diff).
    
#### 3. Hacer commits

- Una vez que los cambios están en _Staged Changes_, escribe un mensaje en la caja superior.
    
- Presiona **Ctrl + Enter** o el ícono ✔ → hace commit:
    
    ```bash
    git commit -m "mensaje"
    ```
    
#### 4. Sincronizar con repositorios remotos

![Sync changes](https://github.com/ErMonV/git-and-github-guide/blob/main/images/vs‐code‐guide/pic16.png)

- **Clone Repository** → bajar un proyecto desde GitHub/URL.
    
- **Publish Branch** → subir tu proyecto a GitHub por primera vez.
    
- **Pull / Push** → bajar o subir cambios.
    
    - Push → `git push origin rama`
        
    - Pull → `git pull origin rama`
        
La barra de estado (abajo) te muestra la rama actual (`main`, `dev`, etc.) y el estado de sincronización.

#### 5. Branches (Ramas)

![Branches panel](https://github.com/ErMonV/git-and-github-guide/blob/main/images/vs‐code‐guide/pic17.png)

En la parte inferior izquierda (status bar) aparece la rama activa.

- Clic → menú rápido para **crear, cambiar o eliminar ramas**.
    
- Equivale a:
    
    ```bash
    git branch nueva-rama
    git checkout nueva-rama
    ```

#### 6. Merge y conflictos

![Merge conflicts](https://github.com/ErMonV/git-and-github-guide/blob/main/images/vs‐code‐guide/pic18.png)

- Si haces merge y hay conflictos, VS Code te ayuda:
    
    - Te muestra bloques con:
        
        - **Current Change** (tu rama).
            
        - **Incoming Change** (lo que viene de la otra rama).
            
    - Botones: **Accept Current**, **Accept Incoming**, **Accept Both**.
        
#### 7. Extensión útil: GitLens

Aunque VS Code ya trae soporte de Git, la extensión **GitLens** añade:

- Quién editó cada línea (blame).
    
- Historial de commits por archivo.
    
- Navegación visual de ramas.
    
#### 8. Ejemplo de flujo en VS Code

1. Editas `app.py` → aparece en _Changes_.
    
2. Lo agregas con `+` (stage).
    
3. Escribes mensaje: `"Agregada función main"`.
    
4. Haces commit ✔.
    
5. Click en flechas 🔄 (sync) para enviar a GitHub.
    
#### 📌 En resumen:

- **Source Control** = interfaz gráfica de Git en VS Code.
    
- Puedes hacer todo: _init, stage, commit, push, pull, ramas, merge_.
    
- La barra inferior y los paneles te mantienen al tanto del estado del repo.
    
## 🎯 Shortcuts

### Comandos esenciales (para teclado SPANISH MX)

**Nota de teclado:** en muchos teclados MX-ES, _Comentar/Descomentar_ suele ser `Ctrl + /`. Si `Ctrl + }` no funciona, prueba `Ctrl + /`.

| Tipo             | Comando                    | Qué hace             | Explicación                                                       |
| ---------------- | -------------------------- | -------------------- | ----------------------------------------------------------------- |
| 🚀 Navegación    | `Ctrl + P`                 | Buscar archivos      | Abre por nombre en todo el proyecto.                              |
|                  | `Ctrl + Shift + P`         | Paleta de Comandos   | Acceso a todas las funciones por texto.                           |
|                  | `Ctrl + G`                 | Ir a línea           | Salta a un número de línea.                                       |
| ✏️ Edición       | `Ctrl + }`                 | Comentar/descomentar | Alterna comentario en la línea/selección. _(ver nota de teclado)_ |
|                  | `Alt + ↑/↓`                | Mover línea          | Desplaza la línea actual.                                         |
|                  | `Ctrl + D`                 | Multiselección       | Selecciona siguiente ocurrencia.                                  |
|                  | `Ctrl + Shift + K`         | Eliminar línea       | Borra la línea.                                                   |
|                  | `Shift + Alt + ↑/↓`        | Duplicar línea       | Copia la línea arriba/abajo.                                      |
| 🔥 Multicursores | `Ctrl + Alt + ↑/↓`         | Cursores múltiples   | Crea cursores verticales.                                         |
|                  | `Alt + Click`              | Cursor en click      | Inserta cursor adicional.                                         |
|                  | `Ctrl + Shift + Alt + ↑/↓` | Selección en bloque  | Selección rectangular.                                            |
| 🔍 Búsqueda      | `Ctrl + F`                 | Buscar en archivo    | Encuentra texto en el archivo.                                    |
|                  | `Ctrl + H`                 | Buscar/Reemplazar    | En archivo o selección.                                           |
|                  | `Ctrl + Shift + F`         | Buscar en proyecto   | En todos los archivos.                                            |
| 🐛 Debugging     | `F9`                       | Alternar breakpoint  | Pausas de depuración.                                             |
|                  | `F5`                       | Iniciar/Continuar    | Inicia/continúa depuración.                                       |
|                  | `F10`                      | Step over            | Ejecuta sin entrar a función.                                     |
|                  | `F11`                      | Step into            | Entra a la función llamada.                                       |
|                  | `Shift + F11`              | Step out             | Sale de la función actual.                                        |
| 📁 Archivos      | `Ctrl + N`                 | Nuevo archivo        | Crea archivo.                                                     |
|                  | `Ctrl + S`                 | Guardar              | Guarda activo.                                                    |
|                  | `Ctrl + W`                 | Cerrar pestaña       | Cierra editor activo.                                             |
| ⚡ Terminal      | `Ctrl + ñ`                 | Mostrar/Ocultar      | Terminal integrada.                                               |
|                  | `Ctrl + Shift + ñ`         | Nueva terminal       | Nueva instancia.                                                  |

---

### 🔎 ¿Qué es realmente la paleta de comandos (`Ctrl + Shift + P`)?

Es el **centro de control de VS Code**. Imagínalo como el "Google" de tu editor: escribes lo que quieres hacer y te da todas las opciones.

#### Ejemplos prácticos de uso:

```text
# Si quieres ejecutar tu código Python sin debug:
Ctrl + Shift + P → escribe "Run Python File" → Enter

# Si quieres formatear tu código:
Ctrl + Shift + P → escribe "Format Document" → Enter

# Si no recuerdas un shortcut:
Ctrl + Shift + P → escribe "Toggle Terminal" → y te muestra el shortcut (Ctrl + ñ)

# Si quieres cambiar el tema de colores:
Ctrl + Shift + P → escribe "Color Theme" → Enter → elige uno

# Para abrir la configuración:
Ctrl + Shift + P → escribe "Settings" → Enter
```

#### ¿Por qué es tan importante?
- **No necesitas memorizar shortcuts** - Solo describe lo que quieres hacer
- **Acceso a funciones ocultas** - Hay comandos que no tienen shortcut
- **Descubrimiento de features** - Encuentras funciones que no sabías que existían
- **Universal** - Funciona igual en cualquier teclado o configuración

#### Flujo típico:
1. **`Ctrl + Shift + P`** - Abres la paleta
2. **Escribes 2-3 letras** de lo que quieres hacer
3. **Seleccionas con ↑/↓** la opción correcta  
4. **Enter** - Se ejecuta

---

## 🏗️ ¿Cómo abrir tu proyecto?

![Menu file](https://github.com/ErMonV/git-and-github-guide/blob/main/images/vs‐code‐guide/pic19.png)

### 📂 Open Folder (Abrir Carpeta)

**Un solo proyecto** con una carpeta raíz.

```
mi-proyecto-python/
├── .vscode/           # Configuración DE ESTE PROYECTO
│   ├── settings.json
│   └── launch.json
├── src/
│   ├── main.py
│   └── utils.py
├── tests/
│   └── test_main.py
└── requirements.txt
```

**Características clave**

- 1 carpeta = 1 contexto
    
- `.vscode/` aplica solo a esa carpeta
    
- Explorador muestra solo esa estructura
    
- Git opera en ese repo/carpeta
    
### 🏢 Open Workspace (Espacio de trabajo)

**Múltiples proyectos** agrupados. Útil para full‑stack o monorepos.

```
mi-aplicacion-compleja.code-workspace

# Contiene múltiples proyectos:
├── 📁 frontend/          # React
│   ├── .vscode/
│   ├── src/
│   └── package.json
├── 📁 backend/           # Python
│   ├── .vscode/
│   ├── app/
│   └── requirements.txt
└── 📁 shared/            # Librería compartida
    ├── .vscode/
    └── common/
```

**Ejemplo de `.code-workspace`**

```json
{
  "folders": [
    { "name": "Frontend (React)", "path": "../frontend" },
    { "name": "Backend (Python)", "path": "../backend" },
    { "name": "Shared Library", "path": "../shared" }
  ],
  "settings": {
    "python.defaultInterpreterPath": "../backend/venv/bin/python",
    "typescript.preferences.importModuleSpecifier": "relative"
  }
}
```

**Diferencias clave**

|Aspecto|Open Folder|Open Workspace|
|---|---|---|
|Alcance|1 carpeta|Varias carpetas|
|Configuración|Local (`.vscode/`)|Global (`.code-workspace`)|
|Búsqueda|Solo esa carpeta|Todas las carpetas|
|Git|1 repo|Varios repos|
|Complejidad|Simple|Mayor|
|Caso de uso|Proyecto único|Sistemas distribuidos|

**Regla práctica:** en el **95%** de casos, _Open Folder_ es suficiente.

---

## 📚 Temas por aprender más adelante

### Emmet (HTML/CSS)

- Abreviaciones para generar estructuras.  
    **Ejemplo:** `div.container>ul#list>li.item*5` + `Tab` → estructura HTML completa.
    
### Snippets (cualquier lenguaje, útil en Python)

- Plantillas reutilizables.
    
**Crear tus snippets**

1. `Ctrl + Shift + P` → _Configure User Snippets_
    
2. Elige el lenguaje (p. ej. Python)
    
3. Define tus plantillas

**Ejemplo de snippet (Python)**

```json
{
  "Función Flask básica": {
    "prefix": "flaskapp",
    "body": [
      "from flask import Flask",
      "app = Flask(__name__)",
      "",
      "@app.route('/')",
      "def index():",
      "    return 'Hola Mundo'",
      "",
      "if __name__ == '__main__':",
      "    app.run(debug=True)"
    ],
    "description": "Crea una app básica de Flask"
  }
}
```

---

Fin de la guía. Cuando necesites algo que no recuerdas: **`Ctrl + Shift + P`**.