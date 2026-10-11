[Українська](Runtime-API-23-Client-Messages) · [Русский](RU-Runtime-API-23-Client-Messages) · [English](EN-Runtime-API-23-Client-Messages) · [Deutsch](DE-Runtime-API-23-Client-Messages) · [Français](FR-Runtime-API-23-Client-Messages) · [Italiano](IT-Runtime-API-23-Client-Messages) · [Español](ES-Runtime-API-23-Client-Messages) · [繁體中文](ZH-TW-Runtime-API-23-Client-Messages) · [日本語](JA-Runtime-API-23-Client-Messages) · [한국어](KO-Runtime-API-23-Client-Messages)

# Runtime API — Сообщения клиента

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-bookcleartext"></a>
### [UO.BookClearText](RU-UO-Topic-books#uo-bookcleartext)

[Книги](RU-UO-Topic-books)

Clears all pages of the currently open editable ClassicUO book through the same real page-update packet path used by `BookSetPageText`.

<a id="api-uo-bookgetpagetext"></a>
### [UO.BookGetPageText](RU-UO-Topic-books#uo-bookgetpagetext)

[Книги](RU-UO-Topic-books)

Reads page text from the currently open `ModernBookGump` first. If no live page text is available, the C# compatibility buffer is used as a fallback.

<a id="api-uo-booksetpagetext"></a>
### [UO.BookSetPageText](RU-UO-Topic-books#uo-booksetpagetext)

[Книги](RU-UO-Topic-books)

Writes a page into the currently open editable `ModernBookGump`, updates the page buffer/UI and sends `Send_BookPageData` for that page.

<a id="api-uo-booksettext"></a>
### [UO.BookSetText](RU-UO-Topic-books#uo-booksettext)

[Книги](RU-UO-Topic-books)

Updates the currently open editable book rather than only storing a C#-side string. Without explicit form-feed separators, lines are divided automatically into groups of up to ten lines per page. Each affected page is updated locally and sent to the server.

<a id="api-uo-clearcontextmenu"></a>
### [UO.ClearContextMenu](RU-UO-Topic-menus-context-menus#uo-clearcontextmenu)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientprintex"></a>
### [UO.ClientPrintEx](RU-UO-Topic-client-ui#uo-clientprintex)

[Client UI](RU-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getcontextmenu"></a>
### [UO.GetContextMenu](RU-UO-Topic-menus-context-menus#uo-getcontextmenu)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getfoundedtext"></a>
### [UO.GetFoundedText](RU-UO-Topic-journal#uo-getfoundedtext)

[Journal](RU-UO-Topic-journal)

Возвращает текст последней найденной поиском строки журнала. Если найденный индекс отсутствует, возвращает пустую строку. Это не то же самое, что GetJournal(0), который читает самую новую строку.

<a id="api-uo-getfoundedtextcolor"></a>
### [UO.GetFoundedTextColor](RU-UO-Topic-journal#uo-getfoundedtextcolor)

[Journal](RU-UO-Topic-journal)

Возвращает цвет последней найденной строки журнала как hex-строку. Если найденной строки нет, возвращает "0x0000".

<a id="api-uo-getfoundedtextid"></a>
### [UO.GetFoundedTextID](RU-UO-Topic-journal#uo-getfoundedtextid)

[Journal](RU-UO-Topic-journal)

Reads the pattern ID saved by the last successful journal search. For the search text `'first|second|third'`, a match on `second` returns `1`.

<a id="api-uo-getfoundedtextindex"></a>
### [UO.GetFoundedTextIndex](RU-UO-Topic-journal#uo-getfoundedtextindex)

[Journal](RU-UO-Topic-journal)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getfoundedtextserial"></a>
### [UO.GetFoundedTextSerial](RU-UO-Topic-journal#uo-getfoundedtextserial)

[Journal](RU-UO-Topic-journal)

Возвращает serial источника последней найденной строки журнала как hex-строку. Если найденной строки нет, возвращает "0x00000000".

<a id="api-uo-getfoundedtexttimer"></a>
### [UO.GetFoundedTextTimer](RU-UO-Topic-journal#uo-getfoundedtexttimer)

[Journal](RU-UO-Topic-journal)

Returns the same timestamp contract as `UO.JournalTimer(index)`, but for the line stored by the most recent successful journal search/UO.Wait operation.

<a id="api-uo-gumpautotextentry"></a>
### [UO.GumpAutoTextEntry](RU-UO-Topic-gumps#uo-gumpautotextentry)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-numgumptextentry"></a>
### [UO.NumGumpTextEntry](RU-UO-Topic-gumps#uo-numgumptextentry)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-requestcontextmenu"></a>
### [UO.RequestContextMenu](RU-UO-Topic-menus-context-menus#uo-requestcontextmenu)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-setcontextmenuhook"></a>
### [UO.SetContextMenuHook](RU-UO-Topic-menus-context-menus#uo-setcontextmenuhook)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-textclear"></a>
### [UO.TextClear](RU-UO-Topic-client-ui#uo-textclear)

[Client UI](RU-UO-Topic-client-ui)

Очищает текстовое окно, открытое иcпользованием Injection или командой TextOpen.

<a id="api-uo-textclose"></a>
### [UO.TextClose](RU-UO-Topic-client-ui#uo-textclose)

[Client UI](RU-UO-Topic-client-ui)

Закрывает текстовое окно, открытое использованием Injection или командой TextOpen.

<a id="api-uo-textopen"></a>
### [UO.TextOpen](RU-UO-Topic-client-ui#uo-textopen)

[Client UI](RU-UO-Topic-client-ui)

Открывает текстовое окно.

<a id="api-uo-waittextentry"></a>
### [UO.WaitTextEntry](RU-UO-Topic-menus-context-menus#uo-waittextentry)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Ищет текущий ожидающий диалог ввода текста и отвечает на него; если такого нет, устанавливает ловушку на следующий входящий.
