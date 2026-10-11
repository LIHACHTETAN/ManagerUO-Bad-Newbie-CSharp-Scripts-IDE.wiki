[Українська](Runtime-API-23-Client-Messages) · [Русский](RU-Runtime-API-23-Client-Messages) · [English](EN-Runtime-API-23-Client-Messages) · [Deutsch](DE-Runtime-API-23-Client-Messages) · [Français](FR-Runtime-API-23-Client-Messages) · [Italiano](IT-Runtime-API-23-Client-Messages) · [Español](ES-Runtime-API-23-Client-Messages) · [繁體中文](ZH-TW-Runtime-API-23-Client-Messages) · [日本語](JA-Runtime-API-23-Client-Messages) · [한국어](KO-Runtime-API-23-Client-Messages)

# Tiempo de ejecución API — Mensajes del cliente

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-bookcleartext"></a>
### [UO.BookClearText](ES-API-UO-BookClearText)

[Libros](ES-UO-Topic-books)

Clears all pages of the currently open editable ClassicUO book through the same real page-update packet path used by `BookSetPageText`.

<a id="api-uo-bookgetpagetext"></a>
### [UO.BookGetPageText](ES-API-UO-BookGetPageText)

[Libros](ES-UO-Topic-books)

Reads page text from the currently open `ModernBookGump` first. If no live page text is available, the C# compatibility buffer is used as a fallback.

<a id="api-uo-booksetpagetext"></a>
### [UO.BookSetPageText](ES-API-UO-BookSetPageText)

[Libros](ES-UO-Topic-books)

Writes a page into the currently open editable `ModernBookGump`, updates the page buffer/UI and sends `Send_BookPageData` for that page.

<a id="api-uo-booksettext"></a>
### [UO.BookSetText](ES-API-UO-BookSetText)

[Libros](ES-UO-Topic-books)

Updates the currently open editable book rather than only storing a C#-side string. Without explicit form-feed separators, lines are divided automatically into groups of up to ten lines per page. Each affected page is updated locally and sent to the server.

<a id="api-uo-clearcontextmenu"></a>
### [UO.ClearContextMenu](ES-API-UO-ClearContextMenu)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientprintex"></a>
### [UO.ClientPrintEx](ES-API-UO-ClientPrintEx)

[Client UI](ES-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getcontextmenu"></a>
### [UO.GetContextMenu](ES-API-UO-GetContextMenu)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getfoundedtext"></a>
### [UO.GetFoundedText](ES-API-UO-GetFoundedText)

[Journal](ES-UO-Topic-journal)

Devuelve el texto de la última línea de registro encontrada por la búsqueda. Si no se encuentra ningún índice, devuelve una cadena vacía. Esto no es lo mismo que GetJournal(0), que lee la línea más nueva.

<a id="api-uo-getfoundedtextcolor"></a>
### [UO.GetFoundedTextColor](ES-API-UO-GetFoundedTextColor)

[Journal](ES-UO-Topic-journal)

Devuelve el color de la última línea de registro encontrada como una cadena hexadecimal. Si no se encuentra ninguna cadena, devuelve "0x0000".

<a id="api-uo-getfoundedtextid"></a>
### [UO.GetFoundedTextID](ES-API-UO-GetFoundedTextID)

[Journal](ES-UO-Topic-journal)

Reads the pattern ID saved by the last successful journal search. For the search text `'first|second|third'`, a match on `second` returns `1`.

<a id="api-uo-getfoundedtextindex"></a>
### [UO.GetFoundedTextIndex](ES-API-UO-GetFoundedTextIndex)

[Journal](ES-UO-Topic-journal)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getfoundedtextserial"></a>
### [UO.GetFoundedTextSerial](ES-API-UO-GetFoundedTextSerial)

[Journal](ES-UO-Topic-journal)

Devuelve la fuente serial de la última línea de registro encontrada como una cadena hexadecimal. Si no se encuentra ninguna cadena, devuelve "0x00000000".

<a id="api-uo-getfoundedtexttimer"></a>
### [UO.GetFoundedTextTimer](ES-API-UO-GetFoundedTextTimer)

[Journal](ES-UO-Topic-journal)

Returns the same timestamp contract as `UO.JournalTimer(index)`, but for the line stored by the most recent successful journal search/UO.Wait operation.

<a id="api-uo-gumpautotextentry"></a>
### [UO.GumpAutoTextEntry](ES-API-UO-GumpAutoTextEntry)

[Ventanas Gump](ES-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-numgumptextentry"></a>
### [UO.NumGumpTextEntry](ES-API-UO-NumGumpTextEntry)

[Ventanas Gump](ES-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-requestcontextmenu"></a>
### [UO.RequestContextMenu](ES-API-UO-RequestContextMenu)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-setcontextmenuhook"></a>
### [UO.SetContextMenuHook](ES-API-UO-SetContextMenuHook)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-textclear"></a>
### [UO.TextClear](ES-API-UO-TextClear)

[Client UI](ES-UO-Topic-client-ui)

Borra una ventana de texto abierta usando Inyección o el comando TextOpen.

<a id="api-uo-textclose"></a>
### [UO.TextClose](ES-API-UO-TextClose)

[Client UI](ES-UO-Topic-client-ui)

Cierra una ventana de texto abierta usando Inyección o el comando TextOpen.

<a id="api-uo-textopen"></a>
### [UO.TextOpen](ES-API-UO-TextOpen)

[Client UI](ES-UO-Topic-client-ui)

Abre una ventana de texto.

<a id="api-uo-waittextentry"></a>
### [UO.WaitTextEntry](ES-API-UO-WaitTextEntry)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Busca y responde al cuadro de diálogo de entrada de texto pendiente actual; si no hay ninguno, tiende una trampa para el siguiente entrante.
