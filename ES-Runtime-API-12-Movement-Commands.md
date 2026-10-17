[Українська](Runtime-API-12-Movement-Commands) · [Русский](RU-Runtime-API-12-Movement-Commands) · [English](EN-Runtime-API-12-Movement-Commands) · [Deutsch](DE-Runtime-API-12-Movement-Commands) · [Français](FR-Runtime-API-12-Movement-Commands) · [Italiano](IT-Runtime-API-12-Movement-Commands) · [Español](ES-Runtime-API-12-Movement-Commands) · [繁體中文](ZH-TW-Runtime-API-12-Movement-Commands) · [日本語](JA-Runtime-API-12-Movement-Commands) · [한국어](KO-Runtime-API-12-Movement-Commands)

# Tiempo de ejecución API — Comandos de movimiento

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-addstep"></a>
### [UO.AddStep](ES-UO-Topic-movement#uo-addstep)

[Movimiento](ES-UO-Topic-movement)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-cancelmove"></a>
### [UO.CancelMove](ES-UO-Topic-movement#uo-cancelmove)

[Movimiento](ES-UO-Topic-movement)

Desactiva permitir un mayor movimiento por parte del script a través de MoveOff.


<a id="api-uo-fixwalk"></a>
### [UO.FixWalk](ES-UO-Topic-movement#uo-fixwalk)

[Movimiento](ES-UO-Topic-movement)

Imprime un aviso de que ClassicUO no requiere el parche de cliente nativo heredado FixWalk.


<a id="api-uo-getdirection"></a>
### [UO.GetDirection](ES-UO-Topic-movement#uo-getdirection)

[Movimiento](ES-UO-Topic-movement)

Lee la dirección del carácter del modelo del cliente.


<a id="api-uo-getnextstepz"></a>
### [UO.GetNextStepZ](ES-UO-Topic-world-geometry#uo-getnextstepz)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Calcula la altura estimada del siguiente paso en la dirección especificada.


<a id="api-uo-getwalkmounttimer"></a>
### [UO.GetWalkMountTimer](ES-UO-Topic-movement#uo-getwalkmounttimer)

[Movimiento](ES-UO-Topic-movement)

Muestra el intervalo configurado de un paso de marcha a caballo en milisegundos. Útil para comprobar el modo, estimar el tiempo y guardar la configuración antes de reducir la velocidad temporalmente.


<a id="api-uo-getwalkunmounttimer"></a>
### [UO.GetWalkUnmountTimer](ES-UO-Topic-movement#uo-getwalkunmounttimer)

[Movimiento](ES-UO-Topic-movement)

Muestra el intervalo configurado de un paso de caminata en milisegundos. Útil para comprobar el modo, estimar el tiempo y guardar la configuración antes de reducir la velocidad temporalmente.


<a id="api-uo-laststepquseddoor"></a>
### [UO.LastStepQUsedDoor](ES-UO-Topic-movement#uo-laststepquseddoor)

[Movimiento](ES-UO-Topic-movement)

Lee o cambia manualmente el indicador de intento de apertura de puerta del último comando StepQ.


<a id="api-uo-massmove"></a>
### [UO.MassMove](ES-UO-Topic-items#uo-massmove)

[Objetos](ES-UO-Topic-items)

Permite una transferencia masiva única de artículos del tipo seleccionado. Después de Activar MassMove, arrastre un elemento adecuado con el mouse: a partir de él se determina el contenedor de origen. Otros elementos de este tipo de la misma fuente siguen automáticamente. El tercer parámetro es TYPE/Gráfico, no el ID del elemento. Todos los formularios incluyen espera de la primera transferencia manual; el destino explícito especifica adónde irá.


<a id="api-uo-masspricemove"></a>
### [UO.MassPriceMove](ES-UO-Topic-shops-vendors#uo-masspricemove)

[Tiendas y vendedores](ES-UO-Topic-shops-vendors)

Permite la transferencia masiva de artículos de un TYPE con precios automáticos en el inventario de su proveedor. La fuente está determinada por la primera transferencia manual. Cada pila se transfiere en su totalidad y se considera un artículo; Después de su solicitud de precio, el cliente responde y sólo entonces continúa la cola.


<a id="api-uo-move"></a>
### [UO.Move](ES-UO-Topic-movement#uo-move)

[Movimiento](ES-UO-Topic-movement)

Lee si hay una ruta automática o pasos de personajes que aún no se han completado.


<a id="api-uo-movebetweentwocorners"></a>
### [UO.moveBetweenTwoCorners](ES-UO-Topic-movement-Part-2#uo-movebetweentwocorners)

[Movimiento](ES-UO-Topic-movement)

Resolución diagonal con dos cuadrados laterales bloqueados.


<a id="api-uo-moveboat"></a>
### [UO.MoveBoat](ES-UO-Topic-boats#uo-moveboat)

[Barcos](ES-UO-Topic-boats)

Solicita la dirección y velocidad del barco.


<a id="api-uo-moveexitondisconnect"></a>
### [UO.moveExitOnDisconnect](ES-UO-Topic-movement-Part-2#uo-moveexitondisconnect)

[Movimiento](ES-UO-Topic-movement)

Detener/rechazar el movimiento cuando se desconecta la conexión.


<a id="api-uo-moveheuristicmult"></a>
### [UO.moveHeuristicMult](ES-UO-Topic-movement-Part-2#uo-moveheuristicmult)

[Movimiento](ES-UO-Topic-movement)

Multiplicador heurístico de Pathfinder como porcentaje.


<a id="api-uo-moveitem"></a>
### [UO.MoveItem](ES-UO-Topic-items-Part-2#uo-moveitem)

[Objetos](ES-UO-Topic-items)

