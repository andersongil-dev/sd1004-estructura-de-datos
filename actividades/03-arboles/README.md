# Actividad de árboles — práctica provisional

**Estudiante:** Anderson Gil · SD1004 · Institución Universitaria Pascual Bravo

> No se dispone del enunciado oficial. Este ejercicio es una práctica original, no una entrega cuya correspondencia con el taller esté confirmada.

## Construcción de un árbol binario de búsqueda

Inserto 40, 20, 60, 10, 30, 50, 70 y 25 en ese orden. En cada paso, los menores van a la izquierda y los mayores a la derecha.

```text
             40
           /    \
         20      60
        /  \    /  \
      10   30  50   70
           /
          25
```

La raíz es 40 y las hojas son 10, 25, 50 y 70. Los nodos internos son 40, 20, 30 y 60. Hay 4 niveles, así que la altura es de 3 aristas. Cada nodo tiene como máximo dos hijos.

| Recorrido | Resultado |
|---|---|
| Preorden (raíz, izquierda, derecha) | 40, 20, 10, 30, 25, 60, 50, 70 |
| Inorden (izquierda, raíz, derecha) | 10, 20, 25, 30, 40, 50, 60, 70 |
| Postorden (izquierda, derecha, raíz) | 10, 25, 30, 20, 50, 70, 60, 40 |
| Por niveles (cola) | 40, 20, 60, 10, 30, 50, 70, 25 |

## Búsqueda e inserción

Para encontrar 25 sigo 40 → 20 → 30 → 25. Para insertar 55 sigo 40 → 60 → 50 y lo pongo a la derecha de 50.

```text
buscar(nodo, x):
    mientras nodo ≠ nulo:
        si nodo.dato = x: retornar verdadero
        si x < nodo.dato: nodo ← nodo.izquierdo
        si no: nodo ← nodo.derecho
    retornar falso
```

Buscar o insertar cuesta O(h), donde h es la altura. Si el árbol está balanceado, cuesta O(log n). Si queda como una cadena, puede costar O(n). Cualquier recorrido completo cuesta O(n). El inorden da los valores de menor a mayor.

**Pendiente:** contrastar con las instrucciones reales del profesor.
