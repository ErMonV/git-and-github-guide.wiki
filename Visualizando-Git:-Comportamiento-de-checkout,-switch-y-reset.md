```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature/login
    checkout feature/login
    commit id: "C"
    commit id: "D"
    checkout main
    commit id: "E"
    commit id: "F"
    merge feature/login id: "Merge"
    commit id: "G" tag: "HEAD en main"
```

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature/login
    checkout feature/login
    commit id: "C"
    commit id: "D" tag: "HEAD (detached)"
    checkout main
    commit id: "E"
    commit id: "F"
    merge feature/login id: "Merge"
    commit id: "G"
```

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature/login
    checkout feature/login
    commit id: "C"
    commit id: "D" tag: "HEAD (detached)"
    commit id: "H-staged" type: HIGHLIGHT
    checkout main
    commit id: "E"
    commit id: "F"
    merge feature/login id: "Merge"
    commit id: "G"
```

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature/login
    checkout feature/login
    commit id: "C"
    commit id: "D"
    branch new-branch
    checkout new-branch
    commit id: "H-staged" tag: "HEAD en new-branch"
    checkout main
    commit id: "E"
    commit id: "F"
    merge feature/login id: "Merge"
    commit id: "G"
```


```mermaid
flowchart TD
    A([Start]) --> n3["Estado inicial: HEAD en main"]
    n3 --> n1["git checkout D"]
    n1 --> n2["Ahora HEAD es detached (en commit D)"]
    n2 --> B{"¿Nuevo commit desde HEAD detached?"}
    
    B -->|Sí| C["Commits huérfanos (no pertenencen a ninguna rama).Si cambias de rama, se perderán."]
    C --> n5["LA solución es crear una nueva rama en el commit actual y luego mover HEAD a la nueva rama: git branch new-branch + git checkout new-branch"]
    n5 --> n6["Los commits ahora están seguros en new-branch"]
    
    B -->|No| D["Sin cambios"]
    D --> n7["Es seguro cambiar de rama: git checkout main"]
    
    %% Estilos
    classDef question fill:#f9f,stroke:#333;
    classDef action fill:#bbf,stroke:#333;
    class B question
    class n1,n2,n5,n6,n7 action
```



```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature/login
    checkout feature/login
    commit id: "C"
    commit id: "D"
    checkout main
    commit id: "E" tag: "HEAD en main"
    commit id: "F-obsolete" type: HIGHLIGHT
    commit id: "G-obsolete" type: HIGHLIGHT
```

```mermaid
flowchart TD
    A["Estado inicial: HEAD en G (último commit al momento)"] --> N1["git reset B: mueve HEAD (y la ubicación de la rama actual) al commit B"]
    N1 --> B["git reset --soft B"] & C["git reset --mixed B"] & D["git reset --hard B"]
    B --> E["Cambios se conservan en Working Directory y en Staging"]
    C --> F["Cambios se conservan en Working Directory, pero se eliminan de Staging"]
    D --> G["Cambios se eliminan de Staging y Working Directory"]
    E --> H["Listo para un nuevo: git commit"]
    F --> I["Es necesario hacer: git add + git commit"]
    G --> J["Los cambios se pierden para siempre (a menos que uses un git reflog)"]
    style B fill:#BBDEFB
    style C fill:#FFF9C4
    style D fill:#FFCDD2
```


```mermaid
gitGraph
    commit id: "A"
    commit id: "B" tag: "HEAD en main"
    branch feature/login
    checkout feature/login
    commit id: "C"
    commit id: "D"
    checkout main
    commit id: "E-obsolete" type: HIGHLIGHT
    commit id: "F-obsolete" type: HIGHLIGHT
    commit id: "G-obsolete" type: HIGHLIGHT
```

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature/login
    checkout feature/login
    commit id: "C"
    commit id: "D"
    checkout main
    commit id: "H" tag: "HEAD en main"
```
```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature/login
    checkout feature/login
    commit id: "C"
    commit id: "D"
    checkout main
    commit id: "E'"
    commit id: "F'"
    commit id: "G'"tag: "HEAD en main"
```

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature/login
    checkout feature/login
    commit id: "C"
    commit id: "D"
    checkout main
    commit id: "E"
    commit id: "F"
    commit id: "G"tag: "HEAD"
```

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature/login
    checkout feature/login
    commit id: "C"
    commit id: "D"
    checkout main
    commit id: "E"
    commit id: "F"
    commit id: "G"tag: "HEAD en main"
```
```mermaid
flowchart TD
    A(["✨ New-File creado (guardado en Working Directory)"]) --"📥 git add"--> B["🟢 Pasa a Staging Area (New-File preparado para commit)"]
    B --"💾 git commit -m 'mensaje'"--> C["🔶 Pasa al Repositorio (New-File guardado en historial de commits)"]
    C --"✏️ Editar archivo"--> D["🔴 Cambios solo en Working Directory (cambios modificados no stageados 🚨)"]
    D --"📥 git add"--> B

    %% Estilos mejorados
    style A fill:#E1F5FE,stroke:#039BE5,stroke-width:2px
    style B fill:#E8F5E9,stroke:#43A047,stroke-width:2px
    style C fill:#FFF9C4,stroke:#FFD600,stroke-width:2px
    style D fill:#FFEBEE,stroke:#EF5350,stroke-width:2px

    classDef start fill:#C8E6C9,stroke:#2E7D32,stroke-width:2px
    class A start
```
