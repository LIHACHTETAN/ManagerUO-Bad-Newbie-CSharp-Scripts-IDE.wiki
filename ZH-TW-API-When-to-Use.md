# 何時使用 UO 命令

[Коли використовувати команди UO](API-When-to-Use) · [When to use UO commands](EN-API-When-to-Use) · [Когда использовать команды UO](RU-API-When-to-Use) · [Wann UO-Befehle sinnvoll sind](DE-API-When-to-Use) · [Quand utiliser les commandes UO](FR-API-When-to-Use) · [Quando usare i comandi UO](IT-API-When-to-Use) · [Cuándo usar los comandos UO](ES-API-When-to-Use) · [何時使用 UO 命令](ZH-TW-API-When-to-Use) · [UO コマンドの使いどころ](JA-API-When-to-Use) · [UO 명령을 쓰는 경우](KO-API-When-to-Use)

[A–Z](ZH-TW-Runtime-API-Alphabetical-Index)

## 角色與物品

| 命令 | 適用情況 |
| --- | --- |
| [UO.GetHP](ZH-TW-UO-Topic-character-Part-2#uo-gethp) · [UO.GetMaxHP](ZH-TW-UO-Topic-character-Part-2#uo-getmaxhp) | 治療或撤退之前，將目前與最大生命值和設定的門檻比較。 |
| [UO.FindType](ZH-TW-UO-Topic-search-Part-2#uo-findtype) · [UO.GetFoundItems](ZH-TW-UO-Topic-search-Part-2#uo-getfounditems) | 尋找已知物品類型時使用 FindType，需要該次搜尋的全部相符結果時立即呼叫 GetFoundItems。 |
| [UO.GetWorldItems](ZH-TW-UO-Topic-search-Part-2#uo-getworlditems) | 呼叫一次 GetWorldItems 取得篩選後的已載入物品清單，之後重複使用該清單。 |

## 移動與目標

| 命令 | 適用情況 |
| --- | --- |
| [UO.MoveXY](ZH-TW-UO-Topic-movement#uo-movexy) · [UO.MoveXYZ](ZH-TW-UO-Topic-movement#uo-movexyz) | 已知 X/Y 目的地時使用 MoveXY。若有指定的高度或樓層，使用 MoveXYZ。 |
| [UO.GetPathArray3D](ZH-TW-UO-Topic-movement#uo-getpatharray3d) | 若要比較步數或確認是否可到達目的地，可先計算路徑而不移動角色。 |
| [UO.Follow](ZH-TW-UO-Topic-movement#uo-follow) · [UO.FollowState](ZH-TW-API-UO-FollowState) · [UO.MoverStop](ZH-TW-UO-Topic-movement#uo-moverstop) | 一邊移動一邊執行其他程式碼時使用 Follow，以 FollowState 查詢狀態或以 MoverStop 停止，再另行確認有沒有抵達座標。 |
| [UO.moveHiddenObstacleRadius](ZH-TW-API-UO-moveHiddenObstacleRadius) | 伺服器拒絕某個步伐而需要更大的繞行範圍時，請在移動前設定半徑。一般的牆和門依照原有的尋路規則處理。 |
| [UO.WaitTargetObject](ZH-TW-UO-Topic-targeting#uo-waittargetobject) · [UO.CancelTarget](ZH-TW-UO-Topic-targeting#uo-canceltarget) | 用 WaitTargetObject 為下一次動作準備已知物件。動作結束或放棄後，使用 CancelTarget 清除殘留游標。 |

## 訊息、視窗與工作階段

| 命令 | 適用情況 |
| --- | --- |
| [UO.Print](ZH-TW-UO-Topic-client-ui#uo-print) · [UO.CharPrint](ZH-TW-UO-Topic-client-ui#uo-charprint) · [UO.UOSay](ZH-TW-UO-Topic-speech-chat#uo-uosay) | 使用 `Print` 在遊戲視窗左下角和日誌顯示腳本狀態。`CharPrint` 會在可見物件上方顯示文字。`UOSay` 會將發言送到遊戲伺服器。 |
| [UO.WaitJournalLine](ZH-TW-UO-Topic-journal-Part-2#uo-waitjournalline) · [UO.WaitJournalLineSystem](ZH-TW-UO-Topic-journal-Part-2#uo-waitjournallinesystem) | 若動作預期會產生一行日誌，先記錄動作開始的時間，再使用 `WaitJournalLine`。要搜尋系統行時使用 `WaitJournalLineSystem`。以毫秒指定正值可限制等候時間，0 表示無限期等候。 |
| [UO.Info](ZH-TW-UO-Topic-diagnostics-introspection#uo-info) · [UO.InfoColor](ZH-TW-UO-Topic-diagnostics-introspection#uo-infocolor) · [UO.InfoTile](ZH-TW-UO-Topic-diagnostics-introspection#uo-infotile) | 物件詳細資料用 `Info`，色調用 `InfoColor`，地圖格用 `InfoTile`。在圖形用戶端不帶引數呼叫時會開啟目標選擇。腳本可傳入已知序號或座標，再使用傳回的文字。 |
| [UO.WaitForTarget](ZH-TW-UO-Topic-targeting#uo-waitfortarget) · [UO.CancelTarget](ZH-TW-UO-Topic-targeting#uo-canceltarget) · [UO.CancelWaitTarget](ZH-TW-UO-Topic-targeting#uo-cancelwaittarget) | 觸發需要目標游標的動作後，用 `WaitForTarget` 設定以毫秒為單位的等候上限，選擇目標前先確認結果。游標仍開啟時，`CancelTarget` 會關閉游標並清空目標佇列，`CancelWaitTarget` 只清空佇列。 |
| [UO.WaitMenu](ZH-TW-UO-Topic-menus-context-menus#uo-waitmenu) · [UO.CancelMenu](ZH-TW-UO-Topic-menus-context-menus#uo-cancelmenu) | 要選擇舊式選單的項目，請在開啟選單之前用 `WaitMenu` 登記標題及選項文字，以準備自動回覆。不再需要時，用 `CancelMenu` 清除等待中的選單掛鉤。 |
| [UO.GetGumpsCount](ZH-TW-UO-Topic-gumps#uo-getgumpscount) · [UO.GetGumpInfo](ZH-TW-UO-Topic-gumps#uo-getgumpinfo) · [UO.NumGumpButton](ZH-TW-UO-Topic-gumps#uo-numgumpbutton) | 開啟 gump 對話框時，用 `GetGumpsCount` 取得視窗數量，再用 `GetGumpInfo` 找到正確視窗。將目前索引和按鈕 ID 傳給 `NumGumpButton`。視窗清單變動後請重新確認索引。 |
| [UO.Connect](ZH-TW-UO-Topic-client-connection#uo-connect) · [UO.Connected](ZH-TW-UO-Topic-client-connection#uo-connected) · [UO.Disconnect](ZH-TW-UO-Topic-client-connection#uo-disconnect) | 用 `Connect` 請求手動登入。登入在送出請求後才會完成，因此在遊戲世界執行動作前先確認 `Connected`。`Disconnect` 會切斷遊戲連線，若啟用自動重連，連線可能會再次建立。 |
| [UO.SetARStatus](ZH-TW-UO-Topic-character-Part-4#uo-setarstatus) · [UO.SetPauseScriptOnDisconnectStatus](ZH-TW-UO-Topic-scripts-runtime#uo-setpausescriptondisconnectstatus) | 用 `SetARStatus(1)` 啟用自動重連。如果斷線期間要暫停腳本，請另外設定 `SetPauseScriptOnDisconnectStatus(1)`。暫停和重連是各自獨立的設定。 |
| [UO.StartScript](ZH-TW-UO-Topic-scripts-runtime#uo-startscript) · [UO.GetScriptsList](ZH-TW-UO-Topic-scripts-runtime#uo-getscriptslist) · [UO.GetScriptState](ZH-TW-UO-Topic-scripts-runtime#uo-getscriptstate) | 用 `StartScript` 按路徑啟動已儲存的檔案。`0xFFFF` 表示啟動失敗。成功時會傳回腳本數量，因此請用 `GetScriptsList` 取得目前索引，再交給 `GetScriptState`。 |
| [UO.SetGlobalShared](ZH-TW-API-UO-SetGlobalShared) · [UO.GetGlobalShared](ZH-TW-API-UO-GetGlobalShared) | 使用同一儲存區的設定檔若要共享少量狀態，可用 `SetGlobalShared` 寫入，用 `GetGlobalShared` 讀取。索引鍵不存在時會傳回 `N/A`。值變更時才寫入，以免重複寫檔。 |
