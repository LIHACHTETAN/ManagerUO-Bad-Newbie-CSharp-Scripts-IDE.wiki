[Українська](Runtime-API-29-Items) · [Русский](RU-Runtime-API-29-Items) · [English](EN-Runtime-API-29-Items) · [Deutsch](DE-Runtime-API-29-Items) · [Français](FR-Runtime-API-29-Items) · [Italiano](IT-Runtime-API-29-Items) · [Español](ES-Runtime-API-29-Items) · [繁體中文](ZH-TW-Runtime-API-29-Items) · [日本語](JA-Runtime-API-29-Items) · [한국어](KO-Runtime-API-29-Items)

# 런타임 API - 아이템

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-addtype"></a>
### [UO.AddType](KO-UO-Topic-items#uo-addtype)

[아이템](KO-UO-Topic-items)

항목 또는 본문 그래픽 유형 mobile에 대한 친숙한 이름을 저장합니다. 예를 들어, UO.AddType("bandage", 0x0E21) 뒤에는 각 줄에 숫자 type를 반복하지 않고도 "bandage"라는 이름을 통해 bandages를 검색하거나 사용할 수 있습니다. 이는 이름 설정 → 그래픽 매핑이며, 항목을 생성하거나 특정 항목을 기억하는 것이 아닙니다(ID).


<a id="api-uo-count"></a>
### [UO.Count](KO-UO-Topic-search#uo-count)

[검색](KO-UO-Topic-search)

검색을 수행하고 찾은 항목의 단위를 요약합니다.


<a id="api-uo-countex"></a>
### [UO.CountEx](KO-UO-Topic-search#uo-countex)

[검색](KO-UO-Topic-search)

검색을 수행하고 찾은 항목의 단위를 요약합니다.


<a id="api-uo-countground"></a>
### [UO.CountGround](KO-UO-Topic-search#uo-countground)

[검색](KO-UO-Topic-search)

검색을 수행하고 찾은 항목의 단위를 요약합니다.


<a id="api-uo-deleteobject"></a>
### [UO.DeleteObject](KO-UO-Topic-items#uo-deleteobject)

[아이템](KO-UO-Topic-items)

런타임 테이블에서 저장된 개체 이름을 제거합니다.


<a id="api-uo-dragitem"></a>
### [UO.DragItem](KO-UO-Topic-items#uo-dragitem)

[아이템](KO-UO-Topic-items)

특정 항목을 선택하고 이번 런타임 동안 DropItem 동안 기억합니다.


<a id="api-uo-euo2type"></a>
### [UO.EUO2Type](KO-UO-Topic-conversion-compatibility#uo-euo2type)

[변환 및 호환성](KO-UO-Topic-conversion-compatibility)

A=0를 사용하여 기수 26의 EasyUO 리터럴 표기법을 디코딩합니다.


<a id="api-uo-getfounditems"></a>
### [UO.GetFoundItems](KO-UO-Topic-search-Part-2#uo-getfounditems)

[검색](KO-UO-Topic-search)

마지막 일반 검색 목록 ID의 복사본을 만듭니다.


<a id="api-uo-getserial"></a>
### [UO.GetSerial](KO-UO-Topic-items#uo-getserial)

[아이템](KO-UO-Topic-items)

개체 이름을 serial로 확인하고 serial 형식을 16진수 문자열로 지정합니다.


<a id="api-uo-gettype"></a>
### [UO.GetType](KO-UO-Topic-items#uo-gettype)

[아이템](KO-UO-Topic-items)

항목의 숫자 graphic 또는 문자의 body를 읽습니다.


<a id="api-uo-getwordcount"></a>
### [UO.GetWordCount](KO-UO-Topic-files-json-data#uo-getwordcount)

[파일 / JSON / 데이터](KO-UO-Topic-files-json-data)

비어 있지 않은 텍스트 필드의 수를 셉니다. 구문 분석하기 전에 좌표 수를 확인하고 목록 열거 범위를 결정할 수 있습니다.


<a id="api-uo-isobjectexists"></a>
### [UO.IsObjectExists](KO-UO-Topic-items#uo-isobjectexists)

[아이템](KO-UO-Topic-items)

클라이언트의 로컬 세계에 삭제되지 않은 개체가 있는지 확인합니다.


<a id="api-uo-lastobject"></a>
### [UO.LastObject](KO-UO-Topic-items#uo-lastobject)

[아이템](KO-UO-Topic-items)

마지막으로 사용한 객체의 serial를 읽습니다.


<a id="api-uo-linecount"></a>
### [UO.LineCount](KO-UO-Topic-journal#uo-linecount)

[Journal](KO-UO-Topic-journal)

마지막 검색에서 일치하는 행 수를 읽습니다.


<a id="api-uo-linemsgtype"></a>
### [UO.LineMsgType](KO-UO-Topic-journal#uo-linemsgtype)

[Journal](KO-UO-Topic-journal)

선택한 로그 항목의 네트워크 메시지 유형을 반환합니다.


<a id="api-uo-linetype"></a>
### [UO.LineType](KO-UO-Topic-journal#uo-linetype)

[Journal](KO-UO-Topic-journal)

선택한 로그 항목의 텍스트 카테고리를 반환합니다.


<a id="api-uo-makefakeitem"></a>
### [UO.MakeFakeItem](KO-UO-Topic-items#uo-makefakeitem)

[아이템](KO-UO-Topic-items)

로컬 클라이언트 항목만 생성하거나 수정합니다.


<a id="api-uo-receiveobjectname"></a>
### [UO.ReceiveObjectName](KO-UO-Topic-items-Part-2#uo-receiveobjectname)

[아이템](KO-UO-Topic-items)

원클릭 요청으로 객체의 이름을 요청합니다.


<a id="api-uo-setbadobject"></a>
### [UO.SetBadObject](KO-UO-Topic-search-Part-2#uo-setbadobject)

[검색](KO-UO-Topic-search)

다음 경로에서 제외하고 graphic 및 hue에 의해 선택된 로드된 세계 개체 주변의 셀 경로를 쿼리합니다.
