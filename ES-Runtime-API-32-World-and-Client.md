[Українська](Runtime-API-32-World-and-Client) · [Русский](RU-Runtime-API-32-World-and-Client) · [English](EN-Runtime-API-32-World-and-Client) · [Deutsch](DE-Runtime-API-32-World-and-Client) · [Français](FR-Runtime-API-32-World-and-Client) · [Italiano](IT-Runtime-API-32-World-and-Client) · [Español](ES-Runtime-API-32-World-and-Client) · [繁體中文](ZH-TW-Runtime-API-32-World-and-Client) · [日本語](JA-Runtime-API-32-World-and-Client) · [한국어](KO-Runtime-API-32-World-and-Client)

# Tiempo de ejecución API: mundo y cliente

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-activatehandle"></a>
### [UO.ActivateHandle](ES-UO-Topic-client-ui#uo-activatehandle)

[Client UI](ES-UO-Topic-client-ui)

Solicita a Windows/SDL que traiga la ventana del cliente actual al frente. No hay argumentos ni resultados. Este es un comando de ventana, no un elemento, habilidad o aplicación de destino; El enfoque real depende del sistema de ventanas.

<a id="api-uo-getmultiallparts"></a>
### [UO.GetMultiAllParts](ES-UO-Topic-multis-houses#uo-getmultiallparts)

[Multis y Casas](ES-UO-Topic-multis-houses)

Reads the actual loaded ClassicUO multi/house component collection. Each returned component is a C# array with this layout:

<a id="api-uo-getmultipartsatposition"></a>
### [UO.GetMultiPartsAtPosition](ES-UO-Topic-multis-houses#uo-getmultipartsatposition)

[Multis y Casas](ES-UO-Topic-multis-houses)

Busca cada casa/multi ClassicUO actualmente cargada y devuelve los componentes ubicados en el mosaico world solicitado. Cada componente utiliza el mismo diseño que `GetMultiAllParts`:

<a id="api-uo-getmultis"></a>
### [UO.GetMultis](ES-UO-Topic-multis-houses#uo-getmultis)

[Multis y Casas](ES-UO-Topic-multis-houses)

Devuelve una matriz serial de objetos del mundo cargados para los cuales el cliente define IsHouse. Se trata de una matriz de identificadores numéricos, no de entradas Pascal TMultiItem. Para componentes múltiples específicos, utilice GetMultiAllParts.

<a id="api-uo-getworldcell"></a>
### [UO.GetWorldCell](ES-UO-Topic-world-geometry#uo-getworldcell)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Devuelve una serie de registros de elementos terrestres, estáticos y cargados del mundo en las celdas x,y. Sin mapa, se utiliza el mapa actual. Cada entrada describe el tipo de capa, serial, graphic, las coordenadas, el color y las propiedades de los datos del mosaico; es una matriz de registros, no una cadena serial.

<a id="api-uo-getworlditems"></a>
### [UO.GetWorldItems](ES-UO-Topic-search-Part-2#uo-getworlditems)

[Buscar](ES-UO-Topic-search)

Enumerates world/container Item objects and applies type/hue/distance/container/Z plus optional nearest ordering.

<a id="api-uo-isworldcellpassable"></a>
### [UO.IsWorldCellPassable](ES-UO-Topic-world-geometry-Part-2#uo-isworldcellpassable)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Evaluates passability against the currently loaded world/map data and uses the destination Z input in the passability result/fallback semantics.

<a id="api-uo-useworldobject"></a>
### [UO.UseWorldObject](ES-UO-Topic-items-Part-2#uo-useworldobject)

[Objetos](ES-UO-Topic-items)

Resuelve serial o el nombre guardado, luego aplica el objeto mediante UseObject (doble clic). UseWorldObject es un alias de UserObject. Esta no es la creación de un nuevo objeto mundial.
