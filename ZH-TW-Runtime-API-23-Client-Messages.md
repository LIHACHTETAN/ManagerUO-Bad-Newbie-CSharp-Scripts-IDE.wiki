[Українська](Runtime-API-23-Client-Messages) · [Русский](RU-Runtime-API-23-Client-Messages) · [English](EN-Runtime-API-23-Client-Messages) · [Deutsch](DE-Runtime-API-23-Client-Messages) · [Français](FR-Runtime-API-23-Client-Messages) · [Italiano](IT-Runtime-API-23-Client-Messages) · [Español](ES-Runtime-API-23-Client-Messages) · [繁體中文](ZH-TW-Runtime-API-23-Client-Messages) · [日本語](JA-Runtime-API-23-Client-Messages) · [한국어](KO-Runtime-API-23-Client-Messages)

# 運行時 API — 客戶端訊息

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-bookcleartext"></a>
### [UO.BookClearText](ZH-TW-API-UO-BookClearText)

[書籍](ZH-TW-UO-Topic-books)

Clears all pages of the currently open editable ClassicUO book through the same real page-update packet path used by `BookSetPageText`.

<a id="api-uo-bookgetpagetext"></a>
### [UO.BookGetPageText](ZH-TW-API-UO-BookGetPageText)

[書籍](ZH-TW-UO-Topic-books)

Reads page text from the currently open `ModernBookGump` first. If no live page text is available, the C# compatibility buffer is used as a fallback.

<a id="api-uo-booksetpagetext"></a>
### [UO.BookSetPageText](ZH-TW-API-UO-BookSetPageText)

[書籍](ZH-TW-UO-Topic-books)

Writes a page into the currently open editable `ModernBookGump`, updates the page buffer/UI and sends `Send_BookPageData` for that page.

<a id="api-uo-booksettext"></a>
### [UO.BookSetText](ZH-TW-API-UO-BookSetText)

[書籍](ZH-TW-UO-Topic-books)

Updates the currently open editable book rather than only storing a C#-side string. Without explicit form-feed separators, lines are divided automatically into groups of up to ten lines per page. Each affected page is updated locally and sent to the server.

<a id="api-uo-clearcontextmenu"></a>
### [UO.ClearContextMenu](ZH-TW-API-UO-ClearContextMenu)

[選單與上下文選單](ZH-TW-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientprintex"></a>
### [UO.ClientPrintEx](ZH-TW-API-UO-ClientPrintEx)

[Client UI](ZH-TW-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getcontextmenu"></a>
### [UO.GetContextMenu](ZH-TW-API-UO-GetContextMenu)

[選單與上下文選單](ZH-TW-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getfoundedtext"></a>
### [UO.GetFoundedText](ZH-TW-API-UO-GetFoundedText)

[Journal](ZH-TW-UO-Topic-journal)

傳回搜尋找到的最後一個日誌行的文字。如果沒有找到索引，則傳回空字串。這與 GetJournal(0) ​​不同，後者讀取最新行。

<a id="api-uo-getfoundedtextcolor"></a>
### [UO.GetFoundedTextColor](ZH-TW-API-UO-GetFoundedTextColor)

[Journal](ZH-TW-UO-Topic-journal)

以十六進位字串形式傳回最後找到的日誌行的顏色。如果沒有找到字串，則傳回“0x0000”。

<a id="api-uo-getfoundedtextid"></a>
### [UO.GetFoundedTextID](ZH-TW-API-UO-GetFoundedTextID)

[Journal](ZH-TW-UO-Topic-journal)

Reads the pattern ID saved by the last successful journal search. For the search text `'first|second|third'`, a match on `second` returns `1`.

<a id="api-uo-getfoundedtextindex"></a>
### [UO.GetFoundedTextIndex](ZH-TW-API-UO-GetFoundedTextIndex)

[Journal](ZH-TW-UO-Topic-journal)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getfoundedtextserial"></a>
### [UO.GetFoundedTextSerial](ZH-TW-API-UO-GetFoundedTextSerial)

[Journal](ZH-TW-UO-Topic-journal)

以十六進位字串形式傳回找到的最後一個日誌行的來源 serial。如果沒有找到字串，則傳回“0x00000000”。

<a id="api-uo-getfoundedtexttimer"></a>
### [UO.GetFoundedTextTimer](ZH-TW-API-UO-GetFoundedTextTimer)

[Journal](ZH-TW-UO-Topic-journal)

Returns the same timestamp contract as `UO.JournalTimer(index)`, but for the line stored by the most recent successful journal search/UO.Wait operation.

<a id="api-uo-gumpautotextentry"></a>
### [UO.GumpAutoTextEntry](ZH-TW-API-UO-GumpAutoTextEntry)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-numgumptextentry"></a>
### [UO.NumGumpTextEntry](ZH-TW-API-UO-NumGumpTextEntry)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-requestcontextmenu"></a>
### [UO.RequestContextMenu](ZH-TW-API-UO-RequestContextMenu)

[選單與上下文選單](ZH-TW-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-setcontextmenuhook"></a>
### [UO.SetContextMenuHook](ZH-TW-API-UO-SetContextMenuHook)

[選單與上下文選單](ZH-TW-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-textclear"></a>
### [UO.TextClear](ZH-TW-API-UO-TextClear)

[Client UI](ZH-TW-UO-Topic-client-ui)

清除使用注入或TextOpen指令開啟的文字視窗。

<a id="api-uo-textclose"></a>
### [UO.TextClose](ZH-TW-API-UO-TextClose)

[Client UI](ZH-TW-UO-Topic-client-ui)

關閉使用注入或TextOpen指令開啟的文字視窗。

<a id="api-uo-textopen"></a>
### [UO.TextOpen](ZH-TW-API-UO-TextOpen)

[Client UI](ZH-TW-UO-Topic-client-ui)

開啟一個文字視窗。

<a id="api-uo-waittextentry"></a>
### [UO.WaitTextEntry](ZH-TW-API-UO-WaitTextEntry)

[選單與上下文選單](ZH-TW-UO-Topic-menus-context-menus)

搜尋並回應目前待處理的文字輸入對話方塊；如果沒有，它就會為下一個傳入的陷阱設置陷阱。
