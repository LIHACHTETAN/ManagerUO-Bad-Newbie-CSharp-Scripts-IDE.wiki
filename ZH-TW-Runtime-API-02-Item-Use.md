[Українська](Runtime-API-02-Item-Use) · [Русский](RU-Runtime-API-02-Item-Use) · [English](EN-Runtime-API-02-Item-Use) · [Deutsch](DE-Runtime-API-02-Item-Use) · [Français](FR-Runtime-API-02-Item-Use) · [Italiano](IT-Runtime-API-02-Item-Use) · [Español](ES-Runtime-API-02-Item-Use) · [繁體中文](ZH-TW-Runtime-API-02-Item-Use) · [日本語](JA-Runtime-API-02-Item-Use) · [한국어](KO-Runtime-API-02-Item-Use)

# 運行時 API - 使用項目

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-useitemonmobile"></a>
### [UO.UseItemOnMobile](ZH-TW-UO-Topic-items-Part-2#uo-useitemonmobile)

[物品](ZH-TW-UO-Topic-items)

準備角色的目標並使用該物品。


<a id="api-uo-useobject"></a>
### [UO.UseObject](ZH-TW-UO-Topic-items-Part-2#uo-useobject)

[物品](ZH-TW-UO-Topic-items)

請求serial使用物件。橋接呼叫GameActions.DoubleClick；未搜尋該項目type。


<a id="api-uo-usetype"></a>
### [UO.UseType](ZH-TW-UO-Topic-items-Part-2#uo-usetype)

[物品](ZH-TW-UO-Topic-items)

找到所需的graphic/type中的一項並應用它。例如，喝背包中的藥水、打開附近的背包或使用選定容器中的物品。該指令不會搜尋或移動角色。如果某個項目需要範圍，則必須單獨準備目標。
