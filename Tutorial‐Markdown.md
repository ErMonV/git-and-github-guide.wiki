# Encabezado 1

## Encabezado 2

### Encabezado 3

#### Encabezado 4

---

Texto normal

**Negritas**

*Italica*

_Italica_

<u>Subrayado</u>

~~Tachar texto~~

**~~Este es un texto combinado tachado + negritas~~**

> Quote: Meega nala kweesta

Emojis: :smile_cat:

---

## Enlace

Visita el tutorial de markdown: [Texto que toma el lugar del enlace](https://www.youtube.com/watch?v=_hI14xuvQag&t=231s)

## Email

<correo@correo.com>

## Referencias

Esto es una referencia[ref]

Here is a simple footnote[^1].
A footnote can also have multiple lines[^2].

[ref]: https://www.youtube.com/watch?v=_hI14xuvQag&t=231s

[^1]: My reference.
[^2]: To add line breaks within a footnote, prefix new lines with 2 spaces.
  This is a second line.

---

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

---

## Tablas

[Sugerencia: Markdown Tables generator](https://www.tablesgenerator.com/markdown_tables)

| Item 1 | Item 2 | Item 3 |
| ------ | ------ | ------ |
| P1      | P2     | P3     |

---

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

## Command prompt

~~~
Instrucciones
Comando 1
Comando 2
Comando 3
~~~

---

## Imágenes

![Texto de la imagen](https://images.unsplash.com/photo-1741696482470-37544b32e8e6?q=80&w=687&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D)

![Texto de la imagen](https://media.giphy.com/media/v1.Y2lkPTgyYTE0OTNieG9zcWU0dXJ2dG9kcGd3b2c0NDRzNDk0bWdhbThscjI3ajZ0aHRqcSZlcD12MV9naWZzX3RyZW5kaW5nJmN0PWc/xT4uQ8In2MldI3JL56/giphy.gif)

---

## Insignias o badges

![](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)

![](https://img.shields.io/badge/GroupMe-00AFF0?style=for-the-badge&logo=groupme&logoColor=white)

![GitHub followers](https://img.shields.io/github/followers/ErMonV)

---

## Videos

En Markdown (como en GitHub, Obsidian, o plataformas similares), no puedes incrustar directamente la previsualización de un video como lo harías en HTML con un tag <video>. Sin embargo, hay varias formas de lograr un efecto similar:

[![Miniatura clickeable de un video](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQoiMtJG_PC4lsb3-GZAiTZkUXAm3VlkJC1Ag&s)](https://www.youtube.com/watch?v=9eaA1-U3Nyk)

---

---
## Ecuaciones LaTex

$$ \sqrt[3]{\frac{250}{2}} = \sqrt[3]{125} = 5 $$

$$ \int_0^{\infty} x \mathrm{d}x $$

$$ \lim_{x\rightarrow\infty}\frac{3+x}{x^2} $$

$$ \begin{matrix}
5 & 4 & 8 \\  
4 & 0 & 7 \\  
3 & 5 & 6
\end{matrix} $$

$$ \begin{equation}
F = ma \quad\text{Segunda ley de Newton}
\end{equation} $$

GitHub no soporta entornos LaTeX complejos como multline, align, o saltos de línea (\\) en su renderizado nativo de Markdown. Pero hay soluciones efectivas:
$$ \begin{multline}
(x+y+z)^3+k = x^3+y^3+z^3 \\  
+ 3x^2y + 3x^2z + 3xy^2 + 3y^2z + 3xz^2 + 3yz^2 + 6xyz + k
\end{multline} $$

---

## Diagramas en mermaid

[Sugerencia: Mermaid Live Editor](https://mermaid.live/edit#pako:eNpVjUFvgkAQhf_KZk5tgkZABfbQpGLrxaQ9eCp4mMjIEmWXLEusBf57F4ypfad5ed9708JBZQQcjmd1OQjUhu3WqWRWr0ksdFGbEus9m0xeug0ZVipJ146tnjaK1UJVVSHz5xu_GiAWt9sBI2ZEIU_9LYrH_oekjq2TLVZGVfvHZHdRHXtLik9h5_8nQpNtvSdH5EecHFCzGPWIgAO5LjLgRjfkQEm6xMFCO6QpGEElpcDtmaE-pZDK3nYqlF9KlfeaVk0uwG6fa-uaKkND6wJzjX8IyYx0rBppgC_GBeAtfAP3l8tp6LteGMy8pRt6ngNX4PNw6s2jKFi4cz-IIj_sHfgZX86mYbCYPcjtfwG0QnUd)

```mermaid
flowchart TD

    A[Christmas] -->|Get money| B(Go shopping)

    B --> C{Let me think}

    C -->|One| D[Laptop]

    C -->|Two| E[iPhone]

    C -->|Three| F[fa:fa-car Car]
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


```mermaid

```