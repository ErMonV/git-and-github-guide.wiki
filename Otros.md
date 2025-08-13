# **Manual de Git**  
*Guía práctica de comandos y conceptos esenciales*

## **1. Guía de Instalación de Git**

* [Guía de instalación de Git](https://github.com/ErMonV/Git-GitHub-Notes/wiki/Guia%E2%80%90de%E2%80%90instalacion%E2%80%90Git)

---

## **2. Configuraciones Iniciales e Inicialización de Repositorio**

 * [Configuraciones iniciales de Git/GitHub](https://github.com/ErMonV/Git-GitHub-Notes/wiki/Configuraciones%E2%80%90iniciales)
* [Configuración SSH](https://github.com/ErMonV/Git-GitHub-Notes/wiki/Configuracion%E2%80%90SSH)

---

## **3. Crear/cambiar ramas**

* [Visualizando Git: Comportamiento de checkout, switch y reset](https://github.com/ErMonV/Git-GitHub-Notes/wiki/Visualizando-Git:-Comportamiento-de-checkout,-switch-y-reset)

---

## **4. Merge de ramas**

* [Merge de ramas](https://github.com/ErMonV/Git-GitHub-Notes/wiki/Merge%E2%80%90de%E2%80%90ramas)

---

## **5. Deshacer Cambios**
 
* [Descarte de cambios](https://github.com/ErMonV/Git-GitHub-Notes/wiki/Descarte%E2%80%90de%E2%80%90cambios)
 
---

## **6. Trabajo Avanzado**
### Guardar cambios temporales
```bash
git stash           # Guarda cambios no commitados
git stash pop       # Recupera el último stash
```

### Comparar cambios
```bash
git diff                 # Muestra cambios no stageados
git diff --staged        # Muestra cambios stageados
git diff main..feature   # Compara ramas
```

### Tags (versiones)
```bash
git tag v1.0.0           # Crea tag ligero
git tag -a v1.0.0 -m "Release"  # Tag anotado (con mensaje)
```

### Ignorar archivos (`.gitignore`)
Ejemplo de `.gitignore`:
```plaintext
node_modules/
*.log
.DS_Store
```

---

## **6. Comandos Visuales**
### Historial gráfico
```bash
git log --graph --oneline --all
```
- **`--graph`**: Muestra ramas y merges.  
- **`--oneline`**: Resume commits en una línea.  

---

## **7. Consejos Clave**
- **Antes de mergear**: Siempre ejecuta `git pull` para actualizar tu rama.  
- **Commits atómicos**: Cambios pequeños con mensajes descriptivos.  
- **`--dry-run`**: Prueba comandos destructivos antes de ejecutarlos (ej: `git clean -n`).  