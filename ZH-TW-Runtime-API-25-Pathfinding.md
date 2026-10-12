[Українська](Runtime-API-25-Pathfinding) · [Русский](RU-Runtime-API-25-Pathfinding) · [English](EN-Runtime-API-25-Pathfinding) · [Deutsch](DE-Runtime-API-25-Pathfinding) · [Français](FR-Runtime-API-25-Pathfinding) · [Italiano](IT-Runtime-API-25-Pathfinding) · [Español](ES-Runtime-API-25-Pathfinding) · [繁體中文](ZH-TW-Runtime-API-25-Pathfinding) · [日本語](JA-Runtime-API-25-Pathfinding) · [한국어](KO-Runtime-API-25-Pathfinding)

# 運行時 API — 路線搜尋

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-getscriptpath"></a>
### [UO.GetScriptPath](ZH-TW-UO-Topic-scripts-runtime#uo-getscriptpath)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

傳回索引為 ScriptIndex 的腳本檔案的完整路徑。

<a id="api-uo-newmovexy"></a>
### [UO.NewMoveXY](ZH-TW-UO-Topic-movement-Part-2#uo-newmovexy)

[運動](ZH-TW-UO-Topic-movement)

使用與 MoveXY 相同的 A* 搜尋並返回 1 僅當達到給定公差的點時。選修的 StepCallback — 帶有過程/函數名稱的字串或 0;座標實際改變後調用，返回 0 停止運動。附加參數：超時（以毫秒為單位）， maxSteps, maxDistance (0 - 無附加限制），AccuracyZ（預設 255), avoidMobiles 和 openDoors （如果省略，則套用運行時設定）， stopOnStuck (預設 0）。入場 XY 有限的 0–20, Z — 0–255.

<a id="api-uo-setmulpath"></a>
### [UO.SetMulPath](ZH-TW-UO-Topic-profiles-configuration#uo-setmulpath)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

保存字串 mulPath 在此運行時狀態。该字段不用于切换游戏数据：该命令不会重新加载 MUL 並且不會更改settings.json。透過客戶端配置來配置遊戲的路徑。

<a id="api-uo-shardpath"></a>
### [UO.ShardPath](ZH-TW-UO-Topic-client-connection#uo-shardpath)

[客戶端與連線](ZH-TW-UO-Topic-client-connection)

傳回分片的應用程式資料目錄的檔案系統路徑。

<a id="api-uo-stealthpath"></a>
### [UO.ClientPath](ZH-TW-UO-Topic-profiles-configuration#uo-clientpath)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

目前客戶端安裝路徑的相容名稱是ClassicUO（bridge.ClientPath）。該路徑是從目前客戶端讀取的。

<a id="api-uo-stealthprofilepath"></a>
### [UO.ClientProfilePath](ZH-TW-UO-Topic-profiles-configuration#uo-clientprofilepath)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

目前 ClassicUO 設定檔目錄的相容名稱 (bridge.CurrentProfilePath)。該路徑指的是活動的 ClassicUO 設定檔。

<a id="api-uo-track"></a>
### [UO.Track](ZH-TW-UO-Topic-skills#uo-track)

[技能](ZH-TW-UO-Topic-skills)

在客戶端的指定座標處包含一個任務箭頭。
