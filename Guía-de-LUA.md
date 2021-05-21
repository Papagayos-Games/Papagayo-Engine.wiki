# Instrucciones de uso

Bienvenido al manual de uso de LUA de **Papagayo Engine**. En esta guía trataremos los siguientes puntos:

- Cómo crear una clase con LUA y cómo añadirla a una entidad del juego
- Cómo trabajar en LUA con clases del motor

## Cómo crear una clase en LUA  y cómo añadirla a una entidad del juego

Las clases de LUA que procesa nuestro motor deben de seguir el siguiente convenio: 

- Una tabla local de LUA que tendrá como nombre el comportamiento de esta clase (**local default = {}**). Al final haremos un return 
de dicha tabla una vez hayamos añadido todas las funciones que necesitemos.

- Mínimo 3 funciones no locales que se identificaran con los siguientes strings: **instantiate**, **start** y **update**. 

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

default["update"] = function (_self, lua)
    --Método que se llama en cada iteración del juego
end

return default
```

### **Instantiate**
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
    if p.speed ~= nil then
        self.speed = p.speed
    else
        self.speed = 1
    end

    self.entity = entity
    return self
end
``` 
### **Start**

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
    _self.rb:addForce(Vector3(-10,0,0), Vector3(0,0,0), 1) --Recibe fuerza, posicion relativa al rigidbody del que ejercemos la fuerza, 
                                                           --modo->0 normal 1 impulso
end

--... resto de funciones de lua
```
### **Update**

En la función **update** se implementarían el comportamiento que queremos que este componente tenga en cada iteración del bucle. Recibe de la misma forma que el **start** la tabla _self con las variables que necesite y el LUAManager.


## Cómo trabajar en LUA con clases del motor

Se pueden acceder a determinados componentes o sistemas de nuestro motor desde Lua. Para ello hemos definido una lista de funciones y clases que podemos utilizar en lua.

### Relacionadas con la clase entidad

```Lua

--devuelve la entidad cuyo nombre es el que viene definido en los parámetros
_self.entity = lua:getEntity("nombreDeLaEntidad") 

--Llamada al metodo start de la entidad (para llamar al metodo setUP todos los componentes)
_self.entity:start()

--Coger el nombre asociado a la entidad
local name = _self.entity:getName()

``` 

### Relacionadas con el componente Rigidbody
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
```

### Relacionadas con el componente Transform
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

``` LUA
local mesh = lua:getMesh(_self.entity) -- devuelve el componente con maya de esta entidad
local plane = lua:getPlane(_self.entity) -- devuelve el componente plano asociado a la entidad
local light = lua:getLight(_self.entity) -- devuelve el componente luz asociado a la entidad
local camera = lua:getCamera(_self.entity) -- devuelve el componente camara asociado a la entidad
local luaComponent = lua:getLuaClass("nombreDeLaClase") --devuelve la clase de lua (script) 
local newEntity = lua:instantiate("nombreDelPrefab") --instancia una entidad definida en un prefab y la devuelve
local currentScene = lua:getCurrentScene() -- obtener la escena actual en ejecucion
local UIButton = lua:getUIButton(_self.entity) -- devuelve el componente UIButton asociado a la entidad
local OgreContext = lua:getOgreContext() --devuelve ogreContext
```

### Otros métodos
```Lua
--Para cambiar de escena
lua:changeScene("nombreDeLaEscena")

--Para cerrar la aplicacion
lua:closeApp()

```




