# 📌 Explorando un Repositorio: GitHub vs GitLab

Aunque GitHub y GitLab comparten la misma base (ambos son plataformas para alojar repositorios Git), su interfaz y la forma en que agrupan las herramientas cambian ligeramente. 

- **GitHub** utiliza un enfoque de **pestañas planas** en la parte superior del repositorio.
- **GitLab** utiliza un **menú lateral izquierdo** agrupado por fases del ciclo de vida del software (Plan, Code, Build, etc.).

A continuación, exploramos ambas interfaces.

---

## 📑 Tabla de Contenido

**Parte 1: GitHub**
1. [**Code**: Archivos del proyecto](https://github.com/ErMonV/git-and-github-guide/wiki/github%E2%80%90repository%E2%80%90tabs#1-code)
2. [**Issues**: Reporte de errores y sugerencias](https://github.com/ErMonV/git-and-github-guide/wiki/github%E2%80%90repository%E2%80%90tabs/#2-issues)
3. [**Pull Requests**: Propuestas de cambios](https://github.com/ErMonV/git-and-github-guide/wiki/github%E2%80%90repository%E2%80%90tabs/#3-pull-requests-prs)
4. [**Actions**: Automatización (CI/CD)](https://github.com/ErMonV/git-and-github-guide/wiki/github%E2%80%90repository%E2%80%90tabs/#4-actions)
5. [**Projects**: Gestión de tareas y tableros](https://github.com/ErMonV/git-and-github-guide/wiki/github%E2%80%90repository%E2%80%90tabs/#5-projects)
6. [**Wiki**: Documentación extendida](https://github.com/ErMonV/git-and-github-guide/wiki/github%E2%80%90repository%E2%80%90tabs/#6-wiki)
7. [**Security**: Seguridad y vulnerabilidades](https://github.com/ErMonV/git-and-github-guide/wiki/github%E2%80%90repository%E2%80%90tabs/#7-security)
8. [**Insights**: Estadísticas del repositorio](https://github.com/ErMonV/git-and-github-guide/wiki/github%E2%80%90repository%E2%80%90tabs/#8-insights)
9. [**Settings**: Configuración del repositorio](https://github.com/ErMonV/git-and-github-guide/wiki/github%E2%80%90repository%E2%80%90tabs/#9-settings-no-siempre-visible-para-todos)

**Parte 2: GitLab**
1. [**Manage**: Gestión de miembros y etiquetas](#-manage-gestión)
2. [**Plan**: Planificación de tareas y tableros](#-plan-planificación)
3. [**Code**: Repositorio y Merge Requests](#-code-código)
4. [**Build**: CI/CD y automatización](#-build-construcción-y-cicd)
5. [**Secure**: Auditoría y vulnerabilidades](#️-secure-seguridad)
6. [**Deploy**: Despliegue y versiones](#-deploy-despliegue)
7. [**Operate**: Infraestructura y entornos](#️-operate-operación)
8. [**Monitor**: Monitoreo en producción](#-monitor-monitoreo)
9. [**Analyze**: Estadísticas avanzadas](#-analyze-análisis)
10. [**Settings**: Configuración del proyecto](#️-settings-configuración)

**Anexo**
11. [**Tabla Comparativa: GitHub vs GitLab**](#️-tabla-comparativa-github-vs-gitlab)

---

# 🐙 Parte 1: Pestañas de un repositorio en GitHub

![Tabs de un repositorio de github](https://github.com/ErMonV/git-and-github-guide/blob/main/images/github-repository-tabs/pic1.png)
    
## 1. Code

Aquí está el **código fuente** del proyecto.
- Ver los archivos y carpetas.
- Revisar los commits (historial de cambios).
- Clonar o descargar el repo (`git clone` o `.zip`).
- Cambiar de rama o crear una nueva.

👉 Es la pestaña más usada, porque es donde vive el proyecto.

---

## 2. Issues

Un “issue” es como un **ticket de tarea o problema**.
- Se usan para **reportar bugs**, proponer mejoras o discutir nuevas funciones.
- Puedes asignar responsables, etiquetas y milestones.
- Sirve como **lista de pendientes** del proyecto.

---

## 3. Pull Requests (PRs)

Un **Pull Request** es cuando alguien propone **fusionar cambios** de una rama (generalmente desde un fork o rama alternativa) hacia la rama principal.
- Aquí se revisa el código antes de integrarlo.
- Permite comentarios, revisiones y pruebas automáticas.
- Garantiza que el código nuevo no rompa el proyecto.

---

## 4. Actions

GitHub Actions permite **automatizar flujos de trabajo (CI/CD)**.
- Ejemplo: cada vez que alguien hace un commit, se corre automáticamente una serie de pruebas.
- También se puede usar para desplegar el proyecto en un servidor o nube.
- Básicamente: automatización y pipelines.

---

## 5. Projects

Es como un **tablero Kanban o de tareas** (similar a Trello o Jira).
- Organizar issues y PRs en columnas (To do, In progress, Done).
- Ayuda a gestionar proyectos más grandes.
- Útil para equipos que usan metodologías ágiles (Scrum, Kanban).

---

## 6. Wiki

Una **wiki** es una sección para documentación extendida.
- Explicar cómo funciona el proyecto.    
- Tutoriales, guías de instalación, arquitectura, etc.
- Es más flexible y extensa que el `README.md`.    

---

## 7. Security

Sección dedicada a la **seguridad del repositorio**.
- Dependabot: alerta de vulnerabilidades en dependencias.
- Políticas de seguridad (cómo reportar fallos).
- Configuración de análisis automático de código en busca de vulnerabilidades.

---

## 8. Insights

Muestra **estadísticas del repositorio**:
- Actividad de commits, PRs, issues.
- Quién contribuye más.
- Tráfico (cuántas personas visitan el repo).
- Dependencias.
Sirve para entender la **salud y actividad** del proyecto.

---

## 9. Settings (no siempre visible para todos)
Solo lo ven quienes tienen permisos de administración.
- Cambiar nombre y visibilidad del repo (público/privado).
- Configurar ramas protegidas.
- Invitar colaboradores.
- Ajustes de integración con otras apps.

---

📌 En resumen:
- **Code** = Archivos del proyecto.
- **Issues** = Problemas / ideas.
- **Pull Requests** = Cambios propuestos.
- **Actions** = Automatización (CI/CD).
- **Projects** = Gestión de tareas.
- **Wiki** = Documentación extendida.
- **Security** = Seguridad y vulnerabilidades.
- **Insights** = Estadísticas del repo.
- **Settings** = Configuración del repositorio.

---

---

# 🦊 Parte 2: Menú lateral de un repositorio en GitLab

![Interfaz de GitLab](https://github.com/ErMonV/git-and-github-guide/blob/main/images/github-repository-tabs/pic2.png)

A diferencia de GitHub (que usa pestañas planas en la parte superior), GitLab organiza todas sus herramientas en un **menú lateral izquierdo agrupado por fases del ciclo de vida del desarrollo (DevOps)**. 

Cada uno de estos elementos es un menú desplegable con múltiples opciones. Aquí te explico qué contiene cada uno de forma general:

## 📑 Menús del Proyecto en GitLab

### 👥 Manage (Gestión)
Aquí se administra la configuración general del proyecto y la colaboración.
- **Activity**: Historial de todo lo que pasa en el proyecto (quién hizo qué y cuándo).
- **Members**: Gestión de las personas que tienen acceso al repositorio y sus roles (Developer, Maintainer, etc.).
- **Labels**: Creación de etiquetas (ej. `bug`, `documentation`, `frontend`) para clasificar Issues y Merge Requests.

### 📋 Plan (Planificación)
Es el centro de gestión de tareas y metodologías ágiles (el equivalente a *Issues* y *Projects* de GitHub).
- **Issues**: Lista de tickets, bugs o tareas pendientes.
- **Issue boards**: Tableros visuales estilo Kanban (To Do, Doing, Done).
- **Milestones**: Agrupación de Issues para cumplir un objetivo o entrega (ej. "Versión 2.0").
- **Wiki**: Documentación extendida del proyecto (tutoriales, arquitectura, etc.).

### 💻 Code (Código)
Es el corazón del repositorio, donde vive el código fuente y el historial de cambios.
- **Merge requests**: El equivalente a los *Pull Requests* de GitHub. Aquí se revisan y aprueban los cambios antes de fusionarlos.
- **Repository**: Explorador de archivos (carpetas y documentos del proyecto).
- **Branches**: Lista de ramas del repositorio.
- **Commits**: Historial de confirmaciones de cambios.
- **Tags**: Etiquetas para marcar versiones específicas (ej. `v1.0.0`).
- **Repository graph**: Vista visual (como un árbol) del historial de ramas y merges.
- **Compare revisions**: Herramienta para comparar diferencias entre dos ramas o commits.
- **Snippets**: Fragmentos de código que se pueden guardar y compartir dentro del proyecto.

### 🚀 Build (Construcción y CI/CD)
Aquí vive la automatización (el equivalente a *GitHub Actions*).
- **Pipelines**: Las "tuberías" de integración continua (CI). Muestran si las pruebas pasaron o fallaron.
- **Jobs**: Las tareas individuales que componen un pipeline (ej. "compilar", "correr tests").
- **Pipeline editor**: Un editor visual para crear el archivo `.gitlab-ci.yml` que define las reglas del CI/CD.
- **Pipeline schedules**: Para programar pipelines que corran en horarios específicos (ej. todas las noches).
- **Artifacts**: Archivos generados por los pipelines (ej. binarios compilados, reportes).

### 🛡️ Secure (Seguridad)
Herramientas para proteger el código y auditar el proyecto.
- **Audit events**: Registro de acciones administrativas importantes (quién cambió permisos, quién borró algo).
- **Security configuration**: Configuración de escaneos automáticos de vulnerabilidades (SAST, análisis de dependencias).

### 📦 Deploy (Despliegue)
Gestión de las versiones y entornos donde se publica el software.
- **Releases**: Publicación de versiones estables del proyecto.
- **Feature flags**: Interruptores para activar o desactivar funciones en producción sin necesidad de subir código nuevo.
- **Package Registry**: Almacén de paquetes (ej. librerías npm, pip, contenedores Docker) generados por el proyecto.
- **Model registry**: Registro de modelos (útil si el proyecto usa Inteligencia Artificial / Machine Learning).

### ☁️ Operate (Operación)
Gestión de la infraestructura y los entornos en la nube.
- **Environments**: Entornos de despliegue (ej. Staging, Producción).
- **Kubernetes clusters**: Integración para desplegar el proyecto en clústeres de Kubernetes.
- **Terraform states / modules**: Gestión de infraestructura como código usando Terraform.

### 📈 Monitor (Monitoreo)
Herramientas para vigilar la aplicación una vez que está en producción.
- **Error Tracking**: Seguimiento de errores en tiempo real (similar a Sentry).
- **Alerts**: Configuración de alertas (ej. si el servidor se cae o el uso de CPU sube).
- **Incidents**: Gestión de incidentes críticos que requieren atención inmediata del equipo.

### 📊 Analyze (Análisis)
Estadísticas avanzadas sobre el proyecto y el equipo (similar a *Insights* en GitHub, pero más profundo).
- **Value stream analytics**: Analiza cuánto tiempo tarda el equipo en llevar una idea desde que se crea hasta que se despliega.
- **Contributor analytics**: Muestra quién contribuye más y cómo fluye el trabajo.
- **CI/CD analytics**: Estadísticas de éxito/fallo de los pipelines.
- **Repository analytics**: Gráficos de actividad del repositorio (commits a lo largo del tiempo).

---

## ⚖️ Tabla Comparativa: GitHub vs GitLab

Aunque ambas plataformas comparten el mismo motor (Git), la forma en que nombran y agrupan sus herramientas cambia. Aquí tienes la equivalencia directa entre las funciones más importantes:

| Funcionalidad | En GitHub | En GitLab | Descripción general |
| :--- | :--- | :--- | :--- |
| **Explorador de código** | `Code` | `Code > Repository` | Donde ves las carpetas, archivos y el último commit. |
| **Propuestas de cambios** | `Pull Requests (PR)` | `Merge Requests (MR)` | Solicitudes para fusionar una rama con la principal (revisión de código). |
| **Tickets / Tareas** | `Issues` | `Plan > Issues` | Reporte de bugs, tareas pendientes o propuestas de mejora. |
| **Tableros Kanban** | `Projects` | `Plan > Issue boards` | Tableros visuales para organizar las tareas del equipo. |
| **Automatización (CI/CD)** | `Actions` | `Build > Pipelines` | Ejecución automática de pruebas y despliegues al hacer un commit. |
| **Documentación extra** | `Wiki` | `Plan > Wiki` | Espacio para manuales, tutoriales y guías extendidas del proyecto. |
| **Seguridad y auditoría** | `Security` | `Secure` | Alertas de vulnerabilidades y registro de acciones administrativas. |
| **Estadísticas del repo** | `Insights` | `Analyze` | Gráficos de actividad, contribución del equipo y tráfico. |
| **Configuración del repo** | `Settings` | `Settings` | Cambiar visibilidad, invitar miembros, proteger ramas, etc. |
| **Historial gráfico** | *(No tiene nombre propio, se ve en la pestaña Code)* | `Code > Repository graph` | Vista visual del árbol de commits, ramas y merges. |
| **Marcar versiones** | `Releases` (en la barra derecha) | `Deploy > Releases` | Crear versiones estables del software (ej. `v1.0.0`). |

> 💡 **Conclusión rápida**: 
> - **GitHub** se enfoca en tener las cosas a la mano de forma directa (pestañas superiores simples).
> - **GitLab** ofrece un ecosistema mucho más robusto y estructurado (menú lateral con fases de DevOps), lo que puede ser abrumador al principio, pero es muy potente para equipos grandes que gestionan todo el ciclo de vida del software en una sola herramienta.