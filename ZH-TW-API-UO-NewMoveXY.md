[Українська](API-UO-NewMoveXY) · [Русский](RU-API-UO-NewMoveXY) · [English](EN-API-UO-NewMoveXY) · [Deutsch](DE-API-UO-NewMoveXY) · [Français](FR-API-UO-NewMoveXY) · [Italiano](IT-API-UO-NewMoveXY) · [Español](ES-API-UO-NewMoveXY) · [繁體中文](ZH-TW-API-UO-NewMoveXY) · [日本語](JA-API-UO-NewMoveXY) · [한국어](KO-API-UO-NewMoveXY)

# UO.NewMoveXY

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
```

將角色移到X/Y，等待結束並檢查目標達成；支援額外的限制和回調。

## 參數

- `Xdst` — 目的地世界座標X，0..65535。這不是 serial 或阿甘內的位置。
- `x` — 目的地世界座標X，0..65535。這不是 serial 或阿甘內的位置。
- `Ydst` — 目的地的世界 Y 座標，0..65535。
- `y` — 目的地的世界 Y 座標，0..65535。
- `Optimized` - true - 搜尋和檢查前進路徑的普通模式； false - 減少啟發式和最近步驟檢查。 false 不会禁用避障功能。
- `Accuracy` — 單元格中 X 和 Y 的公差：兩個偏差都必須在其中。值限制在0..20範圍內； 0 需要精確的 X/Y。
- `Running` - true/1 - 運行請求，false/0 - 步驟。伺服器運動延遲仍然存在；這不是速度倍增器。
- `timeout` — 可選的等待限制（以毫秒為單位）；缺少參數 0 和負值表示不存在此附加限制。
- `maxSteps` — 觀察到的位置變化的可選限制，而不是網路封包。 0/負/缺席 - 無此限制。輪詢之間可能有幾個步驟，因此這不是準確的細胞計數器。
- `maxDistance` — 到目標的初始距離 max(abs(dx),abs(dy)) 的可選限制。 0/缺席會禁用它。這不是遍歷過程中允許的偏差，也不是找到的路徑的長度。
- `AccuracyZ` — 高度公差：abs（實際Z - 所需Z），受0..255限制。零需要精確的高度； 255 實際上禁用了Z 的限制。對於NewMoveXY，目標Z等於角色召喚時的Z；預設容差為255。
- `avoidMobiles` — 可選標誌：true 禁止通過正在考慮的字元； false 允許嘗試。如果沒有參數，則使用 moveThroughNPC。伺服器可能仍會拒絕存取。
- `openDoors` — 用於沿途開門的選購標誌。如果沒有參數，則使用moveOpenDoor； true 不提供進入上鎖的門的通道。
- 若計劃後約 1000 毫秒 X/Y/Z 沒有改變，則`stopOnStuck` - true 與0 一起完成運動。主動搜尋和重新計算部分重置此計時器；單獨的超時繼續運行。預設為false。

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
- 主橋記錄請求編號、玩家/探路者/地圖實例和地圖索引。新請求、上下文變更或最終拒絕都會給予 0；在讀取座標和最後一次回調後重複檢查。超時、maxSteps和callback=0僅停止已儲存的請求，而不是新的外部路由。臨時封鎖，雖然恢復仍然有效，但不會失去控球權：等待繼續。對於沒有IApiMovementOwnershipBridge的外部legacy-bridge，保留先前的相容機制。
- 僅當相應活動請求被拒絕時，通用探路者最多可儲存 8 2000 毫秒的暫時 X/Y/Z 方向禁止。輪換、未知順序、重新同步和舊/外來請求不會產生此類禁止。新的外部請求和地圖/玩家上下文的遺失會清除它們。載入的幾何搜尋嘗試繞過過渡；它不知道所有伺服器障礙。在不更改玩家 X/Y/Z 的情況下，允許最多 8 內部重新計算，並暫停至少 40 毫秒。沒有完整的路徑或預算已用完 - 路線結束。處理完提交的步驟後，協調任務完成； mobile-Follow 可能會因延遲而重試。

回調步驟進入 C# 明確註冊透過 RegisterStepCallback(name, Func<int,int,int,bool>) 或函數<int,int,int,int>。 x/y/z 座標傳輸為 int; false/0 停止路線， true/非零數字繼續。該註冊在當前執行中有效，並隨之釋放。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。到達下一點並檢查結果-直接腳本

**參數與執行流程：**

- x/y——世界目標； Optimized=true，Accuracy=0 要求精確的 X/Y，Running=false 指定步行。
- 好的 - int 1 或 0，不是通過的細胞數。目標必須在當前地圖上可用。

```csharp
var x = UO.GetX() + 3;
var y = UO.GetY();
var ok = UO.NewMoveXY(x, y, true, 0, false);
if (Truth(ok))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。有時間和距離限制的跑步 - 腳本功能

