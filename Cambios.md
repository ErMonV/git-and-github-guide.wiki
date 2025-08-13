# EXTRA

### **`git restore` vs `git checkout -- archivo`**

Ambos comandos restauran archivos a un estado anterior, pero con diferencias clave:

### **1. `git restore` (Recomendado en Git moderno)**

**Qué hace**:

- Restaura archivos desde el **Staging Area** o el **último commit** al Working Directory.
    
- Diseñado para reemplazar el uso ambiguo de `git checkout -- archivo`.
    

#### **Casos de uso**:

|Comando|Descripción|
|---|---|
|`git restore archivo.txt`|Descarta cambios en el Working Directory (lo vuelve igual al último commit).|
|`git restore --staged archivo.txt`|Quita el archivo del Staging Area (pero mantiene cambios en Working Directory).|
|`git restore --source=HEAD~2 archivo.txt`|Trae la versión del archivo desde 2 commits atrás.|

**Ejemplo**:

```bash
# Descarta cambios locales en 'archivo.txt' (lo iguala al último commit):
git restore archivo.txt

# Quita 'archivo.txt' del Staging (pero guarda los cambios):
git restore --staged archivo.txt
```

### **2. `git checkout -- archivo` (Legacy)**

**Qué hace**:

- Descarta cambios en el **Working Directory** (igual que `git restore archivo`).
    
- **No puede sacar archivos del Staging** (para eso se usa `git reset HEAD archivo` o `git restore --staged`).
    

#### **Ejemplo**:

```bash
# Descarta cambios en 'archivo.txt' (como git restore):
git checkout -- archivo.txt
```

### **🔍 Diferencias Clave**:

|Característica|`git restore`|`git checkout -- archivo`|
|---|---|---|
|**Quitar del Staging**|✅ `--staged`|❌ (Requiere `git reset`)|
|**Restaurar versiones antiguas**|✅ `--source=<commit>`|❌|
|**Recomendado**|✅ (Git 2.23+)|⚠️ (Legacy)|

### **📌 ¿Cuándo usar cada uno?**

1. **Para descartar cambios locales**:

```bash
git restore archivo.txt      # Moderno
git checkout -- archivo.txt  # Legacy (funciona igual)
```
    
2. **Para sacar archivos del Staging**: 

```bash
git restore --staged archivo.txt  # Moderno
git reset HEAD archivo.txt        # Alternativa
```

3. **Para recuperar versiones antiguas**:

```bash
git restore --source=HEAD~2 archivo.txt  # Trae versión de 2 commits atrás
```
