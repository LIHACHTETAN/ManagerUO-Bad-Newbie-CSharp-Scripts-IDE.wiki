[Українська](API-UO-MoveXY) · [Русский](RU-API-UO-MoveXY) · [English](EN-API-UO-MoveXY) · [Deutsch](DE-API-UO-MoveXY) · [Français](FR-API-UO-MoveXY) · [Italiano](IT-API-UO-MoveXY) · [Español](ES-API-UO-MoveXY) · [繁體中文](ZH-TW-API-UO-MoveXY) · [日本語](JA-API-UO-MoveXY) · [한국어](KO-API-UO-MoveXY)

# UO.MoveXY

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.MoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

使用五個必需參數將字元移到 X/Y 並等待結果。

## 參數

- `Xdst` — 目的地世界座標X，0..65535。這不是 serial 或阿甘內的位置。
- `x` — 目的地世界座標X，0..65535。這不是 serial 或阿甘內的位置。
- `Ydst` — 目的地的世界 Y 座標，0..65535。
- `y` — 目的地的世界 Y 座標，0..65535。
- `Optimized` - true - 搜尋和檢查前進路徑的普通模式； false - 減少啟發式和最近步驟檢查。 false 不会禁用避障功能。
- `Accuracy` — 單元格中 X 和 Y 的公差：兩個偏差都必須在其中。值限制在0..20範圍內； 0 需要精確的 X/Y。
- `Running` - true/1 - 運行請求，false/0 - 步驟。伺服器運動延遲仍然存在；這不是速度倍增器。

## 傳回值

int 1 - 在檢查結束時，角色處於給定容差 X/Y/Z 內，包括當他在挑戰之前已經在那裡時。 int 0 - 座標無效、發射失敗、未到達點或觸發停止條件。不是步數或serial；如果緊急取消，程序將中止而不是正常返回0。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

## 行為

- 完整的 A* 路線是在第一步之前建立的，在客戶端更新之間的一小部分中建構。當Optimized=true時，檢查路徑的下一個4單元格；當false是最近的步驟時。這是對已經計算出的路徑的檢查，而不是整個路線的距離，也不是移動滑鼠時的繞行滑塊。
- 伺服器故障DenyWalk或新的障礙物要求在完成步驟佇列後從目前位置重新計算。重複次數和重新計算頻率受到限制；沒有路徑可以以0結束運動。
- 路線屬於啟動它的程序：其緊急停止會取消剩餘的自動路徑。如果另一個跑步或用戶已經替換了該路線，則取消前所有者不會影響新路線。已發送的步驟不會被撤銷。
- SetBadLocation和SetBadObject用作路徑啟動時當前運行時間禁止的快照。它們在內部重新計算期間被保存。更改或清除清單會影響下一條路線，而不是覆蓋已經在進行中的路線。
- 接受請求後，呼叫將在腳本線程上等待。初始搜尋和重新計算以區塊的形式在遊戲流上執行：每個區塊最多 32 節點擴展和大約 1 毫秒的軟預算。一次複雜的細胞檢查或讀卡可能會超出這項預算。在各部分之間，客戶端不斷更新；總搜尋限制仍然是10000節點。
- 超時在請求被接受後計算，包括搜尋和重新計算的後續部分。 stopOnStuck 不認為正在運行的搜尋是字元卡住的；規劃完成後，不再考慮位置變化。最後的1/0檢查實際座標，而不僅僅是路徑的準備。
- 結果考慮了客戶的本地位置；後續伺服器修正仍然是可能的。從不同的例程運行競爭的運動命令會改變角色的整體路線。
- 設定moveCheckStamina、moveExitOnDisconnect、moveOpenDoor、moveThroughCorner、moveThroughNPC、moveHeuristicMult、moveTurnCost 和 moveBetweenTwoCorners 會影響性能。顯式的avoidMobiles/openDoors會覆寫本次呼叫的對應值。
- 結果0並不能顯示確切的原因。檢查座標、連結、體力和日誌；不要在沒有 UO.Wait 和嘗試次數限制的情況下無休止地重複該動作。
- 呼叫時取目標Z，公差Z=255。其他限制，請使用NewMoveXY；選擇高度 - MoveXYZ。
- 主橋記錄請求編號、玩家/探路者/地圖實例和地圖索引。新請求、上下文變更或最終拒絕都會給予 0；在讀取座標和最後一次回調後重複檢查。超時、maxSteps和callback=0僅停止已儲存的請求，而不是新的外部路由。臨時封鎖，雖然恢復仍然有效，但不會失去控球權：等待繼續。對於沒有IApiMovementOwnershipBridge的外部legacy-bridge，保留先前的相容機制。
- 僅當相應活動請求被拒絕時，通用探路者最多可儲存 8 2000 毫秒的暫時 X/Y/Z 方向禁止。輪換、未知順序、重新同步和舊/外來請求不會產生此類禁止。新的外部請求和地圖/玩家上下文的遺失會清除它們。載入的幾何搜尋嘗試繞過過渡；它不知道所有伺服器障礙。在不更改玩家 X/Y/Z 的情況下，允許最多 8 內部重新計算，並暫停至少 40 毫秒。沒有完整的路徑或預算已用完 - 路線結束。處理完提交的步驟後，協調任務完成； mobile-Follow 可能會因延遲而重試。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。步行精确点 - 直接脚本

**參數與執行流程：**

- Xdst - 東邊兩個單元格； Ydst 不變。
- 最佳化=true，準確度=0，運行=false。呼叫完成後傳回結果。

```csharp
var ok = UO.MoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false);
UO.Print(Convert.ToString(ok));
```

### 2。方法物件-腳本函數

**參數與執行流程：**

- Xdst/Ydst 是從所選對象讀取的；它必須是世界的一個對象，而不是容器內的對象。
- 準確度=1讓你可以接近；跑步=true。高度不限於此挑戰。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var ok = UO.MoveXY(UO.GetX("lasttarget"), UO.GetY("lasttarget"), true, 1, true);
        UO.Print("Approach result: " + Convert.ToString(ok));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。臨時設定最低耐力 - 場景類別

**參數與執行流程：**

- 將目標 1445/1690 替換為您自己的目標。耐久性閾值由單獨的設定設置，而不是第六個 MoveXY 參數。
- 正常返回後，又恢復原來的值。如果發生中止，則不再執行任何行。

## 標準行駛速度

最小步數間隔：步行-步行400毫秒，跑步200毫秒；騎乘-步行200毫秒，跑步100毫秒。

這些是標準客戶端限制，而不是為您的分片自動定義的設定。伺服器速度和飛行模式是分開計算的。腳本計時器可以減慢移動速度，但不會減少這些限制。

步骤、路线、Follow、鼠标/按键控制和地图使用角色的共享队列。伺服器替換路線、轉彎或調整位置不會取消步驟請求後剩餘的暫停。延遲之後，沒有快速突發來補償遺失的幀。等待確認、障礙和溝通不良可能會減慢行動速度。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var previous = UO.moveCheckStamina();
        UO.moveCheckStamina(15);
        var ok = UO.MoveXY(1445, 1690, true, 0, false);
        UO.moveCheckStamina(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```
