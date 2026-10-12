[Українська](Runtime-API-20-Equipment-Operations) · [Русский](RU-Runtime-API-20-Equipment-Operations) · [English](EN-Runtime-API-20-Equipment-Operations) · [Deutsch](DE-Runtime-API-20-Equipment-Operations) · [Français](FR-Runtime-API-20-Equipment-Operations) · [Italiano](IT-Runtime-API-20-Equipment-Operations) · [Español](ES-Runtime-API-20-Equipment-Operations) · [繁體中文](ZH-TW-Runtime-API-20-Equipment-Operations) · [日本語](JA-Runtime-API-20-Equipment-Operations) · [한국어](KO-Runtime-API-20-Equipment-Operations)

# 런타임 API - 장비 운영

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-dress"></a>
### [UO.Dress](KO-UO-Topic-character#uo-dress)

[캐릭터](KO-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dresssavedset"></a>
### [UO.DressSavedSet](KO-UO-Topic-character#uo-dresssavedset)

[캐릭터](KO-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dressspeed"></a>
### [UO.DressSpeed](KO-UO-Topic-character#uo-dressspeed)

[캐릭터](KO-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equip"></a>
### [UO.Equip](KO-UO-Topic-character#uo-equip)

[캐릭터](KO-UO-Topic-character)

아이템 이동 전 레이어를 확인하며, 아이템의 실제 장비 레이어와 일치해야 합니다. 부적합한 물건은 픽업되지 않습니다.

<a id="api-uo-equipdressset"></a>
### [UO.EquipDressSet](KO-UO-Topic-character#uo-equipdressset)

[캐릭터](KO-UO-Topic-character)

Applies the saved compatibility dress set using the current C# equip route and configured dress speed. The command no longer returns unconditional `true` when no dress set exists.

<a id="api-uo-equipitems"></a>
### [UO.EquipItems](KO-UO-Topic-character#uo-equipitems)

[캐릭터](KO-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equiplastweapon"></a>
### [UO.EquipLastWeapon](KO-UO-Topic-character#uo-equiplastweapon)

[캐릭터](KO-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equipt"></a>
### [UO.EquipT](KO-UO-Topic-character#uo-equipt)

[캐릭터](KO-UO-Topic-character)

Finds the first matching item type in the backpack and equips it. With a named/string layer the general C# overload performs the action and returns Unit. With two exact int arguments the legacy Equipt compatibility overload returns 1 on successful equip and 0 when no item is found or equip fails.

<a id="api-uo-getequipment"></a>
### [UO.GetEquipment](KO-UO-Topic-character-Part-2#uo-getequipment)

[캐릭터](KO-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getlayer"></a>
### [UO.GetLayer](KO-UO-Topic-items#uo-getlayer)

[아이템](KO-UO-Topic-items)

ObjID를 가진 객체가 위치한 장비 레이어를 반환합니다.

<a id="api-uo-getlayercount"></a>
### [UO.GetLayerCount](KO-UO-Topic-world-geometry#uo-getlayercount)

[세계 및 기하학](KO-UO-Topic-world-geometry)

월드 WorldNum 에서 지정된 지도 위치( X , Y )에 있는 정적 레이어 수를 반환합니다.

<a id="api-uo-getplayerstatustext"></a>
### [UO.GetPlayerStatusText](KO-UO-Topic-character-Part-2#uo-getplayerstatustext)

[캐릭터](KO-UO-Topic-character)

ObjID가 포함된 모바일 상태 문자열을 반환합니다.

<a id="api-uo-gettilelayer"></a>
### [UO.GetTileLayer](KO-UO-Topic-world-geometry#uo-gettilelayer)

[세계 및 기하학](KO-UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-objatlayer"></a>
### [UO.ObjAtLayer](KO-UO-Topic-character-Part-4#uo-objatlayer)

[캐릭터](KO-UO-Topic-character)

Looks up the item occupying the requested equipment layer. The direct C# compatibility return is deliberately dynamic: 0 when empty, otherwise a hex serial string.

<a id="api-uo-objatlayerex"></a>
### [UO.ObjAtLayerEx](KO-UO-Topic-character-Part-4#uo-objatlayerex)

지정된 로드된 캐릭터에 대해 지정된 레이어의 항목/컨테이너를 읽습니다.

해당 모바일의 특정 레이어에 장착된 아이템의 일련번호(ID)를 반환합니다.

<a id="api-uo-setdress"></a>
### [UO.SetDress](KO-UO-Topic-character-Part-4#uo-setdress)

[캐릭터](KO-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-setdressspeed"></a>
### [UO.SetDressSpeed](KO-UO-Topic-character-Part-4#uo-setdressspeed)

[캐릭터](KO-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-undress"></a>
### [UO.Undress](KO-UO-Topic-character-Part-5#uo-undress)

[캐릭터](KO-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequip"></a>
### [UO.Unequip](KO-UO-Topic-character-Part-5#uo-unequip)

[캐릭터](KO-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequipitems"></a>
### [UO.UnequipItems](KO-UO-Topic-character-Part-5#uo-unequipitems)

[캐릭터](KO-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unsetdress"></a>
### [UO.UnsetDress](KO-UO-Topic-character-Part-5#uo-unsetdress)

[캐릭터](KO-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-wearitem"></a>
### [UO.WearItem](KO-UO-Topic-character-Part-5#uo-wearitem)

[캐릭터](KO-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.
