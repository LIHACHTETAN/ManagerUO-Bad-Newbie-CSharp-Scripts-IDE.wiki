[Українська](Runtime-API-20-Equipment-Operations) · [Русский](RU-Runtime-API-20-Equipment-Operations) · [English](EN-Runtime-API-20-Equipment-Operations) · [Deutsch](DE-Runtime-API-20-Equipment-Operations) · [Français](FR-Runtime-API-20-Equipment-Operations) · [Italiano](IT-Runtime-API-20-Equipment-Operations) · [Español](ES-Runtime-API-20-Equipment-Operations) · [繁體中文](ZH-TW-Runtime-API-20-Equipment-Operations) · [日本語](JA-Runtime-API-20-Equipment-Operations) · [한국어](KO-Runtime-API-20-Equipment-Operations)

# 運轉時 API - 設備操作

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-dress"></a>
### [UO.Dress](ZH-TW-UO-Topic-character#uo-dress)

[人物](ZH-TW-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dresssavedset"></a>
### [UO.DressSavedSet](ZH-TW-UO-Topic-character#uo-dresssavedset)

[人物](ZH-TW-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dressspeed"></a>
### [UO.DressSpeed](ZH-TW-UO-Topic-character#uo-dressspeed)

[人物](ZH-TW-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equip"></a>
### [UO.Equip](ZH-TW-UO-Topic-character#uo-equip)

[人物](ZH-TW-UO-Topic-character)

在移動物品之前會檢查圖層，並且必須與物品的實際裝備圖層相符。不合適的物體將不會被拾取。

<a id="api-uo-equipdressset"></a>
### [UO.EquipDressSet](ZH-TW-UO-Topic-character#uo-equipdressset)

[人物](ZH-TW-UO-Topic-character)

Applies the saved compatibility dress set using the current C# equip route and configured dress speed. The command no longer returns unconditional `true` when no dress set exists.

<a id="api-uo-equipitems"></a>
### [UO.EquipItems](ZH-TW-UO-Topic-character#uo-equipitems)

[人物](ZH-TW-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equiplastweapon"></a>
### [UO.EquipLastWeapon](ZH-TW-UO-Topic-character#uo-equiplastweapon)

[人物](ZH-TW-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equipt"></a>
### [UO.EquipT](ZH-TW-UO-Topic-character#uo-equipt)

[人物](ZH-TW-UO-Topic-character)

Finds the first matching item type in the backpack and equips it. With a named/string layer the general C# overload performs the action and returns Unit. With two exact int arguments the legacy Equipt compatibility overload returns 1 on successful equip and 0 when no item is found or equip fails.

<a id="api-uo-getequipment"></a>
### [UO.GetEquipment](ZH-TW-UO-Topic-character-Part-2#uo-getequipment)

[人物](ZH-TW-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getlayer"></a>
### [UO.GetLayer](ZH-TW-UO-Topic-items#uo-getlayer)

[物品](ZH-TW-UO-Topic-items)

傳回ObjID物件所在的設備層。

<a id="api-uo-getlayercount"></a>
### [UO.GetLayerCount](ZH-TW-UO-Topic-world-geometry#uo-getlayercount)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

返回世界上指定地圖位置（X，Y）的靜態圖層數 WorldNum .

<a id="api-uo-getplayerstatustext"></a>
### [UO.GetPlayerStatusText](ZH-TW-UO-Topic-character-Part-2#uo-getplayerstatustext)

[人物](ZH-TW-UO-Topic-character)

傳回帶有 ObjID 的移動狀態字串。

<a id="api-uo-gettilelayer"></a>
### [UO.GetTileLayer](ZH-TW-UO-Topic-world-geometry#uo-gettilelayer)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-objatlayer"></a>
### [UO.ObjAtLayer](ZH-TW-UO-Topic-character-Part-4#uo-objatlayer)

[人物](ZH-TW-UO-Topic-character)

Looks up the item occupying the requested equipment layer. The direct C# compatibility return is deliberately dynamic: 0 when empty, otherwise a hex serial string.

<a id="api-uo-objatlayerex"></a>
### [UO.ObjAtLayerEx](ZH-TW-UO-Topic-character-Part-4#uo-objatlayerex)

讀取指定層中指定載入角色的項目/容器。

傳回給定行動裝置指定層中裝備的物品的序號（ID）。

<a id="api-uo-setdress"></a>
### [UO.SetDress](ZH-TW-UO-Topic-character-Part-4#uo-setdress)

[人物](ZH-TW-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-setdressspeed"></a>
### [UO.SetDressSpeed](ZH-TW-UO-Topic-character-Part-4#uo-setdressspeed)

[人物](ZH-TW-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-undress"></a>
### [UO.Undress](ZH-TW-UO-Topic-character-Part-5#uo-undress)

[人物](ZH-TW-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequip"></a>
### [UO.Unequip](ZH-TW-UO-Topic-character-Part-5#uo-unequip)

[人物](ZH-TW-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequipitems"></a>
### [UO.UnequipItems](ZH-TW-UO-Topic-character-Part-5#uo-unequipitems)

[人物](ZH-TW-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unsetdress"></a>
### [UO.UnsetDress](ZH-TW-UO-Topic-character-Part-5#uo-unsetdress)

[人物](ZH-TW-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-wearitem"></a>
### [UO.WearItem](ZH-TW-UO-Topic-character-Part-5#uo-wearitem)

[人物](ZH-TW-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.
