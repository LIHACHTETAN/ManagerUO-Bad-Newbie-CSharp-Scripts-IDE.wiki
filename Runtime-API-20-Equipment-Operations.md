[Українська](Runtime-API-20-Equipment-Operations) · [Русский](RU-Runtime-API-20-Equipment-Operations) · [English](EN-Runtime-API-20-Equipment-Operations) · [Deutsch](DE-Runtime-API-20-Equipment-Operations) · [Français](FR-Runtime-API-20-Equipment-Operations) · [Italiano](IT-Runtime-API-20-Equipment-Operations) · [Español](ES-Runtime-API-20-Equipment-Operations) · [繁體中文](ZH-TW-Runtime-API-20-Equipment-Operations) · [日本語](JA-Runtime-API-20-Equipment-Operations) · [한국어](KO-Runtime-API-20-Equipment-Operations)

# Runtime API — Операції екіпірування

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-dress"></a>
### [UO.Dress](API-UO-Dress)

[Персонаж](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dresssavedset"></a>
### [UO.DressSavedSet](API-UO-DressSavedSet)

[Персонаж](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dressspeed"></a>
### [UO.DressSpeed](API-UO-DressSpeed)

[Персонаж](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equip"></a>
### [UO.Equip](API-UO-Equip)

[Персонаж](UO-Topic-character)

Шар перевіряється до переміщення предмета і має збігатися з реальним шаром екіпіровки. Невідповідний предмет не піднімається.

<a id="api-uo-equipdressset"></a>
### [UO.EquipDressSet](API-UO-EquipDressSet)

[Персонаж](UO-Topic-character)

Applies the saved compatibility dress set using the current C# equip route and configured dress speed. The command no longer returns unconditional `true` when no dress set exists.

<a id="api-uo-equipitems"></a>
### [UO.EquipItems](API-UO-EquipItems)

[Персонаж](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equiplastweapon"></a>
### [UO.EquipLastWeapon](API-UO-EquipLastWeapon)

[Персонаж](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equipt"></a>
### [UO.EquipT](API-UO-EquipT)

[Персонаж](UO-Topic-character)

Finds the first matching item type in the backpack and equips it. With a named/string layer the general C# overload performs the action and returns Unit. With two exact int arguments the legacy Equipt compatibility overload returns 1 on successful equip and 0 when no item is found or equip fails.

<a id="api-uo-getequipment"></a>
### [UO.GetEquipment](API-UO-GetEquipment)

[Персонаж](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getlayer"></a>
### [UO.GetLayer](API-UO-GetLayer)

[Предмети](UO-Topic-items)

Повертає шар екіпіровки, де знаходиться об'єкт з ObjID .

<a id="api-uo-getlayercount"></a>
### [UO.GetLayerCount](API-UO-GetLayerCount)

[Світ і геометрія](UO-Topic-world-geometry)

Повертає кількість статичних шарів у зазначеній позиції карти (X, Y) у світі WorldNum.

<a id="api-uo-getplayerstatustext"></a>
### [UO.GetPlayerStatusText](API-UO-GetPlayerStatusText)

[Персонаж](UO-Topic-character)

Повертає рядок статусу мобайла з ObjID.

<a id="api-uo-gettilelayer"></a>
### [UO.GetTileLayer](API-UO-GetTileLayer)

[Світ і геометрія](UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-objatlayer"></a>
### [UO.ObjAtLayer](API-UO-ObjAtLayer)

[Персонаж](UO-Topic-character)

Looks up the item occupying the requested equipment layer. The direct C# compatibility return is deliberately dynamic: 0 when empty, otherwise a hex serial string.

<a id="api-uo-objatlayerex"></a>
### [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx)

Читає предмет/контейнер у заданому шарі зазначеного завантаженого персонажа.

Повертає серійний номер (ID) предмета, екіпірованого у вказаному шарі заданого мобайла.

<a id="api-uo-setdress"></a>
### [UO.SetDress](API-UO-SetDress)

[Персонаж](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-setdressspeed"></a>
### [UO.SetDressSpeed](API-UO-SetDressSpeed)

[Персонаж](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-undress"></a>
### [UO.Undress](API-UO-Undress)

[Персонаж](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequip"></a>
### [UO.Unequip](API-UO-Unequip)

[Персонаж](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequipitems"></a>
### [UO.UnequipItems](API-UO-UnequipItems)

[Персонаж](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unsetdress"></a>
### [UO.UnsetDress](API-UO-UnsetDress)

[Персонаж](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-wearitem"></a>
### [UO.WearItem](API-UO-WearItem)

[Персонаж](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.
