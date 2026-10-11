[Українська](Runtime-API-23-Client-Messages) · [Русский](RU-Runtime-API-23-Client-Messages) · [English](EN-Runtime-API-23-Client-Messages) · [Deutsch](DE-Runtime-API-23-Client-Messages) · [Français](FR-Runtime-API-23-Client-Messages) · [Italiano](IT-Runtime-API-23-Client-Messages) · [Español](ES-Runtime-API-23-Client-Messages) · [繁體中文](ZH-TW-Runtime-API-23-Client-Messages) · [日本語](JA-Runtime-API-23-Client-Messages) · [한국어](KO-Runtime-API-23-Client-Messages)

# Runtime API: messaggi client

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-bookcleartext"></a>
### [UO.BookClearText](IT-API-UO-BookClearText)

[Libri](IT-UO-Topic-books)

Clears all pages of the currently open editable ClassicUO book through the same real page-update packet path used by `BookSetPageText`.

<a id="api-uo-bookgetpagetext"></a>
### [UO.BookGetPageText](IT-API-UO-BookGetPageText)

[Libri](IT-UO-Topic-books)

Reads page text from the currently open `ModernBookGump` first. If no live page text is available, the C# compatibility buffer is used as a fallback.

<a id="api-uo-booksetpagetext"></a>
### [UO.BookSetPageText](IT-API-UO-BookSetPageText)

[Libri](IT-UO-Topic-books)

Writes a page into the currently open editable `ModernBookGump`, updates the page buffer/UI and sends `Send_BookPageData` for that page.

<a id="api-uo-booksettext"></a>
### [UO.BookSetText](IT-API-UO-BookSetText)

[Libri](IT-UO-Topic-books)

Updates the currently open editable book rather than only storing a C#-side string. Without explicit form-feed separators, lines are divided automatically into groups of up to ten lines per page. Each affected page is updated locally and sent to the server.

<a id="api-uo-clearcontextmenu"></a>
### [UO.ClearContextMenu](IT-API-UO-ClearContextMenu)

[Menu e menu contestuali](IT-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientprintex"></a>
### [UO.ClientPrintEx](IT-API-UO-ClientPrintEx)

[Client UI](IT-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getcontextmenu"></a>
### [UO.GetContextMenu](IT-API-UO-GetContextMenu)

[Menu e menu contestuali](IT-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getfoundedtext"></a>
### [UO.GetFoundedText](IT-API-UO-GetFoundedText)

[Journal](IT-UO-Topic-journal)

Restituisce il testo dell'ultima riga di log trovata dalla ricerca. Se non viene trovato alcun indice, restituisce una stringa vuota. Questo non è lo stesso di GetJournal(0), che legge la riga più recente.

<a id="api-uo-getfoundedtextcolor"></a>
### [UO.GetFoundedTextColor](IT-API-UO-GetFoundedTextColor)

[Journal](IT-UO-Topic-journal)

Restituisce il colore dell'ultima riga di registro trovata come stringa esadecimale. Se non viene trovata alcuna stringa, restituisce "0x0000".

<a id="api-uo-getfoundedtextid"></a>
### [UO.GetFoundedTextID](IT-API-UO-GetFoundedTextID)

[Journal](IT-UO-Topic-journal)

Reads the pattern ID saved by the last successful journal search. For the search text `'first|second|third'`, a match on `second` returns `1`.

<a id="api-uo-getfoundedtextindex"></a>
### [UO.GetFoundedTextIndex](IT-API-UO-GetFoundedTextIndex)

[Journal](IT-UO-Topic-journal)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getfoundedtextserial"></a>
### [UO.GetFoundedTextSerial](IT-API-UO-GetFoundedTextSerial)

[Journal](IT-UO-Topic-journal)

Restituisce l'origine serial dell'ultima riga di registro trovata come stringa esadecimale. Se non viene trovata alcuna stringa, restituisce "0x00000000".

<a id="api-uo-getfoundedtexttimer"></a>
### [UO.GetFoundedTextTimer](IT-API-UO-GetFoundedTextTimer)

[Journal](IT-UO-Topic-journal)

Returns the same timestamp contract as `UO.JournalTimer(index)`, but for the line stored by the most recent successful journal search/UO.Wait operation.

<a id="api-uo-gumpautotextentry"></a>
### [UO.GumpAutoTextEntry](IT-API-UO-GumpAutoTextEntry)

[Finestre Gump](IT-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-numgumptextentry"></a>
### [UO.NumGumpTextEntry](IT-API-UO-NumGumpTextEntry)

[Finestre Gump](IT-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-requestcontextmenu"></a>
### [UO.RequestContextMenu](IT-API-UO-RequestContextMenu)

[Menu e menu contestuali](IT-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-setcontextmenuhook"></a>
### [UO.SetContextMenuHook](IT-API-UO-SetContextMenuHook)

[Menu e menu contestuali](IT-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-textclear"></a>
### [UO.TextClear](IT-API-UO-TextClear)

[Client UI](IT-UO-Topic-client-ui)

Cancella una finestra di testo aperta utilizzando Injection o il comando TextOpen.

<a id="api-uo-textclose"></a>
### [UO.TextClose](IT-API-UO-TextClose)

[Client UI](IT-UO-Topic-client-ui)

Chiude una finestra di testo aperta utilizzando Injection o il comando TextOpen.

<a id="api-uo-textopen"></a>
### [UO.TextOpen](IT-API-UO-TextOpen)

[Client UI](IT-UO-Topic-client-ui)

Apre una finestra di testo.

<a id="api-uo-waittextentry"></a>
### [UO.WaitTextEntry](IT-API-UO-WaitTextEntry)

[Menu e menu contestuali](IT-UO-Topic-menus-context-menus)

Cerca e risponde alla finestra di dialogo di immissione del testo in sospeso corrente; se non ce n'è, crea una trappola per il successivo in arrivo.
