# Contenido

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRQ19Tqyqfx8CbdoAdpFPZBIGERGHTNjlZW2w&s)

# Contenido

  - [Introducción](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-3#introducci%C3%B3n)
  - [Documentación técnica](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-3#documentaci%C3%B3n-t%C3%A9cnica)
  - [Mejoras implementadas](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-3#mejoras-implementadas)
- [Manual de usuario](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-3#manual-de-usuario)
  * [Puesta en marcha](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-3#puesta-en-marcha)
- [Licencia](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-3#licencia)


# Introducción

Se pide realizar una aplicación Web de Chat, en el que múltiples usuarios puedan hablar entre sí a través del Navegador. La aplicación consiste en un programa servidor hecho en _nodejs_, al que se conectan los clientes desde los navegadores. 

# Documentación técnica

## Tecnologías utilizadas

- **Node.js**: Entorno de ejecución para el servidor.
- **Express**: Framework web para crear el servidor y servir archivos estáticos.  
   - Para **instalartelo** en tu carpeta de trabajo (local): 

  ```bash
  npm install express
  ```

- **Socket.IO**: Biblioteca para comunicaciones en tiempo real.
   - Para **instalartelo** en tu carpeta de trabajo (local): 
   
   ```bash
   npm install socket.io
   ```


   Para instalartelo en tu carpeta de trabajo (local):

- **HTML, CSS y JavaScript**: Para la interfaz del cliente.

- **Estilo personalizado**: Diseño temático basado en el mundo de las criptomonedas.

## Estructura del proyecto

```csharp
/P3-Chat-Web/
├── server.js              # Lógica del servidor y WebSockets
├── public/
│   ├── chat.html          # Página principal del chat
│   ├── client.js          # Lógica de cliente con Socket.IO
│   ├── sound.mp3          # Sonido de notificación de mensaje nuevo
|   └── style.css          # Estilos tematizados en criptomonedas
```

# Mejoras implementadas

# Manual de usuario
## Puesta en marcha
# Licencia
![](https://github.com/samuelb01/LTAW-Practicas/raw/259a7060da11a324dcbf14109d294891369e5fb4/P1/wiki/licencia_CC-By-SA.png)