# Guía para Trabajar con Bifurcaciones (Forks) y Pull Requests en GitHub

## Tabla de Contenidos

1. [Forks (bifurcaciones)](https://github.com/ErMonV/git-and-github-guide/wiki/fork%E2%80%90and%E2%80%90pull%E2%80%90request#forks-bifurcaciones)
   - 1.1. [Introducción](https://github.com/ErMonV/git-and-github-guide/wiki/fork%E2%80%90and%E2%80%90pull%E2%80%90request/_edit#introducci%C3%B3n)
   - 1.2. [Crear una Bifurcación](https://github.com/ErMonV/git-and-github-guide/wiki/fork%E2%80%90and%E2%80%90pull%E2%80%90request/_edit#crear-una-bifurcaci%C3%B3n)
   - 1.3. [Clonar tu Bifurcación](https://github.com/ErMonV/git-and-github-guide/wiki/fork%E2%80%90and%E2%80%90pull%E2%80%90request/_edit#clonar-tu-bifurcaci%C3%B3n-al-local)
   - 1.4. [Sincronizar una Bifurcación](https://github.com/ErMonV/git-and-github-guide/wiki/fork%E2%80%90and%E2%80%90pull%E2%80%90request/_edit#sincronizar-una-bifurcaci%C3%B3n)
2. [Pull Requests](https://github.com/ErMonV/git-and-github-guide/wiki/fork%E2%80%90and%E2%80%90pull%E2%80%90request/_edit#pull-requests)
   - 2.1. [Introducción](https://github.com/ErMonV/git-and-github-guide/wiki/fork%E2%80%90and%E2%80%90pull%E2%80%90request/_edit#introducci%C3%B3n-1)
   - 2.2. [Roles en una Pull Request](https://github.com/ErMonV/git-and-github-guide/wiki/fork%E2%80%90and%E2%80%90pull%E2%80%90request/_edit#roles-en-una-pull-request)
   - 2.3. [Términos comunes](https://github.com/ErMonV/git-and-github-guide/wiki/fork%E2%80%90and%E2%80%90pull%E2%80%90request/_edit#t%C3%A9rminos-comunes)
   - 2.4. [Crear una Pull Request](https://github.com/ErMonV/git-and-github-guide/wiki/fork%E2%80%90and%E2%80%90pull%E2%80%90request/_edit#crear-una-pull-request-como-contributor)
   - 2.5. [Resolver Conflictos de Fusión](https://github.com/ErMonV/git-and-github-guide/wiki/fork%E2%80%90and%E2%80%90pull%E2%80%90request/_edit#resolver-conflictos-de-fusi%C3%B3n-como-contributor)
   - 2.6. [Revisar y Aprobar una Pull Request](https://github.com/ErMonV/git-and-github-guide/wiki/fork%E2%80%90and%E2%80%90pull%E2%80%90request/_edit#aprobar-una-pull-request-como-maintainer)
3. [Mejores Prácticas](https://github.com/ErMonV/git-and-github-guide/wiki/fork%E2%80%90and%E2%80%90pull%E2%80%90request/_edit#mejores-pr%C3%A1cticas)
4. [Recursos Adicionales](https://github.com/ErMonV/git-and-github-guide/wiki/fork%E2%80%90and%E2%80%90pull%E2%80%90request/_edit#recursos-adicionales)

---

## Forks (bifurcaciones)

### Introducción

¿Qué pasa si quieres trabajar en un repositorio público del cual no tienes permisos?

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

![Crear fork 1](https://github.com/ErMonV/git-and-github-guide/blob/main/images/fork%E2%80%90and%E2%80%90pull%E2%80%90request/pic1.png)

![Crear fork 2](https://github.com/ErMonV/git-and-github-guide/blob/main/images/fork%E2%80%90and%E2%80%90pull%E2%80%90request/pic2.png)

### Clonar tu Bifurcación al local

Ya tienes el flujo de trabajo en el remoto. Para trabajar localmente:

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

![Sync fork 1](https://github.com/ErMonV/git-and-github-guide/blob/main/images/fork%E2%80%90and%E2%80%90pull%E2%80%90request/pic3.png)

![Sync fork 2](https://github.com/ErMonV/git-and-github-guide/blob/main/images/fork%E2%80%90and%E2%80%90pull%E2%80%90request/pic18.png)

- Es la forma más sencilla y visual
- GitHub maneja automáticamente los posibles conflictos
- Ideal para mantener tu `main` actualizado rápidamente

#### Desde la línea de comandos:

```bash
# Importante: `upstream` del repositorio ORIGINAL debe estar configurado previamente:
git remote add upstream https://github.com/usuario-original/repositorio-original.git

git fetch upstream # Obtener los últimos cambios del repositorio original (upstream)

# Merge:
git checkout main # Cambia a tu rama principal local. Consideramos que previamente estabamos trabajando en otra rama (por buena práctica)
git merge upstream/main # Fusiona los cambios en upstream/main (la rama main del repositorio original) con tu rama actual (main local, en este caso). Si has hecho cambios en tu main, tendrás que resolver conflictos manualmente
git push origin main # Sube los cambios sincronizados a tu fork en GitHub (origin)
```

---

## Pull Requests

### Introducción

Una Pull Request (PR) es:

- Una propuesta para combinar cambios entre ramas
- Un espacio para revisar y discutir cambios antes de fusionarlos
- El mecanismo principal para contribuir a proyectos

**Características:**

- Muestran diferencias entre ramas
- Permiten revisión colaborativa
- Pueden vincularse a issues  ???????????????????????

### Roles en una Pull Request

#### 👑 Mantenedor (Maintainer)

**También llamado:** Reviewer, Approver, Project Maintainer

**Quién es:**

- Dueño del repositorio original
- Miembro con permisos de escritura (write access)
- Persona responsable de revisar y fusionar cambios

**Responsabilidades:**

- ✅ Revisar el código de la PR
- ✅ Aprobar o solicitar cambios
- ✅ Hacer merge de la PR al branch principal
- ✅ Mantener la calidad del código

#### 🧑‍💻 Contribuidor (Contributor)

**También llamado:** Author, Requester, Contributor

**Quién es:**

- Persona que envía la Pull Request
- Dueño del fork o repositorio bifurcado
- Quien propone cambios al proyecto

**Responsabilidades:**

- 📝 Desarrollar la funcionalidad o fix
- 📝 Seguir las guías de contribución
- 📝 Responder a revisiones y comentarios
- 📝 Resolver conflicts si es necesario

### Términos comunes

- **PR Author**: El que creó la Pull Request
- **PR Reviewer**: El que revisa la Pull Request  
- **Assignee**: Persona asignada para trabajar en la PR
- **Review requested**: Personas específicas solicitadas para revisar

### Crear una Pull Request (como Contributor)

1. Haz cambios en tu bifurcación (fork) local y súbelos a tu fork remoto en GitHub:

```bash
git checkout -b nueva-funcionalidad # Buena práctica: Crear una nueva rama llamada 'nueva-funcionalidad' y cambiar inmediatamente a ella

# Haz tus cambios en la nueva rama
git add .
git commit -m "Descripción de los cambios"
git push origin nueva-funcionalidad

# Posteriormente, crear PR desde esa rama específica
```

2. En GitHub:
   - Ve a tu repositorio bifurcado
   - Haz clic en "Contribute" -> "Open pull request"
   - Completa los detalles:
     - Título y descripción claros
     - Selecciona ramas correctas (tus cambios → original)
     - Asigna revisores si es necesario
   - Haz clic en "Create pull request"

![Open pull request contributor 1](https://github.com/ErMonV/git-and-github-guide/blob/main/images/fork%E2%80%90and%E2%80%90pull%E2%80%90request/pic4.png)

![Open pull request contributor 2](https://github.com/ErMonV/git-and-github-guide/blob/main/images/fork%E2%80%90and%E2%80%90pull%E2%80%90request/pic5.png)

![Open pull request contributor 3](https://github.com/ErMonV/git-and-github-guide/blob/main/images/fork%E2%80%90and%E2%80%90pull%E2%80%90request/pic6.png)

![Open pull request contributor 4](https://github.com/ErMonV/git-and-github-guide/blob/main/images/fork%E2%80%90and%E2%80%90pull%E2%80%90request/pic7.png)

![Open pull request contributor 5](https://github.com/ErMonV/git-and-github-guide/blob/main/images/fork%E2%80%90and%E2%80%90pull%E2%80%90request/pic8.png)

![Open pull request contributor 6](https://github.com/ErMonV/git-and-github-guide/blob/main/images/fork%E2%80%90and%E2%80%90pull%E2%80%90request/pic9.png)

![Open pull request contributor 7](https://github.com/ErMonV/git-and-github-guide/blob/main/images/fork%E2%80%90and%E2%80%90pull%E2%80%90request/pic10.png)

A partir de aquí solo queda esperar a que el Maintainer acepte tu pull request y haga el merge:

![Open pull request contributor ](https://github.com/ErMonV/git-and-github-guide/blob/main/images/fork%E2%80%90and%E2%80%90pull%E2%80%90request/pic17.png)

### Resolver Conflictos de Fusión (como Contributor)

Cuando hay cambios conflictivos en las mismas líneas:

1. En la PR, haz clic en "Resolve conflicts"
2. Edita el archivo para resolver los conflictos:
   - Elimina los marcadores `<<<<<<<`, `=======`, `>>>>>>>`
   - Decide qué cambios mantener
3. Haz clic en "Mark as resolved"
4. Repite para todos los archivos conflictivos
5. Confirma la combinación

**Para conflictos complejos:**

Resuélvelos localmente:

```bash
git fetch origin
git checkout main
git merge origin/nueva-funcionalidad
# Resuelve conflictos manualmente
git add .
git commit -m "Resuelve conflictos de fusión"
git push origin main
```

### Aprobar una Pull Request (como Maintainer)

![Open pull request maintainer 1](https://github.com/ErMonV/git-and-github-guide/blob/main/images/fork%E2%80%90and%E2%80%90pull%E2%80%90request/pic11.png)

![Open pull request maintainer 2](https://github.com/ErMonV/git-and-github-guide/blob/main/images/fork%E2%80%90and%E2%80%90pull%E2%80%90request/pic12.png)

![Open pull request maintainer 3](https://github.com/ErMonV/git-and-github-guide/blob/main/images/fork%E2%80%90and%E2%80%90pull%E2%80%90request/pic13.png)

![Open pull request maintainer 4](https://github.com/ErMonV/git-and-github-guide/blob/main/images/fork%E2%80%90and%E2%80%90pull%E2%80%90request/pic14.png)

![Open pull request maintainer 5](https://github.com/ErMonV/git-and-github-guide/blob/main/images/fork%E2%80%90and%E2%80%90pull%E2%80%90request/pic15.png)

![Open pull request maintainer 6](https://github.com/ErMonV/git-and-github-guide/blob/main/images/fork%E2%80%90and%E2%80%90pull%E2%80%90request/pic16.png)

### Resolver Conflictos de Fusión (como Maintainer)

![Resolver conflictos maintainer 1](https://github.com/ErMonV/git-and-github-guide/blob/main/images/fork%E2%80%90and%E2%80%90pull%E2%80%90request/pic19.png)

![Resolver conflictos maintainer 2](https://github.com/ErMonV/git-and-github-guide/blob/main/images/fork%E2%80%90and%E2%80%90pull%E2%80%90request/pic20.png)

![Resolver conflictos maintainer 3](https://github.com/ErMonV/git-and-github-guide/blob/main/images/fork%E2%80%90and%E2%80%90pull%E2%80%90request/pic21.png)

![Resolver conflictos maintainer 4](https://github.com/ErMonV/git-and-github-guide/blob/main/images/fork%E2%80%90and%E2%80%90pull%E2%80%90request/pic22.png)

![Resolver conflictos maintainer 5](https://github.com/ErMonV/git-and-github-guide/blob/main/images/fork%E2%80%90and%E2%80%90pull%E2%80%90request/pic23.png)

![Resolver conflictos maintainer 6](https://github.com/ErMonV/git-and-github-guide/blob/main/images/fork%E2%80%90and%E2%80%90pull%E2%80%90request/pic24.png)

![Resolver conflictos maintainer 7](https://github.com/ErMonV/git-and-github-guide/blob/main/images/fork%E2%80%90and%E2%80%90pull%E2%80%90request/pic25.png)

---

## Mejores Prácticas

1. **Mantén tu bifurcación actualizada** sincronizándola regularmente
2. **Trabaja en ramas separadas**, no directamente en el main del fork
3. **Haz PRs pequeñas y enfocadas** en un solo cambio/función
4. **Proporciona contexto claro** en las descripciones de PR
5. **Sigue las guías de contribución** del proyecto original
6. **Para proyectos open source**:
   - Incluye licencias adecuadas
   - Usa issues para discutir cambios importantes antes de implementarlos

---

## Recursos Adicionales

- [GitHub Skills: Introduction to GitHub](https://skills.github.com/)
- [Open Source Guides](https://opensource.guide/)
- [GitHub Documentation](https://docs.github.com)