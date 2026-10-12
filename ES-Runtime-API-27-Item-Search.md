[Українська](Runtime-API-27-Item-Search) · [Русский](RU-Runtime-API-27-Item-Search) · [English](EN-Runtime-API-27-Item-Search) · [Deutsch](DE-Runtime-API-27-Item-Search) · [Français](FR-Runtime-API-27-Item-Search) · [Italiano](IT-Runtime-API-27-Item-Search) · [Español](ES-Runtime-API-27-Item-Search) · [繁體中文](ZH-TW-Runtime-API-27-Item-Search) · [日本語](JA-Runtime-API-27-Item-Search) · [한국어](KO-Runtime-API-27-Item-Search)

# Tiempo de ejecución API - Objetos ocultos

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-addfindlist"></a>
### [UO.AddFindList](ES-UO-Topic-search#uo-addfindlist)

[Buscar](ES-UO-Topic-search)

Agrega las propiedades del elemento que se buscará a la lista especificada.

<a id="api-uo-clearfindlist"></a>
### [UO.ClearFindList](ES-UO-Topic-search#uo-clearfindlist)

[Buscar](ES-UO-Topic-search)

Borra el conjunto de búsqueda especificado.

<a id="api-uo-deletefindlist"></a>
### [UO.DeleteFindList](ES-UO-Topic-search#uo-deletefindlist)

[Buscar](ES-UO-Topic-search)

Elimina las propiedades especificadas del conjunto de búsqueda especificado.

<a id="api-uo-findanytype"></a>
### [UO.FindAnyType](ES-UO-Topic-search#uo-findanytype)

[Buscar](ES-UO-Topic-search)

Busca el CARÁCTER cargado más cercano (mobile) por uno o más body/graphic. Esta implementación no clasifica los artículos, el oro y el contenido de los contenedores. Devuelve serial, o 0 si no hay resultado. Acepta argumentos 2 a 32: distancia y hasta valores 31 type; Se admite una máscara combinada en una cadena/matriz. Se tienen en cuenta la distancia y Ignore, los resultados se ordenan por distancia y serial; Tu personaje no queda excluido automáticamente. Esto no es una serie de resultados.

<a id="api-uo-findatcoord"></a>
### [UO.FindAtCoord](ES-UO-Topic-search#uo-findatcoord)

[Buscar](ES-UO-Topic-search)

Busca todos los objetos en las coordenadas mundiales especificadas ( X , Y ) y devuelve ID del último objeto encontrado.

<a id="api-uo-findcount"></a>
### [UO.FindCount](ES-UO-Topic-search#uo-findcount)

[Buscar](ES-UO-Topic-search)

Devuelve el número de elementos encontrados desde la última llamada a FindType, FindTypeEx o FindTypesArrayEx.

<a id="api-uo-findfullquantity"></a>
### [UO.FindFullQuantity](ES-UO-Topic-search#uo-findfullquantity)

[Buscar](ES-UO-Topic-search)

Devuelve el número total de elementos encontrados desde la última búsqueda, incluido el contenido de las pilas.

<a id="api-uo-findlist"></a>
### [UO.FindList](ES-UO-Topic-search#uo-findlist)

[Buscar](ES-UO-Topic-search)

Resuelve la lista con nombres creada en estado de ejecución y luego ejecuta el mismo núcleo de búsqueda utilizado por FindType/FindNotoriety. El nombre de la lista no se trata como un type string numérico.

<a id="api-uo-findman"></a>
### [UO.FindMan](ES-UO-Topic-search-Part-2#uo-findman)

[Buscar](ES-UO-Topic-search)

Scans loaded mobiles only and applies notoriety, distance, nearest, Z/body/color/self and Ignore filters supported by the selected overload.

<a id="api-uo-findnotoriety"></a>
### [UO.FindNotoriety](ES-UO-Topic-search-Part-2#uo-findnotoriety)

[Buscar](ES-UO-Topic-search)

Scans loaded World.Mobiles using the real Mobile.Notoriety field, body/type, distance/Z and Ignore rules. The registered result uses first-match semantics unless nearest ordering is requested.

<a id="api-uo-findquantity"></a>
### [UO.FindQuantity](ES-UO-Topic-search-Part-2#uo-findquantity)

[Buscar](ES-UO-Topic-search)

Devuelve el tamaño de la pila (recuento) del último elemento encontrado.

<a id="api-uo-findtype"></a>
### [UO.FindType](ES-UO-Topic-search-Part-2#uo-findtype)

[Buscar](ES-UO-Topic-search)

Ejecuta el núcleo de búsqueda compartido con los filtros type/color/contenedor solicitados y los filtros opcionales de distancia/notoriedad/más cercano. Ignore, FindDistance y FindVertical se respetan cuando la sobrecarga no los reemplaza explícitamente.

<a id="api-uo-findtypeex"></a>
### [UO.FindTypeEx](ES-UO-Topic-search-Part-2#uo-findtypeex)

[Buscar](ES-UO-Topic-search)

Busca objetos con el tipo ObjType y color especificados Color en el contenedor dado.

<a id="api-uo-findvertical"></a>
### [UO.FindVertical](ES-UO-Topic-search-Part-2#uo-findvertical)

[Buscar](ES-UO-Topic-search)

Obtiene o establece la tolerancia vertical compartida utilizada por las operaciones de Search Core basadas en ground, como `FindType`, `FindTypeEx` y `FindTypesArrayEx` cuando una sobrecarga no proporciona su propio límite explícito de Z. El valor predeterminado de perfil/tiempo de ejecución es **2**.

<a id="api-uo-getfindedlist"></a>
### [UO.GetFindedList](ES-UO-Topic-search-Part-2#uo-getfindedlist)

[Buscar](ES-UO-Topic-search)

Returns the found-list data directly as a C# Array. This adapts the historical Pascal var/out parameter instead of pretending to mutate an input argument.

<a id="api-uo-infofindlist"></a>
### [UO.InfoFindList](ES-UO-Topic-search-Part-2#uo-infofindlist)

[Buscar](ES-UO-Topic-search)

Imprime el contenido de la lista local AddFindList separado por |. No inicia una búsqueda de objetos ocultos.
