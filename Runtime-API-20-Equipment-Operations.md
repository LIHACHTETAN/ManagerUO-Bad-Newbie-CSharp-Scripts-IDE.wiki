# Runtime API — Операции экипировки

**Символов: 22**

[Новые тематические разделы](UO-API-by-Topic) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-uo-dress"></a>
### [UO.Dress](API-UO-Dress)

[Character](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dresssavedset"></a>
### [UO.DressSavedSet](API-UO-DressSavedSet)

[Character](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dressspeed"></a>
### [UO.DressSpeed](API-UO-DressSpeed)

[Character](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equip"></a>
### [UO.Equip](API-UO-Equip)

[Character](UO-Topic-character)

Слой проверяется до перемещения предмета и должен совпадать с реальным слоем экипировки предмета. Неподходящий предмет не поднимается.

<a id="api-uo-equipdressset"></a>
### [UO.EquipDressSet](API-UO-EquipDressSet)

[Character](UO-Topic-character)

Applies the saved compatibility dress set using the current Basic equip route and configured dress speed. The command no longer returns unconditional `True` when no dress set exists.

<a id="api-uo-equipitems"></a>
### [UO.EquipItems](API-UO-EquipItems)

[Character](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equiplastweapon"></a>
### [UO.EquipLastWeapon](API-UO-EquipLastWeapon)

[Character](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equipt"></a>
### [UO.EquipT](API-UO-EquipT)

[Character](UO-Topic-character)

Finds the first matching item type in the backpack and equips it. With a named/string layer the general Basic overload performs the action and returns Unit. With two exact Integer arguments the legacy Equipt compatibility overload returns 1 on successful equip and 0 when no item is found or equip fails.

<a id="api-uo-getequipment"></a>
### [UO.GetEquipment](API-UO-GetEquipment)

[Character](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getlayer"></a>
### [UO.GetLayer](API-UO-GetLayer)

[Items](UO-Topic-items)

Возвращает слой экипировки, на котором находится объект с ObjID .

<a id="api-uo-getlayercount"></a>
### [UO.GetLayerCount](API-UO-GetLayerCount)

[World & Geometry](UO-Topic-world-geometry)

Возвращает количество статических слоёв в указанной позиции карты ( X , Y ) в мире WorldNum .

<a id="api-uo-getplayerstatustext"></a>
### [UO.GetPlayerStatusText](API-UO-GetPlayerStatusText)

[Character](UO-Topic-character)

Возвращает строку статуса мобайла с ObjID .

<a id="api-uo-gettilelayer"></a>
### [UO.GetTileLayer](API-UO-GetTileLayer)

[World & Geometry](UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-objatlayer"></a>
### [UO.ObjAtLayer](API-UO-ObjAtLayer)

[Character](UO-Topic-character)

Looks up the item occupying the requested equipment layer. The direct Basic compatibility return is deliberately dynamic: 0 when empty, otherwise a hex serial string.

<a id="api-uo-objatlayerex"></a>
### [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx)

Читает предмет/контейнер в заданном слое у указанного загруженного персонажа.

Возвращает серийный номер (ID) предмета, экипированного в указанном слое заданного мобайла.

<a id="api-uo-setdress"></a>
### [UO.SetDress](API-UO-SetDress)

[Character](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-setdressspeed"></a>
### [UO.SetDressSpeed](API-UO-SetDressSpeed)

[Character](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-undress"></a>
### [UO.Undress](API-UO-Undress)

[Character](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequip"></a>
### [UO.Unequip](API-UO-Unequip)

[Character](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequipitems"></a>
### [UO.UnequipItems](API-UO-UnequipItems)

[Character](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unsetdress"></a>
### [UO.UnsetDress](API-UO-UnsetDress)

[Character](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-wearitem"></a>
### [UO.WearItem](API-UO-WearItem)

[Character](UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.
