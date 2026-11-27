# Actividad 1 — Representación de estructuras de datos

**Estudiante:** Anderson Gil · SD1004 · Institución Universitaria Pascual Bravo

## Arreglo

```text
índice    0     1     2     3     4
        +-----+-----+-----+-----+-----+
valor   |  8  |  3  | 15  |  2  |  9  |
        +-----+-----+-----+-----+-----+
```

Los índices empiezan en 0. Por eso `arreglo[2]` da 15, el tercer valor. Los valores pueden estar en cualquier orden.

## Lista enlazada simple

```text
cabeza → [8 | •] → [3 | •] → [15 | •] → [9 | nulo]
```

Cada nodo guarda un dato y apunta al siguiente. El último apunta a nulo. Para insertar al inicio, enlazo el nuevo nodo con la cabeza y lo dejo como primera posición.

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

Al dibujar la lista, hay que revisar las flechas cada vez que se agrega o se quita un nodo. La pila es más fácil de seguir porque los platos entran y salen por el tope.
