# Deshacer Cambios: git restore vs git checkout -- archivo

## Tabla de Contenidos

1. [git restore (Recomendado en Git moderno)](#1-git-restorerecomendado-en-git-moderno)
2. [git checkout -- archivo (Legacy)](#2-git-checkout---archivolegacy)
3. [Diferencias Clave](#-diferencias-clave)
4. [¿Cuándo usar cada uno?](#-cuándo-usar-cada-uno)

---

## 1. git restore (Recomendado en Git moderno)

**Qué hace**:

- Restaura archivos desde el **Staging Area** o el **último commit** al Working Directory.
    
- Diseñado para reemplazar el uso ambiguo de `git checkout -- archivo`.
    

#### **Casos de uso**:

```bash
# Descarta cambios en el Working Directory (lo vuelve igual al último commit):
git restore archivo.txt

# Quita el archivo del Staging Area (pero mantiene cambios en Working Directory):
git restore --staged archivo.txt

# Descarta cambios en el Working Directory (trae la versión del archivo desde 2 commits atrás):
git restore --source=HEAD~2 archivo.txt
```

## 2. git checkout -- archivo (Legacy)

**Qué hace**:

- Descarta cambios en el **Working Directory** (igual que `git restore archivo.txt`).
    
- **No puede sacar archivos del Staging** (para eso se usa `git restore --staged archivo.txt` o `git reset HEAD archivo`).

## 🔍 Diferencias Clave:

```mermaid
---
config:
  theme: neutral
  look: neo
---
flowchart LR
    A[Working Directory] --"add"--> B[Staging Area]
    B --"commit"--> C[Repository]
    C --"restore/checkout"--> A
    B --"restore --staged"--> A

    %% Estilos avanzados
    style A fill:#FF5252,stroke:#D50000,stroke-width:4px,color:white
    style B fill:#651FFF,stroke:#0100CA,stroke-width:4px,color:white
    style C fill:#FFD600,stroke:#FF6D00,stroke-width:4px,color:black

    %% Líneas gruesas y colores vibrantes
    linkStyle default stroke:#FA1446,stroke-width:4px
```

| Característica                                       | `git restore`          | `git checkout -- archivo` |
| ---------------------------------------------------- | ---------------------- | ------------------------- |
| **Restaurar version del Staging y quitarla de ahí**  | ✅ `--staged`          | ❌ (Requiere `git reset`) |
| **Restaurar versiones de commits antiguos**          | ✅ `--source=<commit>` | ❌                        |
| **Restaurar versión del último commit**              | ✅                     | ✅                        |
| **Recomendado**                                      | ✅ (Git 2.23+)         | ⚠️ (Legacy)               |

## 📌 ¿Cuándo usar cada uno?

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
