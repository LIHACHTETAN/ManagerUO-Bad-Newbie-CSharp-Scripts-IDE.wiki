[Українська](Runtime-API-09-Client-Control) · [Русский](RU-Runtime-API-09-Client-Control) · [English](EN-Runtime-API-09-Client-Control) · [Deutsch](DE-Runtime-API-09-Client-Control) · [Français](FR-Runtime-API-09-Client-Control) · [Italiano](IT-Runtime-API-09-Client-Control) · [Español](ES-Runtime-API-09-Client-Control) · [繁體中文](ZH-TW-Runtime-API-09-Client-Control) · [日本語](JA-Runtime-API-09-Client-Control) · [한국어](KO-Runtime-API-09-Client-Control)

# 運行時 API — 客戶管理

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-click"></a>
### [UO.Click](ZH-TW-UO-Topic-mouse-keyboard#uo-click)

[滑鼠與鍵盤](ZH-TW-UO-Topic-mouse-keyboard)

在物件上按一下（不要與使用十字準線混淆），這通常會顯示該物件的名稱。

<a id="api-uo-clickonobject"></a>
### [UO.ClickOnObject](ZH-TW-UO-Topic-items#uo-clickonobject)

[物品](ZH-TW-UO-Topic-items)

傳送對具有指定 ObjID 的物件的按一下。

<a id="api-uo-clienthide"></a>
### [UO.ClientHide](ZH-TW-UO-Topic-client-ui#uo-clienthide)

[Client UI](ZH-TW-UO-Topic-client-ui)

導致指定的serial透過客戶端橋在本地隱藏。呼叫後回傳1，所以這個結果並不能證明該物件存在或被隱藏。對於互動式選擇，請使用Hide()。

<a id="api-uo-hide"></a>
### [UO.Hide](ZH-TW-UO-Topic-client-ui#uo-hide)

[Client UI](ZH-TW-UO-Topic-client-ui)

如果沒有參數，則使十字準線能夠在本機隱藏項目或字元。 Hide(serial) 在客戶端隱藏指定的載入物件。你無法隱藏自己。伺服器物件未刪除，隱藏技能未套用；伺服器更新可能會使該物件再次可見。

<a id="api-uo-lclick"></a>
### [UO.LClick](ZH-TW-UO-Topic-mouse-keyboard#uo-lclick)

[滑鼠與鍵盤](ZH-TW-UO-Topic-mouse-keyboard)

將指標移到 x,y 並根據命令名稱模擬左/右單擊/雙擊。座標指的是客戶端窗口，而不是遊戲世界的儲存格。

<a id="api-uo-ldblclick"></a>
### [UO.LDblClick](ZH-TW-UO-Topic-mouse-keyboard#uo-ldblclick)

[滑鼠與鍵盤](ZH-TW-UO-Topic-mouse-keyboard)

將指標移到 x,y 並根據命令名稱模擬左/右單擊/雙擊。座標指的是客戶端窗口，而不是遊戲世界的儲存格。

<a id="api-uo-rclick"></a>
### [UO.RClick](ZH-TW-UO-Topic-mouse-keyboard#uo-rclick)

[滑鼠與鍵盤](ZH-TW-UO-Topic-mouse-keyboard)

將指標移到 x,y 並根據命令名稱模擬左/右單擊/雙擊。座標指的是客戶端窗口，而不是遊戲世界的儲存格。

<a id="api-uo-rdblclick"></a>
### [UO.RDblClick](ZH-TW-UO-Topic-mouse-keyboard#uo-rdblclick)

[滑鼠與鍵盤](ZH-TW-UO-Topic-mouse-keyboard)

將指標移到 x,y 並根據命令名稱模擬左/右單擊/雙擊。座標指的是客戶端窗口，而不是遊戲世界的儲存格。
