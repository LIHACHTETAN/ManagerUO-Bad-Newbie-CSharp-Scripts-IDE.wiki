[Українська](Runtime-API-23-Client-Messages) · [Русский](RU-Runtime-API-23-Client-Messages) · [English](EN-Runtime-API-23-Client-Messages) · [Deutsch](DE-Runtime-API-23-Client-Messages) · [Français](FR-Runtime-API-23-Client-Messages) · [Italiano](IT-Runtime-API-23-Client-Messages) · [Español](ES-Runtime-API-23-Client-Messages) · [繁體中文](ZH-TW-Runtime-API-23-Client-Messages) · [日本語](JA-Runtime-API-23-Client-Messages) · [한국어](KO-Runtime-API-23-Client-Messages)

# Runtime API — Повідомлення клієнта

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-bookcleartext"></a>
### [UO.BookClearText](UO-Topic-books#uo-bookcleartext)

[Книги](UO-Topic-books)

Clears all pages of the currently open editable ClassicUO book through the same real page-update packet path used by `BookSetPageText`.

<a id="api-uo-bookgetpagetext"></a>
### [UO.BookGetPageText](UO-Topic-books#uo-bookgetpagetext)

[Книги](UO-Topic-books)

Reads page text from the currently open `ModernBookGump` first. If no live page text is available, the C# compatibility buffer is used as a fallback.

<a id="api-uo-booksetpagetext"></a>
### [UO.BookSetPageText](UO-Topic-books#uo-booksetpagetext)

[Книги](UO-Topic-books)

Writes a page into the currently open editable `ModernBookGump`, updates the page buffer/UI and sends `Send_BookPageData` for that page.

<a id="api-uo-booksettext"></a>
### [UO.BookSetText](UO-Topic-books#uo-booksettext)

[Книги](UO-Topic-books)

Updates the currently open editable book rather than only storing a C#-side string. Without explicit form-feed separators, lines are divided automatically into groups of up to ten lines per page. Each affected page is updated locally and sent to the server.

<a id="api-uo-clearcontextmenu"></a>
### [UO.ClearContextMenu](UO-Topic-menus-context-menus#uo-clearcontextmenu)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientprintex"></a>
### [UO.ClientPrintEx](UO-Topic-client-ui#uo-clientprintex)

[Client UI](UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getcontextmenu"></a>
### [UO.GetContextMenu](UO-Topic-menus-context-menus#uo-getcontextmenu)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getfoundedtext"></a>
### [UO.GetFoundedText](UO-Topic-journal#uo-getfoundedtext)

[Journal](UO-Topic-journal)

Повертає текст останнього знайденого пошуком рядка журналу. Якщо знайденого індексу немає, повертає порожній рядок. Це не те саме, що GetJournal(0), який читає найновіший рядок.

<a id="api-uo-getfoundedtextcolor"></a>
### [UO.GetFoundedTextColor](UO-Topic-journal#uo-getfoundedtextcolor)

[Journal](UO-Topic-journal)

Повертає колір останнього знайденого рядка журналу як hex-рядок. Якщо знайденого рядка немає, повертає 0x0000.

<a id="api-uo-getfoundedtextid"></a>
### [UO.GetFoundedTextID](UO-Topic-journal#uo-getfoundedtextid)

[Journal](UO-Topic-journal)

Reads the pattern ID saved by the last successful journal search. For the search text `'first|second|third'`, a match on `second` returns `1`.

<a id="api-uo-getfoundedtextindex"></a>
### [UO.GetFoundedTextIndex](UO-Topic-journal#uo-getfoundedtextindex)

[Journal](UO-Topic-journal)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getfoundedtextserial"></a>
### [UO.GetFoundedTextSerial](UO-Topic-journal#uo-getfoundedtextserial)

[Journal](UO-Topic-journal)

Повертає serial джерела останнього знайденого рядка журналу як hex-рядок. Якщо знайденого рядка немає, повертає 0x00000000.

<a id="api-uo-getfoundedtexttimer"></a>
### [UO.GetFoundedTextTimer](UO-Topic-journal#uo-getfoundedtexttimer)

[Journal](UO-Topic-journal)

Returns the same timestamp contract as `UO.JournalTimer(index)`, but for the line stored by the most recent successful journal search/UO.Wait operation.

<a id="api-uo-gumpautotextentry"></a>
### [UO.GumpAutoTextEntry](UO-Topic-gumps#uo-gumpautotextentry)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-numgumptextentry"></a>
### [UO.NumGumpTextEntry](UO-Topic-gumps#uo-numgumptextentry)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-requestcontextmenu"></a>
### [UO.RequestContextMenu](UO-Topic-menus-context-menus#uo-requestcontextmenu)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-setcontextmenuhook"></a>
### [UO.SetContextMenuHook](UO-Topic-menus-context-menus#uo-setcontextmenuhook)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-textclear"></a>
### [UO.TextClear](UO-Topic-client-ui#uo-textclear)

[Client UI](UO-Topic-client-ui)

Очищає текстове вікно, відкрите за допомогою Injection або командою TextOpen.

<a id="api-uo-textclose"></a>
### [UO.TextClose](UO-Topic-client-ui#uo-textclose)

[Client UI](UO-Topic-client-ui)

Закриває текстове вікно, відкрите за допомогою Injection або командою TextOpen.

<a id="api-uo-textopen"></a>
### [UO.TextOpen](UO-Topic-client-ui#uo-textopen)

[Client UI](UO-Topic-client-ui)

Відкриває текстове вікно.

<a id="api-uo-waittextentry"></a>
### [UO.WaitTextEntry](UO-Topic-menus-context-menus#uo-waittextentry)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Шукає поточний діалог введення тексту і відповідає на нього; якщо такого немає, встановлює пастку наступного вхідного.
