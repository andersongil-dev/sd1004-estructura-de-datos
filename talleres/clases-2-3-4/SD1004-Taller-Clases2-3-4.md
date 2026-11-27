# Taller 1 — Complejidad algorítmica y arreglos

**Estudiante:** Anderson Gil · SD1004 · Institución Universitaria Pascual Bravo

## Parte 1 — Big O

### 1.1 Clasificar complejidades

| Situación | Big O | Justificación |
|---|---|---|
| Diccionario abierto por la mitad | O(log n) | Se reduce la búsqueda a la mitad cada vez. |
| Buscar un carné uno por uno | O(n) | En el peor caso reviso todos los carnés. |
| Sacar la primera carta | O(1) | Accedo directamente a una carta. |
| Comparar todos los pares de estudiantes | O(n²) | Se realizan n(n−1)/2 comparaciones. |
| Consultar la hora | O(1) | Es una operación independiente del tamaño de los datos. |

### 1.2 De la vida real al análisis
Para guardar la ropa, doblo cada prenda y la pongo en su cajón. Si cada prenda toma más o menos el mismo tiempo, con el doble de ropa tardo el doble. Pasar de 20 a 200 prendas toma unas 10 veces más. El costo es O(n).

### 1.3 ¿Cuál escala mejor?

Elegiría la forma B, O(n log n), porque la cantidad de datos puede crecer. Con 5 datos, la forma A, O(n²), podría ganar si cada operación es más rápida. Con 1.000 datos, n² vale 1.000.000 y n log₂ n ronda los 10.000. Con un millón de datos, la diferencia crece aún más.

### 1.4 Verdadero o falso

a. **Falso.** Una operación O(1) costosa puede tardar más que recorrer 3 elementos. Su ventaja es que el costo se mantiene al crecer la entrada.

b. **Verdadero.** Cambiar de computador puede cambiar los segundos que tarda el algoritmo. Si recorre una vez los mismos n datos, sigue siendo O(n).

c. **Falso.** El acceso por índice cuesta O(1). Con la base, el índice y el tamaño de cada casilla calculo la dirección de `arreglo[5]` igual de rápido que la de `arreglo[0]`.

## Parte 2 — Arreglos 1D

### 2.1 Diseña el arreglo

| Índice | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| Nota | 3.5 | 4.2 | 2.8 | 5.0 | 3.9 | 4.5 |

La tercera nota es 2.8 y está en el índice 2 porque cuento desde 0. La última es `notas[5]`, o `notas[longitud(notas) - 1]` para cualquier arreglo con datos.

### 2.2 Direcciones de memoria

Las notas están seguidas en memoria. La base es 0x2000 y cada nota ocupa 4 bytes.

| Nota | Cálculo | Dirección |
|---|---|---|
| `notas[0]` | 0x2000 + 0 × 4 | 0x2000 |
| `notas[3]` | 0x2000 + 3 × 4 | 0x200C |
| `notas[5]` | 0x2000 + 5 × 4 | 0x2014 |

Para cualquier índice hago una multiplicación y una suma. Por eso consultar `notas[3]` cuesta lo mismo que consultar `notas[0]`, O(1).

### 2.3 Búsqueda lineal vs. binaria

Busco 31 en `[15, 18, 20, 23, 27, 31, 35, 40]`.

- **Lineal.** Reviso 15 → 18 → 20 → 23 → 27 → 31. Lo encuentro en el índice 5 tras 6 comparaciones.
- **Binaria.** Entre los índices 0 y 7 reviso el 3, que contiene 23. Como 31 es mayor, sigo entre 4 y 7. El centro es el índice 5 y ahí está 31. Hice 2 comparaciones.

El orden permite descartar una mitad con cada comparación. Si los valores estuvieran mezclados, podría descartar el 31 por error. Con un millón de datos ordenados usaría la binaria, O(log n). En el peor caso son unas 20 comparaciones, frente a un millón con la lineal, O(n).

### 2.4 Insertar un elemento

- **Al final con espacio.** Escribo en la primera casilla libre y actualizo el contador. Cuesta O(1).
- **Al final sin espacio.** Creo un arreglo más grande, copio los 5 datos y agrego el nuevo. Copiar n datos cuesta O(n).
- **Insertar 21 en orden.** Va entre 20 y 23, en el índice 3. Si falta espacio, primero amplío el arreglo. Muevo 27 y luego 23 una casilla a la derecha para evitar sobrescribirlos. Queda `[15, 18, 20, 21, 23, 27]`.

Leer por índice cuesta O(1). Insertar o borrar en medio puede costar O(n) porque hay que mover los datos que siguen.

## Parte 3 — Arreglos 2D

### 3.1 Diseña la matriz

```text
            columna 0  1  2  3
fila 0              [1, 0, 1, 0]
fila 1              [0, 1, 0, 1]
fila 2              [1, 1, 0, 0]
```

Cada casilla tiene índices [fila][columna]. Para consultar la fila 2 y columna 3 uso salon[2][3], cuyo valor es 0 (libre). Hay 3 × 4 = 12 casillas, en general f × c.

### 3.2 Memoria row-major

La matriz se almacena por filas consecutivas, con base 0x1000 y 4 bytes por dato.

| Índice | Valor | Dirección |
|---|---:|---|
| [0][0] | 1 | 0x1000 |
| [0][1] | 0 | 0x1004 |
| [0][2] | 1 | 0x1008 |
| [0][3] | 0 | 0x100C |
| [1][0] | 0 | 0x1010 |
| [1][1] | 1 | 0x1014 |
| [1][2] | 0 | 0x1018 |
| [1][3] | 1 | 0x101C |
| [2][0] | 1 | 0x1020 |
| [2][1] | 1 | 0x1024 |
| [2][2] | 0 | 0x1028 |
| [2][3] | 0 | 0x102C |

Dirección = base + ((fila × columnas + columna) × tamaño).
- [1][2]: 0x1000 + ((1 × 4 + 2) × 4) = 0x1000 + 24 = **0x1018**.
- [0][0]: 0x1000 + 0 = **0x1000**.
- [2][3]: 0x1000 + ((2 × 4 + 3) × 4) = 0x1000 + 44 = **0x102C**.

### 3.3 Ciclos anidados

```text
ocupados ← 0
para fila desde 0 hasta f - 1:
    para columna desde 0 hasta c - 1:
        si salon[fila][columna] = 1:
            ocupados ← ocupados + 1
mostrar ocupados
```

El ejemplo tiene 6 puestos ocupados. Se visitan f × c casillas, por lo tanto el tiempo es O(f × c) y el espacio adicional O(1). Duplicar las dos dimensiones multiplica por cuatro el trabajo.

### 3.4 Conectando todo

Uso un arreglo 1D para una secuencia de notas y uno 2D para ubicar puestos por fila y columna. Con el índice llego directo al dato. Para buscar una nota en un arreglo ordenado puedo usar búsqueda binaria. Para contar los puestos ocupados reviso toda la matriz. Big O me ayuda a comparar cuánto crece el trabajo en cada caso.

Referencia: enunciado del taller SD1004 clases 2–4, consultado en el repositorio de referencia del curso.