Transporta un artículo/pila específico mediante serial: capturado y arrojado a un contenedor o al suelo.


<a id="api-uo-moveitems"></a>
### [UO.MoveItems](ES-UO-Topic-items-Part-2#uo-moveitems)

[Objetos](ES-UO-Topic-items)

Transfiere todos los artículos adecuados directamente de un contenedor a otro o al suelo. Los elementos se seleccionan mediante graphic y hue; cada pila se transfiere por completo. Se trata de cargar cosas, no de caminar con personajes o de activar interactivamente MassMove.


<a id="api-uo-moveoff"></a>
### [UO.MoveOff](ES-UO-Topic-movement#uo-moveoff)

[Movimiento](ES-UO-Topic-movement)

Desactiva los pasos clave compatibles con PMove.


<a id="api-uo-moveon"></a>
### [UO.MoveOn](ES-UO-Topic-movement#uo-moveon)

[Movimiento](ES-UO-Topic-movement)

Habilita pasos clave PMove compatibles.


<a id="api-uo-moverstop"></a>
### [UO.MoverStop](ES-UO-Topic-movement#uo-moverstop)

[Movimiento](ES-UO-Topic-movement)

Detiene la ruta automática de Pathfinder.


<a id="api-uo-moveturncost"></a>
### [UO.moveTurnCost](ES-UO-Topic-movement-Part-2#uo-moveturncost)

[Movimiento](ES-UO-Topic-movement)

Costo adicional de cambiar de dirección al encontrar un camino.


<a id="api-uo-movexy"></a>
### [UO.MoveXY](ES-UO-Topic-movement#uo-movexy)

[Movimiento](ES-UO-Topic-movement)

Mueve el personaje a X/Y con cinco parámetros requeridos y espera el resultado.


<a id="api-uo-movexyz"></a>
### [UO.MoveXYZ](ES-UO-Topic-movement#uo-movexyz)

[Movimiento](ES-UO-Topic-movement)

Mueve el personaje a un punto del mundo con tolerancias horizontales y verticales separadas.


<a id="api-uo-pmove"></a>
### [UO.PMove](ES-UO-Topic-movement-Part-2#uo-pmove)

[Movimiento](ES-UO-Topic-movement)

Comando de movimiento compatible a X/Y mediante pasos clave separados con un límite de 30 segundos.


<a id="api-uo-predicteddirection"></a>
### [UO.PredictedDirection](ES-UO-Topic-movement-Part-2#uo-predicteddirection)

[Movimiento](ES-UO-Topic-movement)

Lee el lado de la dirección prevista después de los pasos ya en cola del personaje.


<a id="api-uo-removeearrings"></a>
### [UO.RemoveEarrings](ES-UO-Topic-character-Part-4#uo-removeearrings)

[Personaje](ES-UO-Topic-character)

Solicita la eliminación de un elemento de la capa Oreja.


<a id="api-uo-removefigure"></a>
### [UO.RemoveFigure](ES-UO-Topic-client-ui#uo-removefigure)

[Client UI](ES-UO-Topic-client-ui)

Elimina una figura del mapa local por su ID.


<a id="api-uo-removefromparty"></a>
### [UO.RemoveFromParty](ES-UO-Topic-party#uo-removefromparty)

[Grupo](ES-UO-Topic-party)

Solicita la eliminación de un miembro del grupo vía serial.


<a id="api-uo-removehat"></a>
### [UO.RemoveHat](ES-UO-Topic-character-Part-4#uo-removehat)

[Personaje](ES-UO-Topic-character)

Solicita la eliminación de un elemento de la capa Hat.


<a id="api-uo-removeneckless"></a>
### [UO.RemoveNeckless](ES-UO-Topic-character-Part-4#uo-removeneckless)

[Personaje](ES-UO-Topic-character)

Solicita que se elimine un elemento de la capa Cuello.


<a id="api-uo-removering"></a>
### [UO.RemoveRing](ES-UO-Topic-character-Part-4#uo-removering)

[Personaje](ES-UO-Topic-character)

Solicita la eliminación de un elemento de la capa Anillo.


<a id="api-uo-removeuserstatic"></a>
### [UO.RemoveUserStatic](ES-UO-Topic-world-geometry-Part-2#uo-removeuserstatic)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Elimina el registro estático del usuario en ID.


<a id="api-uo-specmove"></a>
### [UO.Specmove](ES-UO-Topic-combat#uo-specmove)

[Combate](ES-UO-Topic-combat)

Envía una solicitud de un paso directamente al puente.


<a id="api-uo-step"></a>
### [UO.Step](ES-UO-Topic-movement-Part-2#uo-step)

[Movimiento](ES-UO-Topic-movement)

Solicita un solo paso/rotación y, si se envió un paso, espera la confirmación del servidor.


<a id="api-uo-stepq"></a>
### [UO.StepQ](ES-UO-Topic-movement-Part-2#uo-stepq)

[Movimiento](ES-UO-Topic-movement)

Solicita un paso en la cola; el formulario adicional podrá esperar a que la cola quede libre y confirmada.


<a id="api-uo-stopboat"></a>
### [UO.StopBoat](ES-UO-Topic-boats#uo-stopboat)

[Barcos](ES-UO-Topic-boats)

Solicita al barco que deje de moverse.

[UO.LimitMove](ES-API-UO-LimitMove) — Límite de distancia de movimiento. UO.LimitMove controla la distancia al destino: 2000 por defecto, cero sin límite. No hay límites ocultos de 4096 pasos/nodos o 10000 nodos. El trabajo se divide en partes cancelables. GetPathArray respeta el umbral de resistencia moveThroughNPC y moveOpenDoor.
