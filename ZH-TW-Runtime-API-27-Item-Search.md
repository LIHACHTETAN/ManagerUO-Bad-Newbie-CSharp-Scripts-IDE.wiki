[Українська](Runtime-API-27-Item-Search) · [Русский](RU-Runtime-API-27-Item-Search) · [English](EN-Runtime-API-27-Item-Search) · [Deutsch](DE-Runtime-API-27-Item-Search) · [Français](FR-Runtime-API-27-Item-Search) · [Italiano](IT-Runtime-API-27-Item-Search) · [Español](ES-Runtime-API-27-Item-Search) · [繁體中文](ZH-TW-Runtime-API-27-Item-Search) · [日本語](JA-Runtime-API-27-Item-Search) · [한국어](KO-Runtime-API-27-Item-Search)

# 運行時 API - 隱藏對象

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-addfindlist"></a>
### [UO.AddFindList](ZH-TW-UO-Topic-search#uo-addfindlist)

[搜尋](ZH-TW-UO-Topic-search)

將要搜尋的項目的屬性新增至指定清單。

<a id="api-uo-clearfindlist"></a>
### [UO.ClearFindList](ZH-TW-UO-Topic-search#uo-clearfindlist)

[搜尋](ZH-TW-UO-Topic-search)

清除指定的搜尋集。

<a id="api-uo-deletefindlist"></a>
### [UO.DeleteFindList](ZH-TW-UO-Topic-search#uo-deletefindlist)

[搜尋](ZH-TW-UO-Topic-search)

從指定的搜尋集中刪除指定的屬性。

<a id="api-uo-findanytype"></a>
### [UO.FindAnyType](ZH-TW-UO-Topic-search#uo-findanytype)

[搜尋](ZH-TW-UO-Topic-search)

透過一個或多個 body/graphic 搜尋最近的載入字元 (mobile)。此實作不會對物品、黃金和容器內容進行排序。回傳serial，如果沒有結果則回傳0。接受 2 到 32 參數：距離和最多 31 值type；支援字串/陣列中的組合遮罩。考慮距離和Ignore，結果按距離和serial排序；您的角色不會被自動排除。這不是結果數組。

<a id="api-uo-findatcoord"></a>
### [UO.FindAtCoord](ZH-TW-UO-Topic-search#uo-findatcoord)

[搜尋](ZH-TW-UO-Topic-search)

搜尋指定世界座標 ( X , Y ) 處的所有物件並傳回找到的最後一個物件的 ID。

<a id="api-uo-findcount"></a>
### [UO.FindCount](ZH-TW-UO-Topic-search#uo-findcount)

[搜尋](ZH-TW-UO-Topic-search)

傳回自上次呼叫 FindType 、 FindTypeEx 或 FindTypesArrayEx 以來找到的項目數。

<a id="api-uo-findfullquantity"></a>
### [UO.FindFullQuantity](ZH-TW-UO-Topic-search#uo-findfullquantity)

[搜尋](ZH-TW-UO-Topic-search)

傳回自上次搜尋以來找到的項目總數，包括堆疊的內容。

<a id="api-uo-findlist"></a>
### [UO.FindList](ZH-TW-UO-Topic-search#uo-findlist)

[搜尋](ZH-TW-UO-Topic-search)

解析在運行時狀態建立的命名列表，然後執行FindType/FindNotoriety使用的相同搜尋核心。列表名稱不被視為數字 type string。

<a id="api-uo-findman"></a>
### [UO.FindMan](ZH-TW-UO-Topic-search-Part-2#uo-findman)

[搜尋](ZH-TW-UO-Topic-search)

Scans loaded mobiles only and applies notoriety, distance, nearest, Z/body/color/self and Ignore filters supported by the selected overload.

<a id="api-uo-findnotoriety"></a>
### [UO.FindNotoriety](ZH-TW-UO-Topic-search-Part-2#uo-findnotoriety)

[搜尋](ZH-TW-UO-Topic-search)

Scans loaded World.Mobiles using the real Mobile.Notoriety field, body/type, distance/Z and Ignore rules. The registered result uses first-match semantics unless nearest ordering is requested.

<a id="api-uo-findquantity"></a>
### [UO.FindQuantity](ZH-TW-UO-Topic-search-Part-2#uo-findquantity)

[搜尋](ZH-TW-UO-Topic-search)

傳回找到的最後一項的堆疊大小（計數）。

<a id="api-uo-findtype"></a>
### [UO.FindType](ZH-TW-UO-Topic-search-Part-2#uo-findtype)

[搜尋](ZH-TW-UO-Topic-search)

針對請求的 type/顏色/容器和可選的距離/知名度/最近過濾器運行共享搜尋核心。當重載未明確替換Ignore、FindDistance和FindVertical時，將遵守它們。

<a id="api-uo-findtypeex"></a>
### [UO.FindTypeEx](ZH-TW-UO-Topic-search-Part-2#uo-findtypeex)

[搜尋](ZH-TW-UO-Topic-search)

在給定的 Container 中搜尋具有指定類型 ObjType 和顏色 Color 的物件。

<a id="api-uo-findvertical"></a>
### [UO.FindVertical](ZH-TW-UO-Topic-search-Part-2#uo-findvertical)

[搜尋](ZH-TW-UO-Topic-search)

取得或設定當重載未提供其自己的顯式 Z 限制時，基於 ground 的搜尋核心操作（例如 `FindType`、`FindTypeEx` 和 `FindTypesArrayEx`）所使用的共享垂直容差。默认配置文件/运行时值为 **2**。

<a id="api-uo-getfindedlist"></a>
### [UO.GetFindedList](ZH-TW-UO-Topic-search-Part-2#uo-getfindedlist)

[搜尋](ZH-TW-UO-Topic-search)

Returns the found-list data directly as a C# Array. This adapts the historical Pascal var/out parameter instead of pretending to mutate an input argument.

<a id="api-uo-infofindlist"></a>
### [UO.InfoFindList](ZH-TW-UO-Topic-search-Part-2#uo-infofindlist)

[搜尋](ZH-TW-UO-Topic-search)

列印本地列表AddFindList的內容，以|分隔。不啟動隱藏物件搜尋。
