# UO.NewMoveXY

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Mueve el personaje a X/Y, espera el final y comprueba el logro del objetivo; admite restricciones adicionales y callback.

## Sintaxis exacta

```text
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any, avoidMobiles:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any, avoidMobiles:Any, openDoors:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any, avoidMobiles:Any, openDoors:Any, stopOnStuck:Any) -> Integer
```

## Parámetros

- `Xdst` — Coordenada mundial de destino X, 0..65535. Esto no es serial ni una posición dentro de un gump.
- `x` — Coordenada mundial de destino X, 0..65535. Esto no es serial ni una posición dentro de un gump.
- `Ydst` — Coordenada mundial de destino Y, 0..65535.
- `y` — Coordenada mundial de destino Y, 0..65535.
- `Optimized` — TRUE: modo normal de buscar y comprobar el camino a seguir; FALSE: heurística reducida y verificación del paso más cercano. FALSE no desactiva la evitación de obstáculos.
- `Accuracy` — Tolerancia para X y Y en celdas: ambas desviaciones deben encajar dentro de ella. El valor está limitado al rango 0..20; 0 requiere X/Y exactos.
- `Running` — TRUE/1 - ejecutar solicitud, FALSE/0 - paso. Persisten los retrasos en el movimiento del servidor; No es un multiplicador de velocidad.
- `StepCallback` — Opcional SUB/nombre de función como una cadena. Recibe x,y,z reales como tres Integer después de un cambio de posición notado; Puedes realizar aritmética inmediatamente con ellos. 0 o una cadena vacía desconecta la llamada. Unit o un resultado numérico distinto de cero continúa moviéndose; 0 se detiene. Otro número distinto de cero en lugar de un nombre es un error.
- `timeout` — Límite de tiempo de espera opcional en milisegundos; un argumento faltante, 0, y un valor negativo indican la ausencia de este límite adicional.
- `maxSteps` — Un límite opcional en los cambios de posición observados, no en los paquetes de red. 0/negativo/ausente - sin este límite. Puede haber varios pasos entre encuestas, por lo que este no es un contador de celdas preciso.
- `maxDistance` — Un límite opcional en la distancia inicial max(abs(dx),abs(dy)) hasta el objetivo. 0/ausencia lo desactiva. Esta no es la desviación permitida durante el recorrido ni la longitud del camino encontrado.
- `AccuracyZ` — Tolerancia de altura: abs (Z real - Z requerido), limitada por 0..255. El cero requiere una altitud precisa; 255 esencialmente desactiva la limitación de Z. Para NewMoveXY, el Z objetivo es igual al Z del personaje cuando se invoca; La tolerancia predeterminada es 255.
- `avoidMobiles` — Bandera opcional: TRUE prohíbe pasar por caracteres contados; FALSE permite el intento. Sin argumento, se utiliza moveThroughNPC. El servidor aún puede denegar el acceso.
- `openDoors` — Bandera opcional para abrir puertas en el camino. Sin argumento, se utiliza moveOpenDoor; TRUE no proporciona acceso a puertas cerradas.
- `stopOnStuck` — TRUE finaliza el movimiento con 0 si después de planificar aproximadamente 1000 más X/Y/Z no han cambiado. Las partes de búsqueda activa y recálculo reinician este temporizador; El timeout separado continúa funcionando. Predeterminado FALSE.

## Devuelve

