[Українська](Runtime-API-30-Targeting) · [Русский](RU-Runtime-API-30-Targeting) · [English](EN-Runtime-API-30-Targeting) · [Deutsch](DE-Runtime-API-30-Targeting) · [Français](FR-Runtime-API-30-Targeting) · [Italiano](IT-Runtime-API-30-Targeting) · [Español](ES-Runtime-API-30-Targeting) · [繁體中文](ZH-TW-Runtime-API-30-Targeting) · [日本語](JA-Runtime-API-30-Targeting) · [한국어](KO-Runtime-API-30-Targeting)

# Tiempo de ejecución API: objetivo y completo

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-canceltarget"></a>
### [UO.CancelTarget](ES-UO-Topic-targeting#uo-canceltarget)

[Targeting](ES-UO-Topic-targeting)

Anula el cursor de destino actual si está activo.

<a id="api-uo-cancelwaittarget"></a>
### [UO.CancelWaitTarget](ES-UO-Topic-targeting#uo-cancelwaittarget)

[Targeting](ES-UO-Topic-targeting)

Cancela la captura de objetivo actual (establecida mediante WaitTargetObject, WaitTargetXYZ, WaitTargetTile, etc.)

<a id="api-uo-clientrequestobjecttarget"></a>
### [UO.ClientRequestObjectTarget](ES-UO-Topic-targeting#uo-clientrequestobjecttarget)

[Targeting](ES-UO-Topic-targeting)

Abre la mira de selección de elementos/personajes locales del usuario. Restablece la respuesta anterior. Esta no es una expectativa del servidor ni un objetivo automático. Lea el resultado hasta ClientTargetResponse después de ClientTargetResponsePresent/WaitForClientTargetResponse. La elección del terreno no se toma como objeto; se ignora la devolución de llamada obsoleta de la solicitud anterior.

<a id="api-uo-clientrequesttiletarget"></a>
### [UO.ClientRequestTileTarget](ES-UO-Topic-targeting#uo-clientrequesttiletarget)

[Targeting](ES-UO-Topic-targeting)

Abre la vista local del usuario, que permite la selección de mosaicos y objetos. La respuesta se toma a través de ClientTargetResponse; la nueva solicitud restablece la respuesta anterior.

<a id="api-uo-clienttargetresponse"></a>
### [UO.ClientTargetResponse](ES-UO-Topic-targeting#uo-clienttargetresponse)

[Targeting](ES-UO-Topic-targeting)

Devuelve una copia de la matriz [serial, graphic, x, y, z]. Para tierra/estático, serial es igual a 0. Antes de la respuesta, si se cancela o se realiza una selección inadecuada, la matriz está vacía. Primero verifique su longitud; el hecho de que se haya completado una selección no garantiza cinco elementos.

<a id="api-uo-clienttargetresponsepresent"></a>
### [UO.ClientTargetResponsePresent](ES-UO-Topic-targeting#uo-clienttargetresponsepresent)

[Targeting](ES-UO-Topic-targeting)

Devuelve 1 si la devolución de llamada de la última selección de usuario ya se completó; en caso contrario, 0. La finalización puede significar cancelación; verifique la longitud de ClientTargetResponse() por separado.

<a id="api-uo-iswaittargetactive"></a>
### [UO.IsWaitTargetActive](ES-UO-Topic-targeting#uo-iswaittargetactive)

[Targeting](ES-UO-Topic-targeting)

Devuelve true si la trampa del objetivo está actualmente armada, es decir, una llamada anterior WaitTargetObject, WaitTargetSelf, WaitTargetLast, WaitTargetTile, WaitTargetXYZ, WaitTargetType o WaitTargetGround puso en cola una respuesta al objetivo, que aún no ha funcionado.

<a id="api-uo-target"></a>
### [UO.Target](ES-UO-Topic-targeting#uo-target)

[Targeting](ES-UO-Topic-targeting)

