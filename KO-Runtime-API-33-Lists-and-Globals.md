[Українська](Runtime-API-33-Lists-and-Globals) · [Русский](RU-Runtime-API-33-Lists-and-Globals) · [English](EN-Runtime-API-33-Lists-and-Globals) · [Deutsch](DE-Runtime-API-33-Lists-and-Globals) · [Français](FR-Runtime-API-33-Lists-and-Globals) · [Italiano](IT-Runtime-API-33-Lists-and-Globals) · [Español](ES-Runtime-API-33-Lists-and-Globals) · [繁體中文](ZH-TW-Runtime-API-33-Lists-and-Globals) · [日本語](JA-Runtime-API-33-Lists-and-Globals) · [한국어](KO-Runtime-API-33-Lists-and-Globals)

# 런타임 API — 목록 및 전역

## 공유 영구 전역 값


`UO.SetGlobal`과 `UO.GetGlobal`의 두 형식은 하나의 영구 프로세스 간 저장소를 사용합니다. 모든 Manager, Full_Client, Client 프로필의 스크립트, C# 매크로, 채팅 명령이 같은 값을 봅니다.

Manager는 `Manager/Game Manager/CSharp/globals.json`에 저장합니다. 독립 클라이언트는 인접한 `Manager` 폴더가 있으면 그것을 사용하고, 없으면 `<클라이언트 폴더>/Game Manager/CSharp/globals.json`을 사용합니다. 쓰기는 원자적이며 모든 읽기는 최신 데이터를 가져옵니다.

키는 대소문자를 구분합니다. 짧은 형식과 `(globalRegion, varName)` 형식은 같은 저장소 안에서도 다른 키입니다. 없는 키는 두 형식 모두 `"N/A"`를 반환하며 checkpoint는 다른 프로필의 새 값을 되돌리지 않습니다.


[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-clearbadlocationlist"></a>
### [UO.ClearBadLocationList](KO-UO-Topic-search#uo-clearbadlocationlist)

[검색](KO-UO-Topic-search)

SetBadLocation에 의해 저장된 모든 쌍을 삭제합니다.


<a id="api-uo-clearbadobjectlist"></a>
### [UO.ClearBadObjectList](KO-UO-Topic-search#uo-clearbadobjectlist)

[검색](KO-UO-Topic-search)

현재 런타임에서 SetBadObject에 의해 추가된 모든 type/hue/radius 규칙을 제거합니다.


<a id="api-uo-getglobal"></a>
### [UO.GetGlobal](KO-UO-Topic-profiles-configuration#uo-getglobal)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

지정된 GlobalRegion에서 전역 변수 VarName의 값을 반환합니다.

<a id="api-uo-glistclear"></a>
### [UO.GListClear](KO-UO-Topic-profiles-configuration#uo-glistclear)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

새로운 일련의 작업을 수행하기 전에 전체 임시 목록을 지웁니다.


<a id="api-uo-glistget"></a>
### [UO.GListGet](KO-UO-Topic-profiles-configuration#uo-glistget)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

규칙 또는 카운터 이름별로 임시 목록에서 값을 읽습니다.


<a id="api-uo-glistposname"></a>
### [UO.GListPosName](KO-UO-Topic-profiles-configuration#uo-glistposname)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

규칙을 열거하기 위해 위치별로 레코드 이름을 읽습니다.


<a id="api-uo-glistposvalue"></a>
### [UO.GListPosValue](KO-UO-Topic-profiles-configuration#uo-glistposvalue)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

미리 채워진 목록에서 graphic와 같은 위치별 항목 값을 읽습니다.


<a id="api-uo-glistset"></a>
### [UO.GListSet](KO-UO-Topic-profiles-configuration#uo-glistset)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

임시 목록에 명명된 값을 씁니다(예: graphic 전리품 규칙 또는 항목 처리 카운터).


<a id="api-uo-glistsize"></a>
### [UO.GListSize](KO-UO-Topic-profiles-configuration#uo-glistsize)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

비어 있는지 확인하거나 무차별 대입을 제한하기 위해 임시 목록에서 명명된 항목의 수를 계산합니다.


<a id="api-uo-partymemberslist"></a>
### [UO.PartyMembersList](KO-UO-Topic-party#uo-partymemberslist)

[파티](KO-UO-Topic-party)

Bridge는 비어 있지 않은 Party.Members 항목을 필터링하고 목록 순서대로 serial 저장합니다.


<a id="api-uo-setglobal"></a>
### [UO.SetGlobal](KO-UO-Topic-profiles-configuration#uo-setglobal)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

지정된 범위에서 전역 변수의 값을 설정합니다.


[UO.SetGlobalShared](KO-API-UO-SetGlobalShared)


[UO.GetGlobalShared](KO-API-UO-GetGlobalShared)
