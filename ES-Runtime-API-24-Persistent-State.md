[Українська](Runtime-API-24-Persistent-State) · [Русский](RU-Runtime-API-24-Persistent-State) · [English](EN-Runtime-API-24-Persistent-State) · [Deutsch](DE-Runtime-API-24-Persistent-State) · [Français](FR-Runtime-API-24-Persistent-State) · [Italiano](IT-Runtime-API-24-Persistent-State) · [Español](ES-Runtime-API-24-Persistent-State) · [繁體中文](ZH-TW-Runtime-API-24-Persistent-State) · [日本語](JA-Runtime-API-24-Persistent-State) · [한국어](KO-Runtime-API-24-Persistent-State)

# Tiempo de ejecución API: estado persistente

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-adddir"></a>
### [UO.AddDir](ES-UO-Topic-movement#uo-adddir)

[Movimiento](ES-UO-Topic-movement)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-addfigure"></a>
### [UO.AddFigure](ES-UO-Topic-client-ui#uo-addfigure)

[Client UI](ES-UO-Topic-client-ui)

Agrega una figura local al mapa mundial de ClassicUO y devuelve su ID. La cifra se almacena en el lado del cliente, no se notifica al servidor del juego.


<a id="api-uo-addgate"></a>
### [UO.AddGate](ES-UO-Topic-magic#uo-addgate)

[Magia](ES-UO-Topic-magic)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-alarm"></a>
### [UO.Alarm](ES-UO-Topic-sound-visual-environment#uo-alarm)

[Sound & Visual Environment](ES-UO-Topic-sound-visual-environment)

Imprime la palabra Alarm en el syslog local ClassicUO. Úselo como nota sobre la ocurrencia de una condición en el script.

<a id="api-uo-alwaysrun"></a>
### [UO.AlwaysRun](ES-UO-Topic-movement#uo-alwaysrun)

[Movimiento](ES-UO-Topic-movement)

Lee o cambia la configuración de ejecución constante del perfil ClassicUO actual.


<a id="api-uo-apinameexists"></a>
### [UO.ApiNameExists](ES-UO-Topic-diagnostics-introspection#uo-apinameexists)

[Diagnóstico e introspección](ES-UO-Topic-diagnostics-introspection)

Comprueba el registro del nombre de la función nativa que se llama.


<a id="api-uo-apiparameterexists"></a>
### [UO.ApiParameterExists](ES-UO-Topic-diagnostics-introspection#uo-apiparameterexists)

[Diagnóstico e introspección](ES-UO-Topic-diagnostics-introspection)

Comprueba si está registrado un valor de tiempo de ejecución o un objeto con nombre.


<a id="api-uo-apisignatureexists"></a>
### [UO.ApiSignatureExists](ES-UO-Topic-diagnostics-introspection#uo-apisignatureexists)

[Diagnóstico e introspección](ES-UO-Topic-diagnostics-introspection)

Prueba el registro de un nombre con el número de argumentos dado.


<a id="api-uo-arm"></a>
### [UO.Arm](ES-UO-Topic-character#uo-arm)

[Personaje](ES-UO-Topic-character)

Restaura un conjunto de armas y escudos con nombre previamente guardado.


<a id="api-uo-autobuy"></a>
### [UO.AutoBuy](ES-UO-Topic-shops-vendors#uo-autobuy)

[Tiendas y vendedores](ES-UO-Topic-shops-vendors)

Crea, actualiza o elimina una regla de compra automática en la lista principal predeterminada del perfil actual de BadNewbie. El comando configura el procesamiento futuro de la oferta del vendedor NPC; no dice compra/venta, no abre tienda y no confirma la transacción. Procedimiento completo: [listados de tiendas](ES-Shop-Lists).


<a id="api-uo-autobuyex"></a>
### [UO.AutoBuyEx](ES-UO-Topic-shops-vendors#uo-autobuyex)

[Tiendas y vendedores](ES-UO-Topic-shops-vendors)

Crea, actualiza o elimina una regla de compra automática en la lista principal predeterminada del perfil actual de BadNewbie. El comando configura el procesamiento futuro de la oferta del vendedor NPC; no dice compra/venta, no abre tienda y no confirma la transacción. Procedimiento completo: [listados de tiendas](ES-Shop-Lists).


<a id="api-uo-autosell"></a>
### [UO.AutoSell](ES-UO-Topic-shops-vendors#uo-autosell)

[Tiendas y vendedores](ES-UO-Topic-shops-vendors)

Crea, actualiza o elimina una regla de venta automática en la lista principal predeterminada del perfil actual de BadNewbie. El comando configura el procesamiento futuro de la oferta del vendedor NPC; no dice compra/venta, no abre tienda y no confirma la transacción. Procedimiento completo: [listados de tiendas](ES-Shop-Lists).


<a id="api-uo-bandageself"></a>
### [UO.BandageSelf](ES-UO-Topic-combat#uo-bandageself)

[Combate](ES-UO-Topic-combat)

Coloca al personaje como UO.Wait-objetivo y usa un vendaje del tipo `0x0E21` seleccionado de la mochila. La operación es enviada por el cliente y ejecutada de forma asincrónica por el servidor.


<a id="api-uo-booksetheader"></a>
### [UO.BookSetHeader](ES-UO-Topic-books#uo-booksetheader)

[Libros](ES-UO-Topic-books)

Especifica el título y el autor del libro editable abierto.


<a id="api-uo-bow"></a>
### [UO.Bow](ES-UO-Topic-speech-chat#uo-bow)

[Voz y chat](ES-UO-Topic-speech-chat)

Envía la acción del personaje del arco a través de GameActions.EmoteAction.


<a id="api-uo-buy"></a>
### [UO.Buy](ES-UO-Topic-shops-vendors#uo-buy)

[Tiendas y vendedores](ES-UO-Topic-shops-vendors)

Crea, actualiza o elimina una regla de compra automática en la lista principal predeterminada del perfil actual de BadNewbie. El comando configura el procesamiento futuro de la oferta del vendedor NPC; no dice compra/venta, no abre tienda y no confirma la transacción. Procedimiento completo: [listados de tiendas](ES-Shop-Lists).


<a id="api-uo-canchangename"></a>
### [UO.CanChangeName](ES-UO-Topic-mobiles#uo-canchangename)

[Personajes y criaturas](ES-UO-Topic-mobiles)

Comprueba el signo conocido del cliente sobre la capacidad de cambiar el nombre de mobile.


<a id="api-uo-checklag"></a>
### [UO.CheckLag](ES-UO-Topic-client-connection#uo-checklag)

[Cliente y conexión](ES-UO-Topic-client-connection)

