[Українська](Runtime-API-23-Client-Messages) · [Русский](RU-Runtime-API-23-Client-Messages) · [English](EN-Runtime-API-23-Client-Messages) · [Deutsch](DE-Runtime-API-23-Client-Messages) · [Français](FR-Runtime-API-23-Client-Messages) · [Italiano](IT-Runtime-API-23-Client-Messages) · [Español](ES-Runtime-API-23-Client-Messages) · [繁體中文](ZH-TW-Runtime-API-23-Client-Messages) · [日本語](JA-Runtime-API-23-Client-Messages) · [한국어](KO-Runtime-API-23-Client-Messages)

# Laufzeit API – Client-Nachrichten

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-bookcleartext"></a>
### [UO.BookClearText](DE-UO-Topic-books#uo-bookcleartext)

[Bücher](DE-UO-Topic-books)

Clears all pages of the currently open editable ClassicUO book through the same real page-update packet path used by `BookSetPageText`.

<a id="api-uo-bookgetpagetext"></a>
### [UO.BookGetPageText](DE-UO-Topic-books#uo-bookgetpagetext)

[Bücher](DE-UO-Topic-books)

Reads page text from the currently open `ModernBookGump` first. If no live page text is available, the C# compatibility buffer is used as a fallback.

<a id="api-uo-booksetpagetext"></a>
### [UO.BookSetPageText](DE-UO-Topic-books#uo-booksetpagetext)

[Bücher](DE-UO-Topic-books)

Writes a page into the currently open editable `ModernBookGump`, updates the page buffer/UI and sends `Send_BookPageData` for that page.

<a id="api-uo-booksettext"></a>
### [UO.BookSetText](DE-UO-Topic-books#uo-booksettext)

[Bücher](DE-UO-Topic-books)

Updates the currently open editable book rather than only storing a C#-side string. Without explicit form-feed separators, lines are divided automatically into groups of up to ten lines per page. Each affected page is updated locally and sent to the server.

<a id="api-uo-clearcontextmenu"></a>
### [UO.ClearContextMenu](DE-UO-Topic-menus-context-menus#uo-clearcontextmenu)

[Menüs und Kontextmenüs](DE-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientprintex"></a>
### [UO.ClientPrintEx](DE-UO-Topic-client-ui#uo-clientprintex)

[Client UI](DE-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getcontextmenu"></a>
### [UO.GetContextMenu](DE-UO-Topic-menus-context-menus#uo-getcontextmenu)

[Menüs und Kontextmenüs](DE-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getfoundedtext"></a>
### [UO.GetFoundedText](DE-UO-Topic-journal#uo-getfoundedtext)

[Journal](DE-UO-Topic-journal)

Gibt den Text der letzten von der Suche gefundenen Protokollzeile zurück. Wenn kein Index gefunden wird, wird eine leere Zeichenfolge zurückgegeben. Dies ist nicht dasselbe wie GetJournal(0), das die neueste Zeile liest.

<a id="api-uo-getfoundedtextcolor"></a>
### [UO.GetFoundedTextColor](DE-UO-Topic-journal#uo-getfoundedtextcolor)

[Journal](DE-UO-Topic-journal)

Gibt die Farbe der zuletzt gefundenen Protokollzeile als Hex-String zurück. Wenn keine Zeichenfolge gefunden wird, wird „0x0000“ zurückgegeben.

<a id="api-uo-getfoundedtextid"></a>
### [UO.GetFoundedTextID](DE-UO-Topic-journal#uo-getfoundedtextid)

[Journal](DE-UO-Topic-journal)

Reads the pattern ID saved by the last successful journal search. For the search text `'first|second|third'`, a match on `second` returns `1`.

<a id="api-uo-getfoundedtextindex"></a>
### [UO.GetFoundedTextIndex](DE-UO-Topic-journal#uo-getfoundedtextindex)

[Journal](DE-UO-Topic-journal)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getfoundedtextserial"></a>
### [UO.GetFoundedTextSerial](DE-UO-Topic-journal#uo-getfoundedtextserial)

[Journal](DE-UO-Topic-journal)

Gibt die Quelle serial der letzten gefundenen Protokollzeile als Hex-String zurück. Wenn keine Zeichenfolge gefunden wird, wird „0x00000000“ zurückgegeben.

<a id="api-uo-getfoundedtexttimer"></a>
### [UO.GetFoundedTextTimer](DE-UO-Topic-journal#uo-getfoundedtexttimer)

[Journal](DE-UO-Topic-journal)

Returns the same timestamp contract as `UO.JournalTimer(index)`, but for the line stored by the most recent successful journal search/UO.Wait operation.

<a id="api-uo-gumpautotextentry"></a>
### [UO.GumpAutoTextEntry](DE-UO-Topic-gumps#uo-gumpautotextentry)

[Gump-Fenster](DE-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-numgumptextentry"></a>
### [UO.NumGumpTextEntry](DE-UO-Topic-gumps#uo-numgumptextentry)

[Gump-Fenster](DE-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-requestcontextmenu"></a>
### [UO.RequestContextMenu](DE-UO-Topic-menus-context-menus#uo-requestcontextmenu)

[Menüs und Kontextmenüs](DE-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-setcontextmenuhook"></a>
### [UO.SetContextMenuHook](DE-UO-Topic-menus-context-menus#uo-setcontextmenuhook)

[Menüs und Kontextmenüs](DE-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-textclear"></a>
### [UO.TextClear](DE-UO-Topic-client-ui#uo-textclear)

[Client UI](DE-UO-Topic-client-ui)

Löscht ein Textfenster, das mit Injection oder dem Befehl TextOpen geöffnet wurde.

<a id="api-uo-textclose"></a>
### [UO.TextClose](DE-UO-Topic-client-ui#uo-textclose)

[Client UI](DE-UO-Topic-client-ui)

Schließt ein Textfenster, das mit Injection oder dem Befehl TextOpen geöffnet wurde.

<a id="api-uo-textopen"></a>
### [UO.TextOpen](DE-UO-Topic-client-ui#uo-textopen)

[Client UI](DE-UO-Topic-client-ui)

Öffnet ein Textfenster.

<a id="api-uo-waittextentry"></a>
### [UO.WaitTextEntry](DE-UO-Topic-menus-context-menus#uo-waittextentry)

[Menüs und Kontextmenüs](DE-UO-Topic-menus-context-menus)

Sucht nach dem aktuell ausstehenden Texteingabedialog und antwortet darauf. Wenn es keine gibt, wird eine Falle für den nächsten eingehenden Fall gesetzt.
