![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRQ19Tqyqfx8CbdoAdpFPZBIGERGHTNjlZW2w&s)

# Contenido
- [Documentación técnica](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-1#documentaci%C3%B3n-t%C3%A9cnica)
  - [Introducción](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-1/_edit#introducci%C3%B3n)
  - [Back-end](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-1#back-end)
  - [Front-end](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-1/_edit#front-end)
  - [Mejoras implementadas](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-1/_edit#mejoras-implementadas)
- [Manual de usuario](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-1/_edit#manual-de-usuario)
  * [Puesta en marcha](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-1#puesta-en-marcha)
- [Licencia](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-1/_edit#licencia)
# Documentación técnica

## Introducción 
El objetivo de esta práctica fue desarrollar una aplicación web de una tienda básica, que integre dos partes:
  - Servidor: back-end.
  - Cliente: front-end.

Contiene una página principal con 8 productos diferentes. El puerto en el que escuchará el servidor será el 8001. Además, en caso de solicitarse algún recurso no disponible, se genera una página html de error.


## Back-end

- Importe de módulos empleados:

```javascript
//-- Importar módulos
const http = require('http');   //-- Módulo para crear servidores HTTP
const fs = require('fs');       //-- Módulo para leer los archivos
const path = require('path');   //-- Módulo para rutas de archivos
``` 
- Puerto a declarar, en el que escucha el servidor:

```javascript
//-- Puerto a utilizar 
const PORT = 8001;

``` 
- Función que lee los archivos y ejecuta un callback cuando finaliza la operación:

```javascript
//-- Función para leer archivos
function leerFichero(fichero, callback) {
    fs.readFile(fichero, (err, data) => {
        if (err) {
            console.error('No se puede leer el archivo:', fichero, err);
            callback(err, null);
        } else {
            console.log(`Lectura correcta de ${fichero}`);
            callback(null, data);
                }
    });
}
```

- Se define la constante servidor, que se encarga de gestionar las solicitudes. Dependiendo del recurso solicitado, se establece el Content-Type y se envía el recurso correspondiente, utilizando condicionales para realizar esta determinación:

```javascript
const server = http.createServer((req, res) => {
    console.log('Petición recibida:', req.url);

    let content_type;
    let recurso;

    //-- Se declara el Content-Type y recurso
    if (req.url.endsWith('.png')) {             //-- Acceso a archivos PNG
            content_type = 'image/png';
            recurso = path.join(__dirname, 'Images', path.basename(req.url));

    } else if (req.url.endsWith('.css')) {      //-- Acceso a los archivos CSS
        content_type = 'text/css';
        recurso = path.join(__dirname, 'Style', path.basename(req.url));

    } else if (req.url.endsWith('.html')) {     //-- Acceso a los archivos HTML
        content_type = 'text/html';
        recurso = path.join(__dirname, 'Pages', path.basename(req.url));

    } else if (req.url.endsWith('.js')) {       //-- Acceso a los archivos JS
        content_type = 'application/javascript';
        recurso = path.join(__dirname, 'JS', path.basename(req.url));

    } else if (req.url.endsWith('.jpeg') || req.url.endsWith('.jpg')) {     //-- Acceso a los archivos JPEG o JPG
        content_type = 'image/jpeg';
        recurso = path.join(__dirname, 'Images', path.basename(req.url));

    } else if (req.url == '/') {
        content_type = 'text.html';
        recurso = path.join(__dirname, 'Pages', 'tienda.html');

    } else {                                    //-- Acceso a cualquier otra ruta
        content_type = 'text.html';
        recurso = null;
    }

    if (recurso) {
        leerFichero(recurso, (err, data) => {
            if (err) {
                res.statusCode = 404;
                res.statusMessage = 'Not Found'
                res.setHeader('Content-Type', 'text/html');
                res.write(pagina_error);
                res.end();
            } else {
                res.statusCode = 200;
                res.statusMessage = "OK";
                res.setHeader('Content-Type', content_type);
                res.write(data);
                res.end();
            }
        });
    } else {
        res.statusCode = 404;
        res.statusMessage = "Not Found";
        res.setHeader('Content-Type', 'text/html');
        res.write(pagina_error);
        res.end();
    }
});
```
- El puerto se configura e inicia de la siguiente manera:
```javascript
server.listen(PORT, () => {
    console.log('Escuchando en el puerto: ' + PORT);
});
``` 

## Front-end
  - En el archivo _tienda.html_ se encuentra la página principal de la tienda.
  - Pulsando en el botón de _Comprar_ de cada producto, se te redigirá a la página individual de cada uno por independiente.

## Mejoras implementadas
  - Se han añadido un total de 8 productos.
  - Es posible volver a la página principal de la tienda desde la página de error.
  - En la página principal de la tienda, al pasar el cursor por encima de cada producto y de cada botón de comprar, estos tienen una pequeña animación en el que se elevan. Además, en los botones de comprar se produce un ligero sombreado.
  - En la página de cada producto, se ha redactado un breve descripción personalizada de cada uno.
  - Dentro de cada producto se ha habilitado un desplegable en el que el cliente puede elegir entre 4 estilos diferentes, el color que más le guste dependiendo de sus intereses.
  - Para una mejor organización de todos los archivos que se emplean, estos se han clasificado en diferentes carpetas:
    - _Images_ para las imágenes.
    - _Pages_ para las distintas páginas html.
    - _Style_ para las páginas que dan estilo css.

# Manual de usuario

## Puesta en marcha
1. Descargar P1 de mi [repositorio](https://github.com/sergilp/LTAW-Practicas).
2. Asegurarse de tener instalado en su dispositivo tanto [Virtual Studio Code](https://code.visualstudio.com/), como [Node.js](https://nodejs.org/en).
3. Una vez todo en orden, debe abrir la capeta descargada en Virtual Studio Code. Una vez dentro abrir una terminal:
> ![](https://github.com/sergilp/LTAW-Practicas/blob/main/P1/wiki/Terminal.png)
4. Una vez abierta ingresamos el siguiente comando:
> ![](https://github.com/sergilp/LTAW-Practicas/blob/main/P1/wiki/Ejecutar.png)
5. Por último, abra su navegador e ingrese la siguiente dirección en la barra de búsqueda: _**http://localhost:8001/**_
6. Ya puede disfrutar de la página web 😁.



# Licencia
![](https://github.com/samuelb01/LTAW-Practicas/raw/7e7de380031548238547d718b5bd569b1f16648f/P0/wiki/licencia_CC-By-SA.png)