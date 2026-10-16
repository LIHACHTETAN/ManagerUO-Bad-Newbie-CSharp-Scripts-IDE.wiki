[Українська](Runtime-API-20-Equipment-Operations) · [Русский](RU-Runtime-API-20-Equipment-Operations) · [English](EN-Runtime-API-20-Equipment-Operations) · [Deutsch](DE-Runtime-API-20-Equipment-Operations) · [Français](FR-Runtime-API-20-Equipment-Operations) · [Italiano](IT-Runtime-API-20-Equipment-Operations) · [Español](ES-Runtime-API-20-Equipment-Operations) · [繁體中文](ZH-TW-Runtime-API-20-Equipment-Operations) · [日本語](JA-Runtime-API-20-Equipment-Operations) · [한국어](KO-Runtime-API-20-Equipment-Operations)

# 런타임 API - 장비 운영

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-dress"></a>
### [UO.Dress](KO-UO-Topic-character#uo-dress)

[캐릭터](KO-UO-Topic-character)

이전에 저장한 이름의 의류 세트를 복원합니다.


<a id="api-uo-dresssavedset"></a>
### [UO.DressSavedSet](KO-UO-Topic-character#uo-dresssavedset)

[캐릭터](KO-UO-Topic-character)

이름 없이 UO.SetDress()를 호출하여 저장한 옷 세트를 복원합니다.


<a id="api-uo-dressspeed"></a>
### [UO.DressSpeed](KO-UO-Topic-character#uo-dressspeed)

[캐릭터](KO-UO-Topic-character)

현재 런타임에서 옷 입기/벗기 작업 사이의 일시 중지를 읽거나 설정합니다. 서버 규칙에 대해 일련의 작업을 너무 빨리 보내는 것을 방지하는 데 도움이 됩니다.


<a id="api-uo-equip"></a>
### [UO.Equip](KO-UO-Topic-character#uo-equip)

[캐릭터](KO-UO-Topic-character)

선택한 아이템을 캐릭터의 지정된 레이어에 장착합니다.


<a id="api-uo-equipdressset"></a>
### [UO.EquipDressSet](KO-UO-Topic-character#uo-equipdressset)

[캐릭터](KO-UO-Topic-character)

대체 이름 DressSavedSet: 이름이 지정되지 않은 동일한 옷 세트를 복원합니다.


<a id="api-uo-equipitems"></a>
### [UO.EquipItems](KO-UO-Topic-character#uo-equipitems)

[캐릭터](KO-UO-Topic-character)

하나의 아이템 또는 여러 아이템을 장착하세요. 각 아이템의 레이어는 웨어러블 데이터에 따라 결정되므로 백팩에도 착용할 수 있습니다.


<a id="api-uo-equiplastweapon"></a>
### [UO.EquipLastWeapon](KO-UO-Topic-character#uo-equiplastweapon)

[캐릭터](KO-UO-Topic-character)

마지막으로 저장된 오른손, 왼손 아이템의 재장착을 요청합니다.


<a id="api-uo-equipt"></a>
### [UO.EquipT](KO-UO-Topic-character#uo-equipt)

[캐릭터](KO-UO-Topic-character)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-getequipment"></a>
### [UO.GetEquipment](KO-UO-Topic-character-Part-2#uo-getequipment)

[캐릭터](KO-UO-Topic-character)

0이 아닌 객체 레이어의 장비 목록을 읽습니다.


<a id="api-uo-getlayer"></a>
### [UO.GetLayer](KO-UO-Topic-items#uo-getlayer)

[아이템](KO-UO-Topic-items)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-getlayercount"></a>
### [UO.GetLayerCount](KO-UO-Topic-world-geometry#uo-getlayercount)

[세계 및 기하학](KO-UO-Topic-world-geometry)

하나의 셀에 있는 비지구 기하학 기록을 계산합니다.


<a id="api-uo-getplayerstatustext"></a>
### [UO.GetPlayerStatusText](KO-UO-Topic-character-Part-2#uo-getplayerstatustext)

[캐릭터](KO-UO-Topic-character)

개체의 이름과 상태에 대한 짧은 텍스트를 생성합니다.


<a id="api-uo-gettilelayer"></a>
### [UO.GetTileLayer](KO-UO-Topic-world-geometry#uo-gettilelayer)

[세계 및 기하학](KO-UO-Topic-world-geometry)

타일데이터 항목에서 장비 레이어 번호를 읽습니다.


<a id="api-uo-objatlayer"></a>
### [UO.ObjAtLayer](KO-UO-Topic-character-Part-4#uo-objatlayer)

[캐릭터](KO-UO-Topic-character)

자신의 캐릭터 장비 중 지정된 레이어에 있는 아이템을 찾습니다.


<a id="api-uo-objatlayerex"></a>
### [UO.ObjAtLayerEx](KO-UO-Topic-character-Part-4#uo-objatlayerex)

지정된 로드된 캐릭터에 대해 지정된 레이어의 항목/컨테이너를 읽습니다.

해당 모바일의 특정 레이어에 장착된 아이템의 일련번호(ID)를 반환합니다.

<a id="api-uo-setdress"></a>
### [UO.SetDress](KO-UO-Topic-character-Part-4#uo-setdress)

[캐릭터](KO-UO-Topic-character)

이후의 복원을 위해 현재 착용하고 있는 의복과 갑옷을 기억합니다.


<a id="api-uo-setdressspeed"></a>
### [UO.SetDressSpeed](KO-UO-Topic-character-Part-4#uo-setdressspeed)

[캐릭터](KO-UO-Topic-character)

옷 갈아입기 요청 사이에 일시 중지를 설정합니다.


<a id="api-uo-undress"></a>
### [UO.Undress](KO-UO-Topic-character-Part-5#uo-undress)

[캐릭터](KO-UO-Topic-character)

레이어에서 옷과 갑옷을 제거합니다 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. 손, 머리카락, 수염, 배낭, 탈것, 뱅크는 영향을 받지 않습니다.


<a id="api-uo-unequip"></a>
### [UO.Unequip](KO-UO-Topic-character-Part-5#uo-unequip)

[캐릭터](KO-UO-Topic-character)

지정된 레이어의 항목을 자신의 배낭으로 제거합니다.


<a id="api-uo-unequipitems"></a>
### [UO.UnequipItems](KO-UO-Topic-character-Part-5#uo-unequipitems)

[캐릭터](KO-UO-Topic-character)

나열된 개인 물품을 배낭에 넣습니다. 다른 사람의 항목 ID은 동일한 레이어에 있는 항목을 제거하지 않습니다.


<a id="api-uo-unsetdress"></a>
### [UO.UnsetDress](KO-UO-Topic-character-Part-5#uo-unsetdress)

[캐릭터](KO-UO-Topic-character)

항목을 제거하지 않고 명명된 옷 세트에 대한 항목을 삭제합니다.


<a id="api-uo-wearitem"></a>
### [UO.WearItem](KO-UO-Topic-character-Part-5#uo-wearitem)

[캐릭터](KO-UO-Topic-character)

선택한 아이템을 캐릭터의 넘버 레이어에 장착합니다.
