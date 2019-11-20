El hello, world en node es bastante sencillo.

```javascript
const http = require('http');

const hostname = '127.0.0.1';
const port = 3000;

const server = http.createServer((req, res) => {
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/plain');
  res.end('Hello World\n');
});

server.listen(port, hostname, () => {
  console.log(`Server running at http://${hostname}:${port}/`);
});
```

```
$ xdg-open http://localhost:3000 && node hello_world.js
```

# Referencias
[getting started in node](https://nodejs.org/en/docs/guides/getting-started-guide/)  

------

[<- retroceder](https://github.com/riera90/hello-world-nodejs/wiki/La-pila-de-eventos) - seguir leyendo ->