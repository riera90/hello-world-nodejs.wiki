En este ejemplo se utilizará como código de aplicación el código de la rama `introducing-nestjs` de este repositorio. [Enlace](https://github.com/riera90/hello-world-nodejs/tree/introducing-nestjs/nestjs-project)

# Docker

Para el despliegue de nuestra aplicación, ya sea en producción o en desarrollo, usaremos docker, ya que nos permite trabajar sobre el mismo entorno de ejecución en todas las maquinas de desarrollo, y en todos nuestros servidores, también facilita el despliege del mismo y la tolerancia a fallos, puesto que nos permite que la aplicación se auto reinicie cuando cualquier fallo ocurra.

# Ficheros
Para poder desplegar con docker, necesitaremos tan solo dos ficheros.
```Dockerfile
# Dockerfile
FROM node:12.13.1
WORKDIR /usr/app
COPY package.json .
RUN npm install
COPY . .
```

``` yaml
# docker-compose.yaml
version: '2'
services:
  web:
    build: .
    command: npm run start
    volumes:
      - .:/usr/app/
      - /usr/app/node_modules
    ports:
      - "3000:3000"
    depends_on:
      - postgres
    environment:
      DATABASE_URL: postgres://username@postgres/userpassword

  postgres:
    image: postgres:9.6.2-alpine
    environment:
      POSTGRES_USER: username
      POSTGRES_DB: userpassword
```
A demás, puedes olvidarte de levantar la base de datos, tanto en cliente como en servidor, ya que también está dockerizada. Hay que tener en cuenta que la aplicación de Nest utilizada no tiene integrada una base de datos, de manera que esta funcionalidad sería aprovechable en un futuro.

Entonces la estructura del proyecto quedaría de la siguiente forma:
```
.
├── dist ...
├── docker-compose.yaml
├── Dockerfile
├── nest-cli.json
├── node_modules
├── npm-debug.log
├── package.json
├── README.md
├── src
│   ├── app.controller.spec.ts
│   ├── app.controller.ts
│   ├── app.module.ts
│   ├── app.service.ts
│   ├── main.ts
│   └── todos
│       ├── dto
│       │   └── create-todo.dto.ts
│       ├── interfaces
│       │   └── todo.interface.ts
│       ├── mocks
│       │   └── todos.mock.ts
│       ├── todos.controller.spec.ts
│       ├── todos.controller.ts
│       ├── todos.module.ts
│       ├── todos.service.spec.ts
│       └── todos.service.ts
├── test
│   ├── app.e2e-spec.ts
│   └── jest-e2e.json
├── tsconfig.build.json
├── tsconfig.json
├── tslint.json
└── yarn.lock
```

# Iniciando el contenedor
Para iniciar el contenedor de docker, solo tendremos que ejecutar el siguiente comando
```
$ docker-compose up
```
A continuación, se descargará la imagen base de nodejs oficial, sobre la que montaremos, configuraremos y ejecutaremos nuestra aplicación.


Una vez finalizado este proceso, tendremos nuestra aplicación disponible.
 
# Referencias
[Imagen de Docker Oficial de Node](https://hub.docker.com/_/node/)

---

[<- retroceder](https://github.com/riera90/hello-world-nodejs/wiki/Introduciendo-NestJS)