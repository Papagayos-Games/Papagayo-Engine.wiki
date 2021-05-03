# Instrucciones de compilación

Bienvenido al manual de compilación de **Papagayo Engine**. Para empezar, hay que tener descargados e instalados los siguientes elementos:

- Microsoft Visual Studio -> Click [aquí](https://visualstudio.microsoft.com/es/downloads/)
- CMake -> Click [aquí](https://cmake.org/download/). En este caso hay que descagar el archivo para windows x64 con extensión .msi y ejecutarlo para comenzar la instalación. Durante el proceso de instalación hay que seleccionar **"AddCmake to the system PATH for current user"** como se muestra en la siguiente imagen.

![cmakeImage](https://user-images.githubusercontent.com/47497948/116894592-8a166d80-ac32-11eb-815c-803a33bfcf24.png)

Por otro lado, hay que ejecutar **Windows Powershell** como **administrador**, para ello hay que escribirlo en el buscador de windows.

![imageWP](https://user-images.githubusercontent.com/47497948/116894752-b500c180-ac32-11eb-80d8-c7e4f57269a3.png)

Una vez se haya iniciado habrá que ejecutar **Set-ExecutionPolicy Unrestricted** para que se pueda ejecutar **build.ps1** ubicado en la carpeta del proyecto.

![imagePolicy](https://user-images.githubusercontent.com/47497948/116894945-ef6a5e80-ac32-11eb-9a7e-4a30e84f2348.png)

Finalmente, mediante el comando **cd** acceder a la carpeta **Papagayo-Engine/buildScripts/** donde se ubica el archivo **build.ps1**. Para ejecutarlo escribir en **Powershell** lo siguiente: ./build.ps1 y esperar a que termine el proceso. Una vez se haya completado, ya tendrás el motor operativo para poder realizar tus juegos, para lo cual deberías ver la [Documentación](https://github.com/Papagayos-Games/Papagayo-Engine/wiki/Documentacion) en su versión final. 

Para compilar una sola configuración:
- Se puede escribir: **./build.ps1 -NDebug** para compilar solo en Debug 
- Se puede escribir: **./build.ps1 -NRelease** para compilar solo en Release

En caso de encontrar algún tipo de fallo no dudéis en contactar con nosotros.