En esta sección se explica el funcionamiento interno de la pila de eventos de Node.js. Es gracias a ella que el tratamiento de eventos asíncronos resulta tan sencillo usando este entorno de ejecución para Javascript.

# El evento

Un evento es el resultado de una petición al sistema. Esta puede ser, por ejemplo, una petición HTTP GET del navegador, o una query del cliente.
Los eventos están clasificados por tipos y cada tipo tiene asignado un callback que será llamado cuando el evento sea tratado.

# La cola de eventos

Como su nombre indica, es un espacio de memoria donde se van encolando los distintos eventos que van llegando al sistema, para su posterior tratamiento.  
Este buffer es necesario ya que no podemos asegurar que el sistema tendrá la capacidad de atender a todas las peticiones que reciba.

# Los threads

Node.js está compuesto por varios threads:

## scheduler thread

Un thread solamente encargado de recoger el evento de la cola de eventos y asignarlo a un thread de la pool thread

## pool thread

Un número de threads, fijado en la configuración del sistema, a los que se le van asignando los distintos eventos de la cola de eventos. Dichos eventos ejecutarán el código dictado por la función callback.

# Bucle de eventos

Cuando el bucle es iniciado al inicio del programa, este intentará ver si existen eventos encolados en la cola de eventos del sistema. Si existen, se intentará identificar el tipo del evento, para relacionarlo con un callback. Si este tipo de evento está registrado y tiene asociado una función de callback, se le intentará asignarle un thread disponible de la thread pool.

El bucle de asignación de eventos es llamado al final de la ejecución de cada callback, cuando un thread de la thread pool ha finalizado su tarea y se desea asignarle una nueva.

Este finalizando cuando ya no existen eventos que ejecutarse y se deje de llamar al scheduler.

# Referencias

[Node.js GitHub](https://github.com/nodejs)  
[Node Single Threaded](https://medium.com/better-programming/is-node-js-really-single-threaded-7ea59bcc8d64)

---

[<- retroceder](https://github.com/riera90/hello-world-nodejs/wiki/%C2%BFQu%C3%A9-es-Node.js%3F) - [seguir leyendo ->](https://github.com/riera90/hello-world-nodejs/wiki/Instalaci%C3%B3n-y-%22Hello-World%22)
