[Українська](Runtime-API-39-Time-and-Waiting) · [Русский](RU-Runtime-API-39-Time-and-Waiting) · [English](EN-Runtime-API-39-Time-and-Waiting) · [Deutsch](DE-Runtime-API-39-Time-and-Waiting) · [Français](FR-Runtime-API-39-Time-and-Waiting) · [Italiano](IT-Runtime-API-39-Time-and-Waiting) · [Español](ES-Runtime-API-39-Time-and-Waiting) · [繁體中文](ZH-TW-Runtime-API-39-Time-and-Waiting) · [日本語](JA-Runtime-API-39-Time-and-Waiting) · [한국어](KO-Runtime-API-39-Time-and-Waiting)

# 運行時 API - 時間與等待

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-addrecall"></a>
### [UO.AddRecall](ZH-TW-UO-Topic-magic#uo-addrecall)

[魔法](ZH-TW-UO-Topic-magic)

此指令用於向標準物件 Runbook 新增 recol 費用。

<a id="api-uo-callsub"></a>
### [UO.CallSub](ZH-TW-UO-Topic-scripts-runtime#uo-callsub)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

將過程名稱傳遞給腳本管理器來運作。該程式必須可供客戶存取；存在性可以透過SubExists來驗證。不接受程序主體而不是名稱。

<a id="api-uo-connectedtime"></a>
### [UO.ConnectedTime](ZH-TW-UO-Topic-client-connection#uo-connectedtime)

