[Українська](Runtime-API-20-Equipment-Operations) · [Русский](RU-Runtime-API-20-Equipment-Operations) · [English](EN-Runtime-API-20-Equipment-Operations) · [Deutsch](DE-Runtime-API-20-Equipment-Operations) · [Français](FR-Runtime-API-20-Equipment-Operations) · [Italiano](IT-Runtime-API-20-Equipment-Operations) · [Español](ES-Runtime-API-20-Equipment-Operations) · [繁體中文](ZH-TW-Runtime-API-20-Equipment-Operations) · [日本語](JA-Runtime-API-20-Equipment-Operations) · [한국어](KO-Runtime-API-20-Equipment-Operations)

# ランタイム API - 機器の操作

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-dress"></a>
### [UO.Dress](JA-UO-Topic-character#uo-dress)

[キャラクター](JA-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dresssavedset"></a>
### [UO.DressSavedSet](JA-UO-Topic-character#uo-dresssavedset)

[キャラクター](JA-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dressspeed"></a>
### [UO.DressSpeed](JA-UO-Topic-character#uo-dressspeed)

[キャラクター](JA-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equip"></a>
### [UO.Equip](JA-UO-Topic-character#uo-equip)

[キャラクター](JA-UO-Topic-character)

レイヤーはアイテムを移動する前にチェックされ、アイテムの実際の機器レイヤーと一致する必要があります。不適切なオブジェクトはピックアップされません。

<a id="api-uo-equipdressset"></a>
### [UO.EquipDressSet](JA-UO-Topic-character#uo-equipdressset)

[キャラクター](JA-UO-Topic-character)

Applies the saved compatibility dress set using the current C# equip route and configured dress speed. The command no longer returns unconditional `true` when no dress set exists.

<a id="api-uo-equipitems"></a>
### [UO.EquipItems](JA-UO-Topic-character#uo-equipitems)

[キャラクター](JA-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equiplastweapon"></a>
### [UO.EquipLastWeapon](JA-UO-Topic-character#uo-equiplastweapon)

[キャラクター](JA-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equipt"></a>
### [UO.EquipT](JA-UO-Topic-character#uo-equipt)

[キャラクター](JA-UO-Topic-character)

Finds the first matching item type in the backpack and equips it. With a named/string layer the general C# overload performs the action and returns Unit. With two exact int arguments the legacy Equipt compatibility overload returns 1 on successful equip and 0 when no item is found or equip fails.

<a id="api-uo-getequipment"></a>
### [UO.GetEquipment](JA-UO-Topic-character-Part-2#uo-getequipment)

[キャラクター](JA-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getlayer"></a>
### [UO.GetLayer](JA-UO-Topic-items#uo-getlayer)

[アイテム](JA-UO-Topic-items)

ObjID を持つオブジェクトが配置されている機器レイヤーを返します。

<a id="api-uo-getlayercount"></a>
### [UO.GetLayerCount](JA-UO-Topic-world-geometry#uo-getlayercount)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

ワールド WorldNum 内の指定されたマップ位置 ( X 、 Y ) にある静的レイヤーの数を返します。

<a id="api-uo-getplayerstatustext"></a>
### [UO.GetPlayerStatusText](JA-UO-Topic-character-Part-2#uo-getplayerstatustext)

[キャラクター](JA-UO-Topic-character)

ObjID を含むモバイル ステータス文字列を返します。

<a id="api-uo-gettilelayer"></a>
### [UO.GetTileLayer](JA-UO-Topic-world-geometry#uo-gettilelayer)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-objatlayer"></a>
### [UO.ObjAtLayer](JA-UO-Topic-character-Part-4#uo-objatlayer)

[キャラクター](JA-UO-Topic-character)

Looks up the item occupying the requested equipment layer. The direct C# compatibility return is deliberately dynamic: 0 when empty, otherwise a hex serial string.

<a id="api-uo-objatlayerex"></a>
### [UO.ObjAtLayerEx](JA-UO-Topic-character-Part-4#uo-objatlayerex)

指定されたロードされたキャラクターの指定されたレイヤー内のアイテム/コンテナを読み取ります。

指定されたモバイルの指定されたレイヤーに装備されているアイテムのシリアル番号 (ID) を返します。

<a id="api-uo-setdress"></a>
### [UO.SetDress](JA-UO-Topic-character-Part-4#uo-setdress)

[キャラクター](JA-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-setdressspeed"></a>
### [UO.SetDressSpeed](JA-UO-Topic-character-Part-4#uo-setdressspeed)

[キャラクター](JA-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-undress"></a>
### [UO.Undress](JA-UO-Topic-character-Part-5#uo-undress)

[キャラクター](JA-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequip"></a>
### [UO.Unequip](JA-UO-Topic-character-Part-5#uo-unequip)

[キャラクター](JA-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequipitems"></a>
### [UO.UnequipItems](JA-UO-Topic-character-Part-5#uo-unequipitems)

[キャラクター](JA-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unsetdress"></a>
### [UO.UnsetDress](JA-UO-Topic-character-Part-5#uo-unsetdress)

[キャラクター](JA-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-wearitem"></a>
### [UO.WearItem](JA-UO-Topic-character-Part-5#uo-wearitem)

[キャラクター](JA-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.
