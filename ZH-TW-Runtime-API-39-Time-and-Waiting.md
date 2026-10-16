[Українська](Runtime-API-39-Time-and-Waiting) · [Русский](RU-Runtime-API-39-Time-and-Waiting) · [English](EN-Runtime-API-39-Time-and-Waiting) · [Deutsch](DE-Runtime-API-39-Time-and-Waiting) · [Français](FR-Runtime-API-39-Time-and-Waiting) · [Italiano](IT-Runtime-API-39-Time-and-Waiting) · [Español](ES-Runtime-API-39-Time-and-Waiting) · [繁體中文](ZH-TW-Runtime-API-39-Time-and-Waiting) · [日本語](JA-Runtime-API-39-Time-and-Waiting) · [한국어](KO-Runtime-API-39-Time-and-Waiting)

# 運行時 API - 時間與等待

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-addrecall"></a>
### [UO.AddRecall](ZH-TW-UO-Topic-magic#uo-addrecall)

[魔法](ZH-TW-UO-Topic-magic)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-callsub"></a>
### [UO.CallSub](ZH-TW-UO-Topic-scripts-runtime#uo-callsub)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

啟動前透過 RegisterRoutine(name, handler) 在目前執行中註冊的 C# 委託。呼叫在助手完成之前返回控制權；一項已註冊的任務不能強加給自己。


<a id="api-uo-connectedtime"></a>
### [UO.ConnectedTime](ZH-TW-UO-Topic-client-connection#uo-connectedtime)

[客戶端與連線](ZH-TW-UO-Topic-client-connection)

返回角色最後一次成功進入世界的日曆標記。協助您了解在繼續執行相同任務之前等待或暫停期間連線是否已變更。


<a id="api-uo-date"></a>
### [UO.Date](ZH-TW-UO-Topic-scripts-runtime#uo-date)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

讀取編號為YYMMDD的電腦本地日曆日期。對於命名一系列日常活動或偵測日期變更很有用。


<a id="api-uo-disconnectedtime"></a>
### [UO.DisconnectedTime](ZH-TW-UO-Topic-client-connection#uo-disconnectedtime)

[客戶端與連線](ZH-TW-UO-Topic-client-connection)

返回上次遊戲連線遺失的日曆標記。需要診斷中斷並估計完成連線的持續時間，而不是確定登入嘗試的次數。


<a id="api-uo-exec"></a>
### [UO.Exec](ZH-TW-UO-Topic-scripts-runtime#uo-exec)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

執行文字遊戲指令或執行註冊的 C# 委託或載入的 C# 檔案。


<a id="api-uo-getping"></a>
### [UO.GetPing](ZH-TW-UO-Topic-client-connection#uo-getping)

[客戶端與連線](ZH-TW-UO-Topic-client-connection)

讀取遊戲伺服器回應延遲。不帶參數，使用最後一個維度；逾時請求新的回應。


<a id="api-uo-getrunmounttimer"></a>
### [UO.GetRunMountTimer](ZH-TW-UO-Topic-movement#uo-getrunmounttimer)

[運動](ZH-TW-UO-Topic-movement)

顯示一匹馬跑步的配置間隔（以毫秒為單位）。對於在暫時放慢速度之前檢查模式、估計時間和保存設定很有用。


<a id="api-uo-getrununmounttimer"></a>
### [UO.GetRunUnMountTimer](ZH-TW-UO-Topic-movement#uo-getrununmounttimer)

[運動](ZH-TW-UO-Topic-movement)

顯示配置的一步步行間隔（以毫秒為單位）。對於在暫時放慢速度之前檢查模式、估計時間和保存設定很有用。


<a id="api-uo-getscriptname"></a>
### [UO.GetScriptName](ZH-TW-UO-Topic-scripts-runtime#uo-getscriptname)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

讀取活動運行的顯示名稱。


<a id="api-uo-getscriptscount"></a>
### [UO.GetScriptsCount](ZH-TW-UO-Topic-scripts-runtime#uo-getscriptscount)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

計算此客戶端中的活動運行。


<a id="api-uo-getscriptslist"></a>
### [UO.GetScriptsList](ZH-TW-UO-Topic-scripts-runtime#uo-getscriptslist)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

傳回目前數字腳本索引。


<a id="api-uo-getscriptstate"></a>
### [UO.GetScriptState](ZH-TW-UO-Topic-scripts-runtime#uo-getscriptstate)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

