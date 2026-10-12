[Українська](Runtime-API-14-Coordinates) · [Русский](RU-Runtime-API-14-Coordinates) · [English](EN-Runtime-API-14-Coordinates) · [Deutsch](DE-Runtime-API-14-Coordinates) · [Français](FR-Runtime-API-14-Coordinates) · [Italiano](IT-Runtime-API-14-Coordinates) · [Español](ES-Runtime-API-14-Coordinates) · [繁體中文](ZH-TW-Runtime-API-14-Coordinates) · [日本語](JA-Runtime-API-14-Coordinates) · [한국어](KO-Runtime-API-14-Coordinates)

# 運行時 API — 座標

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-getx"></a>
### [UO.GetX](ZH-TW-UO-Topic-world-geometry#uo-getx)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

傳回具有指定 ObjID 的物件或行動裝置的 X 座標。

<a id="api-uo-gety"></a>
### [UO.GetY](ZH-TW-UO-Topic-world-geometry#uo-gety)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

傳回具有指定 ObjID 的物件或行動裝置的 Y 座標。

<a id="api-uo-getyellowbar"></a>
### [UO.GetYellowBar](ZH-TW-UO-Topic-character-Part-3#uo-getyellowbar)

[人物](ZH-TW-UO-Topic-character)

如果載入的角色設定了黃色生命條標誌（IsYellowHits），則回傳1，否則回傳0。這是一個客戶端標誌，而不是伺服器無懈可擊的獨立證明。

<a id="api-uo-getz"></a>
### [UO.GetZ](ZH-TW-UO-Topic-world-geometry-Part-2#uo-getz)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

傳回具有指定 ObjID 的物件或行動裝置的 Z 座標（高度）。

<a id="api-uo-lasttargetx"></a>
### [UO.LastTargetX](ZH-TW-UO-Topic-targeting#uo-lasttargetx)

[Targeting](ZH-TW-UO-Topic-targeting)

傳回載入物件LastTarget的遊戲座標X。

<a id="api-uo-lasttargety"></a>
### [UO.LastTargetY](ZH-TW-UO-Topic-targeting#uo-lasttargety)

[Targeting](ZH-TW-UO-Topic-targeting)

傳回載入物件LastTarget的遊戲座標Y。

<a id="api-uo-waittargetxyz"></a>
### [UO.WaitTargetXYZ](ZH-TW-UO-Topic-targeting#uo-waittargetxyz)

[Targeting](ZH-TW-UO-Topic-targeting)

將 x,y,z 座標放入伺服器目標回應佇列中，其中graphic/type=0。使用遊戲地圖座標，而不是螢幕像素。
