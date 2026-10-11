[Українська](Runtime-API-29-Items) · [Русский](RU-Runtime-API-29-Items) · [English](EN-Runtime-API-29-Items) · [Deutsch](DE-Runtime-API-29-Items) · [Français](FR-Runtime-API-29-Items) · [Italiano](IT-Runtime-API-29-Items) · [Español](ES-Runtime-API-29-Items) · [繁體中文](ZH-TW-Runtime-API-29-Items) · [日本語](JA-Runtime-API-29-Items) · [한국어](KO-Runtime-API-29-Items)

# Tiempo de ejecución API - Elementos

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-addtype"></a>
### [UO.AddType](ES-API-UO-AddType)

[Objetos](ES-UO-Topic-items)

La lista de tipos se encuentra en la pestaña Tipos de objetos.

<a id="api-uo-count"></a>
### [UO.Count](ES-API-UO-Count)

[Buscar](ES-UO-Topic-search)

Busca elementos de tipo ObjType en la mochila del personaje (solo nivel superior, sin subcontenedores) y devuelve el recuento total, incluidas las pilas ( FindFullQuantity).

<a id="api-uo-countex"></a>
### [UO.CountEx](ES-API-UO-CountEx)

[Buscar](ES-UO-Topic-search)

Busca elementos con tipo ObjType y color Color en el contenedor especificado (solo nivel superior, sin subcontenedores) y devuelve el recuento total, incluidas las pilas ( FindFullQuantity).

<a id="api-uo-countground"></a>
### [UO.CountGround](ES-API-UO-CountGround)

[Buscar](ES-UO-Topic-search)

Busca elementos de tipo ObjType en el suelo y devuelve el recuento total, incluidas las pilas ( FindFullQuantity).

<a id="api-uo-deleteobject"></a>
### [UO.DeleteObject](ES-API-UO-DeleteObject)

[Objetos](ES-UO-Topic-items)

Elimina el nombre del objeto almacenado de la tabla de tiempo de ejecución. No elimina el elemento del mundo del juego. Si no hay nombre, lo informa.

<a id="api-uo-dragitem"></a>
### [UO.DragItem](ES-API-UO-DragItem)

[Objetos](ES-UO-Topic-items)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-euo2type"></a>
### [UO.EUO2Type](ES-API-UO-EUO2Type)

[Conversión y compatibilidad](ES-UO-Topic-conversion-compatibility)

Descodifica la entrada de letras EasyUO en un identificador numérico. Ambos comandos usan DecodeEasyUoId; el resultado es int, no una cadena hexadecimal.

<a id="api-uo-getfounditems"></a>
### [UO.GetFoundItems](ES-API-UO-GetFoundItems)

[Buscar](ES-UO-Topic-search)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getserial"></a>
### [UO.GetSerial](ES-API-UO-GetSerial)

[Objetos](ES-UO-Topic-items)

Devuelve el parámetro del objeto (por defecto, el personaje del jugador): serie.

<a id="api-uo-gettype"></a>
### [UO.GetType](ES-API-UO-GetType)

[Objetos](ES-UO-Topic-items)

Devuelve el tipo de arte (art ID) del objeto con el ObjID especificado.

<a id="api-uo-getwordcount"></a>
### [UO.GetWordCount](ES-API-UO-GetWordCount)

[Archivos / JSON / Datos](ES-UO-Topic-files-json-data)

Devuelve el número de partes no vacías de una cadena. Sin delimitador, los delimitadores son espacios en blanco; se utiliza una cadena no vacía especificada explícitamente como delimitador exacto.

<a id="api-uo-isobjectexists"></a>
### [UO.IsObjectExists](ES-API-UO-IsObjectExists)

[Objetos](ES-UO-Topic-items)

Devuelve true si el objeto con el ID especificado existe en la caché de objetos local; en caso contrario, false.

<a id="api-uo-lastobject"></a>
### [UO.LastObject](ES-API-UO-LastObject)

[Objetos](ES-UO-Topic-items)

Devuelve el número de serie (ID) del último objeto que se utilizó mediante UseObject, UseType o métodos similares.

<a id="api-uo-linecount"></a>
### [UO.LineCount](ES-API-UO-LineCount)

[Journal](ES-UO-Topic-journal)

Devuelve el número de coincidencias encontradas en la última llamada a InJournal o InJournalBetweenTimes.

<a id="api-uo-linemsgtype"></a>
### [UO.LineMsgType](ES-API-UO-LineMsgType)

[Journal](ES-UO-Topic-journal)

Devuelve el tipo de mensaje de la última entrada de registro encontrada.

<a id="api-uo-linetype"></a>
### [UO.LineType](ES-API-UO-LineType)

[Journal](ES-UO-Topic-journal)

Devuelve el código de tipo de la última entrada de registro encontrada.

<a id="api-uo-makefakeitem"></a>
### [UO.MakeFakeItem](ES-API-UO-MakeFakeItem)

[Objetos](ES-UO-Topic-items)

Creates or updates a **local client-side ground `Item`** through the ClassicUO `World` item collection. The item is made drawable, receives the requested graphic/hue/count and world coordinates, and uses the current player's Z coordinate. When `serial=0`, C# allocates a free local item serial automatically.

<a id="api-uo-receiveobjectname"></a>
### [UO.ReceiveObjectName](ES-API-UO-ReceiveObjectName)

[Objetos](ES-UO-Topic-items)

Envía un solo clic en un objeto para solicitar un nombre. Si se especifica el tiempo de espera, espera a que aparezca un nombre que no esté vacío hasta este período, comprobando al menos 25 ms; tiempo de espera en milisegundos. Sin el segundo argumento no hay que esperar mucho. El comando no devuelve nada; lea el nombre con GetName.

<a id="api-uo-setbadobject"></a>
### [UO.SetBadObject](ES-API-UO-SetBadObject)

[Buscar](ES-UO-Topic-search)

Marca objetos del tipo y color dados como intransitables dentro del radio especificado para el sistema de búsqueda de caminos.
