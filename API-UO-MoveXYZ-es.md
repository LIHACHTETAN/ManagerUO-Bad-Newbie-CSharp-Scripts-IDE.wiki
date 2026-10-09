# UO.MoveXYZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Mueve el personaje a un punto del mundo con tolerancias horizontales y verticales separadas.

## Sintaxis exacta

```text
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any) -> Integer
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any, timeout:Any) -> Integer
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any, timeout:Any, maxSteps:Any) -> Integer
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any, timeout:Any, maxSteps:Any, avoidMobiles:Any) -> Integer
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any, timeout:Any, maxSteps:Any, avoidMobiles:Any, openDoors:Any) -> Integer
```

## Parámetros

- `x` — Obligatorio Integer: La coordenada mundial de destino X, 0..65535, en el mapa actual. No la coordenada gump.
- `y` — Obligatorio Integer: La coordenada mundial de destino Y, 0..65535, en el mapa actual.
- `z` — Obligatorio Integer: altura del mundo objetivo -128..127. Ésta es la altura de la superficie, no el número del piso.
- `accuracyXY` — Obligatorio Integer. Tolerancia para X y Y en celdas: ambas desviaciones deben encajar dentro de ella. El valor está limitado al rango 0..20; 0 requiere X/Y exactos.
- `accuracyZ` — Obligatorio Integer. Tolerancia de altura: abs (Z real - Z requerido), limitada por 0..255. El cero requiere una altitud precisa; 255 prácticamente desactiva la limitación de Z.
- `running` — Bandera booleana obligatoria. TRUE/1 - ejecutar solicitud, FALSE/0 - paso. Persisten los retrasos en el movimiento del servidor; No es un multiplicador de velocidad.
- `timeout` — Límite de tiempo de espera opcional en milisegundos; un argumento faltante, 0, y un valor negativo indican la ausencia de este límite adicional. La cuenta regresiva comienza después de que se acepta la ruta para su ejecución; Este no es un límite estricto en la duración de toda la llamada junto con la preparación de la ruta.
- `maxSteps` — Un límite opcional en los cambios de posición observados, no en los paquetes de red. 0/negativo/ausente - sin este límite. Puede haber varios pasos entre encuestas, por lo que este no es un contador de celdas preciso.
- `avoidMobiles` — Bandera opcional: TRUE prohíbe pasar por caracteres contados; FALSE permite el intento. Sin argumento, se utiliza moveThroughNPC. El servidor aún puede denegar el acceso.
- `openDoors` — Bandera opcional para abrir puertas en el camino. Sin argumento, se utiliza moveOpenDoor; TRUE no proporciona acceso a puertas cerradas.

## Devuelve

Integer 1: al final de la verificación, el personaje se encuentra en la tolerancia dada X/Y/Z, incluso cuando ya estaba allí antes del desafío. Integer 0: coordenadas no válidas, error de lanzamiento, punto no alcanzado o condición de parada activada. Este no es el número de pasos o serial; En caso de cancelación de emergencia, el procedimiento se cancela en lugar de devolver 0 normalmente.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- Cómo funciona, paso 1: verifica coordenadas, conexión configurada y condiciones de resistencia. Si el personaje ya está dentro de accuracyXY y accuracyZ, regresa inmediatamente a 1 sin nueva ruta.
- Paso 2: construye una ruta en el mapa actual, teniendo en cuenta la altura de la superficie, los obstáculos y las condiciones de paso seleccionadas. El modo Optimized está habilitado dentro del comando aquí; No es necesario pasar dicho parámetro a MoveXYZ.
- Paso 3: comienza a caminar o correr por una ruta y espera el resultado en el procedimiento actual. La línea después de la llamada se ejecuta una vez completada; la interfaz del cliente continúa funcionando.
- Paso 4: si falla un paso o aparece un nuevo obstáculo, el cliente puede recalcular la ruta desde la posición actual. Los intentos son limitados. Cuando ocurre un tiempo de espera o se alcanza el límite de movimientos observados fuera del objetivo, el movimiento se detiene con 0.
- Paso 5: después del final del movimiento, compara el X/Y/Z real del cliente con el objetivo. abs(X-x)<=accuracyXY, abs(Y-y)<=accuracyXY y abs(Z-z)<=accuracyZ. Por ejemplo, para el propósito son adecuados 1279/540/20 con tolerancias 1 y 2 X=1278..1280, Y=539..541, Z=18..22.
- La forma mínima contiene seis argumentos: UO.MoveXYZ(1279,540,20,1,2,TRUE). Se agregan argumentos adicionales a la derecha en el orden timeout, maxSteps, avoidMobiles, openDoors. Para especificar openDoors, también debe transferir posiciones anteriores; No se admiten espacios en blanco entre comas.
- Diferencia con NewMoveXY: MoveXYZ recibe la altura del objetivo como tercer argumento. NewMoveXY tiene un tercer argumento de Optimized; No puedes transferir altitud allí. Falta Callback en MoveXYZ en este runtime.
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

