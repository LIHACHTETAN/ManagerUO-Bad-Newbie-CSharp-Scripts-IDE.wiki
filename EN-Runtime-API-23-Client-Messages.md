[Українська](Runtime-API-23-Client-Messages) · [Русский](RU-Runtime-API-23-Client-Messages) · [English](EN-Runtime-API-23-Client-Messages) · [Deutsch](DE-Runtime-API-23-Client-Messages) · [Français](FR-Runtime-API-23-Client-Messages) · [Italiano](IT-Runtime-API-23-Client-Messages) · [Español](ES-Runtime-API-23-Client-Messages) · [繁體中文](ZH-TW-Runtime-API-23-Client-Messages) · [日本語](JA-Runtime-API-23-Client-Messages) · [한국어](KO-Runtime-API-23-Client-Messages)

# Runtime API — Client messages

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-bookcleartext"></a>
### [UO.BookClearText](EN-UO-Topic-books#uo-bookcleartext)

[Books](EN-UO-Topic-books)

Clears all pages of the currently open editable ClassicUO book through the same real page-update packet path used by `BookSetPageText`.

<a id="api-uo-bookgetpagetext"></a>
### [UO.BookGetPageText](EN-UO-Topic-books#uo-bookgetpagetext)

[Books](EN-UO-Topic-books)

Reads page text from the currently open `ModernBookGump` first. If no live page text is available, the C# compatibility buffer is used as a fallback.

<a id="api-uo-booksetpagetext"></a>
### [UO.BookSetPageText](EN-UO-Topic-books#uo-booksetpagetext)

[Books](EN-UO-Topic-books)

Writes a page into the currently open editable `ModernBookGump`, updates the page buffer/UI and sends `Send_BookPageData` for that page.

<a id="api-uo-booksettext"></a>
### [UO.BookSetText](EN-UO-Topic-books#uo-booksettext)

[Books](EN-UO-Topic-books)

Updates the currently open editable book rather than only storing a C#-side string. Without explicit form-feed separators, lines are divided automatically into groups of up to ten lines per page. Each affected page is updated locally and sent to the server.

<a id="api-uo-clearcontextmenu"></a>
### [UO.ClearContextMenu](EN-UO-Topic-menus-context-menus#uo-clearcontextmenu)

[Menus & Context Menus](EN-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientprintex"></a>
### [UO.ClientPrintEx](EN-UO-Topic-client-ui#uo-clientprintex)

[Client UI](EN-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getcontextmenu"></a>
### [UO.GetContextMenu](EN-UO-Topic-menus-context-menus#uo-getcontextmenu)

[Menus & Context Menus](EN-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getfoundedtext"></a>
### [UO.GetFoundedText](EN-UO-Topic-journal#uo-getfoundedtext)

[Journal](EN-UO-Topic-journal)

Returns the text of the last log line found by the search. If there is no index found, returns an empty string. This is not the same as GetJournal(0), which reads the newest line.

<a id="api-uo-getfoundedtextcolor"></a>
### [UO.GetFoundedTextColor](EN-UO-Topic-journal#uo-getfoundedtextcolor)

[Journal](EN-UO-Topic-journal)

Returns the color of the last found log line as a hex string. If no string is found, returns "0x0000".

<a id="api-uo-getfoundedtextid"></a>
### [UO.GetFoundedTextID](EN-UO-Topic-journal#uo-getfoundedtextid)

[Journal](EN-UO-Topic-journal)

Reads the pattern ID saved by the last successful journal search. For the search text `'first|second|third'`, a match on `second` returns `1`.

<a id="api-uo-getfoundedtextindex"></a>
### [UO.GetFoundedTextIndex](EN-UO-Topic-journal#uo-getfoundedtextindex)

[Journal](EN-UO-Topic-journal)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getfoundedtextserial"></a>
### [UO.GetFoundedTextSerial](EN-UO-Topic-journal#uo-getfoundedtextserial)

[Journal](EN-UO-Topic-journal)

Returns the serial source of the last found log line as a hex string. If no string is found, returns "0x00000000".

<a id="api-uo-getfoundedtexttimer"></a>
### [UO.GetFoundedTextTimer](EN-UO-Topic-journal#uo-getfoundedtexttimer)

[Journal](EN-UO-Topic-journal)

Returns the same timestamp contract as `UO.JournalTimer(index)`, but for the line stored by the most recent successful journal search/UO.Wait operation.

<a id="api-uo-gumpautotextentry"></a>
### [UO.GumpAutoTextEntry](EN-UO-Topic-gumps#uo-gumpautotextentry)

[Gump windows](EN-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-numgumptextentry"></a>
### [UO.NumGumpTextEntry](EN-UO-Topic-gumps#uo-numgumptextentry)

[Gump windows](EN-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-requestcontextmenu"></a>
### [UO.RequestContextMenu](EN-UO-Topic-menus-context-menus#uo-requestcontextmenu)

[Menus & Context Menus](EN-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-setcontextmenuhook"></a>
### [UO.SetContextMenuHook](EN-UO-Topic-menus-context-menus#uo-setcontextmenuhook)

[Menus & Context Menus](EN-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-textclear"></a>
### [UO.TextClear](EN-UO-Topic-client-ui#uo-textclear)

[Client UI](EN-UO-Topic-client-ui)

Clears a text window opened using Injection or the TextOpen command.

<a id="api-uo-textclose"></a>
### [UO.TextClose](EN-UO-Topic-client-ui#uo-textclose)

[Client UI](EN-UO-Topic-client-ui)

Closes a text window opened using Injection or the TextOpen command.

<a id="api-uo-textopen"></a>
### [UO.TextOpen](EN-UO-Topic-client-ui#uo-textopen)

[Client UI](EN-UO-Topic-client-ui)

Opens a text window.

<a id="api-uo-waittextentry"></a>
### [UO.WaitTextEntry](EN-UO-Topic-menus-context-menus#uo-waittextentry)

[Menus & Context Menus](EN-UO-Topic-menus-context-menus)

Searches for and responds to the current pending text input dialog; if there is none, it sets a trap for the next incoming one.