Integer 1: al final de la verificación, el personaje se encuentra en la tolerancia dada X/Y/Z, incluso cuando ya estaba allí antes del desafío. Integer 0: coordenadas no válidas, error de lanzamiento, punto no alcanzado o condición de parada activada. Este no es el número de pasos o serial; En caso de cancelación de emergencia, el procedimiento se cancela en lugar de devolver 0 normalmente.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- La ruta completa A* se construye antes del primer paso, en porciones cortas entre actualizaciones del cliente. Cuando Optimized=TRUE se marcan las siguientes celdas 4 de la ruta; en FALSE: el paso más cercano. Se trata de una comprobación de la ruta ya calculada, y no de la distancia de toda la ruta ni de los controles deslizantes de desvío al mover el ratón.
- Una falla del servidor DenyWalk o un nuevo obstáculo solicita un nuevo cálculo desde la posición actual después de completar la cola de pasos. El número de repeticiones y la frecuencia de recálculo son limitados; La falta de camino puede terminar el movimiento con 0.
- El recorrido pertenece al procedimiento que lo inició: su parada de emergencia anula el recorrido automático restante. Si otra carrera o usuario ya ha reemplazado la ruta, cancelar el propietario anterior no afecta la nueva ruta. Los pasos ya enviados no se recuperan.
- SetBadLocation y SetBadObject se aplican como una instantánea de las prohibiciones actuales de runtime cuando se inicia la ruta. Se guardan durante su recálculo interno. Cambiar o borrar listas afecta a la siguiente ruta, en lugar de sobrescribir una que ya está en progreso.
- Después de aceptar la solicitud, la llamada espera en el hilo del script. La búsqueda inicial y el recálculo se realizan en la secuencia del juego en porciones: un máximo de expansión de nodo 32 y un presupuesto flexible de aproximadamente 1 ms por porción. Un control celular complejo o una lectura de tarjeta pueden superar este presupuesto. Entre porciones, el cliente continúa actualizándose; el límite de búsqueda total sigue siendo nodos 10000.
- timeout se cuenta después de que se acepta la solicitud e incluye partes posteriores de búsqueda y recálculo. stopOnStuck no considera que una búsqueda funcional sea un carácter estancado; Una vez finalizada la planificación, no se vuelven a tener en cuenta cambios de posición. El último 1/0 comprueba las coordenadas reales y no sólo la disponibilidad del camino.
- El resultado tiene en cuenta la posición local del cliente; La corrección posterior del servidor aún es posible. Ejecutar comandos de movimiento competitivos de diferentes rutinas cambia la ruta general del personaje.
- Las configuraciones moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost y moveBetweenTwoCorners afectan el rendimiento. avoidMobiles/openDoors explícito anula los valores correspondientes para esta llamada.
- El resultado 0 no indica la causa exacta. Verifique las coordenadas, la conexión, la resistencia y el registro; No repitas el movimiento infinitamente sin WAIT y un límite de intentos.
- El bridge real guarda identificador, instancias jugador/Pathfinder/mapa e índice de mapa. Una nueva petición, un cambio de contexto o fallo definitivo da 0; vuelve a comprobar después de leer coordenadas y del último callback. Timeout, maxSteps y callback=0 detienen solo la petición guardada, nunca una nueva ruta ajena. Blocked transitorio con recuperación activa conserva la propiedad y sigue esperando. Los bridges legacy externos sin IApiMovementOwnershipBridge mantienen su mecanismo compatible.
- El Pathfinder compartido conserva como máximo 8 exclusiones temporales de transiciones dirigidas X/Y/Z durante 2000 ms, solo a partir de pasos de desplazamiento rechazados de la petición activa. Los giros, secuencias desconocidas, resincronizaciones y peticiones antiguas o ajenas no crean esa pista. Una nueva petición externa o invalidar el contexto del mapa/jugador la borra. La búsqueda en geometría cargada intenta rodear el paso, sin conocer todos los obstáculos del servidor. Sin progreso en X/Y/Z del jugador permite hasta 8 recálculos internos, separados al menos 40 ms. La falta de una ruta completa o agotar el presupuesto termina la ruta. La tarea de coordenadas finaliza tras procesar los pasos enviados; Follow hacia un mobile puede reintentar tras su espera.

### Funciones internas: de la llamada al resultado

A continuación se muestra la cadena de clientes real. Esta es una descripción de las funciones internas de C# y no de los comandos adicionales de BASIC. Las funciones de activación de ejemplo, incluidas GoToPoint y AfterStep, se declaran en su totalidad en la sección Ejemplos.

#### 1. CompactNewMoveXY

Analiza los argumentos posicionales 5..13. Toma el objetivo Z de la posición actual, verifica el nombre callback; Los límites que faltan son 0, accuracyZ predeterminados, 255.

Transfiere valores preparados a MoveToCanonical. Este es un método interno C#; su nombre no se puede invocar como un comando UO.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactNewMoveXY`.

#### 2. MoveToCanonical

MoveToCanonical lee LastMovementRequestId tras aceptar MoveTo. IsMovementRequestCurrent comprueba identificador/contexto; recuperación activa y Completed son válidos, Blocked final/Cancelled/Invalidated no. StopMovementRequest comprueba identificador/contexto antes de StopAutoWalkIfRequestGeneration. Un objetivo ya alcanzado no crea otra petición.

El bridge real guarda identificador, instancias jugador/Pathfinder/mapa e índice de mapa. Una nueva petición, un cambio de contexto o fallo definitivo da 0; vuelve a comprobar después de leer coordenadas y del último callback. Timeout, maxSteps y callback=0 detienen solo la petición guardada, nunca una nueva ruta ajena. Blocked transitorio con recuperación activa conserva la propiedad y sigue esperando. Los bridges legacy externos sin IApiMovementOwnershipBridge mantienen su mecanismo compatible.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `MoveToCanonical`.

#### 3. MoveTo

Pasa parámetros del hilo del script al hilo del juego a través de Invoke. Crea una instantánea SetBadLocation/SetBadObject, llama a Pathfinder.WalkTo y recuerda la generación de ruta para cancelación del propietario.

Devuelve 1 si WalkTo aceptó la ruta, en caso contrario 0. Este es un resultado intermedio: el propio equipo todavía está esperando el final y comprobando el objetivo.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `MoveTo`.

