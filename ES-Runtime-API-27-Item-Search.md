[Українська](Runtime-API-27-Item-Search) · [Русский](RU-Runtime-API-27-Item-Search) · [English](EN-Runtime-API-27-Item-Search) · [Deutsch](DE-Runtime-API-27-Item-Search) · [Français](FR-Runtime-API-27-Item-Search) · [Italiano](IT-Runtime-API-27-Item-Search) · [Español](ES-Runtime-API-27-Item-Search) · [繁體中文](ZH-TW-Runtime-API-27-Item-Search) · [日本語](JA-Runtime-API-27-Item-Search) · [한국어](KO-Runtime-API-27-Item-Search)

# Tiempo de ejecución API - Objetos ocultos

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-addfindlist"></a>
### [UO.AddFindList](ES-UO-Topic-search#uo-addfindlist)

[Buscar](ES-UO-Topic-search)

Agrega la regla type/hue al conjunto nombrado para UO.FindList. El conjunto le permite buscar repetidamente varios tipos de objetos o móviles y establecer la prioridad de los tipos según el orden de adición.


<a id="api-uo-clearfindlist"></a>
### [UO.ClearFindList](ES-UO-Topic-search#uo-clearfindlist)

[Buscar](ES-UO-Topic-search)

Elimina las definiciones de un conjunto de búsqueda con nombre o de todos los conjuntos AddFindList del tiempo de ejecución actual. Se utiliza antes de reconfigurar los filtros para evitar que se acumulen reglas.


<a id="api-uo-deletefindlist"></a>
### [UO.DeleteFindList](ES-UO-Topic-search#uo-deletefindlist)

[Buscar](ES-UO-Topic-search)

Elimina todas las definiciones que coinciden con la lista especificada, lista/type o lista/type/prefijo de color. Permite eliminar un tipo de elemento o un hue específico, manteniendo el resto de reglas establecidas.


<a id="api-uo-findanytype"></a>
### [UO.FindAnyType](ES-UO-Topic-search#uo-findanytype)

[Buscar](ES-UO-Topic-search)

Encuentra el mobile cargado más cercano a uno de los cuerpos graphic dados. Se utiliza para buscar un tipo específico de criatura. Este equipo no busca elementos en el cofre ni en el suelo: requieren FindType/FindList.


<a id="api-uo-findatcoord"></a>
### [UO.FindAtCoord](ES-UO-Topic-search#uo-findatcoord)

[Buscar](ES-UO-Topic-search)

Busca objetos del mundo cargados en un mosaico X/Y exacto del mapa actual.


<a id="api-uo-findcount"></a>
### [UO.FindCount](ES-UO-Topic-search#uo-findcount)

[Buscar](ES-UO-Topic-search)

Lee el número de unos en la pila especificada si se pasa ID. La forma sin argumentos conserva un significado separado: el número de objetos de la última búsqueda.


<a id="api-uo-findfullquantity"></a>
### [UO.FindFullQuantity](ES-UO-Topic-search#uo-findfullquantity)

[Buscar](ES-UO-Topic-search)

Lee el número total de unidades en la última instantánea de búsqueda.


<a id="api-uo-findlist"></a>
### [UO.FindList](ES-UO-Topic-search#uo-findlist)

[Buscar](ES-UO-Topic-search)

Busca elementos descargados o móviles en múltiples type/hue. Devuelve el primer serial como una cadena y almacena el resultado ordenado completo para FindItem, FindCount y GetFoundItems.


<a id="api-uo-findman"></a>
### [UO.FindMan](ES-UO-Topic-search-Part-2#uo-findman)

[Buscar](ES-UO-Topic-search)

Encuentra uno serial por notoriedad, distancia, altura, cuerpo y hue. Se utiliza para preseleccionar un objetivo sin ataque automático.


<a id="api-uo-findnotoriety"></a>
### [UO.FindNotoriety](ES-UO-Topic-search-Part-2#uo-findnotoriety)

[Buscar](ES-UO-Topic-search)

Busca otro mobile uno por uno body/type y notoriedad permitida. Adecuado cuando se necesita cierto tipo de carácter con la actitud adecuada; Las formas avanzadas le permiten restringir el radio, la altura y hue. Esto es sólo una selección de objeto, no un ataque.


<a id="api-uo-findquantity"></a>
### [UO.FindQuantity](ES-UO-Topic-search-Part-2#uo-findquantity)

[Buscar](ES-UO-Topic-search)

Lee la cantidad actual en el primer resultado de la búsqueda.


<a id="api-uo-findtype"></a>
### [UO.FindType](ES-UO-Topic-search-Part-2#uo-findtype)

[Buscar](ES-UO-Topic-search)

Busca entre elementos y personajes ya descargados por el cliente. Puedes buscar por tipo, color, contenedor, distancia y filtros adicionales. El resultado es la cadena hexadecimal serial del objeto seleccionado; una cadena vacía significa que no hay coincidencia. El comando en sí no abre contenedores, no recoge ningún objeto y no ataca al objetivo encontrado.


<a id="api-uo-findtypeex"></a>
### [UO.FindTypeEx](ES-UO-Topic-search-Part-2#uo-findtypeex)

[Buscar](ES-UO-Topic-search)

Busca un gráfico y color en un contenedor o en el suelo y devuelve uno encontrado ID.


<a id="api-uo-findvertical"></a>
### [UO.FindVertical](ES-UO-Topic-search-Part-2#uo-findvertical)

[Buscar](ES-UO-Topic-search)

Lee o modifica la diferencia de altura permitida en la búsqueda predeterminada.


<a id="api-uo-getfindedlist"></a>
### [UO.GetFindedList](ES-UO-Topic-search-Part-2#uo-getfindedlist)

[Buscar](ES-UO-Topic-search)

Crea una copia de la lista ID de la última búsqueda normal.


<a id="api-uo-infofindlist"></a>
### [UO.InfoFindList](ES-UO-Topic-search-Part-2#uo-infofindlist)

[Buscar](ES-UO-Topic-search)

Imprime el contenido de la lista local AddFindList separado por |. No inicia una búsqueda de objetos ocultos.
