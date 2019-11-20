NodeJS implementa los llamados bucles de eventos, a cada evento se le asigna un callback, y cuando un evento se encola sobre una cola de eventos, node intentara llamar a la función asignada a ese tipo de evento.
Una vez seleccionado el callback, el thread del "scheduler, asigna dicha tarea a un thread thread de la llamada "thread pool" de ahí su alta escalabilidad.

El bucle de asignación de eventos es llamado al final de la ejecución de cada callback, finalizando cuando ya no existen eventos que ejecutarse.






Las aplicaciones de Node se ejecutan sobre un único thread, que asignara el evento a un thread de la llamada "thread pool" que este libre.

Node está compuesto por varios threads:
### scheduler thread
un thread solamente encargado de recoger el evento de la cola de eventos y saignarlo a un thread de la pool thread
### pool thread
Un numero de threads 

------
[<- retroceder](https://github.com/riera90/hello-world-nodejs/wiki/Mentalidad-y-estructura-de-nodeJS) - [seguir leyendo ->](https://github.com/riera90/hello-world-nodejs/wiki/%22hello,-world%22-en-nodeJS)