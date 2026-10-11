[Українська](Runtime-API-23-Client-Messages) · [Русский](RU-Runtime-API-23-Client-Messages) · [English](EN-Runtime-API-23-Client-Messages) · [Deutsch](DE-Runtime-API-23-Client-Messages) · [Français](FR-Runtime-API-23-Client-Messages) · [Italiano](IT-Runtime-API-23-Client-Messages) · [Español](ES-Runtime-API-23-Client-Messages) · [繁體中文](ZH-TW-Runtime-API-23-Client-Messages) · [日本語](JA-Runtime-API-23-Client-Messages) · [한국어](KO-Runtime-API-23-Client-Messages)

# Runtime API: messaggi client

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-bookcleartext"></a>
### [UO.BookClearText](IT-UO-Topic-books#uo-bookcleartext)

[Libri](IT-UO-Topic-books)

Clears all pages of the currently open editable ClassicUO book through the same real page-update packet path used by `BookSetPageText`.

<a id="api-uo-bookgetpagetext"></a>
### [UO.BookGetPageText](IT-UO-Topic-books#uo-bookgetpagetext)

[Libri](IT-UO-Topic-books)

Reads page text from the currently open `ModernBookGump` first. If no live page text is available, the C# compatibility buffer is used as a fallback.

<a id="api-uo-booksetpagetext"></a>
### [UO.BookSetPageText](IT-UO-Topic-books#uo-booksetpagetext)

[Libri](IT-UO-Topic-books)

Writes a page into the currently open editable `ModernBookGump`, updates the page buffer/UI and sends `Send_BookPageData` for that page.

<a id="api-uo-booksettext"></a>
### [UO.BookSetText](IT-UO-Topic-books#uo-booksettext)

[Libri](IT-UO-Topic-books)

Updates the currently open editable book rather than only storing a C#-side string. Without explicit form-feed separators, lines are divided automatically into groups of up to ten lines per page. Each affected page is updated locally and sent to the server.

<a id="api-uo-clearcontextmenu"></a>
### [UO.ClearContextMenu](IT-UO-Topic-menus-context-menus#uo-clearcontextmenu)

[Menu e menu contestuali](IT-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientprintex"></a>
### [UO.ClientPrintEx](IT-UO-Topic-client-ui#uo-clientprintex)

[Client UI](IT-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getcontextmenu"></a>
### [UO.GetContextMenu](IT-UO-Topic-menus-context-menus#uo-getcontextmenu)

[Menu e menu contestuali](IT-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getfoundedtext"></a>
### [UO.GetFoundedText](IT-UO-Topic-journal#uo-getfoundedtext)

[Journal](IT-UO-Topic-journal)

Restituisce il testo dell'ultima riga di log trovata dalla ricerca. Se non viene trovato alcun indice, restituisce una stringa vuota. Questo non è lo stesso di GetJournal(0), che legge la riga più recente.

<a id="api-uo-getfoundedtextcolor"></a>
### [UO.GetFoundedTextColor](IT-UO-Topic-journal#uo-getfoundedtextcolor)

[Journal](IT-UO-Topic-journal)

Restituisce il colore dell'ultima riga di registro trovata come stringa esadecimale. Se non viene trovata alcuna stringa, restituisce "0x0000".

<a id="api-uo-getfoundedtextid"></a>
### [UO.GetFoundedTextID](IT-UO-Topic-journal#uo-getfoundedtextid)

[Journal](IT-UO-Topic-journal)

Reads the pattern ID saved by the last successful journal search. For the search text `'first|second|third'`, a match on `second` returns `1`.

<a id="api-uo-getfoundedtextindex"></a>
### [UO.GetFoundedTextIndex](IT-UO-Topic-journal#uo-getfoundedtextindex)

[Journal](IT-UO-Topic-journal)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getfoundedtextserial"></a>
### [UO.GetFoundedTextSerial](IT-UO-Topic-journal#uo-getfoundedtextserial)

[Journal](IT-UO-Topic-journal)

Restituisce l'origine serial dell'ultima riga di registro trovata come stringa esadecimale. Se non viene trovata alcuna stringa, restituisce "0x00000000".

<a id="api-uo-getfoundedtexttimer"></a>
### [UO.GetFoundedTextTimer](IT-UO-Topic-journal#uo-getfoundedtexttimer)

[Journal](IT-UO-Topic-journal)

Returns the same timestamp contract as `UO.JournalTimer(index)`, but for the line stored by the most recent successful journal search/UO.Wait operation.

<a id="api-uo-gumpautotextentry"></a>
### [UO.GumpAutoTextEntry](IT-UO-Topic-gumps#uo-gumpautotextentry)

[Finestre Gump](IT-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-numgumptextentry"></a>
### [UO.NumGumpTextEntry](IT-UO-Topic-gumps#uo-numgumptextentry)

[Finestre Gump](IT-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-requestcontextmenu"></a>
### [UO.RequestContextMenu](IT-UO-Topic-menus-context-menus#uo-requestcontextmenu)

[Menu e menu contestuali](IT-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-setcontextmenuhook"></a>
### [UO.SetContextMenuHook](IT-UO-Topic-menus-context-menus#uo-setcontextmenuhook)

[Menu e menu contestuali](IT-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-textclear"></a>
### [UO.TextClear](IT-UO-Topic-client-ui#uo-textclear)

[Client UI](IT-UO-Topic-client-ui)

Cancella una finestra di testo aperta utilizzando Injection o il comando TextOpen.

<a id="api-uo-textclose"></a>
### [UO.TextClose](IT-UO-Topic-client-ui#uo-textclose)

[Client UI](IT-UO-Topic-client-ui)

Chiude una finestra di testo aperta utilizzando Injection o il comando TextOpen.

<a id="api-uo-textopen"></a>
### [UO.TextOpen](IT-UO-Topic-client-ui#uo-textopen)

[Client UI](IT-UO-Topic-client-ui)

Apre una finestra di testo.

<a id="api-uo-waittextentry"></a>
### [UO.WaitTextEntry](IT-UO-Topic-menus-context-menus#uo-waittextentry)

[Menu e menu contestuali](IT-UO-Topic-menus-context-menus)

Cerca e risponde alla finestra di dialogo di immissione del testo in sospeso corrente; se non ce n'è, crea una trappola per il successivo in arrivo.