#### 4. WalkTo

Acepta reglas de objetivo, tolerancia, caminar/correr, puerta/esquina/personaje, costos y prohibiciones. Rechaza el carácter faltante, la parálisis y la resistencia insuficiente. Detiene la ruta anterior, borra la búsqueda, selecciona el inicio, guarda los parámetros.

Las llamadas desde el script, la interfaz, el seguidor y la solicitud del servidor incluyen incremental: BeginPathSearch prepara la búsqueda, AdvancePathSearch realiza la primera parte. true puede indicar una búsqueda pendiente aceptada; el movimiento comienza sólo después de un viaje completo. El antiguo modo síncrono C# se conserva por compatibilidad con el PluginHost nativo.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `WalkTo`.

#### 5. ResetSearchNodes

No hay argumentos. Restablece los nodos usados, los índices de estado abierto/cerrado, la cola de prioridad, las ranuras libres y la longitud de la ruta.

No hay valor de retorno. Los objetos de nodo ya asignados se reutilizan; esto reduce las reasignaciones de memoria pero no cambia el rendimiento.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `ResetSearchNodes`.

#### 6. SetSearchStart

No hay argumentos. Obtiene GetEndPosition: la posición después de los pasos que ya están en cola y la dirección actual.

Guarda el inicio X/Y/Z/dirección y mapa. Al recalcular ProcessAutoWalk, primero espera a que la cola quede libre; Si la posición inicial o el mapa cambia entre partes, la búsqueda comienza nuevamente desde el punto actual.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `SetSearchStart`.

#### 7. FindPath

Acepta maxNodes. Wrapper compatible síncrono: llama a BeginPathSearch, luego a AdvancePathSearch hasta su finalización. Las llamadas de cliente básicas utilizan fragmentos hasta ProcessAutoWalk y no llaman a este contenedor.

true: se construye la ruta completa; false: ruta no encontrada dentro de los límites. Este modo C# puede ocupar toda la búsqueda en una sola llamada y se guarda para el contrato de complemento nativo existente.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `FindPath`.

#### 8. BeginPathSearch

Acepta maxNodes generales. Borra el indicador de resultado, crea un nodo inicial con X/Y/Z/dirección, establece la puntuación y guarda la posición de búsqueda actual.

No hay valor de retorno: el estado pasa a ser pending. Si el inicio ya está dentro de las tolerancias X/Y/Z, guarda inmediatamente la ruta de un punto y el estado de éxito. Aquí no se envían paquetes de moción.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `BeginPathSearch`.

#### 9. AdvancePathSearch

Sin argumentos: continúa la búsqueda guardada. Expande el máximo 32 del nodo hasta OpenNodes/FindCheapestNode. Después de aproximadamente 1 ms, regresa entre expansiones, dejando la cola, los padres y el nodo actual para la próxima actualización.

Al recuperar un objetivo, restaura la ruta completa a lo largo de Parent, incluido el inicio, y marca el éxito. Cuando se agota la cola o el límite total, marca un fracaso. Sale de pending hasta su finalización. El presupuesto de tiempo es flexible: la expansión y lectura actual de la geometría finaliza primero.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `AdvancePathSearch`.

#### 10. OpenNodes

Acepta el actual PathNode. Intenta ocho direcciones a través de CanWalk. Si el cheque cambia de dirección en lugar de la solicitada, dicho vecino no se agrega.

Para un vecino válido, llama a AddNodeToList; true significa que al menos un complemento no informó un desbordamiento. Esto no es una señal de que se esté logrando el objetivo final.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `OpenNodes`.

#### 11. CanWalk

Acepta la dirección y X/Y/Z a través del enlace. GetNewXY selecciona una celda adyacente; CalculateNewZ comprueba las alturas y los objetos y luego tiene en cuenta las reglas de los ángulos diagonales.

Devuelve la permeabilidad bool y puede cambiar de dirección/coordenadas. Por lo tanto, OpenNodes y ValidatePathLookahead verifican no solo true, sino también la coincidencia con la dirección y el punto requeridos.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CanWalk`.

#### 12. GetNewXY

Acepta dirección numérica, X y Y por referencia. Según la tabla de direcciones, agrega un desplazamiento de una celda.

Cambios X/Y; no envía nada al servidor y no comprueba alturas u obstáculos.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `GetNewXY`.

#### 13. CalculateNewZ

Acepta destino X/Y, origen Z por referencia y dirección. Tiene en cuenta la prohibición de celda aplicada y el modo de personaje: normal, muerto/GM, volador o caballito de mar. CalculateMinMaxZ calcula los límites de elevación, CreateItemList recopila superficies y obstáculos.

Comprueba el espacio libre y la superficie permitidos; si tiene éxito, escribe el Z apropiado y devuelve true. false significa que no se permite el pase local; el servidor puede tener reglas adicionales.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CalculateNewZ`.