[客戶端與連線](ZH-TW-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-date"></a>
### [UO.Date](ZH-TW-UO-Topic-scripts-runtime#uo-date)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

回傳YYMMDD形式的數字，其中DD是日，MM是月份，YY是年份（接下來的幾年只是兩位數中的一位）

<a id="api-uo-disconnectedtime"></a>
### [UO.DisconnectedTime](ZH-TW-UO-Topic-client-connection#uo-disconnectedtime)

[客戶端與連線](ZH-TW-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-exec"></a>
### [UO.Exec](ZH-TW-UO-Topic-scripts-runtime#uo-exec)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

在載入的腳本檔案中，執行 name 函數。

<a id="api-uo-getping"></a>
### [UO.GetPing](ZH-TW-UO-Topic-client-connection#uo-getping)

[客戶端與連線](ZH-TW-UO-Topic-client-connection)

不帶參數，從連接統計中傳回儲存的ServerPing。具有逾時的表單會透過用戶端連線啟動 ping 測試，並等待回應，直到指定的時間（以毫秒為單位）。不要與單獨的函數 ICMP Ping 任意節點混淆。

<a id="api-uo-getrunmounttimer"></a>
### [UO.GetRunMountTimer](ZH-TW-UO-Topic-movement#uo-getrunmounttimer)

[運動](ZH-TW-UO-Topic-movement)

返回騎馬（騎馬等）跑步時步驟之間的延遲（以毫秒為單位）。

<a id="api-uo-getrununmounttimer"></a>
### [UO.GetRunUnMountTimer](ZH-TW-UO-Topic-movement#uo-getrununmounttimer)

[運動](ZH-TW-UO-Topic-movement)

返回步行（無坐騎）時步數之間的延遲（以毫秒為單位），由 Move* 和 Step* 函數使用。

<a id="api-uo-getscriptname"></a>
### [UO.GetScriptName](ZH-TW-UO-Topic-scripts-runtime#uo-getscriptname)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptscount"></a>
### [UO.GetScriptsCount](ZH-TW-UO-Topic-scripts-runtime#uo-getscriptscount)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptslist"></a>
### [UO.GetScriptsList](ZH-TW-UO-Topic-scripts-runtime#uo-getscriptslist)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptstate"></a>
### [UO.GetScriptState](ZH-TW-UO-Topic-scripts-runtime#uo-getscriptstate)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-hide"></a>
### [UO.Hide](ZH-TW-UO-Topic-client-ui#uo-hide)

[Client UI](ZH-TW-UO-Topic-client-ui)

如果沒有參數，則使十字準線能夠在本機隱藏項目或字元。 Hide(serial) 在客戶端隱藏指定的載入物件。你無法隱藏自己。伺服器物件未刪除，隱藏技能未套用；伺服器更新可能會使該物件再次可見。

<a id="api-uo-linetime"></a>
### [UO.LineTime](ZH-TW-UO-Topic-journal#uo-linetime)

[Journal](ZH-TW-UO-Topic-journal)

透過JournalTimestamp傳回找到的日誌行的時間戳記；如果沒有找到字串 - 0。這不是等待的時間。這些單位對應於該運行時的日誌時間戳記。

<a id="api-uo-openide"></a>
### [UO.OpenIDE](ZH-TW-UO-Topic-client-ui#uo-openide)

[Client UI](ZH-TW-UO-Topic-client-ui)

打開C#編輯器。不含參數，開啟常規編輯器視窗； with path - 指定的檔案。相對路徑是從Autoload目錄解析出來的，絕對路徑直接使用。

<a id="api-uo-pauseresumescript"></a>
### [UO.PauseResumeScript](ZH-TW-UO-Topic-scripts-runtime#uo-pauseresumescript)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-setrunmounttimer"></a>
### [UO.SetRunMountTimer](ZH-TW-UO-Topic-movement-Part-2#uo-setrunmounttimer)

[運動](ZH-TW-UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **running while mounted**. The value is propagated from C# runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.

<a id="api-uo-setrununmounttimer"></a>
### [UO.SetRunUnmountTimer](ZH-TW-UO-Topic-movement-Part-2#uo-setrununmounttimer)

[運動](ZH-TW-UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **running on foot**. The value is propagated from C# runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.

<a id="api-uo-setscriptname"></a>
### [UO.SetScriptName](ZH-TW-UO-Topic-scripts-runtime#uo-setscriptname)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-startscript"></a>
### [UO.StartScript](ZH-TW-UO-Topic-scripts-runtime#uo-startscript)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stopallscripts"></a>
### [UO.StopAllScripts](ZH-TW-UO-Topic-scripts-runtime#uo-stopallscripts)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stopscript"></a>
### [UO.StopScript](ZH-TW-UO-Topic-scripts-runtime#uo-stopscript)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-subexists"></a>
### [UO.SubExists](ZH-TW-UO-Topic-scripts-runtime#uo-subexists)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

如果管理器C#找到具有給定名稱的過程，則傳回1，否則回傳0。程式的存在並不意味著它已經在執行。

<a id="api-uo-terminate"></a>
### [UO.Terminate](ZH-TW-UO-Topic-scripts-runtime#uo-terminate)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

停止經理C#按名稱找到的程序。如果它不存在，則不會執行任何操作。該命令不會關閉 Windows 或關閉整個用戶端。

<a id="api-uo-time"></a>
### [UO.Time](ZH-TW-UO-Topic-scripts-runtime#uo-time)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

傳回 HHMMSS 形式的數字，其中 SS 是秒，MM 是分鐘，YY 是小時。

<a id="api-uo-timer"></a>
### [UO.Timer](ZH-TW-UO-Topic-scripts-runtime#uo-timer)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

返回自運行時以來的時間（以十分之一秒為單位）作為 int。差異10相當於大約一秒鐘。與沒有 UO. 的 Timer() 不同，它回傳秒為 double。對於很長時間的運行，該值被限制在int範圍內。

<a id="api-uo-updatefigure"></a>
### [UO.UpdateFigure](ZH-TW-UO-Topic-client-ui#uo-updatefigure)

[Client UI](ZH-TW-UO-Topic-client-ui)

Replaces the stored geometry/style/text for an existing figure and the next World Map render uses the updated values.

<a id="api-uo-UO.Wait"></a>
### UO.Wait

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

將腳本執行暫停指定的時間。

<a id="api-uo-waiting"></a>
### [UO.Waiting](ZH-TW-UO-Topic-scripts-runtime#uo-waiting)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

確定是否設定了UO.Wait*命令之一的十字線陷阱，例如WaitTargetObject或Cast'Flame'
