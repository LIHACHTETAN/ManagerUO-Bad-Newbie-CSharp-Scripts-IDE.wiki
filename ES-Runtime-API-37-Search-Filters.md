[Українська](Runtime-API-37-Search-Filters) · [Русский](RU-Runtime-API-37-Search-Filters) · [English](EN-Runtime-API-37-Search-Filters) · [Deutsch](DE-Runtime-API-37-Search-Filters) · [Français](FR-Runtime-API-37-Search-Filters) · [Italiano](IT-Runtime-API-37-Search-Filters) · [Español](ES-Runtime-API-37-Search-Filters) · [繁體中文](ZH-TW-Runtime-API-37-Search-Filters) · [日本語](JA-Runtime-API-37-Search-Filters) · [한국어](KO-Runtime-API-37-Search-Filters)

# Tiempo de ejecución API — Filtros de búsqueda

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-addchatuserignore"></a>
### [UO.AddChatUserIgnore](ES-UO-Topic-speech-chat#uo-addchatuserignore)

[Voz y chat](ES-UO-Topic-speech-chat)

Agrega el nombre del remitente a la lista de filtrado de mensajes del registro local. El filtro opera en este cliente y no envía una solicitud al servidor.


<a id="api-uo-addgumpignorebyid"></a>
### [UO.AddGumpIgnoreByID](ES-UO-Topic-gumps#uo-addgumpignorebyid)

[Ventanas Gump](ES-UO-Topic-gumps)

Agrega el gump numérico ID a la lista de excepciones locales utilizada por `UO.GetGumpInfo`.


<a id="api-uo-addgumpignorebyserial"></a>
### [UO.AddGumpIgnoreBySerial](ES-UO-Topic-gumps#uo-addgumpignorebyserial)

[Ventanas Gump](ES-UO-Topic-gumps)

Agrega gump serial a la lista de excepciones locales utilizada por `UO.GetGumpInfo`.


<a id="api-uo-addignorelist"></a>
### [UO.AddIgnoreList](ES-UO-Topic-search#uo-addignorelist)

[Buscar](ES-UO-Topic-search)

Prepara un conjunto con nombre de cosas que deben omitirse al buscar: por ejemplo, no seleccione oro o no seleccione cosas de un determinado color. La regla está especificada por type y hue, por lo tanto se aplica a todos los objetos adecuados, incluidos los que aparecieron después. Después de la configuración, habilite la marcación mediante SelectIgnoreList.


<a id="api-uo-addjournalignore"></a>
### [UO.AddJournalIgnore](ES-UO-Topic-journal#uo-addjournalignore)

[Journal](ES-UO-Topic-journal)

Agrega un filtro de texto local para las entradas del registro de juegos de ClassicUO.


<a id="api-uo-clearchatuserignore"></a>
### [UO.ClearChatUserIgnore](ES-UO-Topic-speech-chat#uo-clearchatuserignore)

[Voz y chat](ES-UO-Topic-speech-chat)

Elimina todos los filtros de nombre del remitente que no distinguen entre mayúsculas y minúsculas JournalManager.


<a id="api-uo-cleargumpsignore"></a>
### [UO.ClearGumpsIgnore](ES-UO-Topic-gumps#uo-cleargumpsignore)

[Ventanas Gump](ES-UO-Topic-gumps)

Borra ambos conjuntos de tiempo de ejecución ignorados de gump ID y gump serial.


<a id="api-uo-clearignorelist"></a>
### [UO.ClearIgnoreList](ES-UO-Topic-search#uo-clearignorelist)

[Buscar](ES-UO-Topic-search)

Restablece las excepciones de búsqueda. Con un nombre, solo un conjunto type/hue. Sin argumentos: todos los conjuntos con nombre y todos los serial agregados hasta Ignore. Es útil empezar una nueva clasificación con reglas claras.


<a id="api-uo-clearjournalignore"></a>
### [UO.ClearJournalIgnore](ES-UO-Topic-journal#uo-clearjournalignore)

[Journal](ES-UO-Topic-journal)

Elimina todos los filtros de texto JournalManager.


<a id="api-uo-deleteignorelist"></a>
### [UO.DeleteIgnoreList](ES-UO-Topic-search#uo-deleteignorelist)

[Buscar](ES-UO-Topic-search)

Elimina todo el filtro con nombre o las reglas seleccionadas dentro de él. Utilícelo cuando sea necesario volver a incluir un type o hue en particular en la búsqueda, manteniendo otras excepciones.


<a id="api-uo-getignorelist"></a>
### [UO.GetIgnoreList](ES-UO-Topic-search-Part-2#uo-getignorelist)

[Buscar](ES-UO-Topic-search)

Muestra ID específico agregado al filtro serial a través de Ignore. Ayuda a comprobar qué elementos ya han sido procesados ​​y están excluidos de la investigación. Las reglas nombradas type/hue de AddIgnoreList no están incluidas en esta matriz.


<a id="api-uo-ignore"></a>
### [UO.Ignore](ES-UO-Topic-search-Part-2#uo-ignore)

[Buscar](ES-UO-Topic-search)

Agrega o elimina serial de la lista de ignorados de búsqueda normal.


<a id="api-uo-ignoreoff"></a>
### [UO.IgnoreOff](ES-UO-Topic-search-Part-2#uo-ignoreoff)

[Buscar](ES-UO-Topic-search)

Elimina un serial de la lista de ignorados normal.


<a id="api-uo-ignorereset"></a>
### [UO.IgnoreReset](ES-UO-Topic-search-Part-2#uo-ignorereset)

[Buscar](ES-UO-Topic-search)

Borra la lista normal de serial ignorados.


<a id="api-uo-selectignorelist"></a>
### [UO.SelectIgnoreList](ES-UO-Topic-search-Part-2#uo-selectignorelist)

[Buscar](ES-UO-Topic-search)

Alterna el filtro de búsqueda con nombre activo. Es útil cambiar el conjunto de excepciones entre minería, clasificación y orientación sin eliminar las reglas guardadas. Este comando no realiza la búsqueda en sí.
