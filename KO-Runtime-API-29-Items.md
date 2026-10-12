[Українська](Runtime-API-29-Items) · [Русский](RU-Runtime-API-29-Items) · [English](EN-Runtime-API-29-Items) · [Deutsch](DE-Runtime-API-29-Items) · [Français](FR-Runtime-API-29-Items) · [Italiano](IT-Runtime-API-29-Items) · [Español](ES-Runtime-API-29-Items) · [繁體中文](ZH-TW-Runtime-API-29-Items) · [日本語](JA-Runtime-API-29-Items) · [한국어](KO-Runtime-API-29-Items)

# 런타임 API - 아이템

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-addtype"></a>
### [UO.AddType](KO-UO-Topic-items#uo-addtype)

[아이템](KO-UO-Topic-items)

유형 목록은 개체 유형 탭에 있습니다.

<a id="api-uo-count"></a>
### [UO.Count](KO-UO-Topic-search#uo-count)

[검색](KO-UO-Topic-search)

캐릭터의 배낭에서 ObjType 유형의 항목을 검색하고(최상위 레벨만, 하위 컨테이너 없음) 스택을 포함한 총 개수를 반환합니다( FindFullQuantity ).

<a id="api-uo-countex"></a>
### [UO.CountEx](KO-UO-Topic-search#uo-countex)

[검색](KO-UO-Topic-search)

지정된 컨테이너(최상위 수준만, 하위 컨테이너 없음)에서 유형이 ObjType이고 색상이 Color인 항목을 검색하고 스택( FindFullQuantity )을 포함한 총 개수를 반환합니다.

<a id="api-uo-countground"></a>
### [UO.CountGround](KO-UO-Topic-search#uo-countground)

[검색](KO-UO-Topic-search)

지상에 있는 ObjType 유형의 아이템을 검색하고 스택( FindFullQuantity )을 포함한 총 개수를 반환합니다.

<a id="api-uo-deleteobject"></a>
### [UO.DeleteObject](KO-UO-Topic-items#uo-deleteobject)

[아이템](KO-UO-Topic-items)

런타임 테이블에서 저장된 개체 이름을 제거합니다. 게임 세계에서 아이템을 제거하지 않습니다. 이름이 없으면 이를 보고합니다.

<a id="api-uo-dragitem"></a>
### [UO.DragItem](KO-UO-Topic-items#uo-dragitem)

[아이템](KO-UO-Topic-items)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-euo2type"></a>
### [UO.EUO2Type](KO-UO-Topic-conversion-compatibility#uo-euo2type)

[변환 및 호환성](KO-UO-Topic-conversion-compatibility)

문자 항목 EasyUO를 숫자 식별자로 디코딩합니다. 두 명령 모두 DecodeEasyUoId를 사용합니다. 결과는 16진수 문자열이 아닌 int입니다.

<a id="api-uo-getfounditems"></a>
### [UO.GetFoundItems](KO-UO-Topic-search-Part-2#uo-getfounditems)

[검색](KO-UO-Topic-search)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getserial"></a>
### [UO.GetSerial](KO-UO-Topic-items#uo-getserial)

[아이템](KO-UO-Topic-items)

개체 매개변수(기본적으로 플레이어 캐릭터) - 시리즈를 반환합니다.

<a id="api-uo-gettype"></a>
### [UO.GetType](KO-UO-Topic-items#uo-gettype)

[아이템](KO-UO-Topic-items)

지정된 ObjID를 가진 객체의 아트 유형(art ID)을 반환합니다.

<a id="api-uo-getwordcount"></a>
### [UO.GetWordCount](KO-UO-Topic-files-json-data#uo-getwordcount)

[파일 / JSON / 데이터](KO-UO-Topic-files-json-data)

문자열에서 비어 있지 않은 부분의 수를 반환합니다. 구분 기호가 없으면 구분 기호는 공백 문자입니다. 명시적으로 지정된 비어 있지 않은 문자열이 정확한 구분 기호로 사용됩니다.

<a id="api-uo-isobjectexists"></a>
### [UO.IsObjectExists](KO-UO-Topic-items#uo-isobjectexists)

[아이템](KO-UO-Topic-items)

지정된 ID를 가진 객체가 로컬 객체 캐시에 있으면 true를 반환하고, 그렇지 않으면 false를 반환합니다.

<a id="api-uo-lastobject"></a>
### [UO.LastObject](KO-UO-Topic-items#uo-lastobject)

[아이템](KO-UO-Topic-items)

UseObject, UseType 또는 유사한 방법을 통해 사용된 마지막 객체의 일련번호(ID)를 반환합니다.

<a id="api-uo-linecount"></a>
### [UO.LineCount](KO-UO-Topic-journal#uo-linecount)

[Journal](KO-UO-Topic-journal)

InJournal 또는 InJournalBetweenTimes 에 대한 마지막 호출에서 찾은 일치 항목 수를 반환합니다.

<a id="api-uo-linemsgtype"></a>
### [UO.LineMsgType](KO-UO-Topic-journal#uo-linemsgtype)

[Journal](KO-UO-Topic-journal)

발견된 마지막 로그 항목의 메시지 유형을 반환합니다.

<a id="api-uo-linetype"></a>
### [UO.LineType](KO-UO-Topic-journal#uo-linetype)

[Journal](KO-UO-Topic-journal)

발견된 마지막 로그 항목의 유형 코드를 반환합니다.

<a id="api-uo-makefakeitem"></a>
### [UO.MakeFakeItem](KO-UO-Topic-items#uo-makefakeitem)

[아이템](KO-UO-Topic-items)

Creates or updates a **local client-side ground `Item`** through the ClassicUO `World` item collection. The item is made drawable, receives the requested graphic/hue/count and world coordinates, and uses the current player's Z coordinate. When `serial=0`, C# allocates a free local item serial automatically.

<a id="api-uo-receiveobjectname"></a>
### [UO.ReceiveObjectName](KO-UO-Topic-items-Part-2#uo-receiveobjectname)

[아이템](KO-UO-Topic-items)

개체를 한 번 클릭하여 이름을 요청합니다. 시간 초과가 지정되면 이 기간까지 비어 있지 않은 이름이 나타날 때까지 기다립니다. 최소 25ms를 확인합니다. 시간 초과(밀리초) 두 번째 인수가 없으면 오래 기다릴 필요가 없습니다. 이 명령은 아무것도 반환하지 않습니다. GetName로 이름을 읽어보세요.

<a id="api-uo-setbadobject"></a>
### [UO.SetBadObject](KO-UO-Topic-search-Part-2#uo-setbadobject)

[검색](KO-UO-Topic-search)

경로 찾기 시스템에 대해 지정된 반경 내에서 통과할 수 없는 것으로 지정된 유형 및 색상의 객체를 표시합니다.
