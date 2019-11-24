# Instalación

En la sección de descargas de la página de Node.js podremos encontrar instaladores para Windows y macOS, binarios para Windows, macOS y sitemas Linux, y descarga del código

Para instalar Node.js en tu máquina Linux, también puedes hacerlo a través del gestor de paquetes de tu distribución para gestionar sus actualizaciones desde el propio gestor de paquetes. Para distribuciones basadas en Debian como Ubuntu hay que ejecutar los siguientes comandos para instalar la versión más actual (v13.2.0).

```
curl -sL https://deb.nodesource.com/setup_13.x | sudo -E bash - sudo apt-get install -y nodejs
```

También puedes instalar Node.js en un contenedor de Docker. Esto puede resultar muy interesante para facilitar el despliegue, como veremos en el apartado [Instalación de un Servidor Web en Node.js]()

# Hello World

El "Hola Mundo" en Node.js tiene la siguiente forma:

```javascript
const http = require("http");

const hostname = "127.0.0.1";
const port = 3000;

const server = http.createServer((req, res) => {
  res.statusCode = 200;
  res.setHeader("Content-Type", "text/plain");
  res.end("Hello World\n");
});

server.listen(port, hostname, () => {
  console.log(`Server running at http://${hostname}:${port}/`);
});
```

Si pones el código de arriba en un fichero hello_world.js verás el "Hola Mundo" en funcionamiento tras ejecutar: `xdg-open http://localhost:3000 && node hello_world.js`

Puedes estudiarlo y probarlo en este mismo repositorio [aquí](https://github.com/riera90/hello-world-nodejs/tree/hello-world)

# Referencias

[Getting Started in Node](https://nodejs.org/en/docs/guides/getting-started-guide/)

---

[<- retroceder](https://github.com/riera90/hello-world-nodejs/wiki/La-pila-de-eventos) - [seguir leyendo ->](https://github.com/riera90/hello-world-nodejs/wiki/Instalaci%C3%B3n-de-un-Servidor-Web-de-Node.js)