Comprueba si se ha recibido una nueva respuesta del servidor del juego dentro del tiempo asignado. Conveniente antes de continuar con el script después de un retraso en la red.


<a id="api-uo-checklos"></a>
### [UO.CheckLOS](ES-UO-Topic-world-geometry#uo-checklos)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Comprueba la transitabilidad local de una línea entre dos puntos del mapa mediante CheckPortableLineOfSight.


<a id="api-uo-circletrans"></a>
### [UO.CircleTrans](ES-UO-Topic-client-ui#uo-circletrans)

[Client UI](ES-UO-Topic-client-ui)

Lee o cambia la configuración del círculo de transparencia del perfil activo.


<a id="api-uo-clearfigures"></a>
### [UO.ClearFigures](ES-UO-Topic-client-ui#uo-clearfigures)

[Client UI](ES-UO-Topic-client-ui)

Elimina todas las formas de mapas personalizados y sus entradas de tiempo de ejecución.


<a id="api-uo-clearinfowindow"></a>
### [UO.ClearInfoWindow](ES-UO-Topic-client-ui#uo-clearinfowindow)

[Client UI](ES-UO-Topic-client-ui)

Borra las líneas de la ventana de texto del cliente.


<a id="api-uo-closeuo"></a>
### [UO.CloseUO](ES-UO-Topic-client-connection#uo-closeuo)

[Cliente y conexión](ES-UO-Topic-client-connection)

Solicita que la aplicación cliente actual salga a través de Client.Game.Exit.


<a id="api-uo-concolor"></a>
### [UO.ConColor](ES-UO-Topic-client-ui#uo-concolor)

[Client UI](ES-UO-Topic-client-ui)

Establece UO hue para mensajes del sistema posteriores de este tiempo de ejecución de script.


<a id="api-uo-connect"></a>
### [UO.Connect](ES-UO-Topic-client-connection#uo-connect)

[Cliente y conexión](ES-UO-Topic-client-connection)

Solicita conexión o reconexión de la sesión actual del cliente.


<a id="api-uo-consoleentryreply"></a>
### [UO.ConsoleEntryReply](ES-UO-Topic-menus-context-menus#uo-consoleentryreply)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Responde con texto al mensaje del servidor activo a través de MessageManager.SendServerPromptResponse.


<a id="api-uo-consoleentryunicodereply"></a>
### [UO.ConsoleEntryUnicodeReply](ES-UO-Topic-menus-context-menus#uo-consoleentryunicodereply)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Responde con texto al mensaje del servidor activo a través de MessageManager.SendServerPromptResponse.


<a id="api-uo-convertintegertoflags"></a>
### [UO.ConvertIntegerToFlags](ES-UO-Topic-world-geometry#uo-convertintegertoflags)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Analiza una máscara numérica de indicadores de mosaicos en una matriz de nombres de enumeración TileFlag.


<a id="api-uo-disarm"></a>
### [UO.Disarm](ES-UO-Topic-character#uo-disarm)

[Personaje](ES-UO-Topic-character)

Elimina armas y escudos de las manos: capas 1 y 2. No afecta la ropa.


<a id="api-uo-disconnect"></a>
### [UO.Disconnect](ES-UO-Topic-client-connection#uo-disconnect)

[Cliente y conexión](ES-UO-Topic-client-connection)

Desconecta el transporte del cliente actual o instalado y prepara scripts para la reconexión.


<a id="api-uo-dismount"></a>
### [UO.Dismount](ES-UO-Topic-character#uo-dismount)

[Personaje](ES-UO-Topic-character)

Bájate del caballo y pon una "silla de montar" en tu mochila, un objeto asociado con el caballo, ¿ves?

<a id="api-uo-dist"></a>
### [UO.Dist](ES-UO-Topic-world-geometry#uo-dist)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Calcula la distancia en celdas entre dos puntos del mundo: la mayor de las diferencias absolutas entre X e Y.


<a id="api-uo-drag"></a>
### [UO.Drag](ES-UO-Topic-items#uo-drag)

[Objetos](ES-UO-Topic-items)

Levanta un elemento específico al cursor; un formulario separado de cuatro argumentos arrastra el mouse en una ventana de Windows.


<a id="api-uo-dump"></a>
### [UO.Dump](ES-UO-Topic-diagnostics-introspection#uo-dump)

[Diagnóstico e introspección](ES-UO-Topic-diagnostics-introspection)

Imprime una instantánea de diagnóstico de un objeto conocido por el cliente.


<a id="api-uo-dye"></a>
### [UO.Dye](ES-UO-Topic-items#uo-dye)

[Objetos](ES-UO-Topic-items)

Utiliza el elemento colorante transferido; el segundo argumento preestablece el objeto UO.Wait-target.


<a id="api-uo-emoteaction"></a>
### [UO.EmoteAction](ES-UO-Topic-speech-chat#uo-emoteaction)

[Voz y chat](ES-UO-Topic-speech-chat)

Envía el nombre de la cadena de acción/animación del personaje a GameActions.EmoteAction.


<a id="api-uo-euo2id"></a>
### [UO.EUO2ID](ES-UO-Topic-conversion-compatibility#uo-euo2id)

[Conversión y compatibilidad](ES-UO-Topic-conversion-compatibility)

Decodifica la notación literal EasyUO en base 26 con A=0.


<a id="api-uo-euo2inj"></a>
### [UO.EUO2Inj](ES-UO-Topic-conversion-compatibility#uo-euo2inj)

[Conversión y compatibilidad](ES-UO-Topic-conversion-compatibility)

Decodifica la notación literal EasyUO en base 26 con A=0.


<a id="api-uo-exists"></a>
### [UO.Exists](ES-UO-Topic-items#uo-exists)

[Objetos](ES-UO-Topic-items)

Comprueba la presencia de un objeto no eliminado en el mundo local del cliente.


<a id="api-uo-extendedinfo"></a>
### [UO.ExtendedInfo](ES-UO-Topic-diagnostics-introspection#uo-extendedinfo)

[Diagnóstico e introspección](ES-UO-Topic-diagnostics-introspection)

Devuelve cuatro campos de la configuración de conexión del cliente actual.


<a id="api-uo-fillinfowindow"></a>
### [UO.FillInfoWindow](ES-UO-Topic-client-ui#uo-fillinfowindow)

[Client UI](ES-UO-Topic-client-ui)

Agrega una línea a una ventana de texto y la muestra.


<a id="api-uo-fillnewwindow"></a>
### [UO.FillNewWindow](ES-UO-Topic-client-ui#uo-fillnewwindow)

[Client UI](ES-UO-Topic-client-ui)

Borra la ventana de texto, agrega una línea y la muestra.


