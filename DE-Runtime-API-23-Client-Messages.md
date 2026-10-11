[Українська](Runtime-API-23-Client-Messages) · [Русский](RU-Runtime-API-23-Client-Messages) · [English](EN-Runtime-API-23-Client-Messages) · [Deutsch](DE-Runtime-API-23-Client-Messages) · [Français](FR-Runtime-API-23-Client-Messages) · [Italiano](IT-Runtime-API-23-Client-Messages) · [Español](ES-Runtime-API-23-Client-Messages) · [繁體中文](ZH-TW-Runtime-API-23-Client-Messages) · [日本語](JA-Runtime-API-23-Client-Messages) · [한국어](KO-Runtime-API-23-Client-Messages)

# Laufzeit API – Client-Nachrichten

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-bookcleartext"></a>
### [UO.BookClearText](DE-API-UO-BookClearText)

[Bücher](DE-UO-Topic-books)

Clears all pages of the currently open editable ClassicUO book through the same real page-update packet path used by `BookSetPageText`.

<a id="api-uo-bookgetpagetext"></a>
### [UO.BookGetPageText](DE-API-UO-BookGetPageText)

[Bücher](DE-UO-Topic-books)

Reads page text from the currently open `ModernBookGump` first. If no live page text is available, the C# compatibility buffer is used as a fallback.

<a id="api-uo-booksetpagetext"></a>
### [UO.BookSetPageText](DE-API-UO-BookSetPageText)

[Bücher](DE-UO-Topic-books)

Writes a page into the currently open editable `ModernBookGump`, updates the page buffer/UI and sends `Send_BookPageData` for that page.

<a id="api-uo-booksettext"></a>
### [UO.BookSetText](DE-API-UO-BookSetText)

[Bücher](DE-UO-Topic-books)

Updates the currently open editable book rather than only storing a C#-side string. Without explicit form-feed separators, lines are divided automatically into groups of up to ten lines per page. Each affected page is updated locally and sent to the server.

<a id="api-uo-clearcontextmenu"></a>
### [UO.ClearContextMenu](DE-API-UO-ClearContextMenu)

[Menüs und Kontextmenüs](DE-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientprintex"></a>
### [UO.ClientPrintEx](DE-API-UO-ClientPrintEx)

[Client UI](DE-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getcontextmenu"></a>
### [UO.GetContextMenu](DE-API-UO-GetContextMenu)

[Menüs und Kontextmenüs](DE-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getfoundedtext"></a>
### [UO.GetFoundedText](DE-API-UO-GetFoundedText)

[Journal](DE-UO-Topic-journal)

Gibt den Text der letzten von der Suche gefundenen Protokollzeile zurück. Wenn kein Index gefunden wird, wird eine leere Zeichenfolge zurückgegeben. Dies ist nicht dasselbe wie GetJournal(0), das die neueste Zeile liest.

<a id="api-uo-getfoundedtextcolor"></a>
### [UO.GetFoundedTextColor](DE-API-UO-GetFoundedTextColor)

[Journal](DE-UO-Topic-journal)

Gibt die Farbe der zuletzt gefundenen Protokollzeile als Hex-String zurück. Wenn keine Zeichenfolge gefunden wird, wird „0x0000“ zurückgegeben.

<a id="api-uo-getfoundedtextid"></a>
### [UO.GetFoundedTextID](DE-API-UO-GetFoundedTextID)

[Journal](DE-UO-Topic-journal)

Reads the pattern ID saved by the last successful journal search. For the search text `'first|second|third'`, a match on `second` returns `1`.

<a id="api-uo-getfoundedtextindex"></a>
### [UO.GetFoundedTextIndex](DE-API-UO-GetFoundedTextIndex)

[Journal](DE-UO-Topic-journal)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getfoundedtextserial"></a>
### [UO.GetFoundedTextSerial](DE-API-UO-GetFoundedTextSerial)

[Journal](DE-UO-Topic-journal)

Gibt die Quelle serial der letzten gefundenen Protokollzeile als Hex-String zurück. Wenn keine Zeichenfolge gefunden wird, wird „0x00000000“ zurückgegeben.

<a id="api-uo-getfoundedtexttimer"></a>
### [UO.GetFoundedTextTimer](DE-API-UO-GetFoundedTextTimer)

[Journal](DE-UO-Topic-journal)

Returns the same timestamp contract as `UO.JournalTimer(index)`, but for the line stored by the most recent successful journal search/UO.Wait operation.

<a id="api-uo-gumpautotextentry"></a>
### [UO.GumpAutoTextEntry](DE-API-UO-GumpAutoTextEntry)

[Gump-Fenster](DE-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-numgumptextentry"></a>
### [UO.NumGumpTextEntry](DE-API-UO-NumGumpTextEntry)

[Gump-Fenster](DE-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-requestcontextmenu"></a>
### [UO.RequestContextMenu](DE-API-UO-RequestContextMenu)

[Menüs und Kontextmenüs](DE-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-setcontextmenuhook"></a>
### [UO.SetContextMenuHook](DE-API-UO-SetContextMenuHook)

[Menüs und Kontextmenüs](DE-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-textclear"></a>
### [UO.TextClear](DE-API-UO-TextClear)

[Client UI](DE-UO-Topic-client-ui)

Löscht ein Textfenster, das mit Injection oder dem Befehl TextOpen geöffnet wurde.

<a id="api-uo-textclose"></a>
### [UO.TextClose](DE-API-UO-TextClose)

[Client UI](DE-UO-Topic-client-ui)

Schließt ein Textfenster, das mit Injection oder dem Befehl TextOpen geöffnet wurde.

<a id="api-uo-textopen"></a>
### [UO.TextOpen](DE-API-UO-TextOpen)

[Client UI](DE-UO-Topic-client-ui)

Öffnet ein Textfenster.

<a id="api-uo-waittextentry"></a>
### [UO.WaitTextEntry](DE-API-UO-WaitTextEntry)

[Menüs und Kontextmenüs](DE-UO-Topic-menus-context-menus)

Sucht nach dem aktuell ausstehenden Texteingabedialog und antwortet darauf. Wenn es keine gibt, wird eine Falle für den nächsten eingehenden Fall gesetzt.
