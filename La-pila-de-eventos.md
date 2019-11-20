No tenderemos que aplicar la siguiente parte, ya que esto es como funciona node por dentro, pero es una de las grandes funcionalidades de node respecto a otros entornos.

# El evento
Un evento es el resultado de una petición al sistema, ésta puede ser, por ejemplo un GET del navegador, o una querry del cliente.  
Los eventos están clasificados por tipos, y cada tipo tiene asignado un callback al que se le llamara cuando el evento sea tratado.

# La cola de eventos
Cómo su nombre indica, es un espacio de memoria donde se van encolando los distintos eventos que van llegando al sistema, para su posterior tratamiento.  
Este buffer es necesario ya que no podemos asegurar que el sistema tendrá la capacidad de atender a todas las peticiones que reciba.

# Los threads
Node está compuesto por varios threads:
## scheduler thread
un thread solamente encargado de recoger el evento de la cola de eventos y saignarlo a un thread de la pool thread
## pool thread
Un numero de threads, fijado en la configuración del sistema, a los que se le van asignando los distintos eventos de la cola de eventos, dichos eventos ejecutaran el código dictado por la función callbak.

# Bucle de eventos  
Cuando el bucle es iniciado al inicio del programa, este intentara ver si existen eventos encolados en la cola de eventos del sistema, si existen, se intentara identificar el tipo del evento para relaccionarlo con un callback, si este tipo de evento esta registrado y tiene asociado una función de callback, se le intentará asignarle un thread disponible de la thread pool.  

El bucle de asignación de eventos es llamado al final de la ejecución de cada callback, cuando un thread de la thread pool ha finalizado su tarea y se desea asignarle una nueva.

Este finalizando cuando ya no existen eventos que ejecutarse y se deje de llamar al scheduler.

# Referencias   
[nodeJS github](https://github.com/nodejs)  
[node single threaded](https://medium.com/better-programming/is-node-js-really-single-threaded-7ea59bcc8d64)


------

[<- retroceder](https://github.com/riera90/hello-world-nodejs/wiki/Mentalidad-y-estructura-de-nodeJS) - [seguir leyendo ->](https://github.com/riera90/hello-world-nodejs/wiki/%22hello,-world%22-en-nodeJS)