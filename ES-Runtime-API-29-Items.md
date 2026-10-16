[Українська](Runtime-API-29-Items) · [Русский](RU-Runtime-API-29-Items) · [English](EN-Runtime-API-29-Items) · [Deutsch](DE-Runtime-API-29-Items) · [Français](FR-Runtime-API-29-Items) · [Italiano](IT-Runtime-API-29-Items) · [Español](ES-Runtime-API-29-Items) · [繁體中文](ZH-TW-Runtime-API-29-Items) · [日本語](JA-Runtime-API-29-Items) · [한국어](KO-Runtime-API-29-Items)

# Tiempo de ejecución API - Elementos

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-addtype"></a>
### [UO.AddType](ES-UO-Topic-items#uo-addtype)

[Objetos](ES-UO-Topic-items)

Almacena un nombre descriptivo para el elemento o tipo de gráfico del cuerpo mobile. Por ejemplo, después de UO.AddType("bandage", 0x0E21) puedes buscar o usar vendajes mediante el nombre "vendaje" sin repetir el número type en cada línea. Se trata de configurar un nombre → Mapeo gráfico, no crear un elemento ni recordar un ID específico.


<a id="api-uo-count"></a>
### [UO.Count](ES-UO-Topic-search#uo-count)

[Buscar](ES-UO-Topic-search)

Realiza una búsqueda y resume las unidades de los elementos encontrados.


<a id="api-uo-countex"></a>
### [UO.CountEx](ES-UO-Topic-search#uo-countex)

[Buscar](ES-UO-Topic-search)

Realiza una búsqueda y resume las unidades de los elementos encontrados.


<a id="api-uo-countground"></a>
### [UO.CountGround](ES-UO-Topic-search#uo-countground)

[Buscar](ES-UO-Topic-search)

Realiza una búsqueda y resume las unidades de los elementos encontrados.


<a id="api-uo-deleteobject"></a>
### [UO.DeleteObject](ES-UO-Topic-items#uo-deleteobject)

[Objetos](ES-UO-Topic-items)

Elimina el nombre del objeto almacenado de la tabla de tiempo de ejecución.


<a id="api-uo-dragitem"></a>
### [UO.DragItem](ES-UO-Topic-items#uo-dragitem)

[Objetos](ES-UO-Topic-items)

Selecciona un elemento específico y lo recuerda durante DropItem este tiempo de ejecución.


<a id="api-uo-euo2type"></a>
### [UO.EUO2Type](ES-UO-Topic-conversion-compatibility#uo-euo2type)

[Conversión y compatibilidad](ES-UO-Topic-conversion-compatibility)

Decodifica la notación literal EasyUO en base 26 con A=0.


<a id="api-uo-getfounditems"></a>
### [UO.GetFoundItems](ES-UO-Topic-search-Part-2#uo-getfounditems)

[Buscar](ES-UO-Topic-search)

Crea una copia de la lista ID de la última búsqueda normal.


<a id="api-uo-getserial"></a>
### [UO.GetSerial](ES-UO-Topic-items#uo-getserial)

[Objetos](ES-UO-Topic-items)

Resuelve el nombre del objeto en su serial y formatea serial como una cadena hexadecimal.


<a id="api-uo-gettype"></a>
### [UO.GetType](ES-UO-Topic-items#uo-gettype)

[Objetos](ES-UO-Topic-items)

Lee el numérico graphic de un elemento o body de un carácter.


<a id="api-uo-getwordcount"></a>
### [UO.GetWordCount](ES-UO-Topic-files-json-data#uo-getwordcount)

[Archivos / JSON / Datos](ES-UO-Topic-files-json-data)

Cuenta los campos de texto que no están vacíos. Le permite verificar el número de coordenadas antes de analizar y determinar los límites de enumeración de la lista.


<a id="api-uo-isobjectexists"></a>
### [UO.IsObjectExists](ES-UO-Topic-items#uo-isobjectexists)

[Objetos](ES-UO-Topic-items)

Comprueba la presencia de un objeto no eliminado en el mundo local del cliente.


<a id="api-uo-lastobject"></a>
### [UO.LastObject](ES-UO-Topic-items#uo-lastobject)

[Objetos](ES-UO-Topic-items)

Lee el serial del último objeto utilizado.


<a id="api-uo-linecount"></a>
### [UO.LineCount](ES-UO-Topic-journal#uo-linecount)

[Journal](ES-UO-Topic-journal)

Lee el número de filas coincidentes de la última búsqueda.


<a id="api-uo-linemsgtype"></a>
### [UO.LineMsgType](ES-UO-Topic-journal#uo-linemsgtype)

[Journal](ES-UO-Topic-journal)

Devuelve el tipo de mensaje de red de la entrada de registro seleccionada.


<a id="api-uo-linetype"></a>
### [UO.LineType](ES-UO-Topic-journal#uo-linetype)

[Journal](ES-UO-Topic-journal)

Devuelve la categoría de texto de la entrada de registro seleccionada.


<a id="api-uo-makefakeitem"></a>
### [UO.MakeFakeItem](ES-UO-Topic-items#uo-makefakeitem)

[Objetos](ES-UO-Topic-items)

Crea o modifica solo un elemento de cliente local.


<a id="api-uo-receiveobjectname"></a>
### [UO.ReceiveObjectName](ES-UO-Topic-items-Part-2#uo-receiveobjectname)

[Objetos](ES-UO-Topic-items)

Solicita el nombre de un objeto con una solicitud de un solo clic.


<a id="api-uo-setbadobject"></a>
### [UO.SetBadObject](ES-UO-Topic-search-Part-2#uo-setbadobject)

[Buscar](ES-UO-Topic-search)

Excluye de las siguientes rutas y consulta las rutas de las celdas alrededor de los objetos del mundo cargados seleccionados por graphic y hue.
