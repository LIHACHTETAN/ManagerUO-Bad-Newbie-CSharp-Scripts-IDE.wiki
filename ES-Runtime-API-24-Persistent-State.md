[Українська](Runtime-API-24-Persistent-State) · [Русский](RU-Runtime-API-24-Persistent-State) · [English](EN-Runtime-API-24-Persistent-State) · [Deutsch](DE-Runtime-API-24-Persistent-State) · [Français](FR-Runtime-API-24-Persistent-State) · [Italiano](IT-Runtime-API-24-Persistent-State) · [Español](ES-Runtime-API-24-Persistent-State) · [繁體中文](ZH-TW-Runtime-API-24-Persistent-State) · [日本語](JA-Runtime-API-24-Persistent-State) · [한국어](KO-Runtime-API-24-Persistent-State)

# Tiempo de ejecución API: estado persistente

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-adddir"></a>
### [UO.AddDir](ES-API-UO-AddDir)

[Movimiento](ES-UO-Topic-movement)

Agrega los valores pasados ​​a la lista de compatibilidad del mismo nombre para el tiempo de ejecución actual. Los elementos se serializan mediante |; Este es un cambio en la lista local, no una acción de juego independiente.

<a id="api-uo-addfigure"></a>
### [UO.AddFigure](ES-API-UO-AddFigure)

[Client UI](ES-UO-Topic-client-ui)

Creates a persistent client-side overlay entry used by the actual ClassicUO `WorldMapGump`. The map renders line, ellipse, rectangle, direction-arrow and text figure kinds. World-coordinate figures follow the current map transform/zoom; screen-coordinate figures are relative to the map gump. The returned ID is used by `UpdateFigure` and `RemoveFigure`.

<a id="api-uo-addgate"></a>
### [UO.AddGate](ES-API-UO-AddGate)

[Magia](ES-UO-Topic-magic)

El comando se utiliza para agregar una carga de puerta al runbook de objetos estándar.

<a id="api-uo-alarm"></a>
### [UO.Alarm](ES-API-UO-Alarm)

[Sound & Visual Environment](ES-UO-Topic-sound-visual-environment)

Imprime la palabra Alarm en el syslog local ClassicUO. Úselo como nota sobre la ocurrencia de una condición en el script.

<a id="api-uo-alwaysrun"></a>
### [UO.AlwaysRun](ES-API-UO-AlwaysRun)

[Movimiento](ES-UO-Topic-movement)

Cambia el estado de la casilla de verificación en las opciones del cliente Ejecutar siempre (si el cliente admite esta opción).

<a id="api-uo-apinameexists"></a>
### [UO.ApiNameExists](ES-API-UO-ApiNameExists)

[Diagnóstico e introspección](ES-UO-Topic-diagnostics-introspection)

Devuelve 1 si el nombre del comando especificado está registrado en tiempo de ejecución, 0 en caso contrario. Para verificar la cantidad de argumentos use ApiSignatureExists, para valores sin llamada use ApiParameterExists.

<a id="api-uo-apiparameterexists"></a>
### [UO.ApiParameterExists](ES-API-UO-ApiParameterExists)

[Diagnóstico e introspección](ES-UO-Topic-diagnostics-introspection)

Comprueba un valor de tiempo de ejecución registrado o un objeto con nombre. Devuelve 1 o 0. Un nombre vacío da 0; Las opciones con UO están marcadas. y sin prefijo.

<a id="api-uo-apisignatureexists"></a>
### [UO.ApiSignatureExists](ES-API-UO-ApiSignatureExists)

[Diagnóstico e introspección](ES-UO-Topic-diagnostics-introspection)

Devuelve 1 si hay un registro del nombre especificado con el número de argumentos dado. Esta es una verificación de nombre y aridad, no una confirmación de tipos de valores o disponibilidad de objetos del juego.

<a id="api-uo-arm"></a>
### [UO.Arm](ES-API-UO-Arm)

[Personaje](ES-UO-Topic-character)

Quita todas las armas y luego se arma con el conjunto my_name, previamente memorizado con el comando SetArm.

<a id="api-uo-autobuy"></a>
### [UO.AutoBuy](ES-API-UO-AutoBuy)

[Tiendas y vendedores](ES-UO-Topic-shops-vendors)

Instala un gancho automático para compras a proveedores.

<a id="api-uo-autobuyex"></a>
### [UO.AutoBuyEx](ES-API-UO-AutoBuyEx)

[Tiendas y vendedores](ES-UO-Topic-shops-vendors)

Versión ampliada de AutoBuy con filtrado adicional por precio y nombre del artículo.

<a id="api-uo-autosell"></a>
### [UO.AutoSell](ES-API-UO-AutoSell)

[Tiendas y vendedores](ES-UO-Topic-shops-vendors)

Configura un gancho automático para vender a proveedores.

<a id="api-uo-bandageself"></a>
### [UO.BandageSelf](ES-API-UO-BandageSelf)

[Combate](ES-UO-Topic-combat)

Intenta usar vendajes en el personaje actual.

<a id="api-uo-booksetheader"></a>
### [UO.BookSetHeader](ES-API-UO-BookSetHeader)

[Libros](ES-UO-Topic-books)

Finds the currently open `ModernBookGump`, verifies that it is editable, updates the visible title/author controls and sends `Send_BookHeaderChanged` (or the old-protocol header packet when required by the client version).

<a id="api-uo-bow"></a>
### [UO.Bow](ES-API-UO-Bow)

[Voz y chat](ES-UO-Topic-speech-chat)

Realiza el gesto de "reverencia": el personaje se inclina.

<a id="api-uo-boxhack"></a>
### [UO.BoxHack](ES-API-UO-BoxHack)

[Conversión y compatibilidad](ES-UO-Topic-conversion-compatibility)

Comando obsoleto para arreglar otro cliente nativo. En ClassicUO solo imprime un mensaje que indica que dicho parche no es necesario. No altera el movimiento, el habla ni los contenedores.

<a id="api-uo-buy"></a>
### [UO.Buy](ES-API-UO-Buy)

[Tiendas y vendedores](ES-UO-Topic-shops-vendors)