#### 14. CalculateMinMaxZ

Obtiene los límites de altura de referencia, las coordenadas/altura, la dirección y el modo de movimiento. A partir de la celda inicial, superficies y puentes, aclara los límites superior e inferior del escalón.

Devuelve el límite superior calculado y actualiza los argumentos minZ/maxZ; si no hay geometría de origen, devuelve 0. Este es un cálculo de geometría auxiliar, no un número de piso ni un comando de movimiento ya preparado.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CalculateMinMaxZ`.

#### 15. CreateItemList

Obtiene la lista reutilizable PathObject, celda y modo de movimiento. Recoge elementos/personajes terrestres, estáticos y cargados con banderas de altura y paso, superficie, puente y diagonal.

false: la celda de origen no se obtuvo del mapa; true: la recopilación está completa, el contenido de la lista se verifica por separado. Los filtros dependen de las banderas de caracteres, tiledata, configuraciones de paso y aperturas de puertas; la función no carga todo el mundo de servidores desconocido.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CreateItemList`.

#### 16. NodeKey

Recibe X/Y/Z y dirección. Genera una clave de estado para un diccionario y un conjunto.

Si el precio del giro es distinto de cero, gira en la dirección; de lo contrario, la dirección de la clave es 0. De esta manera, no se combinan por error coordenadas idénticas con diferentes penalizaciones de rotación futura.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `NodeKey`.

#### 17. MovementCost

Obtiene el nodo principal, la nueva dirección del paso y el tipo de borde. Para scripts, el paso directo es 10, el paso diagonal es 14. Si la dirección ha cambiado, agrega moveTurnCost, limitado dentro de WalkTo a 100000.

Devuelve el costo de una ventaja. Estas son unidades de peso interno, no milisegundos, ni el número de pasos ya dados, ni la velocidad de carrera.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `MovementCost`.

#### 18. GetGoalDistCost

Obtiene un punto de candidato. dx=max(0,abs(goalX-X)-accuracy), dy=max(0,abs(goalY-Y)-accuracy). Para scripts h=(10*max(dx,dy)+4*min(dx,dy))*multiplier/100 con división entera y límite superior.

Cuando Optimized=TRUE, se toma moveHeuristicMult (predeterminado 93, mínimo 1); con FALSE, se utiliza 1. La altura se verifica al seleccionar un objetivo y la transitabilidad, en lugar de agregarse a esta heurística. Si el valor es superior a 100, ya no se garantiza el costo óptimo.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `GetGoalDistCost`.

#### 19. AddNodeToList

Obtiene el tipo de lista, la dirección, X/Y/Z, el padre y el tipo de borde. Los estados cerrados no se vuelven a agregar. Para el estado abierto, deja un costo menor g; para uno nuevo, asigna o reutiliza una ranura. Cuando está cerrado, transfiere datos a un nodo cerrado estable.

Guarda Parent y f=g+h, agrega prioridad a la cola. Devuelve el índice -1 si no hay suficiente espacio. Diccionario/conjunto reemplaza la búsqueda lineal sobre las celdas 10000.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `AddNodeToList`.

#### 20. FindCheapestNode

Recupera la prioridad mínima de la cola, omitiendo las entradas obsoletas después de que una ranura se haya devaluado o reutilizado. Comprueba el índice de estado actual.

Cierra el nodo; Sólo ahora se marca el objetivo alcanzado. Devuelve el índice de un nodo cerrado o -1. Encontrar un objetivo entre los vecinos no basta para seleccionar la mejor ruta.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `FindCheapestNode`.

#### 21. ValidatePathLookahead

Acepta índice de ruta y posición prevista X/Y/Z. Comprueba hasta 4 de las siguientes celdas en Optimized=TRUE, una en FALSE, llamando secuencialmente a CanWalk.

true - todas las direcciones marcadas y X/Y/Z coincidieron con el plan; false: necesita volver a calcularse. Se trata de probar parte de un camino ya construido, en lugar de limitar el alcance de todo el objetivo.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `ValidatePathLookahead`.

#### 22. NotifyWalkDenied

Recibe el StepInfo guardado antes de vaciar la cola. Solo un desplazamiento rechazado de la petición actual y del mismo jugador/mapa añade una transición XYZ dirigida a la lista de hasta 8 entradas durante 2000 ms. Marca _replanRequested si AutoWalking; la búsqueda y el envío se realizan después.

```csharp
if (AutoWalking)
    _replanRequested = true;
```

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `NotifyWalkDenied`.

#### 23. RebuildPathFromCurrentPosition

Rechaza la ausencia del jugador o 8 intentos sin progreso X/Y/Z. Conserva destino/reglas, reinicia la búsqueda, actualiza el inicio, incrementa el contador y espera al menos 40 ms antes del próximo recálculo. true acepta una búsqueda por bloques, no una ruta completa; false rechaza reconstruir o la búsqueda síncrona.