<a id="api-uo-filterspeech"></a>
### [UO.FilterSpeech](ES-UO-Topic-speech-chat#uo-filterspeech)

[Voz y chat](ES-UO-Topic-speech-chat)

Habilita o deshabilita el filtro de voz del cliente.


<a id="api-uo-filterweather"></a>
### [UO.FilterWeather](ES-UO-Topic-sound-visual-environment#uo-filterweather)

[Sound & Visual Environment](ES-UO-Topic-sound-visual-environment)

Activa o desactiva el filtro meteorológico del cliente.


<a id="api-uo-flying"></a>
### [UO.Flying](ES-UO-Topic-character#uo-flying)

[Personaje](ES-UO-Topic-character)

Comprueba si el personaje está volando actualmente. Esto suele ser necesario para Gargoyle: por ejemplo, antes de iniciar una ruta o antes de solicitar habilitar un vuelo. Responde a la pregunta “¿mi personaje está volando ahora?” sin argumento. El comando sólo lee el estado: no permite volar, aterrizar ni mover al personaje.


<a id="api-uo-fontcolor"></a>
### [UO.FontColor](ES-UO-Topic-client-ui#uo-fontcolor)

[Client UI](ES-UO-Topic-client-ui)

Establece hue en el UO.UOAMessage local posterior de este script. No cambia el color del habla del personaje, ni el tema normal UO.Print, InfoFindList o IDE.


<a id="api-uo-forget"></a>
### [UO.Forget](ES-UO-Topic-items#uo-forget)

[Objetos](ES-UO-Topic-items)

Sin un mensaje, elimina el nombre almacenado de los objetos en tiempo de ejecución.


<a id="api-uo-foundedparamid"></a>
### [UO.FoundedParamId](ES-UO-Topic-journal#uo-foundedparamid)

[Journal](ES-UO-Topic-journal)

Devuelve el número de la alternativa del patrón de búsqueda coincidente.


<a id="api-uo-frozen"></a>
### [UO.Frozen](ES-UO-Topic-character#uo-frozen)

[Personaje](ES-UO-Topic-character)

Comprueba la bandera de parálisis del personaje conocida por el cliente.


<a id="api-uo-funrunning"></a>
### [UO.FunRunning](ES-UO-Topic-scripts-runtime#uo-funrunning)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Comprueba si se ejecuta la devolución de llamada C# registrada con el nombre especificado. El resultado 1 habilita la pausa manual; una tarea completada o cancelada da 0.


<a id="api-uo-gameserveripstring"></a>
### [UO.GameServerIPString](ES-UO-Topic-client-connection#uo-gameserveripstring)

[Cliente y conexión](ES-UO-Topic-client-connection)

Lee la dirección del servidor configurado desde la configuración global del cliente.


<a id="api-uo-getaltname"></a>
### [UO.GetAltName](ES-UO-Topic-items#uo-getaltname)

[Objetos](ES-UO-Topic-items)

Lee el título del personaje conocido por el cliente: por ejemplo, profesión o firma después del nombre.


<a id="api-uo-getautobuydelay"></a>
### [UO.GetAutoBuyDelay](ES-UO-Topic-shops-vendors#uo-getautobuydelay)

[Tiendas y vendedores](ES-UO-Topic-shops-vendors)

Lee el retraso de compra automático actual desde el perfil del cliente.


<a id="api-uo-getautoselldelay"></a>
### [UO.GetAutoSellDelay](ES-UO-Topic-shops-vendors#uo-getautoselldelay)

[Tiendas y vendedores](ES-UO-Topic-shops-vendors)

Lee el retraso de venta automática actual desde el perfil del cliente.


<a id="api-uo-getbuffbarinfo"></a>
### [UO.GetBuffBarInfo](ES-UO-Topic-buffs-effects#uo-getbuffbarinfo)

[Mejoras y efectos](ES-UO-Topic-buffs-effects)

Devuelve una instantánea de los iconos de mejora del personaje actual.


<a id="api-uo-getcliloc"></a>
### [UO.GetCliloc](ES-UO-Topic-localization#uo-getcliloc)

[Localización](ES-UO-Topic-localization)

Lee el texto de propiedades del objeto terminado de OPL. GetTooltip y GetCliloc son sinónimos.


<a id="api-uo-getclilocbyid"></a>
### [UO.GetClilocByID](ES-UO-Topic-localization#uo-getclilocbyid)

[Localización](ES-UO-Topic-localization)

Traduce la plantilla cliloc de los archivos del juego y sustituye los parámetros pasados.


<a id="api-uo-getcolor"></a>
### [UO.GetColor](ES-UO-Topic-items#uo-getcolor)

[Objetos](ES-UO-Topic-items)

Lee el objeto hue y lo formatea como una cadena hexadecimal.


<a id="api-uo-getcontent"></a>
### [UO.GetContent](ES-UO-Topic-containers#uo-getcontent)

[Contenedores](ES-UO-Topic-containers)

Lee el contenido directo de un contenedor o artículos cargados en el suelo.


<a id="api-uo-getdex"></a>
### [UO.GetDex](ES-UO-Topic-character#uo-getdex)

[Personaje](ES-UO-Topic-character)

Lee la agilidad actual (Dexterity, DEX) del personaje.


<a id="api-uo-getdir"></a>
### [UO.GetDir](ES-UO-Topic-movement#uo-getdir)

[Movimiento](ES-UO-Topic-movement)

Lee la dirección del carácter del modelo del cliente.


<a id="api-uo-geteasyuo"></a>
### [UO.GetEasyUO](ES-UO-Topic-profiles-configuration#uo-geteasyuo)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Lee una cadena del registro de Windows del usuario EasyUO.


<a id="api-uo-getflags"></a>
### [UO.GetFlags](ES-UO-Topic-items#uo-getflags)

[Objetos](ES-UO-Topic-items)

Lee la máscara de bits Entity.Flags de un objeto conocido local.


<a id="api-uo-getflying"></a>
### [UO.GetFlying](ES-UO-Topic-character-Part-2#uo-getflying)

[Personaje](ES-UO-Topic-character)

Comprueba si el personaje está volando actualmente. Esto suele ser necesario para Gargoyle: por ejemplo, antes de iniciar una ruta o antes de solicitar habilitar un vuelo. Responde a la pregunta “¿mi personaje está volando ahora?” sin argumento. El comando sólo lee el estado: no permite volar, aterrizar ni mover al personaje.


<a id="api-uo-getfrozen"></a>
### [UO.GetFrozen](ES-UO-Topic-character-Part-2#uo-getfrozen)

[Personaje](ES-UO-Topic-character)

Comprueba la bandera de parálisis del personaje conocida por el cliente.


