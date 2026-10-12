[Українська](Runtime-API-12-Movement-Commands) · [Русский](RU-Runtime-API-12-Movement-Commands) · [English](EN-Runtime-API-12-Movement-Commands) · [Deutsch](DE-Runtime-API-12-Movement-Commands) · [Français](FR-Runtime-API-12-Movement-Commands) · [Italiano](IT-Runtime-API-12-Movement-Commands) · [Español](ES-Runtime-API-12-Movement-Commands) · [繁體中文](ZH-TW-Runtime-API-12-Movement-Commands) · [日本語](JA-Runtime-API-12-Movement-Commands) · [한국어](KO-Runtime-API-12-Movement-Commands)

# Tiempo de ejecución API — Comandos de movimiento

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-addstep"></a>
### [UO.AddStep](ES-UO-Topic-movement#uo-addstep)

[Movimiento](ES-UO-Topic-movement)

Agrega los valores pasados ​​a la lista de compatibilidad del mismo nombre para el tiempo de ejecución actual. Los elementos se serializan mediante |; Este es un cambio en la lista local, no una acción de juego independiente.

<a id="api-uo-cancelmove"></a>
### [UO.CancelMove](ES-UO-Topic-movement#uo-cancelmove)

[Movimiento](ES-UO-Topic-movement)

Evita un mayor movimiento a través del administrador de scripts. CancelMove llama a la misma ruta que MoveOff. Para comandos de movimiento posteriores, la resolución se puede restaurar con MoveOn().

<a id="api-uo-fixwalk"></a>
### [UO.FixWalk](ES-UO-Topic-movement#uo-fixwalk)

[Movimiento](ES-UO-Topic-movement)

Comando obsoleto para arreglar otro cliente nativo. En ClassicUO solo imprime un mensaje que indica que dicho parche no es necesario. No altera el movimiento, el habla ni los contenedores.

<a id="api-uo-getdirection"></a>
### [UO.GetDirection](ES-UO-Topic-movement#uo-getdirection)

[Movimiento](ES-UO-Topic-movement)

Devuelve la dirección (0–7) en la que mira el móvil con ObjID.

<a id="api-uo-getnextstepz"></a>
### [UO.GetNextStepZ](ES-UO-Topic-world-geometry#uo-getnextstepz)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Calcula el nivel Z esperado para el siguiente paso desde (CurrX, CurrY) en la dirección (DestX, DestY) en el mundo WorldNum, comenzando en CurrZ.

<a id="api-uo-getwalkmounttimer"></a>
### [UO.GetWalkMountTimer](ES-UO-Topic-movement#uo-getwalkmounttimer)

[Movimiento](ES-UO-Topic-movement)

Devuelve el retraso de caminata actual (en milisegundos) usado cuando el personaje está montado y caminando.

<a id="api-uo-getwalkunmounttimer"></a>
### [UO.GetWalkUnmountTimer](ES-UO-Topic-movement#uo-getwalkunmounttimer)

[Movimiento](ES-UO-Topic-movement)

Devuelve el retraso de caminata actual (en milisegundos) utilizado cuando el personaje camina.

<a id="api-uo-laststepquseddoor"></a>
### [UO.LastStepQUsedDoor](ES-UO-Topic-movement#uo-laststepquseddoor)

[Movimiento](ES-UO-Topic-movement)

When `moveOpenDoor` is enabled, `StepQ` now probes the actual ClassicUO door in the step direction and updates this state automatically before queuing the step. If no represented door is found, the normal OpenDoor fallback is still attempted but the automatic recognized-door flag remains `0`.

<a id="api-uo-massmove"></a>
### [UO.MassMove](ES-UO-Topic-items#uo-massmove)

[Objetos](ES-UO-Topic-items)

Le permite duplicar el movimiento de un elemento de referencia con muchos del mismo tipo.

<a id="api-uo-masspricemove"></a>
### [UO.MassPriceMove](ES-UO-Topic-shops-vendors#uo-masspricemove)

[Tiendas y vendedores](ES-UO-Topic-shops-vendors)

Para fragmentos en los que el precio de un artículo se establece en el momento en que el artículo se coloca en la bolsa del proveedor (por ejemplo, AoP, Wolfpack), puede usar el comando MassPriceMove para establecer el precio de una gran cantidad de artículos idénticos.

<a id="api-uo-move"></a>
### [UO.Move](ES-UO-Topic-movement#uo-move)

[Movimiento](ES-UO-Topic-movement)

