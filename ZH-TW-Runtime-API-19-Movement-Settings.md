[Українська](Runtime-API-19-Movement-Settings) · [Русский](RU-Runtime-API-19-Movement-Settings) · [English](EN-Runtime-API-19-Movement-Settings) · [Deutsch](DE-Runtime-API-19-Movement-Settings) · [Français](FR-Runtime-API-19-Movement-Settings) · [Italiano](IT-Runtime-API-19-Movement-Settings) · [Español](ES-Runtime-API-19-Movement-Settings) · [繁體中文](ZH-TW-Runtime-API-19-Movement-Settings) · [日本語](JA-Runtime-API-19-Movement-Settings) · [한국어](KO-Runtime-API-19-Movement-Settings)

# 運行時 API — 運動設置

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。



<!-- PATHFINDING-INITIAL-SETTINGS -->
### 路徑搜尋初始設定

在新的指令碼執行環境中，`UO.moveHeuristicMult()` 為 `120`，`UO.moveTurnCost()` 為 `14`。指令碼明確設定的數值會保留供其後續移動命令使用。乘數 `100` 使用包含對角線的普通距離估計；較高的乘數通常加快搜尋，但不保證最短路徑。較低的值可能大幅增加計算時間。轉向成本 `0` 會停用改變方向的額外懲罰。這些設定影響路徑搜尋，不影響角色速度或 `UO.LimitMove` 的範圍限制。

```csharp
int previousHeuristic = (int)UO.moveHeuristicMult();
int previousTurnCost = (int)UO.moveTurnCost();
try
{
    UO.moveHeuristicMult(120);
    UO.moveTurnCost(14);
    UO.Print($"Heuristic: {UO.moveHeuristicMult()}, turn cost: {UO.moveTurnCost()}");
}
finally
{
    UO.moveHeuristicMult(previousHeuristic);
    UO.moveTurnCost(previousTurnCost);
}
```
<!-- /PATHFINDING-INITIAL-SETTINGS -->

<a id="api-uo-movecheckstamina"></a>
### [UO.moveCheckStamina](ZH-TW-UO-Topic-movement-Part-2#uo-movecheckstamina)

[運動](ZH-TW-UO-Topic-movement)

移動指令的最低耐力。


<a id="api-uo-moveopendoor"></a>
### [UO.moveOpenDoor](ZH-TW-UO-Topic-movement-Part-2#uo-moveopendoor)

[運動](ZH-TW-UO-Topic-movement)

嘗試打開行進方向的門。


<a id="api-uo-movethroughcorner"></a>
### [UO.moveThroughCorner](ZH-TW-UO-Topic-movement-Part-2#uo-movethroughcorner)

[運動](ZH-TW-UO-Topic-movement)

一側單元被阻擋時單元間對角線的解析度。


<a id="api-uo-movethroughnpc"></a>
### [UO.moveThroughNPC](ZH-TW-UO-Topic-movement-Part-2#uo-movethroughnpc)

[運動](ZH-TW-UO-Topic-movement)

允許嘗試穿過字元。


<a id="api-uo-setwalkmounttimer"></a>
### [UO.SetWalkMountTimer](ZH-TW-UO-Topic-movement-Part-2#uo-setwalkmounttimer)

[運動](ZH-TW-UO-Topic-movement)

設定騎馬行走的步數間隔。用於故意減慢或恢復到標準速度。您無法使用此命令將移動速度加快到超出標準速度。


<a id="api-uo-setwalkunmounttimer"></a>
### [UO.SetWalkUnmountTimer](ZH-TW-UO-Topic-movement-Part-2#uo-setwalkunmounttimer)

[運動](ZH-TW-UO-Topic-movement)

設定行走步數間隔。用於故意減慢或恢復到標準速度。您無法使用此命令將移動速度加快到超出標準速度。
<!-- EXECUTION-OWNERSHIP -->

## 執行狀態與遊戲設定

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

GUI 的 C# IDE 核取方塊只控制編輯器，不控制引擎執行。Manager 中明確的工作階段模組權限為另一項控制。

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)
