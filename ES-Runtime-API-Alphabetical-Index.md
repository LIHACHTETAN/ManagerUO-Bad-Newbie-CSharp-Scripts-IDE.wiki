[Українська](Runtime-API-Alphabetical-Index) · [Русский](RU-Runtime-API-Alphabetical-Index) · [English](EN-Runtime-API-Alphabetical-Index) · [Deutsch](DE-Runtime-API-Alphabetical-Index) · [Français](FR-Runtime-API-Alphabetical-Index) · [Italiano](IT-Runtime-API-Alphabetical-Index) · [Español](ES-Runtime-API-Alphabetical-Index) · [繁體中文](ZH-TW-Runtime-API-Alphabetical-Index) · [日本語](JA-Runtime-API-Alphabetical-Index) · [한국어](KO-Runtime-API-Alphabetical-Index)

# Juego API UO: índice alfabético

[Eventos del cliente de juego](ES-CSharp-Events#uo-client-events)



[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Todos los nombres C# registrados se presentan en tarjetas separadas. El caso del nombre en C# es significativo; la firma y los valores aceptables se encuentran en la tarjeta.

[Cuándo usar los comandos UO](ES-API-When-to-Use)

<!-- UO-ALPHABET-NAV -->
<!-- UO-PURPOSE-SUMMARIES -->

[A](#uo-letter-a) · [B](#uo-letter-b) · [C](#uo-letter-c) · [D](#uo-letter-d) · [E](#uo-letter-e) · [F](#uo-letter-f) · [G](#uo-letter-g) · [H](#uo-letter-h) · [I](#uo-letter-i) · [J](#uo-letter-j) · [K](#uo-letter-k) · [L](#uo-letter-l) · [M](#uo-letter-m) · [N](#uo-letter-n) · [O](#uo-letter-o) · [P](#uo-letter-p) · [Q](#uo-letter-q) · [R](#uo-letter-r) · [S](#uo-letter-s) · [T](#uo-letter-t) · [U](#uo-letter-u) · [V](#uo-letter-v) · [W](#uo-letter-w) · [X](#uo-letter-x) · [Y](#uo-letter-y) · [Z](#uo-letter-z)

<a name="uo-letter-a"></a>

## A

- [UO.ActivateHandle](ES-UO-Topic-client-ui#uo-activatehandle) — Solicita a Windows/SDL que traiga la ventana del cliente actual al frente.
- [UO.AddChatUserIgnore](ES-UO-Topic-speech-chat#uo-addchatuserignore) — Agrega el nombre del remitente a la lista de filtrado de mensajes del registro local. El filtro opera en este cliente y no envía una solicitud al servidor.
- [UO.AddDir](ES-UO-Topic-movement#uo-adddir) — El valor se agrega a la lista `AddDir` del estado de ejecución actual.
- [UO.AddFigure](ES-UO-Topic-client-ui#uo-addfigure) — Agrega una figura local al mapa mundial de ClassicUO y devuelve su ID. La cifra se almacena en el lado del cliente, no se notifica al servidor del juego.
- [UO.AddFindList](ES-UO-Topic-search#uo-addfindlist) — Agrega la regla type/hue al conjunto nombrado para UO.FindList.
- [UO.AddGate](ES-UO-Topic-magic#uo-addgate) — El valor se agrega a la lista `AddGate` del estado de ejecución actual.
- [UO.AddGumpIgnoreByID](ES-UO-Topic-gumps#uo-addgumpignorebyid) — Agrega el gump numérico ID a la lista de excepciones locales utilizada por `UO.GetGumpInfo`.
- [UO.AddGumpIgnoreBySerial](ES-UO-Topic-gumps#uo-addgumpignorebyserial) — Agrega gump serial a la lista de excepciones locales utilizada por `UO.GetGumpInfo`.
- [UO.AddIgnoreList](ES-UO-Topic-search#uo-addignorelist) — Prepara un conjunto con nombre de cosas que deben omitirse al buscar: por ejemplo, no seleccione oro o no seleccione cosas de un determinado color.
- [UO.AddJournalIgnore](ES-UO-Topic-journal#uo-addjournalignore) — Agrega un filtro de texto local para las entradas del registro de juegos de ClassicUO.
- [UO.AddObject](ES-UO-Topic-items#uo-addobject) — Almacena un objeto serial con nombre para que los scripts lo utilicen más adelante.
- [UO.AddRecall](ES-UO-Topic-magic#uo-addrecall) — El valor se agrega a la lista `AddRecall` del estado de ejecución actual.
- [UO.AddStep](ES-UO-Topic-movement#uo-addstep) — Cada llamada agrega una representación de cadena del argumento a la lista `AddStep` del estado de ejecución actual.
- [UO.AddToJournal](ES-UO-Topic-journal#uo-addtojournal) — Muestra un mensaje local sobre el progreso del script o la condición de detención. Lo ves tú, no otros jugadores.
- [UO.AddToSystemJournal](ES-UO-Topic-journal#uo-addtosystemjournal) — Muestra un mensaje local sobre el progreso del script o la condición de detención. Lo ves tú, no otros jugadores.
- [UO.AddToSystemJournalEx](ES-UO-Topic-journal#uo-addtosystemjournalex) — Muestra una línea local en la ventana del juego y registra una visualización aproximada del diseño especificado. Útil para mensajes de diagnóstico de script distinguibles.
- [UO.AddType](ES-UO-Topic-items#uo-addtype) — Almacena un nombre descriptivo para el elemento o tipo de gráfico del cuerpo mobile.
- [UO.AddUserStatic](ES-UO-Topic-world-geometry#uo-adduserstatic) — Agrega una entrada estática personalizada al estado del script local.
- [UO.Alarm](ES-UO-Topic-sound-visual-environment#uo-alarm) — Imprime la palabra Alarm en el syslog local ClassicUO. Úselo como nota sobre la ocurrencia de una condición en el script.
- [UO.Alive](ES-UO-Topic-character#uo-alive) — Comprueba la presencia de un objeto sin signos de muerte.
- [UO.AllPrice](ES-UO-Topic-shops-vendors#uo-allprice) — Permite el ingreso automático de precios después de colocar un artículo en el inventario de su proveedor.
- [UO.AlwaysRun](ES-UO-Topic-movement#uo-alwaysrun) — carrera permanente de esta ejecución.
- [UO.ApiNameExists](ES-UO-Topic-diagnostics-introspection#uo-apinameexists) — Comprueba el registro del nombre de la función nativa que se llama.
- [UO.ApiParameterExists](ES-UO-Topic-diagnostics-introspection#uo-apiparameterexists) — Comprueba si está registrado un valor de tiempo de ejecución o un objeto con nombre.
- [UO.ApiSignatureExists](ES-UO-Topic-diagnostics-introspection#uo-apisignatureexists) — Prueba el registro de un nombre con el número de argumentos dado.
- [UO.Arm](ES-UO-Topic-character#uo-arm) — Restaura un conjunto de armas y escudos con nombre previamente guardado.
- [UO.Armor](ES-UO-Topic-character#uo-armor) — Lee el campo de resistencia del personaje actual: armadura física/resistencia.
- [UO.Attack](ES-UO-Topic-combat#uo-attack) — Dirige una solicitud de ataque a un serial específico.
- [UO.AttackNearest](ES-UO-Topic-combat#uo-attacknearest) — Selecciona un objetivo de combate adecuado y se lo pasa al responsable del ataque.
- [UO.AutoBuy](ES-UO-Topic-shops-vendors#uo-autobuy) — Crea, actualiza o elimina una regla en la lista default de esta ejecución. Una regla nueva se activa, pero una lista desactivada no se activa automáticamente. El perfil gráfico no cambia.
- [UO.AutoBuyDelay](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) — Leer sin argumentos; cambiar con un argumento — retraso de las compras automáticas.
- [UO.AutoBuyEnabled](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) — Leer sin argumentos; cambiar con un argumento — compra automática.
- [UO.AutoBuyEx](ES-UO-Topic-shops-vendors#uo-autobuyex) — Crea, actualiza o elimina una regla en la lista default de esta ejecución. Una regla nueva se activa, pero una lista desactivada no se activa automáticamente. El perfil gráfico no cambia.
- [UO.AutoBuyLists](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) — Leer sin argumentos; cambiar con un argumento — listas de reglas de compra.
- [UO.AutoBuyRules](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) — Leer sin argumentos; cambiar con un argumento — reglas de compra.
- [UO.AutoCloseDoorDelayMs](ES-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) — Leer sin argumentos; cambiar con un argumento — retraso del cierre de puertas.
- [UO.AutoCloseDoors](ES-UO-Topic-gameplay-settings#uo-autoclosedoors) — Leer sin argumentos; cambiar con un argumento — cierre de puertas detrás del jugador.
- [UO.AutoloadFile](ES-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) — Leer sin argumentos; cambiar con un argumento — selección del archivo de inicio.
- [UO.AutoLootBagSerial](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) — Leer sin argumentos; cambiar con un argumento — bolsa de destino del botín.
- [UO.AutoLootDelay](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) — Leer sin argumentos; cambiar con un argumento — retraso de recogida del botín.
- [UO.AutoLootEnabled](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) — Leer sin argumentos; cambiar con un argumento — recogida automática del botín.
- [UO.AutoLootFromGround](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) — Leer sin argumentos; cambiar con un argumento — recogida desde el suelo.
- [UO.AutoLootLists](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) — Leer sin argumentos; cambiar con un argumento — listas de reglas de botín.
- [UO.AutoLootRange](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) — Leer sin argumentos; cambiar con un argumento — radio de recogida.
- [UO.AutoLootRules](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) — Leer sin argumentos; cambiar con un argumento — reglas de botín.
- [UO.AutoMenu](ES-UO-Topic-menus-context-menus#uo-automenu) — En cada actualización, el cliente busca un menú abierto con `prompt` en su título y una opción con `choice`, sin distinguir mayúsculas.
- [UO.AutoNavigateAroundObstacles](ES-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) — Leer sin argumentos; cambiar con un argumento — evasión de obstáculos para Step.
- [UO.AutoSell](ES-UO-Topic-shops-vendors#uo-autosell) — Crea, actualiza o elimina una regla en la lista default de esta ejecución. Una regla nueva se activa, pero una lista desactivada no se activa automáticamente. El perfil gráfico no cambia.
- [UO.AutoSellDelay](ES-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) — Leer sin argumentos; cambiar con un argumento — retraso de las ventas automáticas.
- [UO.AutoSellEnabled](ES-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) — Leer sin argumentos; cambiar con un argumento — venta automática.
- [UO.AutoSellLists](ES-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) — Leer sin argumentos; cambiar con un argumento — listas de reglas de venta.
- [UO.AutoSellRules](ES-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) — Leer sin argumentos; cambiar con un argumento — reglas de venta.

<a name="uo-letter-b"></a>

## B

- [UO.Backpack](ES-UO-Topic-containers#uo-backpack) — Devuelve el ID de la mochila equipada del personaje actual.
- [UO.BandageSelf](ES-UO-Topic-combat#uo-bandageself) — Coloca al personaje como UO.Wait-objetivo y usa un vendaje del tipo `0x0E21` seleccionado de la mochila. La operación es enviada por el cliente y ejecutada de forma asincrónica por el servidor.
- [UO.BookClearText](ES-UO-Topic-books#uo-bookcleartext) — Elimina el texto de todas las páginas de un libro editable abierto, conservando el título y el autor.
- [UO.BookGetPageText](ES-UO-Topic-books#uo-bookgetpagetext) — Lee el texto de una página del último libro abierto.
- [UO.BookSetHeader](ES-UO-Topic-books#uo-booksetheader) — Especifica el título y el autor del libro editable abierto.
- [UO.BookSetPageText](ES-UO-Topic-books#uo-booksetpagetext) — Reemplaza el texto de una página de un libro editable abierto.
- [UO.BookSetText](ES-UO-Topic-books#uo-booksettext) — Escribe texto desde la primera página de un libro editable abierto.
- [UO.Bow](ES-UO-Topic-speech-chat#uo-bow) — Envía la acción del personaje del arco a través de GameActions.EmoteAction.
- [UO.Buy](ES-UO-Topic-shops-vendors#uo-buy) — Crea, actualiza o elimina una regla en la lista default de esta ejecución. Una regla nueva se activa, pero una lista desactivada no se activa automáticamente. El perfil gráfico no cambia.

<a name="uo-letter-c"></a>

## C

- [UO.CalcDir](ES-UO-Topic-movement#uo-calcdir) — Calcula la dirección de un punto del mundo a otro. El personaje no se mueve.
- [UO.CallSub](ES-UO-Topic-scripts-runtime#uo-callsub) — Lanza el delegado C# previamente registrado en la ejecución actual mediante RegisterRoutine(nombre, controlador).
- [UO.CancelAllMenuHooks](ES-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) — Elimina todos los enlaces automáticos registrados de los menús antiguos del servidor cliente.
- [UO.CancelGump](ES-UO-Topic-gumps#uo-cancelgump) — Cierra el servidor seleccionado mediante un solucionador compatible CloseSimpleGump.
- [UO.CancelMenu](ES-UO-Topic-menus-context-menus#uo-cancelmenu) — Elimina todos los enlaces automáticos registrados de los menús antiguos del servidor cliente.
- [UO.CancelMove](ES-UO-Topic-movement#uo-cancelmove) — Desactiva permitir un mayor movimiento por parte del script a través de MoveOff.
- [UO.CancelTarget](ES-UO-Topic-targeting#uo-canceltarget) — Cancela el cursor activo y borra las respuestas en forma de cruz preparadas.
- [UO.CancelTrade](ES-UO-Topic-trade#uo-canceltrade) — Cancela el intercambio seleccionado y cierra su ventana.
- [UO.CancelWaitTarget](ES-UO-Topic-targeting#uo-cancelwaittarget) — Borra las respuestas en forma de cruz preparadas.
- [UO.CanChangeName](ES-UO-Topic-mobiles#uo-canchangename) — Comprueba el signo conocido del cliente sobre la capacidad de cambiar el nombre de mobile.
- [UO.Cast](ES-UO-Topic-magic#uo-cast) — Solicita el uso de un hechizo por su nombre.
- [UO.CastAbility](ES-UO-Topic-magic#uo-castability) — Alterna la habilidad actualmente seleccionada del arma actual a través de UseAbility: al llamar nuevamente a una habilidad ya seleccionada se anula su selección.
- [UO.CastToObject](ES-UO-Topic-magic#uo-casttoobject) — Coloca un objetivo de objeto en espera y envía un hechizo por nombre o numérico ID.
- [UO.ChangeJournalLength](ES-UO-Topic-journal#uo-changejournallength) — Cambia el límite del historial de registro del cliente que se conserva.
- [UO.ChangeProfile](ES-UO-Topic-profiles-configuration#uo-changeprofile) — Cambia el perfil seleccionado para la siguiente conexión de autocliente cuando se desconecta la sesión.
- [UO.CharacterTitle](ES-UO-Topic-character#uo-charactertitle) — Lee el título del personaje.
- [UO.CharName](ES-UO-Topic-character#uo-charname) — Lee el nombre del personaje.
- [UO.CharPrint](ES-UO-Topic-client-ui#uo-charprint) — Crea una inscripción visible solo para usted sobre el objeto cargado: por ejemplo, una marca del objetivo seleccionado o una advertencia sobre su personaje.
- [UO.CharTitle](ES-UO-Topic-character#uo-chartitle) — Lee el título del personaje.
- [UO.CheckLag](ES-UO-Topic-client-connection#uo-checklag) — Comprueba si se ha recibido una nueva respuesta del servidor del juego dentro del tiempo asignado. Conveniente antes de continuar con el script después de un retraso en la red.
- [UO.CheckLOS](ES-UO-Topic-world-geometry#uo-checklos) — Comprueba la transitabilidad local de una línea entre dos puntos del mapa mediante CheckPortableLineOfSight.
- [UO.CircleTrans](ES-UO-Topic-client-ui#uo-circletrans) — Lee o cambia la configuración del círculo de transparencia del perfil activo.
- [UO.ClearBadLocationList](ES-UO-Topic-search#uo-clearbadlocationlist) — Elimina todos los pares guardados por SetBadLocation.
- [UO.ClearBadObjectList](ES-UO-Topic-search#uo-clearbadobjectlist) — Elimina todas las reglas type/hue/radius agregadas por SetBadObject en el tiempo de ejecución actual.
- [UO.ClearChatUserIgnore](ES-UO-Topic-speech-chat#uo-clearchatuserignore) — Elimina todos los filtros de nombre del remitente que no distinguen entre mayúsculas y minúsculas JournalManager.
- [UO.ClearClassMask](ES-UO-Topic-combat#uo-clearclassmask) — Elimina una regla de equipo personalizada o todas las reglas del tiempo de ejecución del script actual. Útil antes de reconfigurar conjuntos o deshabilitar la prioridad temporal.
- [UO.ClearContextMenu](ES-UO-Topic-menus-context-menus#uo-clearcontextmenu) — Elimina el modelo de menú contextual local actual.
- [UO.ClearFigures](ES-UO-Topic-client-ui#uo-clearfigures) — Elimina todas las formas de mapas personalizados y sus entradas de tiempo de ejecución.
- [UO.ClearFindList](ES-UO-Topic-search#uo-clearfindlist) — Elimina las definiciones de un conjunto de búsqueda con nombre o de todos los conjuntos AddFindList del tiempo de ejecución actual.
- [UO.ClearGumpsIgnore](ES-UO-Topic-gumps#uo-cleargumpsignore) — Borra ambos conjuntos de tiempo de ejecución ignorados de gump ID y gump serial.
- [UO.ClearIgnoreList](ES-UO-Topic-search#uo-clearignorelist) — Restablece las excepciones de búsqueda. Con un nombre, solo un conjunto type/hue.
- [UO.ClearInfoWindow](ES-UO-Topic-client-ui#uo-clearinfowindow) — Borra las líneas de la ventana de texto del cliente.
- [UO.ClearJournal](ES-UO-Topic-journal#uo-clearjournal) — Elimina líneas del registro local compartido.
- [UO.ClearJournalIgnore](ES-UO-Topic-journal#uo-clearjournalignore) — Elimina todos los filtros de texto JournalManager.
- [UO.ClearShopList](ES-UO-Topic-shops-vendors#uo-clearshoplist) — Vacía las reglas de compra/venta de este propietario y desactiva ambas automatizaciones. Mantiene las definiciones de listas y reglas de botín. No cancela solicitudes ya enviadas al servidor.
- [UO.ClearSystemJournal](ES-UO-Topic-journal#uo-clearsystemjournal) — Elimina líneas con el nombre del autor System.
- [UO.ClearUserStatics](ES-UO-Topic-world-geometry#uo-clearuserstatics) — Elimina todas las entradas de tiempo de ejecución estáticas del usuario y los objetos del administrador estático local.
- [UO.Click](ES-UO-Topic-mouse-keyboard#uo-click) — Envía un solo clic en un objeto a través de GameActions.SingleClick.
- [UO.ClickOnObject](ES-UO-Topic-items#uo-clickonobject) — Envía un solo clic en un objeto a través de GameActions.SingleClick.
- [UO.ClientHide](ES-UO-Topic-client-ui#uo-clienthide) — Oculta serial un artículo cargado u otro personaje solo en la pantalla ClassicUO, incluidos contenedores, muñecos de papel y artículos equipados.
- [UO.ClientInfo](ES-UO-Topic-diagnostics-introspection#uo-clientinfo) — Lee información breve sobre el cliente en ejecución.
- [UO.ClientMarkChar](ES-UO-Topic-client-ui#uo-clientmarkchar) — Actualiza las etiquetas del cliente LastTarget y/o LastAttack.
- [UO.ClientPath](ES-UO-Topic-profiles-configuration#uo-clientpath) — Devuelve el directorio de instalación/ejecutable del cliente.
- [UO.ClientPrint](ES-UO-Topic-client-ui#uo-clientprint) — Muestra un mensaje local sobre el progreso del script o la condición de detención. Lo ves tú, no otros jugadores.
- [UO.ClientPrintEx](ES-UO-Topic-client-ui#uo-clientprintex) — Crea una inscripción visible solo para usted sobre el objeto cargado: por ejemplo, una marca del objetivo seleccionado o una advertencia sobre su personaje.
- [UO.ClientProfilePath](ES-UO-Topic-profiles-configuration#uo-clientprofilepath) — Devuelve el directorio del perfil del cliente actual.
- [UO.ClientRequestObjectTarget](ES-UO-Topic-targeting#uo-clientrequestobjecttarget) — Abre una mira local para seleccionar manualmente un elemento o personaje.
- [UO.ClientRequestTileTarget](ES-UO-Topic-targeting#uo-clientrequesttiletarget) — Abre una mira local para seleccionar manualmente un punto/mosaico u objeto.
- [UO.ClientTargetResponse](ES-UO-Topic-targeting#uo-clienttargetresponse) — Copia el resultado del último ClientRequest* local a una matriz.
- [UO.ClientTargetResponsePresent](ES-UO-Topic-targeting#uo-clienttargetresponsepresent) — Comprueba si se recibió una respuesta a la última solicitud de selección local.
- [UO.CloseClientGump](ES-UO-Topic-gumps#uo-closeclientgump) — Elimina los gumps del servidor local cuyo ServerSerial coincide con el ID pasado.
- [UO.CloseClientUIWindow](ES-UO-Topic-client-ui#uo-closeclientuiwindow) — Cierra la ventana del cliente local del tipo especificado para un objeto específico.
- [UO.CloseHandle](ES-UO-Topic-client-ui#uo-closehandle) — Solicita que la aplicación cliente actual salga a través de Client.Game.Exit.
- [UO.CloseMenu](ES-UO-Topic-menus-context-menus#uo-closemenu) — Cancela todos los menús del servidor antiguo activo mediante CancelForBadNewbie.
- [UO.CloseSimpleGump](ES-UO-Topic-client-ui#uo-closesimplegump) — Cierra localmente un servidor gump que puede cerrarse mediante un índice estricto.
- [UO.CloseUO](ES-UO-Topic-client-connection#uo-closeuo) — Solicita que la aplicación cliente actual salga a través de Client.Game.Exit.
- [UO.ColdResist](ES-UO-Topic-character#uo-coldresist) — Lee el campo de resistencia del personaje actual: frío.
- [UO.ColorPrint](ES-UO-Topic-client-ui#uo-colorprint) — Muestra un mensaje local sobre el progreso del script o la condición de detención. Lo ves tú, no otros jugadores.
- [UO.CommandPrefix](ES-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) — Leer sin argumentos; cambiar con un argumento — prefijo de órdenes del chat.
- [UO.ConColor](ES-UO-Topic-client-ui#uo-concolor) — Establece UO hue para mensajes del sistema posteriores de este tiempo de ejecución de script.
- [UO.ConfirmTrade](ES-UO-Topic-trade#uo-confirmtrade) — Establece el indicador de consentimiento personalizado en el intercambio seleccionado.
- [UO.Connect](ES-UO-Topic-client-connection#uo-connect) — Solicita conexión o reconexión de la sesión actual del cliente.
- [UO.Connected](ES-UO-Topic-client-connection#uo-connected) — Comprueba si la sesión actual está en el mundo del juego y si su conexión al juego está abierta. Úselo antes de la acción de un personaje o mientras espera la entrada.
- [UO.ConnectedTime](ES-UO-Topic-client-connection#uo-connectedtime) — Devuelve el sello del calendario de la última entrada exitosa del personaje al mundo.
- [UO.ConsoleEntryReply](ES-UO-Topic-menus-context-menus#uo-consoleentryreply) — Responde con texto al mensaje del servidor activo a través de MessageManager.SendServerPromptResponse.
- [UO.ConsoleEntryUnicodeReply](ES-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) — Responde con texto al mensaje del servidor activo a través de MessageManager.SendServerPromptResponse.
- [UO.ConsolePrint](ES-UO-Topic-client-ui#uo-consoleprint) — Muestra un mensaje local sobre el progreso del script o la condición de detención. Lo ves tú, no otros jugadores.
- [UO.ContainerOf](ES-UO-Topic-containers#uo-containerof) — Lee el padre inmediato del elemento.
- [UO.ContainerOff](ES-UO-Topic-containers#uo-containeroff) — Restablece el contenedor de tiempo de ejecución de recepción designado.
- [UO.ConvertIntegerToFlags](ES-UO-Topic-world-geometry#uo-convertintegertoflags) — Analiza una máscara numérica de indicadores de mosaicos en una matriz de nombres de enumeración TileFlag.
- [UO.Count](ES-UO-Topic-search#uo-count) — Realiza una búsqueda y resume las unidades de los elementos encontrados.
- [UO.CountEx](ES-UO-Topic-search#uo-countex) — Cuenta las unidades directamente en el contenedor, sin recorrer bolsas anidadas.
- [UO.CountGround](ES-UO-Topic-search#uo-countground) — Realiza una búsqueda y resume las unidades de los elementos encontrados.

<a name="uo-letter-d"></a>

## D

- [UO.Date](ES-UO-Topic-scripts-runtime#uo-date) — Lee la fecha del calendario local de la computadora con el número YYMMDD. Útil para nombrar una serie diaria de actividades o detectar cambios de fecha.
- [UO.Dead](ES-UO-Topic-character#uo-dead) — Comprueba la muerte del personaje.
- [UO.DeleteFindList](ES-UO-Topic-search#uo-deletefindlist) — Elimina todas las definiciones que coinciden con la lista especificada, lista/type o lista/type/prefijo de color.
- [UO.DeleteIgnoreList](ES-UO-Topic-search#uo-deleteignorelist) — Elimina todo el filtro con nombre o las reglas seleccionadas dentro de él.
- [UO.DeleteJournal](ES-UO-Topic-journal#uo-deletejournal) — Elimina líneas del registro local compartido.
- [UO.DeleteObject](ES-UO-Topic-items#uo-deleteobject) — Elimina el nombre del objeto almacenado de la tabla de tiempo de ejecución.
- [UO.Dex](ES-UO-Topic-character#uo-dex) — Lee la agilidad actual (Dexterity, DEX) del personaje.
- [UO.Dexterity](ES-UO-Topic-character#uo-dexterity) — Lee la agilidad actual (Dexterity, DEX) del personaje.
- [UO.Dir](ES-UO-Topic-movement#uo-dir) — Lee la dirección del carácter del modelo del cliente.
- [UO.Direction](ES-UO-Topic-movement#uo-direction) — Lee la dirección del carácter del modelo del cliente.
- [UO.Disarm](ES-UO-Topic-character#uo-disarm) — Elimina armas y escudos de las manos: capas 1 y 2. No afecta la ropa.
- [UO.Disconnect](ES-UO-Topic-client-connection#uo-disconnect) — Desconecta el transporte del cliente actual o instalado y prepara scripts para la reconexión.
- [UO.DisconnectedTime](ES-UO-Topic-client-connection#uo-disconnectedtime) — Devuelve el sello del calendario de la última vez que se perdió la conexión del juego.
- [UO.Dismount](ES-UO-Topic-character#uo-dismount) — Mount y Dismount envían una solicitud de uso sin doble clic manual ni ataque en modo combate. int es el serial actual del objeto de la capa Mount, no una señal de éxito.
- [UO.Dist](ES-UO-Topic-world-geometry#uo-dist) — Calcula la distancia en celdas entre dos puntos del mundo: la mayor de las diferencias absolutas entre X e Y.
- [UO.Drag](ES-UO-Topic-items#uo-drag) — Levanta un elemento específico al cursor; un formulario separado de cuatro argumentos arrastra el mouse en una ventana de Windows.
- [UO.DragItem](ES-UO-Topic-items#uo-dragitem) — Selecciona un elemento específico y lo recuerda durante DropItem este tiempo de ejecución.
- [UO.Dress](ES-UO-Topic-character#uo-dress) — Restaura un conjunto de ropa con nombre previamente guardado.
- [UO.DressSavedSet](ES-UO-Topic-character#uo-dresssavedset) — Restaura un conjunto de ropa guardada llamando a UO.SetDress() sin nombre.
- [UO.DressSpeed](ES-UO-Topic-character#uo-dressspeed) — Lee o establece la pausa entre las operaciones de vestirse/desvestirse en el tiempo de ejecución actual. Ayuda a evitar enviar una serie de acciones demasiado rápido para las reglas del servidor.
- [UO.Drop](ES-UO-Topic-items#uo-drop) — Realiza una transferencia completa del elemento especificado, por defecto al suelo debajo del personaje.
- [UO.DropCheckCoord](ES-UO-Topic-items#uo-dropcheckcoord) — Lee o cambia la verificación del rango de coordenadas al dejar caer objetos al suelo.
- [UO.DropDelay](ES-UO-Topic-items#uo-dropdelay) — Lee o cambia el retraso de tiempo de ejecución GrabDelay utilizado por las transferencias de artículos.
- [UO.DropHere](ES-UO-Topic-items#uo-drophere) — Transfiere todo el elemento/pila especificado al suelo en el punto actual del personaje.
- [UO.DropItem](ES-UO-Topic-items#uo-dropitem) — Restablece un elemento previamente recogido exitosamente por Drag/DragItem en el mismo tiempo de ejecución.
- [UO.Dump](ES-UO-Topic-diagnostics-introspection#uo-dump) — Imprime una instantánea de diagnóstico de un objeto conocido por el cliente.
- [UO.Dye](ES-UO-Topic-items#uo-dye) — Utiliza el elemento colorante transferido; el segundo argumento preestablece el objeto UO.Wait-target.

<a name="uo-letter-e"></a>

## E

- [UO.EasyObject](ES-UO-Topic-items#uo-easyobject) — Almacena el nombre del objeto sin una consulta de destino interactiva.
- [UO.EmoteAction](ES-UO-Topic-speech-chat#uo-emoteaction) — Envía el nombre de la cadena de acción/animación del personaje a GameActions.EmoteAction.
- [UO.EmptyContainer](ES-UO-Topic-items#uo-emptycontainer) — Transfiere todo el contenido directo de un cofre, bolsa o cadáver al contenedor especificado.
- [UO.EnergyResist](ES-UO-Topic-character#uo-energyresist) — Lee el campo de resistencia del personaje actual: energía.
- [UO.Equip](ES-UO-Topic-character#uo-equip) — Equipa el elemento seleccionado en la capa especificada de tu personaje.
- [UO.EquipDressSet](ES-UO-Topic-character#uo-equipdressset) — Nombre alternativo DressSavedSet: Restaura el mismo conjunto de ropa sin nombre.
- [UO.EquipItems](ES-UO-Topic-character#uo-equipitems) — Equipa un artículo o una variedad de artículos. La capa de cada artículo está determinada por sus datos de uso, por lo que el artículo se puede poner desde una mochila.
- [UO.EquipLastWeapon](ES-UO-Topic-character#uo-equiplastweapon) — Solicita reequipamiento de los últimos elementos guardados a mano derecha e izquierda.
- [UO.EquipT](ES-UO-Topic-character#uo-equipt) — Busca un objeto en la mochila por su gráfico y solicita equiparlo en la capa indicada.
- [UO.Equipt](ES-UO-Topic-character#uo-equipt-integer) — Solicita equipar un objeto por capa numérica y gráfico. Indica si el cliente aceptó la solicitud.
- [UO.EUO2ID](ES-UO-Topic-conversion-compatibility#uo-euo2id) — Decodifica la notación literal EasyUO en base 26 con A=0.
- [UO.EUO2Inj](ES-UO-Topic-conversion-compatibility#uo-euo2inj) — Decodifica la notación literal EasyUO en base 26 con A=0.
- [UO.EUO2Type](ES-UO-Topic-conversion-compatibility#uo-euo2type) — Decodifica la notación literal EasyUO en base 26 con A=0.
- [UO.Exec](ES-UO-Topic-scripts-runtime#uo-exec) — Ejecuta un comando de juego de texto o ejecuta un delegado C# registrado o un archivo C# cargado.
- [UO.Exists](ES-UO-Topic-items#uo-exists) — Comprueba la presencia de un objeto no eliminado en el mundo local del cliente.
- [UO.ExtChangeProfile](ES-UO-Topic-profiles-configuration#uo-extchangeprofile) — Cambia el perfil seleccionado para la siguiente conexión de autocliente cuando se desconecta la sesión.
- [UO.ExtendedInfo](ES-UO-Topic-diagnostics-introspection#uo-extendedinfo) — Devuelve cuatro campos de la configuración de conexión del cliente actual.

<a name="uo-letter-f"></a>

## F

- [UO.FillInfoWindow](ES-UO-Topic-client-ui#uo-fillinfowindow) — Agrega una línea a una ventana de texto y la muestra.
- [UO.FillNewWindow](ES-UO-Topic-client-ui#uo-fillnewwindow) — Sustituye el contenido de la ventana de texto del cliente por el texto indicado y muestra la ventana.
- [UO.FilterSpeech](ES-UO-Topic-speech-chat#uo-filterspeech) — Habilita o deshabilita el filtro de voz del cliente.
- [UO.FilterWeather](ES-UO-Topic-sound-visual-environment#uo-filterweather) — Activa o desactiva el filtro meteorológico del cliente.
- [UO.FindAnyType](ES-UO-Topic-search#uo-findanytype) — Encuentra el mobile cargado más cercano a uno de los cuerpos graphic dados.
- [UO.FindAtCoord](ES-UO-Topic-search#uo-findatcoord) — Busca objetos del mundo cargados en un mosaico X/Y exacto del mapa actual.
- [UO.FindByNotoriety](ES-UO-Topic-search#uo-findbynotoriety) — Encuentra el otro personaje más cercano/NPC con uno de los estados de notoriedad especificados.
- [UO.FindCount](ES-UO-Topic-search#uo-findcount) — Lee el número de unos en la pila especificada si se pasa ID. La forma sin argumentos conserva un significado separado: el número de objetos de la última búsqueda.
- [UO.FindDistance](ES-UO-Topic-search#uo-finddistance) — Lee o modifica el radio de búsqueda horizontal predeterminado.
- [UO.FindFullQuantity](ES-UO-Topic-search#uo-findfullquantity) — Lee el número total de unidades en la última instantánea de búsqueda.
- [UO.FindItem](ES-UO-Topic-search#uo-finditem) — Lee el serial del primer resultado de la última búsqueda regular.
- [UO.FindList](ES-UO-Topic-search#uo-findlist) — Busca elementos descargados o móviles en múltiples type/hue. Devuelve el primer serial como una cadena y almacena el resultado ordenado completo para FindItem, FindCount y GetFoundItems.
- [UO.FindMan](ES-UO-Topic-search-Part-2#uo-findman) — Encuentra uno serial por notoriedad, distancia, altura, cuerpo y hue. Se utiliza para preseleccionar un objetivo sin ataque automático.
- [UO.FindMobile](ES-UO-Topic-search-Part-2#uo-findmobile) — Encuentra el personaje/criatura cargado más cercano usando filtros de cadena conjunta. El propio jugador queda excluido.
- [UO.FindNotoriety](ES-UO-Topic-search-Part-2#uo-findnotoriety) — Busca otro mobile uno por uno body/type y notoriedad permitida.
- [UO.FindQuantity](ES-UO-Topic-search-Part-2#uo-findquantity) — Lee la cantidad actual en el primer resultado de la búsqueda.
- [UO.FindType](ES-UO-Topic-search-Part-2#uo-findtype) — Busca entre elementos y personajes ya descargados por el cliente.
- [UO.FindTypeEx](ES-UO-Topic-search-Part-2#uo-findtypeex) — Busca un gráfico y color en un contenedor o en el suelo y devuelve uno encontrado ID.
- [UO.FindTypesArrayEx](ES-UO-Topic-search-Part-2#uo-findtypesarrayex) — En un recorrido busca diferentes gráficos, colores y contenedores y devuelve el encontrado ID. La lista completa se lee a través de GetFoundItems.
- [UO.FindVertical](ES-UO-Topic-search-Part-2#uo-findvertical) — Lee o modifica la diferencia de altura permitida en la búsqueda predeterminada.
- [UO.FireResist](ES-UO-Topic-character#uo-fireresist) — Lee el campo de resistencia del personaje actual: fuego.
- [UO.Flying](ES-UO-Topic-character#uo-flying) — Comprueba si el personaje está volando actualmente.
- [UO.Follow](ES-UO-Topic-movement#uo-follow) — Habilita el seguimiento en segundo plano del carácter cargado/NPC o el movimiento al punto X, Y, Z.
- [UO.FollowAccuracyZ](ES-API-UO-FollowAccuracyZ) — Lee o establece la diferencia máxima de altura Z para `Follow` por ID de personaje o NPC.
- [UO.Followers](ES-UO-Topic-mobiles#uo-followers) — Ayuda a decidir de antemano si el personaje tiene suficiente espacio para la siguiente criatura domesticada o convocada.
- [UO.FollowersMax](ES-UO-Topic-mobiles#uo-followersmax) — Ayuda a decidir de antemano si el personaje tiene suficiente espacio para la siguiente criatura domesticada o convocada.
- [UO.FollowState](ES-API-UO-FollowState) — Devuelve el estado de la ruta Follow que pertenece a la ejecución actual del script.
- [UO.FontColor](ES-UO-Topic-client-ui#uo-fontcolor) — Establece hue en el UO.UOAMessage local posterior de este script. No cambia el color del habla del personaje, ni el tema normal UO.Print, InfoFindList o IDE.
- [UO.Forget](ES-UO-Topic-items#uo-forget) — Sin un mensaje, elimina el nombre almacenado de los objetos en tiempo de ejecución.
- [UO.FoundedParamId](ES-UO-Topic-journal#uo-foundedparamid) — Devuelve el número de la alternativa del patrón de búsqueda coincidente.
- [UO.Frozen](ES-UO-Topic-character#uo-frozen) — Comprueba la bandera de parálisis del personaje conocida por el cliente.
- [UO.FunRunning](ES-UO-Topic-scripts-runtime#uo-funrunning) — Comprueba si se ejecuta la devolución de llamada C# registrada con el nombre especificado. El resultado 1 habilita la pausa manual; una tarea completada o cancelada da 0.

<a name="uo-letter-g"></a>

## G

- [UO.GameServerIPString](ES-UO-Topic-client-connection#uo-gameserveripstring) — Lee la dirección del servidor configurado desde la configuración global del cliente.
- [UO.GetAbilityID](ES-UO-Topic-combat#uo-getabilityid) — Resuelve el nombre de la habilidad del arma o la cadena numérica en el directorio del cliente ID.
- [UO.GetAbilityName](ES-UO-Topic-combat#uo-getabilityname) — Devuelve el nombre de la habilidad de un arma desde su directorio ID.
- [UO.GetActiveAbility](ES-UO-Topic-combat#uo-getactiveability) — Lee el nombre de la habilidad de combate activada de tu personaje.
- [UO.GetAlive](ES-UO-Topic-character#uo-getalive) — Comprueba la presencia de un objeto sin signos de muerte.
- [UO.GetAltName](ES-UO-Topic-items#uo-getaltname) — Lee el título del personaje conocido por el cliente: por ejemplo, profesión o firma después del nombre.
- [UO.GetArmor](ES-UO-Topic-character#uo-getarmor) — Lee el campo de resistencia del personaje actual: armadura física/resistencia.
- [UO.GetArrayLength](ES-UO-Topic-files-json-data#uo-getarraylength) — Cuenta las celdas de la matriz inmediata para una iteración limitada y una lectura segura del índice.
- [UO.GetARStatus](ES-UO-Topic-character#uo-getarstatus) — Lee el indicador para la reconexión automática de la sesión actual del administrador o del cliente global.
- [UO.GetAutoBuyDelay](ES-UO-Topic-shops-vendors#uo-getautobuydelay) — retraso de las compras automáticas.
- [UO.GetAutoSellDelay](ES-UO-Topic-shops-vendors#uo-getautoselldelay) — retraso de las ventas automáticas.
- [UO.GetBuffBarInfo](ES-UO-Topic-buffs-effects#uo-getbuffbarinfo) — Devuelve una instantánea de los iconos de mejora del personaje actual.
- [UO.GetCharsListForShard](ES-UO-Topic-client-connection#uo-getcharslistforshard) — Devuelve los nombres de los personajes del fragmento actual conocido por el cliente.
- [UO.GetCliloc](ES-UO-Topic-localization#uo-getcliloc) — Lee el texto de propiedades del objeto terminado de OPL. GetTooltip y GetCliloc son sinónimos.
- [UO.GetClilocByID](ES-UO-Topic-localization#uo-getclilocbyid) — Traduce la plantilla cliloc de los archivos del juego y sustituye los parámetros pasados.
- [UO.GetColdResist](ES-UO-Topic-character#uo-getcoldresist) — Lee el campo de resistencia del personaje actual: frío.
- [UO.GetColor](ES-UO-Topic-items#uo-getcolor) — Lee el objeto hue y lo formatea como una cadena hexadecimal.
- [UO.GetContent](ES-UO-Topic-containers#uo-getcontent) — Lee el contenido directo de un contenedor o artículos cargados en el suelo.
- [UO.GetContextMenu](ES-UO-Topic-menus-context-menus#uo-getcontextmenu) — Lee las cadenas de elementos del modelo de menú contextual actual.
- [UO.GetDead](ES-UO-Topic-character#uo-getdead) — Comprueba la muerte del personaje.
- [UO.GetDex](ES-UO-Topic-character#uo-getdex) — Lee la agilidad actual (Dexterity, DEX) del personaje.
- [UO.GetDexterity](ES-UO-Topic-character#uo-getdexterity) — Lee la agilidad actual (Dexterity, DEX) del personaje.
- [UO.GetDir](ES-UO-Topic-movement#uo-getdir) — Lee la dirección del carácter del modelo del cliente.
- [UO.GetDirection](ES-UO-Topic-movement#uo-getdirection) — Lee la dirección del carácter del modelo del cliente.
- [UO.GetDistance](ES-UO-Topic-world-geometry#uo-getdistance) — Mide la distancia en celdas en función de las diferencias máximas X/Y. Esta es una estimación geométrica sin búsqueda de caminos.
- [UO.GetEasyUO](ES-UO-Topic-profiles-configuration#uo-geteasyuo) — Lee una cadena del registro de Windows del usuario EasyUO.
- [UO.GetEnergyResist](ES-UO-Topic-character#uo-getenergyresist) — Lee el campo de resistencia del personaje actual: energía.
- [UO.GetEquipment](ES-UO-Topic-character-Part-2#uo-getequipment) — Lee la lista de equipos en capas de objetos distintos de cero.
- [UO.GetFindedList](ES-UO-Topic-search-Part-2#uo-getfindedlist) — Crea una copia de la lista ID de la última búsqueda normal.
- [UO.GetFireResist](ES-UO-Topic-character-Part-2#uo-getfireresist) — Lee el campo de resistencia del personaje actual: fuego.
- [UO.GetFlags](ES-UO-Topic-items#uo-getflags) — Lee la máscara de bits Entity.Flags de un objeto conocido local.
- [UO.GetFlying](ES-UO-Topic-character-Part-2#uo-getflying) — Comprueba si el personaje está volando actualmente.
- [UO.GetFollowers](ES-UO-Topic-mobiles#uo-getfollowers) — Ayuda a decidir de antemano si el personaje tiene suficiente espacio para la siguiente criatura domesticada o convocada.
- [UO.GetFollowersMax](ES-UO-Topic-mobiles#uo-getfollowersmax) — Ayuda a decidir de antemano si el personaje tiene suficiente espacio para la siguiente criatura domesticada o convocada.
- [UO.GetFoundedText](ES-UO-Topic-journal#uo-getfoundedtext) — Devuelve el texto de la entrada de registro seleccionada.
- [UO.GetFoundedTextColor](ES-UO-Topic-journal#uo-getfoundedtextcolor) — Devuelve el color de la entrada de registro seleccionada.
- [UO.GetFoundedTextID](ES-UO-Topic-journal#uo-getfoundedtextid) — Devuelve el número de la alternativa del patrón de búsqueda coincidente.
- [UO.GetFoundedTextIndex](ES-UO-Topic-journal#uo-getfoundedtextindex) — Devuelve el índice actual de la entrada seleccionada, si todavía está almacenado en el registro.
- [UO.GetFoundedTextSerial](ES-UO-Topic-journal#uo-getfoundedtextserial) — Devuelve serial el autor de la entrada de diario seleccionada.
- [UO.GetFoundedTextTimer](ES-UO-Topic-journal#uo-getfoundedtexttimer) — Devuelve la marca de tiempo de milisegundos de la entrada de registro seleccionada.
- [UO.GetFoundItems](ES-UO-Topic-search-Part-2#uo-getfounditems) — Crea una copia de la lista ID de la última búsqueda normal.
- [UO.GetFrozen](ES-UO-Topic-character-Part-2#uo-getfrozen) — Comprueba la bandera de parálisis del personaje conocida por el cliente.
- [UO.GetGlobal](ES-UO-Topic-profiles-configuration#uo-getglobal) — Lee por clave un valor de texto compartido por scripts y perfiles.
- [UO.GetGlobalShared](ES-API-UO-GetGlobalShared) — Lee por clave un valor de texto compartido por scripts y perfiles.
- [UO.GetGold](ES-UO-Topic-character-Part-2#uo-getgold) — Lee la cantidad de oro del estado actual del personaje.
- [UO.GetGraphic](ES-UO-Topic-items#uo-getgraphic) — Lee el graphic de un elemento o el body de un carácter y lo devuelve en texto hexadecimal.
- [UO.GetGump](ES-UO-Topic-gumps#uo-getgump) — Lee un campo del servidor seleccionado. Le permite configurar explícitamente el selector de ventana.
- [UO.GetGumpButtonsDescription](ES-UO-Topic-gumps#uo-getgumpbuttonsdescription) — Devuelve descripciones de los botones regulares de gump del servidor.
- [UO.GetGumpCount](ES-UO-Topic-gumps#uo-getgumpcount) — Versión corta GetGumpsCount: número de servidores activos.
- [UO.GetGumpFullLines](ES-UO-Topic-gumps#uo-getgumpfulllines) — Devuelve descripciones de todos los elementos vivos, incluidos los gumps de servidor anidados.
- [UO.GetGumpID](ES-UO-Topic-gumps#uo-getgumpid) — Lee el ID del tipo de ventana GumpID del índice gump del servidor.
- [UO.GetGumpInfo](ES-UO-Topic-gumps#uo-getgumpinfo) — Devuelve una instantánea coherente de los identificadores y elementos de un único servidor gump.
- [UO.GetGumpsCount](ES-UO-Topic-gumps#uo-getgumpscount) — Devuelve el número de gumps activos del servidor.
- [UO.GetGumpSerial](ES-UO-Topic-gumps#uo-getgumpserial) — Lee serial propietario de instancia/ventana por índice de gump del servidor.
- [UO.GetGumpShortLines](ES-UO-Topic-gumps#uo-getgumpshortlines) — Devuelve descripciones de elementos de texto y botones del servidor gump.
- [UO.GetGumpTextLines](ES-UO-Topic-gumps#uo-getgumptextlines) — Devuelve textos no vacíos de etiquetas, HTML, campos de entrada y etiquetas de conmutadores gump del servidor.
- [UO.GetHidden](ES-UO-Topic-character-Part-2#uo-gethidden) — Pone a prueba el sigilo del personaje.
- [UO.GetHP](ES-UO-Topic-character-Part-2#uo-gethp) — Lee el estado actual del modelo local.
- [UO.GetIgnoreList](ES-UO-Topic-search-Part-2#uo-getignorelist) — Muestra ID específico agregado al filtro serial a través de Ignore.
- [UO.GetInfo](ES-UO-Topic-diagnostics-introspection#uo-getinfo) — Devuelve el nombre del personaje solo para el selector de caracteres exacto.
- [UO.GetInt](ES-UO-Topic-character-Part-2#uo-getint) — Lee la inteligencia actual (Intelligence, INT) del personaje.
- [UO.GetIntelligence](ES-UO-Topic-character-Part-2#uo-getintelligence) — Lee la inteligencia actual (Intelligence, INT) del personaje.
- [UO.GetJournal](ES-UO-Topic-journal#uo-getjournal) — Lee el texto de una línea en el índice actual y selecciona esa entrada para GetFoundedText/Línea*.
- [UO.GetJournalColor](ES-UO-Topic-journal#uo-getjournalcolor) — Lee el campo hue de una cadena en el índice actual, sin cambiar la entrada seleccionada.
- [UO.GetJournalSerial](ES-UO-Topic-journal#uo-getjournalserial) — Lee el campo serial de una cadena en el índice actual, sin cambiar la entrada seleccionada.
- [UO.GetLandscapeTile](ES-UO-Topic-world-geometry#uo-getlandscapetile) — Lee la tierra de una celda de la tarjeta actual.
- [UO.GetLandTileAt](ES-UO-Topic-world-geometry#uo-getlandtileat) — Devuelve el registro de terreno extendido de la celda seleccionada.
- [UO.GetLandTileData](ES-UO-Topic-world-geometry#uo-getlandtiledata) — Lee el registro de referencia terrestre extendido de Tiledata.
- [UO.GetLandTilesArray](ES-UO-Topic-world-geometry#uo-getlandtilesarray) — Busca mosaicos de tierra en graphic/type en un rectángulo.
- [UO.GetLandTilesArrayEx](ES-UO-Topic-world-geometry#uo-getlandtilesarrayex) — Busca mosaicos de tierra en graphic/type en un rectángulo.
- [UO.GetLastMenuItems](ES-UO-Topic-menus-context-menus#uo-getlastmenuitems) — Lee los elementos del menú del servidor antiguo ya abierto.
- [UO.GetLayer](ES-UO-Topic-items#uo-getlayer) — Lee el nombre de la capa de equipo que ocupa un objeto.
- [UO.GetLayerCount](ES-UO-Topic-world-geometry#uo-getlayercount) — Cuenta registros de geometría no terrestre en una celda.
- [UO.GetLife](ES-UO-Topic-character-Part-2#uo-getlife) — Lee el estado actual del modelo local.
- [UO.GetLocked](ES-UO-Topic-items#uo-getlocked) — Comprueba si hay parálisis mobile.
- [UO.GetLuck](ES-UO-Topic-character-Part-2#uo-getluck) — Lee el contador de estado de tu personaje: puntos de suerte.
- [UO.GetMana](ES-UO-Topic-character-Part-2#uo-getmana) — Lee el maná actual del modelo local.
- [UO.GetMapCell](ES-UO-Topic-world-geometry#uo-getmapcell) — Lee graphic, altura y banderas de tierra en un cuadrado del mapa.
- [UO.GetMaxHP](ES-UO-Topic-character-Part-2#uo-getmaxhp) — Lee la salud máxima del modelo local.
- [UO.GetMaxLife](ES-UO-Topic-character-Part-2#uo-getmaxlife) — Lee la salud máxima del modelo local.
- [UO.GetMaxMana](ES-UO-Topic-character-Part-2#uo-getmaxmana) — Lee el maná máximo del modelo local.
- [UO.GetMaxStam](ES-UO-Topic-character-Part-2#uo-getmaxstam) — Lee la resistencia máxima del modelo local.
- [UO.GetMaxStamina](ES-UO-Topic-character-Part-2#uo-getmaxstamina) — Lee la resistencia máxima del modelo local.
- [UO.GetMaxWeight](ES-UO-Topic-character-Part-2#uo-getmaxweight) — Lee el contador de estado de tu personaje: peso máximo en piedras.
- [UO.GetMenuItems](ES-UO-Topic-menus-context-menus#uo-getmenuitems) — Lee los elementos del menú del servidor antiguo ya abierto.
- [UO.GetMenuItemsEx](ES-UO-Topic-menus-context-menus#uo-getmenuitemsex) — Lee los elementos del menú del servidor antiguo ya abierto.
- [UO.GetMobile](ES-UO-Topic-mobiles#uo-getmobile) — Recopila un registro compacto de propiedades una por una ID.
- [UO.GetMobiles](ES-UO-Topic-mobiles#uo-getmobiles) — Obtiene una matriz ID de caracteres cargados coincidentes/NPC.
- [UO.GetMultiAllParts](ES-UO-Topic-multis-houses#uo-getmultiallparts) — Lee registros de un componente de una casa.
- [UO.GetMultiPartsAtPosition](ES-UO-Topic-multis-houses#uo-getmultipartsatposition) — Lee los componentes de las casas en la celda mundial especificada.
- [UO.GetMultis](ES-UO-Topic-multis-houses#uo-getmultis) — Lista de objetos cargados reconocidos por el cliente como home/multi.
- [UO.GetName](ES-UO-Topic-items#uo-getname) — Lee el nombre de un elemento o personaje conocido por el cliente.
- [UO.GetNextStepZ](ES-UO-Topic-world-geometry#uo-getnextstepz) — Calcula la altura estimada del siguiente paso en la dirección especificada.
- [UO.GetNotoriety](ES-UO-Topic-mobiles#uo-getnotoriety) — Lee la reputación del personaje desde el modelo del cliente.
- [UO.GetParalisa](ES-UO-Topic-character-Part-2#uo-getparalisa) — Comprueba la bandera de parálisis del personaje conocida por el cliente.
- [UO.GetParalysed](ES-UO-Topic-character-Part-2#uo-getparalysed) — Comprueba la bandera de parálisis del personaje conocida por el cliente.
- [UO.GetParalyzed](ES-UO-Topic-character-Part-2#uo-getparalyzed) — Comprueba la bandera de parálisis del personaje conocida por el cliente.
- [UO.GetParent](ES-UO-Topic-containers#uo-getparent) — Lee el padre inmediato del elemento.
- [UO.GetPathArray](ES-UO-Topic-movement#uo-getpatharray) — Devuelve la ruta desde la posición actual del personaje a X/Y sin realizar ningún movimiento.
- [UO.GetPathArray3D](ES-UO-Topic-movement#uo-getpatharray3d) — Calcula una matriz del camino completo entre dos puntos del mundo con control de altura y filtros adicionales.
- [UO.GetPauseScriptOnDisconnectStatus](ES-UO-Topic-scripts-runtime#uo-getpausescriptondisconnectstatus) — Lee la política de pausa al desconectarse del propietario de la ejecución C# actual.
- [UO.GetPetsCurrent](ES-UO-Topic-mobiles#uo-getpetscurrent) — Ayuda a decidir de antemano si el personaje tiene suficiente espacio para la siguiente criatura domesticada o convocada.
- [UO.GetPetsMax](ES-UO-Topic-mobiles#uo-getpetsmax) — Ayuda a decidir de antemano si el personaje tiene suficiente espacio para la siguiente criatura domesticada o convocada.
- [UO.GetPhysicalResist](ES-UO-Topic-character-Part-2#uo-getphysicalresist) — Lee el campo de resistencia del personaje actual: armadura física/resistencia.
- [UO.GetPing](ES-UO-Topic-client-connection#uo-getping) — Lee el retraso de respuesta del servidor del juego. Sin argumento, utiliza la última dimensión; con un tiempo de espera solicita una nueva respuesta.
- [UO.GetPlayerStatusText](ES-UO-Topic-character-Part-2#uo-getplayerstatustext) — Genera un texto breve del nombre y la salud del objeto.
- [UO.GetPoisoned](ES-UO-Topic-character-Part-2#uo-getpoisoned) — Comprueba el envenenamiento del personaje.
- [UO.GetPoisonResist](ES-UO-Topic-character-Part-2#uo-getpoisonresist) — Lee el campo de resistencia del personaje actual: veneno.
- [UO.GetPrice](ES-UO-Topic-shops-vendors#uo-getprice) — Lee el Artículo.Precio conocido por el cliente para el artículo serial.
- [UO.GetProfile](ES-UO-Topic-profiles-configuration#uo-getprofile) — Lee la descripción del carácter público que envía el servidor para la ventana Perfil.
- [UO.GetQuantity](ES-UO-Topic-items#uo-getquantity) — Lee el número de unidades en una pila de artículos.
- [UO.GetQuestArrow](ES-UO-Topic-quests-virtues#uo-getquestarrow) — Lee la posición de la flecha de la tarea servidor. Permite que el script sepa hacia dónde apunta la flecha recibida del servidor; no lee el comando Track.
- [UO.GetRace](ES-UO-Topic-character-Part-2#uo-getrace) — Lee la raza del personaje del modelo del cliente.
- [UO.GetResist](ES-UO-Topic-character-Part-2#uo-getresist) — Lee una de las resistencias de tu personaje usando un selector numérico o de cadena.
- [UO.GetResistCold](ES-UO-Topic-character-Part-2#uo-getresistcold) — Lee el campo de resistencia del personaje actual: frío.
- [UO.GetResistEnergy](ES-UO-Topic-character-Part-2#uo-getresistenergy) — Lee el campo de resistencia del personaje actual: energía.
- [UO.GetResistFire](ES-UO-Topic-character-Part-2#uo-getresistfire) — Lee el campo de resistencia del personaje actual: fuego.
- [UO.GetResistPhysical](ES-UO-Topic-character-Part-2#uo-getresistphysical) — Lee el campo de resistencia del personaje actual: armadura física/resistencia.
- [UO.GetResistPoison](ES-UO-Topic-character-Part-2#uo-getresistpoison) — Lee el campo de resistencia del personaje actual: veneno.
- [UO.GetRun](ES-UO-Topic-movement#uo-getrun) — Comprueba la bandera de ejecución en la última dirección conocida mobile.
- [UO.GetRunMountTimer](ES-UO-Topic-movement#uo-getrunmounttimer) — Muestra el intervalo configurado de un paso de carrera de un caballo en milisegundos.
- [UO.GetRunUnMountTimer](ES-UO-Topic-movement#uo-getrununmounttimer) — Muestra el intervalo configurado de un paso de caminata en milisegundos. Útil para comprobar el modo, estimar el tiempo y guardar la configuración antes de reducir la velocidad temporalmente.
- [UO.GetScriptName](ES-UO-Topic-scripts-runtime#uo-getscriptname) — Lee el nombre para mostrar de la ejecución activa.
- [UO.GetScriptPath](ES-UO-Topic-scripts-runtime#uo-getscriptpath) — Lee la ruta del archivo fuente de inicio activo.
- [UO.GetScriptsCount](ES-UO-Topic-scripts-runtime#uo-getscriptscount) — Cuenta las ejecuciones activas en este cliente.
- [UO.GetScriptsList](ES-UO-Topic-scripts-runtime#uo-getscriptslist) — Devuelve los índices de script numéricos actuales.
- [UO.GetScriptState](ES-UO-Topic-scripts-runtime#uo-getscriptstate) — Lee el estado de ejecución por índice.
- [UO.GetSerial](ES-UO-Topic-items#uo-getserial) — Resuelve el nombre del objeto en su serial y formatea serial como una cadena hexadecimal.
- [UO.GetSex](ES-UO-Topic-character-Part-3#uo-getsex) — Lee el código de género y raza del modelo del cliente.
- [UO.GetShopList](ES-UO-Topic-shops-vendors#uo-getshoplist) — Lee los productos de la última oferta activa del vendedor NPC. Le permite consultar el tipo, cantidad y precio antes de comprar o vender.
- [UO.GetSkillCap](ES-UO-Topic-skills#uo-getskillcap) — Lee el límite de habilidades recibido del servidor.
- [UO.GetSkillCurrentValue](ES-UO-Topic-skills#uo-getskillcurrentvalue) — Lee el valor efectivo de la habilidad con modificadores.
- [UO.GetSkillLockState](ES-UO-Topic-skills#uo-getskilllockstate) — Lee el modo de cambio de habilidad local.
- [UO.GetSkillValue](ES-UO-Topic-skills#uo-getskillvalue) — Lee el valor base de la habilidad sin modificadores.
- [UO.GetStam](ES-UO-Topic-character-Part-3#uo-getstam) — Lee la resistencia actual del modelo local.
- [UO.GetStamina](ES-UO-Topic-character-Part-3#uo-getstamina) — Lee la resistencia actual del modelo local.
- [UO.GetStaticArt](ES-UO-Topic-world-geometry#uo-getstaticart) — Obtiene una única imagen gráfica de los archivos gráficos de Ultima Online instalados y la devuelve a la memoria en formato BMP.
- [UO.GetStaticTileAt](ES-UO-Topic-world-geometry#uo-getstatictileat) — Devuelve un registro extendido de un único registro sobre el suelo de la celda seleccionada.
- [UO.GetStaticTileData](ES-UO-Topic-world-geometry#uo-getstatictiledata) — Lee la entrada de referencia extendida estática graphic de Tiledata.
- [UO.GetStaticTiles](ES-UO-Topic-world-geometry#uo-getstatictiles) — Lee entradas sobre el suelo en una celda del mapa actual.
- [UO.GetStaticTilesArray](ES-UO-Topic-world-geometry#uo-getstatictilesarray) — Busca entradas estáticas/multielementos/elementos por graphic/type en un rectángulo.
- [UO.GetStaticTilesArrayEx](ES-UO-Topic-world-geometry#uo-getstatictilesarrayex) — Busca entradas estáticas/multielementos/elementos por graphic/type en un rectángulo.
- [UO.GetStatLockState](ES-UO-Topic-character-Part-3#uo-getstatlockstate) — Lee el modo de cambio de característica local.
- [UO.GetStatus](ES-UO-Topic-character-Part-3#uo-getstatus) — Envía una solicitud al servidor para conocer el estado del mobile especificado.
- [UO.GetStr](ES-UO-Topic-character-Part-3#uo-getstr) — Lee la potencia actual (Strength, Str) del personaje.
- [UO.GetStrength](ES-UO-Topic-character-Part-3#uo-getstrength) — Lee la potencia actual (Strength, Str) del personaje.
- [UO.GetSurfaceZ](ES-UO-Topic-world-geometry#uo-getsurfacez) — Lee la altura promedio de la superficie del suelo en una celda.
- [UO.GetTileFlags](ES-UO-Topic-world-geometry#uo-gettileflags) — Lee la máscara de bits de propiedad graphic de la entrada de datos de mosaico.
- [UO.GetTileHeight](ES-UO-Topic-world-geometry#uo-gettileheight) — Lee la altura graphic de la entrada de datos del mosaico.
- [UO.GetTileLayer](ES-UO-Topic-world-geometry#uo-gettilelayer) — Lee el número de capa de equipo de la entrada de datos del mosaico.
- [UO.GetTileName](ES-UO-Topic-world-geometry#uo-gettilename) — Lee el nombre graphic de la entrada de datos del mosaico.
- [UO.GetTileXYM](ES-UO-Topic-world-geometry#uo-gettilexym) — Lee el graphic ID coincidente de la cadena de objetos de la celda de la tarjeta de juego actualmente cargada.
- [UO.GetTitle](ES-UO-Topic-character-Part-3#uo-gettitle) — Lee el título del personaje conocido por el cliente: por ejemplo, profesión o firma después del nombre.
- [UO.GetTooltip](ES-UO-Topic-items#uo-gettooltip) — Lee el texto de propiedades del objeto terminado de OPL. GetTooltip y GetCliloc son sinónimos.
- [UO.GetTooltipRec](ES-UO-Topic-items#uo-gettooltiprec) — Lee propiedades estructuradas: cliloc ID y parámetros de cada entrada OPL.
- [UO.GetTradeContainer](ES-UO-Topic-trade#uo-gettradecontainer) — Devuelve el número serial de uno de los dos contenedores de intercambio.
- [UO.GetTradeOpponent](ES-UO-Topic-trade#uo-gettradeopponent) — Devuelve el numérico serial del carácter asociado.
- [UO.GetTradeOpponentName](ES-UO-Topic-trade#uo-gettradeopponentname) — Devuelve el nombre del socio recibido junto con la ventana de intercambio.
- [UO.GetType](ES-UO-Topic-items#uo-gettype) — Lee el numérico graphic de un elemento o body de un carácter.
- [UO.GetUserCodepage](ES-UO-Topic-localization#uo-getusercodepage) — Devuelve Codificación.Predeterminada.CodePage sin leer la configuración del perfil.
- [UO.GetUserStatic](ES-UO-Topic-world-geometry#uo-getuserstatic) — Lee un registro estático de usuario guardado.
- [UO.GetUserStatics](ES-UO-Topic-world-geometry#uo-getuserstatics) — Lee el estado.UserStatics.
- [UO.GetWalkMountTimer](ES-UO-Topic-movement#uo-getwalkmounttimer) — Muestra el intervalo configurado de un paso de marcha a caballo en milisegundos.
- [UO.GetWalkUnmountTimer](ES-UO-Topic-movement#uo-getwalkunmounttimer) — Muestra el intervalo configurado de un paso de caminata en milisegundos. Útil para comprobar el modo, estimar el tiempo y guardar la configuración antes de reducir la velocidad temporalmente.
- [UO.GetWeaponAbilities](ES-UO-Topic-combat#uo-getweaponabilities) — Bridge lee Player.Abilities, aplica el valor ((byte) y 0x7F), almacena ID positivo en el orden original.
- [UO.GetWeight](ES-UO-Topic-character-Part-3#uo-getweight) — Lee el contador de estado de tu personaje: peso actual en piedras.
- [UO.GetWord](ES-UO-Topic-files-json-data#uo-getword) — Obtiene una sola palabra o campo del texto. Útil para analizar coordenadas, una lista de prioridades o configuraciones de script guardadas.
- [UO.GetWordCount](ES-UO-Topic-files-json-data#uo-getwordcount) — Cuenta los campos de texto que no están vacíos. Le permite verificar el número de coordenadas antes de analizar y determinar los límites de enumeración de la lista.
- [UO.GetWorldCell](ES-UO-Topic-world-geometry#uo-getworldcell) — Lee registros terrestres extendidos, registros aéreos y elementos mundiales cargados en el área seleccionada.
- [UO.GetWorldItems](ES-UO-Topic-search-Part-2#uo-getworlditems) — Devuelve una matriz ID de elementos del mundo o el contenedor seleccionado.
- [UO.GetWorldNum](ES-UO-Topic-world-geometry#uo-getworldnum) — Lee el número de tarjeta actual del modelo del cliente.
- [UO.GetWorldTilesArray](ES-UO-Topic-world-geometry#uo-getworldtilesarray) — Lee registros terrestres extendidos, registros aéreos y elementos mundiales cargados en el área seleccionada.
- [UO.GetX](ES-UO-Topic-world-geometry#uo-getx) — Lee el campo X del objeto cargado o carácter actual.
- [UO.GetY](ES-UO-Topic-world-geometry#uo-gety) — Lee el campo Y del objeto cargado o carácter actual.
- [UO.GetYellowBar](ES-UO-Topic-character-Part-3#uo-getyellowbar) — Comprueba la bandera amarilla de la barra de salud mobile.
- [UO.GetZ](ES-UO-Topic-world-geometry-Part-2#uo-getz) — Lee el campo Z del objeto cargado o carácter actual.
- [UO.GListClear](ES-UO-Topic-profiles-configuration#uo-glistclear) — Borra toda la lista temporal antes de una nueva serie de acciones.
- [UO.GListGet](ES-UO-Topic-profiles-configuration#uo-glistget) — Lee un valor de una lista temporal por regla o nombre de contador.
- [UO.GListPosName](ES-UO-Topic-profiles-configuration#uo-glistposname) — Lee el nombre del registro por su posición para enumerar las reglas.
- [UO.GListPosValue](ES-UO-Topic-profiles-configuration#uo-glistposvalue) — Lee el valor de una entrada por posición, como graphic, de una lista previamente completada.
- [UO.GListSet](ES-UO-Topic-profiles-configuration#uo-glistset) — Escribe un valor con nombre en una lista temporal: por ejemplo, graphic reglas de botín o contador de elementos procesados.
- [UO.GListSize](ES-UO-Topic-profiles-configuration#uo-glistsize) — Cuenta las entradas con nombre en una lista temporal para comprobar si están vacías o limitar la fuerza bruta.
- [UO.GlobalChatActiveChannel](ES-UO-Topic-speech-chat#uo-globalchatactivechannel) — Lee ChatManager.CurrentChannelName.
- [UO.GlobalChatChannelsList](ES-UO-Topic-speech-chat#uo-globalchatchannelslist) — Bridge devuelve ChatManager.Channels.Keys.OrderBy(nombre => nombre).
- [UO.GlobalChatJoinChannel](ES-UO-Topic-speech-chat#uo-globalchatjoinchannel) — Solicita la entrada al canal de chat global.
- [UO.GlobalChatLeaveChannel](ES-UO-Topic-speech-chat#uo-globalchatleavechannel) — Solicitudes para abandonar el canal de chat global.
- [UO.GlobalChatSendMsg](ES-UO-Topic-speech-chat#uo-globalchatsendmsg) — Envía un mensaje al chat global.
- [UO.Gold](ES-UO-Topic-character-Part-3#uo-gold) — Lee la cantidad de oro del estado actual del personaje.
- [UO.Grab](ES-UO-Topic-items#uo-grab) — Transfiere un artículo al contenedor especificado/receptor o abre la selección de artículos.
- [UO.Ground](ES-UO-Topic-containers#uo-ground) — Devuelve un designador de terreno especial para el parámetro de búsqueda del contenedor o el destino de transferencia.
- [UO.GumpAutoCheckBox](ES-UO-Topic-gumps#uo-gumpautocheckbox) — Establece el valor del elemento una vez en el primer servidor adecuado; si el elemento aún no existe, guarda la espera.
- [UO.GumpAutoRadiobutton](ES-UO-Topic-gumps#uo-gumpautoradiobutton) — Establece el valor del elemento una vez en el primer servidor adecuado; si el elemento aún no existe, guarda la espera.
- [UO.GumpAutoTextEntry](ES-UO-Topic-gumps#uo-gumpautotextentry) — Establece el valor del elemento una vez en el primer servidor adecuado; si el elemento aún no existe, guarda la espera.
- [UO.GumpExists](ES-UO-Topic-gumps#uo-gumpexists) — Comprueba la presencia de un servidor gump utilizando un selector o el par exacto serial/GumpID.
- [UO.GumpObject](ES-UO-Topic-gumps#uo-gumpobject) — Selecciona un servidor existente para llamadas posteriores.

<a name="uo-letter-h"></a>

## H

- [UO.Help](ES-UO-Topic-diagnostics-introspection#uo-help) — Muestra una ayuda local sobre C# Scripts IDE.
- [UO.HelpRequest](ES-UO-Topic-client-ui#uo-helprequest) — Solicita el menú de ayuda del servidor.
- [UO.Hex2Int](ES-UO-Topic-conversion-compatibility#uo-hex2int) — Convierte un valor numérico o texto numérico en un int.
- [UO.Hidden](ES-UO-Topic-character-Part-3#uo-hidden) — Pone a prueba el sigilo del personaje.
- [UO.Hide](ES-UO-Topic-client-ui#uo-hide) — Hide oculta localmente un objeto cargado sin usar Hiding.
- [UO.HighJournal](ES-UO-Topic-journal#uo-highjournal) — Devuelve el índice de registro máximo disponible.
- [UO.HP](ES-UO-Topic-character-Part-3#uo-hp) — Lee el estado actual del modelo local.
- [UO.HTTP_Body](ES-UO-Topic-http#uo-http_body) — Lee el texto de la última respuesta HTTP de este script.
- [UO.HTTP_Get](ES-UO-Topic-http#uo-http_get) — Carga datos en HTTP/HTTPS. Adecuado para leer configuraciones de su servicio o recibir un archivo; no gestiona la conexión del juego ni ejecuta el código descargado.
- [UO.HTTP_Header](ES-UO-Topic-http#uo-http_header) — Lee los encabezados de la última respuesta HTTP de este script: por ejemplo, Content-Type, para conocer el formato de datos declarado.
- [UO.HTTP_Post](ES-UO-Topic-http#uo-http_post) — Envía un texto a su servicio HTTP utilizando el método POST y devuelve el texto de respuesta.

<a name="uo-letter-i"></a>

## I

- [UO.Ignore](ES-UO-Topic-search-Part-2#uo-ignore) — Agrega o elimina serial de la lista de ignorados de búsqueda normal.
- [UO.IgnoreDistanceCheck](ES-UO-Topic-gameplay-settings#uo-ignoredistancecheck) — Leer sin argumentos; cambiar con un argumento — omisión del control local de distancia.
- [UO.IgnoreOff](ES-UO-Topic-search-Part-2#uo-ignoreoff) — Elimina un serial de la lista de ignorados normal.
- [UO.IgnoreReset](ES-UO-Topic-search-Part-2#uo-ignorereset) — Borra la lista normal de serial ignorados.
- [UO.IgnoreStaminaCheck](ES-UO-Topic-gameplay-settings#uo-ignorestaminacheck) — Leer sin argumentos; cambiar con un argumento — omisión del umbral local de resistencia.
- [UO.Info](ES-UO-Topic-diagnostics-introspection#uo-info) — Muestra los datos de un objeto o criatura cargados. El script recibe el informe como texto.
- [UO.InfoColor](ES-UO-Topic-diagnostics-introspection#uo-infocolor) — Muestra el color de un objeto o personaje. Sin argumentos, el chat pide un objetivo y el script lee el último.
- [UO.InfoFindList](ES-UO-Topic-search-Part-2#uo-infofindlist) — Muestra las entradas de la lista de búsqueda y su número.
- [UO.InfoGump](ES-UO-Topic-diagnostics-introspection#uo-infogump) — Inspecciona una ventana abierta por ID o índice. Sin argumentos selecciona la última.
- [UO.InfoGumps](ES-UO-Topic-diagnostics-introspection#uo-infogumps) — Enumera las ventanas de juego abiertas.
- [UO.InfoTile](ES-UO-Topic-diagnostics-introspection#uo-infotile) — Muestra datos de una casilla. Sin argumentos, el script lee la casilla bajo el personaje.
- [UO.Inj2EUO](ES-UO-Topic-conversion-compatibility#uo-inj2euo) — Codifica el número de bits 32 serial con las letras A..Z para EasyUO.
- [UO.InJournal](ES-UO-Topic-journal#uo-injournal) — Busca un mensaje en el registro local y guarda el registro encontrado con sus campos.
- [UO.InJournalBetweenTimes](ES-UO-Topic-journal#uo-injournalbetweentimes) — Busca una cadena entre dos marcas de tiempo de ejecución y almacena la entrada coincidente más reciente.
- [UO.InParty](ES-UO-Topic-party#uo-inparty) — Comprueba la presencia de un grupo actual según el estado de Parte del cliente.
- [UO.Int](ES-UO-Topic-character-Part-3#uo-int) — Lee la inteligencia actual (Intelligence, INT) del personaje.
- [UO.Int2Hex](ES-UO-Topic-conversion-compatibility#uo-int2hex) — Formatea un int como una cadena serial hexadecimal.
- [UO.Intelligence](ES-UO-Topic-character-Part-3#uo-intelligence) — Lee la inteligencia actual (Intelligence, INT) del personaje.
- [UO.InviteToParty](ES-UO-Topic-party#uo-invitetoparty) — Solicita una invitación para que un personaje se una al grupo.
- [UO.IsActiveSpellAbility](ES-UO-Topic-magic#uo-isactivespellability) — Comprueba si el servidor ha informado del estado activo de la habilidad/hechizo seleccionado.
- [UO.IsAlive](ES-UO-Topic-character-Part-3#uo-isalive) — Comprueba la presencia de un objeto sin signos de muerte.
- [UO.IsContainer](ES-UO-Topic-containers#uo-iscontainer) — Comprueba la bandera del contenedor en los datos del mosaico del tipo gráfico del elemento cargado.
- [UO.IsDead](ES-UO-Topic-character-Part-3#uo-isdead) — Comprueba la muerte del personaje.
- [UO.IsFemale](ES-UO-Topic-character-Part-3#uo-isfemale) — Comprueba el atributo de género femenino mobile.
- [UO.IsFlying](ES-UO-Topic-character-Part-3#uo-isflying) — Comprueba si el personaje está volando actualmente.
- [UO.IsFrozen](ES-UO-Topic-character-Part-3#uo-isfrozen) — Comprueba la bandera de parálisis del personaje conocida por el cliente.
- [UO.IsGump](ES-UO-Topic-gumps#uo-isgump) — Comprueba si hay al menos un servidor activo.
- [UO.IsGumpCanBeClosed](ES-UO-Topic-gumps#uo-isgumpcanbeclosed) — Comprueba si se permite el cierre local del servidor gump con el botón derecho del ratón.
- [UO.IsHidden](ES-UO-Topic-character-Part-3#uo-ishidden) — Pone a prueba el sigilo del personaje.
- [UO.IsHouse](ES-UO-Topic-multis-houses#uo-ishouse) — Comprueba la bandera múltiple para detectar un objeto cargado: una casa, un barco u otra estructura de múltiples mosaicos.
- [UO.IsMineTile](ES-UO-Topic-world-geometry-Part-2#uo-isminetile) — Comprueba las características de una celda con los datos del mapa local.
- [UO.IsMovable](ES-UO-Topic-items#uo-ismovable) — Comprueba las señales locales de portabilidad de un artículo conocido utilizando las reglas de selección clásicas UO.
- [UO.IsMoving](ES-UO-Topic-movement#uo-ismoving) — Consulta el desplazamiento actual del personaje en el mapa del cliente.
- [UO.IsNPC](ES-UO-Topic-mobiles#uo-isnpc-explicit) — Comprueba si el ID designa una criatura o un jugador cargado.
- [UO.IsNpc](ES-UO-Topic-mobiles#uo-isnpc) — Comprueba si una criatura o un jugador está cargado. Sin argumentos comprueba tu personaje.
- [UO.IsObjectExists](ES-UO-Topic-items#uo-isobjectexists) — Comprueba la presencia de un objeto no eliminado en el mundo local del cliente.
- [UO.IsOnline](ES-UO-Topic-client-connection#uo-isonline) — Comprueba si la sesión actual está en el mundo del juego y si su conexión al juego está abierta. Úselo antes de la acción de un personaje o mientras espera la entrada.
- [UO.IsParalysed](ES-UO-Topic-character-Part-3#uo-isparalysed) — Comprueba la bandera de parálisis del personaje conocida por el cliente.
- [UO.IsParalyzed](ES-UO-Topic-character-Part-3#uo-isparalyzed) — Comprueba la bandera de parálisis del personaje conocida por el cliente.
- [UO.IsPoisoned](ES-UO-Topic-character-Part-3#uo-ispoisoned) — Comprueba el envenenamiento del personaje.
- [UO.IsRunning](ES-UO-Topic-movement#uo-isrunning) — Comprueba la bandera de ejecución en la última dirección conocida mobile.
- [UO.IsTrade](ES-UO-Topic-trade#uo-istrade) — Comprueba si hay una ventana de intercambio segura abierta.
- [UO.IsTreeTile](ES-UO-Topic-world-geometry-Part-2#uo-istreetile) — Comprueba las características de una celda con los datos del mapa local.
- [UO.IsWaitTargetActive](ES-UO-Topic-targeting#uo-iswaittargetactive) — Comprueba si las respuestas preparadas permanecen en la cola de destino.
- [UO.IsWarMode](ES-UO-Topic-combat#uo-iswarmode) — Comprueba la postura de lucha mobile.
- [UO.IsWaterTile](ES-UO-Topic-world-geometry-Part-2#uo-iswatertile) — Comprueba las características de una celda con los datos del mapa local.
- [UO.IsWorldCellPassable](ES-UO-Topic-world-geometry-Part-2#uo-isworldcellpassable) — Comprueba una transición a una celda del mundo adyacente y devuelve la bandera transitable junto con la altura.
- [UO.IsYellowHits](ES-UO-Topic-character-Part-3#uo-isyellowhits) — Comprueba la bandera amarilla de la barra de salud mobile.

<a name="uo-letter-j"></a>

## J

- [UO.Journal](ES-UO-Topic-journal#uo-journal) — Lee el texto de una línea en el índice actual y selecciona esa entrada para GetFoundedText/Línea*.
- [UO.JournalColor](ES-UO-Topic-journal#uo-journalcolor) — Lee el campo hue de una cadena en el índice actual, sin cambiar la entrada seleccionada.
- [UO.JournalSerial](ES-UO-Topic-journal#uo-journalserial) — Lee el campo serial de una cadena en el índice actual, sin cambiar la entrada seleccionada.
- [UO.JournalTimer](ES-UO-Topic-journal#uo-journaltimer) — Lee el campo de marca de tiempo de una fila en el índice actual sin cambiar la entrada seleccionada.

<a name="uo-letter-k"></a>

## K

- [UO.KeepGumpOpen](ES-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) — mantenimiento de una ventana de juego abierta.
- [UO.KeyPress](ES-UO-Topic-mouse-keyboard#uo-keypress) — Sintetiza una o más pulsaciones de teclas virtuales.

<a name="uo-letter-l"></a>

## L

- [UO.LastAttack](ES-UO-Topic-combat#uo-lastattack) — Lee el serial del último objetivo del ataque.
- [UO.LastContainer](ES-UO-Topic-containers#uo-lastcontainer) — Lee el serial del último contenedor.
- [UO.LastGump](ES-UO-Topic-gumps#uo-lastgump) — Lee un campo del servidor seleccionado. Utiliza la ventana seleccionada por este script o el último elemento de la lista actual.
- [UO.LastJournalMessage](ES-UO-Topic-journal#uo-lastjournalmessage) — Lee el texto de la entrada del registro local más reciente.
- [UO.LastMessage](ES-UO-Topic-journal#uo-lastmessage) — Lee el texto de la entrada del registro local más reciente.
- [UO.LastObject](ES-UO-Topic-items#uo-lastobject) — Lee el serial del último objeto utilizado.
- [UO.LastStatus](ES-UO-Topic-character-Part-3#uo-laststatus) — Devuelve el serial del último objeto cuyo estado el cliente aceptó.
- [UO.LastStatusX](ES-UO-Topic-character-Part-3#uo-laststatusx) — Devuelve la coordenada X almacenada del último objeto de estado aceptado.
- [UO.LastStatusY](ES-UO-Topic-character-Part-3#uo-laststatusy) — Devuelve la coordenada Y almacenada del último objeto de estado aceptado.
- [UO.LastStepQUsedDoor](ES-UO-Topic-movement#uo-laststepquseddoor) — Lee o cambia manualmente el indicador de intento de apertura de puerta del último comando StepQ.
- [UO.LastTarget](ES-UO-Topic-targeting#uo-lasttarget) — Lee serial del último objeto de destino guardado.
- [UO.LastTargetX](ES-UO-Topic-targeting#uo-lasttargetx) — Lee la coordenada X guardada cuando se seleccionó el último objetivo.
- [UO.LastTargetY](ES-UO-Topic-targeting#uo-lasttargety) — Lee la coordenada Y guardada cuando se seleccionó el último objetivo.
- [UO.LastTile](ES-UO-Topic-targeting#uo-lasttile) — Lee el último destino de mosaico guardado.
- [UO.Launch](ES-UO-Topic-scripts-runtime#uo-launch) — Inicia un programa externo o abre un documento mediante Windows.
- [UO.LClick](ES-UO-Topic-mouse-keyboard#uo-lclick) — Sintetiza con un solo clic del ratón: botón izquierdo.
- [UO.LDblClick](ES-UO-Topic-mouse-keyboard#uo-ldblclick) — Sintetiza un doble clic del ratón: botón izquierdo.
- [UO.Life](ES-UO-Topic-character-Part-3#uo-life) — Lee el estado actual del modelo local.
- [UO.Light](ES-UO-Topic-sound-visual-environment#uo-light) — Establece localmente la iluminación general del cliente.
- [UO.LimitMove](ES-API-UO-LimitMove) — UO.LimitMove() devuelve la distancia máxima al destino en casillas.
- [UO.LineCount](ES-UO-Topic-journal#uo-linecount) — Lee el número de filas coincidentes de la última búsqueda.
- [UO.LineID](ES-UO-Topic-journal#uo-lineid) — Devuelve el número serial del autor de la entrada de diario seleccionada.
- [UO.LineIndex](ES-UO-Topic-journal#uo-lineindex) — Devuelve el índice actual de la entrada seleccionada, si todavía está almacenado en el registro.
- [UO.LineMsgType](ES-UO-Topic-journal#uo-linemsgtype) — Devuelve el tipo de mensaje de red de la entrada de registro seleccionada.
- [UO.LineName](ES-UO-Topic-journal#uo-linename) — Devuelve el nombre del autor de la entrada del diario seleccionada.
- [UO.LineTextColor](ES-UO-Topic-journal#uo-linetextcolor) — Devuelve el color numérico de la entrada de registro seleccionada.
- [UO.LineTextFont](ES-UO-Topic-journal#uo-linetextfont) — Devuelve la fuente de la entrada de registro seleccionada.
- [UO.LineTime](ES-UO-Topic-journal#uo-linetime) — Devuelve la marca de tiempo del calendario de la entrada de registro seleccionada.
- [UO.LineType](ES-UO-Topic-journal#uo-linetype) — Devuelve la categoría de texto de la entrada de registro seleccionada.
- [UO.LoadHotkeys](ES-UO-Topic-profiles-configuration#uo-loadhotkeys) — Carga macros y teclas de acceso rápido guardadas.
- [UO.LOSOptions](ES-UO-Topic-world-geometry-Part-2#uo-losoptions) — Lee o guarda la máscara de parámetro local LOS tiempo de ejecución.
- [UO.LowJournal](ES-UO-Topic-journal#uo-lowjournal) — Devuelve el índice de registro mínimo disponible.
- [UO.Luck](ES-UO-Topic-character-Part-3#uo-luck) — Lee el contador de estado de tu personaje: puntos de suerte.

<a name="uo-letter-m"></a>

## M

- [UO.MakeFakeItem](ES-UO-Topic-items#uo-makefakeitem) — Crea o modifica solo un elemento de cliente local.
- [UO.Mana](ES-UO-Topic-character-Part-3#uo-mana) — Lee el maná actual del modelo local.
- [UO.MassMove](ES-UO-Topic-items#uo-massmove) — Permite una transferencia masiva única de artículos del tipo seleccionado.
- [UO.MassPriceMove](ES-UO-Topic-shops-vendors#uo-masspricemove) — Permite la transferencia masiva de artículos de un TYPE con precios automáticos en el inventario de su proveedor.
- [UO.MaxHP](ES-UO-Topic-character-Part-3#uo-maxhp) — Lee la salud máxima del modelo local.
- [UO.MaxLife](ES-UO-Topic-character-Part-3#uo-maxlife) — Lee la salud máxima del modelo local.
- [UO.MaxMana](ES-UO-Topic-character-Part-3#uo-maxmana) — Lee el maná máximo del modelo local.
- [UO.MaxStam](ES-UO-Topic-character-Part-3#uo-maxstam) — Lee la resistencia máxima del modelo local.
- [UO.MaxStamina](ES-UO-Topic-character-Part-4#uo-maxstamina) — Lee la resistencia máxima del modelo local.
- [UO.MaxWeight](ES-UO-Topic-character-Part-4#uo-maxweight) — Lee el contador de estado de tu personaje: peso máximo en piedras.
- [UO.MenuHookPresent](ES-UO-Topic-menus-context-menus#uo-menuhookpresent) — `UO.MenuHookPresent()` elimina los registros caducados y devuelve `1` si el cliente tiene alguna regla activa de cualquier propietario; en caso contrario, `0`.
- [UO.MenuPresent](ES-UO-Topic-menus-context-menus#uo-menupresent) — MenuPresent llama directamente a WaitingMenu.
- [UO.Messenger](ES-UO-Topic-http#uo-messenger) — Crea un objeto para notificaciones de texto y recibir mensajes de Telegram, Discord o Viber.
- [UO.MFGI](ES-UO-Topic-search-Part-2#uo-mfgi) — Imprime la lista actual de resultados de búsqueda.
- [UO.MobileCanBeRenamed](ES-UO-Topic-mobiles#uo-mobilecanberenamed) — Comprueba el signo conocido del cliente sobre la capacidad de cambiar el nombre de mobile.
- [UO.Morph](ES-UO-Topic-client-ui#uo-morph) — Cambia localmente el graphic del personaje actual.
- [UO.Mount](ES-UO-Topic-character-Part-4#uo-mount) — Mount y Dismount envían una solicitud de uso sin doble clic manual ni ataque en modo combate. int es el serial actual del objeto de la capa Mount, no una señal de éxito.
- [UO.Move](ES-UO-Topic-movement#uo-move) — Consulta el desplazamiento actual del personaje en el mapa del cliente.
- [UO.moveBetweenTwoCorners](ES-UO-Topic-movement-Part-2#uo-movebetweentwocorners) — Resolución diagonal con dos cuadrados laterales bloqueados.
- [UO.MoveBoat](ES-UO-Topic-boats#uo-moveboat) — Solicita la dirección y velocidad del barco.
- [UO.moveCheckStamina](ES-UO-Topic-movement-Part-2#uo-movecheckstamina) — resistencia mínima para moverse en esta ejecución.
- [UO.moveExitOnDisconnect](ES-UO-Topic-movement-Part-2#uo-moveexitondisconnect) — Detener/rechazar el movimiento cuando se desconecta la conexión.
- [UO.moveHeuristicMult](ES-UO-Topic-movement-Part-2#uo-moveheuristicmult) — Multiplicador heurístico de Pathfinder como porcentaje.
- [UO.moveHiddenObstacleRadius](ES-API-UO-moveHiddenObstacleRadius) — Lee o fija el radio para rodear obstáculos invisibles de la ejecución actual. El valor inicial es de 10 casillas.
- [UO.MoveItem](ES-UO-Topic-items-Part-2#uo-moveitem) — Transporta un artículo/pila específico mediante serial: capturado y arrojado a un contenedor o al suelo.
- [UO.MoveItems](ES-UO-Topic-items-Part-2#uo-moveitems) — Transfiere todos los artículos adecuados directamente de un contenedor a otro o al suelo.
- [UO.MoveOff](ES-UO-Topic-movement#uo-moveoff) — Cambia el indicador MoveEnabled en el estado de tiempo de ejecución. Este no es un bloqueo de caracteres universal: MoveXYZ, Step y el mouse no están controlados por esta bandera.
- [UO.MoveOn](ES-UO-Topic-movement#uo-moveon) — Cambia el indicador MoveEnabled en el estado de tiempo de ejecución. Este no es un bloqueo de caracteres universal: MoveXYZ, Step y el mouse no están controlados por esta bandera.
- [UO.moveOpenDoor](ES-UO-Topic-movement-Part-2#uo-moveopendoor) — Intenta abrir puertas en el sentido de la marcha.
- [UO.MoverStop](ES-UO-Topic-movement#uo-moverstop) — Detiene la ruta automática de Pathfinder.
- [UO.moveThroughCorner](ES-UO-Topic-movement-Part-2#uo-movethroughcorner) — Resolución de la diagonal entre celdas con una celda lateral bloqueada.
- [UO.moveThroughNPC](ES-UO-Topic-movement-Part-2#uo-movethroughnpc) — Permitir intentos de atravesar personajes.
- [UO.moveTurnCost](ES-UO-Topic-movement-Part-2#uo-moveturncost) — Costo adicional de cambiar de dirección al encontrar un camino.
- [UO.MoveXY](ES-UO-Topic-movement#uo-movexy) — Mueve el personaje a X/Y con cinco parámetros requeridos y espera el resultado. Después de los cinco argumentos obligatorios se pueden pasar hasta ocho argumentos opcionales en el orden indicado.
- [UO.MoveXYZ](ES-UO-Topic-movement#uo-movexyz) — Mueve el personaje a un punto del mundo con tolerancias horizontales y verticales separadas.
- [UO.Moving](ES-UO-Topic-movement#uo-moving) — Consulta el desplazamiento actual del personaje en el mapa del cliente.
- [UO.Msg](ES-UO-Topic-speech-chat#uo-msg) — Muestra un mensaje local sobre el progreso del script o la condición de detención. Lo ves tú, no otros jugadores.

<a name="uo-letter-n"></a>

## N

- [UO.Name](ES-UO-Topic-items-Part-2#uo-name) — Lee el nombre del personaje.
- [UO.Notoriety](ES-UO-Topic-mobiles#uo-notoriety) — Lee la reputación del personaje desde el modelo del cliente.
- [UO.NumGumpButton](ES-UO-Topic-gumps#uo-numgumpbutton) — Activa un botón de gump del servidor existente según el índice estricto de la ventana y el ID del botón exacto.
- [UO.NumGumpCheckBox](ES-UO-Topic-gumps#uo-numgumpcheckbox) — Establece el estado de la bandera en el servidor por índice.
- [UO.NumGumpRadiobutton](ES-UO-Topic-gumps#uo-numgumpradiobutton) — Establece el estado de un botón de opción en un servidor agrupado por índice.
- [UO.NumGumpTextEntry](ES-UO-Topic-gumps#uo-numgumptextentry) — Establece el texto del campo de entrada en el servidor agrupado por índice.

<a name="uo-letter-o"></a>

## O

- [UO.ObjAtLayer](ES-UO-Topic-character-Part-4#uo-objatlayer) — Encuentra un elemento en la capa especificada del equipo de tu propio personaje.
- [UO.ObjAtLayerEx](ES-UO-Topic-character-Part-4#uo-objatlayerex) — Lee un elemento/contenedor en la capa especificada para el carácter cargado especificado.
- [UO.ObstacleLookAhead](ES-UO-Topic-gameplay-settings#uo-obstaclelookahead) — Leer sin argumentos; cambiar con un argumento — comprobación anticipada de la ruta.
- [UO.ObstacleScanDistance](ES-UO-Topic-gameplay-settings#uo-obstaclescandistance) — Leer sin argumentos; cambiar con un argumento — presupuesto lateral de desvío.
- [UO.Online](ES-UO-Topic-client-connection#uo-online) — Comprueba si la sesión actual está en el mundo del juego y si su conexión al juego está abierta. Úselo antes de la acción de un personaje o mientras espera la entrada.
- [UO.OpenContainer](ES-UO-Topic-containers#uo-opencontainer) — Solicitudes para abrir un contenedor.
- [UO.OpenDoor](ES-UO-Topic-movement-Part-2#uo-opendoor) — Solicita que se abra la puerta para el personaje.
- [UO.OpenIDE](ES-UO-Topic-client-ui#uo-openide) — Bridge.OpenIDE prepara la ruta solicitada, luego Invoke llama a BadNewbieScriptEditorGump.Open(_world,requested). El script del archivo no se ejecuta con el comando OpenIDE.

<a name="uo-letter-p"></a>

## P

- [UO.Paralyzed](ES-UO-Topic-character-Part-4#uo-paralyzed) — Comprueba la bandera de parálisis del personaje conocida por el cliente.
- [UO.PartyAcceptInvite](ES-UO-Topic-party#uo-partyacceptinvite) — Acepta la invitación guardada al grupo.
- [UO.PartyCanLootMe](ES-UO-Topic-party#uo-partycanlootme) — Cambia si los miembros del grupo pueden quitar objetos de un cadáver.
- [UO.PartyDeclineInvite](ES-UO-Topic-party#uo-partydeclineinvite) — Rechaza una invitación de grupo guardada.
- [UO.PartyLeave](ES-UO-Topic-party#uo-partyleave) — Solicita al personaje actual que abandone el grupo.
- [UO.PartyMembersList](ES-UO-Topic-party#uo-partymemberslist) — Bridge filtra las entradas Party.Members que no están vacías y las almacena serial en orden de lista.
- [UO.PartyPrivateMessageTo](ES-UO-Topic-party#uo-partyprivatemessageto) — Envía un mensaje privado a un miembro del grupo.
- [UO.PartySay](ES-UO-Topic-party#uo-partysay) — Envía un mensaje a todo el grupo.
- [UO.PauseResumeScript](ES-UO-Topic-scripts-runtime#uo-pauseresumescript) — Alterna la pausa manual de una ejecución activa. Úselo para detener temporalmente la minería u otro procedimiento sin perder su progreso actual.
- [UO.PauseScriptsOnDisconnect](ES-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) — Leer sin argumentos; cambiar con un argumento — pausa tras perder la conexión.
- [UO.PetsCurrent](ES-UO-Topic-mobiles#uo-petscurrent) — Ayuda a decidir de antemano si el personaje tiene suficiente espacio para la siguiente criatura domesticada o convocada.
- [UO.PetsMax](ES-UO-Topic-mobiles#uo-petsmax) — Ayuda a decidir de antemano si el personaje tiene suficiente espacio para la siguiente criatura domesticada o convocada.
- [UO.PhysicalResist](ES-UO-Topic-character-Part-4#uo-physicalresist) — Lee el campo de resistencia del personaje actual: armadura física/resistencia.
- [UO.Picking](ES-UO-Topic-items-Part-2#uo-picking) — Comprueba si el cursor del cliente está ocupado por un elemento recogido.
- [UO.PlayWav](ES-UO-Topic-sound-visual-environment#uo-playwav) — Reproduce un archivo de audio local.
- [UO.Poison](ES-UO-Topic-character-Part-4#uo-poison) — Utiliza la habilidad Envenenamiento, si es necesario, en un objetivo determinado.
- [UO.Poisoned](ES-UO-Topic-character-Part-4#uo-poisoned) — Comprueba el envenenamiento del personaje.
- [UO.PoisonResist](ES-UO-Topic-character-Part-4#uo-poisonresist) — Lee el campo de resistencia del personaje actual: veneno.
- [UO.PredictedDirection](ES-UO-Topic-movement-Part-2#uo-predicteddirection) — Lee el lado de la dirección prevista después de los pasos ya en cola del personaje.
- [UO.PredictedX](ES-UO-Topic-movement-Part-2#uo-predictedx) — Lee la coordenada X prevista después de los pasos ya en cola del personaje.
- [UO.PredictedY](ES-UO-Topic-movement-Part-2#uo-predictedy) — Lee la coordenada Y prevista después de los pasos ya en cola del personaje.
- [UO.PredictedZ](ES-UO-Topic-movement-Part-2#uo-predictedz) — Lee la altura Z prevista después de los pasos ya en cola del personaje.
- [UO.Press](ES-UO-Topic-mouse-keyboard#uo-press) — Sintetiza una o más pulsaciones de teclas virtuales.
- [UO.Print](ES-UO-Topic-client-ui#uo-print) — Muestra un mensaje local sobre el progreso del script o la condición de detención. Lo ves tú, no otros jugadores.
- [UO.PrivateGetTile](ES-UO-Topic-world-geometry-Part-2#uo-privategettile) — Busca el primer graphic en el rango dado en la celda local.
- [UO.ProfileName](ES-UO-Topic-profiles-configuration#uo-profilename) — Lee el nombre del perfil actual.
- [UO.ProfileShardName](ES-UO-Topic-profiles-configuration#uo-profileshardname) — Lee el nombre del fragmento.
- [UO.ProxyIP](ES-UO-Topic-proxy#uo-proxyip) — Lee la dirección proxy del perfil actual para verificar la ruta seleccionada antes de conectarse.
- [UO.ProxyPort](ES-UO-Topic-proxy#uo-proxyport) — Lee el puerto proxy del perfil actual para comprobar el par dirección/puerto.

<a name="uo-letter-q"></a>

## Q

- [UO.QuestRequest](ES-UO-Topic-quests-virtues#uo-questrequest) — Solicita el menú de tareas del servidor.

<a name="uo-letter-r"></a>

## R

- [UO.Race](ES-UO-Topic-character-Part-4#uo-race) — Lee la raza del personaje del modelo del cliente.
- [UO.Random](ES-UO-Topic-files-json-data#uo-random) — Devuelve un número entero aleatorio. El nuevo formulario UO.Random(min, max) selecciona el número DESDE el mínimo HASTA el máximo inclusive.
- [UO.RClick](ES-UO-Topic-mouse-keyboard#uo-rclick) — Sintetiza con un solo clic del ratón: botón derecho.
- [UO.RDblClick](ES-UO-Topic-mouse-keyboard#uo-rdblclick) — Sintetiza un doble clic del ratón: botón derecho.
- [UO.ReadStaticsXY](ES-UO-Topic-world-geometry-Part-2#uo-readstaticsxy) — Lee registros estáticos planos de la tarjeta actual en la celda.
- [UO.ReceiveObjectName](ES-UO-Topic-items-Part-2#uo-receiveobjectname) — Solicita el nombre de un objeto con una solicitud de un solo clic.
- [UO.RemoveEarrings](ES-UO-Topic-character-Part-4#uo-removeearrings) — Solicita la eliminación de un elemento de la capa Oreja.
- [UO.RemoveFigure](ES-UO-Topic-client-ui#uo-removefigure) — Elimina una figura del mapa local por su ID.
- [UO.RemoveFromParty](ES-UO-Topic-party#uo-removefromparty) — Solicita la eliminación de un miembro del grupo vía serial.
- [UO.RemoveHat](ES-UO-Topic-character-Part-4#uo-removehat) — Solicita la eliminación de un elemento de la capa Hat.
- [UO.RemoveNeckless](ES-UO-Topic-character-Part-4#uo-removeneckless) — Solicita que se elimine un elemento de la capa Cuello.
- [UO.RemoveRing](ES-UO-Topic-character-Part-4#uo-removering) — Solicita la eliminación de un elemento de la capa Anillo.
- [UO.RemoveUserStatic](ES-UO-Topic-world-geometry-Part-2#uo-removeuserstatic) — Elimina el registro estático del usuario en ID.
- [UO.Rename](ES-UO-Topic-mobiles#uo-rename) — Solicita un cambio de nombre de personaje/mascota.
- [UO.RenameMobile](ES-UO-Topic-mobiles#uo-renamemobile) — Solicita un cambio de nombre de personaje/mascota.
- [UO.ReqProfile](ES-UO-Topic-profiles-configuration#uo-reqprofile) — Imprime el texto del perfil conocido del personaje.
- [UO.RequestContextMenu](ES-UO-Topic-menus-context-menus#uo-requestcontextmenu) — Solicita el menú contextual del objeto.
- [UO.RequestStats](ES-UO-Topic-character-Part-4#uo-requeststats) — Solicita el estado del personaje vía serial.
- [UO.ReqVirtuesGump](ES-UO-Topic-quests-virtues#uo-reqvirtuesgump) — Solicita la ventana de virtudes de un personaje.
- [UO.Resend](ES-UO-Topic-client-connection#uo-resend) — Envía una solicitud para resincronizar el mundo.
- [UO.ResetProfile](ES-UO-Topic-profiles-configuration#uo-resetprofile) — Restablece el perfil activo a los valores predeterminados.
- [UO.ResistCold](ES-UO-Topic-character-Part-4#uo-resistcold) — Lee el campo de resistencia del personaje actual: frío.
- [UO.ResistEnergy](ES-UO-Topic-character-Part-4#uo-resistenergy) — Lee el campo de resistencia del personaje actual: energía.
- [UO.ResistFire](ES-UO-Topic-character-Part-4#uo-resistfire) — Lee el campo de resistencia del personaje actual: fuego.
- [UO.ResistPhysical](ES-UO-Topic-character-Part-4#uo-resistphysical) — Lee el campo de resistencia del personaje actual: armadura física/resistencia.
- [UO.ResistPoison](ES-UO-Topic-character-Part-4#uo-resistpoison) — Lee el campo de resistencia del personaje actual: veneno.

<a name="uo-letter-s"></a>

## S

- [UO.Salute](ES-UO-Topic-speech-chat#uo-salute) — Solicita una animación de saludo.
- [UO.SaveConfig](ES-UO-Topic-profiles-configuration#uo-saveconfig) — Guarda el perfil ClassicUO actual.
- [UO.SaveHotkeys](ES-UO-Topic-profiles-configuration#uo-savehotkeys) — Guarda macros y teclas de acceso rápido.
- [UO.Say](ES-UO-Topic-speech-chat#uo-say) — Envía el discurso normal del personaje al servidor: por ejemplo, una dirección a un banquero o una orden a una mascota.
- [UO.SayU](ES-UO-Topic-speech-chat#uo-sayu) — Envía el discurso normal del personaje al servidor: por ejemplo, una dirección a un banquero o una orden a una mascota.
- [UO.ScanInt](ES-UO-Topic-conversion-compatibility#uo-scanint) — Encuentra el primer número double/hexadecimal con signo en la cadena, comenzando en la posición.
- [UO.SelectGump](ES-UO-Topic-gumps#uo-selectgump) — Selecciona un servidor existente para llamadas posteriores.
- [UO.SelectIgnoreList](ES-UO-Topic-search-Part-2#uo-selectignorelist) — Alterna el filtro de búsqueda con nombre activo.
- [UO.Self](ES-UO-Topic-character-Part-4#uo-self) — Devuelve ID del carácter actual.
- [UO.Sell](ES-UO-Topic-shops-vendors#uo-sell) — Crea, actualiza o elimina una regla en la lista default de esta ejecución. Una regla nueva se activa, pero una lista desactivada no se activa automáticamente. El perfil gráfico no cambia.
- [UO.SendGumpSelect](ES-UO-Topic-gumps#uo-sendgumpselect) — Envía el ID del botón para el servidor seleccionado.
- [UO.SendShopReply](ES-UO-Topic-shops-vendors#uo-sendshopreply) — Envía la selección de productos a la última oferta activa del vendedor NPC. La dirección de la transacción está determinada por la oferta: comprarle a NPC o venderle.
- [UO.ServerPrint](ES-UO-Topic-client-ui#uo-serverprint) — Muestra un mensaje local sobre el progreso del script o la condición de detención. Lo ves tú, no otros jugadores.
- [UO.Set](ES-UO-Topic-profiles-configuration#uo-set) — Cambia una de las tres configuraciones heredadas.
- [UO.SetARExtParams](ES-UO-Topic-character-Part-4#uo-setarextparams) — Especifica un servidor de la lista de fragmentos y un carácter para el inicio de sesión posterior. Útil cuando un determinado personaje de la misma cuenta necesita volver a conectar el script.
- [UO.SetArm](ES-UO-Topic-character-Part-4#uo-setarm) — Recuerda el arma y el escudo actuales en un conjunto con nombre.
- [UO.SetARStatus](ES-UO-Topic-character-Part-4#uo-setarstatus) — Activa o desactiva la reconexión automática.
- [UO.SetAutoBuyDelay](ES-UO-Topic-shops-vendors#uo-setautobuydelay) — retraso de las compras automáticas.
- [UO.SetAutoSellDelay](ES-UO-Topic-shops-vendors#uo-setautoselldelay) — retraso de las ventas automáticas.
- [UO.SetBadLocation](ES-UO-Topic-search-Part-2#uo-setbadlocation) — Agrega X/Y a la lista de celdas prohibidas para las siguientes rutas MoveXY, MoveXYZ y solicita GetPathArray/GetPathArray3D.
- [UO.SetBadObject](ES-UO-Topic-search-Part-2#uo-setbadobject) — Excluye de las siguientes rutas y consulta las rutas de las celdas alrededor de los objetos del mundo cargados seleccionados por graphic y hue.
- [UO.SetCatchBag](ES-UO-Topic-containers#uo-setcatchbag) — Selecciona el contenedor que recibe los objetos movidos por `Grab`.
- [UO.SetClassMask](ES-UO-Topic-combat#uo-setclassmask) — Crea o reemplaza una clase de equipo personalizada para classMask en UO.AttackNearest. Eliges un nombre y graphic/type cosas; No se requieren títulos de trabajo incorporados.
- [UO.SetContextMenuHook](ES-UO-Topic-menus-context-menus#uo-setcontextmenuhook) — Registra una selección única de un elemento del menú contextual.
- [UO.SetDefault](ES-UO-Topic-profiles-configuration#uo-setdefault) — Guarda el alias serial nombrado en el estado de tiempo de ejecución.
- [UO.SetDress](ES-UO-Topic-character-Part-4#uo-setdress) — Recuerda ropa y armaduras actualmente usadas para su posterior restauración.
- [UO.SetDressSpeed](ES-UO-Topic-character-Part-4#uo-setdressspeed) — Establece una pausa entre las solicitudes de cambio de ropa.
- [UO.SetEasyUO](ES-UO-Topic-profiles-configuration#uo-seteasyuo) — Escribe un valor de cadena en el registro de Windows EasyUO.
- [UO.SetEvent](ES-UO-Topic-scripts-runtime#uo-setevent) — Activa o desactiva el seguimiento de los cambios en el estado del personaje y te permite seleccionar una reacción única o repetida.
- [UO.SetEventProc](ES-UO-Topic-scripts-runtime#uo-seteventproc) — Designa un procedimiento que el cliente ejecutará cuando cambie un estado observado: por ejemplo, cuando se pierde salud, cambia maná o aparece un nuevo mobile.
- [UO.SetGlobal](ES-UO-Topic-profiles-configuration#uo-setglobal) — Guarda un valor de texto por clave para compartirlo entre scripts y perfiles.
- [UO.SetGlobalShared](ES-API-UO-SetGlobalShared) — Guarda un valor de texto por clave para compartirlo entre scripts y perfiles.
- [UO.SetGump](ES-UO-Topic-gumps#uo-setgump) — Cambia el campo de un servidor existente.
- [UO.SetJournalLine](ES-UO-Topic-journal#uo-setjournalline) — Cambia el texto de una línea; una forma separada de un argumento especifica el límite inferior de la búsqueda.
- [UO.SetMulPath](ES-UO-Topic-profiles-configuration#uo-setmulpath) — Guarda la cadena de ruta mulPath en tiempo de ejecución.
- [UO.SetPauseScriptOnDisconnectStatus](ES-UO-Topic-scripts-runtime#uo-setpausescriptondisconnectstatus) — Cambia la política de pausa al desconectarse del propietario de la ejecución C# actual.
- [UO.SetRec](ES-UO-Topic-record-playback#uo-setrec) — Prepara la grabación del siguiente comando heredado UO.
- [UO.SetReceivingContainer](ES-UO-Topic-containers#uo-setreceivingcontainer) — Establece el contenedor receptor para el futuro Grab.
- [UO.SetRunMountTimer](ES-UO-Topic-movement-Part-2#uo-setrunmounttimer) — Establece el intervalo de pasos para correr a caballo.
- [UO.SetRunUnmountTimer](ES-UO-Topic-movement-Part-2#uo-setrununmounttimer) — Establece el intervalo de zancada al caminar.
- [UO.SetScriptName](ES-UO-Topic-scripts-runtime#uo-setscriptname) — Cambia el nombre para mostrar de una ejecución activa. Ayuda a distinguir entre tareas en ejecución en la lista y a través de GetScriptName.
- [UO.SetSeason](ES-UO-Topic-sound-visual-environment#uo-setseason) — Cambia localmente la temporada mostrada.
- [UO.SetShowZ](ES-UO-Topic-client-ui#uo-setshowz) — Cambia el indicador local showZ tiempo de ejecución.
- [UO.SetSilentMode](ES-UO-Topic-client-ui#uo-setsilentmode) — Cambia el indicador local SilentMode tiempo de ejecución.
- [UO.SetSkillLockState](ES-UO-Topic-skills#uo-setskilllockstate) — Solicita un cambio al modo de habilidad.
- [UO.SetStatLockState](ES-UO-Topic-character-Part-4#uo-setstatlockstate) — Solicita un cambio al modo característico.
- [UO.SetStatState](ES-UO-Topic-character-Part-4#uo-setstatstate) — Solicita un cambio al modo característico.
- [UO.SetWalkMountTimer](ES-UO-Topic-movement-Part-2#uo-setwalkmounttimer) — Establece el intervalo de pasos para caminar a caballo.
- [UO.SetWalkUnmountTimer](ES-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) — Establece el intervalo de pasos para caminar.
- [UO.SetWarMode](ES-UO-Topic-combat#uo-setwarmode) — Solicita el modo combate o pacífico del personaje.
- [UO.Sex](ES-UO-Topic-character-Part-4#uo-sex) — Lee el código de género y raza del modelo del cliente.
- [UO.ShardName](ES-UO-Topic-client-connection#uo-shardname) — Lee el nombre del fragmento.
- [UO.ShardPath](ES-UO-Topic-client-connection#uo-shardpath) — Lee la ruta del perfil actual.
- [UO.Shop](ES-UO-Topic-shops-vendors#uo-shop) — Imprime una lista local de líneas comerciales.
- [UO.ShowJournal](ES-UO-Topic-client-ui#uo-showjournal) — Abre una ventana de registro de cliente local.
- [UO.ShutdownWindows](ES-UO-Topic-conversion-compatibility#uo-shutdownwindows) — Siempre rechaza un intento de apagar Windows desde un script.
- [UO.SingleProcedureExecution](ES-UO-Topic-gameplay-settings#uo-singleprocedureexecution) — Leer sin argumentos; cambiar con un argumento — admisión de un solo procedimiento.
- [UO.SingleProcedurePerFile](ES-UO-Topic-gameplay-settings#uo-singleprocedureperfile) — Leer sin argumentos; cambiar con un argumento — ejecución secuencial de procedimientos de un archivo.
- [UO.SkillLockState](ES-UO-Topic-skills#uo-skilllockstate) — Solicita un cambio al modo de habilidad.
- [UO.SkillVal](ES-UO-Topic-skills#uo-skillval) — Lee el valor heredado de una habilidad o su modo/crecimiento.
- [UO.Snap](ES-UO-Topic-client-ui#uo-snap) — Guarda una instantánea de la ventana gráfica del cliente.
- [UO.Snoop](ES-UO-Topic-skills#uo-snoop) — Utiliza un contenedor/objeto y normalmente solicita que se abra.
- [UO.Sound](ES-UO-Topic-sound-visual-environment#uo-sound) — Reproduce sonido en ID desde los recursos del cliente.
- [UO.Specmove](ES-UO-Topic-combat#uo-specmove) — Envía una solicitud de un paso directamente al puente.
- [UO.Stam](ES-UO-Topic-character-Part-4#uo-stam) — Lee la resistencia actual del modelo local.
- [UO.Stamina](ES-UO-Topic-character-Part-4#uo-stamina) — Lee la resistencia actual del modelo local.
- [UO.StartScript](ES-UO-Topic-scripts-runtime#uo-startscript) — Inicia un script C# por su ruta y devuelve el número de ejecuciones activas o un código de error.
- [UO.StealthCnt](ES-UO-Topic-skills#uo-stealthcnt) — Lee el contador de compensación de sigilo local del personaje.
- [UO.Step](ES-UO-Topic-movement-Part-2#uo-step) — Solicita un solo paso/rotación y, si se envió un paso, espera la confirmación del servidor.
- [UO.StepQ](ES-UO-Topic-movement-Part-2#uo-stepq) — Solicita un paso en la cola; el formulario adicional podrá esperar a que la cola quede libre y confirmada.
- [UO.StopAllScripts](ES-UO-Topic-scripts-runtime#uo-stopallscripts) — Funciona sólo con ejecuciones de la sesión actual. Una pestaña abierta sin ejecución no es un inicio activo. La detención no elimina el archivo original ni desconecta la conexión al servidor.
- [UO.StopBoat](ES-UO-Topic-boats#uo-stopboat) — Solicita al barco que deje de moverse.
- [UO.StopScript](ES-UO-Topic-scripts-runtime#uo-stopscript) — Solicita la cancelación de un lanzamiento activo, incluido uno que está en pausa. Utilícelo cuando sea necesario completar esta ejecución en lugar de continuar más tarde.
- [UO.Str](ES-UO-Topic-character-Part-4#uo-str) — Lee la fuerza actual (Strength) del personaje.
- [UO.Strength](ES-UO-Topic-character-Part-4#uo-strength) — Lee la potencia actual (Strength, Str) del personaje.
- [UO.SubExists](ES-UO-Topic-scripts-runtime#uo-subexists) — Comprueba si el delegado C# con el nombre especificado está registrado con la ejecución actual.

<a name="uo-letter-t"></a>

## T

- [UO.Target](ES-UO-Topic-targeting#uo-target) — Cancela/establece el objetivo esperado o envía un paquete de destino explícito.
- [UO.TargetByResource](ES-UO-Topic-targeting#uo-targetbyresource) — Busca un elemento en graphic, prepara un objetivo determinado y utiliza el elemento encontrado.
- [UO.TargetID](ES-UO-Topic-targeting#uo-targetid) — Lee el ID del cursor de destino actual.
- [UO.Targeting](ES-UO-Topic-targeting#uo-targeting) — Comprueba si hay un cursor de selección de destino activo en el cliente.
- [UO.TargetPresent](ES-UO-Topic-targeting#uo-targetpresent) — Comprueba si hay un cursor de selección de destino activo en el cliente.
- [UO.TargetToObject](ES-UO-Topic-targeting#uo-targettoobject) — Responde inmediatamente a un objeto serial de destino del servidor ya activo.
- [UO.TargetToTile](ES-UO-Topic-targeting#uo-targettotile) — Responde inmediatamente a un objetivo de servidor ya activo con coordenadas de mosaico.
- [UO.TargetToXYZ](ES-UO-Topic-targeting#uo-targettoxyz) — Responde inmediatamente a un objetivo de servidor ya activo con coordenadas de mosaico.
- [UO.Terminate](ES-UO-Topic-scripts-runtime#uo-terminate) — Solicita detener la ejecución indicada, la última o todas las ejecuciones.
- [UO.TerminateAll](ES-UO-Topic-scripts-runtime#uo-terminateall) — Solicita detener todas las ejecuciones de la sesión.
- [UO.TextClear](ES-UO-Topic-client-ui#uo-textclear) — Borra el búfer de la ventana de texto local.
- [UO.TextClose](ES-UO-Topic-client-ui#uo-textclose) — Cierra la ventana de texto local, guardando el búfer.
- [UO.TextOpen](ES-UO-Topic-client-ui#uo-textopen) — Abre una ventana de texto local.
- [UO.TextPrint](ES-UO-Topic-client-ui#uo-textprint) — Agrega una línea a una ventana de texto local y la abre.
- [UO.TicksAnim](ES-UO-Topic-sound-visual-environment#uo-ticksanim) — Lee la marca guardada TicksAnim.
- [UO.TicksDead](ES-UO-Topic-character-Part-4#uo-ticksdead) — Lee o marca una muerte notada por primera vez.
- [UO.TicksSkill](ES-UO-Topic-skills#uo-ticksskill) — Lee la marca guardada TicksSkill.
- [UO.TicksSpell](ES-UO-Topic-magic#uo-ticksspell) — Lee la marca guardada TicksSpell.
- [UO.TicksTarget](ES-UO-Topic-targeting#uo-tickstarget) — Lee la última marca de tiempo de aprovisionamiento del objetivo a través de WaitTargetObject/WaitTargetTile y sus shells de llamada.
- [UO.TicksUse](ES-UO-Topic-items-Part-2#uo-ticksuse) — Lee la marca guardada TicksUse.
- [UO.Time](ES-UO-Topic-scripts-runtime#uo-time) — Lee la hora local del día de la computadora usando el número HHMMSS. Conveniente para seleccionar el tiempo de funcionamiento permitido, no para medir la duración.
- [UO.Timer](ES-UO-Topic-scripts-runtime#uo-timer) — Lee el tiempo de ejecución del tiempo de ejecución actual en décimas de segundo. Adecuado para sus propios retrasos y marcas de acción.
- [UO.ToggleFly](ES-UO-Topic-character-Part-4#uo-togglefly) — Solicita cambiar el vuelo de tu propia Gárgola: de tierra a vuelo, de vuelo a tierra.
- [UO.Track](ES-UO-Topic-skills#uo-track) — Crea o elimina una flecha local a las coordenadas. Ayuda a marcar el lugar de regreso. No activa la habilidad de Rastreo, no busca criaturas y no mueve al personaje.
- [UO.TradeCheck](ES-UO-Topic-trade#uo-tradecheck) — Lee banderas de consentimiento; el formulario de tres parámetros también modifica su propia casilla de verificación.
- [UO.TradeContainer](ES-UO-Topic-trade#uo-tradecontainer) — Devuelve serial de su contenedor de intercambio como una cadena hexadecimal.
- [UO.TradeCount](ES-UO-Topic-trade#uo-tradecount) — Devuelve el número de ventanas de intercambio abiertas.
- [UO.TradeName](ES-UO-Topic-trade#uo-tradename) — Devuelve el nombre del socio desde la ventana de intercambio por índice desde cero.
- [UO.TradeOpponent](ES-UO-Topic-trade#uo-tradeopponent) — Devuelve serial del contenedor asociado como una cadena hexadecimal; este no es un carácter ID.

<a name="uo-letter-u"></a>

## U

- [UO.Undress](ES-UO-Topic-character-Part-5#uo-undress) — Elimina ropa y armadura de las capas 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Las manos, el cabello, la barba, la mochila, la montura y el banco no se ven afectados.
- [UO.Unequip](ES-UO-Topic-character-Part-5#uo-unequip) — Saca su objeto de la capa especificada y lo coloca en su propia mochila.
- [UO.UnequipItems](ES-UO-Topic-character-Part-5#uo-unequipitems) — Lleva los artículos personales enumerados en la mochila. ID del elemento de otra persona no elimina su elemento de la misma capa.
- [UO.UnsetArm](ES-UO-Topic-character-Part-5#uo-unsetarm) — Elimina una entrada para un conjunto de armas con nombre sin desarmar al personaje.
- [UO.UnsetCatchBag](ES-UO-Topic-containers#uo-unsetcatchbag) — Limpia el contenedor receptor para Grab.
- [UO.UnsetDress](ES-UO-Topic-character-Part-5#uo-unsetdress) — Elimina una entrada para un conjunto de ropa con nombre sin eliminar las prendas.
- [UO.UnsetReceivingContainer](ES-UO-Topic-containers#uo-unsetreceivingcontainer) — Borra el contenedor de recepción guardado.
- [UO.UOAMessage](ES-UO-Topic-speech-chat#uo-uoamessage) — Imprime un mensaje local en ClassicUO con hue configurado en UO.FontColor. Adecuado para notificaciones de script sobre inventario, estado de ruta o finalización de etapa.
- [UO.UOSay](ES-UO-Topic-speech-chat#uo-uosay) — Envía el discurso normal del personaje al servidor: por ejemplo, una dirección a un banquero o una orden a una mascota.
- [UO.UOSayColor](ES-UO-Topic-speech-chat#uo-uosaycolor) — Envía el discurso normal del personaje al servidor: por ejemplo, una dirección a un banquero o una orden a una mascota.
- [UO.UpdateFigure](ES-UO-Topic-client-ui#uo-updatefigure) — Reemplaza la descripción de una figura de mapa local existente.
- [UO.UpdateObject](ES-UO-Topic-items-Part-2#uo-updateobject) — Solicita una actualización de un objeto ya cargado.
- [UO.UseAbility](ES-UO-Topic-combat#uo-useability) — Solicita la habilidad disponible para el arma actual.
- [UO.UseFromGround](ES-UO-Topic-items-Part-2#uo-usefromground) — Busca un objeto del graphic dado en el suelo/en el mundo e inmediatamente llama a su aplicación.
- [UO.UseItemOnMobile](ES-UO-Topic-items-Part-2#uo-useitemonmobile) — Prepara el objetivo del personaje y usa el objeto.
- [UO.UseObject](ES-UO-Topic-items-Part-2#uo-useobject) — Solicita el uso de un objeto por serial. Llamadas de puente GameActions.DoubleClick; El artículo no se busca type.
- [UO.UseOtherPaperdollScroll](ES-UO-Topic-character-Part-5#uo-useotherpaperdollscroll) — Utiliza el serial especificado a través del puente.UseObject, generalmente abriendo el muñeco de papel del personaje.
- [UO.UsePrimaryAbility](ES-UO-Topic-combat#uo-useprimaryability) — Invoca la habilidad principal del arma.
- [UO.UseProxy](ES-UO-Topic-proxy#uo-useproxy) — Comprueba si esta sesión está configurada para conectarse a través de un proxy.
- [UO.UseRec](ES-UO-Topic-record-playback#uo-userec) — Repite el comando heredado guardado UO.
- [UO.UserObject](ES-UO-Topic-items-Part-2#uo-userobject) — Habilita serialOrName hasta GetObject y llama a UseObject. El nombre de la cadena es un alias de objeto, no el nombre graphic/type.
- [UO.UserStaticExists](ES-UO-Topic-world-geometry-Part-2#uo-userstaticexists) — Comprueba la presencia de ID en los registros estáticos del usuario.
- [UO.UseSecondaryAbility](ES-UO-Topic-combat#uo-usesecondaryability) — Invoca una habilidad de arma adicional.
- [UO.UseSelfPaperdollScroll](ES-UO-Topic-character-Part-5#uo-useselfpaperdollscroll) — Utiliza el personaje actual, normalmente abriendo un muñeco de papel.
- [UO.UseSkill](ES-UO-Topic-skills#uo-useskill) — Le pide al servidor que use la habilidad por su nombre.
- [UO.UseType](ES-UO-Topic-items-Part-2#uo-usetype) — Encuentra un elemento del graphic/type deseado y lo aplica.
- [UO.UseVirtue](ES-UO-Topic-quests-virtues#uo-usevirtue) — Pide la aplicación de la virtud.
- [UO.UseWorldObject](ES-UO-Topic-items-Part-2#uo-useworldobject) — Habilita serialOrName hasta GetObject y llama a UseObject. El nombre de la cadena es un alias de objeto, no el nombre graphic/type.

<a name="uo-letter-v"></a>

## V

- [UO.VendorMenu](ES-UO-Topic-shops-vendors#uo-vendormenu) — Utiliza un vendedor o registra un gancho de menú permanente.
- [UO.Version](ES-UO-Topic-diagnostics-introspection#uo-version) — Imprime el nombre y la versión de ejecución del producto.
- [UO.ViewRange](ES-UO-Topic-gameplay-settings#uo-viewrange) — Leer sin argumentos; cambiar con un argumento — alcance de visibilidad solicitado.

<a name="uo-letter-w"></a>

## W

- [UO.Wait](ES-UO-Topic-scripts-runtime#uo-wait) — Pausa el script actual durante el número especificado de milisegundos. Útil entre comprobaciones de estado repetidas para evitar que el script se ejecute en un bucle continuo.
- [UO.WaitForClientTargetResponse](ES-UO-Topic-targeting#uo-waitforclienttargetresponse) — Espera a que se complete la selección local ClientRequestObjectTarget/ClientRequestTileTarget.
- [UO.WaitForTarget](ES-UO-Topic-targeting#uo-waitfortarget) — Espera a que aparezca el cursor de destino activo dentro del tiempo de espera.
- [UO.WaitGump](ES-UO-Topic-gumps#uo-waitgump) — Registra una secuencia de respuestas únicas a los botones. El script continúa ejecutándose inmediatamente; la ausencia de una ventana no provoca un retraso de 30 segundos.
- [UO.WaitGumpCheck](ES-UO-Topic-gumps#uo-waitgumpcheck) — Cambia hasta tres campos de casilla de verificación del gump actual.
- [UO.WaitGumpEntry](ES-UO-Topic-gumps#uo-waitgumpentry) — Cambia hasta tres campos de entrada de texto del gump actual.
- [UO.Waiting](ES-UO-Topic-scripts-runtime#uo-waiting) — Comprueba si las respuestas preparadas permanecen en la cola de destino.
- [UO.WaitingForJournalText](ES-UO-Topic-journal-Part-2#uo-waitingforjournaltext) — Espera texto con modos de comparación adicionales y lanzamiento opcional de habilidades/elementos.
- [UO.WaitingForMenu](ES-UO-Topic-menus-context-menus#uo-waitingformenu) — El número requerido de apariciones del menú del servidor es limitado.
- [UO.WaitingMenu](ES-UO-Topic-menus-context-menus#uo-waitingmenu) — Lee _world.ServerMenus.Snapshot().Length != 0.
- [UO.WaitJournalLine](ES-UO-Topic-journal-Part-2#uo-waitjournalline) — Espera un mensaje adecuado en el registro local.
- [UO.WaitJournalLineSystem](ES-UO-Topic-journal-Part-2#uo-waitjournallinesystem) — Espera un mensaje adecuado con el nombre del autor Sistema.
- [UO.WaitMenu](ES-UO-Topic-menus-context-menus#uo-waitmenu) — Cada par título/opción añade una regla de un solo uso; las formas con 2/4/6 argumentos crean respectivamente 1/2/3 reglas.
- [UO.WaitTarget](ES-UO-Topic-targeting#uo-waittarget) — Coloca el serial en la cola de la siguiente solicitud de destino o selecciona un destino mediante filtros.
- [UO.WaitTargetGround](ES-UO-Topic-targeting#uo-waittargetground) — Busca un elemento en graphic/hue y lo coloca en la cola del siguiente objetivo.
- [UO.WaitTargetLast](ES-UO-Topic-targeting#uo-waittargetlast) — Prepara una respuesta para el siguiente destino del servidor mediante el alias lasttarget.
- [UO.WaitTargetObject](ES-UO-Topic-targeting#uo-waittargetobject) — Prepara una o dos respuestas serial consecutivas a las vistas del servidor.
- [UO.WaitTargetObjectType](ES-UO-Topic-targeting#uo-waittargetobjecttype) — Prepara dos objetivos secuenciales: un objeto determinado y un objeto encontrado en el suelo.
- [UO.WaitTargetSelf](ES-UO-Topic-targeting#uo-waittargetself) — Prepara una respuesta para el siguiente destino del servidor mediante el alias self.
- [UO.WaitTargetTile](ES-UO-Topic-targeting#uo-waittargettile) — Prepara un objetivo de coordenadas con gráficos en mosaico opcionales.
- [UO.WaitTargetType](ES-UO-Topic-targeting#uo-waittargettype) — Busca un elemento en graphic/hue y lo coloca en la cola del siguiente objetivo.
- [UO.WaitTargetXYZ](ES-UO-Topic-targeting#uo-waittargetxyz) — Prepara un objetivo de coordenadas con graphic=0 para la siguiente vista del servidor.
- [UO.WaitTextEntry](ES-UO-Topic-menus-context-menus#uo-waittextentry) — Intenta escribir texto en la entrada de texto del gump actual.
- [UO.WarMode](ES-UO-Topic-combat#uo-warmode) — Lee o consulta el modo de combate del personaje.
- [UO.WarTargetID](ES-UO-Topic-combat#uo-wartargetid) — Lee el serial del último objetivo del ataque.
- [UO.WearItem](ES-UO-Topic-character-Part-5#uo-wearitem) — Equipa el elemento seleccionado a la capa numérica de tu personaje.
- [UO.Weight](ES-UO-Topic-character-Part-5#uo-weight) — Lee el contador de estado de tu personaje: peso actual en piedras.
- [UO.WorldNum](ES-UO-Topic-world-geometry-Part-2#uo-worldnum) — Lee el número de tarjeta actual del modelo del cliente.

<a name="uo-letter-x"></a>

## X

- [UO.X](ES-UO-Topic-world-geometry-Part-2#uo-x) — Lee la coordenada X del modelo del cliente.

<a name="uo-letter-y"></a>

## Y

- [UO.Y](ES-UO-Topic-world-geometry-Part-2#uo-y) — Lee la coordenada Y del modelo del cliente.

<a name="uo-letter-z"></a>

## Z

- [UO.Z](ES-UO-Topic-world-geometry-Part-2#uo-z) — Lee la altura Z del modelo del cliente.

<!-- GAMEPLAY-API -->

## Estado de ejecución y ajustes del juego

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings)
