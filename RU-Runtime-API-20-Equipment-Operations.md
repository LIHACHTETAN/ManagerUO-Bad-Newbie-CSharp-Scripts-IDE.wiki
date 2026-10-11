[Українська](Runtime-API-20-Equipment-Operations) · [Русский](RU-Runtime-API-20-Equipment-Operations) · [English](EN-Runtime-API-20-Equipment-Operations) · [Deutsch](DE-Runtime-API-20-Equipment-Operations) · [Français](FR-Runtime-API-20-Equipment-Operations) · [Italiano](IT-Runtime-API-20-Equipment-Operations) · [Español](ES-Runtime-API-20-Equipment-Operations) · [繁體中文](ZH-TW-Runtime-API-20-Equipment-Operations) · [日本語](JA-Runtime-API-20-Equipment-Operations) · [한국어](KO-Runtime-API-20-Equipment-Operations)

# Runtime API — Операции экипировки

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-dress"></a>
### [UO.Dress](RU-API-UO-Dress)

[Персонаж](RU-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dresssavedset"></a>
### [UO.DressSavedSet](RU-API-UO-DressSavedSet)

[Персонаж](RU-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dressspeed"></a>
### [UO.DressSpeed](RU-API-UO-DressSpeed)

[Персонаж](RU-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equip"></a>
### [UO.Equip](RU-API-UO-Equip)

[Персонаж](RU-UO-Topic-character)

Слой проверяется до перемещения предмета и должен совпадать с реальным слоем экипировки предмета. Неподходящий предмет не поднимается.

<a id="api-uo-equipdressset"></a>
### [UO.EquipDressSet](RU-API-UO-EquipDressSet)

[Персонаж](RU-UO-Topic-character)

Applies the saved compatibility dress set using the current C# equip route and configured dress speed. The command no longer returns unconditional `true` when no dress set exists.

<a id="api-uo-equipitems"></a>
### [UO.EquipItems](RU-API-UO-EquipItems)

[Персонаж](RU-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equiplastweapon"></a>
### [UO.EquipLastWeapon](RU-API-UO-EquipLastWeapon)

[Персонаж](RU-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equipt"></a>
### [UO.EquipT](RU-API-UO-EquipT)

[Персонаж](RU-UO-Topic-character)

Finds the first matching item type in the backpack and equips it. With a named/string layer the general C# overload performs the action and returns Unit. With two exact int arguments the legacy Equipt compatibility overload returns 1 on successful equip and 0 when no item is found or equip fails.

<a id="api-uo-getequipment"></a>
### [UO.GetEquipment](RU-API-UO-GetEquipment)

[Персонаж](RU-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getlayer"></a>
### [UO.GetLayer](RU-API-UO-GetLayer)

[Предметы](RU-UO-Topic-items)

Возвращает слой экипировки, на котором находится объект с ObjID .

<a id="api-uo-getlayercount"></a>
### [UO.GetLayerCount](RU-API-UO-GetLayerCount)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Возвращает количество статических слоёв в указанной позиции карты ( X , Y ) в мире WorldNum .

<a id="api-uo-getplayerstatustext"></a>
### [UO.GetPlayerStatusText](RU-API-UO-GetPlayerStatusText)

[Персонаж](RU-UO-Topic-character)

Возвращает строку статуса мобайла с ObjID .

<a id="api-uo-gettilelayer"></a>
### [UO.GetTileLayer](RU-API-UO-GetTileLayer)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-objatlayer"></a>
### [UO.ObjAtLayer](RU-API-UO-ObjAtLayer)

[Персонаж](RU-UO-Topic-character)

Looks up the item occupying the requested equipment layer. The direct C# compatibility return is deliberately dynamic: 0 when empty, otherwise a hex serial string.

<a id="api-uo-objatlayerex"></a>
### [UO.ObjAtLayerEx](RU-API-UO-ObjAtLayerEx)

Читает предмет/контейнер в заданном слое у указанного загруженного персонажа.

Возвращает серийный номер (ID) предмета, экипированного в указанном слое заданного мобайла.

<a id="api-uo-setdress"></a>
### [UO.SetDress](RU-API-UO-SetDress)

[Персонаж](RU-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-setdressspeed"></a>
### [UO.SetDressSpeed](RU-API-UO-SetDressSpeed)

[Персонаж](RU-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-undress"></a>
### [UO.Undress](RU-API-UO-Undress)

[Персонаж](RU-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequip"></a>
### [UO.Unequip](RU-API-UO-Unequip)

[Персонаж](RU-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequipitems"></a>
### [UO.UnequipItems](RU-API-UO-UnequipItems)

[Персонаж](RU-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unsetdress"></a>
### [UO.UnsetDress](RU-API-UO-UnsetDress)

[Персонаж](RU-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-wearitem"></a>
### [UO.WearItem](RU-API-UO-WearItem)

[Персонаж](RU-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.
