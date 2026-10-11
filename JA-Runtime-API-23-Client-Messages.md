[Українська](Runtime-API-23-Client-Messages) · [Русский](RU-Runtime-API-23-Client-Messages) · [English](EN-Runtime-API-23-Client-Messages) · [Deutsch](DE-Runtime-API-23-Client-Messages) · [Français](FR-Runtime-API-23-Client-Messages) · [Italiano](IT-Runtime-API-23-Client-Messages) · [Español](ES-Runtime-API-23-Client-Messages) · [繁體中文](ZH-TW-Runtime-API-23-Client-Messages) · [日本語](JA-Runtime-API-23-Client-Messages) · [한국어](KO-Runtime-API-23-Client-Messages)

# ランタイム API — クライアント メッセージ

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-bookcleartext"></a>
### [UO.BookClearText](JA-UO-Topic-books#uo-bookcleartext)

[書籍](JA-UO-Topic-books)

Clears all pages of the currently open editable ClassicUO book through the same real page-update packet path used by `BookSetPageText`.

<a id="api-uo-bookgetpagetext"></a>
### [UO.BookGetPageText](JA-UO-Topic-books#uo-bookgetpagetext)

[書籍](JA-UO-Topic-books)

Reads page text from the currently open `ModernBookGump` first. If no live page text is available, the C# compatibility buffer is used as a fallback.

<a id="api-uo-booksetpagetext"></a>
### [UO.BookSetPageText](JA-UO-Topic-books#uo-booksetpagetext)

[書籍](JA-UO-Topic-books)

Writes a page into the currently open editable `ModernBookGump`, updates the page buffer/UI and sends `Send_BookPageData` for that page.

<a id="api-uo-booksettext"></a>
### [UO.BookSetText](JA-UO-Topic-books#uo-booksettext)

[書籍](JA-UO-Topic-books)

Updates the currently open editable book rather than only storing a C#-side string. Without explicit form-feed separators, lines are divided automatically into groups of up to ten lines per page. Each affected page is updated locally and sent to the server.

<a id="api-uo-clearcontextmenu"></a>
### [UO.ClearContextMenu](JA-UO-Topic-menus-context-menus#uo-clearcontextmenu)

[メニューとコンテキストメニュー](JA-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientprintex"></a>
### [UO.ClientPrintEx](JA-UO-Topic-client-ui#uo-clientprintex)

[Client UI](JA-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getcontextmenu"></a>
### [UO.GetContextMenu](JA-UO-Topic-menus-context-menus#uo-getcontextmenu)

[メニューとコンテキストメニュー](JA-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getfoundedtext"></a>
### [UO.GetFoundedText](JA-UO-Topic-journal#uo-getfoundedtext)

[Journal](JA-UO-Topic-journal)

検索で見つかった最後のログ行のテキストを返します。インデックスが見つからない場合は、空の文字列を返します。これは、最新の行を読み取る GetJournal(0) ​​とは異なります。

<a id="api-uo-getfoundedtextcolor"></a>
### [UO.GetFoundedTextColor](JA-UO-Topic-journal#uo-getfoundedtextcolor)

[Journal](JA-UO-Topic-journal)

最後に見つかったログ行の色を 16 進文字列として返します。文字列が見つからない場合は、「0x0000」を返します。

<a id="api-uo-getfoundedtextid"></a>
### [UO.GetFoundedTextID](JA-UO-Topic-journal#uo-getfoundedtextid)

[Journal](JA-UO-Topic-journal)

Reads the pattern ID saved by the last successful journal search. For the search text `'first|second|third'`, a match on `second` returns `1`.

<a id="api-uo-getfoundedtextindex"></a>
### [UO.GetFoundedTextIndex](JA-UO-Topic-journal#uo-getfoundedtextindex)

[Journal](JA-UO-Topic-journal)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getfoundedtextserial"></a>
### [UO.GetFoundedTextSerial](JA-UO-Topic-journal#uo-getfoundedtextserial)

[Journal](JA-UO-Topic-journal)

見つかった最後のログ行のソース serial を 16 進文字列として返します。文字列が見つからない場合は、「0x00000000」を返します。

<a id="api-uo-getfoundedtexttimer"></a>
### [UO.GetFoundedTextTimer](JA-UO-Topic-journal#uo-getfoundedtexttimer)

[Journal](JA-UO-Topic-journal)

Returns the same timestamp contract as `UO.JournalTimer(index)`, but for the line stored by the most recent successful journal search/UO.Wait operation.

<a id="api-uo-gumpautotextentry"></a>
### [UO.GumpAutoTextEntry](JA-UO-Topic-gumps#uo-gumpautotextentry)

[Gump ウィンドウ](JA-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-numgumptextentry"></a>
### [UO.NumGumpTextEntry](JA-UO-Topic-gumps#uo-numgumptextentry)

[Gump ウィンドウ](JA-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-requestcontextmenu"></a>
### [UO.RequestContextMenu](JA-UO-Topic-menus-context-menus#uo-requestcontextmenu)

[メニューとコンテキストメニュー](JA-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-setcontextmenuhook"></a>
### [UO.SetContextMenuHook](JA-UO-Topic-menus-context-menus#uo-setcontextmenuhook)

[メニューとコンテキストメニュー](JA-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-textclear"></a>
### [UO.TextClear](JA-UO-Topic-client-ui#uo-textclear)

[Client UI](JA-UO-Topic-client-ui)

インジェクションまたはTextOpen コマンドを使用して開いたテキスト ウィンドウをクリアします。

<a id="api-uo-textclose"></a>
### [UO.TextClose](JA-UO-Topic-client-ui#uo-textclose)

[Client UI](JA-UO-Topic-client-ui)

インジェクションまたはTextOpen コマンドを使用して開いたテキスト ウィンドウを閉じます。

<a id="api-uo-textopen"></a>
### [UO.TextOpen](JA-UO-Topic-client-ui#uo-textopen)

[Client UI](JA-UO-Topic-client-ui)

テキストウィンドウを開きます。

<a id="api-uo-waittextentry"></a>
### [UO.WaitTextEntry](JA-UO-Topic-menus-context-menus#uo-waittextentry)

[メニューとコンテキストメニュー](JA-UO-Topic-menus-context-menus)

現在保留中のテキスト入力ダイアログを検索して応答します。何もない場合は、次に受信するトラップに対してトラップを設定します。
