# Mentalidad y arquitectura de desarrollo
NodeJS sigue el patrón MVC (Modelo Vista Controlador), el cual consta de tres partes, como su propio nombre indica

#### Modelo
El modelo define cómo son los datos que va a tratar nuestra aplicación, normalmente expresados en forma de clases.  
Son las llamadas entidades que entran en juego en nuestro software.
#### Vista
Encargado de definir cómo se van a ver dichas entidades en nuestra aplicación, normalmente frente a un usuario, pero no obligatoriamente.
#### Controlador
Encargado de controlar las peticiones al sistema y de validarlas y procesarlas si fuera necesario, aquí se debe implementara toda la lógica de negocio que fuera necesaria.


# Estructura de un proyecto
En node, lo recomendado es que los archivos de disponen de la siguiente manera.
* config
  * config.js (congiguración)
* test
  * setup.spec.js
* product
  * index.js (sin código, solo para exportar)
  * Product.js (modelo)
  * productController.js (controlador)
  * product.spec.js (test)
  * product.hbs (vista)
* user
  * index.js (sin código)
  * User.js (modelo)
  * user.spec.js
  * user.hbs

Esta manera de organizar un proyecto nos permite poder enlazar los diferentes ficheros más fácilmente, y es ampliamente usada por muchos frameworks por ejemplo, Django.

------
[<- retroceder](https://github.com/riera90/hello-world-nodejs/wiki/%C2%BFQue-es-nodeJS%3F/_edit) - [seguir leyendo ->](https://github.com/riera90/hello-world-nodejs/wiki/La-pila-de-eventos)