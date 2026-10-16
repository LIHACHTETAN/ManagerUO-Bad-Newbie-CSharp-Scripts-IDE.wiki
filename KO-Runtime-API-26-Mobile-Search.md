[Українська](Runtime-API-26-Mobile-Search) · [Русский](RU-Runtime-API-26-Mobile-Search) · [English](EN-Runtime-API-26-Mobile-Search) · [Deutsch](DE-Runtime-API-26-Mobile-Search) · [Français](FR-Runtime-API-26-Mobile-Search) · [Italiano](IT-Runtime-API-26-Mobile-Search) · [Español](ES-Runtime-API-26-Mobile-Search) · [繁體中文](ZH-TW-Runtime-API-26-Mobile-Search) · [日本語](JA-Runtime-API-26-Mobile-Search) · [한국어](KO-Runtime-API-26-Mobile-Search)

# 런타임 API - 문자 검색

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-findbynotoriety"></a>
### [UO.FindByNotoriety](KO-UO-Topic-search#uo-findbynotoriety)

[검색](KO-UO-Topic-search)

지정된 악명 상태 중 하나와 가장 가까운 다른 문자/NPC를 찾습니다. 먼저 적, 아군 또는 관찰된 대상을 선택한 다음 공격할지 아니면 따라갈지 별도로 결정해야 할 때 유용합니다.


<a id="api-uo-findmobile"></a>
### [UO.FindMobile](KO-UO-Topic-search-Part-2#uo-findmobile)

결합 문자열 필터를 사용하여 가장 가까운 로드된 캐릭터/생물을 찾습니다. 플레이어 자신은 제외됩니다.

상태/범위/수직/방향/종류 필터가 점점 더 좁아지는 ClassicUO 모바일 검색이 로드되었습니다. 인수가 없는 형식은 'all'로 설정된 모든 필터와 동일합니다. 일치하는 mobile가 없으면 선택한 mobile serial 또는 0를 반환합니다.
