# Thread Model
### Concepto
El Thread Model es un modelo de la programación concurrente que usa hilos. Un hilo se refiere a un proceso que lleva consigo muchos subprocesos de manera que en un programa se pueda hacer algunas tareas o procesos de manera simultánea, concurrente o paralela.

### Estados
Un hilo como antes fue mencionado puede tener muchos estados los cuales son:
* New (cuando se crea un hilo)
* Runnable (cuando se pone en ejecución al hilo mediante el método start())
* Time_waiting (es un estado de espera que se consigue llamando al método sleep())
* Terminated (Despues de terminar la ejecución)

### Caracteristicas
JVM siempre crea un hilo denominado “thread main” que en el caso de no haber más hilos corre todo el programa en ese hilo.. Al momento de crear hilos si bien nos puede ayudar bastante con el rendimiento de los programas crearlos en exceso no facilitara el trabajo ya que hay un momento en el que crear hilos no mejorara el rendimiento debido a que son muy pesados en cambio los actores son muchos mas livianos y se pueden crear muchos mas.
