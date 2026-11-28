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

Lee registros de un componente de una casa.


<a id="api-uo-getmultipartsatposition"></a>
### [UO.GetMultiPartsAtPosition](ES-UO-Topic-multis-houses#uo-getmultipartsatposition)

[Multis y Casas](ES-UO-Topic-multis-houses)

Lee los componentes de las casas en la celda mundial especificada.


<a id="api-uo-getmultis"></a>
### [UO.GetMultis](ES-UO-Topic-multis-houses#uo-getmultis)

[Multis y Casas](ES-UO-Topic-multis-houses)

Lista de objetos cargados reconocidos por el cliente como home/multi.


<a id="api-uo-getworldcell"></a>
### [UO.GetWorldCell](ES-UO-Topic-world-geometry#uo-getworldcell)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Lee registros terrestres extendidos, registros aéreos y elementos mundiales cargados en el área seleccionada.


<a id="api-uo-getworlditems"></a>
### [UO.GetWorldItems](ES-UO-Topic-search-Part-2#uo-getworlditems)

[Buscar](ES-UO-Topic-search)

Devuelve una matriz ID de elementos del mundo o el contenedor seleccionado.


<a id="api-uo-isworldcellpassable"></a>
### [UO.IsWorldCellPassable](ES-UO-Topic-world-geometry-Part-2#uo-isworldcellpassable)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Comprueba una transición a una celda del mundo adyacente y devuelve la bandera transitable junto con la altura.


<a id="api-uo-useworldobject"></a>
### [UO.UseWorldObject](ES-UO-Topic-items-Part-2#uo-useworldobject)

[Objetos](ES-UO-Topic-items)

Habilita serialOrName hasta GetObject y llama a UseObject. El nombre de la cadena es un alias de objeto, no el nombre graphic/type.
