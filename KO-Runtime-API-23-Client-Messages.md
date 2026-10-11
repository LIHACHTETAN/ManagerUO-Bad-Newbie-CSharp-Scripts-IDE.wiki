[Українська](Runtime-API-23-Client-Messages) · [Русский](RU-Runtime-API-23-Client-Messages) · [English](EN-Runtime-API-23-Client-Messages) · [Deutsch](DE-Runtime-API-23-Client-Messages) · [Français](FR-Runtime-API-23-Client-Messages) · [Italiano](IT-Runtime-API-23-Client-Messages) · [Español](ES-Runtime-API-23-Client-Messages) · [繁體中文](ZH-TW-Runtime-API-23-Client-Messages) · [日本語](JA-Runtime-API-23-Client-Messages) · [한국어](KO-Runtime-API-23-Client-Messages)

# 런타임 API — 클라이언트 메시지

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-bookcleartext"></a>
### [UO.BookClearText](KO-API-UO-BookClearText)

[도서](KO-UO-Topic-books)

Clears all pages of the currently open editable ClassicUO book through the same real page-update packet path used by `BookSetPageText`.

<a id="api-uo-bookgetpagetext"></a>
### [UO.BookGetPageText](KO-API-UO-BookGetPageText)

[도서](KO-UO-Topic-books)

Reads page text from the currently open `ModernBookGump` first. If no live page text is available, the C# compatibility buffer is used as a fallback.

<a id="api-uo-booksetpagetext"></a>
### [UO.BookSetPageText](KO-API-UO-BookSetPageText)

[도서](KO-UO-Topic-books)

Writes a page into the currently open editable `ModernBookGump`, updates the page buffer/UI and sends `Send_BookPageData` for that page.

<a id="api-uo-booksettext"></a>
### [UO.BookSetText](KO-API-UO-BookSetText)

[도서](KO-UO-Topic-books)

Updates the currently open editable book rather than only storing a C#-side string. Without explicit form-feed separators, lines are divided automatically into groups of up to ten lines per page. Each affected page is updated locally and sent to the server.

<a id="api-uo-clearcontextmenu"></a>
### [UO.ClearContextMenu](KO-API-UO-ClearContextMenu)

[메뉴 및 컨텍스트 메뉴](KO-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientprintex"></a>
### [UO.ClientPrintEx](KO-API-UO-ClientPrintEx)

[Client UI](KO-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getcontextmenu"></a>
### [UO.GetContextMenu](KO-API-UO-GetContextMenu)

[메뉴 및 컨텍스트 메뉴](KO-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getfoundedtext"></a>
### [UO.GetFoundedText](KO-API-UO-GetFoundedText)

[Journal](KO-UO-Topic-journal)

검색으로 찾은 마지막 로그 줄의 텍스트를 반환합니다. 인덱스가 없으면 빈 문자열을 반환합니다. 이는 최신 줄을 읽는 GetJournal(0)와는 다릅니다.

<a id="api-uo-getfoundedtextcolor"></a>
### [UO.GetFoundedTextColor](KO-API-UO-GetFoundedTextColor)

[Journal](KO-UO-Topic-journal)

마지막으로 발견된 로그 줄의 색상을 16진수 문자열로 반환합니다. 문자열이 없으면 "0x0000"를 반환합니다.

<a id="api-uo-getfoundedtextid"></a>
### [UO.GetFoundedTextID](KO-API-UO-GetFoundedTextID)

[Journal](KO-UO-Topic-journal)

Reads the pattern ID saved by the last successful journal search. For the search text `'first|second|third'`, a match on `second` returns `1`.

<a id="api-uo-getfoundedtextindex"></a>
### [UO.GetFoundedTextIndex](KO-API-UO-GetFoundedTextIndex)

[Journal](KO-UO-Topic-journal)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getfoundedtextserial"></a>
### [UO.GetFoundedTextSerial](KO-API-UO-GetFoundedTextSerial)

[Journal](KO-UO-Topic-journal)

발견된 마지막 로그 줄의 소스 serial를 16진수 문자열로 반환합니다. 문자열이 없으면 "0x00000000"를 반환합니다.

<a id="api-uo-getfoundedtexttimer"></a>
### [UO.GetFoundedTextTimer](KO-API-UO-GetFoundedTextTimer)

[Journal](KO-UO-Topic-journal)

Returns the same timestamp contract as `UO.JournalTimer(index)`, but for the line stored by the most recent successful journal search/UO.Wait operation.

<a id="api-uo-gumpautotextentry"></a>
### [UO.GumpAutoTextEntry](KO-API-UO-GumpAutoTextEntry)

[Gump 창](KO-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-numgumptextentry"></a>
### [UO.NumGumpTextEntry](KO-API-UO-NumGumpTextEntry)

[Gump 창](KO-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-requestcontextmenu"></a>
### [UO.RequestContextMenu](KO-API-UO-RequestContextMenu)

[메뉴 및 컨텍스트 메뉴](KO-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-setcontextmenuhook"></a>
### [UO.SetContextMenuHook](KO-API-UO-SetContextMenuHook)

[메뉴 및 컨텍스트 메뉴](KO-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-textclear"></a>
### [UO.TextClear](KO-API-UO-TextClear)

[Client UI](KO-UO-Topic-client-ui)

주입 또는 TextOpen 명령을 사용하여 열린 텍스트 창을 지웁니다.

<a id="api-uo-textclose"></a>
### [UO.TextClose](KO-API-UO-TextClose)

[Client UI](KO-UO-Topic-client-ui)

주입 또는 TextOpen 명령을 사용하여 열린 텍스트 창을 닫습니다.

<a id="api-uo-textopen"></a>
### [UO.TextOpen](KO-API-UO-TextOpen)

[Client UI](KO-UO-Topic-client-ui)

텍스트 창을 엽니다.

<a id="api-uo-waittextentry"></a>
### [UO.WaitTextEntry](KO-API-UO-WaitTextEntry)

[메뉴 및 컨텍스트 메뉴](KO-UO-Topic-menus-context-menus)

현재 보류 중인 텍스트 입력 대화 상자를 검색하고 응답합니다. 아무것도 없으면 다음 들어오는 항목에 대한 트랩을 설정합니다.
