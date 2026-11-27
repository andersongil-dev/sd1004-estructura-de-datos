# Actividad 1 — Representación de estructuras de datos

**Estudiante:** Anderson Gil · SD1004 · Institución Universitaria Pascual Bravo

> Material preparado con asistencia de ChatGPT, para revisión personal antes de entrega.

## Arreglo

```text
índice    0     1     2     3     4
        +-----+-----+-----+-----+-----+
valor   |  8  |  3  | 15  |  2  |  9  |
        +-----+-----+-----+-----+-----+
```

Las casillas están organizadas por índice. Accedo a la tercera posición mediante arreglo[2]. Los elementos no tienen que estar ordenados por valor.

## Lista enlazada simple

```text
cabeza → [8 | •] → [3 | •] → [15 | •] → [9 | nulo]
```

Cada nodo contiene un dato y el enlace hacia el siguiente. El último apunta a nulo. Puedo agregar un nodo al comienzo cambiando la cabeza sin mover todos los datos.

## Pila

```text
        tope
          ↓
        [plato 3]
        [plato 2]
        [plato 1]
          base
```

El plato 3 fue el último en llegar y es el primero que retiro (LIFO). Si agrego el plato 4, pasa a ser el tope.

## Reflexión

La lista enlazada exige especial atención porque no basta con representar los datos: también hay que identificar hacia dónde apunta cada referencia, incluso cuando se agrega o elimina un nodo. La pila es más fácil de visualizar porque todo ocurre en el mismo extremo.

> Revisar esta reflexión y adaptarla a la experiencia real de dibujo.
