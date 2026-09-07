# Runtime API — Сообщения клиента

**Версия 51.0.1 · Символов: 29**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-getcontextmenu"></a>
### [GetContextMenu](API-GetContextMenu)

Reads or updates the current client UI/Gump state through the registered Yoko/ClassicUO UI route.

<a id="api-getfoundedtext"></a>
### [GetFoundedText](API-GetFoundedText)

Возвращает текст последней найденной поиском строки журнала. Если найденный индекс отсутствует, возвращает пустую строку. Это не то же самое, что GetJournal(0), который читает самую новую строку.

<a id="api-getfoundedtextcolor"></a>
### [GetFoundedTextColor](API-GetFoundedTextColor)

Возвращает цвет последней найденной строки журнала как hex-строку. Если найденной строки нет, возвращает "0x0000".

<a id="api-getfoundedtextid"></a>
### [GetFoundedTextID](API-GetFoundedTextID)

Reads the pattern ID saved by the last successful journal search. For the search text `'first|second|third'`, a match on `second` returns `1`.

<a id="api-getfoundedtextindex"></a>
### [GetFoundedTextIndex](API-GetFoundedTextIndex)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-getfoundedtextserial"></a>
### [GetFoundedTextSerial](API-GetFoundedTextSerial)

Возвращает serial источника последней найденной строки журнала как hex-строку. Если найденной строки нет, возвращает "0x00000000".

<a id="api-getfoundedtexttimer"></a>
### [GetFoundedTextTimer](API-GetFoundedTextTimer)

Returns the same timestamp contract as `UO.JournalTimer(index)`, but for the line stored by the most recent successful journal search/wait operation.

<a id="api-messagebox"></a>
### [messagebox](API-messagebox)

Печатает строку через клиентский bridge. messagebox является совместимым именем message и не открывает модальный диалог.

<a id="api-uo-bookcleartext"></a>
### [UO.BookClearText](API-UO-BookClearText)

Clears all pages of the currently open editable ClassicUO book through the same real page-update packet path used by `BookSetPageText`.

<a id="api-uo-bookgetpagetext"></a>
### [UO.BookGetPageText](API-UO-BookGetPageText)

Reads page text from the currently open `ModernBookGump` first. If no live page text is available, the Yoko compatibility buffer is used as a fallback.

<a id="api-uo-booksetpagetext"></a>
### [UO.BookSetPageText](API-UO-BookSetPageText)

Writes a page into the currently open editable `ModernBookGump`, updates the page buffer/UI and sends `Send_BookPageData` for that page.

<a id="api-uo-booksettext"></a>
### [UO.BookSetText](API-UO-BookSetText)

Updates the currently open editable book rather than only storing a Yoko-side string. Without explicit form-feed separators, lines are divided automatically into groups of up to ten lines per page. Each affected page is updated locally and sent to the server.

<a id="api-uo-clearcontextmenu"></a>
### [UO.ClearContextMenu](API-UO-ClearContextMenu)

Reads or updates the current client UI/Gump state through the registered Yoko/ClassicUO UI route.

<a id="api-uo-clientprintex"></a>
### [UO.ClientPrintEx](API-UO-ClientPrintEx)

Reads or updates the current client UI/Gump state through the registered Yoko/ClassicUO UI route.

<a id="api-uo-getcontextmenu"></a>
### [UO.GetContextMenu](API-UO-GetContextMenu)

Reads or updates the current client UI/Gump state through the registered Yoko/ClassicUO UI route.

<a id="api-uo-getfoundedtext"></a>
### [UO.GetFoundedText](API-UO-GetFoundedText)

Возвращает текст последней найденной поиском строки журнала. Если найденный индекс отсутствует, возвращает пустую строку. Это не то же самое, что GetJournal(0), который читает самую новую строку.

<a id="api-uo-getfoundedtextcolor"></a>
### [UO.GetFoundedTextColor](API-UO-GetFoundedTextColor)

Возвращает цвет последней найденной строки журнала как hex-строку. Если найденной строки нет, возвращает "0x0000".

<a id="api-uo-getfoundedtextid"></a>
### [UO.GetFoundedTextID](API-UO-GetFoundedTextID)

Reads the pattern ID saved by the last successful journal search. For the search text `'first|second|third'`, a match on `second` returns `1`.

<a id="api-uo-getfoundedtextindex"></a>
### [UO.GetFoundedTextIndex](API-UO-GetFoundedTextIndex)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getfoundedtextserial"></a>
### [UO.GetFoundedTextSerial](API-UO-GetFoundedTextSerial)

Возвращает serial источника последней найденной строки журнала как hex-строку. Если найденной строки нет, возвращает "0x00000000".

<a id="api-uo-getfoundedtexttimer"></a>
### [UO.GetFoundedTextTimer](API-UO-GetFoundedTextTimer)

Returns the same timestamp contract as `UO.JournalTimer(index)`, but for the line stored by the most recent successful journal search/wait operation.

<a id="api-uo-gumpautotextentry"></a>
### [UO.GumpAutoTextEntry](API-UO-GumpAutoTextEntry)

Reads or updates the current client UI/Gump state through the registered Yoko/ClassicUO UI route.

<a id="api-uo-numgumptextentry"></a>
### [UO.NumGumpTextEntry](API-UO-NumGumpTextEntry)

Reads or updates the current client UI/Gump state through the registered Yoko/ClassicUO UI route.

<a id="api-uo-requestcontextmenu"></a>
### [UO.RequestContextMenu](API-UO-RequestContextMenu)

Reads or updates the current client UI/Gump state through the registered Yoko/ClassicUO UI route.

<a id="api-uo-setcontextmenuhook"></a>
### [UO.SetContextMenuHook](API-UO-SetContextMenuHook)

Reads or updates the current client UI/Gump state through the registered Yoko/ClassicUO UI route.

<a id="api-uo-textclear"></a>
### [UO.TextClear](API-UO-TextClear)

Очищает текстовое окно, открытое иcпользованием Injection или командой TextOpen.

<a id="api-uo-textclose"></a>
### [UO.TextClose](API-UO-TextClose)

Закрывает текстовое окно, открытое использованием Injection или командой TextOpen.

<a id="api-uo-textopen"></a>
### [UO.TextOpen](API-UO-TextOpen)

Открывает текстовое окно.

<a id="api-uo-waittextentry"></a>
### [UO.WaitTextEntry](API-UO-WaitTextEntry)

Ищет текущий ожидающий диалог ввода текста и отвечает на него; если такого нет, устанавливает ловушку на следующий входящий.