Devuelve el estado de movimiento actual a través de IsMoving: 1 - el personaje se está moviendo, 0 - no se mueve. No acepta coordenadas y no inicia la búsqueda de ruta. Si el resultado es distinto de cero, actualiza TicksAnim. Para moverse a un punto, use MoveXY, NewMoveXY o MoveXYZ.

<a id="api-uo-movebetweentwocorners"></a>
### [UO.moveBetweenTwoCorners](ES-UO-Topic-movement-Part-2#uo-movebetweentwocorners)

[Movimiento](ES-UO-Topic-movement)

The getter returns the current flag; the setter stores true/false. The Pathfinder applies it separately from moveThroughCorner when both orthogonal side cells of a diagonal are blocked.

<a id="api-uo-moveboat"></a>
### [UO.MoveBoat](ES-UO-Topic-boats#uo-moveboat)

[Barcos](ES-UO-Topic-boats)

Controla el barco pilotado por el personaje a través del control por lotes HS (el mismo mecanismo que el control del ratón en el cliente oficial; lote 0xBF, subcomando 0x33).

<a id="api-uo-moveexitondisconnect"></a>
### [UO.moveExitOnDisconnect](ES-UO-Topic-movement-Part-2#uo-moveexitondisconnect)

[Movimiento](ES-UO-Topic-movement)

The getter returns the current bool state; the setter normalizes to 0/1. When true, the wrapper and Pathfinder abort on disconnect. When false, out-of-game processing pauses without clearing the route, allowing later continuation after reconnection if the surrounding caller remains active.

<a id="api-uo-moveheuristicmult"></a>
### [UO.moveHeuristicMult](ES-UO-Topic-movement-Part-2#uo-moveheuristicmult)

[Movimiento](ES-UO-Topic-movement)

The getter returns the configured non-negative weight; the setter clamps negative input to 0. MoveTo applies max(1,value). Optimized=true uses that weight in the A* remaining-distance cost; Optimized=false forces an effective value of 1 for that request.

<a id="api-uo-moveitem"></a>
### [UO.MoveItem](ES-UO-Topic-items-Part-2#uo-moveitem)

[Objetos](ES-UO-Topic-items)

Mueve un artículo al contenedor especificado o al suelo.

<a id="api-uo-moveitems"></a>
### [UO.MoveItems](ES-UO-Topic-items-Part-2#uo-moveitems)

[Objetos](ES-UO-Topic-items)

Mueve todos los elementos del tipo y color especificados desde el contenedor de origen al contenedor de destino.

<a id="api-uo-moveoff"></a>
### [UO.MoveOff](ES-UO-Topic-movement#uo-moveoff)

[Movimiento](ES-UO-Topic-movement)

Evita un mayor movimiento a través del administrador de scripts. CancelMove llama a la misma ruta que MoveOff. Para comandos de movimiento posteriores, la resolución se puede restaurar con MoveOn().

<a id="api-uo-moveon"></a>
### [UO.MoveOn](ES-UO-Topic-movement#uo-moveon)

[Movimiento](ES-UO-Topic-movement)

Permite el movimiento a través del administrador de scripts del cliente. No establece una ruta y no envía al personaje a un punto.

<a id="api-uo-moverstop"></a>
### [UO.MoverStop](ES-UO-Topic-movement#uo-moverstop)

[Movimiento](ES-UO-Topic-movement)

Detiene la búsqueda de ruta/movimiento del cliente actual a través de StopMoving. No establece una nueva meta.

<a id="api-uo-moveturncost"></a>
### [UO.moveTurnCost](ES-UO-Topic-movement-Part-2#uo-moveturncost)

[Movimiento](ES-UO-Topic-movement)

The getter returns the stored non-negative cost; the setter clamps negative input to 0. Scripted A* adds this cost whenever a candidate route changes direction after the first step, preferring straighter routes as the value grows.

<a id="api-uo-movexy"></a>
### [UO.MoveXY](ES-UO-Topic-movement#uo-movexy)

[Movimiento](ES-UO-Topic-movement)

Mueve el personaje a Xdst,Ydst con la altura actual y la tolerancia de precisión. Devuelve 1 solo cuando se alcanza la tolerancia final; en caso contrario, 0. Optimizado incluye verificar las siguientes cuatro celdas de la ruta; sin él, se marca el más cercano. Se utiliza un A* precalculado con la reprogramación cuando cambian los obstáculos. La precisión está limitada a las celdas 0–20. La ejecución se convierte en un valor booleano. Este es un mecanismo independiente de los controles deslizantes de rastreo manual del mouse.

