# Actor Model
### Conceptos

El Actor Model es un modelo conceptual de la computación concurrente en este modelo un actor a diferencia de un hilo es una entidad primitiva, autónoma y encapsulada que consiste de un buzón (cola de mensajes) y un comportamiento, que se comunica con otras entidades autónomas mediante el envío de mensajes. Si lo vemos de otra manera la forma en que trabajan los actores es muy diferente a como trabajan otros modelos computacionales(thread model). Los actores van trabajando solo cuando le llega un mensaje (los cuales son trabajados en un orden FIFO) mientras que los hilos van trabajando según la tarea asignada para cada hilo. 

### Estados
Si nos percatamos los actores tienen estados como los hilos, la diferencia es que estos estados son diferentes mientras que los actores tienen tres: 
* Start (es el estado cuando se crea un actor)
* Go (cuando un actor está en ejecucion)  
* Stop (es el estado en el que se detiene el actor, hay que tomar en cuenta que no se reinicia)

### Caracteristicas
Aunque un actor se mantenga en estado privado al designar un comportamiento con el siguiente mensaje se puede decir al actor en qué estado estar al recibir el próximo mensaje (mutar el estado). Al recibir un mensaje puede realizar tres acciones fundamentales:
* Crear más actores
* Enviar mensajes a otros actores (a través de la cola de mensajes)
* designar el comportamiento con el siguiente mensaje.

Un actor en términos de recursos siempre va a ser mas liviano que un hilo.

