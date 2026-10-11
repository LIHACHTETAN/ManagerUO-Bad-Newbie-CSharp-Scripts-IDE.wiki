[Українська](Runtime-API-33-Lists-and-Globals) · [Русский](RU-Runtime-API-33-Lists-and-Globals) · [English](EN-Runtime-API-33-Lists-and-Globals) · [Deutsch](DE-Runtime-API-33-Lists-and-Globals) · [Français](FR-Runtime-API-33-Lists-and-Globals) · [Italiano](IT-Runtime-API-33-Lists-and-Globals) · [Español](ES-Runtime-API-33-Lists-and-Globals) · [繁體中文](ZH-TW-Runtime-API-33-Lists-and-Globals) · [日本語](JA-Runtime-API-33-Lists-and-Globals) · [한국어](KO-Runtime-API-33-Lists-and-Globals)

# 運行時 API — 列表和全域變量

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-clearbadlocationlist"></a>
### [UO.ClearBadLocationList](ZH-TW-UO-Topic-search#uo-clearbadlocationlist)

[搜尋](ZH-TW-UO-Topic-search)

清除探路者使用的不可通行點清單。

<a id="api-uo-clearbadobjectlist"></a>
### [UO.ClearBadObjectList](ZH-TW-UO-Topic-search#uo-clearbadobjectlist)

[搜尋](ZH-TW-UO-Topic-search)

清除探路者使用的不可通行對象清單。

<a id="api-uo-getglobal"></a>
### [UO.GetGlobal](ZH-TW-UO-Topic-profiles-configuration#uo-getglobal)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

從指定的 GlobalRegion 傳回全域變數 VarName 的值。

<a id="api-uo-glistclear"></a>
### [UO.GListClear](ZH-TW-UO-Topic-profiles-configuration#uo-glistclear)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

清除給定運行時的名稱/值對的本地列表。不清除遊戲容器或其他行程的全域變數。

<a id="api-uo-glistget"></a>
### [UO.GListGet](ZH-TW-UO-Topic-profiles-configuration#uo-glistget)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

從本地 GList 按名稱傳回值，以不區分大小寫的方式比較名稱。如果沒有名稱，則回傳0。

<a id="api-uo-glistposname"></a>
### [UO.GListPosName](ZH-TW-UO-Topic-profiles-configuration#uo-glistposname)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

傳回位於 0 索引處的 GList 元素的名稱。無法存取的索引會傳回空字串。

<a id="api-uo-glistposvalue"></a>
### [UO.GListPosValue](ZH-TW-UO-Topic-profiles-configuration#uo-glistposvalue)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

傳回 0 索引處的 GList 元素的值。無法存取的索引返回0。

<a id="api-uo-glistset"></a>
### [UO.GListSet](ZH-TW-UO-Topic-profiles-configuration#uo-glistset)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

將名稱/值對新增至本機 GList 或取代現有名稱的值。名稱比較不區分大小寫。

<a id="api-uo-glistsize"></a>
### [UO.GListSize](ZH-TW-UO-Topic-profiles-configuration#uo-glistsize)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

傳回本地 GList 中名稱/值對的數量。

<a id="api-uo-partymemberslist"></a>
### [UO.PartyMembersList](ZH-TW-UO-Topic-party#uo-partymemberslist)

[隊伍](ZH-TW-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-setglobal"></a>
### [UO.SetGlobal](ZH-TW-UO-Topic-profiles-configuration#uo-setglobal)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

在指定範圍內設定全域變數的值。
