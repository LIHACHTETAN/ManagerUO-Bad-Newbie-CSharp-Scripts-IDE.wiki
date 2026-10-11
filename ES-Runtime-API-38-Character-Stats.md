[Українська](Runtime-API-38-Character-Stats) · [Русский](RU-Runtime-API-38-Character-Stats) · [English](EN-Runtime-API-38-Character-Stats) · [Deutsch](DE-Runtime-API-38-Character-Stats) · [Français](FR-Runtime-API-38-Character-Stats) · [Italiano](IT-Runtime-API-38-Character-Stats) · [Español](ES-Runtime-API-38-Character-Stats) · [繁體中文](ZH-TW-Runtime-API-38-Character-Stats) · [日本語](JA-Runtime-API-38-Character-Stats) · [한국어](KO-Runtime-API-38-Character-Stats)

# Tiempo de ejecución API - Estadísticas de personajes

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-armor"></a>
### [UO.Armor](ES-API-UO-Armor)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-charprint"></a>
### [UO.CharPrint](ES-API-UO-CharPrint)

[Client UI](ES-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientmarkchar"></a>
### [UO.ClientMarkChar](ES-API-UO-ClientMarkChar)

[Client UI](ES-UO-Topic-client-ui)

Actualiza el objetivo guardado del cliente: actionIndex=1 - LastTarget, 2 - LastAttack, 3 - ambos. Otros valores informan un error. La actualización de la etiqueta en sí no ataca ni responde al servidor de destino.

<a id="api-uo-dex"></a>
### [UO.Dex](ES-API-UO-Dex)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-dexterity"></a>
### [UO.Dexterity](ES-API-UO-Dexterity)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarmor"></a>
### [UO.GetArmor](ES-API-UO-GetArmor)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarstatus"></a>
### [UO.GetARStatus](ES-API-UO-GetARStatus)

[Personaje](ES-UO-Topic-character)

Devuelve el estado de reconexión automática para el carácter actual: true - habilitado, false - deshabilitado.

<a id="api-uo-getcharslistforshard"></a>
### [UO.GetCharsListForShard](ES-API-UO-GetCharsListForShard)

[Cliente y conexión](ES-UO-Topic-client-connection)

Returns the **actual character names received from the server's character-selection packet** for the current account/shard. ClassicUO caches that list in memory so the API can still return it after entering the world. If no cached list exists, the active `LoginScene.Characters` list is used; while already in game, the current player's name is the final fallback.

<a id="api-uo-getdexterity"></a>
### [UO.GetDexterity](ES-API-UO-GetDexterity)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-gethp"></a>
### [UO.GetHP](ES-API-UO-GetHP)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getintelligence"></a>
### [UO.GetIntelligence](ES-API-UO-GetIntelligence)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getlife"></a>
### [UO.GetLife](ES-API-UO-GetLife)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-getluck"></a>
### [UO.GetLuck](ES-API-UO-GetLuck)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-getmana"></a>
### [UO.GetMana](ES-API-UO-GetMana)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxhp"></a>
### [UO.GetMaxHP](ES-API-UO-GetMaxHP)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxlife"></a>
### [UO.GetMaxLife](ES-API-UO-GetMaxLife)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-getmaxmana"></a>
### [UO.GetMaxMana](ES-API-UO-GetMaxMana)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstam"></a>
### [UO.GetMaxStam](ES-API-UO-GetMaxStam)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstamina"></a>
### [UO.GetMaxStamina](ES-API-UO-GetMaxStamina)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxweight"></a>
### [UO.GetMaxWeight](ES-API-UO-GetMaxWeight)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getpausescriptondisconnectstatus"></a>
### [UO.GetPauseScriptOnDisconnectStatus](ES-API-UO-GetPauseScriptOnDisconnectStatus)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getstam"></a>
### [UO.GetStam](ES-API-UO-GetStam)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstamina"></a>
### [UO.GetStamina](ES-API-UO-GetStamina)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstatus"></a>
### [UO.GetStatus](ES-API-UO-GetStatus)

[Personaje](ES-UO-Topic-character)

p>Envía una solicitud sobre el estado de la criatura.

<a id="api-uo-getstrength"></a>
### [UO.GetStrength](ES-API-UO-GetStrength)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getweight"></a>
### [UO.GetWeight](ES-API-UO-GetWeight)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-hp"></a>
### [UO.HP](ES-API-UO-HP)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-intelligence"></a>
### [UO.Intelligence](ES-API-UO-Intelligence)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-isnpc"></a>
### [UO.IsNpc](ES-API-UO-IsNpc)

[Personajes y criaturas](ES-UO-Topic-mobiles)

Devuelve true si el objeto especificado es un móvil (NPC o personaje del jugador), false en caso contrario.

<a id="api-uo-laststatusx"></a>
### [UO.LastStatusX](ES-API-UO-LastStatusX)

[Personaje](ES-UO-Topic-character)

Devuelve la coordenada X del juego del objeto almacenado como LastStatus. Esta no es la coordenada de la ventana de estado en la pantalla.

<a id="api-uo-laststatusy"></a>
### [UO.LastStatusY](ES-API-UO-LastStatusY)

[Personaje](ES-UO-Topic-character)

Devuelve la coordenada Y del juego del objeto LastStatus; no la posición de la ventana de estado.

<a id="api-uo-life"></a>
### [UO.Life](ES-API-UO-Life)

[Personaje](ES-UO-Topic-character)

En realidad, esto es una llamada a GetHP con el parámetro Self.

<a id="api-uo-luck"></a>
### [UO.Luck](ES-API-UO-Luck)

[Personaje](ES-UO-Topic-character)

Devuelve el valor de Suerte actual del personaje (Luck) (de la información de estado extendida).

<a id="api-uo-mana"></a>
### [UO.Mana](ES-API-UO-Mana)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxhp"></a>
### [UO.MaxHP](ES-API-UO-MaxHP)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxlife"></a>
### [UO.MaxLife](ES-API-UO-MaxLife)

[Personaje](ES-UO-Topic-character)

móviles, utilice GetMaxHP.

<a id="api-uo-maxmana"></a>
### [UO.MaxMana](ES-API-UO-MaxMana)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstam"></a>
### [UO.MaxStam](ES-API-UO-MaxStam)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstamina"></a>
### [UO.MaxStamina](ES-API-UO-MaxStamina)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxweight"></a>
### [UO.MaxWeight](ES-API-UO-MaxWeight)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setarstatus"></a>
### [UO.SetARStatus](ES-API-UO-SetARStatus)

[Personaje](ES-UO-Topic-character)

Activa o desactiva la reconexión automática para el personaje actual.

<a id="api-uo-setpausescriptondisconnectstatus"></a>
### [UO.SetPauseScriptOnDisconnectStatus](ES-API-UO-SetPauseScriptOnDisconnectStatus)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stam"></a>
### [UO.Stam](ES-API-UO-Stam)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-stamina"></a>
### [UO.Stamina](ES-API-UO-Stamina)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-strength"></a>
### [UO.Strength](ES-API-UO-Strength)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-weight"></a>
### [UO.Weight](ES-API-UO-Weight)

[Personaje](ES-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.
