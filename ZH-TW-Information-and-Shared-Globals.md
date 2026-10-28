[Українська](Information-and-Shared-Globals) · [Русский](RU-Information-and-Shared-Globals) · [English](EN-Information-and-Shared-Globals) · [Deutsch](DE-Information-and-Shared-Globals) · [Français](FR-Information-and-Shared-Globals) · [Italiano](IT-Information-and-Shared-Globals) · [Español](ES-Information-and-Shared-Globals) · [繁體中文](ZH-TW-Information-and-Shared-Globals) · [日本語](JA-Information-and-Shared-Globals) · [한국어](KO-Information-and-Shared-Globals)

# Info / Hide / Mount / Global

呼叫來源決定顯示方式：遊戲圖形聊天指令會開啟含欄位、數值、Ctrl+C 與捲動的表格。一般 C# 腳本只取得報告字串，不開視窗或目標游標，即使遊戲視窗已開啟亦然。僅能讀取用戶端已知資料。

圖形聊天中的無參數 Info 和 InfoTile 會要求選取目標。腳本中的 Info() 讀取最後物件目標或玩家；InfoTile() 讀取玩家腳下的地形。serial、type 和座標可指定物件或地塊。InfoTile(x,y,map) 的第三個參數是地圖編號。

Hide 只在本機隱藏已載入物件，不使用 Hiding 技能。Resend/Resync 清除這種隱藏並還原原先的繪製狀態，重複 Hide 後亦然。物件資料和伺服器 Hidden 旗標不會改變。

Mount 與 Dismount 直接傳送使用物件請求，不需要手動雙擊，也不會套用戰鬥模式攻擊行為。int 是 Mount 層目前物品的 serial，並非成功旗標。伺服器回覆是非同步的：Mount 可能仍回傳 0，Dismount 可能回傳移除前的 serial。請在回覆後檢查 ObjAtLayer("Mount")。

`UO.SetGlobal` 與 `UO.GetGlobal` 在同一可攜式安裝中的所有腳本及設定檔共用一個命名空間，包括線上的 Manager／Full Client／Client 工作階段及離線 IDE。C# 區域變數、欄位與常數仍屬於自己的作用域和執行個體，不會自動成為共用鍵。儲存值為字串；不存在的鍵回傳 `"N/A"`。鍵區分大小寫；`region` 形式使用 `region/name` 組合。共用檔案 `Manager/Game Manager/CSharp/globals.json` 會在跨程序鎖定下重新讀取，且重新啟動後仍保留。Shared 形式明確指向同一儲存區。`Globals` 檢視可獨立於腳本啟動更新共用值，離線 IDE 也適用。

此完整的 `shared-status.csx` 範例寫入共用鍵後再讀取。`status` 變數屬於此 C# 程式碼；`manual.example.status` 鍵則可供其他腳本及設定檔使用。

~~~csharp
string status = "ready";
UO.SetGlobal("manual.example.status", status);
UO.Print(UO.GetGlobal("manual.example.status"));
~~~

在 C# Scripts IDE 設定前綴；# 僅為範例。參數以空白分隔，引號將文字保留為單一參數。id 是 serial，type 是 graphic。xy x y [z] 選擇該位置第一個已載入物件；只有 type 時選第一個符合物件。InfoTile(x,y,map) 第三個參數是地圖，不是 Z。

InfoGump() 讀取最近的伺服器對話框或用戶端視窗。可指定 ID 或索引；last、LastGump 和 Last Gump 表示最近視窗。InfoGumps 傳回清單，排除檢視器本身。只有圖形指令會開啟表格。

- [UO.Info](ZH-TW-API-UO-Info)
- [UO.InfoTile](ZH-TW-API-UO-InfoTile)
- [UO.InfoGump](ZH-TW-API-UO-InfoGump)
- [UO.InfoGumps](ZH-TW-API-UO-InfoGumps)
- [UO.InfoColor](ZH-TW-API-UO-InfoColor)
- [UO.InfoFindList](ZH-TW-API-UO-InfoFindList)
- [UO.Hide](ZH-TW-API-UO-Hide)
- [UO.Mount](ZH-TW-API-UO-Mount)
- [UO.Dismount](ZH-TW-API-UO-Dismount)
- [UO.SetGlobal](ZH-TW-API-UO-SetGlobal)
- [UO.GetGlobal](ZH-TW-API-UO-GetGlobal)
- [UO.SetGlobalShared](ZH-TW-API-UO-SetGlobalShared)
- [UO.GetGlobalShared](ZH-TW-API-UO-GetGlobalShared)