#### 1. CompactMoveXYZ

Analiza los argumentos 6..10 con un objetivo explícito Z. Incluye Optimized en el interior; Este formulario no tiene la cadena callback.

Transfiere valores preparados a MoveToCanonical. Este es un método interno C#; su nombre no se puede invocar como un comando UO.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactMoveXYZ`.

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

#### 25. StopAutoWalk

Detiene la ruta automática y la búsqueda incompleta, cambia la generación, borra parámetros, prohibiciones y el indicador de recálculo. Las actualizaciones posteriores no pueden reanudar una búsqueda cancelada.

No recuerda los pasos ya enviados al servidor. Por lo tanto, detener la solicitud no equivale a una reversión instantánea de la posición.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `StopAutoWalk`.

#### 26. StopAutoWalkIfGeneration

Obtiene el número de generación de ruta almacenado.

Detiene la ruta solo si la generación coincide. Cancelar un guión antiguo no cancela la nueva ruta del otro propietario.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `StopAutoWalkIfGeneration`.

#### 27. IsMovementRequestCurrent

MoveToCanonical lee LastMovementRequestId tras aceptar MoveTo. IsMovementRequestCurrent comprueba identificador/contexto; recuperación activa y Completed son válidos, Blocked final/Cancelled/Invalidated no. StopMovementRequest comprueba identificador/contexto antes de StopAutoWalkIfRequestGeneration. Un objetivo ya alcanzado no crea otra petición.

El bridge real guarda identificador, instancias jugador/Pathfinder/mapa e índice de mapa. Una nueva petición, un cambio de contexto o fallo definitivo da 0; vuelve a comprobar después de leer coordenadas y del último callback. Timeout, maxSteps y callback=0 detienen solo la petición guardada, nunca una nueva ruta ajena. Blocked transitorio con recuperación activa conserva la propiedad y sigue esperando. Los bridges legacy externos sin IApiMovementOwnershipBridge mantienen su mecanismo compatible.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `IsMovementRequestCurrent`.

#### 28. StopMovementRequest

MoveToCanonical lee LastMovementRequestId tras aceptar MoveTo. IsMovementRequestCurrent comprueba identificador/contexto; recuperación activa y Completed son válidos, Blocked final/Cancelled/Invalidated no. StopMovementRequest comprueba identificador/contexto antes de StopAutoWalkIfRequestGeneration. Un objetivo ya alcanzado no crea otra petición.

El bridge real guarda identificador, instancias jugador/Pathfinder/mapa e índice de mapa. Una nueva petición, un cambio de contexto o fallo definitivo da 0; vuelve a comprobar después de leer coordenadas y del último callback. Timeout, maxSteps y callback=0 detienen solo la petición guardada, nunca una nueva ruta ajena. Blocked transitorio con recuperación activa conserva la propiedad y sigue esperando. Los bridges legacy externos sin IApiMovementOwnershipBridge mantienen su mecanismo compatible.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `StopMovementRequest`.

Las optimizaciones aquí tienen un significado específico: cola de prioridad, índices de estado, reutilización de nodos, verificación de celdas cercanas y recálculo limitado. No aumentan la velocidad permitida por el servidor. Los controles deslizantes transversales para el movimiento manual del mouse son un mecanismo diferente; Optimized y moveHeuristicMult no reemplazan estos controles deslizantes.