Al nombre del proveedor, el nombre agrega la palabra clave de compra del archivo injection.ini (generalmente comprar) y pronuncia esta frase, después de lo cual compra cosas de acuerdo con la lista en el menú de compras que mostrará el proveedor.

<a id="api-uo-canchangename"></a>
### [UO.CanChangeName](ES-API-UO-CanChangeName)

[Personajes y criaturas](ES-UO-Topic-mobiles)

Devuelve un puntero a la capacidad de cambiar el nombre del carácter especificado.

<a id="api-uo-checklag"></a>
### [UO.CheckLag](ES-API-UO-CheckLag)

[Cliente y conexión](ES-UO-Topic-client-connection)

Sends a tokenized 0x73 ping packet and waits for the matching server echo up to timeoutMS. It does not substitute IsOnline() for a network round trip.

<a id="api-uo-checklos"></a>
### [UO.CheckLOS](ES-API-UO-CheckLOS)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Un resultado positivo requiere llegar al punto final. Superar el límite transversal y las coordenadas no válidas no se consideran un éxito.

<a id="api-uo-circletrans"></a>
### [UO.CircleTrans](ES-API-UO-CircleTrans)

[Client UI](ES-UO-Topic-client-ui)

Cambia el estado de la casilla de verificación en las opciones del cliente de Transparency Circle.

<a id="api-uo-clearfigures"></a>
### [UO.ClearFigures](ES-API-UO-ClearFigures)

[Client UI](ES-UO-Topic-client-ui)

Clears every client-side map figure created through the C# `AddFigure` API. Normal World Map marker files/user markers are not affected.

<a id="api-uo-clearinfowindow"></a>
### [UO.ClearInfoWindow](ES-API-UO-ClearInfoWindow)

