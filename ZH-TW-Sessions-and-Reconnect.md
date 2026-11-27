[Українська](Sessions-and-Reconnect) · [Русский](RU-Sessions-and-Reconnect) · [English](EN-Sessions-and-Reconnect) · [Deutsch](DE-Sessions-and-Reconnect) · [Français](FR-Sessions-and-Reconnect) · [Italiano](IT-Sessions-and-Reconnect) · [Español](ES-Sessions-and-Reconnect) · [繁體中文](ZH-TW-Sessions-and-Reconnect) · [日本語](JA-Sessions-and-Reconnect) · [한국어](KO-Sessions-and-Reconnect)

# 遊戲工作階段與重新連線

V65.0.3 變更內容.

## 離線 Play

選擇已啟用 C# 的設定檔，並將檔案載入其指令碼清單。按檔案列的 **Play** 即可在離線工作階段執行初始程式碼。需要遊戲世界的操作請先連線設定檔，或在指令碼內呼叫 `UO.Connect()`。 連線是非同步的。執行遊戲動作前請檢查 `UO.Connected()`。

## 遊戲視窗

**開啟遊戲用戶端**會在獨立的圖形程序顯示已連線角色的目前世界。關閉視窗或其停止回應時，連線與指令碼會留在工作階段。重新開啟使用目前的世界狀態，無需累積重播記錄。先前的伺服器對話框可能需要重新開啟。

## 連線中斷

若啟用了自動重新連線，程式會使用設定檔的等待時間。現有的指令碼執行會保留。已設定 `UO.SetPauseScriptOnDisconnectStatus(1)` 的指令碼會等待連線恢復再繼續。手動斷開伺服器會保留離線工作階段並停止自動重試。**結束工作階段**會停止工作階段和指令碼。

## 選擇與建立角色

手動登入時可在 Manager 選擇角色。若伺服器允許建立角色，**建立角色**會顯示可用選項。Manager 會等待伺服器確認。

## 錯誤編號

可在錯誤參考資料查找訊息中的編號。診斷 ID 可用來識別本機報告中的特定事件。

## 資料儲存位置

設定檔目錄、設定和指令碼清單通常保存在程式旁的 `Game Manager`。受管理的客戶端使用 `Data/Client` 與 `Data/Profiles`。請另外備份自行建立的指令碼。

[錯誤編號與解決方式](ZH-TW-Errors)