true acepta una búsqueda por bloques, no una ruta completa; false rechaza reconstruir o la búsqueda síncrona.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `RebuildPathFromCurrentPosition`.

#### 24. ProcessAutoWalk

Comprueba la presencia del personaje, conexión/resistencia, relevancia del inicio y mapa; Al volver a calcular, espera el final de la cola y cooldown. Realiza una parte de una búsqueda incompleta. Hasta que la ruta esté lista, no se envían pasos. Luego respeta el límite Walker, alinea el índice a GetEndPosition y llama a ValidatePathLookahead.

Cuando openDoors intenta abrir la puerta de al lado a través de TryOpenDoor, lo hace Player.Walk. Un error de paso local solicita un nuevo cálculo. El cliente llama a este procedimiento durante las actualizaciones; no genera un bucle interminable de envío de paquetes.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `ProcessAutoWalk`.

#### 25. InvokeStepCallback

Obtiene el nombre de cadena de la función de script y el X/Y/Z observado. Invoca a runtime.CallSubrutineValues con tres Integer; Las coordenadas conservan el tipo numérico, por lo que x-startX y la comparación de altura funcionan sin conversión de cadenas.

Unit o un resultado numérico distinto de cero significa continuar; 0 - detente. Se llama a Callback después de que se detecta un cambio y no se garantiza que se llame después de cada paquete de red. El código completo para AfterStep se proporciona en el comando de ejemplo.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `InvokeStepCallback`.

#### 26. StopAutoWalk

Detiene la ruta automática y la búsqueda incompleta, cambia la generación, borra parámetros, prohibiciones y el indicador de recálculo. Las actualizaciones posteriores no pueden reanudar una búsqueda cancelada.

No recuerda los pasos ya enviados al servidor. Por lo tanto, detener la solicitud no equivale a una reversión instantánea de la posición.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `StopAutoWalk`.

#### 27. StopAutoWalkIfGeneration

Obtiene el número de generación de ruta almacenado.

Detiene la ruta solo si la generación coincide. Cancelar un guión antiguo no cancela la nueva ruta del otro propietario.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `StopAutoWalkIfGeneration`.

#### 28. IsMovementRequestCurrent

MoveToCanonical lee LastMovementRequestId tras aceptar MoveTo. IsMovementRequestCurrent comprueba identificador/contexto; recuperación activa y Completed son válidos, Blocked final/Cancelled/Invalidated no. StopMovementRequest comprueba identificador/contexto antes de StopAutoWalkIfRequestGeneration. Un objetivo ya alcanzado no crea otra petición.

El bridge real guarda identificador, instancias jugador/Pathfinder/mapa e índice de mapa. Una nueva petición, un cambio de contexto o fallo definitivo da 0; vuelve a comprobar después de leer coordenadas y del último callback. Timeout, maxSteps y callback=0 detienen solo la petición guardada, nunca una nueva ruta ajena. Blocked transitorio con recuperación activa conserva la propiedad y sigue esperando. Los bridges legacy externos sin IApiMovementOwnershipBridge mantienen su mecanismo compatible.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `IsMovementRequestCurrent`.

#### 29. StopMovementRequest

MoveToCanonical lee LastMovementRequestId tras aceptar MoveTo. IsMovementRequestCurrent comprueba identificador/contexto; recuperación activa y Completed son válidos, Blocked final/Cancelled/Invalidated no. StopMovementRequest comprueba identificador/contexto antes de StopAutoWalkIfRequestGeneration. Un objetivo ya alcanzado no crea otra petición.

El bridge real guarda identificador, instancias jugador/Pathfinder/mapa e índice de mapa. Una nueva petición, un cambio de contexto o fallo definitivo da 0; vuelve a comprobar después de leer coordenadas y del último callback. Timeout, maxSteps y callback=0 detienen solo la petición guardada, nunca una nueva ruta ajena. Blocked transitorio con recuperación activa conserva la propiedad y sigue esperando. Los bridges legacy externos sin IApiMovementOwnershipBridge mantienen su mecanismo compatible.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `StopMovementRequest`.

Las optimizaciones aquí tienen un significado específico: cola de prioridad, índices de estado, reutilización de nodos, verificación de celdas cercanas y recálculo limitado. No aumentan la velocidad permitida por el servidor. Los controles deslizantes transversales para el movimiento manual del mouse son un mecanismo diferente; Optimized y moveHeuristicMult no reemplazan estos controles deslizantes.


## Ejemplos

### Pasa al siguiente punto y comprueba el resultado.

