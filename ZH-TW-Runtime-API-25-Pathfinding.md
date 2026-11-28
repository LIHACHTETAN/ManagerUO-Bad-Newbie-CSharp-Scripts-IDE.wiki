[Українська](Runtime-API-25-Pathfinding) · [Русский](RU-Runtime-API-25-Pathfinding) · [English](EN-Runtime-API-25-Pathfinding) · [Deutsch](DE-Runtime-API-25-Pathfinding) · [Français](FR-Runtime-API-25-Pathfinding) · [Italiano](IT-Runtime-API-25-Pathfinding) · [Español](ES-Runtime-API-25-Pathfinding) · [繁體中文](ZH-TW-Runtime-API-25-Pathfinding) · [日本語](JA-Runtime-API-25-Pathfinding) · [한국어](KO-Runtime-API-25-Pathfinding)

# 運行時 API — 路線搜尋

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-movexy"></a>
### [UO.MoveXY](ZH-TW-UO-Topic-movement#uo-movexy)

[運動](ZH-TW-UO-Topic-movement)

使用五個必需參數將字元移到 X/Y 並等待結果。 五個必要引數之後，可依照所示順序傳入最多八個選用引數。


<a id="api-uo-getscriptpath"></a>
### [UO.GetScriptPath](ZH-TW-UO-Topic-scripts-runtime#uo-getscriptpath)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

讀取活動啟動來源檔案路徑。


<a id="api-uo-setmulpath"></a>
### [UO.SetMulPath](ZH-TW-UO-Topic-profiles-configuration#uo-setmulpath)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

在運行時保存路徑字串mulPath。


<a id="api-uo-shardpath"></a>
### [UO.ShardPath](ZH-TW-UO-Topic-client-connection#uo-shardpath)

[客戶端與連線](ZH-TW-UO-Topic-client-connection)

讀取目前設定檔的路徑。


<a id="api-uo-stealthpath"></a>
### [UO.ClientPath](ZH-TW-UO-Topic-profiles-configuration#uo-clientpath)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

返回客戶端安裝/可執行目錄。


<a id="api-uo-stealthprofilepath"></a>
### [UO.ClientProfilePath](ZH-TW-UO-Topic-profiles-configuration#uo-clientprofilepath)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

傳回目前客戶端設定檔目錄。


<a id="api-uo-track"></a>
### [UO.Track](ZH-TW-UO-Topic-skills#uo-track)

[技能](ZH-TW-UO-Topic-skills)

建立或刪除指向座標的局部箭頭。幫助標記返回地點。不觸發追蹤技能，不搜尋生物，也不移動角色。

[UO.LimitMove](ZH-TW-API-UO-LimitMove) — 移動距離上限. UO.LimitMove 控制目的地距離：預設 2000，0 無限制。沒有隱藏的 4096 步／節點或 10000 節點上限。工作分批執行並可停止。GetPathArray 會套用 moveThroughNPC 的體力門檻與 moveOpenDoor。
