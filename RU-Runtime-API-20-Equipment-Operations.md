[Українська](Runtime-API-20-Equipment-Operations) · [Русский](RU-Runtime-API-20-Equipment-Operations) · [English](EN-Runtime-API-20-Equipment-Operations) · [Deutsch](DE-Runtime-API-20-Equipment-Operations) · [Français](FR-Runtime-API-20-Equipment-Operations) · [Italiano](IT-Runtime-API-20-Equipment-Operations) · [Español](ES-Runtime-API-20-Equipment-Operations) · [繁體中文](ZH-TW-Runtime-API-20-Equipment-Operations) · [日本語](JA-Runtime-API-20-Equipment-Operations) · [한국어](KO-Runtime-API-20-Equipment-Operations)

# Runtime API — Операции экипировки

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-dress"></a>
### [UO.Dress](RU-UO-Topic-character#uo-dress)

[Персонаж](RU-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dresssavedset"></a>
### [UO.DressSavedSet](RU-UO-Topic-character#uo-dresssavedset)

[Персонаж](RU-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dressspeed"></a>
### [UO.DressSpeed](RU-UO-Topic-character#uo-dressspeed)

[Персонаж](RU-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equip"></a>
### [UO.Equip](RU-UO-Topic-character#uo-equip)

[Персонаж](RU-UO-Topic-character)

Слой проверяется до перемещения предмета и должен совпадать с реальным слоем экипировки предмета. Неподходящий предмет не поднимается.

<a id="api-uo-equipdressset"></a>
### [UO.EquipDressSet](RU-UO-Topic-character#uo-equipdressset)

[Персонаж](RU-UO-Topic-character)

Applies the saved compatibility dress set using the current C# equip route and configured dress speed. The command no longer returns unconditional `true` when no dress set exists.

<a id="api-uo-equipitems"></a>
### [UO.EquipItems](RU-UO-Topic-character#uo-equipitems)

[Персонаж](RU-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equiplastweapon"></a>
### [UO.EquipLastWeapon](RU-UO-Topic-character#uo-equiplastweapon)

[Персонаж](RU-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equipt"></a>
### [UO.EquipT](RU-UO-Topic-character#uo-equipt)

[Персонаж](RU-UO-Topic-character)

Finds the first matching item type in the backpack and equips it. With a named/string layer the general C# overload performs the action and returns Unit. With two exact int arguments the legacy Equipt compatibility overload returns 1 on successful equip and 0 when no item is found or equip fails.

<a id="api-uo-getequipment"></a>
### [UO.GetEquipment](RU-UO-Topic-character-Part-2#uo-getequipment)

[Персонаж](RU-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getlayer"></a>
### [UO.GetLayer](RU-UO-Topic-items#uo-getlayer)

[Предметы](RU-UO-Topic-items)

Возвращает слой экипировки, на котором находится объект с ObjID .

<a id="api-uo-getlayercount"></a>
### [UO.GetLayerCount](RU-UO-Topic-world-geometry#uo-getlayercount)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Возвращает количество статических слоёв в указанной позиции карты ( X , Y ) в мире WorldNum .

<a id="api-uo-getplayerstatustext"></a>
### [UO.GetPlayerStatusText](RU-UO-Topic-character-Part-2#uo-getplayerstatustext)

[Персонаж](RU-UO-Topic-character)

Возвращает строку статуса мобайла с ObjID .

<a id="api-uo-gettilelayer"></a>
### [UO.GetTileLayer](RU-UO-Topic-world-geometry#uo-gettilelayer)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-objatlayer"></a>
### [UO.ObjAtLayer](RU-UO-Topic-character-Part-4#uo-objatlayer)

[Персонаж](RU-UO-Topic-character)

Looks up the item occupying the requested equipment layer. The direct C# compatibility return is deliberately dynamic: 0 when empty, otherwise a hex serial string.

<a id="api-uo-objatlayerex"></a>
### [UO.ObjAtLayerEx](RU-UO-Topic-character-Part-4#uo-objatlayerex)

Читает предмет/контейнер в заданном слое у указанного загруженного персонажа.

Возвращает серийный номер (ID) предмета, экипированного в указанном слое заданного мобайла.

<a id="api-uo-setdress"></a>
### [UO.SetDress](RU-UO-Topic-character-Part-4#uo-setdress)

[Персонаж](RU-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-setdressspeed"></a>
### [UO.SetDressSpeed](RU-UO-Topic-character-Part-4#uo-setdressspeed)

[Персонаж](RU-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-undress"></a>
### [UO.Undress](RU-UO-Topic-character-Part-5#uo-undress)

[Персонаж](RU-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequip"></a>
### [UO.Unequip](RU-UO-Topic-character-Part-5#uo-unequip)

[Персонаж](RU-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequipitems"></a>
### [UO.UnequipItems](RU-UO-Topic-character-Part-5#uo-unequipitems)

[Персонаж](RU-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unsetdress"></a>
### [UO.UnsetDress](RU-UO-Topic-character-Part-5#uo-unsetdress)

[Персонаж](RU-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-wearitem"></a>
### [UO.WearItem](RU-UO-Topic-character-Part-5#uo-wearitem)

[Персонаж](RU-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.
