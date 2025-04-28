![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRQ19Tqyqfx8CbdoAdpFPZBIGERGHTNjlZW2w&s)

# Contenido
- [Documentación técnica](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-1/_edit#documentaci%C3%B3n-t%C3%)
  - [Introducción](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-1/_edit#introducci%C3%B3n)
  - [Back-end](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-1#back-end)
  - [Front-end](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-1/_edit#front-end)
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


## Front-end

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