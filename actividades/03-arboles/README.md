# Actividad de árboles — práctica provisional

**Estudiante:** Anderson Gil · SD1004 · Institución Universitaria Pascual Bravo

> Material preparado con asistencia de ChatGPT, para revisión personal antes de entrega.

> No se dispone del enunciado oficial. Este ejercicio es una práctica original, no una entrega cuya correspondencia con el taller esté confirmada.

## Construcción de un árbol binario de búsqueda

Inserto los valores 40, 20, 60, 10, 30, 50, 70, 25. Cada valor menor que el nodo va a la izquierda y cada valor mayor, a la derecha.

```text
             40
           /    \
         20      60
        /  \    /  \
      10   30  50   70
           /
          25
```

Raíz: 40. Hojas: 10, 25, 50, 70. Nodos internos: 40, 20, 30, 60. Altura: 3 aristas (4 niveles). Cada nodo tiene hasta dos hijos.

| Recorrido | Resultado |
|---|---|
| Preorden (raíz, izquierda, derecha) | 40, 20, 10, 30, 25, 60, 50, 70 |
| Inorden (izquierda, raíz, derecha) | 10, 20, 25, 30, 40, 50, 60, 70 |
| Postorden (izquierda, derecha, raíz) | 10, 25, 30, 20, 50, 70, 60, 40 |
| Por niveles (cola) | 40, 20, 60, 10, 30, 50, 70, 25 |

## Búsqueda e inserción

Para buscar 25: 40 → 20 → 30 → 25. Para insertar 55: 40 → 60 → 50, y se ubica como hijo derecho de 50.

```text
buscar(nodo, x):
    mientras nodo ≠ nulo:
        si nodo.dato = x: retornar verdadero
        si x < nodo.dato: nodo ← nodo.izquierdo
        si no: nodo ← nodo.derecho
    retornar falso
```

Buscar o insertar cuesta O(h), donde h es la altura. En un árbol balanceado h = O(log n); en uno degenerado puede ser O(n). Recorrer todos los nodos cuesta O(n). El inorden produce una secuencia ordenada en este tipo de árbol.

**Pendiente:** contrastar con las instrucciones reales del profesor.