<a id="api-uo-getgraphic"></a>
### [UO.GetGraphic](ES-UO-Topic-items#uo-getgraphic)

[Objetos](ES-UO-Topic-items)

Lee el graphic de un elemento o el body de un carácter y lo devuelve en texto hexadecimal.


<a id="api-uo-getinfo"></a>
### [UO.GetInfo](ES-UO-Topic-diagnostics-introspection#uo-getinfo)

[Diagnóstico e introspección](ES-UO-Topic-diagnostics-introspection)

Devuelve el nombre del personaje solo para el selector de caracteres exacto.


<a id="api-uo-getint"></a>
### [UO.GetInt](ES-UO-Topic-character-Part-2#uo-getint)

[Personaje](ES-UO-Topic-character)

Lee la inteligencia actual (Intelligence, INT) del personaje.


<a id="api-uo-getlocked"></a>
### [UO.GetLocked](ES-UO-Topic-items#uo-getlocked)

[Objetos](ES-UO-Topic-items)

Comprueba si hay parálisis mobile.


<a id="api-uo-getmapcell"></a>
### [UO.GetMapCell](ES-UO-Topic-world-geometry#uo-getmapcell)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Lee graphic, altura y banderas de tierra en un cuadrado del mapa.


<a id="api-uo-getmobile"></a>
### [UO.GetMobile](ES-UO-Topic-mobiles#uo-getmobile)

[Personajes y criaturas](ES-UO-Topic-mobiles)

Recopila un registro compacto de propiedades una por una ID.


<a id="api-uo-getmobiles"></a>
### [UO.GetMobiles](ES-UO-Topic-mobiles#uo-getmobiles)

[Personajes y criaturas](ES-UO-Topic-mobiles)

Obtiene una matriz ID de caracteres cargados coincidentes/NPC. Es necesario cuando el script necesita verificar varios objetivos, seleccionar el suyo propio, calcular el entorno o agregar su propia condición antes de una acción.


<a id="api-uo-getname"></a>
### [UO.GetName](ES-UO-Topic-items#uo-getname)

[Objetos](ES-UO-Topic-items)

Lee el nombre de un elemento o personaje conocido por el cliente.


<a id="api-uo-getparalisa"></a>
### [UO.GetParalisa](ES-UO-Topic-character-Part-2#uo-getparalisa)

[Personaje](ES-UO-Topic-character)

Comprueba la bandera de parálisis del personaje conocida por el cliente.


<a id="api-uo-getparalysed"></a>
### [UO.GetParalysed](ES-UO-Topic-character-Part-2#uo-getparalysed)

[Personaje](ES-UO-Topic-character)

Comprueba la bandera de parálisis del personaje conocida por el cliente.


<a id="api-uo-getparalyzed"></a>
### [UO.GetParalyzed](ES-UO-Topic-character-Part-2#uo-getparalyzed)

[Personaje](ES-UO-Topic-character)

Comprueba la bandera de parálisis del personaje conocida por el cliente.


<a id="api-uo-getparent"></a>
### [UO.GetParent](ES-UO-Topic-containers#uo-getparent)

[Contenedores](ES-UO-Topic-containers)

Lee el padre inmediato del elemento.


<a id="api-uo-getprice"></a>
### [UO.GetPrice](ES-UO-Topic-shops-vendors#uo-getprice)

[Tiendas y vendedores](ES-UO-Topic-shops-vendors)

Lee el Artículo.Precio conocido por el cliente para el artículo serial.


<a id="api-uo-getquantity"></a>
### [UO.GetQuantity](ES-UO-Topic-items#uo-getquantity)

[Objetos](ES-UO-Topic-items)

Lee el número de unidades en una pila de artículos.


<a id="api-uo-getquestarrow"></a>
### [UO.GetQuestArrow](ES-UO-Topic-quests-virtues#uo-getquestarrow)

[Misiones y virtudes](ES-UO-Topic-quests-virtues)

Lee la posición de la flecha de la tarea servidor. Permite que el script sepa hacia dónde apunta la flecha recibida del servidor; no lee el comando Track.


<a id="api-uo-getresist"></a>
### [UO.GetResist](ES-UO-Topic-character-Part-2#uo-getresist)

[Personaje](ES-UO-Topic-character)

Lee una de las resistencias de tu personaje usando un selector numérico o de cadena.


<a id="api-uo-getrun"></a>
### [UO.GetRun](ES-UO-Topic-movement#uo-getrun)

[Movimiento](ES-UO-Topic-movement)

Comprueba la bandera de ejecución en la última dirección conocida mobile.


<a id="api-uo-getstatlockstate"></a>
### [UO.GetStatLockState](ES-UO-Topic-character-Part-3#uo-getstatlockstate)

[Personaje](ES-UO-Topic-character)

Lee el modo de cambio de característica local.


<a id="api-uo-getstr"></a>
### [UO.GetStr](ES-UO-Topic-character-Part-3#uo-getstr)

[Personaje](ES-UO-Topic-character)

Lee la potencia actual (Strength, Str) del personaje.


<a id="api-uo-getsurfacez"></a>
### [UO.GetSurfaceZ](ES-UO-Topic-world-geometry#uo-getsurfacez)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Lee la altura promedio de la superficie del suelo en una celda.


<a id="api-uo-gettitle"></a>
### [UO.GetTitle](ES-UO-Topic-character-Part-3#uo-gettitle)

[Personaje](ES-UO-Topic-character)

Lee el título del personaje conocido por el cliente: por ejemplo, profesión o firma después del nombre.


<a id="api-uo-gettooltip"></a>
### [UO.GetTooltip](ES-UO-Topic-items#uo-gettooltip)

[Objetos](ES-UO-Topic-items)

Lee el texto de propiedades del objeto terminado de OPL. GetTooltip y GetCliloc son sinónimos.


<a id="api-uo-gettooltiprec"></a>
### [UO.GetTooltipRec](ES-UO-Topic-items#uo-gettooltiprec)

[Objetos](ES-UO-Topic-items)

Lee propiedades estructuradas: cliloc ID y parámetros de cada entrada OPL.


<a id="api-uo-getusercodepage"></a>
### [UO.GetUserCodepage](ES-UO-Topic-localization#uo-getusercodepage)

[Localización](ES-UO-Topic-localization)

Devuelve Codificación.Predeterminada.CodePage sin leer la configuración del perfil.


<a id="api-uo-getword"></a>
### [UO.GetWord](ES-UO-Topic-files-json-data#uo-getword)

[Archivos / JSON / Datos](ES-UO-Topic-files-json-data)

Obtiene una sola palabra o campo del texto. Útil para analizar coordenadas, una lista de prioridades o configuraciones de script guardadas.


