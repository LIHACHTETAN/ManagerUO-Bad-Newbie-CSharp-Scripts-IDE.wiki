[Українська](Runtime-API-32-World-and-Client) · [Русский](RU-Runtime-API-32-World-and-Client) · [English](EN-Runtime-API-32-World-and-Client) · [Deutsch](DE-Runtime-API-32-World-and-Client) · [Français](FR-Runtime-API-32-World-and-Client) · [Italiano](IT-Runtime-API-32-World-and-Client) · [Español](ES-Runtime-API-32-World-and-Client) · [繁體中文](ZH-TW-Runtime-API-32-World-and-Client) · [日本語](JA-Runtime-API-32-World-and-Client) · [한국어](KO-Runtime-API-32-World-and-Client)

# 運行時 API - 世界與客戶端

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-activatehandle"></a>
### [UO.ActivateHandle](ZH-TW-UO-Topic-client-ui#uo-activatehandle)

[Client UI](ZH-TW-UO-Topic-client-ui)

請求 Windows/SDL 將目前用戶端視窗置於最前面。沒有爭論或結果。這是一個視窗命令，而不是一個專案、技能或目標應用程式；實際焦點取決於視窗系統。

<a id="api-uo-getmultiallparts"></a>
### [UO.GetMultiAllParts](ZH-TW-UO-Topic-multis-houses#uo-getmultiallparts)

[多用途住宅](ZH-TW-UO-Topic-multis-houses)

讀取一棟房屋的某個組成部分的記錄。


<a id="api-uo-getmultipartsatposition"></a>
### [UO.GetMultiPartsAtPosition](ZH-TW-UO-Topic-multis-houses#uo-getmultipartsatposition)

[多用途住宅](ZH-TW-UO-Topic-multis-houses)

讀取指定世界單位中房屋的組成部分。


<a id="api-uo-getmultis"></a>
### [UO.GetMultis](ZH-TW-UO-Topic-multis-houses#uo-getmultis)

[多用途住宅](ZH-TW-UO-Topic-multis-houses)

客戶端識別為 home/multi 的已載入物件清單。


<a id="api-uo-getworldcell"></a>
### [UO.GetWorldCell](ZH-TW-UO-Topic-world-geometry#uo-getworldcell)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

讀取所選區域中的擴展地面記錄、地面記錄和載入的世界項目。


<a id="api-uo-getworlditems"></a>
### [UO.GetWorldItems](ZH-TW-UO-Topic-search-Part-2#uo-getworlditems)

[搜尋](ZH-TW-UO-Topic-search)

返回世界專案或選定容器的陣列ID。


<a id="api-uo-isworldcellpassable"></a>
### [UO.IsWorldCellPassable](ZH-TW-UO-Topic-world-geometry-Part-2#uo-isworldcellpassable)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

檢查到相鄰世界單元的一個轉換並返回可通過的標誌以及高度。


<a id="api-uo-useworldobject"></a>
### [UO.UseWorldObject](ZH-TW-UO-Topic-items-Part-2#uo-useworldobject)

[物品](ZH-TW-UO-Topic-items)

啟用serialOrName到GetObject並呼叫UseObject。字串名稱是物件別名，而不是名稱graphic/type。
