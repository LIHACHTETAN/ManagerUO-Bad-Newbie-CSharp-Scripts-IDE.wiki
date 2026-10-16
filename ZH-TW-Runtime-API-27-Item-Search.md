[Українська](Runtime-API-27-Item-Search) · [Русский](RU-Runtime-API-27-Item-Search) · [English](EN-Runtime-API-27-Item-Search) · [Deutsch](DE-Runtime-API-27-Item-Search) · [Français](FR-Runtime-API-27-Item-Search) · [Italiano](IT-Runtime-API-27-Item-Search) · [Español](ES-Runtime-API-27-Item-Search) · [繁體中文](ZH-TW-Runtime-API-27-Item-Search) · [日本語](JA-Runtime-API-27-Item-Search) · [한국어](KO-Runtime-API-27-Item-Search)

# 運行時 API - 隱藏對象

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-addfindlist"></a>
### [UO.AddFindList](ZH-TW-UO-Topic-search#uo-addfindlist)

[搜尋](ZH-TW-UO-Topic-search)

將規則 type/hue 加入 UO.FindList 的命名集。此集合可讓您重複搜尋多種類型的物件或手機，並按新增順序設定類型的優先順序。


<a id="api-uo-clearfindlist"></a>
### [UO.ClearFindList](ZH-TW-UO-Topic-search#uo-clearfindlist)

[搜尋](ZH-TW-UO-Topic-search)

刪除目前運行時的一個命名搜尋集或所有集AddFindList的定義。在重新配置過濾器之前使用，以防止規則堆積。


<a id="api-uo-deletefindlist"></a>
### [UO.DeleteFindList](ZH-TW-UO-Topic-search#uo-deletefindlist)

[搜尋](ZH-TW-UO-Topic-search)

刪除與指定清單、list/type或list/type/color前綴相符的所有定義。允許您刪除一種類型的項目或特定的hue，同時保留其餘的設定規則。


<a id="api-uo-findanytype"></a>
### [UO.FindAnyType](ZH-TW-UO-Topic-search#uo-findanytype)

[搜尋](ZH-TW-UO-Topic-search)

尋找與給定 graphic 實體之一最接近的載入 mobile。用於搜尋特定類型的生物。團隊不會尋找箱子中或地面上的物品：他們需要FindType/FindList。


<a id="api-uo-findatcoord"></a>
### [UO.FindAtCoord](ZH-TW-UO-Topic-search#uo-findatcoord)

[搜尋](ZH-TW-UO-Topic-search)

在目前地圖的一個精確的 X/Y 圖塊上搜尋載入的世界物件。


<a id="api-uo-findcount"></a>
### [UO.FindCount](ZH-TW-UO-Topic-search#uo-findcount)

[搜尋](ZH-TW-UO-Topic-search)

如果傳遞 ID，則讀取指定堆疊中 1 的數量。不帶參數的形式保留單獨的意義：上次搜尋的物件數。


<a id="api-uo-findfullquantity"></a>
### [UO.FindFullQuantity](ZH-TW-UO-Topic-search#uo-findfullquantity)

[搜尋](ZH-TW-UO-Topic-search)

讀取上次搜尋快照中的單元總數。


<a id="api-uo-findlist"></a>
### [UO.FindList](ZH-TW-UO-Topic-search#uo-findlist)

[搜尋](ZH-TW-UO-Topic-search)

跨多個type/hue搜尋下載的項目或手機。以字串形式傳回第一個 serial 並儲存 FindItem、FindCount 和 GetFoundItems 的整個排序結果。


<a id="api-uo-findman"></a>
### [UO.FindMan](ZH-TW-UO-Topic-search-Part-2#uo-findman)

[搜尋](ZH-TW-UO-Topic-search)

根據知名度、距離、身高、身材和 hue 找一個 serial。用於預先選擇目標而不自動攻擊。


<a id="api-uo-findnotoriety"></a>
### [UO.FindNotoriety](ZH-TW-UO-Topic-search-Part-2#uo-findnotoriety)

[搜尋](ZH-TW-UO-Topic-search)

尋找另一個mobile一一body/type和允許的惡名。適合當你需要某種性格和正確態度的時候；高級形狀允許您約束半徑、高度和 hue。這只是一個物件選擇，而不是攻擊。


<a id="api-uo-findquantity"></a>
### [UO.FindQuantity](ZH-TW-UO-Topic-search-Part-2#uo-findquantity)

[搜尋](ZH-TW-UO-Topic-search)

讀取第一個搜尋結果中的目前數量。


<a id="api-uo-findtype"></a>
### [UO.FindType](ZH-TW-UO-Topic-search-Part-2#uo-findtype)

[搜尋](ZH-TW-UO-Topic-search)

在客戶端已下載的項目和字元中搜尋。您可以按類型、顏色、容器、距離和其他濾鏡進行搜尋。結果是所選物件的十六進位字串serial；空字串表示不符。此命令本身不會打開容器，不會拾取物品，也不會攻擊發現的目標。


<a id="api-uo-findtypeex"></a>
### [UO.FindTypeEx](ZH-TW-UO-Topic-search-Part-2#uo-findtypeex)

[搜尋](ZH-TW-UO-Topic-search)

在容器或地面上搜尋一種圖形和顏色並返回找到的一個 ID。


<a id="api-uo-findvertical"></a>
### [UO.FindVertical](ZH-TW-UO-Topic-search-Part-2#uo-findvertical)

[搜尋](ZH-TW-UO-Topic-search)

讀取或修改預設搜尋中允許的高度差。


<a id="api-uo-getfindedlist"></a>
### [UO.GetFindedList](ZH-TW-UO-Topic-search-Part-2#uo-getfindedlist)

[搜尋](ZH-TW-UO-Topic-search)

建立上次正常搜尋的清單ID的副本。


<a id="api-uo-infofindlist"></a>
### [UO.InfoFindList](ZH-TW-UO-Topic-search-Part-2#uo-infofindlist)

[搜尋](ZH-TW-UO-Topic-search)

列印本地列表AddFindList的內容，以|分隔。不啟動隱藏物件搜尋。
