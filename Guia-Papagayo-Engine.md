# Guía oficial de Papagayo Engine
Bienvenido a la guía del motor **_Papagayo Engine_** desarrollado por **_Papagayo Games_**. Puedes ver las características principales del proyecto en [Documentación](https://github.com/Papagayos-Games/Papagayo-Engine/wiki/Documentacion).

# Índice
- 1 . [Introducción](#intro)
- 2 . [Cómo empezar](#begin)
    - 2.1 [Creando un proyecto](#beginProj)
    - 2.2 [Carpeta bin PapagayoEngine](#beginOgre)
    - 2.3 [Iniciando main.cpp](#beginMain)
- 3 . [Archivos .json. Prefabs y Scenes](#prefabScenes)
- 4 . [Componentes - ¿Cómo creo Prefabs?](#beginComp)
    - 4.1 [Tipos de componentes](#tiposComp)

# <a name = "intro"></a>1. Introducción


Durante esta guía se explicará cómo empezar a construir tu propio juego con **Papagayo-Engine** para que te hagas multimillonario. Se explicará cómo iniciar el proyecto, cómo crear **_Prefabs_** (objetos prefabricados), cómo crear escenas y también habrá una breve explicación sobre cómo estructurar el proyecto de la mejor manera posible.

# <a name = "begin"></a>2. Cómo empezar

Lo primero será crear tu propio entorno de trabajo, por ejemplo, con **Visual Studio**, que nos permitirá enlazar y estructurar nuestros proyectos de manera fácil y cómoda. 

## <a name = "beginProj"></a>2.1 Creando un proyecto
Una vez hayas creado y tengas claro dónde vas a trabajar en el juego, recomendamos crear dentro de tu carpeta un directorio llamado **dependencies** donde se ubicará el motor. Una vez creada esta primera estructura puedes ubicar el contenido de **_Papagayo-Engine_** dentro y comenzar con el proceso de compilación -> [**_Instrucciones de compilación_**](https://github.com/Papagayos-Games/Papagayo-Engine/wiki/Instrucciones). Mientras el proceso se completa puedes aprovechar para modificar las propiedades de tu proyecto en **Visual Studio**.

![image](https://user-images.githubusercontent.com/47497948/119374670-22e05c00-bcba-11eb-826f-05f682ece7b2.png)

Una vez dentro, es importante destacar que se va a trabajar con la **Plataforma de 64 bits**. Puedes configurar el directorio de salida y el directorio intermedio como se muestra en la siguiente imagen, de manera que ubique tu ejecutable en la carpeta **bin** y aquellos archivos temporales que se puedan borrar en la carpeta **temp**.

Esto servirá para mejorar el trabajo con un sistema de control de versiones como **Github**.

![image](https://user-images.githubusercontent.com/47497948/119374923-7ce12180-bcba-11eb-97e0-e96f02cb7e75.png)

Además, es aconsejable cambiar el nombre de la versión **Debug** y la versión **Release** para que se puedan distinguir mejor. 

###### **_Debug_**
![image](https://user-images.githubusercontent.com/47497948/119375286-ebbe7a80-bcba-11eb-8899-24d055d3d484.png)

###### **_Release_**
![image](https://user-images.githubusercontent.com/47497948/119375338-fc6ef080-bcba-11eb-9e15-cdbf9b74ac28.png)

También recomendamos poner como **_Directorio de trabajo_** el siguiente para todas las configuraciones
![image](https://user-images.githubusercontent.com/47497948/119375510-2b856200-bcbb-11eb-8fce-d30f4ab359a3.png)

Ahora, en la sección de C++ hay que incluir los archivos de inclusión adicionales como se muestra en la imagen.

![image](https://user-images.githubusercontent.com/47497948/119375770-81f2a080-bcbb-11eb-926f-8517e0375a49.png)

Lo mismo habría que hacer para encontrar las librerías estáticas del motor. En la sección **Vinculador** en **Dependencias de librerías adicionales** hay que decirle al sistema dónde encontrar los archivos con extensión **.lib**, los cuales recomendamos ubicarlos en carpeta **bin** que es donde estará el ejecutable del juego.

![image](https://user-images.githubusercontent.com/47497948/119376698-8bc8d380-bcbc-11eb-81da-8e8112ce6ce2.png)

Lo siguiente será mover los archivos de extensión **.lib** a la carpeta **bin**, donde se requiere distinguir entre la configuración **Debug** y **Release** y para lo cual, el proceso de compilación anteriormente mencionado debería haber acabado. Una vez esté terminado, dirígete a la carpeta **bin** del motor (../dependencies/Papagayo-Engine/Engine/bin) y asegúrate de copiar el contenido entero de la carpeta, para moverlo, posteriormente, a la carpeta **bin** de tu juego. Tras haber hecho todo esto ya puedes pasar a añadir las librerías en la **Entrada** del **Vinculador**.
#### Aquellos archivos que acaben en **_d.lib** se incluirán en **Debug** y el resto en **Release**
###### **_Debug_**

![image](https://user-images.githubusercontent.com/47497948/119377368-54a6f200-bcbd-11eb-9b59-aa37a4b31fd9.png)

###### **_Release_**

![image](https://user-images.githubusercontent.com/47497948/119377606-99cb2400-bcbd-11eb-867a-fb4d5d548053.png)

## <a name = "beginOgre"></a>2.2 Carpeta bin PapagayoEngine
Dentro de la carpeta **bin** de **Papagayo-Engine** vienen incluidos varios archivos que son: **cegui**, **Ogre** y **OgreD**.

- **cegui**: este directorio contiene archivos de configuración de la librería **CEGUI** que sirven de ejemplo para crear tus propias configuraciones de **GUI**. Si quieres más información acerca de estos archivos puedes visitar [CEGUI](http://cegui.org.uk/) o buscar información al respecto por internet.
- **Ogre** y **OgreD**: ambas carpetas contienen **ogre.cfg**, **plugins.cfg** y **resources.cfg**, con la diferencia de que **Ogre** se usa para el modo **Release** y **OgreD** se usa para el modo **Debug**. Si quieres más información acerca de estos archivos puedes visitar [Ogre](https://www.ogre3d.org/) o buscar información al respecto por internet.
    - ##### **Nota**: Debido a un bug, no se puede usar D3D11, por lo que es recomendable usar **_OpenGL_** como subsistema de renderizado para poder usar los componentes de UI.


## <a name = "beginMain"></a>2.3 Iniciando main.cpp
Para arrancar el motor e inicializar el juego en **main.cpp** debería existir la función **main** que es donde se va hacer uso de la función **init** de **Papagayo-Engine** mediante unos cuantos parámetros. 
- 1 . **_SchemeName_**: es el nombre de la configuración scheme que se usará para el sistema de renderizado de las interfaces.
- 2 . **_SchemeFile_**: es el nombre del archivo de configuración **_.scheme_**.
- 3 . **_FontFile_**: es el nombre del archivo **.font** que se usará como fuente del texto. creado mediantes los componentes de la interfaz.
- 4 . **_StartScene_**: es el nombre del archivo **scenes.json** donde se ubican las distintas escenas del juego.
- 5 . **_Music_**: es el nombre del archivo de audio que se va a reproducir desde el primer momento. Para cambiarlo de forma dinámica puedes ver [Guía LUA](https://github.com/Papagayos-Games/Papagayo-Engine/wiki/Gu%C3%ADa-de-LUA) para conocer cómo crear scripts de lua.
- 6 . **_SkyPlane_**: es el nombre del fondo inicial que presenta el juego. Es un nombre que se obtiene desde un archivo **.material**.

##### <a name = "ejMain"></a>Ejemplo main
```c++
#include <iostream>
#include "PapagayoEngine.h"

int main() {
#ifdef _DEBUG
	_CrtSetDbgFlag(_CRTDBG_ALLOC_MEM_DF | _CRTDBG_LEAK_CHECK_DF);
#endif
	try {
		if (!PapagayoEngine::setupInstance("CyberStork"))
			throw std::exception("Couldn't Initialize Papagayo Engine\n");
		PapagayoEngine::getInstance()->init(
			"TaharezLook",
			"TaharezLook.scheme",
			"DejaVuSans-12.font",
			"Scenes/scenes.json",
			"Assets/bgMusic.mp3",
			"SkyPlaneMat"
		); 
	}
	catch (std::exception e) {
		std::cout << e.what() << "\n";
		return -1;
	}
	catch (const std::string & e) {
		std::cout << e << "\n";
		return -1;
	}
	catch (...) {
		std::cout << "EXCEPCION NO CONTROLADA\n";
		return -1;
	}
	try {
		PapagayoEngine::getInstance()->run();
	}
	catch (std::exception e) {
		std::cout << e.what() << "\n";
	}
	catch (const std::string & e) {
		std::cout << e << "\n";
	}
	catch (...) {
		std::cout << "EXCEPCION NO CONTROLADA\n";
	}
	try {
		PapagayoEngine::getInstance()->destroy();
	}
	catch (std::exception e) {
		std::cout << e.what() << "\n";
	}
	catch (const std::string & e) {
		std::cout << e << "\n";
	}
	catch (...) {
		std::cout << "EXCEPCION NO CONTROLADA\n";
	}

	return 0;
}
```

# <a name = "prefabScenes"></a>3. Archivos .json. Prefabs y Scenes
Para trabajar con **Papagayo-Engine** deberás crear tus propios recursos, entidades y componentes. Por ello, es importante que te familiarices con los archivos **.json**. Tanto los objetos prefabricados(**Prefabs**) como las escenas (**Scenes**) se manejarán por datos en archivos **.json**, pero, ¿qué son exactamente estos conceptos?

Empecemos hablando de los **Prefabs**. Éstos determinan las diversas entidades que puedan exitir en el juego (jugador, enemigos, decordado, cámara, cursor...) de manera que poseen componentes, donde cada uno posee funcionalidad única y específica para realizar determinadas tareas, como por ejemplo renderizar una malla, poseer cuerpo físico que obdezca las leyes de la **Física**, posee lógica propia con scripts de lua, etc. Cada prefab tendrá su propio archivo configurado que contiene todas las características que quieras ponerle.

Por otro lado, existen las **Scenes**, las cuales sirven para contener entidades que se vayana a inicializar desde el principio de la ejecución de la escena, es decir, contiene **Prefabs**, además de entidades creadas dentro de la misma escena, las cuales, a diferencia de los **Prefabs** no poseen su propio archivo **.json** de configuración

Es importante destacar que las escenas se debem registrar previamente en otro archivo **.json** que contenga todas las escenas del juego, ya que es el archivo que se le enviará como parámetro a **Papagayo-Engine** como se muestra en [Ejemplo main](#ejMain).

##### Ejemplo contenedor de escenas
```json
{
  "SceneFiles": [
    "mainMenu",
    "controls",
    "scoreboard",
    "credits",
    "cyberStork",
    "gameOver"
  ]
}
```

##### Ejemplo Scene
```json
{
  "Entities": [
    {
      "Name": "defaultCamera",
      "Prefab": "DefaultCamera",
      "Components": [
        {
          "Component": "Transform",
          "Type": "Common",
          "Parameters": {
            "position": [ 0, 0, 500 ]
          }
        }
      ]
    },
    {
      "Prefab": "MainMenu/startButton"
    },
    {
      "Prefab": "MainMenu/controlesButton"
    },
    {
      "Prefab": "MainMenu/creditosButton"
    },
    {
      "Prefab": "MainMenu/scoreboardButton"
    },
    {
      "Prefab": "MainMenu/exitButton"
    },
    {
      "Prefab": "pointer"
    },
    {
      "Name": "titleImage",
      "Components": [
        {
          "Component": "Image",
          "Type": "UI",
          "Parameters": {
            "position": [ 0.3, 0.1 ],
            "size": [ 650, 200 ],
            "name": "TitleImage",
            "type": "StaticImage",
            "property": [
              [
                "Image",
                "TaharezLook/TitleBg"
              ],
              [
                "FrameEnabled",
                "false"
              ],
              [
                "BackgroundEnabled",
                "false"
              ]
            ]
          }
        }
      ]
    }
  ]
}
```

# <a name = "beginComp"></a>4. Componentes - ¿Cómo creo Prefabs?
Como se mencionó antes, los prefabs van a estar complementados por diversos componentes. Cada uno de estos componentes tiene sus propias características, de manera que cada uno contiene sus propios parámetros de creación. 

Es importante destacar, que la mayoría de componentes son únicos, por lo que solo puede existir uno por cada prefab. 

##### Ejemplo Prefab
```json
{
    "Components": [
        {
            "Component": "Transform",
        "Type": "Common",
        "Parameters": {
            "position": [ 0, 0, 0],
          "velocity": [ 0, 0, 0 ],
          "dimensions": [ 1, 1, 1 ],
          "rotation": [ 0, 0, 0 ]
        }
      },
      {
          "Component": "MeshComponent",
        "Type": "Render",
        "Parameters": {
            "meshName": "penguin",
          "meshMaterial": "Practica1_Azulejo"
        }
      },
      {
          "Component": "RigidBody",
        "Type": "Physics",
        "Parameters": {
            "dampingLin": 0,
          "dampingAng": 0,
          "gravity": [ 0.0, 0.0, 0.0 ],
          "restitution": 0.5,
          "linealVel": [ 0.0, 0.0, 0.0 ],
          "friction": 0.5,
          "state": "None",
          "group":1,
          "mask":26,
          "shape": {
              "id": "Box"
          }
        }
      },
      {
          "Component": "playerController",
        "Type": "LUA",
        "Parameters": {
            "speed" : 5
        }
      }
      ,
      {
          "Component": "spawner",
        "Type": "LUA",
        "Parameters": {
            "spawnObject" : "bullet",
          "timeToSpawn": 2
        }
      }
      ,
      {
          "Component": "health",
        "Type": "LUA",
        "Parameters": {
            "life" : 30
        }
      }
  ]
}
```
## <a name = "tiposComp"></a>4.1 Tipos de componentes
## <a name = "tiposComp"></a>4.1 Tipos de componentes
Los componentes que se pueden agregar a los prefabs son los siguientes:
 Transform,
 Plane,
 Camera,
 Light,
 Mesh,
 LuaComponent,
 Rigidbody,
 UIbutton,
 UIImage,
 UILabel,
 UIPointer y
 UISlider.

Para crear un componente es muy importante especificar a que tipo de sistema pertenece, los cuales pueden ser: 
 Common,
 Render,
 LUA,
 Physics,
 y UI.

 A continuación se detallarán cada uno de los componentes.

