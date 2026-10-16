[Українська](Runtime-API-29-Items) · [Русский](RU-Runtime-API-29-Items) · [English](EN-Runtime-API-29-Items) · [Deutsch](DE-Runtime-API-29-Items) · [Français](FR-Runtime-API-29-Items) · [Italiano](IT-Runtime-API-29-Items) · [Español](ES-Runtime-API-29-Items) · [繁體中文](ZH-TW-Runtime-API-29-Items) · [日本語](JA-Runtime-API-29-Items) · [한국어](KO-Runtime-API-29-Items)

# 運行時 API - 物品

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-addtype"></a>
### [UO.AddType](ZH-TW-UO-Topic-items#uo-addtype)

[物品](ZH-TW-UO-Topic-items)

儲存項目或正文圖形類型mobile的友善名稱。例如，在UO.AddType("bandage", 0x0E21)之後，您可以透過名稱「bandage」搜尋或使用繃帶，而無需在每行重複數字type。這是設定一個名稱→圖形映射，而不是建立一個專案或記住一個特定的ID。


<a id="api-uo-count"></a>
### [UO.Count](ZH-TW-UO-Topic-search#uo-count)

[搜尋](ZH-TW-UO-Topic-search)

執行搜尋並彙總找到的項目的單位。


<a id="api-uo-countex"></a>
### [UO.CountEx](ZH-TW-UO-Topic-search#uo-countex)

[搜尋](ZH-TW-UO-Topic-search)

執行搜尋並彙總找到的項目的單位。


<a id="api-uo-countground"></a>
### [UO.CountGround](ZH-TW-UO-Topic-search#uo-countground)

[搜尋](ZH-TW-UO-Topic-search)

執行搜尋並彙總找到的項目的單位。


<a id="api-uo-deleteobject"></a>
### [UO.DeleteObject](ZH-TW-UO-Topic-items#uo-deleteobject)

[物品](ZH-TW-UO-Topic-items)

從運行時表中刪除儲存的物件名稱。


<a id="api-uo-dragitem"></a>
### [UO.DragItem](ZH-TW-UO-Topic-items#uo-dragitem)

[物品](ZH-TW-UO-Topic-items)

拾取特定項目並在運行時記住 DropItem。


<a id="api-uo-euo2type"></a>
### [UO.EUO2Type](ZH-TW-UO-Topic-conversion-compatibility#uo-euo2type)

[轉換與相容性](ZH-TW-UO-Topic-conversion-compatibility)

以 A=0 解碼基數 26 中的 EasyUO 文字表示法。


<a id="api-uo-getfounditems"></a>
### [UO.GetFoundItems](ZH-TW-UO-Topic-search-Part-2#uo-getfounditems)

[搜尋](ZH-TW-UO-Topic-search)

建立上次正常搜尋的清單ID的副本。


<a id="api-uo-getserial"></a>
### [UO.GetSerial](ZH-TW-UO-Topic-items#uo-getserial)

[物品](ZH-TW-UO-Topic-items)

將物件名稱解析為其 serial 並將 serial 格式化為十六進位字串。


<a id="api-uo-gettype"></a>
### [UO.GetType](ZH-TW-UO-Topic-items#uo-gettype)

[物品](ZH-TW-UO-Topic-items)

讀取項目的數字 graphic 或字元的 body。


<a id="api-uo-getwordcount"></a>
### [UO.GetWordCount](ZH-TW-UO-Topic-files-json-data#uo-getwordcount)

[檔案/JSON/資料](ZH-TW-UO-Topic-files-json-data)

計算非空白文字欄位的數量。允许您在解析之前检查坐标数并确定列表枚举的边界。


<a id="api-uo-isobjectexists"></a>
### [UO.IsObjectExists](ZH-TW-UO-Topic-items#uo-isobjectexists)

[物品](ZH-TW-UO-Topic-items)

檢查客戶端本地世界中是否存在未刪除的物件。


<a id="api-uo-lastobject"></a>
### [UO.LastObject](ZH-TW-UO-Topic-items#uo-lastobject)

[物品](ZH-TW-UO-Topic-items)

讀取上次使用的物件的serial。


<a id="api-uo-linecount"></a>
### [UO.LineCount](ZH-TW-UO-Topic-journal#uo-linecount)

[Journal](ZH-TW-UO-Topic-journal)

讀取上次搜尋中符合的行數。


<a id="api-uo-linemsgtype"></a>
### [UO.LineMsgType](ZH-TW-UO-Topic-journal#uo-linemsgtype)

[Journal](ZH-TW-UO-Topic-journal)

傳回所選日誌條目的網路訊息類型。


<a id="api-uo-linetype"></a>
### [UO.LineType](ZH-TW-UO-Topic-journal#uo-linetype)

[Journal](ZH-TW-UO-Topic-journal)

傳回所選日誌條目的文字類別。


<a id="api-uo-makefakeitem"></a>
### [UO.MakeFakeItem](ZH-TW-UO-Topic-items#uo-makefakeitem)

[物品](ZH-TW-UO-Topic-items)

僅建立或修改本機客戶端專案。


<a id="api-uo-receiveobjectname"></a>
### [UO.ReceiveObjectName](ZH-TW-UO-Topic-items-Part-2#uo-receiveobjectname)

[物品](ZH-TW-UO-Topic-items)

透過點選請求來請求物件的名稱。


<a id="api-uo-setbadobject"></a>
### [UO.SetBadObject](ZH-TW-UO-Topic-search-Part-2#uo-setbadobject)

[搜尋](ZH-TW-UO-Topic-search)

從以下路徑中排除並查詢由graphic和hue所選的載入世界物件周圍的單元格路徑。