## Ejemplos

### Celda vecina a la misma altura.

```vb
# Celda vecina a la misma altura.
#
# Mueve el personaje a un punto del mundo con tolerancias horizontales y verticales separadas.
#
# Integer 1 - al final de la verificación el carácter está dentro de la tolerancia especificada X/Y/Z, incluso cuando
# Ya estaba allí antes de la llamada. Integer 0: coordenadas no válidas, error de lanzamiento, punto no alcanzado
# o una condición de parada activada. Este no es el número de pasos o serial; tras cancelación de emergencia
# el procedimiento se cancela en lugar de devolver 0 normalmente.

SUB Main()
    # x/y/z - punto objetivo. accuracyXY=0 y accuracyZ=0 requieren una posición precisa.
    # running=FALSE - caminando. Si la superficie adyacente tiene una altura diferente, el resultado puede ser 0.

    VAR ok = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, FALSE)
    UO.Print(STR(ok))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- x/y/z - punto objetivo. accuracyXY=0 y accuracyZ=0 requieren una posición precisa.
- running=FALSE - caminando. Si la superficie adyacente tiene una altura diferente, el resultado puede ser 0.

### Acérquese al punto a la altura deseada y compruebe el resultado.

```vb
# Acérquese al punto a la altura deseada y compruebe el resultado.
#
# Mueve el personaje a un punto del mundo con tolerancias horizontales y verticales separadas.
#
# Integer 1 - al final de la verificación el carácter está dentro de la tolerancia especificada X/Y/Z, incluso cuando
# Ya estaba allí antes de la llamada. Integer 0: coordenadas no válidas, error de lanzamiento, punto no alcanzado
# o una condición de parada activada. Este no es el número de pasos o serial; tras cancelación de emergencia
# el procedimiento se cancela en lugar de devolver 0 normalmente.

SUB Main()
    # Preparación: el personaje debe estar en el juego y el punto debe existir en el mapa actual.
    # 1279/540/20 - coordenadas de entrenamiento: reemplácelas con su punto accesible, incluida la altitud real
    # superficies.
    # 1. destinationX=1279: el primer argumento, la coordenada mundial X del objetivo.
    # 2. destinationY=540: segundo argumento, coordenada mundial Y del objetivo.
    # 3. destinationZ=20 - tercer argumento, altura. El equipo debe encontrar un pasaje o escalera;
    # el valor 20 por sí solo no se transfiere al suelo.
    # 4. accuracyXY=1 le permite terminar dentro de una celda a lo largo de cada horizontal
    # coordinar. También es adecuada la celda contigua en diagonal.
    # 5. accuracyZ=2 permite alturas desde 18 hasta 22 inclusive. Combina X/Y en otro piso
    # no es suficiente para el éxito.
    # 6. running=Solicitudes TRUE en ejecución. Para caminar, reemplace TRUE por FALSE.
    # 7. timeout=8000 limita la espera después de iniciar una ruta a ocho segundos. después
    # Durante este tiempo, mientras el movimiento aún está en curso, el comando lo detiene y devuelve 0.
    # 8. maxSteps=100 limita el número de cambios de posición observados. Este no es un numero exacto
    # celdas pasadas: se pueden realizar varios pasos entre encuestas.
    # 9. avoidMobiles=TRUE prohíbe el paso por los caracteres tenidos en cuenta al calcular la ruta.
    # 10. openDoors=TRUE permite intentos de abrir puertas en el camino. Una puerta cerrada o restricciones
    # Esta bandera no pasa por alto el servidor.
    # reached recibe Integer 1 o 0 una vez finalizada la llamada. IF reached = 1 ejecuta la rama
    # éxito; ELSE maneja la imposibilidad de alcanzar el objetivo sin repetir el comando sin cesar.
    # La última línea imprime el X/Y/Z actual para su verificación. En caso de parada de emergencia del procedimiento.
    # las líneas adicionales, incluida esta salida, no se ejecutan.

    VAR destinationX = 1279
    VAR destinationY = 540
    VAR destinationZ = 20
    VAR accuracyXY = 1
    VAR accuracyZ = 2
    VAR running = TRUE
    VAR timeout = 8000
    VAR maxSteps = 100
    VAR avoidMobiles = TRUE
    VAR openDoors = TRUE
    VAR reached = UO.MoveXYZ(destinationX, destinationY, destinationZ, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors)
    IF reached = 1 THEN
        UO.Print('Destination reached')
    ELSE
        UO.Print('Destination not reached; check the path and limits')
    END IF
    UO.Print('Position: ' + STR(UO.GetX()) + ',' + STR(UO.GetY()) + ',' + STR(UO.GetZ()))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Preparación: el personaje debe estar en el juego y el punto debe existir en el mapa actual. 1279/540/20 - coordenadas de entrenamiento: reemplácelas con su punto accesible, incluida la altura real de la superficie.
