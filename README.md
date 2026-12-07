# Examen práctico – Estructuras de Datos

Este repositorio contiene la solución de dos ejercicios de la plataforma HackerRank, desarrollados en Python 3, correspondientes a las categorías Trees y Heaps.

## Ejercicios desarrollados

### 1. Tree: Height of a Binary Tree

- **Categoría:** Trees.
- **Plataforma:** HackerRank.
- **Descripción:** calcular la altura de un árbol binario, definida como el número de aristas entre la raíz y la hoja más alejada.
- **Técnica utilizada:** recursividad.
- **Complejidad temporal:** O(n).
- **Complejidad espacial auxiliar:** O(h).

[Ver ejercicio en HackerRank](https://www.hackerrank.com/challenges/tree-height-of-a-binary-tree/problem)

### 2. Jesse and Cookies

- **Categoría:** Heaps.
- **Plataforma:** HackerRank.
- **Descripción:** determinar la cantidad mínima de combinaciones necesarias para que todas las galletas alcancen una dulzura mayor o igual a K.
- **Estructura utilizada:** montón mínimo (min-heap).
- **Biblioteca:** heapq.
- **Complejidad temporal:** O(n log n).
- **Complejidad espacial:** O(n).

[Ver ejercicio en HackerRank](https://www.hackerrank.com/challenges/jesse-and-cookies/problem)

## Requisitos

- Python 3 instalado.
- Editor de código o terminal.
- Acceso a HackerRank para ejecutar y verificar los ejercicios.

La biblioteca `heapq` utilizada en Jesse and Cookies forma parte de la biblioteca estándar de Python, por lo que no requiere una instalación adicional.

## Organización del repositorio

```text
examen-estructuras-datos/
│
├── README.md
│
├── Tree-Height-of-a-Binary-Tree/
│   └── solution.py
│
└── Jesse-and-Cookies/
    └── solution.py
```

## Cómo ejecutar los programas

### Tree: Height of a Binary Tree

1. Abrir la carpeta `Tree-Height-of-a-Binary-Tree`.
2. Abrir el archivo `solution.py`.
3. Ejecutar el programa con Python 3.
4. Ingresar la cantidad de nodos y los valores correspondientes, según la entrada solicitada por el programa.

También se puede ejecutar desde la terminal:

```bash
python solution.py
```

### Jesse and Cookies

1. Abrir la carpeta `Jesse-and-Cookies`.
2. Abrir el archivo `solution.py`.
3. Ejecutar el programa con Python 3.
4. Ingresar la cantidad de galletas, el valor mínimo de dulzura y los valores de dulzura.

Desde la terminal:

```bash
python solution.py
```

**Nota:** los archivos de solución deben conservar la plantilla de entrada y salida correspondiente si se desea ejecutarlos localmente como programas completos. Si se copia únicamente la función de HackerRank, será necesario agregar un programa de prueba que la invoque.

## Pruebas de referencia

### Tree: Height of a Binary Tree

La función calcula la cantidad de aristas del camino más largo entre la raíz y una hoja. Un árbol de un solo nodo tiene altura cero.

### Jesse and Cookies

Entrada de ejemplo:

```text
6 7
1 2 3 9 10 12
```

Salida esperada:

```text
2
```

## Informe y sustentaciones

El informe del examen contiene la descripción de los problemas, las estrategias de solución, los códigos implementados y el análisis de complejidad computacional.

**Videos de sustentación:**


- Tree: Height of a Binary Tree: [Agregar enlace del video].
- Jesse and Cookies: [Agregar enlace del video].

## Autora

[Nombre completo de la estudiante]
