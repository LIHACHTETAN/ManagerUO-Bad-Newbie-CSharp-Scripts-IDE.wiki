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

Reads the actual loaded ClassicUO multi/house component collection. Each returned component is a C# array with this layout:

<a id="api-uo-getmultipartsatposition"></a>
### [UO.GetMultiPartsAtPosition](ZH-TW-UO-Topic-multis-houses#uo-getmultipartsatposition)

[多用途住宅](ZH-TW-UO-Topic-multis-houses)

搜尋目前載入的每個 ClassicUO house/multi 並傳回位於請求的 world 圖塊處的元件。每個組件都使用與`GetMultiAllParts`相同的佈局：

<a id="api-uo-getmultis"></a>
### [UO.GetMultis](ZH-TW-UO-Topic-multis-houses#uo-getmultis)

[多用途住宅](ZH-TW-UO-Topic-multis-houses)

傳回客戶端為其定義 IsHouse 的已載入世界物件的陣列 serial。這是一個數字識別碼數組，而不是 Pascal TMultiItem 條目。對於特定的多組件，請使用GetMultiAllParts。

<a id="api-uo-getworldcell"></a>
### [UO.GetWorldCell](ZH-TW-UO-Topic-world-geometry#uo-getworldcell)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

傳回儲存格 x,y 處的陸地、靜態和載入的世界項目的記錄陣列。如果沒有地圖，則使用目前地圖。每個條目描述了圖層類型、serial、graphic、座標、顏色和tiledata屬性；它是一個記錄數組，而不是一個字串serial。

<a id="api-uo-getworlditems"></a>
### [UO.GetWorldItems](ZH-TW-UO-Topic-search-Part-2#uo-getworlditems)

[搜尋](ZH-TW-UO-Topic-search)

Enumerates world/container Item objects and applies type/hue/distance/container/Z plus optional nearest ordering.

<a id="api-uo-isworldcellpassable"></a>
### [UO.IsWorldCellPassable](ZH-TW-UO-Topic-world-geometry-Part-2#uo-isworldcellpassable)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

Evaluates passability against the currently loaded world/map data and uses the destination Z input in the passability result/fallback semantics.

<a id="api-uo-useworldobject"></a>
### [UO.UseWorldObject](ZH-TW-UO-Topic-items-Part-2#uo-useworldobject)

[物品](ZH-TW-UO-Topic-items)

解析serial或儲存的名稱，然後透過UseObject應用物件（雙擊）。 UseWorldObject 是UserObject 的別名。這不是創建一個新的世界物件。
