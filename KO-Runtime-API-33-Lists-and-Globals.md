[Українська](Runtime-API-33-Lists-and-Globals) · [Русский](RU-Runtime-API-33-Lists-and-Globals) · [English](EN-Runtime-API-33-Lists-and-Globals) · [Deutsch](DE-Runtime-API-33-Lists-and-Globals) · [Français](FR-Runtime-API-33-Lists-and-Globals) · [Italiano](IT-Runtime-API-33-Lists-and-Globals) · [Español](ES-Runtime-API-33-Lists-and-Globals) · [繁體中文](ZH-TW-Runtime-API-33-Lists-and-Globals) · [日本語](JA-Runtime-API-33-Lists-and-Globals) · [한국어](KO-Runtime-API-33-Lists-and-Globals)

# 런타임 API — 목록 및 전역

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-clearbadlocationlist"></a>
### [UO.ClearBadLocationList](KO-UO-Topic-search#uo-clearbadlocationlist)

[검색](KO-UO-Topic-search)

패스파인더에서 사용하는 통과할 수 없는 지점 목록을 지웁니다.

<a id="api-uo-clearbadobjectlist"></a>
### [UO.ClearBadObjectList](KO-UO-Topic-search#uo-clearbadobjectlist)

[검색](KO-UO-Topic-search)

PathFinder에서 사용하는 통과할 수 없는 개체 목록을 지웁니다.

<a id="api-uo-getglobal"></a>
### [UO.GetGlobal](KO-UO-Topic-profiles-configuration#uo-getglobal)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

지정된 GlobalRegion에서 전역 변수 VarName의 값을 반환합니다.

<a id="api-uo-glistclear"></a>
### [UO.GListClear](KO-UO-Topic-profiles-configuration#uo-glistclear)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

지정된 런타임에 대한 이름/값 쌍의 로컬 목록을 지웁니다. 게임 컨테이너나 다른 프로세스의 전역 변수를 지우지 않습니다.

<a id="api-uo-glistget"></a>
### [UO.GListGet](KO-UO-Topic-profiles-configuration#uo-glistget)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

대소문자를 구분하지 않고 이름을 비교하여 로컬 GList에서 이름별로 값을 반환합니다. 이름이 없으면 0를 반환합니다.

<a id="api-uo-glistposname"></a>
### [UO.GListPosName](KO-UO-Topic-profiles-configuration#uo-glistposname)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

0의 인덱스에 있는 GList 요소의 이름을 반환합니다. 연결할 수 없는 인덱스는 빈 문자열을 반환합니다.

<a id="api-uo-glistposvalue"></a>
### [UO.GListPosValue](KO-UO-Topic-profiles-configuration#uo-glistposvalue)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

0의 인덱스에 있는 GList 요소의 값을 반환합니다. 연결할 수 없는 색인은 0을 반환합니다.

<a id="api-uo-glistset"></a>
### [UO.GListSet](KO-UO-Topic-profiles-configuration#uo-glistset)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

로컬 GList에 이름/값 쌍을 추가하거나 기존 이름 값을 바꿉니다. 이름 비교는 대소문자를 구분하지 않습니다.

<a id="api-uo-glistsize"></a>
### [UO.GListSize](KO-UO-Topic-profiles-configuration#uo-glistsize)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

로컬 GList의 이름/값 쌍 수를 반환합니다.

<a id="api-uo-partymemberslist"></a>
### [UO.PartyMembersList](KO-UO-Topic-party#uo-partymemberslist)

[파티](KO-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-setglobal"></a>
### [UO.SetGlobal](KO-UO-Topic-profiles-configuration#uo-setglobal)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

지정된 범위에서 전역 변수의 값을 설정합니다.
