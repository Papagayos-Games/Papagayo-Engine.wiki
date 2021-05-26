# Instrucciones de uso

Bienvenido al manual de uso de LUA de **Papagayo Engine**. Antes de continuar se recomienda haber leído la guía de [**Papagayo Engine**](https://github.com/Papagayos-Games/Papagayo-Engine/wiki/Guia-Papagayo-Engine) en la que se explica de forma exhaustiva como funciona el motor para comprender en su totalidad para no tener dificultades a la hora de emplear esta guía.

Trataremos los siguientes puntos:

- [Cómo crear una clase con LUA y cómo añadirla a una entidad del juego](#intro)
- [Cómo trabajar en LUA con clases del motor](#motor)

# <a name = "intro"></a>Cómo crear una clase en LUA  y cómo añadirla a una entidad del juego

Las clases de LUA que procesa nuestro motor deben de seguir el siguiente convenio: 

- Una tabla local de LUA que tendrá como nombre el comportamiento de esta clase (**local default = {}**). Al final haremos un return 
de dicha tabla una vez hayamos añadido todas las funciones que necesitemos.

- Mínimo 3 funciones no locales que se identificaran con los siguientes strings: **[instantiate](#instantiate)**, **[start](#start)** y **[update](#update)**. 

```Lua
local default = {}

default["instantiate"] = function (params, entity)
    --Método al que se llama al crear el componente
    --p = JSON:decode(params)
    local self = {}
    self.entity = entity
    return self
end

default["start"] = function (_self, lua)
    --Método al que se llama después de haber creado por completo 
    --la entidad que contiene a este componente de LUA
end

default["update"] = function (_self, lua, deltaTime)
    --Método que se llama en cada iteración del juego
end
--Más metodos
----------------------------------------------------------------------
return default
```

- Opcionalmente y sólo en el caso que queramos realizar determinadas acciones cuando la entidad que tenga asociada este script colisione, podemos añadir los siguientes métodos: **[onCollisionEnter](#collision)**, **[onCollisionStay](#collision)** y **[onCollisionExit](#collision)**. Es necesario para que estas llamadas se realicen correctamente que la entidad tenga asociada también un componente **RigidBody**.

```LUA
--Continuamos el ejemplo de la clase default


default["onCollisionEnter"] = function (_self, lua,  otherRb)
--Método que se llama en la primera iteración física en la que se produzca la colisión
end

default["onCollisionStay"] = function (_self, lua,  otherRb)
--Método que se llama en los sucesivos pasos físicos en los que continue dicha colisión
end

default["onCollisionExit"] = function (_self, lua,  otherRb)
--Método que se llama tras finalizar la colisión entre ambos objetos
end

```

## <a name = "instantiate"></a>**Instantiate**
En la función **instantiate**, se declara una tabla local que se devolverá al motor con los parámetros y variables necesarios para de esa clase. También recibe como parámetro la propia entidad que contiene a este componente de lua. Se podrá pasarle parámetros a esta clase al momento de construirla (mediante un archivo **.json**) de la siguiente forma:

```json 
//archivo .json
//.... resto de componentes que definen la entidad
{
  "Component": "LuaComponent",
  "Type": "LUA",
  "Parameters": {
  "Class": "playerController", // archivo de LUA
  "Parameters" : { //Parametros configurables
      "speed" : 5,
       }
   }
}
//.... resto de componentes que definen la entidad
```


Por otro lado, en nuestro método **instantiate** de LUA podemos gestionar estos párametros pudiendo poner unos por defecto o cogiendo los definidos en el componente 

```lua
local JSON = assert(loadfile "LuaScripts/json.lua")() --Archivo para la conversión de JSON a lua 

--CLASE PLAYERCONTROLLER
local playerController = {}

playerController["instantiate"] = function (params, entity)
    print("Instantiate: playerController")
    p = JSON:decode(params)
    local self = {}
    self.name = "testScene2" 

    --Si se olvida asignar la velocidad se pone 1 por defecto
    self.speed = 1
    self.entity = entity
    
    --Si existe Parameters:{} en el .json
    if p ~= nil then
        if p.speed ~= nil then
           self.speed = p.speed
        end
    end

    return self
end
``` 
## <a name = "start"></a> **Start**

La función **start** nos sirve para obtener variables relativas por ejemplo a otros componentes que contiene nuestra entidad o
cualquier otra del juego. Recibe dos parámetros: **_self** que es la tabla que creamos en el método instatiate y que contenía informacion y **lua**. Este lua es una referencia a nuestro LUAManager del motor, gracias al cual (y haciendo llamadas a sus métodos) podemos acceder a las entidades, managers y otros componentes del motor según necesitemos para hacer comprobaciones de qué teclas han sido pulsadas o para obtener por ejemplo el RigiBody de nuestra entidad y aplicarle una fuerza en una circunstancia concreta. Puesto que **_self** es una tabla de Lua podemos ir añadiéndole parámetros según nos convenga. Por ejemplo, podríamos coger el RigidBody de la entidad en el start y como ya contamos con la referencia en la tabla _self usarlo 
en el update sin tener que estar cogiéndolo en cada iteración del bucle.

```lua
-- ... resto de funciones de lua

default["start"] = function (_self, lua)
    --Cogemos el RigidBody
    _self.rb =  lua:getRigidBody(_self.entity) --Suponiendo que en el instantiate hemos cogido la entidad
end

default["update"] = function (_self, lua)
    --Recibe fuerza, posicion relativa al rigidbody del que ejercemos la fuerza, 
    --modo->0 normal 1 impulso
    _self.rb:addForce(Vector3(-10,0,0), Vector3(0,0,0), 1) 
                                                         
end

--... resto de funciones de lua
```
## <a name = "update"></a>**Update**

En la función **update** se implementarían el comportamiento que queremos que este componente tenga en cada iteración del bucle. Recibe de la misma forma que el **start** la tabla _self con las variables que necesite y el LUAManager. Recibe como parámetro adicional **deltaTime**, el cual almacena en **segundos** cuanto tiempo ha transcurrido desde la última iteración.

## <a name = "collision"></a> **OnCollisionEnter**, **OnCollisionStay** y **OnCollisionExit**

Tal y como se menciona anteriormente, para el correcto funcionamiento de estos métodos la entidad debe contar con un componente **RigidBody**. Dichos métodos reciben como parámetros una la tabla de lua que contiene la información propia de la entidad y una referencia a LUAManager, además de la **entidad** (no el RigidBody) con la que ha colisionado. Evidentemente para que dicha colisión ocurra, la entidad otherRB también debe contar con un componente **RigidBody**. Un ejemplo de gestión de colisiones mediante estas funciones podría ser el siguiente:

```Lua 
meteor["onCollisionEnter"] = function(_self, lua, otherRb)
  print("OnCollisionEnter: meteor")
  --Obtenemos el grupo de colisiones al que pertenece la entidad 
  local group = lua:getRigidbody(otherRb):getGroup()

  if group == 1 then 
        lua:changeScene("gameOver")
  else 
        lua:getCurrentScene():destroyEntity(_self.entity)
  end 
end
```

# <a name = "motor"></a>Cómo trabajar en LUA con clases del motor

Se pueden acceder a determinados componentes o sistemas de nuestro motor desde Lua. Para ello hemos definido una lista de funciones y clases que podemos utilizar. 
 
## Índice : 

- 1 . [Vector3](#vector3)
- 2 . [Entity](#entity)
- 3 . [Componentes](#component)
    - 3.1 [Transform](#transform)
    - 3.2 [RigidBody](#rigidBody)
    - 3.3 [Mesh](#mesh)
    - 3.4 [Camera](#camera)
    - 3.5 [Plane](#plane)
    - 3.6 [Light](#light)
    - 3.7 [UIButton](#uibutton)
    - 3.8 [UILabel](#uilabel)
    - 3.9 [LUAComponent](#luacomponent)
- 4 . [Scene](#scene)
- 5 . [OgreContext](#ogrecontext)
- 6 . [InputSystem](#beginRender)
- 7 . [Otros métodos](#otros)

## <a name = "vector3"></a> Relacionadas con la clase Vector3
```Lua
--Construir un Vector 3
local pos = Vector3(0,1,30)

--Acceder a las componentes x, y, z del vector
local x  = pos.x
local y  = pos.y
local z  = pos.z

--Para realizar cualquier operacion de suma/resta/multiplicación/división hay que crearse un nuevo Vector3 y realizar
--las operaciones por coordenadas del vector
local sum = Vector3(pos.x, pos.y +10, pos.z +600)

--Normalizar un vector, devuelve como resultado la magnitud de dicho vector antes de ser normalizado
local mag = sum.normalize()
```

## <a name = "entity"></a>Relacionadas con la clase Entity
```Lua
--devuelve la entidad cuyo nombre es el que viene definido en los parámetros
_self.entity = lua:getEntity("nombreDeLaEntidad") 

--Llamada al metodo start de la entidad (para llamar al metodo setUP todos los componentes)
_self.entity:start()

--Coger el nombre asociado a la entidad
local name = _self.entity:getName()
``` 

## <a name = "component"></a>Relacionadas con la clase Component
Puesto que con [**LUABrigde**](https://github.com/kunitoki/LuaBridge3), la librería auxiliar que utiliza el motor para gestionar LUA, se puede definir  herencia entre las clases de LUA que queramos utilizar.

Esto lo hemos aplicado para poder acceder a determinados métodos de la clase **Component** desde todas las clases que heredan de esta.

```LUA 
--Obtenemos el transform de la entidad
local tr = lua:getTransform(_self.entity)

--Métodos de la clase Component que se pueden llamar desde
--cualquier clase que herede de esta

--Comprobar si el componente está activo
local compActive = tr:isActive()

--Devuelve la entidad asociada a este componente
local ent = tr:getEntity()
```

## <a name = "transform"></a> Relacionadas con el componente Transform
```Lua
-- devuelve el componente transform asociado a la entidad
local tr = lua:getTransform(_self.entity)

--Devuelve un Vector3 con la posicion del Transform
local pos = tr:getPosition()

--Devuelve un Vector3 con la rotacion del Transform
local rot = tr:getRotation()

--Devuelve un Vector3 con las dimensiones del Transform
local scale = tr:getDimensions()

--Cambiar la posicion del transform
tr:setPosition(Vector3(0,0,0))

--Cambiar la rotacion del transform
tr:setRotation(Vector3(0,0,0))

--Cambiar las dimensiones del transform
tr:setDimension(Vector3(1,1,1))
```

## <a name = "rigidBody"></a>Relacionadas con el componente Rigidbody
```Lua
-- devuelve el componente rigidbody asociado a la entidad
local rb = lua:getRigidbody(_self.entity) 

--Settea la posicion del rigidBody en la posicion 0,0,0 para la gestion física
rb:setPosition(Vector3(0,0,0)) 

--Aplica una fuerza al rb
--params: fuerza, posicion relativa, modo (0 normal, 1 impulso)
rb:addForce1(Vector3(0,10,0), Vector3(0,0,0), 0)

--Cambia la gravedad con la que se ve afectado este cuerpo
rb:setGravity(Vector3(0,-10,0))

--Marcar el objeto como Trigger o no
rb:setTrigger(true)

--Comprobar si el objeto es Trigger o no
local isTrigger = rb:isTrigger()

--RigidBody cinemático
rb:setKinematic(true)

--Comprobar si el rigidbody es cinemático
local isKinematic = rb:isKinematic()

--RigidBody estático
rb:setStatic(true)

--Comprobar si el rigidbody es estático
local isStatic = rb:isStatic()

--Definir la velocidad lineal del rigidbody
rb:setLinearVelocity(Vector3(10,0,0))

--Coger la velocidad lineal del rigidbody
local vel = rb:getLinearVelocity()

--Detectar colisiones con un objeto especifico
local collision = rb:onCollisionEnter("idDelObjetoAComprobarColision")

--Devuelve el grupo de colisiones al que pertenece el rb
local group = rb:getGroup()

--Devuelve la máscara de colisiones del rigidbody 
--es decir, con que otros grupos colisionará
local mask = rb:getMask()

--Permitir solo el movimiento del rigidbody en los
--ejes que se pasen como parámetro
rb:setLinearFactor(Vector3(0,1,0)) --Solo eje Y

--Permitir solo la rotación del rigidbody en los
--ejes que se pasen como parámetro
rb:setAngularFactor(Vector3(1,0,0))

```

## <a name = "mesh"></a> Relacionada con el componente Mesh
```LUA 
-- devuelve el componente con maya de esta entidad
local mesh = lua:getMesh(_self.entity)

--metodo para desactivar/activar el componente y su nodo
mesh:setActive(false)

--Cambiar el material asociado a la maya
mesh:setMaterial("nombreMaterial")
```

## <a name = "camera"></a> Relacionados con el componente Camera
```LUA 
-- devuelve el componente cámara asociado a la entidad
local camera = lua:getCamera(_self.entity)

--Desplazar la cámara 
camera:setCameraPos(Vector3(2,0,0))

--Obtener la posición local de la cámara en relación a su posición en el transform
local camPos = camera:getCameraPos()

--Cambiar la dirección hacia la que está mirando la cámara
camera:setCameraDir(Vector3(-50,0,0))

--Cambiar el color del viewport asociado a la cámara
camera:setBackgroundColor(Vector3(1.0,0,0), 0.5)

--SOLO SE RENDERIZA LO QUE SE ENCUENTRE EN ESTOS 2 PLANOS
--Cambiar la distancia a la que se encuentra el plano cercano
camera:setNearClipDistance(1)

--Cambiar la distancia a la que se encuentra el plano lejano
camera:setFarClipDistance(1000)

--Dada una posicion, proyectamos dicha posicion en la pantalla para obtener sus coordenadas en la ventana en forma de Vector3
local screenPos = camera:getScreenCoordinates(lua:getTransform(lua:getEntity("Player")):getPosition())

```

## <a name = "plane"></a> Relacionadas con el componente Plane
```LUA
-- devuelve el componente plano asociado a la entidad
local plane = lua:getPlane(_self.entity) 

--Cambiar el material asociado al plano
plane:setMaterial("NombreDelMaterial")

```

## <a name = "light"></a> Relacionados con el componente Light
```LUA 
--devuelve el componente luz asociado a la entidad
local light = lua:getLight(_self.entity) 

--Encender la luz
light:turnOn()

--Apagar la luz
light:turnOff()

--Cambiar el color de la luz
lua:setColor(Vector3(1.0, 0, 0))

--Cambiar la intensidad de la luz (valores entre 0 y 1)
lua:setLightPower(0.5)

--Determinar si esta luz produce sombras o no
lua:setCastShadow(true)
```

## <a name = "uibutton"></a> Relacionados con el componente UIButton
```LUA
--Devuelve el componente UIButton asociado a la entidad
local UIButton = lua:getUIButton(_self.entity)

--Devuelve un booleano diciendo si ha sido pulsado este boton o no
local isPressed = UIButton:getButtonPressed()

--Metodo a invocar cuando el boton ha sido pulsado
UIButton:buttonWasPressed()

--Metodo a invocar cuando se suelta el boton
UIButton:buttonNotPressed()

--Cambiar el texto del boton
UIButton:setText("nuevoTexto")
```

## <a name = "uilabel"></a> Relacionados con el componente UIButton
```Lua
--Devuelve el componente UILabel asociado a la entidad
local UILabel = lua:getUILabel(_self.entity)

--Cambiar el texto a la label
UILabel:setText("nuevoTexto")
```
## <a name = "luacomponent"></a> Relacionados con el componente LuaComponent
```Lua
--Devuelve una referencia a la tabla de "datos" del 
--componente "health" asociado a esta entidad
local health = lua:getLuaSelf(_self.entity, "health")

--Si dicha tabla "health" tuviese una funcion "recieveDamage"
--podriamos llamarla de la siguiente forma
-- (recieveDamage devuelve true cuando la vida del jugador es menor que 0)
if health.recieveDamage(30) then
    lua:getCurrentScene():destroyEntity(_self.entity)
end

```

## <a name = "scene"></a> Relacionados con la clase Scene
```LUA 
--obtener la escena actual en ejecución
local currentScene = lua:getCurrentScene() 

--Cambiar de escena
lua:changeScene("nombreDeLaEscena")

--Limpiar la escena, borrando todas sus entidades, componentes, etc.
currentScene:clean()

--Añadir una entidad que hemos creado a la escena
local newEnt = lua:instantiate("nombreDelPrefab") 
currentScene:addEntity(newEnt)

--Cambiar el nombre de la escena
currentScene:setName("NuevoNombre")

--Obtener el nombre de la escena
local sceneName = currentScene:getName()

--Obtener una entidad de la escena en base a su nombre
local player = currentScene:getEntity("Player")

--Destruir una entidad de la escena (pasando dicha entidad como parámetro)
currentScene:destroyEntity(player)

--Destruir una entidad de la escena (pasando el nombre de la entidad como parámetro)
currentScene:destroyEntityByName("Player")

```
## <a name = "ogrecontext"></a> Relacionados con OgreContext
``` LUA
--devuelve ogreContext
local OgreContext = lua:getOgreContext()

--Obtener el ancho de la pantalla (int)
local ancho = OgreContext:getWindowWidth()

--Obtener el alto de la pantalla (int)
local alto = OgreContext:getWindowHeight()

--Cambiar el skyplane de la escena
local distZ = -70
local ancho = 10
local alto = 10
local curvaturaSkyplane = 4.0
OgreContext:setSkyPlane("nombreSkyplaneMateria"´, distZ, ancho, alto, curvaturaSkyplane )

--Cambiar el factor de Scroll de un material concreto
local scrollX = -0.1
local scrollY = 0.5
OgreContext:changeMaterialScroll("nombreMaterial", scrollX, scrollY)
```
## <a name = "inputsystem"></a> Relacionados con el InputSystem
Para facilitar el uso de esta clase, facilitamos un script de lua llamado keycode.lua con el siguiente contenido:

```LUA
-- Almacena las teclas que vayamos a usar para el input
-- Para anyadir una tecla nueva hay que buscar en el archivo  SDL_scancode.h
Keycode = {
    A = 4,
    D = 7,
    S = 22,
    W = 26,
    Return = 40,
    Escape = 41,
    SpaceBar = 44
}

-- Botones del raton
MouseButton = {Left = 1, Right = 2, Middle = 3} 
```

Para usarlo en cualquiera de nuestros scripts, es necesario añadir la siguiente línea: 

```LUA 
assert(loadfile "LuaScripts/keycode.lua")()
```

Y finalmente, los métodos que podemos invocar desde LUA para controlar el input
```LUA 
--Obtener una referencia al inputSystem
local input = lua:getInputManager()

--Comprobar si la tecla A ha sido pulsada
local keyPressed = input:keyPressed(Keycode.A)

--Comprobar si la tecla del ratón que pasas por parámetros ha sido pulsada 
local mouseButtonPressed = input:mouseButtonPressed(MouseButton.Left)

--Obtener la coordenada X del ratón en la ventana
local mouseX = input:getMouseX()

--Obtener la coordenada Y del ratón en la ventana
local mouseY = input:getMouseY()

--Devuelve el tiempo desde el que 
local time = input:getTicks()

```

## <a name = "otros"></a> Otros métodos
```Lua
--instancia una entidad definida en un prefab y la devuelve
local newEntity = lua:instantiate("nombreDelPrefab") 

--devuelve la clase de lua (script) 
local luaComponent = lua:getLuaClass("nombreDeLaClase") 

--Para cerrar la aplicacion
lua:closeApp()

--Cambiar la musica del juego
lua:setMusic("rutaCancion")
```