[Українська](Information-and-Shared-Globals) · [Русский](RU-Information-and-Shared-Globals) · [English](EN-Information-and-Shared-Globals) · [Deutsch](DE-Information-and-Shared-Globals) · [Français](FR-Information-and-Shared-Globals) · [Italiano](IT-Information-and-Shared-Globals) · [Español](ES-Information-and-Shared-Globals) · [繁體中文](ZH-TW-Information-and-Shared-Globals) · [日本語](JA-Information-and-Shared-Globals) · [한국어](KO-Information-and-Shared-Globals)

# Info / Hide / Mount / Global

Info 查詢會將資料傳回腳本；遊戲視窗開啟時，另外顯示欄位名稱與值分開的表格，支援分隔線、選取、Ctrl+C 與捲動。沒有圖形視窗時不建立圖形控制項。報告僅包含用戶端已知資料，無法讀取伺服器私有狀態。

Info 檢查物品或角色；InfoTile 檢查地面與靜態物件；InfoGump 檢查指定伺服器視窗；InfoGumps 列出所有作用中視窗。Info 與 InfoTile 不帶參數時顯示圖形目標游標。無視窗時必須提供 serial 或座標；無參數傳回字串只是選取提示。

Hide 僅在目前用戶端隱藏已載入物件，不使用 Hiding 技能，且不能隱藏玩家自己。無參數時選取目標；serial 直接隱藏；type 與座標選擇符合物件。

Mount 與 Dismount 直接傳送使用物件請求，不需要手動雙擊，也不會套用戰鬥模式攻擊行為。int 是 Mount 層目前物品的 serial，並非成功旗標。伺服器回覆是非同步的：Mount 可能仍回傳 0，Dismount 可能回傳移除前的 serial。請在回覆後檢查 ObjAtLayer("Mount")。

SetGlobal 與 GetGlobal 在所有腳本、設定檔及 Full Client/Client 處理程序之間共用。值為字串；不存在的鍵回傳 "N/A"，鍵區分大小寫；region 形式使用 region/name。Manager/Game Manager/CSharp/globals.json 持久保存，並在跨程序鎖定下重新讀取。Shared 形式使用同一儲存區。

在 C# Scripts IDE 設定前綴；# 僅為範例。參數以空白分隔，引號將文字保留為單一參數。id 是 serial，type 是 graphic。xy x y [z] 選擇該位置第一個已載入物件；只有 type 時選第一個符合物件。InfoTile(x,y,map) 第三個參數是地圖，不是 Z。

InfoGump() 與 InfoGump last / Info Gump Last Gump 讀取最後作用中的伺服器視窗；明確 ID 選擇指定視窗。檢查器不會取代最後的伺服器 gump。InfoGumps 傳回清單，並於圖形視窗開啟時顯示表格。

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
