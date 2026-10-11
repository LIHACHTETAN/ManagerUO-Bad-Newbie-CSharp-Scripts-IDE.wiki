[Українська](Runtime-API-33-Lists-and-Globals) · [Русский](RU-Runtime-API-33-Lists-and-Globals) · [English](EN-Runtime-API-33-Lists-and-Globals) · [Deutsch](DE-Runtime-API-33-Lists-and-Globals) · [Français](FR-Runtime-API-33-Lists-and-Globals) · [Italiano](IT-Runtime-API-33-Lists-and-Globals) · [Español](ES-Runtime-API-33-Lists-and-Globals) · [繁體中文](ZH-TW-Runtime-API-33-Lists-and-Globals) · [日本語](JA-Runtime-API-33-Lists-and-Globals) · [한국어](KO-Runtime-API-33-Lists-and-Globals)

# Tiempo de ejecución API: listas y globales

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-clearbadlocationlist"></a>
### [UO.ClearBadLocationList](ES-UO-Topic-search#uo-clearbadlocationlist)

[Buscar](ES-UO-Topic-search)

Borra la lista de puntos intransitables utilizados por Pathfinder.

<a id="api-uo-clearbadobjectlist"></a>
### [UO.ClearBadObjectList](ES-UO-Topic-search#uo-clearbadobjectlist)

[Buscar](ES-UO-Topic-search)

Borra la lista de objetos intransitables utilizados por Pathfinder.

<a id="api-uo-getglobal"></a>
### [UO.GetGlobal](ES-UO-Topic-profiles-configuration#uo-getglobal)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Devuelve el valor de la variable global VarName del GlobalRegion especificado.

<a id="api-uo-glistclear"></a>
### [UO.GListClear](ES-UO-Topic-profiles-configuration#uo-glistclear)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Borra la lista local de pares de nombre/valor para el tiempo de ejecución determinado. No borra contenedores de juegos ni variables globales de otros procesos.

<a id="api-uo-glistget"></a>
### [UO.GListGet](ES-UO-Topic-profiles-configuration#uo-glistget)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Devuelve un valor por nombre de la GList local, comparando nombres sin distinguir entre mayúsculas y minúsculas. Si no hay nombre, devuelve 0.

<a id="api-uo-glistposname"></a>
### [UO.GListPosName](ES-UO-Topic-profiles-configuration#uo-glistposname)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Devuelve el nombre del elemento GList en el índice de 0. Un índice inalcanzable devuelve una cadena vacía.

<a id="api-uo-glistposvalue"></a>
### [UO.GListPosValue](ES-UO-Topic-profiles-configuration#uo-glistposvalue)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Devuelve el valor del elemento GList en el índice de 0. Un índice inalcanzable devuelve 0.

<a id="api-uo-glistset"></a>
### [UO.GListSet](ES-UO-Topic-profiles-configuration#uo-glistset)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Agrega un par de nombre/valor a la GList local o reemplaza el valor de un nombre existente. La comparación de nombres no distingue entre mayúsculas y minúsculas.

<a id="api-uo-glistsize"></a>
### [UO.GListSize](ES-UO-Topic-profiles-configuration#uo-glistsize)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Devuelve el número de pares de nombre/valor en la GList local.

<a id="api-uo-partymemberslist"></a>
### [UO.PartyMembersList](ES-UO-Topic-party#uo-partymemberslist)

[Grupo](ES-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-setglobal"></a>
### [UO.SetGlobal](ES-UO-Topic-profiles-configuration#uo-setglobal)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Establece el valor de una variable global en el ámbito especificado.
