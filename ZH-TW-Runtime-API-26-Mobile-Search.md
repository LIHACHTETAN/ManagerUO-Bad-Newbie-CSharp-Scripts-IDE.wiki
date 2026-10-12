[Українська](Runtime-API-26-Mobile-Search) · [Русский](RU-Runtime-API-26-Mobile-Search) · [English](EN-Runtime-API-26-Mobile-Search) · [Deutsch](DE-Runtime-API-26-Mobile-Search) · [Français](FR-Runtime-API-26-Mobile-Search) · [Italiano](IT-Runtime-API-26-Mobile-Search) · [Español](ES-Runtime-API-26-Mobile-Search) · [繁體中文](ZH-TW-Runtime-API-26-Mobile-Search) · [日本語](JA-Runtime-API-26-Mobile-Search) · [한국어](KO-Runtime-API-26-Mobile-Search)

# 運行時API - 搜尋字符

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-findbynotoriety"></a>
### [UO.FindByNotoriety](ZH-TW-UO-Topic-search#uo-findbynotoriety)

[搜尋](ZH-TW-UO-Topic-search)

按距離和知名度遮罩搜尋已載入的角色。返回serial或0。接受 2 到 32 參數：距離和最多 31 知名度值。掩碼也可以作為字串或陣列傳遞；套用一般搜尋過濾器。

<a id="api-uo-findmobile"></a>
### [UO.FindMobile](ZH-TW-UO-Topic-search-Part-2#uo-findmobile)

使用聯合字串過濾器尋找一個最接近的載入角色/生物。球員本人被排除在外。

使用逐漸縮小的狀態/範圍/垂直/方向/種類過濾器搜尋載入的 ClassicUO 手機。零參數形式相當於所有過濾器設定為“all”。當沒有 mobile 匹配時，返回選定的 mobile serial 或 0。