```vb
# Pasa al siguiente punto y comprueba el resultado.
#
# Mueve el personaje a X/Y, espera el final y comprueba el logro del objetivo; apoya
# restricciones adicionales y callback.
#
# Integer 1 - al final de la verificación el carácter está dentro de la tolerancia especificada X/Y/Z, incluso cuando
# Ya estaba allí antes de la llamada. Integer 0: coordenadas no válidas, error de lanzamiento, punto no alcanzado
# o una condición de parada activada. Este no es el número de pasos o serial; tras cancelación de emergencia
# el procedimiento se cancela en lugar de devolver 0 normalmente.

SUB Main()
    # x/y - objetivo mundial; Optimized=TRUE, Accuracy=0 requieren conjuntos exactos de X/Y, Running=FALSE
    # caminando.
    # ok - Integer 1 o 0, y no el número de celdas pasadas. El objetivo debe estar disponible en la versión actual.
    # mapa.

    VAR x = UO.GetX() + 3
    VAR y = UO.GetY()
    VAR ok = UO.NewMoveXY(x, y, TRUE, 0, FALSE)
    IF ok THEN
        UO.Print('Destination reached')
    ELSE
        UO.Print('Destination not reached')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- x/y - objetivo mundial; Optimized=TRUE, Accuracy=0 requieren series exactas de X/Y, Running=FALSE para caminar.
- ok - Integer 1 o 0, y no el número de celdas pasadas. El objetivo debe estar disponible en el mapa actual.

### Correr con límites de tiempo y distancia

```vb
# Correr con límites de tiempo y distancia
#
# Mueve el personaje a X/Y, espera el final y comprueba el logro del objetivo; apoya
# restricciones adicionales y callback.
#
# Integer 1 - al final de la verificación el carácter está dentro de la tolerancia especificada X/Y/Z, incluso cuando
# Ya estaba allí antes de la llamada. Integer 0: coordenadas no válidas, error de lanzamiento, punto no alcanzado
# o una condición de parada activada. Este no es el número de pasos o serial; tras cancelación de emergencia
# el procedimiento se cancela en lugar de devolver 0 normalmente.

SUB Main()
    # 1445/1690 es un ejemplo de objetivo; Accuracy=1 permite parar cerca. Running=TRUE. StepCallback=0
    # deshabilita callback.
    # timeout=5000 ms; maxSteps=100 movimientos observados; maxDistance=30 se verifica desde el original
    # puntos.
    # AccuracyZ=255 no requiere piso; avoidMobiles=TRUE, openDoors=TRUE, stopOnStuck=TRUE incluyen
    # estas condiciones.

    VAR ok = UO.NewMoveXY(1445, 1690, TRUE, 1, TRUE, 0, 5000, 100, 30, 255, TRUE, TRUE, TRUE)
    UO.Print('Move result: ' + STR(ok))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 1445/1690 es un ejemplo de objetivo; Accuracy=1 permite detenerse cerca. Running=TRUE. StepCallback=0 deshabilita callback.
- timeout=5000 ms; maxSteps=100 movimientos observados; maxDistance=30 se comprueba desde el punto de partida.
- AccuracyZ=255 no requiere piso; avoidMobiles=TRUE, openDoors=TRUE, stopOnStuck=TRUE incluyen estas condiciones.

### Pon a prueba tu resistencia en callback

```vb
# Pon a prueba tu resistencia en callback
#
# Mueve el personaje a X/Y, espera el final y comprueba el logro del objetivo; apoya
# restricciones adicionales y callback.
#
# Integer 1 - al final de la verificación el carácter está dentro de la tolerancia especificada X/Y/Z, incluso cuando
# Ya estaba allí antes de la llamada. Integer 0: coordenadas no válidas, error de lanzamiento, punto no alcanzado
# o una condición de parada activada. Este no es el número de pasos o serial; tras cancelación de emergencia
# el procedimiento se cancela en lugar de devolver 0 normalmente.

SUB AfterStep(x, y, z)
    UO.Print('Position: ' + STR(x) + ',' + STR(y) + ',' + STR(z))
    RETURN UO.Stamina > 10
END SUB

SUB Main()
    # StepCallback="AfterStep" recibe tres coordenadas. Paradas RETURN 0 en Stamina<=10
    # movimiento; un valor distinto de cero continúa.
    # timeout=5000 ms limita la espera. Se llama a Callback después de que se nota un cambio, no
    # garantizado para cada paso de la red; No hagas una larga espera ni una nueva ruta en él.

    VAR ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), TRUE, 0, FALSE, 'AfterStep', 5000)
    UO.Print('Move result: ' + STR(ok))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- StepCallback="AfterStep" recibe tres coordenadas. RETURN 0 en Stamina<=10 deja de moverse; un valor distinto de cero continúa.
- timeout=5000 ms limita la espera. Se llama a Callback después de que se detecta un cambio y no se garantiza en cada paso de la red; No hagas una larga espera ni una nueva ruta en él.

### GoToPoint: código de función auxiliar completo y Main

```vb
# GoToPoint se declara en este script; este no es un comando integrado UO.
# Copie TODO el ejemplo a .sc: la función y Main se necesitan juntos.
# Cadena de llamadas: Main -> GoToPoint -> UO.NewMoveXY incorporado.
# No hay otras funciones ocultas ni archivos Include en este ejemplo.