**參數與執行流程：**

- 1445/1690 - 目标示例；精度=1允许在附近停车。跑步=true。 StepCallback=0 禁用回呼。
- 超時 =5000毫秒；maxSteps=100 觀察到的運動；maxDistance=30 從原點檢查。
- AccuracyZ=255不需要底板；avoidMobiles=true、openDoors=true、stopOnStuck=true 包含這些條件。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.NewMoveXY(1445, 1690, true, 1, true, 0, 5000, 100, 30, 255, true, true, true);
    UO.Print("Move result: " + Convert.ToString(ok));
    return null;
}
```

### 3。在回呼中測試耐久性 - 腳本類

**參數與執行流程：**

- StepCallback="AfterStep" 接收三個座標。 RegisterStepCallback 註冊將名稱與 bool 委託關聯起來。當Stamina <= 10時返回false並停止移動；true 繼續路線。
- timeout=5000 ms 限制等待。注意到更改後會呼叫回調，並且不保證每個網路步驟都會呼叫回調；不要在裡面做長時間的等待或新的路線。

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
        var stepRegistration = RegisterStepCallback("AfterStep", AfterStep);
        var ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), true, 0, false, "AfterStep", 5000);
        UO.Print("Move result: " + Convert.ToString(ok));
        return null;
    }

    bool AfterStep(int x, int y, int z)
    {
        UO.Print("Position: " + Convert.ToString(x) + "," + Convert.ToString(y) + "," + Convert.ToString(z));
        return UO.Stamina() > 10;
    }

    private IDisposable RegisterStepCallback(string name, Func<int, int, int, bool> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterStepCallback(name, handler);
    private IDisposable RegisterStepCallback(string name, Func<int, int, int, int> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterStepCallback(name, handler);
}
```

### 4。 GoToPoint：完整的輔助函數程式碼和Main - 直接腳本

**參數與執行流程：**

- GoToPoint 僅是此範例的輔助函數。它的四個參數x/y/accuracy/running在函數宣告上面有描述；函數的完整主體位於同一個複製區塊中。
- Main 評估目標並呼叫GoToPoint。它加入了optimized=true、callback=0、timeout=8000和maxSteps=100，呼叫一次NewMoveXY並將返回的int傳傳回Main。
- NewMoveXY 是內建的客戶端指令。它的 A* 搜尋、通暢性檢查和伺服器步驟處理是在客戶端中實現的，而不是在該腳本的附加隱藏過程中實現的。
- 在此範例中，回調被停用。如果另一個範例指定回呼名稱或呼叫其他腳本函數，則也必須完整給出其定義。
- 在C#中檢查是否（達到！=0）；0的數值結果表示失敗。 int 與 bool 的直接比較是不可接受的。緊急取消會中斷執行，且不需要返回false。

```csharp
var x = UO.GetX() + 3;
var y = UO.GetY();
var reached = GoToPoint(x, y, 0, true);
if (Truth(Truth(reached) == true))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

dynamic GoToPoint(dynamic x, dynamic y, dynamic accuracy, dynamic running)
{
    dynamic optimized = true;
    var callback = 0;
    var timeout = 8000;
    var maxSteps = 100;
    var reached = UO.NewMoveXY(x, y, optimized, accuracy, running, callback, timeout, maxSteps);
    return reached;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