Diferentes sobrecargas realizan diferentes operaciones. Target() cancela el objetivo actual/preparado. Target(object) pone en cola el objeto como WaitTargetObject. Target(targetKey,objetivo) envía una respuesta de protocolo con una ID de destino explícita; El objetivo puede ser serial, un objeto con nombre o la cadena 'lasttile'. Los siete argumentos especifican targetKey, objeto, targetType, graphic/type, x,y,z; targetType=0 - objeto, 1 - celda. Para un script normal, se prefieren WaitTargetObject/WaitTargetTile: targetKey para un formulario de bajo nivel debe coincidir con la solicitud del servidor.

<a id="api-uo-targetbyresource"></a>
### [UO.TargetByResource](ES-UO-Topic-targeting#uo-targetbyresource)

[Targeting](ES-UO-Topic-targeting)

Envía un paquete "destino por recurso" al servidor, dirigido al objeto especificado con el tipo de recurso.

<a id="api-uo-targetid"></a>
### [UO.TargetID](ES-UO-Topic-targeting#uo-targetid)

[Targeting](ES-UO-Topic-targeting)

Devuelve ID del cursor de destino actual.

<a id="api-uo-targeting"></a>
### [UO.Targeting](ES-UO-Topic-targeting#uo-targeting)

[Targeting](ES-UO-Topic-targeting)

Devuelve 1 si el motor de destino del servidor/cliente TargetManager está actualmente activo, 0 en caso contrario. La verificación no selecciona un objetivo ni pone en cola una respuesta.

<a id="api-uo-targetpresent"></a>
### [UO.TargetPresent](ES-UO-Topic-targeting#uo-targetpresent)

[Targeting](ES-UO-Topic-targeting)

Devuelve 1 si el motor de destino del servidor/cliente TargetManager está actualmente activo, 0 en caso contrario. La verificación no selecciona un objetivo ni pone en cola una respuesta.

<a id="api-uo-targettoobject"></a>
### [UO.TargetToObject](ES-UO-Topic-targeting#uo-targettoobject)

[Targeting](ES-UO-Topic-targeting)

En esta compilación, llama a WaitTargetObject y coloca el serial en la cola de respuestas. Por lo tanto, el equipo puede preparar una respuesta incluso antes de que aparezca la vista del servidor. No hay valor de retorno; enviar una respuesta no garantiza el éxito de la acción del servidor.

<a id="api-uo-targettotile"></a>
### [UO.TargetToTile](ES-UO-Topic-targeting#uo-targettotile)

[Targeting](ES-UO-Topic-targeting)

Pone la respuesta type,x,y,z en la cola del servidor de destino a través de WaitTargetTile. El nombre TargetToTile no significa necesariamente una respuesta inmediata: si aún no hay visión, la respuesta sigue preparada.

<a id="api-uo-targettoxyz"></a>
### [UO.TargetToXYZ](ES-UO-Topic-targeting#uo-targettoxyz)

[Targeting](ES-UO-Topic-targeting)

Coloca las coordenadas x,y,z en la cola de respuesta de destino del servidor con graphic/type=0. Se utilizan las coordenadas del mapa del juego, no los píxeles de la pantalla.

<a id="api-uo-tickstarget"></a>
### [UO.TicksTarget](ES-UO-Topic-targeting#uo-tickstarget)

[Targeting](ES-UO-Topic-targeting)

Devuelve el valor guardado de UO.Timer en el momento en que se preparó el objetivo en los comandos correspondientes. La unidad es una décima de segundo; no es una vista ID.

<a id="api-uo-waitforclienttargetresponse"></a>
### [UO.WaitForClientTargetResponse](ES-UO-Topic-targeting#uo-waitforclienttargetresponse)

[Targeting](ES-UO-Topic-targeting)

Espera a que el usuario complete la última selección local: 1 - devolución de llamada recibida, 0 - tiempo de espera. Parámetro en milisegundos, paso de sondeo no superior a 25 ms. La cancelación también finaliza la solicitud, así que verifique la matriz ClientTargetResponse().

<a id="api-uo-waitfortarget"></a>
### [UO.WaitForTarget](ES-UO-Topic-targeting#uo-waitfortarget)

[Targeting](ES-UO-Topic-targeting)

