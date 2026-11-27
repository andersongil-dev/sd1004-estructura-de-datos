# Reto mental — ¿Dónde están las estructuras?

**Estudiante:** Anderson Gil · SD1004 · Institución Universitaria Pascual Bravo

> Material preparado con asistencia de ChatGPT, para revisión personal antes de entrega.

Los siguientes ejemplos son hipótesis de diseño, no afirmaciones sobre la implementación interna de las empresas.

| Aplicación | Estructura propuesta | Razón |
|---|---|---|
| WhatsApp, mensajes pendientes de envío | Cola FIFO | Permite conservar el orden de llegada y procesar primero los mensajes que esperan desde antes. Una pila invertiría ese orden. En una aplicación real pueden existir reintentos y prioridades. |
| Spotify, cola de reproducción | Lista doblemente enlazada | Permite avanzar y retroceder entre canciones y modificar la secuencia actualizando enlaces. Un arreglo también sirve, pero insertar en medio puede exigir desplazamientos. |
| Aplicación de mapas, historial de pantallas | Pila | La pantalla más reciente se retira primero al pulsar atrás. Una cola devolvería la pantalla más antigua, lo que no representa ese comportamiento. |

La elección depende de las operaciones que se necesitan; una misma aplicación normalmente usa muchas estructuras.

> Confirmar que las tres aplicaciones corresponden a las que se usan habitualmente.
