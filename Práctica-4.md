# Contenido

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRQ19Tqyqfx8CbdoAdpFPZBIGERGHTNjlZW2w&s)

# Contenido

- [Introducción](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-4#introducci%C3%B3n)
- [Documentación técnica](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-4#documentaci%C3%B3n-t%C3%A9cnica)
   * [Tecnologías utilizadas](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-4#tecnolog%C3%ADas-utilizadas)
   * [Estructura del proyecto](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-4#estructura-del-proyecto)
- [Importante](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-4#importante)
- [Mejoras implementadas](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-4#mejoras-implementadas)
- [Manual de usuario](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-4#manual-de-usuario)
   * [Puesta en marcha](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-4#puesta-en-marcha)
- [Licencia](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-4#licencia)


# Introducción

Se pide realizar convertir el servidor de Chat de la práctica 3 en una aplición Electron nativa. Debe tener una interfaz gráfica que muestre la siguiente información:

  - Versión de node.
  - Versión de Electron.
  - Versión de Chrome.
  - URL a la que se deben conectar los clientes para chatear.
  - Mostrar los mensajes que llegan al servidor, del resto de usuarios.
  - Botón de pruebas para enviar un mensaje a todos los clientes conectados.

Además, la URL a la que se. conectan los clientes deberá obtener la dirección IP de la máquina en la que se está ejecutando.
# Documentación técnica

## Tecnologías utilizadas

- **Node.js**: Entorno de ejecución para el servidor.
- **Express**: Framework web para crear el servidor y servir archivos estáticos.  
- **Socket.IO**: Biblioteca para comunicaciones en tiempo real.
- **Electron**: Permite crear aplicaciones de escritorio con interfaces gráficas usando las tecnologías web.
- **HTML, CSS y JavaScript**: Para la interfaz del cliente.

- **Estilo personalizado**: Diseño temático basado en el mundo de las criptomonedas.

## Estructura del proyecto

```csharp
/P3/
├── main.js                # Proceso principal de Electron
├── preload.js             # Comunicación segura entre render y main
├── package.json
├── package-lock.json  
├── server.js              # Lógica del servidor y WebSockets
├── renderer/
│   ├── index.html         # Interfaz gráfica de administración
│   ├── index.css          # Estilos tematizados en criptomonedas
├── public/
│   ├── chat.html          # Página principal del chat
│   ├── client.js          # Lógica de cliente con Socket.IO
│   ├── sound.mp3          # Sonido de notificación de mensaje nuevo
|   └── chat.css           # Estilos tematizados en criptomonedas
```
# Importante

Es muy importante tener el siguiente archivo, **package.json**:

```javascript
    {
      "name": "electron-chat-app",
      "version": "1.0.0",
      "main": "main.js",
      "scripts": {
        "start": "electron ."
      },
      "dependencies": {
         "express": "^4.18.2",
         "socket.io": "^4.7.2"
      },
      "devDependencies": {
        "electron": "^27.1.0"
      }
}
```
Debido a que actúa como el núcelo del proyecto. Define su nombre, versión, descripción y el punto de entrada de la aplicación. Además, gestiona todas las dependencias necesarias para que funcione correctamente.

# Mejoras implementadas
  - He añadido un index.css, para el panel de administración, ambientado en el mundo de las cryptos, como está ambientado también el chat.css. 
  - Dentro del index.css, el botón para enviar un mensaje del administrador tiene una animación que al pasar el cursor por encima, se eleva ligeramnte y va acompañado de un emoticono.

# Manual de usuario
## Puesta en marcha

1. Descargar P4 de mi [repositorio](https://github.com/sergilp/LTAW-Practicas).
2. Asegurarse de tener instalado en su dispositivo tanto [Virtual Studio Code](https://code.visualstudio.com/), como [Node.js](https://nodejs.org/en).
3. Una vez todo en orden abrir la practica en VSCode y seguidamente desplegar una terminal:
> ![](https://github.com/sergilp/LTAW-Practicas/blob/main/P4/wiki/Terminal.png)
4. Ejecutar en la terminal el siguiente comando, para instalar las dependencias necesarias, ubicadas en _package.json_, para el correcto funcionamiento del programa:
> ![](https://github.com/sergilp/LTAW-Practicas/blob/main/P4/wiki/npm-install.png)
5. Una vez instaladas ingresamos el siguiente comando:
> ![](https://github.com/sergilp/LTAW-Practicas/blob/main/P4/wiki/Ejecutar.png)
6. Se nos abrirá el panel de administración. Debemos pegar la URL que nos indica en nuestro navegador. En el recuadro verde deberá ir **TU IP** propia
> ![](https://github.com/sergilp/LTAW-Practicas/blob/main/P4/wiki/URL.png)
7. Ya puedes disfrutar de tu aplicación de chat en tiempo real mediante Electron😁.

# Licencia
![](https://github.com/samuelb01/LTAW-Practicas/raw/259a7060da11a324dcbf14109d294891369e5fb4/P1/wiki/licencia_CC-By-SA.png)