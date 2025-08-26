# Tutorial de Markdown

Para más información visita: [Sintaxis de escritura y formato básicos](https://docs.github.com/es/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) y [Trabajar con formato avanzado](https://docs.github.com/es/get-started/writing-on-github/working-with-advanced-formatting)

---

<details>

<summary>Estructura para encabezado colapsado</summary>

**_\<details>_**

**_\<summary>"Título del encabezado colapsado"\</summary>_**

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Maecenas risus dolor, vehicula vitae tempor sed, congue facilisis nulla. Integer odio dui, lobortis nec imperdiet ac, laoreet vel lorem. Nam accumsan lacus et odio faucibus, varius iaculis mauris feugiat. Orci varius natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Ut at erat erat. Etiam malesuada euismod lorem, eu sagittis justo mollis ac. Duis mattis consectetur vulputate. Nulla leo odio, egestas vitae vestibulum ut, ullamcorper vitae erat. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Curabitur dictum nisi in tortor scelerisque finibus. Nam non laoreet ipsum, eget lobortis nisl. Phasellus congue eros ex, mollis pulvinar purus dignissim sit amet. Proin mattis mauris non sollicitudin iaculis. Sed vehicula nisl sit amet interdum aliquam. Mauris sed mi quis lorem volutpat maximus. Integer sit amet augue eget libero consequat sodales vel finibus sem.

**_\<details>_**

Opcionalmente, para que la sección se muestre como abierta de manera predeterminada, agregue el atributo open a la etiqueta \<details>:

**_\<details open>_**

</details>

---

<details>
<summary>Encabezados</summary>

# Encabezado 1 (con separador)

## Encabezado 2 (con separador)

### Encabezado 3

#### Encabezado 4

</details>

---

<details>

<summary>Comentarios</summary>

El contenido bajo el siguiente formato no se mostrará en el renderizado de Markdown:

\<!-- Comentario -->

<!-- Este contenido no se mostrará en el renderizado de Markdown -->

</details>

---

<details>

<summary>Texto</summary>

Texto normal

**Negritas**

*Italica*

_Italica_

<u>Subrayado</u>

~~Tachar texto~~

**~~Este es un texto combinado tachado + negritas~~**

</details>

---

<details>

<summary>Ignorar formato Markdown</summary>

Texto de ejemplo: Cambiar el nombre de \*proyecto-nuevo\* a \*proyecto-viejo\*. < --- En este caso, se evitan las negritas a pesar del texto entre asteriscos.

</details>

---

<details>

<summary>Quotes</summary>

> Frase: Meega nala kweesta

</details>

---

<details>

<summary>Emojis</summary>

Emojis: :smile_cat:

</details>

---

<details>

<summary>Enlaces</summary>

## Enlace

Visita el tutorial de markdown: [Texto que toma el lugar del enlace](https://www.youtube.com/watch?v=_hI14xuvQag&t=231s)

## Email

<correo@correo.com>

## Referencias

Esta es una referencia a un [video][YouTube] de YouTube.

Este es un texto con dos referencias<sup>[1]</sup> y otra más<sup>[2]</sup>.  

Referencias:

\[YouTube]: https://www.youtube.com/watch?v=_hI14xuvQag&t=231s.

\[1]: https://www.youtube.com/watch?v=_hI14xuvQag&t=231s.

\[2]: https://www.youtube.com/watch?v=_hI14xuvQag&t=231s.

[YouTube]: https://www.youtube.com/watch?v=_hI14xuvQag&t=231s "Tooltip opcional"
[1]: https://www.youtube.com/watch?v=_hI14xuvQag&t=231s
[2]: https://www.youtube.com/watch?v=_hI14xuvQag&t=231s

</details>

---

<details>

<summary>Listas</summary>

## Lista desordenadas
 
- Item 1
- Item 2
- Item 3:
	- Item 3.1
	- Item 3.2

## Listas ordenadas

1. Item 1
2. Item 2
3. Item 3
	1. Item 3.1
	2. Item 3.2

## Listas de tareas

- [x] Task 1
- [ ] Task 2
- [ ] Task 3
- [ ] \(Si se escribe entre parentesis, se pone antes un \) Task 4

</details>

---

<details>

<summary>Tablas</summary>

[Sugerencia: Markdown Tables generator](https://www.tablesgenerator.com/markdown_tables)

| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |

Puede alinear el texto a la izquierda, a la derecha o en el centro de una columna al incluir dos puntos : a la izquierda, a la derecha o a ambos lados de los guiones en la línea de encabezamiento.

| Left-aligned | Center-aligned | Right-aligned |
| :---         |     :---:      |          ---: |
| git status   | git status     | git status    |
| git diff     | git diff       | git diff      |

Para incluir una barra vertical | como contenido en su celda, utilice una \ antes de la barra vertical:

| Name     | Character |
| ---      | ---       |
| Backtick | `         |
| Pipe     | \|        |

</details>

---

<details>

<summary>Código</summary>

## Código inline

`print("Hola mundo")`

## Codigo multilinea

```
print("Hola mundo")
print("Adios")

```

``` Python
print("Hola mundo")
print("Adios")
# En este bloque indicamos el lenguaje de programacion especifico
```

Para mostrar las comillas simples triples en un bloque de código cercado, enciérralas en comillas simples cuádruples.

````
```
Look! You can see my backticks.
```
````

## Command prompt

~~~
Instrucciones
Comando 1
Comando 2
Comando 3
~~~

</details>

---

<details>

<summary>Imágenes</summary>

![Texto de la imagen](https://images.unsplash.com/photo-1741696482470-37544b32e8e6?q=80&w=687&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D)

![Texto de la imagen](https://media.giphy.com/media/v1.Y2lkPTgyYTE0OTNieG9zcWU0dXJ2dG9kcGd3b2c0NDRzNDk0bWdhbThscjI3ajZ0aHRqcSZlcD12MV9naWZzX3RyZW5kaW5nJmN0PWc/xT4uQ8In2MldI3JL56/giphy.gif)

</details>

---

<details>

<summary>Insignias (badges)</summary>

![](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)

![](https://img.shields.io/badge/GroupMe-00AFF0?style=for-the-badge&logo=groupme&logoColor=white)

![GitHub followers](https://img.shields.io/github/followers/ErMonV)

</details>

---

<details>

<summary>Videos</summary>

En Markdown (como en GitHub, Obsidian, o plataformas similares), no puedes incrustar directamente la previsualización de un video como lo harías en HTML con un tag <video>. Sin embargo, hay varias formas de lograr un efecto similar:

[![Miniatura clickeable de un video](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQoiMtJG_PC4lsb3-GZAiTZkUXAm3VlkJC1Ag&s)](https://www.youtube.com/watch?v=9eaA1-U3Nyk)

</details>

---

<details>

<summary>Alertas</summary>

> [!NOTE]
> Información útil que los usuarios deben conocer, incluso al leer el contenido por encima.

> [!TIP]
> Consejos útiles para hacer las cosas mejor o más fácilmente.

> [!IMPORTANT]
> Información clave que los usuarios necesitan conocer para lograr su objetivo.

> [!WARNING]
> Información urgente que requiere atención inmediata del usuario para evitar problemas.

> [!CAUTION]
> Advierte sobre los riesgos o las consecuencias negativas de ciertas acciones.

</details>

---

<details>

<summary>Expresiones matemáticas</summary>

Para habilitar una comunicación clara de las expresiones matemáticas, GitHub admite expresiones matemáticas con formato LaTeX en Markdown.
Hay dos opciones para delimitar una expresión matemática insertada con el texto. Puedes rodear la expresión con símbolos de dólar ($) o iniciar la expresión con $` y terminarla con `$. Esta última sintaxis es útil cuando la expresión que escribes contiene caracteres que se superponen con la sintaxis de Markdown.

Esta oración usa delimitadores `$` para mostrar math inline: $\sqrt{3x-1}+(1+x)^2$

Esta oración usa delimitadores $ \` y \` $ para mostrar math inline: $`\sqrt{3x-1}+(1+x)^2`$

Dentro de una expresión matemática, agrega el símbolo \ antes del símbolo $ explícito.

Esta expresión utiliza `\$` para mostrar un signo de dólar: $`\sqrt{\$4}`$

Fuera de una expresión matemática, pero en la misma línea, rodea de etiquetas "span" el símbolo $ explícito.

Para dividir <span>$</span>100 por la mitad, calculamos $100/2$

$\sqrt[3]{\frac{250}{2}} = \sqrt[3]{125} = 5$

$\int_0^{\infty} x \mathrm{d}x$

$\lim_{x\rightarrow\infty}\frac{3+x}{x^2}$

Para agregar una expresión matemática como un bloque, empieza una línea nueva y delimita la expresión con dos símbolos de dólar ($$).

**The Cauchy-Schwarz Inequality**

$$\left( \sum_{k=1}^n a_k b_k \right)^2 \leq \left( \sum_{k=1}^n a_k^2 \right) \left( \sum_{k=1}^n b_k^2 \right)$$

$$\begin{matrix}
5 & 4 & 8 \\  
4 & 0 & 7 \\  
3 & 5 & 6
\end{matrix}$$

$$\begin{equation}
F = ma \quad\text{Segunda ley de Newton}
\end{equation}$$

Otra opción es usar la sintaxis de bloque de código ```math para mostrar una expresión matemática como un bloque. Con esta sintaxis, no es necesario usar los delimitadores $$. Lo siguiente se representará igual que antes:

**The Cauchy-Schwarz Inequality**
```math
\left( \sum_{k=1}^n a_k b_k \right)^2 \leq \left( \sum_{k=1}^n a_k^2 \right) \left( \sum_{k=1}^n b_k^2 \right)
```


GitHub no soporta entornos LaTeX complejos como multline, align, o saltos de línea (\\) en su renderizado nativo de Markdown. Pero hay soluciones efectivas:

$$\begin{multline}
(x+y+z)^3+k = x^3+y^3+z^3 \\  
+ 3x^2y + 3x^2z + 3xy^2 + 3y^2z + 3xz^2 + 3yz^2 + 6xyz + k
\end{multline}$$

</details>

---

<details>

<summary>Uso de mermaid</summary>

[Sugerencia: Mermaid Live Editor](https://mermaid.live/edit#pako:eNpVjUFvgkAQhf_KZk5tgkZABfbQpGLrxaQ9eCp4mMjIEmWXLEusBf57F4ypfad5ed9708JBZQQcjmd1OQjUhu3WqWRWr0ksdFGbEus9m0xeug0ZVipJ146tnjaK1UJVVSHz5xu_GiAWt9sBI2ZEIU_9LYrH_oekjq2TLVZGVfvHZHdRHXtLik9h5_8nQpNtvSdH5EecHFCzGPWIgAO5LjLgRjfkQEm6xMFCO6QpGEElpcDtmaE-pZDK3nYqlF9KlfeaVk0uwG6fa-uaKkND6wJzjX8IyYx0rBppgC_GBeAtfAP3l8tp6LteGMy8pRt6ngNX4PNw6s2jKFi4cz-IIj_sHfgZX86mYbCYPcjtfwG0QnUd)

```mermaid
---
config:
  theme: neutral
  look: neo
---
flowchart TD

    A[Christmas] -->|Get money| B(Go shopping)

    B --> C{Let me think}

    C -->|One| D[Laptop]

    C -->|Two| E[iPhone]

    C -->|Three| F[fa:fa-car Car]

    %% Estilos avanzados

    %% 1. Define una clase de estilo
    classDef mismoColorA fill:#FF5252,stroke:#D50000,stroke-width:4px,color:white
    
    %% 2. Aplica la clase a los nodos
    class A,B,C mismoColorA

    %% style A fill:#FF5252,stroke:#D50000,stroke-width:4px,color:white  %% Rojo intenso
    %% style B fill:#651FFF,stroke:#0100CA,stroke-width:4px,color:white  %% Azul eléctrico  
    %% style C fill:#FFD600,stroke:#FF6D00,stroke-width:4px,color:black  %% Amarillo-Naranja
    %% style D fill:#00C853,stroke:#005005,stroke-width:4px,color:white  %% Verde lima
    %% style E fill:#FF4081,stroke:#C60055,stroke-width:4px,color:white  %% Rosa neón
    %% style F fill:#304FFE,stroke:#0026CA,stroke-width:4px,color:white  %% Azul profundo
    %% style G fill:#FFAB00,stroke:#FF6D00,stroke-width:4px,color:black  %% Dorado
    %% style H fill:#00B8D4,stroke:#0088A3,stroke-width:4px,color:white  %% Turquesa
    %% style I fill:#FF3D00,stroke:#DD2C00,stroke-width:4px,color:white  %% Rojo fuego
    %% style J fill:#6200EA,stroke:#0400B3,stroke-width:4px,color:white  %% Violeta
    %% style K fill#64DD17,stroke:#1B5E20,stroke-width:4px,color:black  %% Verde fluorescente
    %% style L fill:#C51162,stroke:#8E0038,stroke-width:4px,color:white  %% Fucsia
    %% style M fill:#2962FF,stroke:#0039CB,stroke-width:4px,color:white  %% Azul royal
    %% style N fill:#FF6D00,stroke:#E65100,stroke-width:4px,color:white  %% Naranja quemado
    %% style O fill:#00BFA5,stroke:#00897B,stroke-width:4px,color:white  %% Verde esmeralda
    %% style P fill#AA00FF,stroke:#7200CA,stroke-width:4px,color:white  %% Púrpura
    %% style Q fill:#FFD740,stroke:#FFAB00,stroke-width:4px,color:black  %% Amarillo brillante
    %% style R fill:#00B0FF,stroke:#0091EA,stroke-width:4px,color:white  %% Azul cielo
    %% style S fill#FF1744,stroke:#D50000,stroke-width:4px,color:white  %% Rojo sangre
    %% style T fill:#3D5AFE,stroke:#0031CA,stroke-width:4px,color:white  %% Azul cobalt
    %% style U fill#76FF03,stroke:#2E7D32,stroke-width:4px,color:black  %% Verde limón
    %% style V fill#F50057,stroke:#BB002F,stroke-width:4px,color:white  %% Rosa shock
    %% style W fill#536DFE,stroke:#304FFE,stroke-width:4px,color:white  %% Azul índigo
    %% style X fill#FF9100,stroke:#FF6D00,stroke-width:4px,color:black  %% Naranja
    %% style Y fill#00E676,stroke:#00C853,stroke-width:4px,color:black  %% Verde menta
    %% style Z fill#D500F9,stroke:#9E00C5,stroke-width:4px,color:white  %% Magenta
    
    %% Líneas gruesas y colores vibrantes
    linkStyle default stroke:#FA1446,stroke-width:4px
```

```mermaid
sequenceDiagram

    Alice->>+John: Hello John, how are you?

    Alice->>+John: John, can you hear me?

    John-->>-Alice: Hi Alice, I can hear you!

    John-->>-Alice: I feel great!
```

```mermaid
classDiagram

    Animal <|-- Duck

    Animal <|-- Fish

    Animal <|-- Zebra

    Animal : +int age

    Animal : +String gender

    Animal: +isMammal()

    Animal: +mate()

    class Duck{

      +String beakColor

      +swim()

      +quack()

    }

    class Fish{

      -int sizeInFeet

      -canEat()

    }

    class Zebra{

      +bool is_wild

      +run()

    }
```

```mermaid
stateDiagram-v2

    [*] --> Still

    Still --> [*]

    Still --> Moving

    Moving --> Still

    Moving --> Crash

    Crash --> [*]
```

```mermaid
gantt

    title A Gantt Diagram

    dateFormat  YYYY-MM-DD

    section Section

    A task           :a1, 2014-01-01, 30d

    Another task     :after a1  , 20d

    section Another

    Task in sec      :2014-01-12  , 12d

    another task      : 24d
```

```mermaid
journey

    title My working day

    section Go to work

      Make tea: 5: Me

      Go upstairs: 3: Me

      Do work: 1: Me, Cat

    section Go home

      Go downstairs: 5: Me

      Sit down: 3: Me
```


```mermaid
gitGraph
    commit
    commit
    branch feature
    checkout feature
    commit
    commit
    checkout main
    merge feature
    commit
    commit
```


```mermaid
pie title Pets adopted by volunteers
    "Dogs" : 386
    "Cats" : 85
    "Rats" : 15
```


```mermaid
mindmap
    root((mindmap))
        Origins
            Long history
            ::icon(fa fa-book)
            Popularisation
                British popular psychology author Tony Buzan
        Research
            On effectiveness<br/>and features
            On Automatic creation
                Uses
                    Creative techniques
                    Strategic planning
                    Argument mapping
        Tools
            Pen and paper
            Mermaid
```


```mermaid
quadrantChart
    title Reach and engagement of campaigns
    x-axis Low Reach --> High Reach
    y-axis Low Engagement --> High Engagement
    quadrant-1 We should expand
    quadrant-2 Need to promote
    quadrant-3 Re-evaluate
    quadrant-4 May be improved
    Campaign A: [0.3, 0.6]
    Campaign B: [0.45, 0.23]
    Campaign C: [0.57, 0.69]
    Campaign D: [0.78, 0.34]
    Campaign E: [0.40, 0.34]
    Campaign F: [0.35, 0.78]
```


```mermaid
xychart-beta
    title "Sales Revenue"
    x-axis [jan, feb, mar, apr, may, jun, jul, aug, sep, oct, nov, dec]
    y-axis "Revenue (in $)" 4000 --> 11000
    bar [5000, 6000, 7500, 8200, 9500, 10500, 11000, 10200, 9200, 8500, 7000, 6000]
    line [5000, 6000, 7500, 8200, 9500, 10500, 11000, 10200, 9200, 8500, 7000, 6000]
```


```mermaid
block-beta
    columns 3
    doc>"Document"]:3
    space down1<[" "]>(down) space

  block:e:3
          l["left"]
          m("A wide one in the middle")
          r["right"]
  end
    space down2<[" "]>(down) space
    db[("DB")]:3
    space:3
    D space C
    db --> D
    C --> db
    D --> C
    style m fill:#d6d,stroke:#333,stroke-width:4px
```

</details>

---

<details>

<summary>Uso de GeoJSON</summary>

```geojson
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "id": 1,
      "properties": {
        "ID": 0
      },
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
              [-90,35],
              [-90,30],
              [-85,30],
              [-85,35],
              [-90,35]
          ]
        ]
      }
    }
  ]
}
```
</details>

---

<details>

<summary>Uso de TopoJSON</summary>

```topojson
{
  "type": "Topology",
  "transform": {
    "scale": [0.0005000500050005, 0.00010001000100010001],
    "translate": [100, 0]
  },
  "objects": {
    "example": {
      "type": "GeometryCollection",
      "geometries": [
        {
          "type": "Point",
          "properties": {"prop0": "value0"},
          "coordinates": [4000, 5000]
        },
        {
          "type": "LineString",
          "properties": {"prop0": "value0", "prop1": 0},
          "arcs": [0]
        },
        {
          "type": "Polygon",
          "properties": {"prop0": "value0",
            "prop1": {"this": "that"}
          },
          "arcs": [[1]]
        }
      ]
    }
  },
  "arcs": [[[4000, 0], [1999, 9999], [2000, -9999], [2000, 9999]],[[0, 0], [0, 9999], [2000, 0], [0, -9999], [-2000, 0]]]
}
```

</details>

---

<details>

<summary>Uso de modelos STL 3D</summary>

```stl
solid cube_corner
  facet normal 0.0 -1.0 0.0
    outer loop
      vertex 0.0 0.0 0.0
      vertex 1.0 0.0 0.0
      vertex 0.0 0.0 1.0
    endloop
  endfacet
  facet normal 0.0 0.0 -1.0
    outer loop
      vertex 0.0 0.0 0.0
      vertex 0.0 1.0 0.0
      vertex 1.0 0.0 0.0
    endloop
  endfacet
  facet normal -1.0 0.0 0.0
    outer loop
      vertex 0.0 0.0 0.0
      vertex 0.0 0.0 1.0
      vertex 0.0 1.0 0.0
    endloop
  endfacet
  facet normal 0.577 0.577 0.577
    outer loop
      vertex 1.0 0.0 0.0
      vertex 0.0 1.0 0.0
      vertex 0.0 0.0 1.0
    endloop
  endfacet
endsolid
```
</details>

