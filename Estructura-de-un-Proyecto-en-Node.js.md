Node.js sigue el patrón MVC (Modelo Vista Controlador), el cual consta de tres partes, como su propio nombre indica

#### Modelo

El modelo define cómo son los datos que va a tratar nuestra aplicación, normalmente expresados en forma de clases.

Estos modelos se corresponden con las entidades que entran en juego en nuestro software y cuyos datos deben ser almacenados de alguna forma.

#### Vista

Encargada de definir cómo se va a mostrar la información de nuestra aplicación. Normalmente frente a un usuario, pero no obligatoriamente.

#### Controlador

Encargado de controlar las peticiones al sistema y de validarlas y procesarlas si fuera necesario. Hace de intermediario entre las vista y los modelos.

# Estructura de un proyecto

En Node, lo recomendado es que los archivos se dispongan de la siguiente manera:

- config
  - config.js (congiguración)
- test
  - setup.spec.js
- product
  - index.js (sin código, solo para exportar)
  - product.js (modelo)
  - product-controller.js (controlador)
  - product.spec.js (test)
  - product.hbs (vista)
- user
  - index.js (sin código)
  - user.js (modelo)
  - user-controller.js
  - user.spec.js
  - user.hbs

Esta manera de organizar un proyecto nos permite poder enlazar ficheros de forma sencilla.

Destacar que los ficheros con extensión `.hbs` utilizan el motor de plantillas [Handlebars](https://handlebarsjs.com/guide/)

---

[<- retroceder](https://github.com/riera90/hello-world-nodejs/wiki/Instalaci%C3%B3n-de-un-Servidor-Web-de-Node.js) - [seguir leyendo ->](https://github.com/riera90/hello-world-nodejs/wiki/Introduciendo-NestJS)
