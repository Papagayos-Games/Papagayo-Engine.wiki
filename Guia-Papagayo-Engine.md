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
- 5 . [Componentes Common](#beginCommon)
    - 5.1 [Transform](#tr)
- 6 . [Componentes Render](#beginRender)
    - 6.1 [Plane](#planecmp)
    - 6.2 [Camera](#cam)
    - 6.3 [Light](#lightcmp)
    - 6.4 [Mesh](#meshcmp)
- 7 . [Componentes Physics](#beginPhysics)
    - 7.1 [RigidBody](#rb)
- 8 . [Componentes UI](#beginUI)
  - 8.1 [UIButton](#buttonUI)
  - 8.2 [UIImage](#ImageUI)
  - 8.3 [UIPointer](#pointerUI)
- 9 . [Componentes LUA](#beginLUA)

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

##### Resumen
|Common|Render|LUA|Physics|UI|
|-|-|-|-|-|
|[Transform](#tr)|[Plane](#planecmp)|[LuaComponent](#luacmp)|[RigidBody](#rb)|[UIButton](#buttonUI)|
|-|[Camera](#cam)|-|-|[UIImage](#ImageUI)|
|-|[Light](#lightcmp)|-|-|[UIPointer](#pointerUI)|
|-|[Mesh](#meshcmp)|-|-|-|

# <a name = "beginCommon"></a>5. Componentes Common
"Type": "Common"
## <a name = "tr"></a>5.1 Transform
**"Component": "Transform"**

Componente transform de la entidad que sirve para posicionar, rotar y escalar el objeto a nivel mundial. Posee los siguientes parámetros de configuración en .json:
- **Posición**: se trata de un vector en 3 dimensiones, por tanto recibe 3 valores (x, y, z). Se identifica en **.json** como **"position"**.
- **Velocidad**: se trata de un vector en 3 dimensiones, por tanto recibe 3 valores (x, y, z). Se identifica en **.json** como **"velocity"**.
- **Dimensiones**: se trata de un vector en 3 dimensiones, por tanto recibe 3 valores (x, y, z). Se identifica en **.json** como **"dimensions"**.
- **Rotación**: se trata de un vector en 3 dimensiones, por tanto recibe 3 valores (x, y, z). Se identifica en **.json** como **"rotation"**.

#### Ejemplo
```json
{
  "Components": 
  [
    {
      "Component": "Transform",
      "Type": "Common",
      "Parameters": {
        "position": [ 0, 0, 0],
        "velocity": [ 0, 0, 0 ],
        "dimensions": [ 1, 1, 1 ],
        "rotation": [ 0, 0, 0 ]
      }
    }
  ]
}
```

# <a name = "beginRender"></a>6. Componentes Render
**"Type": "Render"**
## <a name = "planecmp"></a>6.1 Plane
**"Component": "Plane"**

Se trata de un componente que se asocia a la entidad para que se trate como un plano, se puede usar en sustitución del componente **Mesh**, ya que se puede renderizar como un plano con una textura, por tanto, es recomendable no utilizarla junto con **Mesh** porque sería desperdiciar memoria. Posee los siguientes parámetros de configuración en .json:
- **Nombre**: identificador del plano en el subsistema de renderizado. Se identifica en **.json** como **planeName**.
- **Ancho**: variable numérica que determina el ancho del componente. Se identifica en **.json** como **width**.
- **Alto**: variable numérica que determina el ancho del componente. Se identifica en **.json** como **height**.
- **Dirección del plano**: sirve para saber el plano en 3 dimensiones que representaría el plano. - **Ancho**: variable numérica que determina el ancho del componente. Se identifica en **.json** como **planeDir**. Es una variable entera, donde cada número en el rango [0, 2] representa un tipo de plano.
  - **PLANO X valor -> 0**.
  - **PLANO Y valor -> 1**.
  - **PLANO Z valor -> 2**.
- **Material**: representa el material que usará el plano como textura. Se trata de un nombre configurado dentro de un archivo **.material**. Se identifica en **.json** como **planeMaterial**.
#### Ejemplo
```json
{
  "Components": 
  [
    {
      "Component": "Plane",
      "Type": "Render",
      "Parameters": {
        "planeName": "NombrePlano",
        "width": 700.0,
        "height": 600.0,
        "planeDir": 0,
        "planeMaterial": "texturaMaterial"
      }
    }
  ]
}
```

## <a name = "cam"></a> 6.2 Camera
**"Component": "Camera"**

Se trata del componente que informa al sistema lo que debe renderizar la ventana de juego (**Viewport**). Pueden existir varias cámaras si se configura con conciencia los valores del **Viewport**, por ejemplo, para crear un minimapa, pero solo puede existir una cámara por entidad, como se expresa anteriormente. Posee los siguientes parámetros de configuración en .json:
- **Nombre**: identificador de la cámara en el susbsistema de renderizado. Se identifica en **.json** como **camName**.
- **Posición**: se trata de un vector en 3 dimensiones, por tanto recibe 3 valores (x, y, z). Se identifica en **.json** como **"camPosition"**.
- **LookAT**: posición hacia la que mira la cámara. Se identifica en **.json** como **"lookAt**.
- **Viewport**: configura los valores del viewport de la cámara. Se identifica en **.json** como **"viewport** y posee sus propios parámetros de configuración:
  - **Distancia en z**: representa la distancia local de la cámara desde la posición **lookAt** hacia donde mira la cámara. Es un valor entero y se identifica en **.json** como **"zOrder**.
  - **Desplazamiento izquierda**: La posición relativa de la izquierda de la ventana gráfica en el objetivo. Solo acepta valores del siguiente rango [0, 1]. Se identifica en **.json** como **"left**.
  - **Desplazamiento superior**: La posición relativa de la parte superior de la ventana gráfica en el objetivo. Solo acepta valores del siguiente rango [0, 1]. Se identifica en **.json** como **"top**.
  - **Ancho**:variable numérica que determina el ancho del componente. Se identifica en **.json** como **width**.
  - **Alto**: variable numérica que determina el ancho del componente. Se identifica en **.json** como **height**.
- **Color de Viewport**: es un vector de 4 dimensiones (r, g, b, a) que representa el color del objeto. Se identifica en **.json** como **viewportColor**.
- **AutoAspectRatio**: informa al sistema sobre la automatización del AspectRatio.  Se identifica en **.json** como **autoAspectRatio**.
- **NearClipDistance**: la distancia al plano de recorte cercano desde el **_frustrum_** en coordenadas mundiales. Se identifica en **.json** como **nearClipDistance**.
- **FarClipDistance**: la distancia al plano de recorte lejano desde el **_frustrum_** en coordenadas mundiales. Se identifica en **.json** como **farClipDistance**.

#### Ejemplo
```json
{
  "Components": [
    {
      "Component": "Camera",
      "Type": "Render",
      "Parameters": {
        "camName": "mainCamera",
        "position": [100, 0, 0],
        "lookAt": [ 0, 0, 0 ],
        "autoAspectRatio": true,
        "viewport": {
          "zOrder": 0,
          "left": 0,
          "top": 0,
          "width": 1,
          "height": 1
        },
        "viewportColor": [ 1.0, 0.0, 0.0, 1.0 ],
        "autoAspectRatio": false,
        "nearClipDistance": 1,
        "farClipDistance": 10000
      }
    }
  ]
}
```
## <a name = "lightcmp"></a>6.3 Light
**"Component": "LightComponent"**

Componente que modifica la luz de la entidad a la que se asocie el componente. Posee los siguientes parámetros de configuración en .json:
- **Nombre**: identificador de la luz en el susbsistema de renderizado. Se identifica en **.json** como **lightName**.
- **Tipo de luz**: determina el tipo de luz que se crea. Se identifica en **.json** como **lightType** y recibe un entero como valor, donde los enteros están comprendidos en el siguiente rango de valores [0, 2].
  - **Luz de punto valor -> 0**.
  - **Luz direccional valor -> 1**.
  - **SpotLight valor -> 2**.
- **Color de difusión**: aplica el color **diffuese** a la luz. Es un vector de 3 dimensiones (r, g, b) y Se identifica en **.json** como **diffuseColour**.
- **Intensidad**: representa la potencia de la luz y recibe un entero como valor. Se identifica en **.json** como **lightPower**.
- **Visible**: determina si la luz es visible o invisible. Se identifica en **.json** como **visible**.
- **Sombras visibles**: determina si las sombras son visibles o invisibles. Se identifica en **.json** como **castShadow**.
- **Dirección de la luz**: se trata de un vector en 3 dimensiones, por tanto recibe 3 valores (x, y, z). Se identifica en **.json** como **lightDirection**.

#### Ejemplo
```json
{
  "Components": [
    {
      "Component": "LightComponent",
      "Type": "Render",
      "Parameters": {
        "lightName": "Luz",
        "lightType": 1,
        "diffuseColour": [ 1.0, 0.0, 0.0 ],
        "lightPower": 1.0,
        "visible": true,
        "castShadow": true,
        "lightDirection": [ 0.0, 0.0, 1.0 ]
      }
    }
  ]
}
```
## <a name = "meshcmp"></a> 6.4 Mesh
**"Component": "MeshComponent"**

Se trata del componente que renderiza mallas en 3 dimensiones. Posee los siguientes parámetros de configuración en .json:
- **Nombre**: nombre de la malla que se va a utilizar. Se identifica en **.json** como **meshName** y no se debe pasar el nombre del archivo + extensión, sino solo el nombre del archivo, i.e., **"meshName": "penguin" NO "meshName": "penguin.mesh".**
- **Nombre del material**: nombre del material del archivo **.material** que se utiliza.  Se identifica en **.json** como **meshMaterial**.
#### Ejemplo
```json
{
    "Components": [
      {
        "Component": "MeshComponent",
        "Type": "Render",
        "Parameters": {
          "meshName": "penguin",
          "meshMaterial": "Practica1_Azulejo"
        }
      }
  ]
}
```

# <a name = "beginPhysics"></a>7. Componentes Physics
"Type": "Common"
## <a name = "rb"></a>7.1 RigidBody
**"Component": "RigidBody"**

Componente que dota a la entidad de propiedades físicas. Posee los siguientes parámetros de configuración en .json:

- **Masa**: representa la masa física del objeto. Se identifica en **.json** como **mass**.
- **Restitución**: representa la restitución física del objeto. Se identifica en **.json** como **restitution**.
- **Damping Lineal**: representa el **_damping_** lineal físico del objeto. Se identifica en **.json** como **dampingLin** y recibe un valor entre 0 y 1.
- **Damping Angular**: representa el **_damping_** angular físico del objeto. Se identifica en **.json** como **dampingAng**.
- **Gravedad**: representa la gravedad del propio objeto, en caso de quedar vacío se cogerá la gravedad establecida por defecto en el mundo. Se identifica en **.json** como **gravity**.
- **Velocidad lineal inicial**: representa la velocidad lineal inicial física del objeto. Se identifica en **.json** como **linealVel**.
- **Fricción**: representa la fricción física del objeto. Se identifica en **.json** como **friction**.
- **Estado**: representa el estado del objeto a partir una cadena de caracteres. Se identifica en **.json** como **state** y se procesan los siguientes valores:
  - **"Trigger"**: le informa al sistema de que esta entidad es un objeto **Trigger**.
  - **"Kinematic"**: le informa al sistema de que esta entidad es un objeto **cinemático**.
  - **"Static"**: le informa al sistema de que esta entidad es un objeto **estático**.
  ##### NOTA: En caso de no escribir ningún tipo o de escribir un valor incorrecto, se cogerá el estado por defecto, un objeto dinámico.
- **Factor lineal**: representa el factor lineal físico del objeto. Se identifica en **.json** como **linearFactor**.
- **Factor angular**: representa el factor angular físico del objeto. Se identifica en **.json** como **angularFactor**.
- **Malla de colisión**: determina si se usa la malla del componente **Mesh** o si se genera una manualmente. Se identifica en **.json** como **mShape**.
- **Forma de la colisión**: configura manualmente la malla de colisión del objeto. Se identifica en **.json** como **shape** y posee los siguientes parámetros de configuración.
  - **"id": "Box"**: malla en forma de cubo.
    - **"size"**: tamaño en 3 dimensiones (x, y, z)
  - **"id": "Sphere"**: malla en forma de esfera.
    - **"radius"**: radio de la esfera.
  - **"id": "Cylinder"**: malla en forma de cilindro.
    - **"size"**: tamaño en 3 dimensiones (x, y, z)
  - **"id": "Cone"**: malla en forma de cono
    - **"radius"**: radio de la base
    - **"height"**: altura del cono
  - **"id": "Capsule"**: malla en forma de cilindro
    - **"radius"**: radio de la malla
    - **"height"**: altura de la malla
  ##### NOTA: las unidades utilizadas en el sistema físico del motor no son las mismas que se las que se usan en el sistema gráfico, es decir, x = 1 en física no es lo mismo que x = 1 en gráfica, por tanto los ajustes se deben realizar a mano.
 - **Grupo de colisión**: determina el grupo de colisión del objeto. Se identifica en **.json** como **group** y recibe un entero. Si es -1 el objeto colisiona con todo, si es 0 no colisiona con nada, por lo que los grupos del usuario se determinan a partir de 1.
 - **Máscara de colisión**: determina la máscara de colisión del objeto. Se identifica en **.json** como **mask** y recibe un entero. Si es -1 el objeto colisiona con todo, si es 0 no colisiona con nada, por lo que las máscaras del usuario se determinan a partir de 1.
#### Ejemplo de grupos y máscaras configuradas manualmente
![image](https://user-images.githubusercontent.com/47497948/119551641-2519e780-bd9a-11eb-9584-4a2684a91f6f.png)
#### Ejemplo con malla gráfica
```json
{
    "Components": [
      {
        "Component": "RigidBody",
        "Type": "Physics",
        "Parameters": {
          "mass": 50,
          "restitution": 0.5,
          "dampingLin": 0,
          "dampingAng": 0,
          "gravity": [ 0.0, 0.0, 0.0 ],
          "linealVel": [ 0.0, 0.0, 0.0 ],
          "friction": 0.5,
          "state": "Trigger",
          "linearFactor": 2.0,
          "angularFactor": 1.0,
          "mShape": true,
          "mask":26,
          "group":1,
        }
      }
  ]
}
```
#### Ejemplo con malla gráfica
```json
{
    "Components": [
      {
        "Component": "RigidBody",
        "Type": "Physics",
        "Parameters": {
          "mass": 50,
          "restitution": 0.5,
          "dampingLin": 0,
          "dampingAng": 0,
          "gravity": [ 0.0, 0.0, 0.0 ],
          "linealVel": [ 0.0, 0.0, 0.0 ],
          "friction": 0.5,
          "state": "Trigger",
          "linearFactor": 2.0,
          "angularFactor": 1.0,
          "mShape": false,
          "shape":{
            "id": "Cone",
            "radius": 20.0,
            "height": 40
          },
          "mask":26,
          "group":1,
        }
      }
  ]
}
```

# <a name = "beginUI"></a>8. Componentes UI
"Type": "UI"

Al no poder crear más de un componente del mismo tipo en una misma entidad no se puede crear un **_prefab_** de nombre **Canvas.json** que contendría todos los elementos de la **GUI** de un menú, por ejemplo, el menú principal. No obstante, es recomendable trabajar de la siguiente manera; crear una carpeta con el nombre del menú, por ejemplo, **mainMenu**, donde se crearán los **_prefabs_**. Cada una de estas entidades tendrá el funcionamiento de uno de los componentes de la **GUI**, por ejemplo, para hacer los botones de **mainMenu** se puede tener una estructura como esta: 
![image](https://user-images.githubusercontent.com/47497948/119639587-0b1eea00-be18-11eb-85fa-6248cd877249.png)

Además, las entidades que vayan destinadas a formar parte de la **GUI** no necesitan un componente **Transform** ya que no pertenecen al mundo real del juego, sino que pertenece al espacio de coordenadas de la ventana, donde el posicionamiento funciona diferente.

## <a name = "buttonUI"></a>8.1 UIButton
**"Component": "Button"**

Se trata de un componente de interfaz que actúa como un botón. Posee los siguientes parámetros de configuración en .json:
- **Posición**: es la posición relativa del componente respecto a la ventana. Recibe un vector de dos dimensiones (x, y) donde x = [0, 1]; y = [0, 1]. Se identifica en **.json** como **position**.
- **Tamaño**: es tamaño del componente. Recibe un vector de dos dimensiones (x, y). Se identifica en **.json** como **size**.
- **Nombre**: Es el nombre que identifica al componente en el subsistema de **CEGUI**. Se identifica en **.json** como **name**.
- **Texto**: aplica la cadena de carácteres que se reciba para que aparezca superpuesto en el botón. Se identifica en **.json** como **text**.
- **Tipo de botón**: según la configuración que se haya realizado en el archivo **.schemes** de la interfaz se pueden especificar diversos tipos de botones. Se identifica en **.json** como **type**.
- **Propiedades**: según la configuración que se haya realizado en el archivo **.looknfeel** de la interfaz se pueden especificar diversas propiedades del botón y cambiar sus valores a través del **.json**. Se identifica en **.json** como **property** y recibe un **array** de **array** de **string** con dos parámetros.
- **Activo**: detetermina si el componente está activo o inactivo. Se identifica en **.json** como **active**.
#### NOTA: de momento el botón carece de funcionalidad, dado que la lógica se programa y se asocia desde LUA.
#### TaharezLook.scheme -> aquí se observa el nombre del tipo de botón. En este caso es "Button", como se puede ver en la imagen
![image](https://user-images.githubusercontent.com/47497948/119649397-dfedc800-be22-11eb-886e-d89f801e6d18.png)

#### TaharezLook.looknfeel -> aquí se observan las propiedades usadas en el ejemplo siguiente.
![image](https://user-images.githubusercontent.com/47497948/119649546-0ad81c00-be23-11eb-8336-af408d23c7ac.png)
#### Ejemplo
```json
{
  "Components": [
    {
      "Component": "Button",
      "Type": "UI",
      "Parameters": {
        "position": [ 0.2, 0.4 ],
        "size": [ 300, 100 ],
        "name": "StartButton",
        "text": "",
        "type": "Button",
        "property": [
          [
            "NormalImage",
            "TaharezLook/PlayNormalButton"
          ],
          [
            "PushedImage",
            "TaharezLook/PlayPushButton"
          ],
          [
            "HoverImage",
            "TaharezLook/PlayHoverButton"
          ]
        ]
      }
    }
  ]
}
```
## <a name = "ImageUI"></a> 8.2 UIImage
**"Component": "Image"**

Se trata de un componente de interfaz que actúa como una imagen estática. Posee los siguientes parámetros de configuración en .json:
- **Posición**: es la posición relativa del componente respecto a la ventana. Recibe un vector de dos dimensiones (x, y) donde x = [0, 1]; y = [0, 1]. Se identifica en **.json** como **position**.
- **Tamaño**: es tamaño del componente. Recibe un vector de dos dimensiones (x, y). Se identifica en **.json** como **size**.
- **Nombre**: Es el nombre que identifica al componente en el subsistema de **CEGUI**. Se identifica en **.json** como **name**.
- **Tipo de imagen**: según la configuración que se haya realizado en el archivo **.schemes** de la interfaz se pueden especificar diversos tipos de imágenes. Se identifica en **.json** como **type**.
- **Propiedades**: según la configuración que se haya realizado en el archivo **.looknfeel** de la interfaz se pueden especificar diversas propiedades de la imagen y cambiar sus valores a través del **.json**. Se identifica en **.json** como **property** y recibe un **array** de **array** de **string** con dos parámetros.
- **Activo**: detetermina si el componente está activo o inactivo. Se identifica en **.json** como **active**.

#### Ejemplo
```json
{
    "Components": [
      {
        "Component": "Image",
        "Type": "UI",
        "Parameters": {
          "position": [ 0.05, 0.05 ],
          "size": [ 75, 75 ],
          "name": "CreditsImage",
          "type": "StaticImage",
          "property": [
            [
              "Image",
              "TaharezLook/LifeIcon"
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
```
## <a name = "pointerUI"></a> 8.3 UIPointer
**"Component": "Pointer"**

Se trata de un componente de interfaz que modifica el cursor. Posee los siguientes parámetros de configuración en .json:
- **Imagen**: es el nombre de la imagen que se haya configurado a través de los archivos de configuración de la interfaz. Se identifica en **.json** como **pointerImage**.
- **Visble**: determina si el cursor es visible o invisible. Se identifica en **.json** como **pointerImage**.

#### Ejemplo
```json
{
  "Components": [
    {
      "Component": "Pointer",
      "Type": "UI",
      "Parameters": {
        "pointerImage": "TaharezLook/GreenArrow",
        "visible": true
      }
    }
  ]
}
```


# <a name = "beginLUA"></a>9. Componentes LUA
"Type": "LUA"

Los componentes de LUA son especiales, dado que se usarán para determinar la lógica de las entidades y del juego. A diferencia del resto de componentes, se pueden crear varios componentes de LUA, de manera que pueda existir una lógica más encapsulada en las entidades.
Además, el nombre del parámetro **"Component":** depende del nombre del script realizado, puesto que no existen nombre predefinidos.

Te recomendamos echarle un ojo a nuestra [Guía de LUA](https://github.com/Papagayos-Games/Papagayo-Engine/wiki/Gu%C3%ADa-de-LUA) para aprender más sobre ello.
#### Ejemplo **.json**
```json
{
  "Components": [
    {
      "Component": "Button",
      "Type": "UI",
      "Parameters": {
        "position": [ 0.2, 0.4 ],
        "size": [ 300, 100 ],
        "name": "StartButton",
        "text": "",
        "type": "Button",
        "property": [
          [
            "NormalImage",
            "TaharezLook/PlayNormalButton"
          ],
          [
            "PushedImage",
            "TaharezLook/PlayPushButton"
          ],
          [
            "HoverImage",
            "TaharezLook/PlayHoverButton"
          ]
        ]
      }
    },
    {
      "Component": "ChangeScene",
      "Type": "LUA",
      "Parameters": {
        "scene": "cyberStork"
      }
    }
  ]
}
```
#### Ejemplo .lua
```lua
local JSON = assert(loadfile "LuaScripts/json.lua")()

local UIclase = {}

UIclase["instantiate"] = function (params, entity)
    p = JSON:decode(params)
    local self = {}
    self.entity = entity
    
    if p.scene ~= nil then
        self.scene = p.scene
    else
        self.scene = "mainMenu"
    end
    
    return self
end

UIclase["start"] = function (_self, lua)
    _self.button = lua:getUIButton(_self.entity)
end

UIclase["update"] = function (_self, lua)
    if _self.button:getButtonPressed() == true then
        lua:changeScene(_self.scene)
        _self.button:buttonNotPressed()
    end


end

return UIclase
```
