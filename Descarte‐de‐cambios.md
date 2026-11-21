# Deshacer Cambios: git restore vs git checkout -- archivo

## Tabla de Contenidos

1. [git restore (Recomendado en Git moderno)](#1-git-restorerecomendado-en-git-moderno)
2. [git checkout -- archivo (Legacy)](#2-git-checkout---archivolegacy)
3. [Diferencias Clave](#-diferencias-clave)
4. [¿Cuándo usar cada uno?](#-cuándo-usar-cada-uno)

---

## 1. git restore (Recomendado en Git moderno)

**Qué hace**:
- Descarta los cambios locales de un archivo, restaurándolo a su estado anterior.
- Diseñado específicamente para reemplazar el uso ambiguo de `git checkout -- archivo`.

### 🧠 Entendiendo las zonas de Git (La analogía de la mesa y la caja)
Para no confundirse con `git restore`, imagina:
- **Working Directory (La mesa de trabajo)**: Donde estás cortando, pegando y modificando archivos ahora mismo.
- **Staging Area (La caja temporal)**: Donde pones las cosas que *quieres* que salgan en la próxima foto (el próximo commit).
- **Último commit (La foto oficial)**: Lo que se guardó oficialmente la última vez.

### ¿Qué hace exactamente `git restore archivo.txt`?
Este comando **destruye tus cambios en la mesa (Working Directory)**. Lo que hace es tomar una versión guardada y pegarla en tu mesa. ¿De dónde la toma?
- **Por defecto**: Toma la versión de la **caja (Staging)**. Si no hay nada en la caja, toma la versión de la **foto (último commit)**.
- **Importante**: Este comando **NO toca la caja (Staging)**. Si tenías algo en el Staging, se queda ahí.

#### **Casos de uso**:

```bash
# 1. Descarta cambios en el Working Directory (lo vuelve igual al Staging o al último commit):
git restore archivo.txt

# 2. Quita el archivo del Staging Area (unstage), PERO MANTIENE los cambios en el Working Directory:
# (Este comando NO destruye tu código, solo lo saca de la caja).
git restore --staged archivo.txt

# 3. Trae la versión de un archivo desde un commit específico (ej. 2 commits atrás):
git restore --source=HEAD~2 archivo.txt
```

## 2. `git checkout -- archivo` (Legacy)

**Qué hace**:
- Descarta cambios en el **Working Directory** (hace lo mismo que `git restore archivo.txt`).
- **No puede sacar archivos del Staging** (para eso se necesita `git restore --staged archivo.txt` o `git reset HEAD archivo.txt`).
- Es el comando clásico, pero su sintaxis con `--` puede ser confusa y peligrosa si se te olvida.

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

**La diferencia fundamental entre los dos usos de `restore`:**

| Comando | ¿Qué zona modifica? | ¿Borra tus cambios de código? |
| :--- | :--- | :--- |
| `git restore archivo.txt` | **Working Directory** (la mesa). | **SÍ.** Destruye lo que escribiste en la mesa para poner la versión de la caja (Staging) o de la foto (Commit). |
| `git restore --staged archivo.txt` | **Staging Area** (la caja). | **NO.** Solo saca el archivo de la caja y lo devuelve a la mesa. Tus cambios de código siguen intactos en el Working Directory. |

**Comparación con el comando Legacy:**

| Característica | `git restore` | `git checkout -- archivo` |
| :--- | :--- | :--- |
| **Sacar archivo del Staging (unstage)** | ✅ `--staged` | ❌ (Requiere `git reset`) |
| **Restaurar versiones de commits antiguos** | ✅ `--source=<commit>` | ❌ (Solo trae la del HEAD actual) |
| **Restaurar versión del último commit** | ✅ (Por defecto) | ✅ |
| **Recomendado** | ✅ (Git 2.23+) | ⚠️ (Legacy / Obsoleto) |

## 📌 ¿Cuándo usar cada uno?

1. **Para descartar cambios locales en un archivo (volver al último commit o al Staging)**:

```bash
git restore archivo.txt      # Moderno (Recomendado)
git checkout -- archivo.txt  # Legacy (Funciona igual, pero no se recomienda)
```
    
2. **Para sacar archivos del Staging (deshacer un `git add` sin perder el código)**:

```bash
git restore --staged archivo.txt  # Moderno
git reset HEAD archivo.txt        # Alternativa clásica
```

3. **Para recuperar versiones antiguas de un archivo**:

```bash
git restore --source=HEAD~2 archivo.txt  # Trae la versión de 2 commits atrás
```