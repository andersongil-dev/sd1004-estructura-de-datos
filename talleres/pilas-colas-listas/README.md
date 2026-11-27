# Taller 2 — Pilas, colas y listas enlazadas

**Estudiante:** Anderson Gil · SD1004 · Institución Universitaria Pascual Bravo

## 1. Reconocer la estructura

| Situación | Elección y razón |
|---|---|
| Deshacer en un editor | Pila: retiro la acción más reciente con pop. |
| Turnos de atención | Cola: atiendo en orden de llegada. |
| Repetir canciones | Lista circular: la última enlaza con la primera. |
| Insertar registros al inicio y recorrer en un sentido | Lista simple: basta actualizar cabeza y siguiente. |
| Avanzar y retroceder en canciones | Lista doble: cada nodo conoce ambos vecinos. |

## 2. Pilas

### 2.1 Operaciones

Represento el tope a la derecha.

| Operación | Base → tope | Devuelve |
|---|---|---|
| inicio | [] | — |
| push(4) | [4] | — |
| push(9) | [4,9] | — |
| push(2) | [4,9,2] | — |
| pop() | [4,9] | 2 |
| push(7) | [4,9,7] | — |
| peek() | [4,9,7] | 7 |
| pop() | [4,9] | 7 |
| pop() | [4] | 9 |

El 4 queda como base y tope. Peek consulta sin retirar.

### 2.2 Casos límite

Antes de usar `pop` o `peek`, reviso si la pila está vacía. En ese caso puedo devolver nulo, si ese valor está reservado, o indicar un error.

```text
deshacer(pila):
    si pila.vacia(): retornar nulo
    retornar pila.pop()
```

### 2.3 Deshacer acciones

Con el tope a la derecha, la pila pasa de [escribir, borrar, pegar] a [escribir, borrar] y luego a [escribir]. Se deshace primero pegar y después borrar.

## 3. Colas

### 3.1 Fila de atención

El extremo izquierdo es el frente y el derecho es el final.

| Operación | Frente → final | Sale |
|---|---|---|
| inicio | [] | — |
| encolar Ana | [Ana] | — |
| encolar Luis | [Ana, Luis] | — |
| encolar Sol | [Ana, Luis, Sol] | — |
| desencolar | [Luis, Sol] | Ana |
| encolar Mia | [Luis, Sol, Mia] | — |
| desencolar | [Sol, Mia] | Luis |
| encolar Teo | [Sol, Mia, Teo] | — |

Quedan Sol, Mia y Teo, en ese orden.

### 3.2 Operaciones y casos límite

```text
atender(cola):
    si cola.vacia(): retornar nulo
    retornar cola.desencolar()
```

Si la cola está vacía, devuelvo nulo y dejo los enlaces como están. Al sacar al último, frente y final quedan en nulo. En el taller se entra por el final y se sale por el frente. Invertir ambos extremos también conserva el orden FIFO si se usan así siempre.

## 4. Listas enlazadas simples

### 4.1 Construcción

La cabeza apunta al primer nodo. Cada flecha lleva al siguiente y el último apunta a nulo.

```text
inicio:             cabeza → nulo
insertar 18 final:  cabeza → 18 → nulo
insertar 7 inicio:  cabeza → 7 → 18 → nulo
insertar 24 final:  cabeza → 7 → 18 → 24 → nulo
insertar 13 tras 7: cabeza → 7 → 13 → 18 → 24 → nulo
eliminar 18:        cabeza → 7 → 13 → 24 → nulo
```

Para insertar 13, primero conecto su siguiente con 18 y luego cambio 7.siguiente a 13. Para eliminar 18, cambio 13.siguiente a 24.

### 4.2 Pseudocódigo

```text
recorrer(cabeza):
    p ← cabeza
    mientras p ≠ nulo:
        imprimir p.dato
        p ← p.siguiente

buscar(cabeza, x):
    p ← cabeza
    mientras p ≠ nulo:
        si p.dato = x: retornar verdadero
        p ← p.siguiente
    retornar falso

insertarInicio(cabeza, x):
    nuevo ← crearNodo(x)
    nuevo.siguiente ← cabeza
    retornar nuevo
```

Guardo el resultado de `insertarInicio` en `cabeza`. Si la lista estaba vacía y uso un puntero al final, ese puntero también queda en el nuevo nodo.

### 4.3 Bordes

- Al insertar x en una lista vacía, queda cabeza → [x] → nulo.
- Si ya tenía [7] → [13], queda cabeza → [x] → [7] → [13].
- Al quitar el primero de [7] → [13] → [24], la cabeza pasa a 13 y queda [13] → [24]. Si quito el único nodo, cabeza y final quedan en nulo. Si la lista está vacía, la dejo igual.

