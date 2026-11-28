[Українська](Runtime-API-37-Search-Filters) · [Русский](RU-Runtime-API-37-Search-Filters) · [English](EN-Runtime-API-37-Search-Filters) · [Deutsch](DE-Runtime-API-37-Search-Filters) · [Français](FR-Runtime-API-37-Search-Filters) · [Italiano](IT-Runtime-API-37-Search-Filters) · [Español](ES-Runtime-API-37-Search-Filters) · [繁體中文](ZH-TW-Runtime-API-37-Search-Filters) · [日本語](JA-Runtime-API-37-Search-Filters) · [한국어](KO-Runtime-API-37-Search-Filters)

# 런타임 API — 검색 필터

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-addchatuserignore"></a>
### [UO.AddChatUserIgnore](KO-UO-Topic-speech-chat#uo-addchatuserignore)

[스피치&채팅](KO-UO-Topic-speech-chat)

로컬 로그 메시지 필터링 목록에 보낸 사람의 이름을 추가합니다. 필터는 이 클라이언트에서 작동하며 서버에 요청을 보내지 않습니다.


<a id="api-uo-addgumpignorebyid"></a>
### [UO.AddGumpIgnoreByID](KO-UO-Topic-gumps#uo-addgumpignorebyid)

[Gump 창](KO-UO-Topic-gumps)

`UO.GetGumpInfo`에서 사용하는 로컬 예외 목록에 숫자 ID gump를 추가합니다.


<a id="api-uo-addgumpignorebyserial"></a>
### [UO.AddGumpIgnoreBySerial](KO-UO-Topic-gumps#uo-addgumpignorebyserial)

[Gump 창](KO-UO-Topic-gumps)

`UO.GetGumpInfo`에서 사용하는 로컬 예외 목록에 serial gump를 추가합니다.


<a id="api-uo-addignorelist"></a>
### [UO.AddIgnoreList](KO-UO-Topic-search#uo-addignorelist)

[검색](KO-UO-Topic-search)

검색 시 건너뛰어야 하는 항목의 명명된 세트를 준비합니다. 예를 들어 금색을 선택하지 않거나 특정 색상의 항목을 선택하지 마세요. 규칙은 type 및 hue로 지정되므로 나중에 나타나는 개체를 포함하여 모든 적합한 개체에 적용됩니다. 설정 후 SelectIgnoreList를 통해 다이얼링을 활성화하세요.


<a id="api-uo-addjournalignore"></a>
### [UO.AddJournalIgnore](KO-UO-Topic-journal#uo-addjournalignore)

[Journal](KO-UO-Topic-journal)

ClassicUO 게임 로그 항목에 대한 로컬 텍스트 필터를 추가합니다.


<a id="api-uo-clearchatuserignore"></a>
### [UO.ClearChatUserIgnore](KO-UO-Topic-speech-chat#uo-clearchatuserignore)

[스피치&채팅](KO-UO-Topic-speech-chat)

대소문자를 구분하지 않는 모든 보낸 사람 이름 필터 JournalManager를 제거합니다.


<a id="api-uo-cleargumpsignore"></a>
### [UO.ClearGumpsIgnore](KO-UO-Topic-gumps#uo-cleargumpsignore)

[Gump 창](KO-UO-Topic-gumps)

무시된 gump ID 및 gump serial 런타임 세트를 모두 지웁니다.


<a id="api-uo-clearignorelist"></a>
### [UO.ClearIgnoreList](KO-UO-Topic-search#uo-clearignorelist)

[검색](KO-UO-Topic-search)

검색 예외를 재설정합니다. 이름 포함 - 단 하나의 세트 type/hue. 인수 없음 - 모든 명명된 집합과 Ignore를 통해 추가된 모든 serial. 깨끗한 규칙으로 새로운 정렬을 시작하는 것이 유용합니다.


<a id="api-uo-clearjournalignore"></a>
### [UO.ClearJournalIgnore](KO-UO-Topic-journal#uo-clearjournalignore)

[Journal](KO-UO-Topic-journal)

모든 텍스트 필터 JournalManager를 제거합니다.


<a id="api-uo-deleteignorelist"></a>
### [UO.DeleteIgnoreList](KO-UO-Topic-search#uo-deleteignorelist)

[검색](KO-UO-Topic-search)

전체 명명된 필터 또는 그 안에 있는 선택된 규칙을 제거합니다. 다른 예외는 유지하면서 특정 type 또는 hue를 검색에 다시 허용해야 할 때 사용하세요.


<a id="api-uo-getignorelist"></a>
### [UO.GetIgnoreList](KO-UO-Topic-search-Part-2#uo-getignorelist)

[검색](KO-UO-Topic-search)

Ignore를 통해 serial 필터에 추가된 특정 ID을 보여줍니다. 이미 처리되어 재검색에서 제외된 항목을 확인하는데 도움이 됩니다. AddIgnoreList의 명명된 규칙 type/hue은 이 배열에 포함되지 않습니다.


<a id="api-uo-ignore"></a>
### [UO.Ignore](KO-UO-Topic-search-Part-2#uo-ignore)

[검색](KO-UO-Topic-search)

일반 검색 무시 목록에서 serial를 추가하거나 제거합니다.


<a id="api-uo-ignoreoff"></a>
### [UO.IgnoreOff](KO-UO-Topic-search-Part-2#uo-ignoreoff)

[검색](KO-UO-Topic-search)

일반 무시 목록에서 하나의 serial을 제거합니다.


<a id="api-uo-ignorereset"></a>
### [UO.IgnoreReset](KO-UO-Topic-search-Part-2#uo-ignorereset)

[검색](KO-UO-Topic-search)

무시된 serial의 일반 목록을 지웁니다.


<a id="api-uo-selectignorelist"></a>
### [UO.SelectIgnoreList](KO-UO-Topic-search-Part-2#uo-selectignorelist)

[검색](KO-UO-Topic-search)

활성 명명된 검색 필터를 토글합니다. 저장된 규칙을 삭제하지 않고 마이닝, 정렬 및 타겟팅 간의 예외 집합을 변경하는 것이 유용합니다. 이 명령은 검색 자체를 수행하지 않습니다.
