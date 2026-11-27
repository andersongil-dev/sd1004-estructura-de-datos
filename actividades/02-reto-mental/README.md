# Reto mental — ¿Dónde están las estructuras?

**Estudiante:** Anderson Gil · SD1004 · Institución Universitaria Pascual Bravo

## 1. WhatsApp

**¿Qué estructura creo que usa WhatsApp para los mensajes pendientes?**  
Creo que podría usar una cola FIFO. Si envío dos mensajes sin conexión, espero que al recuperar la señal salga primero el que escribí antes.

**¿Por qué elegiría una cola?**  
Con una cola mantengo el orden de envío. Si usara una pila, saldría primero mi último mensaje. También tendría en cuenta que un reintento o una prioridad podrían cambiar ese orden.

## 2. Spotify

**¿Qué estructura creo que usa Spotify para la reproducción?**  
Creo que podría usar una lista doblemente enlazada. Así puedo pasar de la canción que escucho a la siguiente o volver a la anterior.

**¿Por qué elegiría esa lista?**  
Si quiero poner una canción justo después de la actual, puedo insertarla cambiando los enlaces entre canciones. Con un arreglo tendría que mover las que vienen después para abrir espacio.

## 3. Aplicación de mapas

**¿Qué estructura creo que usa una aplicación de mapas para el historial de pantallas?**  
Creo que podría usar una pila. Si abro el mapa, luego un lugar y después su ruta, al tocar «atrás» espero volver al lugar.

**¿Por qué elegiría una pila?**  
Con una pila quito primero la última pantalla que abrí. Si usara una cola, quitaría primero el mapa, que fue la pantalla más antigua.