- 1. destinationX=1279: el primer argumento, la coordenada mundial X del objetivo.
- 2. destinationY=540: segundo argumento, coordenada mundial Y del objetivo.
- 3. destinationZ=20 - tercer argumento, altura. El equipo debe encontrar un pasaje o escalera; el valor 20 en sí mismo no se transfiere al suelo.
- 4. accuracyXY=1 le permite terminar dentro de una celda a lo largo de cada coordenada horizontal. También es adecuada la celda contigua en diagonal.
- 5. accuracyZ=2 permite alturas desde 18 hasta 22 inclusive. Un partido X/Y en otra planta no es suficiente para tener éxito.
- 6. running=Solicitudes TRUE en ejecución. Para caminar, reemplace TRUE por FALSE.
- 7. timeout=8000 limita la espera después de iniciar una ruta a ocho segundos. Pasado este tiempo, mientras el movimiento aún está en curso, el comando lo detiene y devuelve 0.
- 8. maxSteps=100 limita el número de cambios de posición observados. Este no es el número exacto de cuadrados atravesados; Pueden ocurrir múltiples pasos entre sondeos.
- 9. avoidMobiles=TRUE prohíbe el paso por los caracteres tenidos en cuenta al calcular la ruta.
- 10. openDoors=TRUE permite intentos de abrir puertas en el camino. Esta bandera no evita una puerta cerrada ni las restricciones del servidor.
- reached recibe Integer 1 o 0 una vez finalizada la llamada. IF reached = 1 ejecuta la rama exitosa; ELSE maneja el fracaso del objetivo sin repetir la orden sin cesar.
- La última línea imprime el X/Y/Z actual para su verificación. Si el procedimiento se cancela, no se ejecutan más líneas, incluida esta salida.

### Correr con límites y prohibición de abrir puertas

```vb
# Correr con límites y prohibición de abrir puertas
#
# Mueve el personaje a un punto del mundo con tolerancias horizontales y verticales separadas.
#
# Integer 1 - al final de la verificación el carácter está dentro de la tolerancia especificada X/Y/Z, incluso cuando
# Ya estaba allí antes de la llamada. Integer 0: coordenadas no válidas, error de lanzamiento, punto no alcanzado
# o una condición de parada activada. Este no es el número de pasos o serial; tras cancelación de emergencia
# el procedimiento se cancela en lugar de devolver 0 normalmente.

SUB Main()
    # x/y/z=1445/1690/0; accuracyXY=1, accuracyZ=3; running=TRUE.
    # timeout=5000, maxSteps=60 desplazamientos observados, avoidMobiles=TRUE y openDoors=FALSE.

    VAR ok = UO.MoveXYZ(1445, 1690, 0, 1, 3, TRUE, 5000, 60, TRUE, FALSE)
    UO.Print('Result: ' + STR(ok))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- x/y/z=1445/1690/0; accuracyXY=1, accuracyZ=3; running=TRUE.
- timeout=5000, maxSteps=60 desplazamientos observados, avoidMobiles=TRUE y openDoors=FALSE.

### Función lista para usar con comentarios dentro del script.

```vb
# GoToPoint es nuestra función auxiliar, no un comando separado API.
# Copie el ejemplo completo en un archivo .sc y ejecute Main.
# Sustituye las coordenadas disponibles en el mapa actual del personaje.
#
# x, y: coordenadas mundiales de destino.
# z: altura de la superficie, no número de piso.
# accuracyXY es la desviación permitida para X y Y en las celdas.
# accuracyZ: desviación de altura permitida.
# running - TRUE: en funcionamiento; FALSE: caminar.
# Retorno: Integer 1 = TRUE - objetivo logrado, 0 = FALSE - no logrado.
# Una parada de emergencia cancela el procedimiento en lugar de devolver 0.
FUNCTION GoToPoint(x, y, z, accuracyXY, accuracyZ, running)
    # Restricciones adicionales para este ejemplo en particular.
    # timeout: milisegundos de espera después de aceptar la ruta.
    VAR timeout = 8000
    # maxSteps: límite de cambios de posición observados, no paquetes.
    VAR maxSteps = 100
    # TRUE: no allane el camino entre los caracteres contados.
    VAR avoidMobiles = TRUE
    # TRUE: permite intentos de abrir puertas en el camino.
    VAR openDoors = TRUE

    # Dentro de MoveXYZ, el cliente calcula y ejecuta la ruta.
    # El nuevo obstáculo puede provocar un recuento limitado.
    # La llamada espera el final del movimiento, luego verifica X/Y y Z.
    VAR reached = UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors)

    # Devolvemos el resultado al procedimiento de llamada Main.
    RETURN reached
