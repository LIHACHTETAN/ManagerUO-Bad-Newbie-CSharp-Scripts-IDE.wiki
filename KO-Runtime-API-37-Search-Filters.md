[Українська](Runtime-API-37-Search-Filters) · [Русский](RU-Runtime-API-37-Search-Filters) · [English](EN-Runtime-API-37-Search-Filters) · [Deutsch](DE-Runtime-API-37-Search-Filters) · [Français](FR-Runtime-API-37-Search-Filters) · [Italiano](IT-Runtime-API-37-Search-Filters) · [Español](ES-Runtime-API-37-Search-Filters) · [繁體中文](ZH-TW-Runtime-API-37-Search-Filters) · [日本語](JA-Runtime-API-37-Search-Filters) · [한국어](KO-Runtime-API-37-Search-Filters)

# 런타임 API — 검색 필터

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-addchatuserignore"></a>
### [UO.AddChatUserIgnore](KO-UO-Topic-speech-chat#uo-addchatuserignore)

[스피치&채팅](KO-UO-Topic-speech-chat)

채팅 무시 목록에 모바일 이름을 추가합니다.

<a id="api-uo-addgumpignorebyid"></a>
### [UO.AddGumpIgnoreByID](KO-UO-Topic-gumps#uo-addgumpignorebyid)

[Gump 창](KO-UO-Topic-gumps)

무시 목록에 ID gumpa를 추가합니다.

<a id="api-uo-addgumpignorebyserial"></a>
### [UO.AddGumpIgnoreBySerial](KO-UO-Topic-gumps#uo-addgumpignorebyserial)

[Gump 창](KO-UO-Topic-gumps)

무시된 항목 목록에 Gump 일련 번호를 추가합니다.

<a id="api-uo-addignorelist"></a>
### [UO.AddIgnoreList](KO-UO-Topic-search#uo-addignorelist)

[검색](KO-UO-Topic-search)

검색할 항목의 속성을 지정된 목록에 추가합니다.

<a id="api-uo-addjournalignore"></a>
### [UO.AddJournalIgnore](KO-UO-Topic-journal#uo-addjournalignore)

[Journal](KO-UO-Topic-journal)

ClassicUO 자체의 JournalManager에 대소문자를 구분하지 않는 텍스트 필터를 추가합니다.

<a id="api-uo-clearchatuserignore"></a>
### [UO.ClearChatUserIgnore](KO-UO-Topic-speech-chat#uo-clearchatuserignore)

[스피치&채팅](KO-UO-Topic-speech-chat)

수신 채팅 메시지에 대해 무시된 사용자 이름 목록( AddChatUserIgnore 을 통해 채워진 목록)을 지웁니다.

<a id="api-uo-cleargumpsignore"></a>
### [UO.ClearGumpsIgnore](KO-UO-Topic-gumps#uo-cleargumpsignore)

[Gump 창](KO-UO-Topic-gumps)

AddGumpIgnoreByID 및 AddGumpIgnoreBySerial 을 통해 추가된 모든 항목을 제거하여 무시된 검프 목록을 지웁니다.

<a id="api-uo-clearignorelist"></a>
### [UO.ClearIgnoreList](KO-UO-Topic-search#uo-clearignorelist)

[검색](KO-UO-Topic-search)

검색을 위해 지정된 무시 세트를 지웁니다.

<a id="api-uo-clearjournalignore"></a>
### [UO.ClearJournalIgnore](KO-UO-Topic-journal#uo-clearjournalignore)

[Journal](KO-UO-Topic-journal)

AddJournalIgnore 를 통해 채워진 무시된 로그 메시지 목록을 지웁니다.

<a id="api-uo-deleteignorelist"></a>
### [UO.DeleteIgnoreList](KO-UO-Topic-search#uo-deleteignorelist)

[검색](KO-UO-Topic-search)

검색에 대해 지정된 무시 집합에서 지정된 속성을 제거합니다.

<a id="api-uo-getignorelist"></a>
### [UO.GetIgnoreList](KO-UO-Topic-search-Part-2#uo-getignorelist)

[검색](KO-UO-Topic-search)

현재 무시 목록을 반환합니다( Ignore 로 채워지고 IgnoreReset 로 지워짐).

<a id="api-uo-ignore"></a>
### [UO.Ignore](KO-UO-Topic-search-Part-2#uo-ignore)

[검색](KO-UO-Topic-search)

무시 목록에 지정된 개체를 추가합니다.

<a id="api-uo-ignoreoff"></a>
### [UO.IgnoreOff](KO-UO-Topic-search-Part-2#uo-ignoreoff)

[검색](KO-UO-Topic-search)

무시 목록에서 지정된 개체를 제거하여 검색 작업에 다시 표시되도록 합니다.

<a id="api-uo-ignorereset"></a>
### [UO.IgnoreReset](KO-UO-Topic-search-Part-2#uo-ignorereset)

[검색](KO-UO-Topic-search)

전체 무시 목록을 지워 이전에 무시된 모든 개체를 검색 작업에 다시 표시합니다.

<a id="api-uo-selectignorelist"></a>
### [UO.SelectIgnoreList](KO-UO-Topic-search-Part-2#uo-selectignorelist)

[검색](KO-UO-Topic-search)

나중에 검색 기능에서 사용하기 위해 지정된 무시 목록을 선택합니다.