<a id="api-uo-movexyz"></a>
### [UO.MoveXYZ](ES-UO-Topic-movement#uo-movexyz)

[Movimiento](ES-UO-Topic-movement)

Se mueve a un punto 3D x,y,z. accuracyXY — tolerancia horizontal (0–20), accuracyZ — tolerancia vertical (0–255), en funcionamiento: modo en ejecución. Devuelve 1 solo si se alcanzan ambas tolerancias. En formularios extendidos, el tiempo de espera se especifica en ms, maxSteps limita el número de pasos; 0 significa que no hay restricciones adicionales. Los avoidMobiles/openDoors omitidos se heredan del tiempo de ejecución.

<a id="api-uo-pmove"></a>
### [UO.PMove](ES-UO-Topic-movement-Part-2#uo-pmove)

[Movimiento](ES-UO-Topic-movement)

Movimiento secuencial heredado a x,y: elige la dirección, da un paso y espera 75 ms, repitiendo hasta alcanzar el punto o 30 segundos. No utiliza A* completo. La forma de tres argumentos acepta z, pero la implementación actual no la usa. Para tener en cuenta alturas y obstáculos, utilice MoveXYZ.

<a id="api-uo-predicteddirection"></a>
### [UO.PredictedDirection](ES-UO-Topic-movement-Part-2#uo-predicteddirection)

[Movimiento](ES-UO-Topic-movement)

Devuelve la dirección prevista del personaje en función de la ruta de movimiento actual.

<a id="api-uo-removeearrings"></a>
### [UO.RemoveEarrings](ES-UO-Topic-character-Part-4#uo-removeearrings)

[Personaje](ES-UO-Topic-character)

Quitar aretes

<a id="api-uo-removefigure"></a>
### [UO.RemoveFigure](ES-UO-Topic-client-ui#uo-removefigure)

[Client UI](ES-UO-Topic-client-ui)

Removes the corresponding client-side overlay from `WorldMapGump` and from C# runtime figure state.

<a id="api-uo-removefromparty"></a>
### [UO.RemoveFromParty](ES-UO-Topic-party#uo-removefromparty)

[Grupo](ES-UO-Topic-party)

Envía una solicitud para excluir el móvil especificado del grupo (parte).

<a id="api-uo-removehat"></a>
### [UO.RemoveHat](ES-UO-Topic-character-Part-4#uo-removehat)

[Personaje](ES-UO-Topic-character)

Elimina un elemento de la capa Sombrero mediante Unequip. El resultado depende de la disponibilidad del artículo y del permiso del servidor para la operación.

<a id="api-uo-removeneckless"></a>
### [UO.RemoveNeckless](ES-UO-Topic-character-Part-4#uo-removeneckless)

[Personaje](ES-UO-Topic-character)

Quitar el collar

<a id="api-uo-removering"></a>
### [UO.RemoveRing](ES-UO-Topic-character-Part-4#uo-removering)

[Personaje](ES-UO-Topic-character)

Elimina un elemento de la capa Anillo mediante Unequip.

<a id="api-uo-removeuserstatic"></a>
### [UO.RemoveUserStatic](ES-UO-Topic-world-geometry-Part-2#uo-removeuserstatic)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Elimina un objeto estático personalizado por su ID de los datos del mapa local.

<a id="api-uo-specmove"></a>
### [UO.Specmove](ES-UO-Topic-combat#uo-specmove)

[Combate](ES-UO-Topic-combat)

Envía un paso: dirección normalizada por AND 7, la ejecución opcional permite la ejecución. Esto no es construir una ruta a coordenadas.

<a id="api-uo-step"></a>
### [UO.Step](ES-UO-Topic-movement-Part-2#uo-step)

[Movimiento](ES-UO-Topic-movement)

Queues the movement request and waits for the ACK/DENY associated with that exact sequence, returning the runtime movement result code.

<a id="api-uo-stepq"></a>
### [UO.StepQ](ES-UO-Topic-movement-Part-2#uo-stepq)

[Movimiento](ES-UO-Topic-movement)

Queues one movement request through PlayerMobile.Walker and returns the real walk sequence/request identifier without waiting for acknowledgement.

<a id="api-uo-stopboat"></a>
### [UO.StopBoat](ES-UO-Topic-boats#uo-stopboat)

[Barcos](ES-UO-Topic-boats)

Detiene el barco que conduce el personaje.
