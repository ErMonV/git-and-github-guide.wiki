# Guía para Trabajar con Bifurcaciones (Forks) y Pull Requests en GitHub

## Tabla de Contenidos

1. [Forks (bifurcaciones)](#forks-bifurcaciones)
   - 1.1. [Introducción](#introducción)
   - 1.2. [Crear una Bifurcación](#crear-una-bifurcación)
   - 1.3. [Clonar tu Bifurcación](#clonar-tu-bifurcación)
   - 1.4. [Sincronizar una Bifurcación](#sincronizar-una-bifurcación)
2. [Pull Requests](#pull-requests)
   - 2.1. [Introducción](#introducción-1)
   - 2.2. [Crear una Pull Request](#crear-una-pull-request)
   - 2.3. [Resolver Conflictos de Fusión](#resolver-conflictos-de-fusión)
3. [Mejores Prácticas](#mejores-prácticas)
4. [Recursos Adicionales](#recursos-adicionales)

---

## Forks (bifurcaciones)
### Introducción
Una bifurcación (fork) es una copia personal de un repositorio que:
- Comparte configuración de visibilidad y código con el repositorio original ("upstream")
- Permite hacer cambios sin afectar el proyecto original
- Es esencial para contribuir a proyectos de código abierto

**Casos de uso comunes:**
- Proponer correcciones de errores
- Desarrollar nuevas características
- Usar un proyecto como base para tu propia idea

**Limitaciones:**
- Puedes bifurcar repositorios públicos a tu cuenta personal
- Para repositorios privados, necesitas permisos específicos

### Crear una Bifurcación
1. Navega al repositorio que deseas bifurcar en GitHub
2. Haz clic en el botón "Fork" en la esquina superior derecha
3. Selecciona el propietario (tu cuenta personal u organización)
4. (Opcional) Cambia el nombre o descripción
5. Decide si copiar solo la rama predeterminada o todas las ramas
6. Haz clic en "Create fork"

### Clonar tu Bifurcación
Para trabajar localmente:
```bash
git clone https://github.com/tu-usuario/repositorio-bifurcado.git
cd repositorio-bifurcado
```

Configura el repositorio upstream (original):
```bash
git remote add upstream https://github.com/original/repositorio.git
```

### Sincronizar una Bifurcación
#### Desde la interfaz web:
1. Ve a tu repositorio bifurcado
2. Haz clic en "Sync fork" sobre la lista de archivos
3. Revisa los cambios y haz clic en "Update branch"

#### Desde la línea de comandos:
```bash
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```

## Pull Requests

### Introducción
Una Pull Request (PR) es:
- Una propuesta para combinar cambios entre ramas
- Un espacio para revisar y discutir cambios antes de fusionarlos
- El mecanismo principal para contribuir a proyectos

**Características:**
- Muestran diferencias entre ramas
- Permiten revisión colaborativa
- Pueden vincularse a issues

### Crear una Pull Request
1. Haz cambios en tu bifurcación y envíalos a GitHub:
```bash
git checkout -b nueva-funcionalidad
# Haz tus cambios
git add .
git commit -m "Descripción de los cambios"
git push origin nueva-funcionalidad
```

2. En GitHub:
   - Ve a tu repositorio bifurcado
   - Haz clic en "Compare & pull request"
   - Completa los detalles:
     - Título y descripción claros
     - Selecciona ramas correctas (tus cambios → original)
     - Asigna revisores si es necesario
   - Haz clic en "Create pull request"

### Resolver Conflictos de Fusión
Cuando hay cambios conflictivos en las mismas líneas:

1. En la PR, haz clic en "Resolve conflicts"
2. Edita el archivo para resolver los conflictos:
   - Elimina los marcadores `<<<<<<<`, `=======`, `>>>>>>>`
   - Decide qué cambios mantener
3. Haz clic en "Mark as resolved"
4. Repite para todos los archivos conflictivos
5. Confirma la combinación

**Para conflictos complejos:**
- Resuélvelos localmente:
```bash
git fetch origin
git checkout main
git merge origin/nueva-funcionalidad
# Resuelve conflictos manualmente
git add .
git commit -m "Resuelve conflictos de fusión"
git push origin main
```

## Mejores Prácticas
1. **Mantén tu bifurcación actualizada** sincronizándola regularmente
2. **Trabaja en ramas separadas**, no directamente en main
3. **Haz PRs pequeñas y enfocadas** en un solo cambio/función
4. **Proporciona contexto claro** en las descripciones de PR
5. **Sigue las guías de contribución** del proyecto original
6. **Para proyectos open source**:
   - Incluye licencias adecuadas
   - Usa issues para discutir cambios importantes antes de implementarlos

## Recursos Adicionales
- [GitHub Skills: Introduction to GitHub](https://skills.github.com/)
- [Open Source Guides](https://opensource.guide/)
- [GitHub Documentation](https://docs.github.com)

Esta guía está diseñada para ser incluida en una wiki de GitHub. Puedes personalizarla según las necesidades específicas de tu proyecto.