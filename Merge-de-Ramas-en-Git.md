# **Guía Completa sobre Merge de Ramas en Git**  

## **1. ¿Qué es un Merge?**  
Un **merge** (fusión) combina los cambios de una rama con otra, integrando el historial de commits. Es fundamental para trabajar con equipos y mantener un código organizado.  

---

## **2. Tipos de Merge**  

### **A. Fast-Forward Merge**  
Ocurre cuando la rama de destino (ej: `main`) no tiene nuevos commits después de que se creó la rama a mergear (ej: `feature/login`).  
**Ejemplo**:  
```bash
git switch main
git merge feature/login  # Git mueve `main` al último commit de `feature` (sin conflicto)
```

### **B. Merge con Commit de Fusión**  
Cuando ambas ramas tienen cambios nuevos, Git crea un **nuevo commit de merge** que une los historiales.  
**Ejemplo**:  
```bash
git switch main
git merge feature/login --no-ff  # Fuerza un commit de merge (recomendado para equipo)
```

### **C. Merge con Conflictos**  
Si los cambios en ambas ramas modifican las mismas líneas de código, Git pide resolverlos manualmente.  

---

## **3. Pasos para Hacer un Merge**  

### **Paso 1: Actualiza tu rama local**  
```bash
git switch main
git pull origin main  # Sincroniza con el repositorio remoto
```

### **Paso 2: Fusiona la rama**  
```bash
git merge feature/login
```

### **Paso 3: Resuelve Conflictos (si los hay)**  
1. Git marca los archivos conflictivos:  
   ```bash
   git status  # Muestra archivos con "both modified"
   ```
2. Edita los archivos (busca `<<<<<<<`, `=======`, `>>>>>>>`).  
3. Marca como resueltos:  
   ```bash
   git add archivo_resuelto.txt
   git commit  # Git genera un mensaje automático
   ```

### **Paso 4: Sube los cambios y limpia**  
```bash
# Subir cambios (observa el -u para establecer upstream)
git push -u origin main

# Eliminar rama local y remota
git branch -d feature/login
git push origin --delete feature/login
```

---

## **4. Buenas Prácticas**  
1. **Mergea solo cuando esté listo**: Nunca merges código no probado. 
2. Siempre usa --no-ff en merges importantes: Evita merges invisibles (siempre crea un commit de fusión).  
   ```bash
   git merge --no-ff feature/login
   ```
3. Sincroniza antes de mergear:
   ```bash
   git pull origin main # -> Equivale a git fetch origin + git merge origin/main  
   # o git pull --rebase origin main -> Equivale a git fetch origin + git rebase origin/main
   ```
4. Elimina ramas mergeadas:
   - Reduce desorden en el repositorio
   - Evita confusiones futuras
      ```bash
     git branch -d feature/login  # Borra la rama local
     git push origin --delete feature/login  # Borra la rama remota
     ```
5. Usa mensajes descriptivos:
   ```bash
   git merge --no-ff feature/login -m "FEAT: Merge login authentication system"
   ```

---

## **5. Comandos Clave**  

| Comando | Descripción |  
|---------|-------------|  
| `git merge <rama>` | Fusiona una rama con la actual. |  
| `git merge --abort` | Cancela el merge si hay conflictos. |  
| `git merge --no-ff` | Merge con commit de fusión (recomendado). |

| `git push -u origin main` | Sube cambios y establece upstream. |

| `git branch -d feature` | Elimina rama local mergeada. |
| `git push origin --delete feature` | Elimina rama remota. |


| `git log --graph --oneline` | Muestra el historial de merges. |  
| `git diff main..feature` | Compara cambios antes de mergear. |  

---

## **6. Diagrama de Merge**  
```mermaid
gitGraph
    commit id: "A"
    branch feature
    checkout feature
    commit id: "B"
    commit id: "C"
    checkout main
    commit id: "D"
    merge feature id: "Merge Commit"
```

---

## **7. Alternativas al Merge**  
- **`git rebase`**: Reorganiza el historial (para una línea de tiempo limpia).  
- **`git cherry-pick`**: Copia commits específicos de una rama a otra.  

---

**⚠️ Advertencia**:  
Evita `git push --force` después de un merge, ya que reescribe el historial (peligroso en equipo).