[Українська](Runtime-API-34-Tiles-and-Statics) · [Русский](RU-Runtime-API-34-Tiles-and-Statics) · [English](EN-Runtime-API-34-Tiles-and-Statics) · [Deutsch](DE-Runtime-API-34-Tiles-and-Statics) · [Français](FR-Runtime-API-34-Tiles-and-Statics) · [Italiano](IT-Runtime-API-34-Tiles-and-Statics) · [Español](ES-Runtime-API-34-Tiles-and-Statics) · [繁體中文](ZH-TW-Runtime-API-34-Tiles-and-Statics) · [日本語](JA-Runtime-API-34-Tiles-and-Statics) · [한국어](KO-Runtime-API-34-Tiles-and-Statics)

# 運轉時 API — 安靜且靜態

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-adduserstatic"></a>
### [UO.AddUserStatic](ZH-TW-UO-Topic-world-geometry#uo-adduserstatic)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

將自訂靜態條目新增至本機腳本狀態。數字graphic用於探路器進行局部障礙物檢查；該物件不是在伺服器上建立的。使用未編號文字的雙參數呼叫會保留舊值，並且不會在路徑查找器中新增靜態。


<a id="api-uo-clearuserstatics"></a>
### [UO.ClearUserStatics](ZH-TW-UO-Topic-world-geometry#uo-clearuserstatics)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

刪除所有使用者靜態運行時條目和本機靜態管理器物件。


<a id="api-uo-getlandscapetile"></a>
### [UO.GetLandscapeTile](ZH-TW-UO-Topic-world-geometry#uo-getlandscapetile)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

讀取目前卡的一格的土地。


<a id="api-uo-getlandtileat"></a>
### [UO.GetLandTileAt](ZH-TW-UO-Topic-world-geometry#uo-getlandtileat)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

傳回所選單元格的擴充土地記錄。


<a id="api-uo-getlandtiledata"></a>
### [UO.GetLandTileData](ZH-TW-UO-Topic-world-geometry#uo-getlandtiledata)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

從tiledata讀取擴展的土地參考記錄。


<a id="api-uo-getstaticart"></a>
### [UO.GetStaticArt](ZH-TW-UO-Topic-world-geometry#uo-getstaticart)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

從已安裝的 Ultima Online 圖形檔案中取得單一圖形影像，並將其以 BMP 格式返回記憶體。對於檢查遊戲資源、圖示大小、讀取像素顏色以及比較項目的彩色版本非常有用。該命令本身不會打開視窗、儲存檔案或搜尋世界中的項目。


<a id="api-uo-getstatictileat"></a>
### [UO.GetStaticTileAt](ZH-TW-UO-Topic-world-geometry#uo-getstatictileat)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

傳回所選儲存格上方一筆記錄的擴充記錄。


<a id="api-uo-getstatictiledata"></a>
### [UO.GetStaticTileData](ZH-TW-UO-Topic-world-geometry#uo-getstatictiledata)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

從tiledata讀取靜態擴充引用條目graphic。


<a id="api-uo-getstatictiles"></a>
### [UO.GetStaticTiles](ZH-TW-UO-Topic-world-geometry#uo-getstatictiles)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

讀取目前地圖的一個儲存格中地面以上的條目。


<a id="api-uo-gettileflags"></a>
### [UO.GetTileFlags](ZH-TW-UO-Topic-world-geometry#uo-gettileflags)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

從tiledata條目中讀取屬性位元遮罩graphic。


<a id="api-uo-gettileheight"></a>
### [UO.GetTileHeight](ZH-TW-UO-Topic-world-geometry#uo-gettileheight)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

從tiledata條目中讀取高度graphic。


<a id="api-uo-gettilename"></a>
### [UO.GetTileName](ZH-TW-UO-Topic-world-geometry#uo-gettilename)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

從tiledata條目中讀取名稱graphic。


<a id="api-uo-gettilexym"></a>
### [UO.GetTileXYM](ZH-TW-UO-Topic-world-geometry#uo-gettilexym)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

從目前載入的遊戲卡的單元格的物件鏈中讀取符合的graphicID。


<a id="api-uo-getuserstatic"></a>
### [UO.GetUserStatic](ZH-TW-UO-Topic-world-geometry#uo-getuserstatic)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

讀取已儲存的使用者靜態記錄。


<a id="api-uo-getuserstatics"></a>
### [UO.GetUserStatics](ZH-TW-UO-Topic-world-geometry#uo-getuserstatics)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

讀取狀態。 UserStatics。


<a id="api-uo-infotile"></a>
### [UO.InfoTile](ZH-TW-UO-Topic-diagnostics-introspection#uo-infotile)

[診斷與自省](ZH-TW-UO-Topic-diagnostics-introspection)

如果沒有參數，則可以選擇土地或靜態圖塊並顯示有關所選圖塊的資訊。物品或角色不被視為此類圖塊。帶有座標的表單在日誌中顯示目前地圖的儲存格資訊；如果沒有互動式選擇，則使用角色的座標。

<a id="api-uo-isminetile"></a>
### [UO.IsMineTile](ZH-TW-UO-Topic-world-geometry-Part-2#uo-isminetile)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

根據本地地圖資料檢查單元格的特徵。


<a id="api-uo-istreetile"></a>
### [UO.IsTreeTile](ZH-TW-UO-Topic-world-geometry-Part-2#uo-istreetile)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

根據本地地圖資料檢查單元格的特徵。


<a id="api-uo-iswatertile"></a>
### [UO.IsWaterTile](ZH-TW-UO-Topic-world-geometry-Part-2#uo-iswatertile)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

根據本地地圖資料檢查單元格的特徵。


<a id="api-uo-lasttile"></a>
### [UO.LastTile](ZH-TW-UO-Topic-targeting#uo-lasttile)

[Targeting](ZH-TW-UO-Topic-targeting)

讀取最後儲存的圖塊目標。


<a id="api-uo-privategettile"></a>
### [UO.PrivateGetTile](ZH-TW-UO-Topic-world-geometry-Part-2#uo-privategettile)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

在本地單元格的給定範圍內搜尋第一個 graphic。


<a id="api-uo-readstaticsxy"></a>
### [UO.ReadStaticsXY](ZH-TW-UO-Topic-world-geometry-Part-2#uo-readstaticsxy)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

讀取單元中目前卡片的平面靜態記錄。


<a id="api-uo-userstaticexists"></a>
### [UO.UserStaticExists](ZH-TW-UO-Topic-world-geometry-Part-2#uo-userstaticexists)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

檢查使用者靜態記錄中是否存在ID。
