[Українська](Runtime-API-20-Equipment-Operations) · [Русский](RU-Runtime-API-20-Equipment-Operations) · [English](EN-Runtime-API-20-Equipment-Operations) · [Deutsch](DE-Runtime-API-20-Equipment-Operations) · [Français](FR-Runtime-API-20-Equipment-Operations) · [Italiano](IT-Runtime-API-20-Equipment-Operations) · [Español](ES-Runtime-API-20-Equipment-Operations) · [繁體中文](ZH-TW-Runtime-API-20-Equipment-Operations) · [日本語](JA-Runtime-API-20-Equipment-Operations) · [한국어](KO-Runtime-API-20-Equipment-Operations)

# Runtime API — Операції екіпірування

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-dress"></a>
### [UO.Dress](UO-Topic-character#uo-dress)

[Персонаж](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dresssavedset"></a>
### [UO.DressSavedSet](UO-Topic-character#uo-dresssavedset)

[Персонаж](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dressspeed"></a>
### [UO.DressSpeed](UO-Topic-character#uo-dressspeed)

[Персонаж](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equip"></a>
### [UO.Equip](UO-Topic-character#uo-equip)

[Персонаж](UO-Topic-character)

Шар перевіряється до переміщення предмета і має збігатися з реальним шаром екіпіровки. Невідповідний предмет не піднімається.

<a id="api-uo-equipdressset"></a>
### [UO.EquipDressSet](UO-Topic-character#uo-equipdressset)

[Персонаж](UO-Topic-character)

Applies the saved compatibility dress set using the current C# equip route and configured dress speed. The command no longer returns unconditional `true` when no dress set exists.

<a id="api-uo-equipitems"></a>
### [UO.EquipItems](UO-Topic-character#uo-equipitems)

[Персонаж](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equiplastweapon"></a>
### [UO.EquipLastWeapon](UO-Topic-character#uo-equiplastweapon)

[Персонаж](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equipt"></a>
### [UO.EquipT](UO-Topic-character#uo-equipt)

[Персонаж](UO-Topic-character)

Finds the first matching item type in the backpack and equips it. With a named/string layer the general C# overload performs the action and returns Unit. With two exact int arguments the legacy Equipt compatibility overload returns 1 on successful equip and 0 when no item is found or equip fails.

<a id="api-uo-getequipment"></a>
### [UO.GetEquipment](UO-Topic-character-Part-2#uo-getequipment)

[Персонаж](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getlayer"></a>
### [UO.GetLayer](UO-Topic-items#uo-getlayer)

[Предмети](UO-Topic-items)

Повертає шар екіпіровки, де знаходиться об'єкт з ObjID .

<a id="api-uo-getlayercount"></a>
### [UO.GetLayerCount](UO-Topic-world-geometry#uo-getlayercount)

[Світ і геометрія](UO-Topic-world-geometry)

Повертає кількість статичних шарів у зазначеній позиції карти (X, Y) у світі WorldNum.

<a id="api-uo-getplayerstatustext"></a>
### [UO.GetPlayerStatusText](UO-Topic-character-Part-2#uo-getplayerstatustext)

[Персонаж](UO-Topic-character)

Повертає рядок статусу мобайла з ObjID.

<a id="api-uo-gettilelayer"></a>
### [UO.GetTileLayer](UO-Topic-world-geometry#uo-gettilelayer)

[Світ і геометрія](UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-objatlayer"></a>
### [UO.ObjAtLayer](UO-Topic-character-Part-4#uo-objatlayer)

[Персонаж](UO-Topic-character)

Looks up the item occupying the requested equipment layer. The direct C# compatibility return is deliberately dynamic: 0 when empty, otherwise a hex serial string.

<a id="api-uo-objatlayerex"></a>
### [UO.ObjAtLayerEx](UO-Topic-character-Part-4#uo-objatlayerex)

Читає предмет/контейнер у заданому шарі зазначеного завантаженого персонажа.

Повертає серійний номер (ID) предмета, екіпірованого у вказаному шарі заданого мобайла.

<a id="api-uo-setdress"></a>
### [UO.SetDress](UO-Topic-character-Part-4#uo-setdress)

[Персонаж](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-setdressspeed"></a>
### [UO.SetDressSpeed](UO-Topic-character-Part-4#uo-setdressspeed)

[Персонаж](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-undress"></a>
### [UO.Undress](UO-Topic-character-Part-5#uo-undress)

[Персонаж](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequip"></a>
### [UO.Unequip](UO-Topic-character-Part-5#uo-unequip)

[Персонаж](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequipitems"></a>
### [UO.UnequipItems](UO-Topic-character-Part-5#uo-unequipitems)

[Персонаж](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unsetdress"></a>
### [UO.UnsetDress](UO-Topic-character-Part-5#uo-unsetdress)

[Персонаж](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-wearitem"></a>
### [UO.WearItem](UO-Topic-character-Part-5#uo-wearitem)

[Персонаж](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.