# x, y: coordenadas mundiales del objetivo, 0..65535.
# accuracy: tolerancia según X/Y en celdas; NewMoveXY lo limita a 0..20.
# running: TRUE - correr, FALSE - caminar.
# Devolución: 1 = TRUE - objetivo en tolerancia; 0 = FALSE: el objetivo no se logró.
FUNCTION GoToPoint(x, y, accuracy, running)
    # 1. Preparamos parámetros adicionales NewMoveXY.
    VAR optimized = TRUE
    # callback=0: La función de usuario no se llama después de los pasos.
    VAR callback = 0
    # timeout — 8000 ms de espera después de aceptar la ruta.
    VAR timeout = 8000
    # Límite de cambios de posición observados, contador de celdas no preciso.
    VAR maxSteps = 100

    # 2. El comando incorporado construye y ejecuta la ruta.
    # Si hay un obstáculo, puede volver a calcularlo desde la posición actual.
    # Esta convocatoria está a la espera de un resultado. El A* completo no se reescribe aquí.
    VAR reached = UO.NewMoveXY(x, y, optimized, accuracy, running, callback, timeout, maxSteps)

    # 3. Transferimos el 1/0 recibido de nuevo a Main sin movimientos repetidos.
    RETURN reached
END FUNCTION

SUB Main()
    # Objetivo de entrenamiento: tres celdas al este en el mapa actual.
    VAR x = UO.GetX() + 3
    VAR y = UO.GetY()
    # accuracy=0 requiere la ejecución de solicitudes exactas X/Y, TRUE.
    VAR reached = GoToPoint(x, y, 0, TRUE)

    # = TRUE es equivalente a = 1. Para negación: = FALSE o = 0.
    IF reached = TRUE THEN
        UO.Print('Destination reached')
    ELSE
        UO.Print('Destination not reached')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- GoToPoint es una función auxiliar solo para este ejemplo. Sus cuatro parámetros x/y/accuracy/running se describen arriba FUNCTION; el cuerpo completo de la función está en el mismo bloque copiado.
- Main calcula el objetivo y llama a GoToPoint. Agrega optimized=TRUE, callback=0, timeout=8000 y maxSteps=100, llama a NewMoveXY una vez y pasa el Integer devuelto a Main.
- NewMoveXY es un comando de cliente integrado. Su búsqueda de A*, la verificación de permeabilidad y el procesamiento de los pasos del servidor se implementan en el cliente y no en procedimientos ocultos adicionales de este script.
- En este ejemplo, callback está deshabilitado. Si otro ejemplo especifica el nombre callback o llama a una función de script adicional, su definición también debe proporcionarse en su totalidad.
- IF reached = TRUE y IF reached = 1 comprueban el éxito por igual. FALSE y 0: resultado negativo. Abortar cancela la ejecución y no es necesario devolver FALSE.

### Cómo se calcula la admisión y el costo: guión de capacitación completo

