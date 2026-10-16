[Українська](Runtime-API-27-Item-Search) · [Русский](RU-Runtime-API-27-Item-Search) · [English](EN-Runtime-API-27-Item-Search) · [Deutsch](DE-Runtime-API-27-Item-Search) · [Français](FR-Runtime-API-27-Item-Search) · [Italiano](IT-Runtime-API-27-Item-Search) · [Español](ES-Runtime-API-27-Item-Search) · [繁體中文](ZH-TW-Runtime-API-27-Item-Search) · [日本語](JA-Runtime-API-27-Item-Search) · [한국어](KO-Runtime-API-27-Item-Search)

# 런타임 API - 숨겨진 개체

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-addfindlist"></a>
### [UO.AddFindList](KO-UO-Topic-search#uo-addfindlist)

[검색](KO-UO-Topic-search)

UO.FindList의 명명된 집합에 type/hue 규칙을 추가합니다. 이 세트를 사용하면 여러 유형의 개체 또는 모바일을 반복적으로 검색할 수 있으며 추가된 순서에 따라 유형의 우선순위를 설정할 수 있습니다.


<a id="api-uo-clearfindlist"></a>
### [UO.ClearFindList](KO-UO-Topic-search#uo-clearfindlist)

[검색](KO-UO-Topic-search)

현재 런타임의 명명된 검색 세트 하나 또는 모든 세트 AddFindList의 정의를 제거합니다. 규칙이 쌓이는 것을 방지하기 위해 필터를 재구성하기 전에 사용됩니다.


<a id="api-uo-deletefindlist"></a>
### [UO.DeleteFindList](KO-UO-Topic-search#uo-deletefindlist)

[검색](KO-UO-Topic-search)

지정된 목록, list/type 또는 list/type/color 접두사와 일치하는 모든 정의를 제거합니다. 설정된 규칙의 나머지 부분을 유지하면서 한 가지 유형의 항목 또는 특정 hue를 제거할 수 있습니다.


<a id="api-uo-findanytype"></a>
### [UO.FindAnyType](KO-UO-Topic-search#uo-findanytype)

[검색](KO-UO-Topic-search)

주어진 graphic 몸체 중 하나와 가장 가까운 로드된 mobile를 찾습니다. 특정 유형의 생물을 검색하는 데 사용됩니다. 이 팀은 상자나 땅에 있는 아이템을 찾지 않습니다. FindType/FindList가 필요합니다.


<a id="api-uo-findatcoord"></a>
### [UO.FindAtCoord](KO-UO-Topic-search#uo-findatcoord)

[검색](KO-UO-Topic-search)

현재 지도의 정확한 X/Y 타일 하나에서 로드된 세계 객체를 검색합니다.


<a id="api-uo-findcount"></a>
### [UO.FindCount](KO-UO-Topic-search#uo-findcount)

[검색](KO-UO-Topic-search)

ID가 전달되면 지정된 스택에 있는 1의 개수를 읽습니다. 인수가 없는 형식은 마지막 검색의 개체 수라는 별도의 의미를 유지합니다.


<a id="api-uo-findfullquantity"></a>
### [UO.FindFullQuantity](KO-UO-Topic-search#uo-findfullquantity)

[검색](KO-UO-Topic-search)

마지막 검색 스냅샷의 총 단위 수를 읽습니다.


<a id="api-uo-findlist"></a>
### [UO.FindList](KO-UO-Topic-search#uo-findlist)

[검색](KO-UO-Topic-search)

여러 type/hue에서 다운로드한 항목이나 모바일을 검색합니다. 첫 번째 serial를 문자열로 반환하고 FindItem, FindCount 및 GetFoundItems에 대해 정렬된 전체 결과를 저장합니다.


<a id="api-uo-findman"></a>
### [UO.FindMan](KO-UO-Topic-search-Part-2#uo-findman)

[검색](KO-UO-Topic-search)

악명, 거리, 키, 신체 및 hue를 기준으로 serial를 찾습니다. 자동 공격 없이 대상을 미리 선택하는 데 사용됩니다.


<a id="api-uo-findnotoriety"></a>
### [UO.FindNotoriety](KO-UO-Topic-search-Part-2#uo-findnotoriety)

[검색](KO-UO-Topic-search)

또 다른 mobile를 하나씩 body/type 찾아 악명을 허용합니다. 올바른 태도를 지닌 특정 성격이 필요할 때 적합합니다. 고급 모양을 사용하면 반경, 높이 및 hue를 제한할 수 있습니다. 이것은 공격이 아닌 개체 선택일 뿐입니다.


<a id="api-uo-findquantity"></a>
### [UO.FindQuantity](KO-UO-Topic-search-Part-2#uo-findquantity)

[검색](KO-UO-Topic-search)

첫 번째 검색 결과에서 현재 수량을 읽습니다.


<a id="api-uo-findtype"></a>
### [UO.FindType](KO-UO-Topic-search-Part-2#uo-findtype)

[검색](KO-UO-Topic-search)

클라이언트가 이미 다운로드한 아이템과 캐릭터를 검색합니다. 종류, 색상, 용기, 거리, 추가 필터로 검색할 수 있습니다. 결과는 선택한 개체의 16진수 문자열 serial입니다. 빈 문자열은 일치 항목이 없음을 의미합니다. 이 명령 자체는 컨테이너를 열지 않고, 아이템을 집지 않으며, 발견된 대상을 공격하지 않습니다.


<a id="api-uo-findtypeex"></a>
### [UO.FindTypeEx](KO-UO-Topic-search-Part-2#uo-findtypeex)

[검색](KO-UO-Topic-search)

컨테이너나 지면에서 하나의 그래픽과 색상을 검색하고 찾은 하나를 반환합니다 ID.


<a id="api-uo-findvertical"></a>
### [UO.FindVertical](KO-UO-Topic-search-Part-2#uo-findvertical)

[검색](KO-UO-Topic-search)

기본 검색에서 허용되는 높이 차이를 읽거나 수정합니다.


<a id="api-uo-getfindedlist"></a>
### [UO.GetFindedList](KO-UO-Topic-search-Part-2#uo-getfindedlist)

[검색](KO-UO-Topic-search)

마지막 일반 검색 목록 ID의 복사본을 만듭니다.


<a id="api-uo-infofindlist"></a>
### [UO.InfoFindList](KO-UO-Topic-search-Part-2#uo-infofindlist)

[검색](KO-UO-Topic-search)

|로 구분된 로컬 목록 AddFindList의 내용을 인쇄합니다. 숨겨진 개체 검색을 시작하지 않습니다.
