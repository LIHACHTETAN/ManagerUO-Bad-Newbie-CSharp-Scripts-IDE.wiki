[Українська](Runtime-API-20-Equipment-Operations) · [Русский](RU-Runtime-API-20-Equipment-Operations) · [English](EN-Runtime-API-20-Equipment-Operations) · [Deutsch](DE-Runtime-API-20-Equipment-Operations) · [Français](FR-Runtime-API-20-Equipment-Operations) · [Italiano](IT-Runtime-API-20-Equipment-Operations) · [Español](ES-Runtime-API-20-Equipment-Operations) · [繁體中文](ZH-TW-Runtime-API-20-Equipment-Operations) · [日本語](JA-Runtime-API-20-Equipment-Operations) · [한국어](KO-Runtime-API-20-Equipment-Operations)

# 運轉時 API - 設備操作

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-dress"></a>
### [UO.Dress](ZH-TW-UO-Topic-character#uo-dress)

[人物](ZH-TW-UO-Topic-character)

恢復先前儲存的命名服裝套裝。


<a id="api-uo-dresssavedset"></a>
### [UO.DressSavedSet](ZH-TW-UO-Topic-character#uo-dresssavedset)

[人物](ZH-TW-UO-Topic-character)

恢復不帶名字叫UO.SetDress()保存的一套衣服。


<a id="api-uo-dressspeed"></a>
### [UO.DressSpeed](ZH-TW-UO-Topic-character#uo-dressspeed)

[人物](ZH-TW-UO-Topic-character)

讀取或設定目前運轉時間中穿衣/脫衣操作之間的暫停。有助于避免针对服务器规则过快地发送一系列操作。


<a id="api-uo-equip"></a>
### [UO.Equip](ZH-TW-UO-Topic-character#uo-equip)

[人物](ZH-TW-UO-Topic-character)

將所選項目裝備到角色的指定層。


<a id="api-uo-equipdressset"></a>
### [UO.EquipDressSet](ZH-TW-UO-Topic-character#uo-equipdressset)

[人物](ZH-TW-UO-Topic-character)

備用名稱DressSavedSet：恢復同一套未命名的衣服。


<a id="api-uo-equipitems"></a>
### [UO.EquipItems](ZH-TW-UO-Topic-character#uo-equipitems)

[人物](ZH-TW-UO-Topic-character)

裝備一個物品或一組物品。每個物品的層數由其可穿戴數據決定，因此該物品可以從背包中攜帶。


<a id="api-uo-equiplastweapon"></a>
### [UO.EquipLastWeapon](ZH-TW-UO-Topic-character#uo-equiplastweapon)

[人物](ZH-TW-UO-Topic-character)

請求重新裝備上次保存的右手和左手物品。


<a id="api-uo-equipt"></a>
### [UO.EquipT](ZH-TW-UO-Topic-character#uo-equipt)

[人物](ZH-TW-UO-Topic-character)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-getequipment"></a>
### [UO.GetEquipment](ZH-TW-UO-Topic-character-Part-2#uo-getequipment)

[人物](ZH-TW-UO-Topic-character)

讀取非零物件層上的設備清單。


<a id="api-uo-getlayer"></a>
### [UO.GetLayer](ZH-TW-UO-Topic-items#uo-getlayer)

[物品](ZH-TW-UO-Topic-items)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-getlayercount"></a>
### [UO.GetLayerCount](ZH-TW-UO-Topic-world-geometry#uo-getlayercount)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

計算一個單元格中的非地球幾何記錄。


<a id="api-uo-getplayerstatustext"></a>
### [UO.GetPlayerStatusText](ZH-TW-UO-Topic-character-Part-2#uo-getplayerstatustext)

[人物](ZH-TW-UO-Topic-character)

產生物件名稱和健康狀況的簡短文字。


<a id="api-uo-gettilelayer"></a>
### [UO.GetTileLayer](ZH-TW-UO-Topic-world-geometry#uo-gettilelayer)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

從tiledata條目中讀取設備層編號。


<a id="api-uo-objatlayer"></a>
### [UO.ObjAtLayer](ZH-TW-UO-Topic-character-Part-4#uo-objatlayer)

[人物](ZH-TW-UO-Topic-character)

尋找您自己角色裝備的指定層上的物品。


<a id="api-uo-objatlayerex"></a>
### [UO.ObjAtLayerEx](ZH-TW-UO-Topic-character-Part-4#uo-objatlayerex)

讀取指定層中指定載入角色的項目/容器。

傳回給定行動裝置指定層中裝備的物品的序號（ID）。

<a id="api-uo-setdress"></a>
### [UO.SetDress](ZH-TW-UO-Topic-character-Part-4#uo-setdress)

[人物](ZH-TW-UO-Topic-character)

記住目前穿著的衣服和盔甲以供後續修復。


<a id="api-uo-setdressspeed"></a>
### [UO.SetDressSpeed](ZH-TW-UO-Topic-character-Part-4#uo-setdressspeed)

[人物](ZH-TW-UO-Topic-character)

在換衣服請求之間設定暫停。


<a id="api-uo-undress"></a>
### [UO.Undress](ZH-TW-UO-Topic-character-Part-5#uo-undress)

[人物](ZH-TW-UO-Topic-character)

從3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24層移除衣服和盔甲。手、頭髮、鬍鬚、背包、坐騎和銀行不受影響。


<a id="api-uo-unequip"></a>
### [UO.Unequip](ZH-TW-UO-Topic-character-Part-5#uo-unequip)

[人物](ZH-TW-UO-Topic-character)

將他的物品從指定層移除到他自己的背包中。


<a id="api-uo-unequipitems"></a>
### [UO.UnequipItems](ZH-TW-UO-Topic-character-Part-5#uo-unequipitems)

[人物](ZH-TW-UO-Topic-character)

將列出的個人物品放入背包中。別人的物品的ID不會從同一層中刪除你的物品。


<a id="api-uo-unsetdress"></a>
### [UO.UnsetDress](ZH-TW-UO-Topic-character-Part-5#uo-unsetdress)

[人物](ZH-TW-UO-Topic-character)

刪除一組指定衣服的條目而不刪除該項目。


<a id="api-uo-wearitem"></a>
### [UO.WearItem](ZH-TW-UO-Topic-character-Part-5#uo-wearitem)

[人物](ZH-TW-UO-Topic-character)

將所選項目裝備到角色的編號圖層。
