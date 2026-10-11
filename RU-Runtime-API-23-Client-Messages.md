[Українська](Runtime-API-23-Client-Messages) · [Русский](RU-Runtime-API-23-Client-Messages) · [English](EN-Runtime-API-23-Client-Messages) · [Deutsch](DE-Runtime-API-23-Client-Messages) · [Français](FR-Runtime-API-23-Client-Messages) · [Italiano](IT-Runtime-API-23-Client-Messages) · [Español](ES-Runtime-API-23-Client-Messages) · [繁體中文](ZH-TW-Runtime-API-23-Client-Messages) · [日本語](JA-Runtime-API-23-Client-Messages) · [한국어](KO-Runtime-API-23-Client-Messages)

# Runtime API — Сообщения клиента

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-bookcleartext"></a>
### [UO.BookClearText](RU-API-UO-BookClearText)

[Книги](RU-UO-Topic-books)

Clears all pages of the currently open editable ClassicUO book through the same real page-update packet path used by `BookSetPageText`.

<a id="api-uo-bookgetpagetext"></a>
### [UO.BookGetPageText](RU-API-UO-BookGetPageText)

[Книги](RU-UO-Topic-books)

Reads page text from the currently open `ModernBookGump` first. If no live page text is available, the C# compatibility buffer is used as a fallback.

<a id="api-uo-booksetpagetext"></a>
### [UO.BookSetPageText](RU-API-UO-BookSetPageText)

[Книги](RU-UO-Topic-books)

Writes a page into the currently open editable `ModernBookGump`, updates the page buffer/UI and sends `Send_BookPageData` for that page.

<a id="api-uo-booksettext"></a>
### [UO.BookSetText](RU-API-UO-BookSetText)

[Книги](RU-UO-Topic-books)

Updates the currently open editable book rather than only storing a C#-side string. Without explicit form-feed separators, lines are divided automatically into groups of up to ten lines per page. Each affected page is updated locally and sent to the server.

<a id="api-uo-clearcontextmenu"></a>
### [UO.ClearContextMenu](RU-API-UO-ClearContextMenu)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientprintex"></a>
### [UO.ClientPrintEx](RU-API-UO-ClientPrintEx)

[Client UI](RU-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getcontextmenu"></a>
### [UO.GetContextMenu](RU-API-UO-GetContextMenu)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getfoundedtext"></a>
### [UO.GetFoundedText](RU-API-UO-GetFoundedText)

[Journal](RU-UO-Topic-journal)

Возвращает текст последней найденной поиском строки журнала. Если найденный индекс отсутствует, возвращает пустую строку. Это не то же самое, что GetJournal(0), который читает самую новую строку.

<a id="api-uo-getfoundedtextcolor"></a>
### [UO.GetFoundedTextColor](RU-API-UO-GetFoundedTextColor)

[Journal](RU-UO-Topic-journal)

Возвращает цвет последней найденной строки журнала как hex-строку. Если найденной строки нет, возвращает "0x0000".

<a id="api-uo-getfoundedtextid"></a>
### [UO.GetFoundedTextID](RU-API-UO-GetFoundedTextID)

[Journal](RU-UO-Topic-journal)

Reads the pattern ID saved by the last successful journal search. For the search text `'first|second|third'`, a match on `second` returns `1`.

<a id="api-uo-getfoundedtextindex"></a>
### [UO.GetFoundedTextIndex](RU-API-UO-GetFoundedTextIndex)

[Journal](RU-UO-Topic-journal)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getfoundedtextserial"></a>
### [UO.GetFoundedTextSerial](RU-API-UO-GetFoundedTextSerial)

[Journal](RU-UO-Topic-journal)

Возвращает serial источника последней найденной строки журнала как hex-строку. Если найденной строки нет, возвращает "0x00000000".

<a id="api-uo-getfoundedtexttimer"></a>
### [UO.GetFoundedTextTimer](RU-API-UO-GetFoundedTextTimer)

[Journal](RU-UO-Topic-journal)

Returns the same timestamp contract as `UO.JournalTimer(index)`, but for the line stored by the most recent successful journal search/UO.Wait operation.

<a id="api-uo-gumpautotextentry"></a>
### [UO.GumpAutoTextEntry](RU-API-UO-GumpAutoTextEntry)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-numgumptextentry"></a>
### [UO.NumGumpTextEntry](RU-API-UO-NumGumpTextEntry)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-requestcontextmenu"></a>
### [UO.RequestContextMenu](RU-API-UO-RequestContextMenu)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-setcontextmenuhook"></a>
### [UO.SetContextMenuHook](RU-API-UO-SetContextMenuHook)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-textclear"></a>
### [UO.TextClear](RU-API-UO-TextClear)

[Client UI](RU-UO-Topic-client-ui)

Очищает текстовое окно, открытое иcпользованием Injection или командой TextOpen.

<a id="api-uo-textclose"></a>
### [UO.TextClose](RU-API-UO-TextClose)

[Client UI](RU-UO-Topic-client-ui)

Закрывает текстовое окно, открытое использованием Injection или командой TextOpen.

<a id="api-uo-textopen"></a>
### [UO.TextOpen](RU-API-UO-TextOpen)

[Client UI](RU-UO-Topic-client-ui)

Открывает текстовое окно.

<a id="api-uo-waittextentry"></a>
### [UO.WaitTextEntry](RU-API-UO-WaitTextEntry)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Ищет текущий ожидающий диалог ввода текста и отвечает на него; если такого нет, устанавливает ловушку на следующий входящий.
