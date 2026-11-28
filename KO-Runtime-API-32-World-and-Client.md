[Українська](Runtime-API-32-World-and-Client) · [Русский](RU-Runtime-API-32-World-and-Client) · [English](EN-Runtime-API-32-World-and-Client) · [Deutsch](DE-Runtime-API-32-World-and-Client) · [Français](FR-Runtime-API-32-World-and-Client) · [Italiano](IT-Runtime-API-32-World-and-Client) · [Español](ES-Runtime-API-32-World-and-Client) · [繁體中文](ZH-TW-Runtime-API-32-World-and-Client) · [日本語](JA-Runtime-API-32-World-and-Client) · [한국어](KO-Runtime-API-32-World-and-Client)

# 런타임 API - 월드 및 클라이언트

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-activatehandle"></a>
### [UO.ActivateHandle](KO-UO-Topic-client-ui#uo-activatehandle)

[Client UI](KO-UO-Topic-client-ui)

Windows/SDL에 현재 클라이언트 창을 앞으로 가져오도록 요청합니다. 논쟁이나 결과가 없습니다. 이는 아이템, 스킬 또는 대상 애플리케이션이 아닌 창 명령입니다. 실제 초점은 창 시스템에 따라 다릅니다.

<a id="api-uo-getmultiallparts"></a>
### [UO.GetMultiAllParts](KO-UO-Topic-multis-houses#uo-getmultiallparts)

[다세대 및 주택](KO-UO-Topic-multis-houses)

한 집의 구성 요소에 대한 기록을 읽습니다.


<a id="api-uo-getmultipartsatposition"></a>
### [UO.GetMultiPartsAtPosition](KO-UO-Topic-multis-houses#uo-getmultipartsatposition)

[다세대 및 주택](KO-UO-Topic-multis-houses)

지정된 월드 셀에 있는 주택의 구성 요소를 읽습니다.


<a id="api-uo-getmultis"></a>
### [UO.GetMultis](KO-UO-Topic-multis-houses#uo-getmultis)

[다세대 및 주택](KO-UO-Topic-multis-houses)

클라이언트가 홈/멀티로 인식한 로드된 개체 목록입니다.


<a id="api-uo-getworldcell"></a>
### [UO.GetWorldCell](KO-UO-Topic-world-geometry#uo-getworldcell)

[세계 및 기하학](KO-UO-Topic-world-geometry)

선택한 지역에 확장된 지상 기록, 지상 기록, 로드된 월드 아이템을 읽습니다.


<a id="api-uo-getworlditems"></a>
### [UO.GetWorldItems](KO-UO-Topic-search-Part-2#uo-getworlditems)

[검색](KO-UO-Topic-search)

월드 아이템 또는 선택한 컨테이너의 배열 ID을 반환합니다.


<a id="api-uo-isworldcellpassable"></a>
### [UO.IsWorldCellPassable](KO-UO-Topic-world-geometry-Part-2#uo-isworldcellpassable)

[세계 및 기하학](KO-UO-Topic-world-geometry)

인접한 월드 셀로의 전환 하나를 확인하고 높이와 함께 통과 가능한 플래그를 반환합니다.


<a id="api-uo-useworldobject"></a>
### [UO.UseWorldObject](KO-UO-Topic-items-Part-2#uo-useworldobject)

[아이템](KO-UO-Topic-items)

serialOrName부터 GetObject까지 활성화하고 UseObject를 호출합니다. 문자열 이름은 이름 graphic/type이 아닌 개체 별칭입니다.
