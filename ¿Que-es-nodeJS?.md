NodeJS sirve para poder ejecutar JavaScript fuera del cliente, más específicamente en el servidor.

Originalmente diseñado para ser un entorno en tiempo de ejecución altamente escalable, asíncrono y multiplataforma, basado en ENMAScript, obviamente, orientado a eventos y basado en el motor de ChromeV8

## Funcionamiento
NodeJS implementa los eventos con bucles de eventos y callbacks sobre una cola de eventos, los cuales se le asignará un thread para si ejecución, de ahí su alta escalabilidad.

El bucle de asignación de eventos es llamado al final de la ejecución de cada callback, finalizando cuando ya no existen eventos que ejecutarse.