<a id="api-uo-ground"></a>
### [UO.Ground](ES-UO-Topic-containers#uo-ground)

[Contenedores](ES-UO-Topic-containers)

Devuelve un designador de terreno especial para el parámetro de búsqueda del contenedor o el destino de transferencia.


<a id="api-uo-help"></a>
### [UO.Help](ES-UO-Topic-diagnostics-introspection#uo-help)

[Diagnóstico e introspección](ES-UO-Topic-diagnostics-introspection)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-helprequest"></a>
### [UO.HelpRequest](ES-UO-Topic-client-ui#uo-helprequest)

[Client UI](ES-UO-Topic-client-ui)

Solicita el menú de ayuda del servidor.


<a id="api-uo-hex2int"></a>
### [UO.Hex2Int](ES-UO-Topic-conversion-compatibility#uo-hex2int)

[Conversión y compatibilidad](ES-UO-Topic-conversion-compatibility)

Convierte un valor numérico o texto numérico en un int.


<a id="api-uo-http-body"></a>
### [UO.HTTP_Body](ES-UO-Topic-http#uo-http_body)

[HTTP](ES-UO-Topic-http)

Lee el texto de la última respuesta HTTP de este script. Por ejemplo, después de HTTP_Get puedes analizar JSON con la configuración o comparar la respuesta de tu servicio con la cadena esperada. La lectura en sí no va a la red.


<a id="api-uo-http-get"></a>
### [UO.HTTP_Get](ES-UO-Topic-http#uo-http_get)

[HTTP](ES-UO-Topic-http)

Carga datos en HTTP/HTTPS. Adecuado para leer configuraciones de su servicio o recibir un archivo; no gestiona la conexión del juego ni ejecuta el código descargado.


<a id="api-uo-http-header"></a>
### [UO.HTTP_Header](ES-UO-Topic-http#uo-http_header)

[HTTP](ES-UO-Topic-http)

Lee los encabezados de la última respuesta HTTP de este script: por ejemplo, Content-Type, para conocer el formato de datos declarado. Este no es el cuerpo de la respuesta, los encabezados de la solicitud ni el código numérico HTTP.


<a id="api-uo-http-post"></a>
### [UO.HTTP_Post](ES-UO-Topic-http#uo-http_post)

[HTTP](ES-UO-Topic-http)

Envía un texto a su servicio HTTP utilizando el método POST y devuelve el texto de respuesta. Por ejemplo, un script puede informar una parada de ruta. Este no es un comando de Telegram/Discord ya preparado: su protocolo, autorización y formato de solicitud requieren soporte por separado.


<a id="api-uo-info"></a>
### [UO.Info](ES-UO-Topic-diagnostics-introspection#uo-info)

[Diagnóstico e introspección](ES-UO-Topic-diagnostics-introspection)

Sin un argumento, habilita la orientación local para seleccionar un elemento o personaje cargado. Después de la selección, se abre la ventana C# Información del objeto y muestra la información en el registro. El formulario Info(serial) muestra inmediatamente texto sobre el objeto especificado en el registro y no abre el inspector. Si la selección interactiva no está disponible, el formulario sin argumento usa lasttarget. Para mosaicos terrestres y estáticos utilice InfoTile.

<a id="api-uo-infocolor"></a>
### [UO.InfoColor](ES-UO-Topic-diagnostics-introspection#uo-infocolor)

[Diagnóstico e introspección](ES-UO-Topic-diagnostics-introspection)

Registra el color del objeto en hexadecimal 0xHHHH. Sin argumento, se utiliza lasttarget; no hay valor de retorno.

<a id="api-uo-inj2euo"></a>
### [UO.Inj2EUO](ES-UO-Topic-conversion-compatibility#uo-inj2euo)

[Conversión y compatibilidad](ES-UO-Topic-conversion-compatibility)

Codifica el número de bits 32 serial con las letras A..Z para EasyUO.


<a id="api-uo-inparty"></a>
### [UO.InParty](ES-UO-Topic-party#uo-inparty)

[Grupo](ES-UO-Topic-party)

Comprueba la presencia de un grupo actual según el estado de Parte del cliente.


<a id="api-uo-int"></a>
### [UO.Int](ES-UO-Topic-character-Part-3#uo-int)

[Personaje](ES-UO-Topic-character)

Lee la inteligencia actual (Intelligence, INT) del personaje.


<a id="api-uo-int2hex"></a>
### [UO.Int2Hex](ES-UO-Topic-conversion-compatibility#uo-int2hex)

[Conversión y compatibilidad](ES-UO-Topic-conversion-compatibility)

Formatea un int como una cadena serial hexadecimal.


<a id="api-uo-invitetoparty"></a>
### [UO.InviteToParty](ES-UO-Topic-party#uo-invitetoparty)

[Grupo](ES-UO-Topic-party)

Solicita una invitación para que un personaje se una al grupo.


<a id="api-uo-isfemale"></a>
### [UO.IsFemale](ES-UO-Topic-character-Part-3#uo-isfemale)

[Personaje](ES-UO-Topic-character)

Comprueba el atributo de género femenino mobile.


<a id="api-uo-isflying"></a>
### [UO.IsFlying](ES-UO-Topic-character-Part-3#uo-isflying)

[Personaje](ES-UO-Topic-character)

Comprueba si el personaje está volando actualmente. Esto suele ser necesario para Gargoyle: por ejemplo, antes de iniciar una ruta o antes de solicitar habilitar un vuelo. Responde a la pregunta “¿mi personaje está volando ahora?” sin argumento. El comando sólo lee el estado: no permite volar, aterrizar ni mover al personaje.


<a id="api-uo-isfrozen"></a>
### [UO.IsFrozen](ES-UO-Topic-character-Part-3#uo-isfrozen)

[Personaje](ES-UO-Topic-character)

Comprueba la bandera de parálisis del personaje conocida por el cliente.


<a id="api-uo-ishouse"></a>
### [UO.IsHouse](ES-UO-Topic-multis-houses#uo-ishouse)

[Multis y Casas](ES-UO-Topic-multis-houses)

Comprueba la bandera múltiple para detectar un objeto cargado: una casa, un barco u otra estructura de múltiples mosaicos.


<a id="api-uo-ismovable"></a>
### [UO.IsMovable](ES-UO-Topic-items#uo-ismovable)

[Objetos](ES-UO-Topic-items)

Comprueba las señales locales de portabilidad de un artículo conocido utilizando las reglas de selección clásicas UO.


<a id="api-uo-isparalysed"></a>
### [UO.IsParalysed](ES-UO-Topic-character-Part-3#uo-isparalysed)

[Personaje](ES-UO-Topic-character)

