[Українська](Runtime-API-38-Character-Stats) · [Русский](RU-Runtime-API-38-Character-Stats) · [English](EN-Runtime-API-38-Character-Stats) · [Deutsch](DE-Runtime-API-38-Character-Stats) · [Français](FR-Runtime-API-38-Character-Stats) · [Italiano](IT-Runtime-API-38-Character-Stats) · [Español](ES-Runtime-API-38-Character-Stats) · [繁體中文](ZH-TW-Runtime-API-38-Character-Stats) · [日本語](JA-Runtime-API-38-Character-Stats) · [한국어](KO-Runtime-API-38-Character-Stats)

# Tiempo de ejecución API - Estadísticas de personajes

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-armor"></a>
### [UO.Armor](ES-UO-Topic-character#uo-armor)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-charprint"></a>
### [UO.CharPrint](ES-UO-Topic-client-ui#uo-charprint)

[Client UI](ES-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientmarkchar"></a>
### [UO.ClientMarkChar](ES-UO-Topic-client-ui#uo-clientmarkchar)

[Client UI](ES-UO-Topic-client-ui)

Actualiza el objetivo guardado del cliente: actionIndex=1 - LastTarget, 2 - LastAttack, 3 - ambos. Otros valores informan un error. La actualización de la etiqueta en sí no ataca ni responde al servidor de destino.

<a id="api-uo-dex"></a>
### [UO.Dex](ES-UO-Topic-character#uo-dex)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-dexterity"></a>
### [UO.Dexterity](ES-UO-Topic-character#uo-dexterity)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarmor"></a>
### [UO.GetArmor](ES-UO-Topic-character#uo-getarmor)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarstatus"></a>
### [UO.GetARStatus](ES-UO-Topic-character#uo-getarstatus)

[Personaje](ES-UO-Topic-character)

Devuelve el estado de reconexión automática para el carácter actual: true - habilitado, false - deshabilitado.

<a id="api-uo-getcharslistforshard"></a>
### [UO.GetCharsListForShard](ES-UO-Topic-client-connection#uo-getcharslistforshard)

[Cliente y conexión](ES-UO-Topic-client-connection)

Returns the **actual character names received from the server's character-selection packet** for the current account/shard. ClassicUO caches that list in memory so the API can still return it after entering the world. If no cached list exists, the active `LoginScene.Characters` list is used; while already in game, the current player's name is the final fallback.

<a id="api-uo-getdexterity"></a>
### [UO.GetDexterity](ES-UO-Topic-character#uo-getdexterity)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-gethp"></a>
### [UO.GetHP](ES-UO-Topic-character-Part-2#uo-gethp)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getintelligence"></a>
### [UO.GetIntelligence](ES-UO-Topic-character-Part-2#uo-getintelligence)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getlife"></a>
### [UO.GetLife](ES-UO-Topic-character-Part-2#uo-getlife)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-getluck"></a>
### [UO.GetLuck](ES-UO-Topic-character-Part-2#uo-getluck)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-getmana"></a>
### [UO.GetMana](ES-UO-Topic-character-Part-2#uo-getmana)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxhp"></a>
### [UO.GetMaxHP](ES-UO-Topic-character-Part-2#uo-getmaxhp)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxlife"></a>
### [UO.GetMaxLife](ES-UO-Topic-character-Part-2#uo-getmaxlife)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-getmaxmana"></a>
### [UO.GetMaxMana](ES-UO-Topic-character-Part-2#uo-getmaxmana)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstam"></a>
### [UO.GetMaxStam](ES-UO-Topic-character-Part-2#uo-getmaxstam)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstamina"></a>
### [UO.GetMaxStamina](ES-UO-Topic-character-Part-2#uo-getmaxstamina)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxweight"></a>
### [UO.GetMaxWeight](ES-UO-Topic-character-Part-2#uo-getmaxweight)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getpausescriptondisconnectstatus"></a>
### [UO.GetPauseScriptOnDisconnectStatus](ES-UO-Topic-scripts-runtime#uo-getpausescriptondisconnectstatus)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getstam"></a>
### [UO.GetStam](ES-UO-Topic-character-Part-3#uo-getstam)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstamina"></a>
### [UO.GetStamina](ES-UO-Topic-character-Part-3#uo-getstamina)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstatus"></a>
### [UO.GetStatus](ES-UO-Topic-character-Part-3#uo-getstatus)

[Personaje](ES-UO-Topic-character)

p>Envía una solicitud sobre el estado de la criatura.

<a id="api-uo-getstrength"></a>
### [UO.GetStrength](ES-UO-Topic-character-Part-3#uo-getstrength)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getweight"></a>
### [UO.GetWeight](ES-UO-Topic-character-Part-3#uo-getweight)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-hp"></a>
### [UO.HP](ES-UO-Topic-character-Part-3#uo-hp)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-intelligence"></a>
### [UO.Intelligence](ES-UO-Topic-character-Part-3#uo-intelligence)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-isnpc"></a>
### [UO.IsNpc](ES-UO-Topic-mobiles#uo-isnpc)

[Personajes y criaturas](ES-UO-Topic-mobiles)

Devuelve true si el objeto especificado es un móvil (NPC o personaje del jugador), false en caso contrario.

<a id="api-uo-laststatusx"></a>
### [UO.LastStatusX](ES-UO-Topic-character-Part-3#uo-laststatusx)

[Personaje](ES-UO-Topic-character)

Devuelve la coordenada X del juego del objeto almacenado como LastStatus. Esta no es la coordenada de la ventana de estado en la pantalla.

<a id="api-uo-laststatusy"></a>
### [UO.LastStatusY](ES-UO-Topic-character-Part-3#uo-laststatusy)

[Personaje](ES-UO-Topic-character)

Devuelve la coordenada Y del juego del objeto LastStatus; no la posición de la ventana de estado.

<a id="api-uo-life"></a>
### [UO.Life](ES-UO-Topic-character-Part-3#uo-life)

[Personaje](ES-UO-Topic-character)

En realidad, esto es una llamada a GetHP con el parámetro Self.

<a id="api-uo-luck"></a>
### [UO.Luck](ES-UO-Topic-character-Part-3#uo-luck)

[Personaje](ES-UO-Topic-character)

Devuelve el valor de Suerte actual del personaje (Luck) (de la información de estado extendida).

<a id="api-uo-mana"></a>
### [UO.Mana](ES-UO-Topic-character-Part-3#uo-mana)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxhp"></a>
### [UO.MaxHP](ES-UO-Topic-character-Part-3#uo-maxhp)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxlife"></a>
### [UO.MaxLife](ES-UO-Topic-character-Part-3#uo-maxlife)

[Personaje](ES-UO-Topic-character)

móviles, utilice GetMaxHP.

<a id="api-uo-maxmana"></a>
### [UO.MaxMana](ES-UO-Topic-character-Part-3#uo-maxmana)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstam"></a>
### [UO.MaxStam](ES-UO-Topic-character-Part-3#uo-maxstam)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstamina"></a>
### [UO.MaxStamina](ES-UO-Topic-character-Part-4#uo-maxstamina)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxweight"></a>
### [UO.MaxWeight](ES-UO-Topic-character-Part-4#uo-maxweight)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setarstatus"></a>
### [UO.SetARStatus](ES-UO-Topic-character-Part-4#uo-setarstatus)

[Personaje](ES-UO-Topic-character)

Activa o desactiva la reconexión automática para el personaje actual.

<a id="api-uo-setpausescriptondisconnectstatus"></a>
### [UO.SetPauseScriptOnDisconnectStatus](ES-UO-Topic-scripts-runtime#uo-setpausescriptondisconnectstatus)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stam"></a>
### [UO.Stam](ES-UO-Topic-character-Part-4#uo-stam)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-stamina"></a>
### [UO.Stamina](ES-UO-Topic-character-Part-4#uo-stamina)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-strength"></a>
### [UO.Strength](ES-UO-Topic-character-Part-4#uo-strength)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-weight"></a>
### [UO.Weight](ES-UO-Topic-character-Part-5#uo-weight)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.
