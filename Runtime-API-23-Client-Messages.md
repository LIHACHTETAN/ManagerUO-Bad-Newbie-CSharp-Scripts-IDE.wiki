# Runtime API — Сообщения клиента

**Символов: 21**

[Новые тематические разделы](UO-API-by-Topic) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-uo-bookcleartext"></a>
### [UO.BookClearText](API-UO-BookClearText)

[Books](UO-Topic-books)

Clears all pages of the currently open editable ClassicUO book through the same real page-update packet path used by `BookSetPageText`.

<a id="api-uo-bookgetpagetext"></a>
### [UO.BookGetPageText](API-UO-BookGetPageText)

[Books](UO-Topic-books)

Reads page text from the currently open `ModernBookGump` first. If no live page text is available, the Basic compatibility buffer is used as a fallback.

<a id="api-uo-booksetpagetext"></a>
### [UO.BookSetPageText](API-UO-BookSetPageText)

[Books](UO-Topic-books)

Writes a page into the currently open editable `ModernBookGump`, updates the page buffer/UI and sends `Send_BookPageData` for that page.

<a id="api-uo-booksettext"></a>
### [UO.BookSetText](API-UO-BookSetText)

[Books](UO-Topic-books)

Updates the currently open editable book rather than only storing a Basic-side string. Without explicit form-feed separators, lines are divided automatically into groups of up to ten lines per page. Each affected page is updated locally and sent to the server.

<a id="api-uo-clearcontextmenu"></a>
### [UO.ClearContextMenu](API-UO-ClearContextMenu)

[Menus & Context Menus](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-clientprintex"></a>
### [UO.ClientPrintEx](API-UO-ClientPrintEx)

[Client UI](UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-getcontextmenu"></a>
### [UO.GetContextMenu](API-UO-GetContextMenu)

[Menus & Context Menus](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-getfoundedtext"></a>
### [UO.GetFoundedText](API-UO-GetFoundedText)

[Journal](UO-Topic-journal)

Возвращает текст последней найденной поиском строки журнала. Если найденный индекс отсутствует, возвращает пустую строку. Это не то же самое, что GetJournal(0), который читает самую новую строку.

<a id="api-uo-getfoundedtextcolor"></a>
### [UO.GetFoundedTextColor](API-UO-GetFoundedTextColor)

[Journal](UO-Topic-journal)

Возвращает цвет последней найденной строки журнала как hex-строку. Если найденной строки нет, возвращает "0x0000".

<a id="api-uo-getfoundedtextid"></a>
### [UO.GetFoundedTextID](API-UO-GetFoundedTextID)

[Journal](UO-Topic-journal)

Reads the pattern ID saved by the last successful journal search. For the search text `'first|second|third'`, a match on `second` returns `1`.

<a id="api-uo-getfoundedtextindex"></a>
### [UO.GetFoundedTextIndex](API-UO-GetFoundedTextIndex)

[Journal](UO-Topic-journal)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getfoundedtextserial"></a>
### [UO.GetFoundedTextSerial](API-UO-GetFoundedTextSerial)

[Journal](UO-Topic-journal)

Возвращает serial источника последней найденной строки журнала как hex-строку. Если найденной строки нет, возвращает "0x00000000".

<a id="api-uo-getfoundedtexttimer"></a>
### [UO.GetFoundedTextTimer](API-UO-GetFoundedTextTimer)

[Journal](UO-Topic-journal)

Returns the same timestamp contract as `UO.JournalTimer(index)`, but for the line stored by the most recent successful journal search/wait operation.

<a id="api-uo-gumpautotextentry"></a>
### [UO.GumpAutoTextEntry](API-UO-GumpAutoTextEntry)

[Gumps](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-numgumptextentry"></a>
### [UO.NumGumpTextEntry](API-UO-NumGumpTextEntry)

[Gumps](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-requestcontextmenu"></a>
### [UO.RequestContextMenu](API-UO-RequestContextMenu)

[Menus & Context Menus](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-setcontextmenuhook"></a>
### [UO.SetContextMenuHook](API-UO-SetContextMenuHook)

[Menus & Context Menus](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-textclear"></a>
### [UO.TextClear](API-UO-TextClear)

[Client UI](UO-Topic-client-ui)

Очищает текстовое окно, открытое иcпользованием Injection или командой TextOpen.

<a id="api-uo-textclose"></a>
### [UO.TextClose](API-UO-TextClose)

[Client UI](UO-Topic-client-ui)

Закрывает текстовое окно, открытое использованием Injection или командой TextOpen.

<a id="api-uo-textopen"></a>
### [UO.TextOpen](API-UO-TextOpen)

[Client UI](UO-Topic-client-ui)

Открывает текстовое окно.

<a id="api-uo-waittextentry"></a>
### [UO.WaitTextEntry](API-UO-WaitTextEntry)

[Menus & Context Menus](UO-Topic-menus-context-menus)

Ищет текущий ожидающий диалог ввода текста и отвечает на него; если такого нет, устанавливает ловушку на следующий входящий.
