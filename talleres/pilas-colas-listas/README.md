# Taller 2 — Pilas, colas y listas enlazadas

**Estudiante:** Anderson Gil · SD1004 · Institución Universitaria Pascual Bravo

> Desarrollo asistido por ChatGPT, para revisión personal antes de entregar. Se sigue el enunciado del taller disponible en el repositorio de referencia, con explicaciones independientes.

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

Pop y peek sobre una pila vacía deben comprobar que exista un elemento; pueden retornar nulo si este no es un dato válido, o reportar un error controlado.

```text
deshacer(pila):
    si pila.vacia(): retornar nulo
    retornar pila.pop()
```

### 2.3 Deshacer acciones

Base → tope: [escribir, borrar, pegar] → [escribir, borrar] → [escribir]. Primero se deshace pegar porque fue la última acción; después borrar.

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

Si está vacía, no cambio los enlaces. Si queda vacía tras retirar, tanto frente como final deben quedar en nulo. Insertar por el frente y retirar por el final puede seguir siendo FIFO si se invierte toda la orientación; no coincide con las definiciones de frente y final dadas en el taller.

## 4. Listas enlazadas simples

### 4.1 Construcción

Cada flecha representa siguiente; el primer valor es cabeza y el último valor es el extremo final.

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

El llamador actualiza cabeza con el resultado de insertarInicio. Si se mantiene un puntero final, también debe asignarse al nuevo nodo cuando antes estaba vacía.

### 4.3 Bordes

Insertar en vacío: cabeza → nulo pasa a cabeza → [x] → nulo. Insertar en lista existente: cabeza → [7] → [13] pasa a cabeza → [x] → [7] → [13]. Al quitar el primero, cabeza toma su siguiente; por ejemplo [7] → [13] → [24] pasa a [13] → [24]. Si solo había un nodo, cabeza y final quedan en nulo; si no había ninguno, no retiro nada.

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

Comparo identidad de los nodos, no sus valores.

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

Al insertar Domingo, cambio Lunes.anterior = Domingo, Domingo.siguiente = Lunes y cabeza = Domingo; Domingo.anterior = nulo. Para Viernes, Jueves.siguiente = Viernes, Viernes.anterior = Jueves, Viernes.siguiente = nulo y último = Viernes. Al retirar Miércoles, Martes.siguiente = Jueves y Jueves.anterior = Martes; desconecto las referencias del nodo retirado.

### 6.3 Comparación

La lista doble permite pasar de Jueves a Martes directamente después de retirar Miércoles, sin recorrer desde la cabeza. A cambio necesita un enlace adicional por nodo y más actualizaciones al modificarla.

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

La forma de enlazar los nodos determina cómo puedo acceder a ellos. En una pila trabajo desde el tope y respeto LIFO. En una cola utilizo ambos extremos para mantener FIFO. En una lista simple, insertar en la cabeza resulta barato, pero buscar el último puede requerir recorrerla. En la circular, el último enlace permite continuar desde el comienzo. En la doble, los dos enlaces facilitan avanzar y retroceder. Por eso conviene elegir la estructura pensando primero en las operaciones que necesito.

**Referencia:** enunciado SD1004, taller de pilas, colas y listas enlazadas, disponible en [repositorio de referencia](https://github.com/jeantaborda298/sd1004-estructuras/tree/main/Taller%202).
