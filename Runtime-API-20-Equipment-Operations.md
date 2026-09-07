# Runtime API — Операции экипировки

**Версия 51.0.1 · Символов: 27**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-getequipment"></a>
### [GetEquipment](API-GetEquipment)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-getlayer"></a>
### [GetLayer](API-GetLayer)

Возвращает слой экипировки, на котором находится объект с ObjID .

<a id="api-getlayercount"></a>
### [GetLayerCount](API-GetLayerCount)

Возвращает количество статических слоёв в указанной позиции карты ( X , Y ) в мире WorldNum .

<a id="api-getplayerstatustext"></a>
### [GetPlayerStatusText](API-GetPlayerStatusText)

Возвращает строку статуса мобайла с ObjID .

<a id="api-gettilelayer"></a>
### [GetTileLayer](API-GetTileLayer)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-dress"></a>
### [UO.Dress](API-UO-Dress)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dresssavedset"></a>
### [UO.DressSavedSet](API-UO-DressSavedSet)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dressspeed"></a>
### [UO.DressSpeed](API-UO-DressSpeed)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equip"></a>
### [UO.Equip](API-UO-Equip)

Слой проверяется до перемещения предмета и должен совпадать с реальным слоем экипировки предмета. Неподходящий предмет не поднимается.

<a id="api-uo-equipdressset"></a>
### [UO.EquipDressSet](API-UO-EquipDressSet)

Applies the saved compatibility dress set using the current Yoko equip route and configured dress speed. The command no longer returns unconditional `True` when no dress set exists.

<a id="api-uo-equipitems"></a>
### [UO.EquipItems](API-UO-EquipItems)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equiplastweapon"></a>
### [UO.EquipLastWeapon](API-UO-EquipLastWeapon)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equipt"></a>
### [UO.EquipT](API-UO-EquipT)

Finds the first matching item type in the backpack and equips it. With a named/string layer the general Yoko overload performs the action and returns Unit. With two exact Integer arguments the legacy Equipt compatibility overload returns 1 on successful equip and 0 when no item is found or equip fails.

<a id="api-uo-getequipment"></a>
### [UO.GetEquipment](API-UO-GetEquipment)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getlayer"></a>
### [UO.GetLayer](API-UO-GetLayer)

Возвращает слой экипировки, на котором находится объект с ObjID .

<a id="api-uo-getlayercount"></a>
### [UO.GetLayerCount](API-UO-GetLayerCount)

Возвращает количество статических слоёв в указанной позиции карты ( X , Y ) в мире WorldNum .

<a id="api-uo-getplayerstatustext"></a>
### [UO.GetPlayerStatusText](API-UO-GetPlayerStatusText)

Возвращает строку статуса мобайла с ObjID .

<a id="api-uo-gettilelayer"></a>
### [UO.GetTileLayer](API-UO-GetTileLayer)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-objatlayer"></a>
### [UO.ObjAtLayer](API-UO-ObjAtLayer)

Looks up the item occupying the requested equipment layer. The direct Yoko compatibility return is deliberately dynamic: 0 when empty, otherwise a hex serial string.

<a id="api-uo-objatlayerex"></a>
### [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx)

Возвращает серийный номер (ID) предмета, экипированного в указанном слое заданного мобайла.

<a id="api-uo-setdress"></a>
### [UO.SetDress](API-UO-SetDress)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-setdressspeed"></a>
### [UO.SetDressSpeed](API-UO-SetDressSpeed)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-undress"></a>
### [UO.Undress](API-UO-Undress)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequip"></a>
### [UO.Unequip](API-UO-Unequip)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequipitems"></a>
### [UO.UnequipItems](API-UO-UnequipItems)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unsetdress"></a>
### [UO.UnsetDress](API-UO-UnsetDress)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-wearitem"></a>
### [UO.WearItem](API-UO-WearItem)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.