透過索引讀取執行狀態。


<a id="api-uo-hide"></a>
### [UO.Hide](ZH-TW-UO-Topic-client-ui#uo-hide)

[Client UI](ZH-TW-UO-Topic-client-ui)

如果沒有參數，則使十字準線能夠在本機隱藏項目或字元。 Hide(serial) 在客戶端隱藏指定的載入物件。你無法隱藏自己。伺服器物件未刪除，隱藏技能未套用；伺服器更新可能會使該物件再次可見。

<a id="api-uo-linetime"></a>
### [UO.LineTime](ZH-TW-UO-Topic-journal#uo-linetime)

[Journal](ZH-TW-UO-Topic-journal)

傳回所選日誌條目的日曆時間戳記。


<a id="api-uo-openide"></a>
### [UO.OpenIDE](ZH-TW-UO-Topic-client-ui#uo-openide)

[Client UI](ZH-TW-UO-Topic-client-ui)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-pauseresumescript"></a>
### [UO.PauseResumeScript](ZH-TW-UO-Topic-scripts-runtime#uo-pauseresumescript)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

手動暫停一項活動運行。用於暫時停止採礦或其他過程，而不丟失當前進度。


<a id="api-uo-setrunmounttimer"></a>
### [UO.SetRunMountTimer](ZH-TW-UO-Topic-movement-Part-2#uo-setrunmounttimer)

[運動](ZH-TW-UO-Topic-movement)

設定騎馬跑步的步數間隔。用於故意減慢或恢復到標準速度。您無法使用此命令將移動速度加快到超出標準速度。


<a id="api-uo-setrununmounttimer"></a>
### [UO.SetRunUnmountTimer](ZH-TW-UO-Topic-movement-Part-2#uo-setrununmounttimer)

[運動](ZH-TW-UO-Topic-movement)

設定步行步幅間隔。用於故意減慢或恢復到標準速度。您無法使用此命令將移動速度加快到超出標準速度。


<a id="api-uo-setscriptname"></a>
### [UO.SetScriptName](ZH-TW-UO-Topic-scripts-runtime#uo-setscriptname)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

變更一項活動運行的顯示名稱。幫助區分清單中和通過GetScriptName正在運行的任務。


<a id="api-uo-startscript"></a>
### [UO.StartScript](ZH-TW-UO-Topic-scripts-runtime#uo-startscript)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-stopallscripts"></a>
### [UO.StopAllScripts](ZH-TW-UO-Topic-scripts-runtime#uo-stopallscripts)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-stopscript"></a>
### [UO.StopScript](ZH-TW-UO-Topic-scripts-runtime#uo-stopscript)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

請求取消一項活動啟動，包括一項已暫停的啟動。當需要完成此運行而不是稍後繼續運行時使用。


<a id="api-uo-subexists"></a>
### [UO.SubExists](ZH-TW-UO-Topic-scripts-runtime#uo-subexists)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

檢查具有指定名稱的C#委託是否已在目前執行中註冊。這是給定會話的回調函數的註冊表，不會透過反射自動搜尋任意方法；明確載入的檔案輸入也可以透過按鍵存取。


<a id="api-uo-terminate"></a>
### [UO.Terminate](ZH-TW-UO-Topic-scripts-runtime#uo-terminate)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-time"></a>
### [UO.Time](ZH-TW-UO-Topic-scripts-runtime#uo-time)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

使用數字 HHMMSS 讀取計算機的本地時間。方便選擇允許的操作時間，而不是測量持續時間。


<a id="api-uo-timer"></a>
### [UO.Timer](ZH-TW-UO-Topic-scripts-runtime#uo-timer)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

讀取目前運轉時的運轉時間（以十分之一秒為單位）。適合您自己的延遲和動作標記。


<a id="api-uo-updatefigure"></a>
### [UO.UpdateFigure](ZH-TW-UO-Topic-client-ui#uo-updatefigure)

[Client UI](ZH-TW-UO-Topic-client-ui)

取代現有本地地圖圖形的描述。


<a id="api-uo-UO.Wait"></a>
### UO.Wait

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

將腳本執行暫停指定的時間。

<a id="api-uo-waiting"></a>
### [UO.Waiting](ZH-TW-UO-Topic-scripts-runtime#uo-waiting)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

檢查準備好的回應是否保留在目標佇列中。