```vb
# manual-check: movement-cost
# Estos son cálculos de entrenamiento basados en las fórmulas del cliente, no en el segundo A*.
# Las siguientes funciones NO mueven al personaje ni revisan el mapa.
# Explican las acciones individuales dentro del NewMoveXY integrado.

# Comprobación de tolerancia desde MoveToCanonical.
# x/y/z — punto observado; goalX/goalY/goalZ - objetivo.
# accuracy: 0..20, accuracyZ: 0..255; aquí ya están preparados.
# Devuelve: 1=TRUE solo si se cumplen las tres restricciones.
FUNCTION DestinationReached(x, y, z, goalX, goalY, goalZ, accuracy, accuracyZ)
    RETURN ABS(goalX-x) <= accuracy AND ABS(goalY-y) <= accuracy AND ABS(goalZ-z) <= accuracyZ
END FUNCTION

# Fórmula Pathfinder.GetGoalDistCost para movimiento con guión.
# multiplier: mínimo 1; Optimized=TRUE toma moveHeuristicMult,
# predeterminado 93. Optimized=FALSE transmite aquí 1.
# El reembolso es una estimación completa del costo restante, NO la cantidad de pasos.
FUNCTION GoalEstimate(x, y, goalX, goalY, accuracy, multiplier)
    VAR dx = ABS(goalX-x)-accuracy
    VAR dy = ABS(goalY-y)-accuracy
    IF dx < 0 THEN
        dx = 0
    END IF
    IF dy < 0 THEN
        dy = 0
    END IF
    VAR larger = dx
    VAR smaller = dy
    IF dy > dx THEN
        larger = dy
        smaller = dx
    END IF
    # Paso recto: 10; diagonal: 14, de ahí la adición 4.
    # 10.0 y 4.0 evitan que el número entero de bits 32 se multiplique por desbordamiento.
    VAR estimate = (10.0*larger + 4.0*smaller)*multiplier/100.0
    # La misma limitación de evaluación desde arriba que dentro del cliente.
    # Limite Decimal A FIX: FIX devuelve Integer y comprueba si hay desbordamiento.
    IF estimate > 1073741823 THEN
        RETURN 1073741823
    END IF
    # Después de la restricción, FIX descarta de forma segura la parte fraccionaria.
    RETURN FIX(estimate)
END FUNCTION

# Fórmula Pathfinder.MovementCost para un borde de la ruta.
# Instrucciones: 0..7; diagonal: TRUE/FALSE; turnCost: 0..100000.
# Devolución - coste de la costilla. Correr no acelera esta fórmula.
FUNCTION EdgeCost(previousDirection, nextDirection, diagonal, turnCost)
    VAR cost = 10
    IF diagonal THEN
        cost = 14
    END IF
    IF previousDirection <> nextDirection THEN
        cost = cost + turnCost
    END IF
    RETURN cost
END FUNCTION

SUB Main()
    # (10,10) -> (15,13), accuracy=1: dx=4, dy=2.
    # h = FIX((10*4+4*2)*93/100) = 44.
    VAR estimate = GoalEstimate(10, 10, 15, 13, 1, 93)
    # Rotación 0->1, diagonal y penalización 10: 14+10=24.
    VAR edge = EdgeCost(0, 1, TRUE, 10)
    # Celda (14,12,20) en tolerancia objetivo (15,13,20).
    VAR reached = DestinationReached(14, 12, 20, 15, 13, 20, 1, 0)
    UO.Print('Estimate=44: ' + STR(estimate))
    UO.Print('Edge cost=24: ' + STR(edge))
    UO.Print('Reached=1: ' + STR(reached))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El ejemplo completo es autónomo: DestinationReached, GoalEstimate, EdgeCost y Main se declaran en un bloque. ABS/FIX/STR y UO.Print son funciones registradas de runtime.
- DestinationReached recibe ocho parámetros y muestra una verificación de tolerancia precisa. La coincidencia de X/Y con otro Z no da TRUE si la desviación de altura supera a accuracyZ.
- GoalEstimate recibe el candidato X/Y, objetivos X/Y, tolerancia preparada y multiplicador. Elimina la tolerancia ya permitida, calcula el costo estimado en Decimal, lo limita a 1073741823 y solo entonces descarta la fracción hasta FIX. El orden es importante: FIX antes del límite puede provocar un error de desbordamiento de Integer. Esta es una heurística h, no un cálculo de ruta completo: aquí no hay obstáculos reales.
- EdgeCost recibe dos direcciones, una señal diagonal y un precio de giro preparado. Al cambiar de dirección se añade una penalización. En el cliente, el costo total del candidato es f = g + h, donde g es la suma de los bordes recorridos.
- Main utiliza números condicionales, por lo que el ejemplo se puede estudiar sin ruta ni objetos de servidor. El resultado debería mostrar 44, 24 y 1. No abre nada ni envía comandos de movimiento.
- La simplificación se limita claramente a tres fórmulas. No hay lectura de tarjeta, cola A*, confirmación del servidor ni recálculo. Sus funciones internas reales se analizan en la sección de comportamiento; Complete la ruta en sí a través de NewMoveXY.

## Velocidad normal de movimiento

Intervalo mínimo por paso: a pie — caminar 400 ms, correr 200 ms; montado — caminar 200 ms, correr 100 ms.

Son límites del cliente, no ajustes del servidor detectados automáticamente. Los modos de velocidad del servidor y el vuelo se tratan por separado. Los temporizadores del script pueden ralentizar el movimiento, pero no reducir estos límites.

Pasos, rutas, Follow, ratón/teclado y mapa comparten la cola del personaje. Cambiar la ruta, girar o recibir una corrección de posición del servidor no elimina la pausa restante tras una petición de paso. Un retraso no genera una ráfaga para recuperar pasos. Las confirmaciones, los obstáculos y una conexión deficiente pueden ralentizar el movimiento.

---

[ru](API-UO-NewMoveXY) · [en](API-UO-NewMoveXY-en) · [uk](API-UO-NewMoveXY-uk) · [de](API-UO-NewMoveXY-de) · [fr](API-UO-NewMoveXY-fr) · [it](API-UO-NewMoveXY-it) · [es](API-UO-NewMoveXY-es) · [zh-tw](API-UO-NewMoveXY-zh-tw) · [ja](API-UO-NewMoveXY-ja) · [ko](API-UO-NewMoveXY-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
