NestJS es un framework progresivo de backend hecho en TypeScript. Está inspirado en [Angular](https://angular.io/) y fue creado con el objetivo, de dar soluciones a los problemas de arquitectura, que no resolvían de forma eficiente, las herramientas y librerías existentes para JavaScript en el lado del servidor.

## Arquitecturas en NestJS

NestJS pretende que se cuide mucho la arquitectura del software de los projectos en los que se utilice. La programación web en el lado del cliente ha cambiado mucho en los últimos años. Esto es debido a la aparición de librerías y frameworks como React, Angular o Vue.

Las aplicaciones web tradicionales, en las que el servidor envía al cliente el HTML a renderizar con el CSS y el JavaScript necesario, han pasado a convertirse en dos aplicaciones independientes. Una para el frontend y otra para el backend. Estas dos aplicaciones se comunican, en la mayoría de los casos, a través de una API REST.

Con Nest puedes crear aplicaciones MVC utilizando un lenguaje de plantillas. Puedes encontrar más información [aquí](https://docs.nestjs.com/techniques/mvc). Sin embargo, en este tutorial vamos a utilizar la arquitectura por defecto de Nest en la que lo más natural, es crear una API REST para consumirla posteriormente con una aplicación frontend.

## Creando un Proyecto

Para crear un proyecto en NestJS haremos uso de la herramienta [CLI]() que han desarrollado los creadores del framework. Para instalarla haremos uso del gestor de paquetes de Node [yarn](https://yarnpkg.com/en/docs/install#debian-stable). Aunque si prefieres usar [npm](https://www.npmjs.com/) puedes utilizar [esta tabla de equivalencia](https://yarnpkg.com/lang/en/docs/migrating-from-npm/#toc-cli-commands-comparison) entre los comandos de uno y otro gestor de paquetes.

Para ejecutar los binarios de los paquetes globales instalados con yarn tendrás que añadir la ruta `$HOME/.yarn/bin` en la variable `$PATH` de tu sesión. Bien ejecutando `export $PATH=$PATH:$HOME/.yarn/bin` o añadiendo la ruta especificada a la variable `$PATH` en tu fichero `~/.bashrc` o `~/.zshrc`

```
yarn global add @nestjs/cli
nest new <project-name>
```

El proyecto por defecto se crea en TypeScript. A nuestro juicio es mucho mejor programar en TypeScript que en JavaScript, ya que el tipado que nos ofrece, puede ahorrarnos errores gracias al linter del IDE que usemos.

Puedes ver el resultado en nuestro repositorio [aquí](https://github.com/riera90/hello-world-nodejs/tree/nestjs-new-project-scaffolding/nestjs-project)

> IMPORTANTE: Si quieres probar la aplicación, además de clonar con `git clone git@github.com:riera90/hello-world-nodejs.git` si usas **SSH** o con `git clone https://github.com/riera90/hello-world-nodejs.git`, tendrás que ejecutar `yarn install` o `npm install` con node instalado en tu máquina para desplegar la aplicación.

Para cambiar al estado del repositorio en el que se creó el proyecto con `nest new`, ejecuta `git checkout nestjs-new-project-scaffolding`

Para arrancar la aplicación debes ejecutar `yarn run start` y visualizarla en http://localhost:3000/

## Bloques de Construcción

En la arquitectura que utiliza Nest por defecto, hay tres bloques de construcción principales. Se explicarán comparandolos con los bloques del patrón MVC con el que los programadores web suelen estar más familiarizados.

### Controladores

Los controladores de Nest tienen la misma funcionalidad que en cualquier implementación del patrón MVC. Cabe recordar que la lógica de negocio no debería albergarse en el controlador. Nest sabe que una clase es un controlador gracias al decorador `@Controller()`

### Servicios

Los servicios podrían compararse con los modelos del patrón MVC, son una clase plana en TypeScript con el decorador `@Injectable()`

### Módulos

Los módulos son una característica de Nest que facilita el desacoplamiento del código y la aplicación de los principios SOLID. En un módulo puedes relacionar un servicio con un controlador. Para incorporar el módulo a tu aplicación debes importarlo en el módulo de aplicación, que se ejecuta en el fichero `main.ts`.

## Creando un Módulo

En este ejemplo vamos a crear un módulo de tareas, un ejemplo clásico de los tutoriales, los más que conocidos "ToDos".

Para seguir la filosofía arquitéctonica de Nest crearemos un módulo en el que vincularemos un servicio con un controlador. Nest CLI nos facilita un poco el trabajo con los siguientes comandos.

```
nest generate module todos
nest generate service todos
nest generate controller todos
```

El resultado está disponible [aquí](https://github.com/riera90/hello-world-nodejs/tree/todos-module-files/nestjs-project). Podremos ver en el `src/todos/todos.module.ts` se encuentran el controlador y el servicio. Además, en el módulo aplicación, se ha importado el `TodosModule` automáticamente.

### Creando el servicio

```TypeScript
import { Injectable } from '@nestjs/common';
import { Todo } from './interfaces/todo.interface';
import { TODOS } from './mocks/todos.mock';

@Injectable()
export class TodosService {
  private readonly todos: Todo[] = TODOS;

  create(todo: Todo) {
    this.todos.push(todo);
  }

  findAll(): Todo[] {
    return this.todos;
  }
}
```

La API que vamos a crear va a tener dos métodos, un GET que devuelve todos los ToDos creados y un POST para crear un nuevo ToDo.

En la clase `TodosService` hemos creado los dos métodos correspondientes a estas funcionalidades, los cuales serán llamados en el controlador. Cabe destacar dos cosas:

- El uso de la interfaz Todo: El uso de interfaces en TypeScript no sólo sirve para indicar que métodos debe implementar una clase, también nos permite asegurar, en este caso, que un ToDo debe almacenar los siguientes datos con los siguientes tipos:

```TypeScript
export interface Todo {
  name: string;
  description: string;
  done: boolean;
}
```

- La asignación de la constante `TODOS` al miembro de la clase. Esto se hace, para tener algún dato que visualizar, porque dado que no tenemos base de datos, la primera petición no devolvería nada.

```TypeScript
import { Todo } from "../interfaces/todo.interface";

const todo: Todo = {
    name: 'ToDo 1',
    description: 'Todo 1 Description',
    done: false
}

export const TODOS: Todo[] = [todo]
```

### Creando el controlador

```TypeScript
import { Controller, Post, Body, Get } from '@nestjs/common';
import { TodosService } from './todos.service';
import { CreateTodoDto } from './dto/create-todo.dto';
import { Todo } from './interfaces/todo.interface';

@Controller('todos')
export class TodosController {
  constructor(private readonly todosService: TodosService) {}

  @Post()
  async create(@Body() createTodoDto: CreateTodoDto) {
    this.todosService.create(createTodoDto);
  }

  @Get()
  async findAll(): Promise<Todo[]> {
    return this.todosService.findAll();
  }
}
```

A través del decorador `@Controller('todos')` le indicamos a Nest la ruta de acceso a este módulo. Podemos ver que los métodos de nuestra API también se especifican a través de decoradores.

Cabe destacar que en el método create, donde llamamos al método create de nuestro servicio, le pasamos un parámetro (indicado con `@Body()`) que es una instancia de `CreateTodoDto`. Esto es porque Nest utiliza el patrón de diseño DTO para asegurar el contenido del objeto creado. En el servicio no utilizamos el DTO ya que no hay que instanciar un objeto, y usar una interfaz es más ligero.

```TypeScript
import { Todo } from '../interfaces/todo.interface';

export class CreateTodoDto implements Todo {
  readonly name;
  readonly description;
  readonly done;
}
```

El DTO implementa la interfaz. De esta manera aseguramos que el objeto creado tiene los mismos datos que los del servicio.

El resultado está disponible [aquí](https://github.com/riera90/hello-world-nodejs/tree/todos-api-created/nestjs-project). Ejecutando `yarn run start` y entrando a http://localhost:3000/todos veremos que se nos devuelve el siguiente JSON:

```JSON
[{
    "name": "ToDo 1",
    "description": "Todo 1 Description",
    "done": false
}]
```

## Añadiendo el Swagger a nuestra API

Para ver el funcionamiento de nuestra API sin necesidad de desarrollar una aplicación frontend, existen los Swaggers. Consisten en una aplicación con interfaz gráfica que detectan los métodos HTTP creados por el controlador y nos permiten ejecutarlos y ver su resultado de forma sencilla.

Para utilizarlo hay que seguir los siguientes pasos:

- Instalación

```
yarn add @nestjs/swagger swagger-ui-express
```

- Configuración en `main.ts`

```TypeScript
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';
import { SwaggerModule, DocumentBuilder } from '@nestjs/swagger';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  const options = new DocumentBuilder ()
    .setTitle('ToDos example')
    .setDescription('The ToDos API description')
    .setVersion('1.0')
    .addTag('todos')
    .build();
  const document = SwaggerModule.createDocument(app, options);
  SwaggerModule .setup('api', app, document);

  await app.listen(3000);
}
bootstrap();
```

- Modificar el DTO para hacer sus propiedades accesibles por el Swagger

```TypeScript
import { ApiModelProperty } from '@nestjs/swagger';
import { Todo } from '../interfaces/todo.interface';

export class CreateTodoDto implements Todo {
  @ApiModelProperty()
  readonly name;

  @ApiModelProperty()
  readonly description;

  @ApiModelProperty()
  readonly done;
}
```

El resultado está disponible [aquí](https://github.com/riera90/hello-world-nodejs/tree/todos-api-swagger/nestjs-project). Ejecutando `yarn run start` y entrando a http://localhost:3000/api podremos acceder al swagger.

## Conclusión

NestJS es un framework un poco difícil de utilizar, ya que no te da tantas cosas hechas como otros (p. ej: Django). Pero a su vez, esto lo hace mucho más flexible y nos permite utilizar diferentes arquitecturas. Claro que hay conocer bien estas arquitecturas para utilizarlas correctamente. Un ejemplo de esto, es que soporta de forma nativa la [arquitectura de microservicios](https://docs.nestjs.com/microservices/basics)

Está muy enfocado en obtener un software de calidad. A lo largo de toda la documentación nombra y explica numerosos patrones de diseño que nos pueden ayudar a mejorar esa calidad en el código. También podemos ver como tiene herramientas para facilitar el [CRUD](https://docs.nestjs.com/recipes/crud) e incluso implementar [CQRS](https://docs.nestjs.com/recipes/cqrs)

# Referencias

[NestJS Introduction](https://docs.nestjs.com/)  
[NestJS Controllers](https://docs.nestjs.com/controllers)  
[NestJS Providers](https://docs.nestjs.com/providers)  
[NestJS Modules](https://docs.nestjs.com/modules)  
[NestJS Swagger](https://docs.nestjs.com/recipes/swagger)  
[Getting Started with NestJS](https://scotch.io/tutorials/getting-started-with-nestjs)

---

[<- retroceder](https://github.com/riera90/hello-world-nodejs/wiki/Estructura-de-un-Proyecto-en-Node.js) - [seguir leyendo ->](https://github.com/riera90/hello-world-nodejs/wiki/Instalaci%C3%B3n-de-un-Servidor-Web-de-Node.js)