No espera más que el número especificado de milisegundos para que aparezca la mira del servidor. Devuelve 1 si el alcance está presente y 0 si el tiempo ha expirado. El tiempo de espera cero o negativo significa verificar sin una larga espera. El período de votación en esta compilación no supera los 25 ms; La declaración del antiguo manual sobre 100 ms no se aplica aquí. No selecciona un objeto ni establece un objetivo automático. El TargetManager general está marcado: el cursor de selección local activo también puede influir en el resultado. No utilice ClientRequestObjectTarget como forma de esperar una solicitud del servidor.

<a id="api-uo-waittarget"></a>
### [UO.WaitTarget](ES-UO-Topic-targeting#uo-waittarget)

[Targeting](ES-UO-Topic-targeting)

Selección automática de objetivos compacta. El serial/objeto con nombre específico se pone en cola directamente. Los valores 0 y -1 permiten buscar por caracteres/elementos cargados con los filtros type, color, distancia, notoriedad, más cercano y maxZ; Se tiene en cuenta Ignore. Si no hay ninguna coincidencia, se elimina el objetivo preparado. El equipo no comienza a lanzar ni a usar el objeto.

<a id="api-uo-waittargetground"></a>
### [UO.WaitTargetGround](ES-UO-Topic-targeting#uo-waittargetground)

[Targeting](ES-UO-Topic-targeting)

Busca un elemento cargado en el suelo basándose en gráficos y colores opcionales, luego lo coloca serial en la cola de destino. Esta es una búsqueda de un elemento, no un mosaico de mapa estático. Si no hay resultado, cancela la siguiente respuesta automática.

<a id="api-uo-waittargetlast"></a>
### [UO.WaitTargetLast](ES-UO-Topic-targeting#uo-waittargetlast)

[Targeting](ES-UO-Topic-targeting)

Coloca lasttarget en la cola de respuestas al servidor de destino. Asegúrese de que el último objetivo siga siendo válido.

<a id="api-uo-waittargetobject"></a>
### [UO.WaitTargetObject](ES-UO-Topic-targeting#uo-waittargetobject)

[Targeting](ES-UO-Topic-targeting)

Coloca el serial en la cola de respuestas al servidor de destino. Si la vista ya está disponible, el administrador puede responder inmediatamente; de lo contrario, el objetivo espera la siguiente visión. Dos argumentos especifican una secuencia de dos objetos. Este comando no desencadena la acción en sí (lanzamiento, uso de una herramienta o habilidad). La forma de cadena resuelve objetos con nombre, como self y lasttarget.

<a id="api-uo-waittargetobjecttype"></a>
### [UO.WaitTargetObjectType](ES-UO-Topic-targeting#uo-waittargetobjecttype)

[Targeting](ES-UO-Topic-targeting)

Prepara una secuencia de dos objetivos: una identificación de objeto especificada explícitamente y un elemento gráfico type/color encontrado en el suelo. Si no se encuentra uno de los objetos, se cancela el siguiente objetivo automático.

<a id="api-uo-waittargetself"></a>
### [UO.WaitTargetSelf](ES-UO-Topic-targeting#uo-waittargetself)

[Targeting](ES-UO-Topic-targeting)

Coloca el personaje actual en la cola de respuestas para la mira del servidor. Equivalente a WaitTargetObject("self").

<a id="api-uo-waittargettile"></a>
### [UO.WaitTargetTile](ES-UO-Topic-targeting#uo-waittargettile)

[Targeting](ES-UO-Topic-targeting)

Coloca coordenadas de mosaico en la cola de respuestas para el destino del servidor. La forma de un argumento sólo acepta la cadena 'lasttile'. Si falta el último mosaico, se cancela la siguiente respuesta automática. La forma x,y,z usa graphic/type=0; el formulario type,x,y,z le permite especificar gráficos. Utilice coordenadas y elevación válidas del mapa; Este no es un comando de selección de terreno del mouse.

<a id="api-uo-waittargettype"></a>
### [UO.WaitTargetType](ES-UO-Topic-targeting#uo-waittargettype)

[Targeting](ES-UO-Topic-targeting)

Busca un elemento del gráfico dado en la mochila, incluido el contenido cargado de los subcontenedores, y coloca el serial encontrado en la cola de destino. El color omitido es -1 (cualquier color). Si falta un elemento, lo informa y cancela la siguiente respuesta automática.