Comprueba la bandera de parálisis del personaje conocida por el cliente.


<a id="api-uo-isparalyzed"></a>
### [UO.IsParalyzed](ES-UO-Topic-character-Part-3#uo-isparalyzed)

[Personaje](ES-UO-Topic-character)

Comprueba la bandera de parálisis del personaje conocida por el cliente.


<a id="api-uo-isrunning"></a>
### [UO.IsRunning](ES-UO-Topic-movement#uo-isrunning)

[Movimiento](ES-UO-Topic-movement)

Comprueba la bandera de ejecución en la última dirección conocida mobile.


<a id="api-uo-isyellowhits"></a>
### [UO.IsYellowHits](ES-UO-Topic-character-Part-3#uo-isyellowhits)

[Personaje](ES-UO-Topic-character)

Comprueba la bandera amarilla de la barra de salud mobile.


<a id="api-uo-keypress"></a>
### [UO.KeyPress](ES-UO-Topic-mouse-keyboard#uo-keypress)

[Ratón y teclado](ES-UO-Topic-mouse-keyboard)

Sintetiza una o más pulsaciones de teclas virtuales.


<a id="api-uo-launch"></a>
### [UO.Launch](ES-UO-Topic-scripts-runtime#uo-launch)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-light"></a>
### [UO.Light](ES-UO-Topic-sound-visual-environment#uo-light)

[Sound & Visual Environment](ES-UO-Topic-sound-visual-environment)

Establece localmente la iluminación general del cliente.


<a id="api-uo-lineid"></a>
### [UO.LineID](ES-UO-Topic-journal#uo-lineid)

[Journal](ES-UO-Topic-journal)

Devuelve el número serial del autor de la entrada de diario seleccionada.


<a id="api-uo-lineindex"></a>
### [UO.LineIndex](ES-UO-Topic-journal#uo-lineindex)

[Journal](ES-UO-Topic-journal)

Devuelve el índice actual de la entrada seleccionada, si todavía está almacenado en el registro.


<a id="api-uo-linename"></a>
### [UO.LineName](ES-UO-Topic-journal#uo-linename)

[Journal](ES-UO-Topic-journal)

Devuelve el nombre del autor de la entrada del diario seleccionada.


<a id="api-uo-losoptions"></a>
### [UO.LOSOptions](ES-UO-Topic-world-geometry-Part-2#uo-losoptions)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Lee o guarda la máscara de parámetro local LOS tiempo de ejecución.


<a id="api-uo-mfgi"></a>
### [UO.MFGI](ES-UO-Topic-search-Part-2#uo-mfgi)

[Buscar](ES-UO-Topic-search)

Imprime la lista actual de resultados de búsqueda.


<a id="api-uo-mobilecanberenamed"></a>
### [UO.MobileCanBeRenamed](ES-UO-Topic-mobiles#uo-mobilecanberenamed)

[Personajes y criaturas](ES-UO-Topic-mobiles)

Comprueba el signo conocido del cliente sobre la capacidad de cambiar el nombre de mobile.


<a id="api-uo-morph"></a>
### [UO.Morph](ES-UO-Topic-client-ui#uo-morph)

[Client UI](ES-UO-Topic-client-ui)

Cambia localmente el graphic del personaje actual.


<a id="api-uo-msg"></a>
### [UO.Msg](ES-UO-Topic-speech-chat#uo-msg)

[Voz y chat](ES-UO-Topic-speech-chat)

Muestra un mensaje local sobre el progreso del script o la condición de detención. Lo ves tú, no otros jugadores.


<a id="api-uo-opendoor"></a>
### [UO.OpenDoor](ES-UO-Topic-movement-Part-2#uo-opendoor)

[Movimiento](ES-UO-Topic-movement)

Solicita que se abra la puerta para el personaje.


<a id="api-uo-paralyzed"></a>
### [UO.Paralyzed](ES-UO-Topic-character-Part-4#uo-paralyzed)

[Personaje](ES-UO-Topic-character)

Comprueba la bandera de parálisis del personaje conocida por el cliente.


<a id="api-uo-partyacceptinvite"></a>
### [UO.PartyAcceptInvite](ES-UO-Topic-party#uo-partyacceptinvite)

[Grupo](ES-UO-Topic-party)

Acepta la invitación guardada al grupo.


<a id="api-uo-partycanlootme"></a>
### [UO.PartyCanLootMe](ES-UO-Topic-party#uo-partycanlootme)

[Grupo](ES-UO-Topic-party)

Cambia si los miembros del grupo pueden quitar objetos de un cadáver.


<a id="api-uo-partydeclineinvite"></a>
### [UO.PartyDeclineInvite](ES-UO-Topic-party#uo-partydeclineinvite)

[Grupo](ES-UO-Topic-party)

Rechaza una invitación de grupo guardada.


<a id="api-uo-partyleave"></a>
### [UO.PartyLeave](ES-UO-Topic-party#uo-partyleave)

[Grupo](ES-UO-Topic-party)

Solicita al personaje actual que abandone el grupo.


<a id="api-uo-picking"></a>
### [UO.Picking](ES-UO-Topic-items-Part-2#uo-picking)

[Objetos](ES-UO-Topic-items)

Comprueba si el cursor del cliente está ocupado por un elemento recogido.


<a id="api-uo-playwav"></a>
### [UO.PlayWav](ES-UO-Topic-sound-visual-environment#uo-playwav)

[Sound & Visual Environment](ES-UO-Topic-sound-visual-environment)

Reproduce un archivo de audio local.


<a id="api-uo-predictedx"></a>
### [UO.PredictedX](ES-UO-Topic-movement-Part-2#uo-predictedx)

[Movimiento](ES-UO-Topic-movement)

Lee la coordenada X prevista después de los pasos ya en cola del personaje.


<a id="api-uo-predictedy"></a>
### [UO.PredictedY](ES-UO-Topic-movement-Part-2#uo-predictedy)

[Movimiento](ES-UO-Topic-movement)

Lee la coordenada Y prevista después de los pasos ya en cola del personaje.


<a id="api-uo-predictedz"></a>
### [UO.PredictedZ](ES-UO-Topic-movement-Part-2#uo-predictedz)

[Movimiento](ES-UO-Topic-movement)

Lee la altura Z prevista después de los pasos ya en cola del personaje.


<a id="api-uo-press"></a>
### [UO.Press](ES-UO-Topic-mouse-keyboard#uo-press)

[Ratón y teclado](ES-UO-Topic-mouse-keyboard)

Sintetiza una o más pulsaciones de teclas virtuales.


<a id="api-uo-proxyip"></a>
### [UO.ProxyIP](ES-UO-Topic-proxy#uo-proxyip)