[Client UI](ES-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-closeuo"></a>
### [UO.CloseUO](ES-API-UO-CloseUO)

[Cliente y conexión](ES-UO-Topic-client-connection)

Cierre la ventana del cliente Ultima Online.

<a id="api-uo-concolor"></a>
### [UO.ConColor](ES-API-UO-ConColor)

[Client UI](ES-UO-Topic-client-ui)

Cambia el color del texto que escribe Inyección en la consola.

<a id="api-uo-connect"></a>
### [UO.Connect](ES-API-UO-Connect)

[Cliente y conexión](ES-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-consoleentryreply"></a>
### [UO.ConsoleEntryReply](ES-API-UO-ConsoleEntryReply)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-consoleentryunicodereply"></a>
### [UO.ConsoleEntryUnicodeReply](ES-API-UO-ConsoleEntryUnicodeReply)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-convertintegertoflags"></a>
### [UO.ConvertIntegerToFlags](ES-API-UO-ConvertIntegerToFlags)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-disarm"></a>
### [UO.Disarm](ES-API-UO-Disarm)

[Personaje](ES-UO-Topic-character)

Quita objetos de ambas manos (derecha e izquierda) a la mochila del personaje.

<a id="api-uo-disconnect"></a>
### [UO.Disconnect](ES-API-UO-Disconnect)

[Cliente y conexión](ES-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-dismount"></a>
### [UO.Dismount](ES-API-UO-Dismount)

[Personaje](ES-UO-Topic-character)

Bájate del caballo y pon una "silla de montar" en tu mochila, un objeto asociado con el caballo, ¿ves?

<a id="api-uo-dist"></a>
### [UO.Dist](ES-API-UO-Dist)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Devuelve la distancia en mosaicos entre dos puntos (X1, Y1) y (X2, Y2).

<a id="api-uo-drag"></a>
### [UO.Drag](ES-API-UO-Drag)

[Objetos](ES-UO-Topic-items)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dump"></a>
### [UO.Dump](ES-API-UO-Dump)

[Diagnóstico e introspección](ES-UO-Topic-diagnostics-introspection)

Escribe todo lo conocido en el mundo en un archivo de registro, indicando los parámetros principales.

<a id="api-uo-dye"></a>
### [UO.Dye](ES-API-UO-Dye)

[Objetos](ES-UO-Topic-items)

Comando antiguo mantenido por compatibilidad.

<a id="api-uo-emoteaction"></a>
### [UO.EmoteAction](ES-API-UO-EmoteAction)

[Voz y chat](ES-UO-Topic-speech-chat)

Pasa el nombre de cadena de la animación/acción a GameActions.EmoteAction. Esta es una acción de personaje, no imprimir texto normal en un diario.

<a id="api-uo-euo2id"></a>
### [UO.EUO2ID](ES-API-UO-EUO2ID)

[Conversión y compatibilidad](ES-UO-Topic-conversion-compatibility)

Descodifica la entrada de letras EasyUO en un identificador numérico. Ambos comandos usan DecodeEasyUoId; el resultado es int, no una cadena hexadecimal.

<a id="api-uo-euo2inj"></a>
### [UO.EUO2Inj](ES-API-UO-EUO2Inj)

[Conversión y compatibilidad](ES-UO-Topic-conversion-compatibility)

Convierte la notación literal serial EasyUO (base 26, A=0) en una inyección de cadena hexadecimal. Las cartas no distinguen entre mayúsculas y minúsculas; se omiten los caracteres que no son letras. La función inversa es Inj2EUO.

<a id="api-uo-exists"></a>
### [UO.Exists](ES-API-UO-Exists)

[Objetos](ES-UO-Topic-items)

Comprueba si el serial está presente en el mundo del cliente cargado: 1 - el objeto fue encontrado, 0 - no. La sobrecarga de cadenas primero resuelve el nombre del objeto. La ausencia del mundo del cliente no prueba la eliminación en el servidor.

<a id="api-uo-extendedinfo"></a>
### [UO.ExtendedInfo](ES-API-UO-ExtendedInfo)

[Diagnóstico e introspección](ES-UO-Topic-diagnostics-introspection)

Devuelve información ampliada sobre un carácter como una entrada TExtendedInfo.

<a id="api-uo-fillinfowindow"></a>
### [UO.FillInfoWindow](ES-API-UO-FillInfoWindow)

[Client UI](ES-UO-Topic-client-ui)

Writes to the Info Window through the client text-information route. It does not merely emit a normal in-game/system chat message.

<a id="api-uo-fillnewwindow"></a>
### [UO.FillNewWindow](ES-API-UO-FillNewWindow)

[Client UI](ES-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-filterspeech"></a>
### [UO.FilterSpeech](ES-API-UO-FilterSpeech)

[Voz y chat](ES-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-filterweather"></a>
### [UO.FilterWeather](ES-API-UO-FilterWeather)

[Sound & Visual Environment](ES-UO-Topic-sound-visual-environment)

Activa/desactiva el permiso para cambiar el clima.

<a id="api-uo-fixtalk"></a>
### [UO.FixTalk](ES-API-UO-FixTalk)

[Voz y chat](ES-UO-Topic-speech-chat)

Comando obsoleto para arreglar otro cliente nativo. En ClassicUO solo imprime un mensaje que indica que dicho parche no es necesario. No altera el movimiento, el habla ni los contenedores.

<a id="api-uo-flying"></a>
### [UO.Flying](ES-API-UO-Flying)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-fontcolor"></a>
### [UO.FontColor](ES-API-UO-FontColor)

[Client UI](ES-UO-Topic-client-ui)

Establece el color del habla de tu personaje.

<a id="api-uo-forget"></a>
### [UO.Forget](ES-API-UO-Forget)

[Objetos](ES-UO-Topic-items)

Elimina un objeto de la memoria de inyección.

<a id="api-uo-foundedparamid"></a>
### [UO.FoundedParamId](ES-API-UO-FoundedParamId)

[Journal](ES-UO-Topic-journal)

Compatibility alias for the pattern-selection state used by journal searches. For `'first|second|third'`, matching `second` sets `FoundedParamId()` to `1`. It no longer exposes the internal ClassicUO journal text/message type.

<a id="api-uo-frozen"></a>
### [UO.Frozen](ES-API-UO-Frozen)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-funrunning"></a>
### [UO.FunRunning](ES-API-UO-FunRunning)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Devuelve 1 si el administrador encontró el procedimiento C# y se está ejecutando actualmente; en caso contrario, 0. El argumento es el nombre del procedimiento.

<a id="api-uo-gameserveripstring"></a>
### [UO.GameServerIPString](ES-API-UO-GameServerIPString)

[Cliente y conexión](ES-UO-Topic-client-connection)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getaltname"></a>
### [UO.GetAltName](ES-API-UO-GetAltName)

[Objetos](ES-UO-Topic-items)

Devuelve el "nombre alternativo" del objeto con ObjID.

<a id="api-uo-getautobuydelay"></a>
### [UO.GetAutoBuyDelay](ES-API-UO-GetAutoBuyDelay)

[Tiendas y vendedores](ES-UO-Topic-shops-vendors)

Devuelve el retraso (en milisegundos) aplicado después de cada operación de compra automática mediante AutoBuy o AutoBuyEx.

<a id="api-uo-getautoselldelay"></a>
### [UO.GetAutoSellDelay](ES-API-UO-GetAutoSellDelay)

[Tiendas y vendedores](ES-UO-Topic-shops-vendors)

Devuelve el retraso (en milisegundos) aplicado después de cada operación de venta automática hasta AutoSell.

<a id="api-uo-getbuffbarinfo"></a>
### [UO.GetBuffBarInfo](ES-API-UO-GetBuffBarInfo)

[Mejoras y efectos](ES-UO-Topic-buffs-effects)

Devuelve una lista de las ventajas y desventajas activas del personaje.

<a id="api-uo-getcliloc"></a>
### [UO.GetCliloc](ES-API-UO-GetCliloc)

[Localización](ES-UO-Topic-localization)

Devuelve el texto de la información sobre herramientas de un objeto con ObjID como una cadena preparada.

<a id="api-uo-getclilocbyid"></a>
### [UO.GetClilocByID](ES-API-UO-GetClilocByID)

[Localización](ES-UO-Topic-localization)

Devuelve una cadena cliloc localizada en el ClilocID especificado.

<a id="api-uo-getcolor"></a>
### [UO.GetColor](ES-API-UO-GetColor)

[Objetos](ES-UO-Topic-items)

Devuelve el color (hue) del objeto con ObjID.

<a id="api-uo-getcontent"></a>
### [UO.GetContent](ES-API-UO-GetContent)

[Contenedores](ES-UO-Topic-containers)

Devuelve el contenido del contenedor con ID como una matriz de entradas TContentItemData.

<a id="api-uo-getdex"></a>
### [UO.GetDex](ES-API-UO-GetDex)

[Personaje](ES-UO-Topic-character)

Reads Dexterity from `PlayerMobile`. `UO.GetDex()` is equivalent to reading the active player's value. `UO.GetDex(self)` reads the same value.

<a id="api-uo-getdir"></a>
### [UO.GetDir](ES-API-UO-GetDir)

[Movimiento](ES-UO-Topic-movement)

Devuelve un parámetro de objeto (personaje jugador por defecto): dirección, de 0 a 7

<a id="api-uo-geteasyuo"></a>
### [UO.GetEasyUO](ES-API-UO-GetEasyUO)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Devuelve el valor de la variable global EasyUO por su número de índice.

<a id="api-uo-getflags"></a>
### [UO.GetFlags](ES-API-UO-GetFlags)

[Objetos](ES-UO-Topic-items)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getflying"></a>
### [UO.GetFlying](ES-API-UO-GetFlying)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-getfrozen"></a>
### [UO.GetFrozen](ES-API-UO-GetFrozen)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-getgraphic"></a>
### [UO.GetGraphic](ES-API-UO-GetGraphic)

[Objetos](ES-UO-Topic-items)

Devuelve un parámetro de objeto (personaje jugador por defecto) - tipo de objeto

<a id="api-uo-getinfo"></a>
### [UO.GetInfo](ES-API-UO-GetInfo)

[Diagnóstico e introspección](ES-UO-Topic-diagnostics-introspection)

En la implementación actual, toma la cadena exacta "carácter" y devuelve el nombre de su carácter. Para cualquier otro valor, devuelve la cadena "UNKNOWN". Este no es un comando de ventana Info, ni es una consulta de propiedad arbitraria de propósito general.

<a id="api-uo-getint"></a>
### [UO.GetInt](ES-API-UO-GetInt)

[Personaje](ES-UO-Topic-character)

Reads Intelligence from `PlayerMobile`. `UO.GetInt()` is equivalent to reading the active player's value. `UO.GetInt(self)` reads the same value.

<a id="api-uo-getlocked"></a>
### [UO.GetLocked](ES-API-UO-GetLocked)

[Objetos](ES-UO-Topic-items)

Lee el indicador de parálisis del personaje cargado: 1 - IsParalyzed está configurado; de lo contrario, 0. No revisa las cerraduras del cofre ni de las puertas.

<a id="api-uo-getmapcell"></a>
### [UO.GetMapCell](ES-API-UO-GetMapCell)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-getmobile"></a>
### [UO.GetMobile](ES-API-UO-GetMobile)

[Personajes y criaturas](ES-UO-Topic-mobiles)

Devuelve datos detallados sobre el móvil desde ID como un registro TMobileData.

<a id="api-uo-getmobiles"></a>
### [UO.GetMobiles](ES-API-UO-GetMobiles)

[Personajes y criaturas](ES-UO-Topic-mobiles)

Enumera únicamente World.Mobiles cargados; Los objetos Item ordinarios están excluidos. El Search Core compartido aplica filtros opcionales y el orden más cercano.

<a id="api-uo-getname"></a>
### [UO.GetName](ES-API-UO-GetName)

[Objetos](ES-UO-Topic-items)

Devuelve el nombre del objeto con ObjID.

<a id="api-uo-getparalisa"></a>
### [UO.GetParalisa](ES-API-UO-GetParalisa)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-getparalysed"></a>
### [UO.GetParalysed](ES-API-UO-GetParalysed)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-getparalyzed"></a>
### [UO.GetParalyzed](ES-API-UO-GetParalyzed)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-getparent"></a>
### [UO.GetParent](ES-API-UO-GetParent)

[Contenedores](ES-UO-Topic-containers)

Devuelve ID del contenedor principal del objeto con ObjID.

<a id="api-uo-getprice"></a>
### [UO.GetPrice](ES-API-UO-GetPrice)

[Tiendas y vendedores](ES-UO-Topic-shops-vendors)

Devuelve el precio de un objeto con ObjID.

<a id="api-uo-getquantity"></a>
### [UO.GetQuantity](ES-API-UO-GetQuantity)

[Objetos](ES-UO-Topic-items)

Devuelve el tamaño de pila (recuento) del objeto con ObjID.

<a id="api-uo-getquestarrow"></a>
### [UO.GetQuestArrow](ES-API-UO-GetQuestArrow)

[Misiones y virtudes](ES-UO-Topic-quests-virtues)

Returns the quest-arrow state directly as [exists, x, y]. This is the C# adaptation of the historical Pascal var/out point.

<a id="api-uo-getresist"></a>
### [UO.GetResist](ES-API-UO-GetResist)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getrun"></a>
### [UO.GetRun](ES-API-UO-GetRun)

[Movimiento](ES-UO-Topic-movement)

Devuelve un parámetro del objeto (por defecto, el personaje del jugador), si se está ejecutando.

<a id="api-uo-getstatlockstate"></a>
### [UO.GetStatLockState](ES-API-UO-GetStatLockState)

[Personaje](ES-UO-Topic-character)

Devuelve el estado de bloqueo de la característica especificada.

<a id="api-uo-getstr"></a>
### [UO.GetStr](ES-API-UO-GetStr)

[Personaje](ES-UO-Topic-character)

Reads Strength from `PlayerMobile`. `UO.GetStr()` is equivalent to reading the active player's value. `UO.GetStr(self)` reads the same value.

<a id="api-uo-getsurfacez"></a>
### [UO.GetSurfaceZ](ES-API-UO-GetSurfaceZ)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Devuelve la altura promedio de la superficie (Z) de los mosaicos de paisaje en un punto del mapa específico.

<a id="api-uo-gettitle"></a>
### [UO.GetTitle](ES-API-UO-GetTitle)

[Personaje](ES-UO-Topic-character)

Devuelve el título (sufijo) de un objeto o móvil con el ObjID especificado.

<a id="api-uo-gettooltip"></a>
### [UO.GetTooltip](ES-API-UO-GetTooltip)

[Objetos](ES-UO-Topic-items)

Reads the current Object Property List. If the OPL is not cached yet, C# requests it from the shard and waits up to approximately **200 ms**, polling without blocking the ClassicUO UI thread. If data arrives, the object name and property text are combined into one string.

<a id="api-uo-gettooltiprec"></a>
### [UO.GetTooltipRec](ES-API-UO-GetTooltipRec)

[Objetos](ES-UO-Topic-items)

If structured OPL data is not cached, requests it and waits up to approximately **120 ms** without blocking the UI thread.

<a id="api-uo-getusercodepage"></a>
### [UO.GetUserCodepage](ES-API-UO-GetUserCodepage)

[Localización](ES-UO-Topic-localization)

Devuelve la codificación CodePage Encoding.Default del tiempo de ejecución actual .NET. Esto no es un cambio de idioma del cliente ni una promesa de codificación ANSI de Windows; moderno .NET generalmente devuelve UTF-8 (65001).

<a id="api-uo-getword"></a>
### [UO.GetWord](ES-API-UO-GetWord)

[Archivos / JSON / Datos](ES-UO-Topic-files-json-data)

Divide una cadena en palabras y devuelve la palabra con índice DESDE CERO. Sin delimitador, se utilizan espacios en blanco y se eliminan las partes vacías. Un índice inalcanzable devuelve una cadena vacía.

<a id="api-uo-ground"></a>
### [UO.Ground](ES-API-UO-Ground)

[Contenedores](ES-UO-Topic-containers)

Devuelve un valor especial que indica el terreno como objetivo o destino en los métodos de búsqueda y manejo de elementos.

<a id="api-uo-help"></a>
### [UO.Help](ES-API-UO-Help)

[Diagnóstico e introspección](ES-UO-Topic-diagnostics-introspection)

Imprime una pista sobre el uso de UO.* y la ruta al Manual en la configuración de C#. Este es un consejo rápido, no una descarga de ayuda de Internet.

<a id="api-uo-helprequest"></a>
### [UO.HelpRequest](ES-API-UO-HelpRequest)

[Client UI](ES-UO-Topic-client-ui)

Envía una solicitud al servidor para mostrar una ventana de ayuda (similar a presionar el botón “Help” en el cliente del juego).

<a id="api-uo-hex2int"></a>
### [UO.Hex2Int](ES-API-UO-Hex2Int)

[Conversión y compatibilidad](ES-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-http-body"></a>
### [UO.HTTP_Body](ES-API-UO-HTTP_Body)

[HTTP](ES-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-http-get"></a>
### [UO.HTTP_Get](ES-API-UO-HTTP_Get)

[HTTP](ES-UO-Topic-http)

Performs an HTTP GET. The one-argument form returns/uses the registered text semantics; the LStream overload writes raw response bytes to a supported C# MemoryStream/File target.

<a id="api-uo-http-header"></a>
### [UO.HTTP_Header](ES-API-UO-HTTP_Header)

[HTTP](ES-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-http-post"></a>
### [UO.HTTP_Post](ES-API-UO-HTTP_Post)

[HTTP](ES-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-info"></a>
### [UO.Info](ES-API-UO-Info)

[Diagnóstico e introspección](ES-UO-Topic-diagnostics-introspection)

Sin un argumento, habilita la orientación local para seleccionar un elemento o personaje cargado. Después de la selección, se abre la ventana C# Información del objeto y muestra la información en el registro. El formulario Info(serial) muestra inmediatamente texto sobre el objeto especificado en el registro y no abre el inspector. Si la selección interactiva no está disponible, el formulario sin argumento usa lasttarget. Para mosaicos terrestres y estáticos utilice InfoTile.

<a id="api-uo-infocolor"></a>
### [UO.InfoColor](ES-API-UO-InfoColor)

[Diagnóstico e introspección](ES-UO-Topic-diagnostics-introspection)

Registra el color del objeto en hexadecimal 0xHHHH. Sin argumento, se utiliza lasttarget; no hay valor de retorno.

<a id="api-uo-inj2euo"></a>
### [UO.Inj2EUO](ES-API-UO-Inj2EUO)

[Conversión y compatibilidad](ES-UO-Topic-conversion-compatibility)

Convierte una notación serial de 32 bits a literal con base 26 (A=0). Serie=0 da "A". La función inversa es EUO2Inj.

<a id="api-uo-inparty"></a>
### [UO.InParty](ES-API-UO-InParty)

[Grupo](ES-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-int"></a>
### [UO.Int](ES-API-UO-Int)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-int2hex"></a>
### [UO.Int2Hex](ES-API-UO-Int2Hex)

[Conversión y compatibilidad](ES-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-invitetoparty"></a>
### [UO.InviteToParty](ES-API-UO-InviteToParty)

[Grupo](ES-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-isfemale"></a>
### [UO.IsFemale](ES-API-UO-IsFemale)

[Personaje](ES-UO-Topic-character)

true si el personaje o criatura seleccionado tiene configurada la bandera de género femenino; en caso contrario false.

<a id="api-uo-isflying"></a>
### [UO.IsFlying](ES-API-UO-IsFlying)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-isfrozen"></a>
### [UO.IsFrozen](ES-API-UO-IsFrozen)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-ishouse"></a>
### [UO.IsHouse](ES-API-UO-IsHouse)

[Multis y Casas](ES-UO-Topic-multis-houses)

Devuelve true si el objeto especificado es un objeto múltiple (casa, barco u otra estructura de múltiples mosaicos), false en caso contrario.

<a id="api-uo-ismovable"></a>
### [UO.IsMovable](ES-API-UO-IsMovable)

[Objetos](ES-UO-Topic-items)

Devuelve true si el objeto especificado es móvil; en caso contrario, false.

<a id="api-uo-isparalysed"></a>
### [UO.IsParalysed](ES-API-UO-IsParalysed)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-isparalyzed"></a>
### [UO.IsParalyzed](ES-API-UO-IsParalyzed)

[Personaje](ES-UO-Topic-character)

true, si el personaje o criatura seleccionada está paralizada (congelada); en caso contrario false.

<a id="api-uo-isrunning"></a>
### [UO.IsRunning](ES-API-UO-IsRunning)

[Movimiento](ES-UO-Topic-movement)

true si el personaje o criatura seleccionado se está ejecutando actualmente; en caso contrario false.

<a id="api-uo-isyellowhits"></a>
### [UO.IsYellowHits](ES-API-UO-IsYellowHits)

[Personaje](ES-UO-Topic-character)

Devuelve true si el móvil especificado tiene una barra de salud amarilla (que indica invulnerabilidad o estado especial); en caso contrario, false.

<a id="api-uo-keypress"></a>
### [UO.KeyPress](ES-API-UO-KeyPress)

[Ratón y teclado](ES-UO-Topic-mouse-keyboard)

Emula una pulsación de tecla utilizando el código de clave virtual de Windows. El recuento y el retraso opcionales especifican el número de repeticiones y el retraso después de cada pulsación: por defecto 1 y 105 ms. Press es un alias de KeyPress. La entrada es recibida por la ventana del sistema operativo activo; El comando en sí no activa al cliente.

<a id="api-uo-launch"></a>
### [UO.Launch](ES-API-UO-Launch)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Ejecuta el nombre de archivo del programa externo con el parámetro de parámetros.

<a id="api-uo-light"></a>
### [UO.Light](ES-API-UO-Light)

[Sound & Visual Environment](ES-UO-Topic-sound-visual-environment)

Cambia la iluminación en el juego.

<a id="api-uo-lineid"></a>
### [UO.LineID](ES-API-UO-LineID)

[Journal](ES-UO-Topic-journal)

Devuelve el número de serie (ID) del altavoz de la última entrada de registro encontrada.

<a id="api-uo-lineindex"></a>
### [UO.LineIndex](ES-API-UO-LineIndex)

[Journal](ES-UO-Topic-journal)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-linename"></a>
### [UO.LineName](ES-API-UO-LineName)

[Journal](ES-UO-Topic-journal)

Devuelve el nombre del hablante de la última entrada de registro encontrada.

<a id="api-uo-losoptions"></a>
### [UO.LOSOptions](ES-API-UO-LOSOptions)

[Mundo y geometría](ES-UO-Topic-world-geometry)

`LOSOptions` is no longer a state-only setting. `UO.CheckLOS(...)` consumes the current value on every check. The C# implementation evaluates the currently loaded ClassicUO map, land, static, multi and world-item tile data. Walls and impassable tiles block LOS; RunUO mode also respects `NoShoot`; POL can opt into `NoShoot` and window-through behavior with the flags above.

<a id="api-uo-mfgi"></a>
### [UO.MFGI](ES-API-UO-MFGI)

[Buscar](ES-UO-Topic-search)

Muestra la lista actual de serial encontrados vía | en el formato 0xXXXXXXXX. No inicia una nueva búsqueda.

<a id="api-uo-mobilecanberenamed"></a>
### [UO.MobileCanBeRenamed](ES-API-UO-MobileCanBeRenamed)

[Personajes y criaturas](ES-UO-Topic-mobiles)

Devuelve true si se puede cambiar el nombre del móvil especificado (por ejemplo, mascota o seguidor); en caso contrario, false.

<a id="api-uo-morph"></a>
### [UO.Morph](ES-API-UO-Morph)

[Client UI](ES-UO-Topic-client-ui)

Cambia el cuerpo de tu personaje al tipo especificado.

<a id="api-uo-msg"></a>
### [UO.Msg](ES-API-UO-Msg)

[Voz y chat](ES-UO-Topic-speech-chat)

Envía texto al servidor.

<a id="api-uo-opendoor"></a>
### [UO.OpenDoor](ES-API-UO-OpenDoor)

[Movimiento](ES-UO-Topic-movement)

Envía una solicitud al servidor para abrir la puerta al personaje.

<a id="api-uo-paralyzed"></a>
### [UO.Paralyzed](ES-API-UO-Paralyzed)

[Personaje](ES-UO-Topic-character)

Devuelve true si el propio personaje está actualmente paralizado (congelado), false en caso contrario.

<a id="api-uo-partyacceptinvite"></a>
### [UO.PartyAcceptInvite](ES-API-UO-PartyAcceptInvite)

[Grupo](ES-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partycanlootme"></a>
### [UO.PartyCanLootMe](ES-API-UO-PartyCanLootMe)

[Grupo](ES-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partydeclineinvite"></a>
### [UO.PartyDeclineInvite](ES-API-UO-PartyDeclineInvite)

[Grupo](ES-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partyleave"></a>
### [UO.PartyLeave](ES-API-UO-PartyLeave)

[Grupo](ES-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-picking"></a>
### [UO.Picking](ES-API-UO-Picking)

[Objetos](ES-UO-Topic-items)

Devuelve 1 si el cursor del cliente tiene un elemento seleccionado, 0 en caso contrario. Este es el estado de la operación de transferencia, no el estado del objetivo.

<a id="api-uo-playwav"></a>
### [UO.PlayWav](ES-API-UO-PlayWav)

[Sound & Visual Environment](ES-UO-Topic-sound-visual-environment)

Reproduce el archivo WAV de forma asincrónica.

<a id="api-uo-predictedx"></a>
### [UO.PredictedX](ES-API-UO-PredictedX)

[Movimiento](ES-UO-Topic-movement)

Devuelve la coordenada X prevista de un carácter en función de la ruta de movimiento actual.

<a id="api-uo-predictedy"></a>
### [UO.PredictedY](ES-API-UO-PredictedY)

[Movimiento](ES-UO-Topic-movement)

Devuelve la coordenada Y prevista de un carácter en función de la ruta de movimiento actual.

<a id="api-uo-predictedz"></a>
### [UO.PredictedZ](ES-API-UO-PredictedZ)

[Movimiento](ES-UO-Topic-movement)

Devuelve la coordenada Z (altura) prevista de un personaje en función de la ruta de movimiento actual.

<a id="api-uo-press"></a>
### [UO.Press](ES-API-UO-Press)

[Ratón y teclado](ES-UO-Topic-mouse-keyboard)

Emula una pulsación de tecla utilizando el código de clave virtual de Windows. El recuento y el retraso opcionales especifican el número de repeticiones y el retraso después de cada pulsación: por defecto 1 y 105 ms. Press es un alias de KeyPress. La entrada es recibida por la ventana del sistema operativo activo; El comando en sí no activa al cliente.

<a id="api-uo-proxyip"></a>
### [UO.ProxyIP](ES-API-UO-ProxyIP)

[Proxy](ES-UO-Topic-proxy)

Reports proxy state only. It deliberately does **not** return the game-server IP as a fake proxy address.

<a id="api-uo-proxyport"></a>
### [UO.ProxyPort](ES-API-UO-ProxyPort)

[Proxy](ES-UO-Topic-proxy)

Reports proxy state only and does not mirror the game-server port.

<a id="api-uo-questrequest"></a>
### [UO.QuestRequest](ES-API-UO-QuestRequest)

[Misiones y virtudes](ES-UO-Topic-quests-virtues)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-random"></a>
### [UO.Random](ES-API-UO-Random)

[Archivos / JSON / Datos](ES-UO-Topic-files-json-data)

Devuelve un número entero aleatorio en el rango 0..maxnumber

<a id="api-uo-rename"></a>
### [UO.Rename](ES-API-UO-Rename)

[Personajes y criaturas](ES-UO-Topic-mobiles)

Envía una solicitud para cambiar el nombre del carácter mobile a newName. El servidor decide si se permite cambiar el nombre. El comando no devuelve nada.

<a id="api-uo-renamemobile"></a>
### [UO.RenameMobile](ES-API-UO-RenameMobile)

[Personajes y criaturas](ES-UO-Topic-mobiles)

Envía una solicitud al servidor para cambiar el nombre del móvil especificado.

<a id="api-uo-requeststats"></a>
### [UO.RequestStats](ES-API-UO-RequestStats)

[Personaje](ES-UO-Topic-character)

Envía un paquete de solicitud de estado al servidor del móvil especificado.

<a id="api-uo-resend"></a>
### [UO.Resend](ES-API-UO-Resend)

[Cliente y conexión](ES-UO-Topic-client-connection)

Actualiza al menos las coordenadas exactas del personaje y, en muchos fragmentos, también los objetos circundantes.

<a id="api-uo-salute"></a>
### [UO.Salute](ES-API-UO-Salute)

[Voz y chat](ES-UO-Topic-speech-chat)

Realiza una animación de fuegos artificiales (emoción) para el personaje.

<a id="api-uo-scanint"></a>
### [UO.ScanInt](ES-API-UO-ScanInt)

[Conversión y compatibilidad](ES-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-set"></a>
### [UO.Set](ES-API-UO-Set)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

En esta implementación, solo se cambian tres configuraciones con nombre: finddistance (distancia de búsqueda), grabdelay (retraso de transporte en ms), equipfordress (modo de equipamiento en Dress). Los nombres se comparan sin distinguir entre mayúsculas y minúsculas. Las sobrecargas numéricas y de cadenas utilizan la misma ruta; La cadena admite 0x/0X, el número no válido se convierte en 0. Un nombre desconocido no cambia la configuración y no provoca un error. Este no es un configurador universal de todos los valores de tiempo de ejecución de 310.

<a id="api-uo-setarextparams"></a>
### [UO.SetARExtParams](ES-API-UO-SetARExtParams)

[Personaje](ES-UO-Topic-character)

The values are no longer stored as inert runtime-only strings. C# passes them into the actual ClassicUO reconnect selection pipeline:

<a id="api-uo-setarm"></a>
### [UO.SetArm](ES-API-UO-SetArm)

[Personaje](ES-UO-Topic-character)

Recuerda el arma equipada en el personaje bajo el nombre establecido Name.

<a id="api-uo-setautobuydelay"></a>
### [UO.SetAutoBuyDelay](ES-API-UO-SetAutoBuyDelay)

[Tiendas y vendedores](ES-UO-Topic-shops-vendors)

Establece el retraso (en milisegundos) entre compras automáticas activadas por AutoBuy / AutoBuyEx.

<a id="api-uo-setautoselldelay"></a>
### [UO.SetAutoSellDelay](ES-API-UO-SetAutoSellDelay)

[Tiendas y vendedores](ES-UO-Topic-shops-vendors)

Establece el retraso (en milisegundos) entre las ventas automáticas activadas por AutoSell.

<a id="api-uo-setbadlocation"></a>
### [UO.SetBadLocation](ES-API-UO-SetBadLocation)

[Buscar](ES-UO-Topic-search)

Marca un mosaico del mapa como intransitable para el sistema de búsqueda de caminos.

<a id="api-uo-setcatchbag"></a>
### [UO.SetCatchBag](ES-API-UO-SetCatchBag)

[Contenedores](ES-UO-Topic-containers)

Designa un contenedor como una "bolsa de captura": todos los elementos recibidos por el personaje (botín, intercambio, etc.) se mueven automáticamente a este contenedor.

<a id="api-uo-setdefault"></a>
### [UO.SetDefault](ES-API-UO-SetDefault)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

El comando se utiliza para establecer la runa predeterminada en el runbook estándar.

<a id="api-uo-seteasyuo"></a>
### [UO.SetEasyUO](ES-API-UO-SetEasyUO)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Escribe el valor en el registro general de EasyUO (solo Windows).

<a id="api-uo-setevent"></a>
### [UO.SetEvent](ES-API-UO-SetEvent)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Registers or removes a legacy C# event handler. Registration captures the current state and does **not** execute the handler immediately. Supported live events are `SeeNewPlayer`, `Death`, `ChangeHitPoints`, `ChangeMana`, and `ChangeStamina`; they are evaluated while the script yields through `UO.Wait`. `repeat=false/0` is one-shot and is automatically disabled after the first matching transition; `repeat=true/1` remains armed. For historical compatibility, a non-numeric third argument such as `'exec OnChange'` is treated as the handler name and enables repeating mode.

<a id="api-uo-seteventproc"></a>
### [UO.SetEventProc](ES-API-UO-SetEventProc)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Registers a repeating handler through the same live-state event engine as `UO.SetEvent`. `Procname=''` unregisters the event. Registration does not execute the handler immediately; the handler is evaluated on subsequent `UO.Wait` yields when the documented event transition occurs.

<a id="api-uo-setrec"></a>
### [UO.SetRec](ES-API-UO-SetRec)

[Grabar / Reproducir](ES-UO-Topic-record-playback)

`UO.SetRec()` is the one-shot recorder. It clears the previous recording, arms capture, then lets the next compatible legacy `UO.*` command execute normally while storing the command name together with its typed arguments. The recorder disarms immediately after that one capture; `UO.UseRec()` replays the saved action.

<a id="api-uo-setseason"></a>
### [UO.SetSeason](ES-API-UO-SetSeason)

[Sound & Visual Environment](ES-UO-Topic-sound-visual-environment)

Establece la estación según season_num: 0 - predeterminado (actual) 1 - primavera 2 - verano 3 - otoño 4 - invierno 5 - desolación (sequía)

<a id="api-uo-setshowz"></a>
### [UO.SetShowZ](ES-API-UO-SetShowZ)

[Client UI](ES-UO-Topic-client-ui)

Guarda la bandera local showZ (0/1). Esta bandera no está relacionada con la representación: el comando en sí no incluye la visualización de la altura. No debe describirse como un interruptor activo UI.

<a id="api-uo-setsilentmode"></a>
### [UO.SetSilentMode](ES-API-UO-SetSilentMode)

[Client UI](ES-UO-Topic-client-ui)

Controls automatic diagnostic output to the Info Window. When silent mode is disabled (`false`), Gump description/query helpers may both return their data and mirror the lines into the Info Window. When silent mode is enabled (`true`), those helpers return data without automatic Info Window output.

<a id="api-uo-setstatlockstate"></a>
### [UO.SetStatLockState](ES-API-UO-SetStatLockState)

[Personaje](ES-UO-Topic-character)

Envía una solicitud al servidor para cambiar el estado de bloqueo de las características de un personaje.

<a id="api-uo-setstatstate"></a>
### [UO.SetStatState](ES-API-UO-SetStatState)

[Personaje](ES-UO-Topic-character)

Alias ​​de SetStatLockState.

<a id="api-uo-shardname"></a>
### [UO.ShardName](ES-API-UO-ShardName)

[Cliente y conexión](ES-UO-Topic-client-connection)

Devuelve el nombre del fragmento al que el personaje está conectado actualmente (o al que estuvo conectado por última vez).

<a id="api-uo-shutdownwindows"></a>
### [UO.ShutdownWindows](ES-API-UO-ShutdownWindows)

[Conversión y compatibilidad](ES-UO-Topic-conversion-compatibility)

Un nombre compatible registrado cuya ejecución está explícitamente prohibida en ClassicUO: lanza NativeSubrutineException. Windows won't shut down. No lo utilice como comando de apagado del sistema en funcionamiento.

<a id="api-uo-snap"></a>
### [UO.Snap](ES-API-UO-Snap)

[Client UI](ES-UO-Topic-client-ui)

Guarda una instantánea del cliente a través de TakeScreenshot. Sin argumentos, se selecciona el nombre estándar, calidad=100 y includeUi=1. la calidad se limita a 1–100; includeUi determina si la interfaz está habilitada. Devuelve el resultado de una operación de guardado del cliente.

<a id="api-uo-snoop"></a>
### [UO.Snoop](ES-API-UO-Snoop)

[Habilidades](ES-UO-Topic-skills)

Abre un contenedor vacío, similar a Objeto, o que se muestra mediante la cruz si no se especifican parámetros.

<a id="api-uo-sound"></a>
### [UO.Sound](ES-API-UO-Sound)

[Sound & Visual Environment](ES-UO-Topic-sound-visual-environment)

Reproduce el sonido del juego según el número de serie.

<a id="api-uo-stealthcnt"></a>
### [UO.StealthCnt](ES-API-UO-StealthCnt)

[Habilidades](ES-UO-Topic-skills)

Devuelve el número de pasos que dio el personaje en modo sigiloso.

<a id="api-uo-stealthinfo"></a>
### [UO.ClientInfo](ES-API-UO-ClientInfo)

[Diagnóstico e introspección](ES-UO-Topic-diagnostics-introspection)

Returns information about the actual product version and embedded ClassicUO / BadNewbie / C# IDE runtime as `[productName, productVersion, clientPath]`. The version is sourced from the current C# IDE product version instead of the old hard-coded compatibility value `1.0`.

<a id="api-uo-Convert.ToString"></a>
### UO.Str

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksanim"></a>
### [UO.TicksAnim](ES-API-UO-TicksAnim)

[Sound & Visual Environment](ES-UO-Topic-sound-visual-environment)

Devuelve la etiqueta almacenada Timer en décimas de segundo. En esta implementación, se actualiza, en particular, cuando la prueba Move() tiene éxito. Este no es un contador de fotogramas de animación independiente.

<a id="api-uo-ticksuse"></a>
### [UO.TicksUse](ES-API-UO-TicksUse)

[Objetos](ES-UO-Topic-items)

Devuelve la etiqueta almacenada UO.Timer para aplicar el objeto. La unidad es una décima de segundo.

<a id="api-uo-togglefly"></a>
### [UO.ToggleFly](ES-API-UO-ToggleFly)

[Personaje](ES-UO-Topic-character)

Cambia el modo de vuelo del personaje Gárgola.

<a id="api-uo-unsetarm"></a>
### [UO.UnsetArm](ES-API-UO-UnsetArm)

[Personaje](ES-UO-Topic-character)

Elimina el conjunto de armas almacenado Name de la memoria.

<a id="api-uo-unsetcatchbag"></a>
### [UO.UnsetCatchBag](ES-API-UO-UnsetCatchBag)

[Contenedores](ES-UO-Topic-containers)

Restablece la "bolsa de captura" actual.

<a id="api-uo-usefromground"></a>
### [UO.UseFromGround](ES-API-UO-UseFromGround)

[Objetos](ES-UO-Topic-items)

Busca un objeto del tipo y color especificado en el suelo y luego lo usa (double-clic).

<a id="api-uo-useotherpaperdollscroll"></a>
### [UO.UseOtherPaperdollScroll](ES-API-UO-UseOtherPaperdollScroll)

[Personaje](ES-UO-Topic-character)

Abre el desplazamiento de estado del personaje (Estado del personaje, desde la ventana del muñeco de papel) para el móvil especificado.

<a id="api-uo-useproxy"></a>
### [UO.UseProxy](ES-API-UO-UseProxy)

[Proxy](ES-UO-Topic-proxy)

Compatibility query for proxy mode. The current ClassicUO/C# embedded runtime does not expose a separate proxy transport, so this returns `0` rather than pretending the normal game connection is a proxy.

<a id="api-uo-userec"></a>
### [UO.UseRec](ES-API-UO-UseRec)

[Grabar / Reproducir](ES-UO-Topic-record-playback)

Replays the command and typed arguments stored by the `UO.SetRec()` recorder through the same legacy compatibility dispatcher. Replay does not consume the recording, so the same action can be executed repeatedly. If no valid recording exists, `UO.UseRec()` performs no action and reports the missing recording in a connected client.

<a id="api-uo-useselfpaperdollscroll"></a>
### [UO.UseSelfPaperdollScroll](ES-API-UO-UseSelfPaperdollScroll)

[Personaje](ES-UO-Topic-character)

Abre el selector de estado del personaje (desde la ventana del muñeco de papel) para el personaje actual.

<a id="api-uo-usevirtue"></a>
### [UO.UseVirtue](ES-API-UO-UseVirtue)

[Misiones y virtudes](ES-UO-Topic-quests-virtues)

Activa la virtud especificada.

<a id="api-uo-version"></a>
### [UO.Version](ES-API-UO-Version)

[Diagnóstico e introspección](ES-UO-Topic-diagnostics-introspection)

Prints the real C# product version from the active ClassicUO / BadNewbie / C# IDE client. The value is sourced from the live product-version bridge and is not a hard-coded compatibility placeholder.