## 5. Listas circulares

### 5.1 Turnos

Inicio: P1 → P2 → P3 → P1. Supongo que P1 y P3 continúan activos y que P2 acaba al recibir su segundo turno.

| Turno | Atendido | Siguiente |
|---:|---|---|
| 1 | P1 | P2 |
| 2 | P2 | P3 |
| 3 | P3 | P1 |
| 4 | P1 | P2 |
| 5 | P2 (termina) | P3 |
| 6 | P3 | P1 |
| 7 | P1 | P3 |

Después del turno 5 queda P1 → P3 → P1. Actualizo P1.siguiente = P3, conservando P3.siguiente = P1.

```text
si cabeza ≠ nulo:
    p ← cabeza
    repetir:
        imprimir p.dato
        p ← p.siguiente
    hasta p = cabeza
```

El recorrido termina cuando vuelvo al mismo nodo de inicio, incluso si hay datos repetidos.

### 5.2 Eliminaciones

- Vacía: cabeza y último siguen en nulo.
- Un nodo: A → A pasa a cabeza = último = nulo.
- Primero: A → B → C → A pasa a B → C → B; cabeza = B y C.siguiente = B.
- Último: A → B → C → A pasa a A → B → A; último = B y B.siguiente = A. En lista simple circular debo localizar el predecesor si no lo conozco.

## 6. Listas dobles

### 6.1 Recorrido

| anterior | dato | siguiente |
|---|---|---|
| nulo | Lunes | Martes |
| Lunes | Martes | Miércoles |
| Martes | Miércoles | Jueves |
| Miércoles | Jueves | nulo |

Cabeza = Lunes, último = Jueves. Hacia adelante: Lunes, Martes, Miércoles, Jueves. Hacia atrás: Jueves, Miércoles, Martes, Lunes.

### 6.2 Inserción y eliminación

```text
nulo ← Lunes ⇄ Martes ⇄ Miércoles ⇄ Jueves → nulo
nulo ← Domingo ⇄ Lunes ⇄ Martes ⇄ Miércoles ⇄ Jueves → nulo
nulo ← Domingo ⇄ Lunes ⇄ Martes ⇄ Miércoles ⇄ Jueves ⇄ Viernes → nulo
nulo ← Domingo ⇄ Lunes ⇄ Martes ⇄ Jueves ⇄ Viernes → nulo
```

- **Domingo al inicio.** Domingo queda como cabeza, con anterior en nulo y siguiente en Lunes. Lunes apunta hacia atrás a Domingo.
- **Viernes al final.** Jueves apunta a Viernes. Viernes queda como último, con anterior en Jueves y siguiente en nulo.
- **Quitar Miércoles.** Martes apunta hacia adelante a Jueves y Jueves hacia atrás a Martes. Luego desconecto Miércoles.

### 6.3 Comparación

Al quitar Miércoles, puedo volver de Jueves a Martes en un paso. Para eso guardo un enlace más por nodo y actualizo ambos sentidos cuando la lista cambia.

## 7. Análisis y elección

Supongo costo constante de acceso a una referencia y analizo peor caso.

| Representación | Operación | Costo | Motivo |
|---|---|---|---|
| Pila con tope | insertar | O(1) | enlazar nuevo y cambiar tope |
| Pila con tope | retirar | O(1) | avanzar tope |
| Cola con frente y final | encolar | O(1) | conectar con final |
| Cola con frente y final | desencolar | O(1) | avanzar frente |
| Lista simple sin último | insertar al comienzo | O(1) | cambiar cabeza |
| Lista simple sin último | insertar al final | O(n) | localizar el extremo |
| Lista doble con nodo conocido | desconectar | O(1) | actualizar sus vecinos y extremos cuando corresponda |

Si una cola solo conoce el frente, encolar al final requiere encontrar el último nodo (O(n)). Una lista circular permite repetir un recorrido sin volver a buscar el inicio. La lista doble añade anterior, que facilita retroceder y desconectar un nodo conocido sin recorrer desde cabeza.

## 8. Reflexión

Para deshacer usaría una pila porque sale primero la última acción (LIFO). Para los turnos usaría una cola porque sale primero quien llegó antes (FIFO). En una lista simple es fácil insertar al inicio, pero llegar al final puede requerir un recorrido. Una circular sirve para repetir turnos y una doble para avanzar y retroceder.

**Referencia:** enunciado SD1004, taller de pilas, colas y listas enlazadas, disponible en [repositorio de referencia](https://github.com/jeantaborda298/sd1004-estructuras/tree/main/Taller%202).