[Proxy](ES-UO-Topic-proxy)

Lee la dirección proxy del perfil actual para verificar la ruta seleccionada antes de conectarse.


<a id="api-uo-proxyport"></a>
### [UO.ProxyPort](ES-UO-Topic-proxy#uo-proxyport)

[Proxy](ES-UO-Topic-proxy)

Lee el puerto proxy del perfil actual para comprobar el par dirección/puerto.


<a id="api-uo-questrequest"></a>
### [UO.QuestRequest](ES-UO-Topic-quests-virtues#uo-questrequest)

[Misiones y virtudes](ES-UO-Topic-quests-virtues)

Solicita el menú de tareas del servidor.


<a id="api-uo-random"></a>
### [UO.Random](ES-UO-Topic-files-json-data#uo-random)

[Archivos / JSON / Datos](ES-UO-Topic-files-json-data)

Devuelve un número entero aleatorio. El nuevo formulario UO.Random(min, max) selecciona el número DESDE el mínimo HASTA el máximo inclusive. Se conserva la forma anterior UO.Random(max): selecciona desde 0 hasta max−1. El resultado puede almacenarse en una variable y usarse como retraso, coordenada, índice o condición.


<a id="api-uo-rename"></a>
### [UO.Rename](ES-UO-Topic-mobiles#uo-rename)

[Personajes y criaturas](ES-UO-Topic-mobiles)

Solicita un cambio de nombre de personaje/mascota.


<a id="api-uo-renamemobile"></a>
### [UO.RenameMobile](ES-UO-Topic-mobiles#uo-renamemobile)

[Personajes y criaturas](ES-UO-Topic-mobiles)

Solicita un cambio de nombre de personaje/mascota.


<a id="api-uo-requeststats"></a>
### [UO.RequestStats](ES-UO-Topic-character-Part-4#uo-requeststats)

[Personaje](ES-UO-Topic-character)

Solicita el estado del personaje vía serial.


<a id="api-uo-resend"></a>
### [UO.Resend](ES-UO-Topic-client-connection#uo-resend)

[Cliente y conexión](ES-UO-Topic-client-connection)

Envía una solicitud para resincronizar el mundo.


<a id="api-uo-salute"></a>
### [UO.Salute](ES-UO-Topic-speech-chat#uo-salute)

[Voz y chat](ES-UO-Topic-speech-chat)

Solicita una animación de saludo.


<a id="api-uo-scanint"></a>
### [UO.ScanInt](ES-UO-Topic-conversion-compatibility#uo-scanint)

[Conversión y compatibilidad](ES-UO-Topic-conversion-compatibility)

Encuentra el primer número double/hexadecimal con signo en la cadena, comenzando en la posición.


<a id="api-uo-set"></a>
### [UO.Set](ES-UO-Topic-profiles-configuration#uo-set)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Cambia una de las tres configuraciones heredadas.


<a id="api-uo-setarextparams"></a>
### [UO.SetARExtParams](ES-UO-Topic-character-Part-4#uo-setarextparams)

[Personaje](ES-UO-Topic-character)

Especifica un servidor de la lista de fragmentos y un carácter para el inicio de sesión posterior. Útil cuando un determinado personaje de la misma cuenta necesita volver a conectar el script.


<a id="api-uo-setarm"></a>
### [UO.SetArm](ES-UO-Topic-character-Part-4#uo-setarm)

[Personaje](ES-UO-Topic-character)

Recuerda el arma y el escudo actuales en un conjunto con nombre.


<a id="api-uo-setautobuydelay"></a>
### [UO.SetAutoBuyDelay](ES-UO-Topic-shops-vendors#uo-setautobuydelay)

[Tiendas y vendedores](ES-UO-Topic-shops-vendors)

Establece el retraso de compra automático y guarda el perfil actual.


<a id="api-uo-setautoselldelay"></a>
### [UO.SetAutoSellDelay](ES-UO-Topic-shops-vendors#uo-setautoselldelay)

[Tiendas y vendedores](ES-UO-Topic-shops-vendors)

Establece el retraso de la venta automática y guarda el perfil actual.


<a id="api-uo-setbadlocation"></a>
### [UO.SetBadLocation](ES-UO-Topic-search-Part-2#uo-setbadlocation)

[Buscar](ES-UO-Topic-search)

Agrega X/Y a la lista de celdas prohibidas para las siguientes rutas MoveXY, MoveXYZ y solicita GetPathArray/GetPathArray3D.


<a id="api-uo-setcatchbag"></a>
### [UO.SetCatchBag](ES-UO-Topic-containers#uo-setcatchbag)

[Contenedores](ES-UO-Topic-containers)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-setdefault"></a>
### [UO.SetDefault](ES-UO-Topic-profiles-configuration#uo-setdefault)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Guarda el alias serial nombrado en el estado de tiempo de ejecución.


<a id="api-uo-seteasyuo"></a>
### [UO.SetEasyUO](ES-UO-Topic-profiles-configuration#uo-seteasyuo)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Escribe un valor de cadena en el registro de Windows EasyUO.


<a id="api-uo-setevent"></a>
### [UO.SetEvent](ES-UO-Topic-scripts-runtime#uo-setevent)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Activa o desactiva el seguimiento de los cambios en el estado del personaje y te permite seleccionar una reacción única o repetida. Por ejemplo, puedes cancelar el objetivo restante una vez después de la muerte o recibir advertencias sobre baja resistencia. El controlador se especifica por separado de la condición; el script principal debería continuar ejecutándose UO.Wait.


<a id="api-uo-seteventproc"></a>
### [UO.SetEventProc](ES-UO-Topic-scripts-runtime#uo-seteventproc)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Designa un procedimiento que el cliente ejecutará cuando cambie un estado observado: por ejemplo, cuando se pierde salud, cambia maná o aparece un nuevo mobile. Le permite separar la reacción del ciclo principal. El registro en sí no ejecuta nada: el script principal debe permanecer activo; C#: puntos de control, WaitAsync y UO.Wait manejan eventos.


<a id="api-uo-setrec"></a>
### [UO.SetRec](ES-UO-Topic-record-playback#uo-setrec)

[Grabar / Reproducir](ES-UO-Topic-record-playback)

Prepara la grabación del siguiente comando heredado UO.


<a id="api-uo-setseason"></a>
### [UO.SetSeason](ES-UO-Topic-sound-visual-environment#uo-setseason)

[Sound & Visual Environment](ES-UO-Topic-sound-visual-environment)

Cambia localmente la temporada mostrada.


<a id="api-uo-setshowz"></a>
### [UO.SetShowZ](ES-UO-Topic-client-ui#uo-setshowz)