END FUNCTION

SUB Main()
    # Objetivo X=1279, Y=540, Z=20; reemplácelo con su punto.
    # Tolerancias: Jaula 1 según X/Y, unidades 2 según Z; TRUE - corriendo.
    VAR reached = GoToPoint(1279, 540, 20, 1, 2, TRUE)

    # Puedes continuar la acción en el objetivo solo después del éxito.
    # = TRUE es equivalente a = 1; = FALSE es equivalente a = 0.
    IF reached = TRUE THEN
        UO.Print('Destination reached')
    ELSE
        # No hacemos bucles en la repetición: comprobamos el camino y las restricciones.
        UO.Print('Destination not reached')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Las líneas con # son comentarios Basic: se guardan durante la copia y no se ejecutan. El ejemplo contiene las dos partes necesarias: la función GoToPoint y el procedimiento de ejecución Main.
- Los seis parámetros de GoToPoint se pasan a MoveXYZ sin modificaciones. Dentro de la función se especifican cuatro parámetros adicionales: 8000 ms, 100 cambios de posición observados, omisión de caracteres y apertura de puertas.
- Para el propósito 1279/540/20 con tolerancias 1/2 son adecuados X=1278..1280, Y=539..541, Z=18..22. Un punto a otra altitud más allá de 18..22 no se considera alcanzado.
- Esta es una envoltura del comando real, y no una segunda implementación de búsqueda de rutas en el script. No llama a un GetPathArray adicional y no activa reintentos interminables. Si no se logra, el procedimiento de llamada recibe 0 y elige su propia acción adicional.

## Velocidad normal de movimiento

Intervalo mínimo por paso: a pie — caminar 400 ms, correr 200 ms; montado — caminar 200 ms, correr 100 ms.

Son límites del cliente, no ajustes del servidor detectados automáticamente. Los modos de velocidad del servidor y el vuelo se tratan por separado. Los temporizadores del script pueden ralentizar el movimiento, pero no reducir estos límites.

Pasos, rutas, Follow, ratón/teclado y mapa comparten la cola del personaje. Cambiar la ruta, girar o recibir una corrección de posición del servidor no elimina la pausa restante tras una petición de paso. Un retraso no genera una ráfaga para recuperar pasos. Las confirmaciones, los obstáculos y una conexión deficiente pueden ralentizar el movimiento.

---

[ru](API-UO-MoveXYZ) · [en](API-UO-MoveXYZ-en) · [uk](API-UO-MoveXYZ-uk) · [de](API-UO-MoveXYZ-de) · [fr](API-UO-MoveXYZ-fr) · [it](API-UO-MoveXYZ-it) · [es](API-UO-MoveXYZ-es) · [zh-tw](API-UO-MoveXYZ-zh-tw) · [ja](API-UO-MoveXYZ-ja) · [ko](API-UO-MoveXYZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
