NodeJS sirve para poder ejecutar JavaScript fuera del cliente, más específicamente en el servidor.

Originalmente diseñado para ser un entorno en tiempo de ejecución altamente escalable, asíncrono y multiplataforma, basado en ENMAScript, obviamente, orientado a eventos y basado en el motor de ChromeV8

## Funcionamiento
NodeJS implementa los eventos con bucles de eventos y callbacks sobre una cola de eventos, los cuales se le asignará un thread para si ejecución, de ahí su alta escalabilidad.

El bucle de asignación de eventos es llamado al final de la ejecución de cada callback, finalizando cuando ya no existen eventos que ejecutarse.

## Ejemplos de uso por empresas.
[GoDaddy](https://venturebeat.com/2015/02/10/why-godaddys-nodejitsu-deal-is-great-for-node-js/), 
[Groupon](https://engineering.groupon.com/2013/misc/i-tier-dismantling-the-monoliths/), 
[IBM](www.ibm.com/bluemix), 
[LinkedIn](https://venturebeat.com/2012/05/02/linkedin-ipad-app-engineering/), 
[Microsoft](https://www.theguardian.com/technology/blog/2011/nov/09/programming-microsoft), 
[Netflix](techblog.netflix.com/2014/11/nodejs-in-flames.html), 
[PayPal](https://www.youtube.com/watch?v=tZWGb0HU2QM), 
[SAP](https://en.wikipedia.org/wiki/Node.js#cite_note-sapappbuilder-20), 
[Voxer](https://www.theregister.co.uk/2011/03/01/the_rise_and_rise_of_node_dot_js/), 
[Walmart](https://venturebeat.com/2012/01/24/why-walmart-is-using-node-js/), 
[Yahoo!](https://codebrahma.com/node-js-development-company//)

## ¿Porque usar nodeJS?
Node, como todo en la programación tiene una serie de ventajas y desventajas, veamos algunas de estas

### Ventajas
* **Es código abierto** se puede estudiar, modificar y redistribuir, si tienes un problema, siempre puedes mirar como esta echo.
* **Utiliza JavaScript** uno de los lenguajes más usados, a demas de que se puede usar tanto en frontend como en backend.
* **Su comunidad** tiene una comunidad bastante activa y grande, donde podrás preguntar dudas.
* **Asincronicidad de IO** las entradas y salidas son no se bloquean entre si gracias a su pila de eventos.

### Desventajas.
* **Utiliza JavaScript** bueno, cualquier persona que haya programado en distintos lenguajes, podrá decirte que hay lenguajes más rápidos que otros, Javascript no es de los más rápidos
* **No soporta threads** Si tu aplicación es muy grande, tienes que tener cuidado, aunque node si que soporta threads, javascript no, una vez que lances el evento, no podrás dividirlo en mas threads.
* **Cuidado con las bases de datos relacionales** mientras nodejs se maneja muy bien con las no relacionales, por ejemplo, mongoDB, con las bases de datos relacionales, no pasa lo mismo, hay veces que su comportamiento es algo impredecible

### referencias  
[nodeJS about](https://nodejs.org/en/about/)  
[nodeJS en wikipedia](https://en.wikipedia.org/wiki/Nodejs)  
[nodeJS github](https://github.com/nodejs)
------
[<- retroceder](https://github.com/riera90/hello-world-nodejs/wiki) - [seguir leyendo ->](https://github.com/riera90/hello-world-nodejs/wiki/Mentalidad-y-estructura-de-nodeJS)