[Client UI](ES-UO-Topic-client-ui)

Cambia el indicador local showZ tiempo de ejecución.


<a id="api-uo-setsilentmode"></a>
### [UO.SetSilentMode](ES-UO-Topic-client-ui#uo-setsilentmode)

[Client UI](ES-UO-Topic-client-ui)

Cambia el indicador local SilentMode tiempo de ejecución.


<a id="api-uo-setstatlockstate"></a>
### [UO.SetStatLockState](ES-UO-Topic-character-Part-4#uo-setstatlockstate)

[Personaje](ES-UO-Topic-character)

Solicita un cambio al modo característico.


<a id="api-uo-setstatstate"></a>
### [UO.SetStatState](ES-UO-Topic-character-Part-4#uo-setstatstate)

[Personaje](ES-UO-Topic-character)

Solicita un cambio al modo característico.


<a id="api-uo-shardname"></a>
### [UO.ShardName](ES-UO-Topic-client-connection#uo-shardname)

[Cliente y conexión](ES-UO-Topic-client-connection)

Lee el nombre del fragmento.


<a id="api-uo-shutdownwindows"></a>
### [UO.ShutdownWindows](ES-UO-Topic-conversion-compatibility#uo-shutdownwindows)

[Conversión y compatibilidad](ES-UO-Topic-conversion-compatibility)

Siempre rechaza un intento de apagar Windows desde un script.


<a id="api-uo-snap"></a>
### [UO.Snap](ES-UO-Topic-client-ui#uo-snap)

[Client UI](ES-UO-Topic-client-ui)

Guarda una instantánea de la ventana gráfica del cliente.


<a id="api-uo-snoop"></a>
### [UO.Snoop](ES-UO-Topic-skills#uo-snoop)

[Habilidades](ES-UO-Topic-skills)

Utiliza un contenedor/objeto y normalmente solicita que se abra.


<a id="api-uo-sound"></a>
### [UO.Sound](ES-UO-Topic-sound-visual-environment#uo-sound)

[Sound & Visual Environment](ES-UO-Topic-sound-visual-environment)

Reproduce sonido en ID desde los recursos del cliente.


<a id="api-uo-stealthcnt"></a>
### [UO.StealthCnt](ES-UO-Topic-skills#uo-stealthcnt)

[Habilidades](ES-UO-Topic-skills)

Lee el contador de compensación de sigilo local del personaje.


<a id="api-uo-stealthinfo"></a>
### [UO.ClientInfo](ES-UO-Topic-diagnostics-introspection#uo-clientinfo)

[Diagnóstico e introspección](ES-UO-Topic-diagnostics-introspection)

Lee información breve sobre el cliente en ejecución.


<a id="api-uo-Convert.ToString"></a>
### UO.Str

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksanim"></a>
### [UO.TicksAnim](ES-UO-Topic-sound-visual-environment#uo-ticksanim)

[Sound & Visual Environment](ES-UO-Topic-sound-visual-environment)

Lee la marca guardada TicksAnim.


<a id="api-uo-ticksuse"></a>
### [UO.TicksUse](ES-UO-Topic-items-Part-2#uo-ticksuse)

[Objetos](ES-UO-Topic-items)

Lee la marca guardada TicksUse.


<a id="api-uo-togglefly"></a>
### [UO.ToggleFly](ES-UO-Topic-character-Part-4#uo-togglefly)

[Personaje](ES-UO-Topic-character)

Solicita cambiar el vuelo de tu propia Gárgola: de tierra a vuelo, de vuelo a tierra. Esta es una acción y UO.Flying() solo verifica el estado. El comando será útil ante una ruta que requiera un determinado modo.


<a id="api-uo-unsetarm"></a>
### [UO.UnsetArm](ES-UO-Topic-character-Part-5#uo-unsetarm)

[Personaje](ES-UO-Topic-character)

Elimina una entrada para un conjunto de armas con nombre sin desarmar al personaje.


<a id="api-uo-unsetcatchbag"></a>
### [UO.UnsetCatchBag](ES-UO-Topic-containers#uo-unsetcatchbag)

[Contenedores](ES-UO-Topic-containers)

Limpia el contenedor receptor para Grab.


<a id="api-uo-usefromground"></a>
### [UO.UseFromGround](ES-UO-Topic-items-Part-2#uo-usefromground)

[Objetos](ES-UO-Topic-items)

Busca un objeto del graphic dado en el suelo/en el mundo e inmediatamente llama a su aplicación. Normalmente se utiliza para objetos cercanos, como abrir una mochila. Una característica importante de este tiempo de ejecución: la búsqueda se basa en FindType y también puede encontrar mobile con el mismo body; Esta no es estrictamente una selección de solo artículos. Para elementos con un radio explícito y una selección más cercana, use UseType(..., ground, ...).


<a id="api-uo-useotherpaperdollscroll"></a>
### [UO.UseOtherPaperdollScroll](ES-UO-Topic-character-Part-5#uo-useotherpaperdollscroll)

[Personaje](ES-UO-Topic-character)

Utiliza el serial especificado a través del puente.UseObject, generalmente abriendo el muñeco de papel del personaje.


<a id="api-uo-useproxy"></a>
### [UO.UseProxy](ES-UO-Topic-proxy#uo-useproxy)

[Proxy](ES-UO-Topic-proxy)

Comprueba si esta sesión está configurada para conectarse a través de un proxy.


<a id="api-uo-userec"></a>
### [UO.UseRec](ES-UO-Topic-record-playback#uo-userec)

[Grabar / Reproducir](ES-UO-Topic-record-playback)

Repite el comando heredado guardado UO.


<a id="api-uo-useselfpaperdollscroll"></a>
### [UO.UseSelfPaperdollScroll](ES-UO-Topic-character-Part-5#uo-useselfpaperdollscroll)

[Personaje](ES-UO-Topic-character)

Utiliza el personaje actual, normalmente abriendo un muñeco de papel.


<a id="api-uo-usevirtue"></a>
### [UO.UseVirtue](ES-UO-Topic-quests-virtues#uo-usevirtue)

[Misiones y virtudes](ES-UO-Topic-quests-virtues)

Pide la aplicación de la virtud.


<a id="api-uo-version"></a>
### [UO.Version](ES-UO-Topic-diagnostics-introspection#uo-version)

[Diagnóstico e introspección](ES-UO-Topic-diagnostics-introspection)

Imprime el nombre y la versión de ejecución del producto.
<!-- EXECUTION-OWNERSHIP -->

## Estado de ejecución y ajustes del juego

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

La casilla gráfica C# IDE controla el editor, no la ejecución del motor. El permiso explícito del módulo de sesión en Manager es un control separado.

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings)
