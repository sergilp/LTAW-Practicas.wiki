# Contenido

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRQ19Tqyqfx8CbdoAdpFPZBIGERGHTNjlZW2w&s)

# Contenido

- [Introducción](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-3#introducci%C3%B3n)
- [Documentación técnica](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-3#documentaci%C3%B3n-t%C3%A9cnica)
   * [Tecnologías utilizadas](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-3#tecnolog%C3%ADas-utilizadas)
   * [Estructura del proyecto](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-3#estructura-del-proyecto)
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

A continuación se enumeran las mejoras que se han añadido respecto a la funcionalidad básica del chat:

- ✅ **Sonido al recibir mensajes**: Para mayor dinamismo y feedback del sistema.
- ✅ **Nicknames personalizados**: Cada usuario puede identificarse por un nombre único.
- ✅ **Notificación "usuario está escribiendo..."**: Mejora la interacción mostrando actividad.
- ✅ **Visualización de usuarios conectados**: Los usuarios pueden ver cuántos están activos.
- ✅ **Estilo visual ambientado en el mundo de las criptomonedas**: Colores oscuros, tipografía moderna y estética cripto.
- ✅ **Mensajes del sistema diferenciados**: Claramente visibles para mejorar la comprensión de eventos.


# Manual de usuario
## Puesta en marcha

1. Descargar P3 de mi [repositorio](https://github.com/sergilp/LTAW-Practicas).
2. Asegurarse de tener instalado en su dispositivo tanto [Virtual Studio Code](https://code.visualstudio.com/), como [Node.js](https://nodejs.org/en).
3. Una vez todo en orden abrir la practica en VSCode y seguidamente desplegar una terminal:
> ![](https://github.com/sergilp/LTAW-Practicas/blob/main/P3/wiki/Terminal.png)
4. Instalar las dependencias _express_ y _socket.io_ como indica la [Documentación técnica](https://github.com/sergilp/LTAW-Practicas/wiki/Pr%C3%A1ctica-3#documentaci%C3%B3n-t%C3%A9cnica)
5. Una vez abierta ingresamos el siguiente comando:
> ![](https://github.com/sergilp/LTAW-Practicas/blob/main/P3/wiki/Ejecutar.png)
6. Por último, abra su navegador e ingrese la siguiente dirección en la barra de búsqueda: _**http://localhost:8080/**_
7. Ya puede disfrutar del chat en tiempo real 😁.

# Licencia
![](https://github.com/samuelb01/LTAW-Practicas/raw/259a7060da11a324dcbf14109d294891369e5fb4/P1/wiki/licencia_CC-By-SA.png)
