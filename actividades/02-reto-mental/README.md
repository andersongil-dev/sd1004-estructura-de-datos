# Reto mental — ¿Dónde están las estructuras?

**Estudiante:** Anderson Gil · SD1004 · Institución Universitaria Pascual Bravo

Estas son tres formas posibles de organizar los datos en esas aplicaciones.

| Aplicación | Estructura propuesta | Razón |
|---|---|---|
| WhatsApp, mensajes pendientes de envío | Cola FIFO | Sale primero el mensaje que lleva más tiempo esperando. Una pila invertiría el orden. Los reintentos y las prioridades pueden cambiarlo. |
| Spotify, cola de reproducción | Lista doblemente enlazada | Puedo pasar a la canción anterior o siguiente e insertar otra cambiando enlaces. En un arreglo tendría que mover canciones para abrir espacio. |
| Aplicación de mapas, historial de pantallas | Pila | Al pulsar «atrás», saco la pantalla actual y vuelvo a la anterior. Una cola sacaría la más antigua. |

Una aplicación puede usar varias estructuras según lo que necesite hacer con los datos.
