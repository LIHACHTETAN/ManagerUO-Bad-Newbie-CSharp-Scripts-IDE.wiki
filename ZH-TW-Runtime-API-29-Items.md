[Українська](Runtime-API-29-Items) · [Русский](RU-Runtime-API-29-Items) · [English](EN-Runtime-API-29-Items) · [Deutsch](DE-Runtime-API-29-Items) · [Français](FR-Runtime-API-29-Items) · [Italiano](IT-Runtime-API-29-Items) · [Español](ES-Runtime-API-29-Items) · [繁體中文](ZH-TW-Runtime-API-29-Items) · [日本語](JA-Runtime-API-29-Items) · [한국어](KO-Runtime-API-29-Items)

# 運行時 API - 物品

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-addtype"></a>
### [UO.AddType](ZH-TW-UO-Topic-items#uo-addtype)

[物品](ZH-TW-UO-Topic-items)

類型清單位於「物件類型」標籤中。

<a id="api-uo-count"></a>
### [UO.Count](ZH-TW-UO-Topic-search#uo-count)

[搜尋](ZH-TW-UO-Topic-search)

在角色背包中搜尋 ObjType 類型的物品（僅限頂層，無子容器）並傳回包含堆疊在內的總計數 ( FindFullQuantity )。

<a id="api-uo-countex"></a>
### [UO.CountEx](ZH-TW-UO-Topic-search#uo-countex)

[搜尋](ZH-TW-UO-Topic-search)

在指定容器（僅限頂層，無子容器）中搜尋類型為 ObjType 且顏色為 Color 的項目，並傳回包括堆疊 ( FindFullQuantity ) 在內的總計數。

<a id="api-uo-countground"></a>
### [UO.CountGround](ZH-TW-UO-Topic-search#uo-countground)

[搜尋](ZH-TW-UO-Topic-search)

搜尋地面上類型為 ObjType 的物品並返回包括堆疊在內的總計數 ( FindFullQuantity )。

<a id="api-uo-deleteobject"></a>
### [UO.DeleteObject](ZH-TW-UO-Topic-items#uo-deleteobject)

[物品](ZH-TW-UO-Topic-items)

從運行時表中刪除儲存的物件名稱。物品不會從遊戲世界中刪除。如果沒有名稱，則會報告此情況。

<a id="api-uo-dragitem"></a>
### [UO.DragItem](ZH-TW-UO-Topic-items#uo-dragitem)

[物品](ZH-TW-UO-Topic-items)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-euo2type"></a>
### [UO.EUO2Type](ZH-TW-UO-Topic-conversion-compatibility#uo-euo2type)

[轉換與相容性](ZH-TW-UO-Topic-conversion-compatibility)

將字母條目 EasyUO 解碼為數字標識符。兩個指令都使用DecodeEasyUoId；結果是 int，而不是十六進位字串。

<a id="api-uo-getfounditems"></a>
### [UO.GetFoundItems](ZH-TW-UO-Topic-search-Part-2#uo-getfounditems)

[搜尋](ZH-TW-UO-Topic-search)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getserial"></a>
### [UO.GetSerial](ZH-TW-UO-Topic-items#uo-getserial)

[物品](ZH-TW-UO-Topic-items)

傳回物件參數（預設 - 玩家角色） - 系列。

<a id="api-uo-gettype"></a>
### [UO.GetType](ZH-TW-UO-Topic-items#uo-gettype)

[物品](ZH-TW-UO-Topic-items)

傳回具有指定 ObjID 的物件的藝術類型 (art ID)。

<a id="api-uo-getwordcount"></a>
### [UO.GetWordCount](ZH-TW-UO-Topic-files-json-data#uo-getwordcount)

[檔案/JSON/資料](ZH-TW-UO-Topic-files-json-data)

傳回字串中非空部分的數量。不帶分隔符號時，分隔符號為空白字元；明確指定的非空字串用作確切的分隔符號。

<a id="api-uo-isobjectexists"></a>
### [UO.IsObjectExists](ZH-TW-UO-Topic-items#uo-isobjectexists)

[物品](ZH-TW-UO-Topic-items)

如果本機物件快取中存在指定 ID 的對象，則傳回 true ，否則傳回 false 。

<a id="api-uo-lastobject"></a>
### [UO.LastObject](ZH-TW-UO-Topic-items#uo-lastobject)

[物品](ZH-TW-UO-Topic-items)

傳回透過 UseObject、UseType 或類似方法所使用的最後一個物件的序號 (ID)。

<a id="api-uo-linecount"></a>
### [UO.LineCount](ZH-TW-UO-Topic-journal#uo-linecount)

[Journal](ZH-TW-UO-Topic-journal)

傳回上次呼叫 InJournal 或 InJournalBetweenTimes 找到的匹配項數。

<a id="api-uo-linemsgtype"></a>
### [UO.LineMsgType](ZH-TW-UO-Topic-journal#uo-linemsgtype)

[Journal](ZH-TW-UO-Topic-journal)

傳回找到的最後一個日誌條目的訊息類型。

<a id="api-uo-linetype"></a>
### [UO.LineType](ZH-TW-UO-Topic-journal#uo-linetype)

[Journal](ZH-TW-UO-Topic-journal)

傳回找到的最後一個日誌條目的類型代碼。

<a id="api-uo-makefakeitem"></a>
### [UO.MakeFakeItem](ZH-TW-UO-Topic-items#uo-makefakeitem)

[物品](ZH-TW-UO-Topic-items)

Creates or updates a **local client-side ground `Item`** through the ClassicUO `World` item collection. The item is made drawable, receives the requested graphic/hue/count and world coordinates, and uses the current player's Z coordinate. When `serial=0`, C# allocates a free local item serial automatically.

<a id="api-uo-receiveobjectname"></a>
### [UO.ReceiveObjectName](ZH-TW-UO-Topic-items-Part-2#uo-receiveobjectname)

[物品](ZH-TW-UO-Topic-items)

發送對物件的點擊以請求名稱。如果指定超時，則等待非空名稱出現，直到這段時間，檢查至少25 ms；超時（以毫秒為單位）。沒有第二個參數就沒有漫長的等待。該指令不回傳任何內容；用GetName讀出名字。

<a id="api-uo-setbadobject"></a>
### [UO.SetBadObject](ZH-TW-UO-Topic-search-Part-2#uo-setbadobject)

[搜尋](ZH-TW-UO-Topic-search)

將給定類型和顏色的物件標記為在尋路系統的指定半徑內不可通行。
