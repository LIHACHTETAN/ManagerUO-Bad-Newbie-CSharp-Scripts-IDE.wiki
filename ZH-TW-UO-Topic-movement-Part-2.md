[Українська](UO-Topic-movement-Part-2) · [Русский](RU-UO-Topic-movement-Part-2) · [English](EN-UO-Topic-movement-Part-2) · [Deutsch](DE-UO-Topic-movement-Part-2) · [Français](FR-UO-Topic-movement-Part-2) · [Italiano](IT-UO-Topic-movement-Part-2) · [Español](ES-UO-Topic-movement-Part-2) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2) · [日本語](JA-UO-Topic-movement-Part-2) · [한국어](KO-UO-Topic-movement-Part-2)

# 移動 — 2

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## 參考章節

[1](ZH-TW-UO-Topic-movement) · [2](ZH-TW-UO-Topic-movement-Part-2)

## 完整指令說明

---

<a name="uo-newmovexy"></a>
## UO.NewMoveXY

[Українська](UO-Topic-movement-Part-2#uo-newmovexy) · [Русский](RU-UO-Topic-movement-Part-2#uo-newmovexy) · [English](EN-UO-Topic-movement-Part-2#uo-newmovexy) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-newmovexy) · [Français](FR-UO-Topic-movement-Part-2#uo-newmovexy) · [Italiano](IT-UO-Topic-movement-Part-2#uo-newmovexy) · [Español](ES-UO-Topic-movement-Part-2#uo-newmovexy) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-newmovexy) · [日本語](JA-UO-Topic-movement-Part-2#uo-newmovexy) · [한국어](KO-UO-Topic-movement-Part-2#uo-newmovexy)

<a name="uo-newmovexy-c-簽章"></a>
### C# 簽章

```csharp
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout, object? maxSteps);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout, object? maxSteps, object? maxDistance);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout, object? maxSteps, object? maxDistance, object? accuracyZ);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout, object? maxSteps, object? maxDistance, object? accuracyZ, object? avoidMobiles);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout, object? maxSteps, object? maxDistance, object? accuracyZ, object? avoidMobiles, object? openDoors);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout, object? maxSteps, object? maxDistance, object? accuracyZ, object? avoidMobiles, object? openDoors, object? stopOnStuck);
```

將角色移到X/Y，等待結束並檢查目標達成；支援額外的限制和回調。

<a name="uo-newmovexy-參數"></a>
### 參數

- `xdst` — 目的地世界座標X，0..65535。這不是 serial 或阿甘內的位置。
- `ydst` — 目的地的世界 Y 座標，0..65535。
- `optimized` - true - 搜尋和檢查前進路徑的普通模式； false - 減少啟發式和最近步驟檢查。 false 不会禁用避障功能。
- `accuracy` — 單元格中 X 和 Y 的公差：兩個偏差都必須在其中。值限制在0..20範圍內； 0 需要精確的 X/Y。
- `running` - true/1 - 運行請求，false/0 - 步驟。伺服器運動延遲仍然存在；這不是速度倍增器。
- `timeout` — 可選的等待限制（以毫秒為單位）；缺少參數 0 和負值表示不存在此附加限制。
- `maxSteps` — 觀察到的位置變化的可選限制，而不是網路封包。 0/負/缺席 - 無此限制。輪詢之間可能有幾個步驟，因此這不是準確的細胞計數器。
- `maxDistance` — 到目標的初始距離 max(abs(dx),abs(dy)) 的可選限制。 0/缺席會禁用它。這不是遍歷過程中允許的偏差，也不是找到的路徑的長度。
- `accuracyZ` — 高度公差：abs（實際Z - 所需Z），受0..255限制。零需要精確的高度； 255 實際上禁用了Z 的限制。對於NewMoveXY，目標Z等於角色召喚時的Z；預設容差為255。
- `avoidMobiles` — 可選標誌：true 禁止通過正在考慮的字元； false 允許嘗試。如果沒有參數，則使用 moveThroughNPC。伺服器可能仍會拒絕存取。
- `openDoors` — 用於沿途開門的選購標誌。如果沒有參數，則使用moveOpenDoor； true 不提供進入上鎖的門的通道。
- 若計劃後約 1000 毫秒 X/Y/Z 沒有改變，則`stopOnStuck` - true 與0 一起完成運動。主動搜尋和重新計算部分重置此計時器；單獨的超時繼續運行。預設為false。

<a name="uo-newmovexy-傳回值"></a>
### 傳回值

int 1 - 在檢查結束時，角色處於給定容差 X/Y/Z 內，包括當他在挑戰之前已經在那裡時。 int 0 - 座標無效、發射失敗、未到達點或觸發停止條件。不是步數或serial；如果緊急取消，程序將中止而不是正常返回0。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="uo-newmovexy-行為"></a>
### 行為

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

<a name="uo-newmovexy-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-newmovexy-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.NewMoveXY((UO.GetX() + 3), UO.GetY(), true, 0, false);
UO.Print("NewMoveXY: " + Convert.ToString(result));
```

<a name="uo-newmovexy-1到達下一點並檢查結果-直接腳本"></a>
#### 1。到達下一點並檢查結果-直接腳本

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

<a name="uo-newmovexy-2有時間和距離限制的跑步---腳本功能"></a>
#### 2。有時間和距離限制的跑步 - 腳本功能

**參數與執行流程：**

- 1445/1690 - 目标示例；精度=1允许在附近停车。跑步=true。 StepCallback=0 禁用回呼。
- 超時 =5000毫秒；maxSteps=100 觀察到的運動；maxDistance=30 從原點檢查。
- AccuracyZ=255不需要底板；avoidMobiles=true、openDoors=true、stopOnStuck=true 包含這些條件。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.NewMoveXY(1445, 1690, true, 1, true, 0, 5000, 100, 30, 255, true, true, true);
    UO.Print("Move result: " + Convert.ToString(ok));
    return null;
}
```

<a name="uo-newmovexy-3在回呼中測試耐久性---腳本類"></a>
#### 3。在回呼中測試耐久性 - 腳本類

**參數與執行流程：**

- StepCallback="AfterStep" 接收三個座標。 RegisterStepCallback 註冊將名稱與 bool 委託關聯起來。當Stamina <= 10時返回false並停止移動；true 繼續路線。
- timeout=5000 ms 限制等待。注意到更改後會呼叫回調，並且不保證每個網路步驟都會呼叫回調；不要在裡面做長時間的等待或新的路線。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<a name="uo-newmovexy-4-gotopoint完整的輔助函數程式碼和main---直接腳本"></a>
#### 4。 GoToPoint：完整的輔助函數程式碼和Main - 直接腳本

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-newmovexy-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running--uonewmovexyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running)` — `UO.NewMoveXY(Any,Any,Any,Any,Any)`

**參數:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](ZH-TW-Runtime-Helpers-D#helper-dccedb2ab265720d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](ZH-TW-Runtime-Helpers-A#helper-a4e473d71697583a): `CompactNewMoveXY(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback--uonewmovexyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any)`

**參數:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](ZH-TW-Runtime-Helpers-D#helper-dccedb2ab265720d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](ZH-TW-Runtime-Helpers-A#helper-a4e473d71697583a): `CompactNewMoveXY(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback-timeout--uonewmovexyanyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback, timeout)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any,Any)`

**參數:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any), `timeout` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](ZH-TW-Runtime-Helpers-D#helper-dccedb2ab265720d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](ZH-TW-Runtime-Helpers-A#helper-a4e473d71697583a): `CompactNewMoveXY(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback-timeout-maxsteps--uonewmovexyanyanyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback, timeout, maxSteps)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any,Any,Any)`

**參數:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any), `timeout` (Any), `maxSteps` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](ZH-TW-Runtime-Helpers-D#helper-dccedb2ab265720d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](ZH-TW-Runtime-Helpers-A#helper-a4e473d71697583a): `CompactNewMoveXY(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback-timeout-maxsteps-maxdistance--uonewmovexyanyanyanyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback, timeout, maxSteps, maxDistance)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**參數:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any), `timeout` (Any), `maxSteps` (Any), `maxDistance` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](ZH-TW-Runtime-Helpers-D#helper-dccedb2ab265720d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](ZH-TW-Runtime-Helpers-A#helper-a4e473d71697583a): `CompactNewMoveXY(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback-timeout-maxsteps-maxdistance-accuracyz--uonewmovexyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback, timeout, maxSteps, maxDistance, accuracyZ)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**參數:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any), `timeout` (Any), `maxSteps` (Any), `maxDistance` (Any), `accuracyZ` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](ZH-TW-Runtime-Helpers-D#helper-dccedb2ab265720d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](ZH-TW-Runtime-Helpers-A#helper-a4e473d71697583a): `CompactNewMoveXY(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback-timeout-maxsteps-maxdistance-accuracyz-avoidmobiles--uonewmovexyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback, timeout, maxSteps, maxDistance, accuracyZ, avoidMobiles)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**參數:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any), `timeout` (Any), `maxSteps` (Any), `maxDistance` (Any), `accuracyZ` (Any), `avoidMobiles` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](ZH-TW-Runtime-Helpers-D#helper-dccedb2ab265720d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](ZH-TW-Runtime-Helpers-A#helper-a4e473d71697583a): `CompactNewMoveXY(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback-timeout-maxsteps-maxdistance-accuracyz-avoidmobiles-opendoors--uonewmovexyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback, timeout, maxSteps, maxDistance, accuracyZ, avoidMobiles, openDoors)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**參數:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any), `timeout` (Any), `maxSteps` (Any), `maxDistance` (Any), `accuracyZ` (Any), `avoidMobiles` (Any), `openDoors` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](ZH-TW-Runtime-Helpers-D#helper-dccedb2ab265720d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](ZH-TW-Runtime-Helpers-A#helper-a4e473d71697583a): `CompactNewMoveXY(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback-timeout-maxsteps-maxdistance-accuracyz-avoidmobiles-opendoors-stoponstuck--uonewmovexyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback, timeout, maxSteps, maxDistance, accuracyZ, avoidMobiles, openDoors, stopOnStuck)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**參數:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any), `timeout` (Any), `maxSteps` (Any), `maxDistance` (Any), `accuracyZ` (Any), `avoidMobiles` (Any), `openDoors` (Any), `stopOnStuck` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](ZH-TW-Runtime-Helpers-D#helper-dccedb2ab265720d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](ZH-TW-Runtime-Helpers-A#helper-a4e473d71697583a): `CompactNewMoveXY(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-opendoor"></a>
## UO.OpenDoor

[Українська](UO-Topic-movement-Part-2#uo-opendoor) · [Русский](RU-UO-Topic-movement-Part-2#uo-opendoor) · [English](EN-UO-Topic-movement-Part-2#uo-opendoor) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-opendoor) · [Français](FR-UO-Topic-movement-Part-2#uo-opendoor) · [Italiano](IT-UO-Topic-movement-Part-2#uo-opendoor) · [Español](ES-UO-Topic-movement-Part-2#uo-opendoor) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-opendoor) · [日本語](JA-UO-Topic-movement-Part-2#uo-opendoor) · [한국어](KO-UO-Topic-movement-Part-2#uo-opendoor)

<a name="uo-opendoor-c-簽章"></a>
### C# 簽章

```csharp
void UO.OpenDoor();
```

請求為角色打開門。

<a name="uo-opendoor-參數"></a>
### 參數

沒有參數。

<a name="uo-opendoor-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-opendoor-行為"></a>
### 行為

- OpenDoor 透過 Invoke 呼叫 GameActions.OpenDoor。不接受串列閘門；搜尋和發現規則屬於GameActions/server。
- 在範例中，UO.Wait僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

<a name="uo-opendoor-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-opendoor-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.OpenDoor");
UO.OpenDoor();
```

<a name="uo-opendoor-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 請求為角色打開門。

```csharp
UO.OpenDoor();
```

<a name="uo-opendoor-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- OpenDoor 透過 Invoke 呼叫 GameActions.OpenDoor。不接受串列閘門；搜尋和發現規則屬於GameActions/server。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.OpenDoor();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-opendoor-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 在範例中，UO.Wait僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.OpenDoor();
        UO.Wait(250);
        UO.Print("Door request sent");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-opendoor-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-opendoor-uoopendoor--uoopendoor"></a>
#### `UO.OpenDoor()` — `UO.OpenDoor()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-C#helper-c0d3da23d94e3998).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`](ZH-TW-Runtime-Helpers-D#helper-ddf8ee58689cc375): `bridge.OpenDoor()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "opendoor": bridge.OpenDoor(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-pmove"></a>
## UO.PMove

[Українська](UO-Topic-movement-Part-2#uo-pmove) · [Русский](RU-UO-Topic-movement-Part-2#uo-pmove) · [English](EN-UO-Topic-movement-Part-2#uo-pmove) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-pmove) · [Français](FR-UO-Topic-movement-Part-2#uo-pmove) · [Italiano](IT-UO-Topic-movement-Part-2#uo-pmove) · [Español](ES-UO-Topic-movement-Part-2#uo-pmove) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-pmove) · [日本語](JA-UO-Topic-movement-Part-2#uo-pmove) · [한국어](KO-UO-Topic-movement-Part-2#uo-pmove)

<a name="uo-pmove-c-簽章"></a>
### C# 簽章

```csharp
void UO.PMove(object? targetX, object? targetY);
void UO.PMove(object? x, object? y, object? z);
```

透過單獨的關鍵步驟相容於 X/Y 移動命令，限制為 30 秒。

<a name="uo-pmove-參數"></a>
### 參數

- `targetX` — 目標世界 X。
- `x` — 目標世界 X。
- `targetY` — 目標世界 Y。
- `y` — 目標世界 Y。
- `z` — 第三個相容參數被接受但被忽略。若要控制高度，請使用 MoveXYZ。

<a name="uo-pmove-傳回值"></a>
### 傳回值

void - 無回傳值。使用單獨的線路撥打電話；它不是 true/false 或步數。

<a name="uo-pmove-行為"></a>
### 行為

- 這是向目標的簡單移動，嘗試之間有 75 毫秒的暫停，無需全面搜索繞道。對於有障礙物的新場景，請使用NewMoveXY。
- 如果在 30 秒內未達到確切的 X/Y，則會顯示一則訊息。你不能從結果void獲得成功；比較座標。
- MoveOff 停用該指令的關鍵步驟，MoveOn 再次啟用它。關閉運動的 PMove 仍然可以等待到極限。

<a name="uo-pmove-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-pmove-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.PMove");
UO.PMove((UO.GetX() + 1), UO.GetY());
```

<a name="uo-pmove-1傳遞下一個單元格---直接腳本"></a>
#### 1。傳遞下一個單元格 - 直接腳本

**參數與執行流程：**

- x/y 指定目的地。 MoveOn啟用關鍵步驟。
- PMove 不回傳數字：位置是單獨讀取的。

```csharp
var x = UO.GetX() + 1;
var y = UO.GetY();
UO.MoveOn();
UO.PMove(x, y);
UO.Print("X=" + Convert.ToString(UO.GetX()));
```

<a name="uo-pmove-2透過座標檢查結果---腳本函數"></a>
#### 2。透過座標檢查結果 - 腳本函數

**參數與執行流程：**

- 將 1445/1690 替換為您可訪問的點。
- 檢查比較兩個座標；單位不適合 if UO.PMove(...)。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 1445;
    var y = 1690;
    UO.PMove(x, y);
    if (Truth(UO.GetX() == x) && Truth(UO.GetY() == y))
    {
        UO.Print("Exact XY reached");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-pmove-3與第三個參數相容的形式是腳本類"></a>
#### 3。與第三個參數相容的形式是腳本類

**參數與執行流程：**

- X/Y 與當前匹配，因此無需走。
- z=20 被忽略並且不會提升到頂層。為此，您需要帶有真實樓梯點的 MoveXYZ。

<a name="uo-pmove-標準行駛速度"></a>
### 標準行駛速度

最小步數間隔：步行-步行400毫秒，跑步200毫秒；騎乘-步行200毫秒，跑步100毫秒。

這些是標準客戶端限制，而不是為您的分片自動定義的設定。伺服器速度和飛行模式是分開計算的。腳本計時器可以減慢移動速度，但不會減少這些限制。

步骤、路线、Follow、鼠标/按键控制和地图使用角色的共享队列。伺服器替換路線、轉彎或調整位置不會取消步驟請求後剩餘的暫停。延遲之後，沒有快速突發來補償遺失的幀。等待確認、障礙和溝通不良可能會減慢行動速度。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.PMove(UO.GetX(), UO.GetY(), 20);
        UO.Print("Actual Z=" + Convert.ToString(UO.GetZ()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-pmove-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-pmove-uopmovetargetx-targety--uopmoveintegerinteger"></a>
#### `UO.PMove(targetX, targetY)` — `UO.PMove(Integer,Integer)`

**參數:** `targetX` (Integer), `targetY` (Integer)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.PMove`](ZH-TW-Runtime-Helpers-B#helper-b8fb8f0fb20060e6).
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](ZH-TW-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](ZH-TW-Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetDirection`](ZH-TW-Runtime-Helpers-0#helper-04f42cc1669b6a15): `GetDirection(currentX, currentY, targetX, targetY)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetKey`](ZH-TW-Runtime-Helpers-F#helper-fbbd6498d44d9eb1): `GetKey(direction)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MakeStepByKey`](ZH-TW-Runtime-Helpers-1#helper-16b67e3d709cd26b): `bridge.MakeStepByKey(key)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](ZH-TW-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(75)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ZH-TW-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("PMove stopped: destination was not reached in 30 seconds.")`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void PMove(int targetX, int targetY)

        {

            var currentX = GetX();

            var currentY = GetY();

            var timeout = timeSource.Now.AddSeconds(30);



            while ((targetX != currentX || targetY != currentY) && timeSource.Now < timeout)

            {

                var direction = GetDirection(currentX, currentY, targetX, targetY);

                var key = GetKey(direction);



                bridge.MakeStepByKey(key);

                bridge.Wait(75);



                currentX = GetX();

                currentY = GetY();

            }



            if (targetX != currentX || targetY != currentY)

                SystemMessage("PMove stopped: destination was not reached in 30 seconds.");

        }
```

<a name="uo-pmove-uopmovex-y-z--uopmoveintegerintegerinteger"></a>
#### `UO.PMove(x, y, z)` — `UO.PMove(Integer,Integer,Integer)`

**參數:** `x` (Integer), `y` (Integer), `z` (Integer)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.PMove`](ZH-TW-Runtime-Helpers-1#helper-1c25310a89145870).
- [`InjectionScript.Runtime.InjectionApiUO.PMove`](ZH-TW-Runtime-Helpers-B#helper-b8fb8f0fb20060e6): `PMove(x, y)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void PMove(int x, int y, int z) => PMove(x, y);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-predicteddirection"></a>
## UO.PredictedDirection

[Українська](UO-Topic-movement-Part-2#uo-predicteddirection) · [Русский](RU-UO-Topic-movement-Part-2#uo-predicteddirection) · [English](EN-UO-Topic-movement-Part-2#uo-predicteddirection) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-predicteddirection) · [Français](FR-UO-Topic-movement-Part-2#uo-predicteddirection) · [Italiano](IT-UO-Topic-movement-Part-2#uo-predicteddirection) · [Español](ES-UO-Topic-movement-Part-2#uo-predicteddirection) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-predicteddirection) · [日本語](JA-UO-Topic-movement-Part-2#uo-predicteddirection) · [한국어](KO-UO-Topic-movement-Part-2#uo-predicteddirection)

<a name="uo-predicteddirection-c-簽章"></a>
### C# 簽章

```csharp
int UO.PredictedDirection();
```

在角色已排隊的步驟之後讀取預測方向側。

<a name="uo-predicteddirection-參數"></a>
### 參數

沒有參數。

<a name="uo-predicteddirection-傳回值"></a>
### 傳回值

int 方向 0..7，無運行位。 0 - 北方或缺乏性格。

<a name="uo-predicteddirection-行為"></a>
### 行為

- 只有語法中顯示的函數是不帶參數的UO。沒有目標、serial、type、目標、距離或逾時參數。不是bool、ID或平鋪符號：1的數字並不意味著實現目標。
- GetEndPosition 讀取最後一個已新增的 Mobile.Step 的 X/Y/Z/方向。當佇列為空時，讀取角色的目前位置/方向。這是一次 O(1) ​​讀取：不檢索步驟、不發送運動和資料包、不計算路線、命令不等待成就。
- 世界目的地： 0 北， 1 東北， 2 東方， 3 東南， 4 南， 5 西南， 6 西方， 7 西北。螢幕是等距的。 Direction.Mask 移除運作標誌；速度不回。
- 這是當地的預測，而不是確認的抵達。新的/已完成的步驟、伺服器故障、佇列清理或傳送都可以改變它。單一元件呼叫不是原子的； X 匹配不能證明 Y/Z 匹配或伺服器確認。
- Invoke 在遊戲執行緒上執行讀取；工作執行緒正在等待管理器處理請求。取消腳本會中斷等待。不會新增暫停和額外的網路請求。
- 不含 IPredictedMovementBridge 的 IApiBridge 外部實作保留目前座標/方向的回退讀數。經典UO實現了隊列感知介面。

<a name="uo-predicteddirection-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-predicteddirection-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.PredictedDirection();
UO.Print("PredictedDirection: " + Convert.ToString(result));
```

<a name="uo-predicteddirection-1讀取一個元件---直接腳本"></a>
#### 1。讀取一個元件 - 直接腳本

**參數與執行流程：**

- 預測儲存一次無參數呼叫； Convert.ToString 格式化日誌的數字。

```csharp
var predicted = UO.PredictedDirection();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predicteddirection-2觀察預測變化---腳本函數"></a>
#### 2。觀察預測變化 - 腳本函數

**參數與執行流程：**

- UO.Wait(100) 將範例暫停100 毫秒。即使有中間運動，前後也可以重疊；這些讀數不會引發運動。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedDirection();
    await Delay(100);
    var after = UO.PredictedDirection();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-predicteddirection-3完整的比較功能-腳本類"></a>
#### 3。完整的比較功能-腳本類

**參數與執行流程：**

- 預期 - 座標/高度/方向的範例，而不是本機指令的參數。 PredictionEquals 檢查UO.Self()，讀取一次值，若相等則回傳1（滿足條件），否則回傳0（不滿足條件）。整個函數程式碼如下Main所示。一個組成部分的巧合並不意味著到達。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(Truth(PredictionEquals(4)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedDirection();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-predicteddirection-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-predicteddirection-uopredicteddirection--uopredicteddirection"></a>
#### `UO.PredictedDirection()` — `UO.PredictedDirection()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-7#helper-770d91d53b0686e0).
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](ZH-TW-Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(3)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "predicteddirection": return new InjectionValue(ReadPredictedCoordinate(3));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-predictedx"></a>
## UO.PredictedX

[Українська](UO-Topic-movement-Part-2#uo-predictedx) · [Русский](RU-UO-Topic-movement-Part-2#uo-predictedx) · [English](EN-UO-Topic-movement-Part-2#uo-predictedx) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-predictedx) · [Français](FR-UO-Topic-movement-Part-2#uo-predictedx) · [Italiano](IT-UO-Topic-movement-Part-2#uo-predictedx) · [Español](ES-UO-Topic-movement-Part-2#uo-predictedx) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-predictedx) · [日本語](JA-UO-Topic-movement-Part-2#uo-predictedx) · [한국어](KO-UO-Topic-movement-Part-2#uo-predictedx)

<a name="uo-predictedx-c-簽章"></a>
### C# 簽章

```csharp
int UO.PredictedX();
```

在角色已排隊的步驟之後讀取預測的 X 座標。

<a name="uo-predictedx-參數"></a>
### 參數

沒有參數。

<a name="uo-predictedx-傳回值"></a>
### 傳回值

地圖單元格中的 int X。 0 - 有效座標或缺少字元。

<a name="uo-predictedx-行為"></a>
### 行為

- 只有語法中顯示的函數是不帶參數的UO。沒有目標、serial、type、目標、距離或逾時參數。不是bool、ID或平鋪符號：1的數字並不意味著實現目標。
- GetEndPosition 讀取最後一個已新增的 Mobile.Step 的 X/Y/Z/方向。當佇列為空時，讀取角色的目前位置/方向。這是一次 O(1) ​​讀取：不檢索步驟、不發送運動和資料包、不計算路線、命令不等待成就。
- X 和 Y 是世界/地圖座標，而不是容器 Gump 像素。 Z 是高度，而不是樓層數。傳回單一元件，而不是陣列或整個路線的最終目的地。
- 這是當地的預測，而不是確認的抵達。新的/已完成的步驟、伺服器故障、佇列清理或傳送都可以改變它。單一元件呼叫不是原子的； X 匹配不能證明 Y/Z 匹配或伺服器確認。
- Invoke 在遊戲執行緒上執行讀取；工作執行緒正在等待管理器處理請求。取消腳本會中斷等待。不會新增暫停和額外的網路請求。
- 不含 IPredictedMovementBridge 的 IApiBridge 外部實作保留目前座標/方向的回退讀數。經典UO實現了隊列感知介面。

<a name="uo-predictedx-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-predictedx-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.PredictedX();
UO.Print("PredictedX: " + Convert.ToString(result));
```

<a name="uo-predictedx-1讀取一個元件---直接腳本"></a>
#### 1。讀取一個元件 - 直接腳本

**參數與執行流程：**

- 預測儲存一次無參數呼叫； Convert.ToString 格式化日誌的數字。

```csharp
var predicted = UO.PredictedX();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predictedx-2觀察預測變化---腳本函數"></a>
#### 2。觀察預測變化 - 腳本函數

**參數與執行流程：**

- UO.Wait(100) 將範例暫停100 毫秒。即使有中間運動，前後也可以重疊；這些讀數不會引發運動。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedX();
    await Delay(100);
    var after = UO.PredictedX();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-predictedx-3完整的比較功能-腳本類"></a>
#### 3。完整的比較功能-腳本類

**參數與執行流程：**

- 預期 - 座標/高度/方向的範例，而不是本機指令的參數。 PredictionEquals 檢查UO.Self()，讀取一次值，若相等則回傳1（滿足條件），否則回傳0（不滿足條件）。整個函數程式碼如下Main所示。一個組成部分的巧合並不意味著到達。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(Truth(PredictionEquals(1445)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedX();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-predictedx-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-predictedx-uopredictedx--uopredictedx"></a>
#### `UO.PredictedX()` — `UO.PredictedX()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-C#helper-cdc90c06e994f906).
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](ZH-TW-Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "predictedx": return new InjectionValue(ReadPredictedCoordinate(0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-predictedy"></a>
## UO.PredictedY

[Українська](UO-Topic-movement-Part-2#uo-predictedy) · [Русский](RU-UO-Topic-movement-Part-2#uo-predictedy) · [English](EN-UO-Topic-movement-Part-2#uo-predictedy) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-predictedy) · [Français](FR-UO-Topic-movement-Part-2#uo-predictedy) · [Italiano](IT-UO-Topic-movement-Part-2#uo-predictedy) · [Español](ES-UO-Topic-movement-Part-2#uo-predictedy) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-predictedy) · [日本語](JA-UO-Topic-movement-Part-2#uo-predictedy) · [한국어](KO-UO-Topic-movement-Part-2#uo-predictedy)

<a name="uo-predictedy-c-簽章"></a>
### C# 簽章

```csharp
int UO.PredictedY();
```

在角色已排隊的步驟之後讀取預測的 Y 座標。

<a name="uo-predictedy-參數"></a>
### 參數

沒有參數。

<a name="uo-predictedy-傳回值"></a>
### 傳回值

地圖單元格中的 int Y。 0 - 有效座標或缺少字元。

<a name="uo-predictedy-行為"></a>
### 行為

- 只有語法中顯示的函數是不帶參數的UO。沒有目標、serial、type、目標、距離或逾時參數。不是bool、ID或平鋪符號：1的數字並不意味著實現目標。
- GetEndPosition 讀取最後一個已新增的 Mobile.Step 的 X/Y/Z/方向。當佇列為空時，讀取角色的目前位置/方向。這是一次 O(1) ​​讀取：不檢索步驟、不發送運動和資料包、不計算路線、命令不等待成就。
- X 和 Y 是世界/地圖座標，而不是容器 Gump 像素。 Z 是高度，而不是樓層數。傳回單一元件，而不是陣列或整個路線的最終目的地。
- 這是當地的預測，而不是確認的抵達。新的/已完成的步驟、伺服器故障、佇列清理或傳送都可以改變它。單一元件呼叫不是原子的； X 匹配不能證明 Y/Z 匹配或伺服器確認。
- Invoke 在遊戲執行緒上執行讀取；工作執行緒正在等待管理器處理請求。取消腳本會中斷等待。不會新增暫停和額外的網路請求。
- 不含 IPredictedMovementBridge 的 IApiBridge 外部實作保留目前座標/方向的回退讀數。經典UO實現了隊列感知介面。

<a name="uo-predictedy-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-predictedy-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.PredictedY();
UO.Print("PredictedY: " + Convert.ToString(result));
```

<a name="uo-predictedy-1讀取一個元件---直接腳本"></a>
#### 1。讀取一個元件 - 直接腳本

**參數與執行流程：**

- 預測儲存一次無參數呼叫； Convert.ToString 格式化日誌的數字。

```csharp
var predicted = UO.PredictedY();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predictedy-2觀察預測變化---腳本函數"></a>
#### 2。觀察預測變化 - 腳本函數

**參數與執行流程：**

- UO.Wait(100) 將範例暫停100 毫秒。即使有中間運動，前後也可以重疊；這些讀數不會引發運動。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedY();
    await Delay(100);
    var after = UO.PredictedY();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-predictedy-3完整的比較功能-腳本類"></a>
#### 3。完整的比較功能-腳本類

**參數與執行流程：**

- 預期 - 座標/高度/方向的範例，而不是本機指令的參數。 PredictionEquals 檢查UO.Self()，讀取一次值，若相等則回傳1（滿足條件），否則回傳0（不滿足條件）。整個函數程式碼如下Main所示。一個組成部分的巧合並不意味著到達。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(Truth(PredictionEquals(1690)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedY();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-predictedy-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-predictedy-uopredictedy--uopredictedy"></a>
#### `UO.PredictedY()` — `UO.PredictedY()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-6#helper-66a58ac13d344457).
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](ZH-TW-Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(1)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "predictedy": return new InjectionValue(ReadPredictedCoordinate(1));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-predictedz"></a>
## UO.PredictedZ

[Українська](UO-Topic-movement-Part-2#uo-predictedz) · [Русский](RU-UO-Topic-movement-Part-2#uo-predictedz) · [English](EN-UO-Topic-movement-Part-2#uo-predictedz) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-predictedz) · [Français](FR-UO-Topic-movement-Part-2#uo-predictedz) · [Italiano](IT-UO-Topic-movement-Part-2#uo-predictedz) · [Español](ES-UO-Topic-movement-Part-2#uo-predictedz) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-predictedz) · [日本語](JA-UO-Topic-movement-Part-2#uo-predictedz) · [한국어](KO-UO-Topic-movement-Part-2#uo-predictedz)

<a name="uo-predictedz-c-簽章"></a>
### C# 簽章

```csharp
int UO.PredictedZ();
```

在角色已經排隊的步驟之後讀取預測的 Z 高度。

<a name="uo-predictedz-參數"></a>
### 參數

沒有參數。

<a name="uo-predictedz-傳回值"></a>
### 傳回值

int Z，有符號高度 -128..127；保留負值。 0 - 可接受的高度或角色缺失。

<a name="uo-predictedz-行為"></a>
### 行為

- 只有語法中顯示的函數是不帶參數的UO。沒有目標、serial、type、目標、距離或逾時參數。不是bool、ID或平鋪符號：1的數字並不意味著實現目標。
- GetEndPosition 讀取最後一個已新增的 Mobile.Step 的 X/Y/Z/方向。當佇列為空時，讀取角色的目前位置/方向。這是一次 O(1) ​​讀取：不檢索步驟、不發送運動和資料包、不計算路線、命令不等待成就。
- X 和 Y 是世界/地圖座標，而不是容器 Gump 像素。 Z 是高度，而不是樓層數。傳回單一元件，而不是陣列或整個路線的最終目的地。
- 這是當地的預測，而不是確認的抵達。新的/已完成的步驟、伺服器故障、佇列清理或傳送都可以改變它。單一元件呼叫不是原子的； X 匹配不能證明 Y/Z 匹配或伺服器確認。
- Invoke 在遊戲執行緒上執行讀取；工作執行緒正在等待管理器處理請求。取消腳本會中斷等待。不會新增暫停和額外的網路請求。
- 不含 IPredictedMovementBridge 的 IApiBridge 外部實作保留目前座標/方向的回退讀數。經典UO實現了隊列感知介面。

<a name="uo-predictedz-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-predictedz-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.PredictedZ();
UO.Print("PredictedZ: " + Convert.ToString(result));
```

<a name="uo-predictedz-1讀取一個元件---直接腳本"></a>
#### 1。讀取一個元件 - 直接腳本

**參數與執行流程：**

- 預測儲存一次無參數呼叫； Convert.ToString 格式化日誌的數字。

```csharp
var predicted = UO.PredictedZ();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predictedz-2觀察預測變化---腳本函數"></a>
#### 2。觀察預測變化 - 腳本函數

**參數與執行流程：**

- UO.Wait(100) 將範例暫停100 毫秒。即使有中間運動，前後也可以重疊；這些讀數不會引發運動。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedZ();
    await Delay(100);
    var after = UO.PredictedZ();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-predictedz-3完整的比較功能-腳本類"></a>
#### 3。完整的比較功能-腳本類

**參數與執行流程：**

- 預期 - 座標/高度/方向的範例，而不是本機指令的參數。 PredictionEquals 檢查UO.Self()，讀取一次值，若相等則回傳1（滿足條件），否則回傳0（不滿足條件）。整個函數程式碼如下Main所示。一個組成部分的巧合並不意味著到達。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(Truth(PredictionEquals(-4)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedZ();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-predictedz-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-predictedz-uopredictedz--uopredictedz"></a>
#### `UO.PredictedZ()` — `UO.PredictedZ()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-0#helper-02edaf3c1614fe51).
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](ZH-TW-Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(2)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "predictedz": return new InjectionValue(ReadPredictedCoordinate(2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setrunmounttimer"></a>
## UO.SetRunMountTimer

[Українська](UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setrunmounttimer)

<a name="uo-setrunmounttimer-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetRunMountTimer(object? value);
```

設定騎馬跑步的步數間隔。用於故意減慢或恢復到標準速度。您無法使用此命令將移動速度加快到超出標準速度。

<a name="uo-setrunmounttimer-參數"></a>
### 參數

- `value` — 所需的整數毫秒數。範圍100..2000；較小的值，包括0和負值，上升到100，較大的值下降到2000。

<a name="uo-setrunmounttimer-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話。若要讀取應用的間距，請使用 UO.GetRunMountTimer()。這不是伺服器對步驟的確認。

<a name="uo-setrunmounttimer-行為"></a>
### 行為

- 此設定適用於騎乘模式。標準和最小允許值為100 ms；上限為2000毫秒。其他三種模式有單獨的設定。
- 這是角色的本地移動間隔，而不是 ping、FPS、尋路超時或測量的伺服器步驟持續時間。增加數量會減慢移動速度；低於標準間隔不會加快資料包的發送速度。
- 隊伍本身不會開始移動，不會登上坐騎，也不會改變步行/跑步模式。駕駛時選擇模式；客戶端也會考慮伺服器指定的速度模式和航班。
- 此設定對於該客戶端的移動是通用的：可以透過手動控制、地圖路線和其他腳本來使用。暫時更改，保留先前的值，操作結束後恢復；不要同時從多個程式更改一種模式。
- 轉身和斜步與正常動作不同。伺服器確認、通訊延遲和障礙可能會增加實際時間。客戶端不會發送一系列加速步驟來彌補遺失的幀。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

<a name="uo-setrunmounttimer-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-setrunmounttimer-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetRunMountTimer");
UO.SetRunMountTimer(100);
```

<a name="uo-setrunmounttimer-1恢復標準節奏---直接腳本"></a>
#### 1。恢復標準節奏 - 直接腳本

**參數與執行流程：**

- 值=100 — 毫秒。該呼叫設定後續移動，但不啟動路線。

```csharp
UO.SetRunMountTimer(100);
```

<a name="uo-setrunmounttimer-2暫時減慢一個動作請求---腳本功能"></a>
#### 2。暫時減慢一個動作請求 - 腳本功能

**參數與執行流程：**

- 值=200 將 100 毫秒加到標準間隔。這項變更僅適用於騎馬跑步。例如，選擇一個自由方向。
- UO.Step 得到 Direction=2 且正在運行=true。代碼7只能表示轉彎；其他代碼不是true/false。 `finally` 在正常關機或錯誤處理時恢復先前的設定。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.GetRunMountTimer();
    try
    {
        UO.SetRunMountTimer(200);
        var stepResult = UO.Step(2, true);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetRunMountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setrunmounttimer-3檢查防止值過低的保護---腳本類"></a>
#### 3。檢查防止值過低的保護 - 腳本類

**參數與執行流程：**

- 應用 Value=1 後等於100。此範例不移動字元並恢復原始間距。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var previous = UO.GetRunMountTimer();
        try
        {
            UO.SetRunMountTimer(1);
            var applied = UO.GetRunMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetRunMountTimer(previous);
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setrunmounttimer-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-setrunmounttimer-uosetrunmounttimervalue--uosetrunmounttimerany"></a>
#### `UO.SetRunMountTimer(value)` — `UO.SetRunMountTimer(Any)`

**參數:** `value` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-9#helper-9c3305da89b5f235).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](ZH-TW-Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 100)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](ZH-TW-Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setrunmounttimer":

                    state.RunMountTimer = ClampMoveTimer(Arg(0), 100);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setrununmounttimer"></a>
## UO.SetRunUnmountTimer

[Українська](UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setrununmounttimer)

<a name="uo-setrununmounttimer-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetRunUnmountTimer(object? value);
```

設定步行步幅間隔。用於故意減慢或恢復到標準速度。您無法使用此命令將移動速度加快到超出標準速度。

<a name="uo-setrununmounttimer-參數"></a>
### 參數

- `value` — 所需的整數毫秒數。範圍200..2000；較小的值，包括0和負值，上升到200，較大的值下降到2000。

<a name="uo-setrununmounttimer-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話。若要讀取應用的間距，請使用 UO.GetRunUnmountTimer()。這不是伺服器對步驟的確認。

<a name="uo-setrununmounttimer-行為"></a>
### 行為

- 此設定適用於步行模式。標準和最小允許值為200 ms；上限為2000毫秒。其他三種模式有單獨的設定。
- 這是角色的本地移動間隔，而不是 ping、FPS、尋路超時或測量的伺服器步驟持續時間。增加數量會減慢移動速度；低於標準間隔不會加快資料包的發送速度。
- 隊伍本身不會開始移動，不會登上坐騎，也不會改變步行/跑步模式。駕駛時選擇模式；客戶端也會考慮伺服器指定的速度模式和航班。
- 此設定對於該客戶端的移動是通用的：可以透過手動控制、地圖路線和其他腳本來使用。暫時更改，保留先前的值，操作結束後恢復；不要同時從多個程式更改一種模式。
- 轉身和斜步與正常動作不同。伺服器確認、通訊延遲和障礙可能會增加實際時間。客戶端不會發送一系列加速步驟來彌補遺失的幀。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

<a name="uo-setrununmounttimer-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-setrununmounttimer-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetRunUnmountTimer");
UO.SetRunUnmountTimer(200);
```

<a name="uo-setrununmounttimer-1恢復標準節奏---直接腳本"></a>
#### 1。恢復標準節奏 - 直接腳本

**參數與執行流程：**

- 值=200 — 毫秒。該呼叫設定後續移動，但不啟動路線。

```csharp
UO.SetRunUnmountTimer(200);
```

<a name="uo-setrununmounttimer-2暫時減慢一個動作請求---腳本功能"></a>
#### 2。暫時減慢一個動作請求 - 腳本功能

**參數與執行流程：**

- 值=300 將 100 毫秒加到標準間隔。這項變更僅適用於步行跑步。例如，選擇一個自由方向。
- UO.Step 得到 Direction=2 且正在運行=true。代碼7只能表示轉彎；其他代碼不是true/false。 `finally` 在正常關機或錯誤處理時恢復先前的設定。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.GetRunUnMountTimer();
    try
    {
        UO.SetRunUnmountTimer(300);
        var stepResult = UO.Step(2, true);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetRunUnmountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setrununmounttimer-3檢查防止值過低的保護---腳本類"></a>
#### 3。檢查防止值過低的保護 - 腳本類

**參數與執行流程：**

- 應用 Value=1 後等於200。此範例不移動字元並恢復原始間距。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var previous = UO.GetRunUnMountTimer();
        try
        {
            UO.SetRunUnmountTimer(1);
            var applied = UO.GetRunUnMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetRunUnmountTimer(previous);
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setrununmounttimer-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-setrununmounttimer-uosetrununmounttimervalue--uosetrununmounttimerany"></a>
#### `UO.SetRunUnmountTimer(value)` — `UO.SetRunUnmountTimer(Any)`

**參數:** `value` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-F#helper-f7bbd8d82fe16e41).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](ZH-TW-Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 200)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](ZH-TW-Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setrununmounttimer":

                    state.RunUnmountTimer = ClampMoveTimer(Arg(0), 200);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setwalkmounttimer"></a>
## UO.SetWalkMountTimer

[Українська](UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setwalkmounttimer)

<a name="uo-setwalkmounttimer-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetWalkMountTimer(object? value);
```

設定騎馬行走的步數間隔。用於故意減慢或恢復到標準速度。您無法使用此命令將移動速度加快到超出標準速度。

<a name="uo-setwalkmounttimer-參數"></a>
### 參數

- `value` — 所需的整數毫秒數。範圍200..2000；較小的值，包括0和負值，上升到200，較大的值下降到2000。

<a name="uo-setwalkmounttimer-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話。若要讀取應用的間距，請使用 UO.GetWalkMountTimer()。這不是伺服器對步驟的確認。

<a name="uo-setwalkmounttimer-行為"></a>
### 行為

- 此設定適用於騎乘模式。標準和最小允許值為200 ms；上限為2000毫秒。其他三種模式有單獨的設定。
- 這是角色的本地移動間隔，而不是 ping、FPS、尋路超時或測量的伺服器步驟持續時間。增加數量會減慢移動速度；低於標準間隔不會加快資料包的發送速度。
- 隊伍本身不會開始移動，不會登上坐騎，也不會改變步行/跑步模式。駕駛時選擇模式；客戶端也會考慮伺服器指定的速度模式和航班。
- 此設定對於該客戶端的移動是通用的：可以透過手動控制、地圖路線和其他腳本來使用。暫時更改，保留先前的值，操作結束後恢復；不要同時從多個程式更改一種模式。
- 轉身和斜步與正常動作不同。伺服器確認、通訊延遲和障礙可能會增加實際時間。客戶端不會發送一系列加速步驟來彌補遺失的幀。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

<a name="uo-setwalkmounttimer-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-setwalkmounttimer-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetWalkMountTimer");
UO.SetWalkMountTimer(200);
```

<a name="uo-setwalkmounttimer-1恢復標準節奏---直接腳本"></a>
#### 1。恢復標準節奏 - 直接腳本

**參數與執行流程：**

- 值=200 — 毫秒。該呼叫設定後續移動，但不啟動路線。

```csharp
UO.SetWalkMountTimer(200);
```

<a name="uo-setwalkmounttimer-2暫時減慢一個動作請求---腳本功能"></a>
#### 2。暫時減慢一個動作請求 - 腳本功能

**參數與執行流程：**

- 值=300 將 100 毫秒加到標準間隔。這項變更僅適用於騎馬。例如，選擇一個自由方向。
- UO.Step 得到 Direction=2 且正在運行=false。代碼7只能表示轉彎；其他代碼不是true/false。 `finally` 在正常關機或錯誤處理時恢復先前的設定。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.GetWalkMountTimer();
    try
    {
        UO.SetWalkMountTimer(300);
        var stepResult = UO.Step(2, false);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetWalkMountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setwalkmounttimer-3檢查防止值過低的保護---腳本類"></a>
#### 3。檢查防止值過低的保護 - 腳本類

**參數與執行流程：**

- 應用 Value=1 後等於200。此範例不移動字元並恢復原始間距。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var previous = UO.GetWalkMountTimer();
        try
        {
            UO.SetWalkMountTimer(1);
            var applied = UO.GetWalkMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetWalkMountTimer(previous);
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setwalkmounttimer-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-setwalkmounttimer-uosetwalkmounttimervalue--uosetwalkmounttimerany"></a>
#### `UO.SetWalkMountTimer(value)` — `UO.SetWalkMountTimer(Any)`

**參數:** `value` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-A#helper-a0626f26deffd451).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](ZH-TW-Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 200)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](ZH-TW-Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setwalkmounttimer":

                    state.WalkMountTimer = ClampMoveTimer(Arg(0), 200);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setwalkunmounttimer"></a>
## UO.SetWalkUnmountTimer

[Українська](UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setwalkunmounttimer)

<a name="uo-setwalkunmounttimer-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetWalkUnmountTimer(object? value);
```

設定行走步數間隔。用於故意減慢或恢復到標準速度。您無法使用此命令將移動速度加快到超出標準速度。

<a name="uo-setwalkunmounttimer-參數"></a>
### 參數

- `value` — 所需的整數毫秒數。範圍400..2000；較小的值，包括0和負值，上升到400，較大的值下降到2000。

<a name="uo-setwalkunmounttimer-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話。若要讀取應用的間距，請使用 UO.GetWalkUnmountTimer()。這不是伺服器對步驟的確認。

<a name="uo-setwalkunmounttimer-行為"></a>
### 行為

- 此設定適用於步行模式。標準和最小允許值為400 ms；上限為2000毫秒。其他三種模式有單獨的設定。
- 這是角色的本地移動間隔，而不是 ping、FPS、尋路超時或測量的伺服器步驟持續時間。增加數量會減慢移動速度；低於標準間隔不會加快資料包的發送速度。
- 隊伍本身不會開始移動，不會登上坐騎，也不會改變步行/跑步模式。駕駛時選擇模式；客戶端也會考慮伺服器指定的速度模式和航班。
- 此設定對於該客戶端的移動是通用的：可以透過手動控制、地圖路線和其他腳本來使用。暫時更改，保留先前的值，操作結束後恢復；不要同時從多個程式更改一種模式。
- 轉身和斜步與正常動作不同。伺服器確認、通訊延遲和障礙可能會增加實際時間。客戶端不會發送一系列加速步驟來彌補遺失的幀。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

<a name="uo-setwalkunmounttimer-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-setwalkunmounttimer-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetWalkUnmountTimer");
UO.SetWalkUnmountTimer(400);
```

<a name="uo-setwalkunmounttimer-1恢復標準節奏---直接腳本"></a>
#### 1。恢復標準節奏 - 直接腳本

**參數與執行流程：**

- 值=400 — 毫秒。該呼叫設定後續移動，但不啟動路線。

```csharp
UO.SetWalkUnmountTimer(400);
```

<a name="uo-setwalkunmounttimer-2暫時減慢一個動作請求---腳本功能"></a>
#### 2。暫時減慢一個動作請求 - 腳本功能

**參數與執行流程：**

- 值=500 將 100 毫秒加到標準間隔。此變更僅適用於步行。例如，選擇一個自由方向。
- UO.Step 得到 Direction=2 且正在運行=false。代碼7只能表示轉彎；其他代碼不是true/false。 `finally` 在正常關機或錯誤處理時恢復先前的設定。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.GetWalkUnmountTimer();
    try
    {
        UO.SetWalkUnmountTimer(500);
        var stepResult = UO.Step(2, false);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetWalkUnmountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setwalkunmounttimer-3檢查防止值過低的保護---腳本類"></a>
#### 3。檢查防止值過低的保護 - 腳本類

**參數與執行流程：**

- 應用 Value=1 後等於400。此範例不移動字元並恢復原始間距。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var previous = UO.GetWalkUnmountTimer();
        try
        {
            UO.SetWalkUnmountTimer(1);
            var applied = UO.GetWalkUnmountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetWalkUnmountTimer(previous);
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setwalkunmounttimer-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-setwalkunmounttimer-uosetwalkunmounttimervalue--uosetwalkunmounttimerany"></a>
#### `UO.SetWalkUnmountTimer(value)` — `UO.SetWalkUnmountTimer(Any)`

**參數:** `value` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-B#helper-b560dc2de798ee58).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](ZH-TW-Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 400)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](ZH-TW-Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setwalkunmounttimer":

                    state.WalkUnmountTimer = ClampMoveTimer(Arg(0), 400);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-step"></a>
## UO.Step

[Українська](UO-Topic-movement-Part-2#uo-step) · [Русский](RU-UO-Topic-movement-Part-2#uo-step) · [English](EN-UO-Topic-movement-Part-2#uo-step) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-step) · [Français](FR-UO-Topic-movement-Part-2#uo-step) · [Italiano](IT-UO-Topic-movement-Part-2#uo-step) · [Español](ES-UO-Topic-movement-Part-2#uo-step) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-step) · [日本語](JA-UO-Topic-movement-Part-2#uo-step) · [한국어](KO-UO-Topic-movement-Part-2#uo-step)

<a name="uo-step-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.Step(object? direction, object? running);
```

請求單步/旋轉，如果發送了一步，則等待伺服器確認。

<a name="uo-step-參數"></a>
### 參數

- `direction` - 方向 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW。此實作適用於按位 &7;使用 0..7 為了清楚起見。
- `running` - true/1 - 運行請求，false/0 - 步驟。伺服器運動延遲仍然存在；這不是速度倍增器。

<a name="uo-step-傳回值"></a>
### 傳回值

int: 7 — 此步驟已確認或僅執行轉彎； 5 — 伺服器拒絕了該步驟； 4 — 確認逾時（直到 10000 多發性硬化症）; 3 — 該步驟被客戶端阻止； 2 — 隊列已滿； 0 - 一般故障、關機或缺乏耐力。這不是 true/false：例如非零代碼 5 意味著拒絕。

<a name="uo-step-行為"></a>
### 行為

- 一支隊伍可以先輪換角色；這並不一定意味著要移動到下一個方塊。
- 考慮moveCheckStamina、moveExitOnDisconnect 和moveOpenDoor。伺服器封禁和本地封禁是不同的。
- 不要在沒有分析結果的情況下循環重複該命令，並且UO.Wait：運動隊列和伺服器速度受到限制。
- 遊戲串流上的QueueStep檢查玩家、連接、方向、隊列、節奏和本地流量。在Player.Walk之前，每次呼叫分別記錄其序列和Walker的Confirm/Deny代；然後傳回 Result 以及此快照。 Step和pending StepControlled只檢查這個存儲的對，而不檢查下一個請求的公共字段；替補球員/沃克以普遍拒絕結束了等待。確認另一個常規命令不會確認此步驟。沒有移動的旋轉仍然是一個單獨的情況。

<a name="uo-step-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-step-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.Step(2, false);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-step-1向東邁進---直接腳本"></a>
#### 1。向東邁進 - 直接腳本

**參數與執行流程：**

- Direction=2 — E，跑步=false — 步驟。
- 檢查確切的代碼7；要確認移動，請比較前後的 X/Y。

```csharp
var result = UO.Step(2, false);
if (Truth(result == 7))
{
    UO.Print("Step accepted or turn completed");
}
else
{
    UO.Print("Movement status: " + Convert.ToString(result));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-step-2區分旋轉和平移---腳本函數"></a>
#### 2。區分旋轉和平移 - 腳本函數

**參數與執行流程：**

- Direction=0 — N. 在呼叫之前和之後讀取座標。
- 旋轉或故障時可能位置不變，因此單獨需要結果。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var result = UO.Step(0, false);
    if (Truth(UO.GetX() == x) && Truth(UO.GetY() == y))
    {
        UO.Print("Position unchanged; status=" + Convert.ToString(result));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-step-3運行時處理伺服器故障---腳本類"></a>
#### 3。運行時處理伺服器故障 - 腳本類

**參數與執行流程：**

- Direction=4 — S, Running=true.
- 代碼5—伺服器故障。 UO.Wait=250 ms 指定腳本暫停，不保證下次嘗試會成功。

<a name="uo-step-標準行駛速度"></a>
### 標準行駛速度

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
        var result = UO.Step(4, true);
        if (Truth(result == 5))
        {
            UO.Print("Server denied the step");
            await Delay(250);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-step-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-step-uostepdirection-running--uostepanyany"></a>
#### `UO.Step(direction, running)` — `UO.Step(Any,Any)`

**參數:** `direction` (Any), `running` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-8#helper-89f6b9c79991faa6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](ZH-TW-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`](ZH-TW-Runtime-Helpers-D#helper-ddf8ee58689cc375): `bridge.OpenDoor()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step`](ZH-TW-Runtime-Helpers-C#helper-c70034395d6b6275): `bridge.Step(Arg(0) & 7, Arg(1) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](ZH-TW-Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "step":

                    if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)

                        return new InjectionValue(0);

                    if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)

                        return new InjectionValue(0);

                    if (state.MoveOpenDoor != 0)

                        bridge.OpenDoor();

                    return new InjectionValue(bridge.Step(Arg(0) & 7, Arg(1) != 0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-stepq"></a>
## UO.StepQ

[Українська](UO-Topic-movement-Part-2#uo-stepq) · [Русский](RU-UO-Topic-movement-Part-2#uo-stepq) · [English](EN-UO-Topic-movement-Part-2#uo-stepq) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-stepq) · [Français](FR-UO-Topic-movement-Part-2#uo-stepq) · [Italiano](IT-UO-Topic-movement-Part-2#uo-stepq) · [Español](ES-UO-Topic-movement-Part-2#uo-stepq) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-stepq) · [日本語](JA-UO-Topic-movement-Part-2#uo-stepq) · [한국어](KO-UO-Topic-movement-Part-2#uo-stepq)

<a name="uo-stepq-c-簽章"></a>
### C# 簽章

```csharp
int UO.StepQ(object? direction, object? run);
int UO.StepQ(object? direction, object? run, object? timeout);
int UO.StepQ(object? direction, object? run, object? timeout, object? queue);
int UO.StepQ(object? direction, object? run, object? timeout, object? queue, object? waitForAck);
```

請求通過隊列一步；附加表格可以等待隊列空閒並確認。

<a name="uo-stepq-參數"></a>
### 參數

- `direction` - 方向 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW。此實作適用於按位 &7;使用 0..7 為了清楚起見。
- `run` - true/1 - 運行請求，false/0 - 步驟。伺服器運動延遲仍然存在；這不是速度倍增器。
- `timeout` — 可選的佇列等待時間（以毫秒為單位）。 0/負數不等待釋放；waitForAck=true 且超時 =0 預計在 10000 毫秒前確認。如果值為正數，則等待確認會收到相同持續時間的單獨時間段。
- `queue` — 可選標誌，預設true。請求步驟時，false傳輸forcePacket；不會覆寫伺服器限製或清除累積的佇列。
- `waitForAck` - false/缺席 - 立即回傳語句的結果。 true — 對於發送的步驟，等待確認/拒絕。

<a name="uo-stepq-傳回值"></a>
### 傳回值

int 沒有 waitForAck: 0..255 — 發送請求的序列，包括有效的 0; 256 - 僅轉彎； -2 ——對顧客造成的障礙； -1 - 一般故障/佇列已滿/關閉/耐力。和 waitForAck=true: 7 - 確認， 5 - 伺服器故障， 4 - 暫停; -1/-2/256 保留之前的意思。數位 7 以一種無需等待的形式 - 順序，而不是確認。檢查具體的數字代碼；如果（結果）為 int V C# 不可接受的。

<a name="uo-stepq-行為"></a>
### 行為

- 一支隊伍可以先輪換角色；這並不一定意味著要移動到下一個方塊。
- 考慮moveCheckStamina、moveExitOnDisconnect 和moveOpenDoor。伺服器封禁和本地封禁是不同的。
- 不要在沒有分析結果的情況下循環重複該命令，並且UO.Wait：運動隊列和伺服器速度受到限制。
- 如果不等待，則命令不會確認位置變更。 LastStepQUsedDoor 表示嘗試開門，而不是該步驟的結果。
- 遊戲串流上的QueueStep檢查玩家、連接、方向、隊列、節奏和本地流量。在Player.Walk之前，每次呼叫分別記錄其序列和Walker的Confirm/Deny代；然後傳回 Result 以及此快照。 Step和pending StepControlled只檢查這個存儲的對，而不檢查下一個請求的公共字段；替補球員/沃克以普遍拒絕結束了等待。確認另一個常規命令不會確認此步驟。沒有移動的旋轉仍然是一個單獨的情況。

<a name="uo-stepq-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-stepq-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.StepQ(2, false);
UO.Print("StepQ: " + Convert.ToString(result));
```

<a name="uo-stepq-1無需等待即可取得序列---直接腳本"></a>
#### 1。無需等待即可取得序列 - 直接腳本

**參數與執行流程：**

- 方向=2 — E，跑=false。兩個參數表示正常設置，無需等待確認。
- 序列=0是有效的分階段成功；序列=256表示旋轉。

```csharp
var sequence = UO.StepQ(2, false);
if (Truth(sequence >= 0) && Truth(sequence <= 255))
{
    UO.Print("Queued sequence: " + Convert.ToString(sequence));
}
else
{
    UO.Print("Queue status: " + Convert.ToString(sequence));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-stepq-2等待確認-腳本功能"></a>
#### 2。等待確認-腳本功能

**參數與執行流程：**

- direction=4 — S, run=true, timeout=1500 多發性硬化症。隊列=true, waitForAck=true.
- 等待座位然後確認可能需要最多兩個 1500 毫秒的時間間隔。 256需要單獨考慮旋轉。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = UO.StepQ(4, true, 1500, true, true);
    if (Truth(status == 7))
    {
        UO.Print("Server confirmed");
    }
    else
    {
        UO.Print("Step status: " + Convert.ToString(status));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-stepq-3單獨處理本地wall-script類"></a>
#### 3。單獨處理本地wall-script類

**參數與執行流程：**

- 方向 =6 — W，跑=false；timeout=0不排隊等待；隊列=false請求forcePacket，waitForAck=false。
- ForcePacket不賦予穿牆的權利。對於-2，計算不同的路由，而不是再次發送到相同的小區。

<a name="uo-stepq-標準行駛速度"></a>
### 標準行駛速度

最小步數間隔：步行-步行400毫秒，跑步200毫秒；騎乘-步行200毫秒，跑步100毫秒。

這些是標準客戶端限制，而不是為您的分片自動定義的設定。伺服器速度和飛行模式是分開計算的。腳本計時器可以減慢移動速度，但不會減少這些限制。

步骤、路线、Follow、鼠标/按键控制和地图使用角色的共享队列。伺服器替換路線、轉彎或調整位置不會取消步驟請求後剩餘的暫停。延遲之後，沒有快速突發來補償遺失的幀。等待確認、障礙和溝通不良可能會減慢行動速度。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var status = UO.StepQ(6, false, 0, false, false);
        if (Truth(status == -2))
        {
            UO.Print("Local obstacle; calculate another route");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-stepq-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-stepq-uostepqdirection-run--uostepqanyany"></a>
#### `UO.StepQ(direction, run)` — `UO.StepQ(Any,Any)`

**參數:** `direction` (Any), `run` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](ZH-TW-Runtime-Helpers-5#helper-549cdc104f16c78d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](ZH-TW-Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<a name="uo-stepq-uostepqdirection-run-timeout--uostepqanyanyany"></a>
#### `UO.StepQ(direction, run, timeout)` — `UO.StepQ(Any,Any,Any)`

**參數:** `direction` (Any), `run` (Any), `timeout` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](ZH-TW-Runtime-Helpers-5#helper-549cdc104f16c78d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](ZH-TW-Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<a name="uo-stepq-uostepqdirection-run-timeout-queue--uostepqanyanyanyany"></a>
#### `UO.StepQ(direction, run, timeout, queue)` — `UO.StepQ(Any,Any,Any,Any)`

**參數:** `direction` (Any), `run` (Any), `timeout` (Any), `queue` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](ZH-TW-Runtime-Helpers-5#helper-549cdc104f16c78d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](ZH-TW-Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<a name="uo-stepq-uostepqdirection-run-timeout-queue-waitforack--uostepqanyanyanyanyany"></a>
#### `UO.StepQ(direction, run, timeout, queue, waitForAck)` — `UO.StepQ(Any,Any,Any,Any,Any)`

**參數:** `direction` (Any), `run` (Any), `timeout` (Any), `queue` (Any), `waitForAck` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](ZH-TW-Runtime-Helpers-5#helper-549cdc104f16c78d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](ZH-TW-Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-movebetweentwocorners"></a>
## UO.moveBetweenTwoCorners

[Українська](UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Русский](RU-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [English](EN-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Français](FR-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Italiano](IT-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Español](ES-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [日本語](JA-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [한국어](KO-UO-Topic-movement-Part-2#uo-movebetweentwocorners)

<a name="uo-movebetweentwocorners-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.moveBetweenTwoCorners();
dynamic UO.moveBetweenTwoCorners(object? value);
```

兩側方塊被遮蔽的對角線解析度。

<a name="uo-movebetweentwocorners-參數"></a>
### 參數

- `value` — 可選的新值。 0 禁止，非零變為1。無論客戶端的配置如何，伺服器都可能拒絕此類傳遞。

<a name="uo-movebetweentwocorners-傳回值"></a>
### 傳回值

int 是目前儲存的值。不帶參數僅讀取；帶參數傳回應用上述規則後的值。這是一種設置，而不是運動的結果。

<a name="uo-movebetweentwocorners-行為"></a>
### 行為

- 此設定儲存在運行時狀態中，並在啟動時由相應命令使用；變更不會自動覆蓋已建置的路徑。
- 傳回原始值顯示為正常完成。崩潰後，不會執行以下恢復行。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

<a name="uo-movebetweentwocorners-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-movebetweentwocorners-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.moveBetweenTwoCorners();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movebetweentwocorners-1讀取設定-直接腳本"></a>
#### 1。讀取設定-直接腳本

**參數與執行流程：**

- 沒有爭論，狀態就不會改變。
- value 是該設定的數值。

```csharp
var value = UO.moveBetweenTwoCorners();
UO.Print(Convert.ToString(value));
```

<a name="uo-movebetweentwocorners-2設定顯式值---腳本函數"></a>
#### 2。設定顯式值 - 腳本函數

**參數與執行流程：**

- 值=0。 0 禁止，非零變為1。無論客戶端的配置如何，伺服器都可能拒絕此類傳遞。
- 應用程式顯示的是節省的價值，而不是目標的成功實現。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveBetweenTwoCorners(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-movebetweentwocorners-3應用於腳本的某一部分---腳本類"></a>
#### 3。應用於腳本的某一部分 - 腳本類

**參數與執行流程：**

- previous 儲存初始設定； NewMoveXY 僅限於 3000 毫秒。
- 最後一條指令在正常運動返回後恢復設定。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var previous = UO.moveBetweenTwoCorners();
        UO.moveBetweenTwoCorners(0);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveBetweenTwoCorners(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-movebetweentwocorners-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-movebetweentwocorners-uomovebetweentwocorners--uomovebetweentwocorners"></a>
#### `UO.moveBetweenTwoCorners()` — `UO.moveBetweenTwoCorners()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-9#helper-95999ac8bffaeeb1).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "movebetweentwocorners":

                    if (arguments.Length > 0) state.MoveBetweenTwoCorners = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.MoveBetweenTwoCorners);
```

<a name="uo-movebetweentwocorners-uomovebetweentwocornersvalue--uomovebetweentwocornersany"></a>
#### `UO.moveBetweenTwoCorners(value)` — `UO.moveBetweenTwoCorners(Any)`

**參數:** `value` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-9#helper-95999ac8bffaeeb1).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "movebetweentwocorners":

                    if (arguments.Length > 0) state.MoveBetweenTwoCorners = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.MoveBetweenTwoCorners);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-movecheckstamina"></a>
## UO.moveCheckStamina

[Українська](UO-Topic-movement-Part-2#uo-movecheckstamina) · [Русский](RU-UO-Topic-movement-Part-2#uo-movecheckstamina) · [English](EN-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Français](FR-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Italiano](IT-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Español](ES-UO-Topic-movement-Part-2#uo-movecheckstamina) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-movecheckstamina) · [日本語](JA-UO-Topic-movement-Part-2#uo-movecheckstamina) · [한국어](KO-UO-Topic-movement-Part-2#uo-movecheckstamina)

<a name="uo-movecheckstamina-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.moveCheckStamina();
dynamic UO.moveCheckStamina(object? value);
```

移動指令的最低耐力。

<a name="uo-movecheckstamina-參數"></a>
### 參數

- `value` — 可選的新值。整數>=0；負數變成0。零關閉閾值檢查。

<a name="uo-movecheckstamina-傳回值"></a>
### 傳回值

int 是目前儲存的值。不帶參數僅讀取；帶參數傳回應用上述規則後的值。這是一種設置，而不是運動的結果。

<a name="uo-movecheckstamina-行為"></a>
### 行為

- 此設定儲存在運行時狀態中，並在啟動時由相應命令使用；變更不會自動覆蓋已建置的路徑。
- 傳回原始值顯示為正常完成。崩潰後，不會執行以下恢復行。
- 預設為1。值0禁用此本地檢查；正值設定最小耐力。低於閾值時，發射將被拒絕或停止移動，而不是等待耐力恢復。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

<a name="uo-movecheckstamina-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-movecheckstamina-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.moveCheckStamina();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movecheckstamina-1讀取設定-直接腳本"></a>
#### 1。讀取設定-直接腳本

**參數與執行流程：**

- 沒有爭論，狀態就不會改變。
- value 是該設定的數值。

```csharp
var value = UO.moveCheckStamina();
UO.Print(Convert.ToString(value));
```

<a name="uo-movecheckstamina-2設定顯式值---腳本函數"></a>
#### 2。設定顯式值 - 腳本函數

**參數與執行流程：**

- 值=15。整數>=0；負數變成0。零關閉閾值檢查。
- 應用程式顯示的是節省的價值，而不是目標的成功實現。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveCheckStamina(15);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-movecheckstamina-3應用於腳本的某一部分---腳本類"></a>
#### 3。應用於腳本的某一部分 - 腳本類

**參數與執行流程：**

- previous 儲存初始設定； NewMoveXY 僅限於 3000 毫秒。
- 最後一條指令在正常運動返回後恢復設定。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var previous = UO.moveCheckStamina();
        UO.moveCheckStamina(15);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveCheckStamina(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-movecheckstamina-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-movecheckstamina-uomovecheckstamina--uomovecheckstamina"></a>
#### `UO.moveCheckStamina()` — `UO.moveCheckStamina()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-9#helper-9e5cc5730719b100).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "movecheckstamina": if (arguments.Length > 0) state.MoveCheckStamina = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveCheckStamina);
```

<a name="uo-movecheckstamina-uomovecheckstaminavalue--uomovecheckstaminaany"></a>
#### `UO.moveCheckStamina(value)` — `UO.moveCheckStamina(Any)`

**參數:** `value` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-9#helper-9e5cc5730719b100).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "movecheckstamina": if (arguments.Length > 0) state.MoveCheckStamina = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveCheckStamina);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moveexitondisconnect"></a>
## UO.moveExitOnDisconnect

[Українська](UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Русский](RU-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [English](EN-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Français](FR-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Italiano](IT-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Español](ES-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [日本語](JA-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [한국어](KO-UO-Topic-movement-Part-2#uo-moveexitondisconnect)

<a name="uo-moveexitondisconnect-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.moveExitOnDisconnect();
dynamic UO.moveExitOnDisconnect(object? value);
```

連線中斷時停止/拒絕移動。

<a name="uo-moveexitondisconnect-參數"></a>
### 參數

- `value` — 可選的新值。 0 關閉，非零變成1。停用驗證可防止您在沒有連線的情況下在伺服器上移動。

<a name="uo-moveexitondisconnect-傳回值"></a>
### 傳回值

int 是目前儲存的值。不帶參數僅讀取；帶參數傳回應用上述規則後的值。這是一種設置，而不是運動的結果。

<a name="uo-moveexitondisconnect-行為"></a>
### 行為

- 此設定儲存在運行時狀態中，並在啟動時由相應命令使用；變更不會自動覆蓋已建置的路徑。
- 傳回原始值顯示為正常完成。崩潰後，不會執行以下恢復行。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

<a name="uo-moveexitondisconnect-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-moveexitondisconnect-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.moveExitOnDisconnect();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveexitondisconnect-1讀取設定-直接腳本"></a>
#### 1。讀取設定-直接腳本

**參數與執行流程：**

- 沒有爭論，狀態就不會改變。
- value 是該設定的數值。

```csharp
var value = UO.moveExitOnDisconnect();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveexitondisconnect-2設定顯式值---腳本函數"></a>
#### 2。設定顯式值 - 腳本函數

**參數與執行流程：**

- 值=1。 0 關閉，非零變成1。停用驗證可防止您在沒有連線的情況下在伺服器上移動。
- 應用程式顯示的是節省的價值，而不是目標的成功實現。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveExitOnDisconnect(1);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveexitondisconnect-3應用於腳本的某一部分---腳本類"></a>
#### 3。應用於腳本的某一部分 - 腳本類

**參數與執行流程：**

- previous 儲存初始設定； NewMoveXY 僅限於 3000 毫秒。
- 最後一條指令在正常運動返回後恢復設定。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var previous = UO.moveExitOnDisconnect();
        UO.moveExitOnDisconnect(1);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveExitOnDisconnect(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveexitondisconnect-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-moveexitondisconnect-uomoveexitondisconnect--uomoveexitondisconnect"></a>
#### `UO.moveExitOnDisconnect()` — `UO.moveExitOnDisconnect()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-0#helper-019826e0e763b75a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "moveexitondisconnect": if (arguments.Length > 0) state.MoveExitOnDisconnect = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveExitOnDisconnect);
```

<a name="uo-moveexitondisconnect-uomoveexitondisconnectvalue--uomoveexitondisconnectany"></a>
#### `UO.moveExitOnDisconnect(value)` — `UO.moveExitOnDisconnect(Any)`

**參數:** `value` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-0#helper-019826e0e763b75a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "moveexitondisconnect": if (arguments.Length > 0) state.MoveExitOnDisconnect = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveExitOnDisconnect);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moveheuristicmult"></a>
## UO.moveHeuristicMult

[Українська](UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Русский](RU-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [English](EN-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Français](FR-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Italiano](IT-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Español](ES-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [日本語](JA-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [한국어](KO-UO-Topic-movement-Part-2#uo-moveheuristicmult)

<a name="uo-moveheuristicmult-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.moveHeuristicMult();
dynamic UO.moveHeuristicMult(object? value);
```

探路者啟發式乘數以百分比表示。

<a name="uo-moveheuristicmult-參數"></a>
### 參數

- `value` — 可選的新值。整數 >=0 被保留；在搜尋至少1之前。 100值對應於通常的估計； >100可能更喜歡更快的搜索，而沒有最低成本保證。當Optimized=false時，使用1。

<a name="uo-moveheuristicmult-傳回值"></a>
### 傳回值

int 是目前儲存的值。不帶參數僅讀取；帶參數傳回應用上述規則後的值。這是一種設置，而不是運動的結果。

<a name="uo-moveheuristicmult-行為"></a>
### 行為

- 此設定儲存在運行時狀態中，並在啟動時由相應命令使用；變更不會自動覆蓋已建置的路徑。
- 傳回原始值顯示為正常完成。崩潰後，不會執行以下恢復行。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

<a name="uo-moveheuristicmult-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-moveheuristicmult-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.moveHeuristicMult();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveheuristicmult-1讀取設定-直接腳本"></a>
#### 1。讀取設定-直接腳本

**參數與執行流程：**

- 沒有爭論，狀態就不會改變。
- value 是該設定的數值。

```csharp
var value = UO.moveHeuristicMult();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveheuristicmult-2設定顯式值---腳本函數"></a>
#### 2。設定顯式值 - 腳本函數

**參數與執行流程：**

- 值=100。整數 >=0 被保留；在搜尋至少1之前。 100值對應於通常的估計； >100可能更喜歡更快的搜索，而沒有最低成本保證。當 Optimized=false 時，使用1。
- 應用程式顯示的是節省的價值，而不是目標的成功實現。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveHeuristicMult(100);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveheuristicmult-3應用於腳本的某一部分---腳本類"></a>
#### 3。應用於腳本的某一部分 - 腳本類

**參數與執行流程：**

- previous 儲存初始設定； NewMoveXY 僅限於 3000 毫秒。
- 最後一條指令在正常運動返回後恢復設定。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var previous = UO.moveHeuristicMult();
        UO.moveHeuristicMult(100);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveHeuristicMult(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveheuristicmult-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-moveheuristicmult-uomoveheuristicmult--uomoveheuristicmult"></a>
#### `UO.moveHeuristicMult()` — `UO.moveHeuristicMult()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-9#helper-9c7bfc3f94bf2071).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "moveheuristicmult": if (arguments.Length > 0) state.MoveHeuristicMultiplier = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveHeuristicMultiplier);
```

<a name="uo-moveheuristicmult-uomoveheuristicmultvalue--uomoveheuristicmultany"></a>
#### `UO.moveHeuristicMult(value)` — `UO.moveHeuristicMult(Any)`

**參數:** `value` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-9#helper-9c7bfc3f94bf2071).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "moveheuristicmult": if (arguments.Length > 0) state.MoveHeuristicMultiplier = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveHeuristicMultiplier);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moveopendoor"></a>
## UO.moveOpenDoor

[Українська](UO-Topic-movement-Part-2#uo-moveopendoor) · [Русский](RU-UO-Topic-movement-Part-2#uo-moveopendoor) · [English](EN-UO-Topic-movement-Part-2#uo-moveopendoor) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-moveopendoor) · [Français](FR-UO-Topic-movement-Part-2#uo-moveopendoor) · [Italiano](IT-UO-Topic-movement-Part-2#uo-moveopendoor) · [Español](ES-UO-Topic-movement-Part-2#uo-moveopendoor) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-moveopendoor) · [日本語](JA-UO-Topic-movement-Part-2#uo-moveopendoor) · [한국어](KO-UO-Topic-movement-Part-2#uo-moveopendoor)

<a name="uo-moveopendoor-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.moveOpenDoor();
dynamic UO.moveOpenDoor(object? value);
```

嘗試打開行進方向的門。

<a name="uo-moveopendoor-參數"></a>
### 參數

- `value` — 可選的新值。 0 關閉，非零變成1。 NewMoveXY/MoveXYZ 中的明確 openDoors 在呼叫期間取代此標誌。

<a name="uo-moveopendoor-傳回值"></a>
### 傳回值

int 是目前儲存的值。不帶參數僅讀取；帶參數傳回應用上述規則後的值。這是一種設置，而不是運動的結果。

<a name="uo-moveopendoor-行為"></a>
### 行為

- 此設定儲存在運行時狀態中，並在啟動時由相應命令使用；變更不會自動覆蓋已建置的路徑。
- 傳回原始值顯示為正常完成。崩潰後，不會執行以下恢復行。
- 預設為0。在1，門禁單元在 A* 期間被認為可以通過；在該步驟之前嘗試打開特定的相鄰門。如果沒有已知的門對象，則使用OpenDoor查詢。
- 該標誌本身不會關閉門。關閉由角色打開的門是一個單獨的客戶端設定；鎖上的門或伺服器禁令可能會擾亂路線。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

<a name="uo-moveopendoor-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-moveopendoor-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.moveOpenDoor();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveopendoor-1讀取設定-直接腳本"></a>
#### 1。讀取設定-直接腳本

**參數與執行流程：**

- 沒有爭論，狀態就不會改變。
- value 是該設定的數值。

```csharp
var value = UO.moveOpenDoor();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveopendoor-2設定顯式值---腳本函數"></a>
#### 2。設定顯式值 - 腳本函數

**參數與執行流程：**

- 值=1。 0 關閉，非零變成1。 NewMoveXY/MoveXYZ 中的明確 openDoors 在呼叫期間取代此標誌。
- 應用程式顯示的是節省的價值，而不是目標的成功實現。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveOpenDoor(1);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveopendoor-3應用於腳本的某一部分---腳本類"></a>
#### 3。應用於腳本的某一部分 - 腳本類

**參數與執行流程：**

- previous 儲存初始設定； NewMoveXY 僅限於 3000 毫秒。
- 最後一條指令在正常運動返回後恢復設定。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var previous = UO.moveOpenDoor();
        UO.moveOpenDoor(1);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveOpenDoor(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveopendoor-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-moveopendoor-uomoveopendoor--uomoveopendoor"></a>
#### `UO.moveOpenDoor()` — `UO.moveOpenDoor()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-0#helper-02921e12b30a84e0).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "moveopendoor": if (arguments.Length > 0) state.MoveOpenDoor = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveOpenDoor);
```

<a name="uo-moveopendoor-uomoveopendoorvalue--uomoveopendoorany"></a>
#### `UO.moveOpenDoor(value)` — `UO.moveOpenDoor(Any)`

**參數:** `value` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-0#helper-02921e12b30a84e0).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "moveopendoor": if (arguments.Length > 0) state.MoveOpenDoor = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveOpenDoor);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-movethroughcorner"></a>
## UO.moveThroughCorner

[Українська](UO-Topic-movement-Part-2#uo-movethroughcorner) · [Русский](RU-UO-Topic-movement-Part-2#uo-movethroughcorner) · [English](EN-UO-Topic-movement-Part-2#uo-movethroughcorner) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-movethroughcorner) · [Français](FR-UO-Topic-movement-Part-2#uo-movethroughcorner) · [Italiano](IT-UO-Topic-movement-Part-2#uo-movethroughcorner) · [Español](ES-UO-Topic-movement-Part-2#uo-movethroughcorner) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-movethroughcorner) · [日本語](JA-UO-Topic-movement-Part-2#uo-movethroughcorner) · [한국어](KO-UO-Topic-movement-Part-2#uo-movethroughcorner)

<a name="uo-movethroughcorner-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.moveThroughCorner();
dynamic UO.moveThroughCorner(object? value);
```

一側單元被阻擋時單元間對角線的解析度。

<a name="uo-movethroughcorner-參數"></a>
### 參數

- `value` — 可選的新值。 0禁止，非零變為1。如果兩邊的方塊都被阻擋，則塗抹moveBetweenTwoCorners。

<a name="uo-movethroughcorner-傳回值"></a>
### 傳回值

int 是目前儲存的值。不帶參數僅讀取；帶參數傳回應用上述規則後的值。這是一種設置，而不是運動的結果。

<a name="uo-movethroughcorner-行為"></a>
### 行為

- 此設定儲存在運行時狀態中，並在啟動時由相應命令使用；變更不會自動覆蓋已建置的路徑。
- 傳回原始值顯示為正常完成。崩潰後，不會執行以下恢復行。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

<a name="uo-movethroughcorner-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-movethroughcorner-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.moveThroughCorner();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movethroughcorner-1讀取設定-直接腳本"></a>
#### 1。讀取設定-直接腳本

**參數與執行流程：**

- 沒有爭論，狀態就不會改變。
- value 是該設定的數值。

```csharp
var value = UO.moveThroughCorner();
UO.Print(Convert.ToString(value));
```

<a name="uo-movethroughcorner-2設定顯式值---腳本函數"></a>
#### 2。設定顯式值 - 腳本函數

**參數與執行流程：**

- 值=0。 0禁止，非零變為1。如果兩邊的方塊都被阻擋，則塗抹moveBetweenTwoCorners。
- 應用程式顯示的是節省的價值，而不是目標的成功實現。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveThroughCorner(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-movethroughcorner-3應用於腳本的某一部分---腳本類"></a>
#### 3。應用於腳本的某一部分 - 腳本類

**參數與執行流程：**

- previous 儲存初始設定； NewMoveXY 僅限於 3000 毫秒。
- 最後一條指令在正常運動返回後恢復設定。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var previous = UO.moveThroughCorner();
        UO.moveThroughCorner(0);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveThroughCorner(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-movethroughcorner-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-movethroughcorner-uomovethroughcorner--uomovethroughcorner"></a>
#### `UO.moveThroughCorner()` — `UO.moveThroughCorner()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-1#helper-178059224763d02d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "movethroughcorner": if (arguments.Length > 0) state.MoveThroughCorner = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveThroughCorner);
```

<a name="uo-movethroughcorner-uomovethroughcornervalue--uomovethroughcornerany"></a>
#### `UO.moveThroughCorner(value)` — `UO.moveThroughCorner(Any)`

**參數:** `value` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-1#helper-178059224763d02d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "movethroughcorner": if (arguments.Length > 0) state.MoveThroughCorner = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveThroughCorner);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-movethroughnpc"></a>
## UO.moveThroughNPC

[Українська](UO-Topic-movement-Part-2#uo-movethroughnpc) · [Русский](RU-UO-Topic-movement-Part-2#uo-movethroughnpc) · [English](EN-UO-Topic-movement-Part-2#uo-movethroughnpc) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-movethroughnpc) · [Français](FR-UO-Topic-movement-Part-2#uo-movethroughnpc) · [Italiano](IT-UO-Topic-movement-Part-2#uo-movethroughnpc) · [Español](ES-UO-Topic-movement-Part-2#uo-movethroughnpc) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-movethroughnpc) · [日本語](JA-UO-Topic-movement-Part-2#uo-movethroughnpc) · [한국어](KO-UO-Topic-movement-Part-2#uo-movethroughnpc)

<a name="uo-movethroughnpc-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.moveThroughNPC();
dynamic UO.moveThroughNPC(object? value);
```

允許嘗試穿過字元。

<a name="uo-movethroughnpc-參數"></a>
### 參數

- `value` — 可選的新值。整數>=0，負數變成0；積極允許嘗試。顯式的avoidMobiles指定單一呼叫的反向約束。

<a name="uo-movethroughnpc-傳回值"></a>
### 傳回值

int 是目前儲存的值。不帶參數僅讀取；帶參數傳回應用上述規則後的值。這是一種設置，而不是運動的結果。

<a name="uo-movethroughnpc-行為"></a>
### 行為

- 此設定儲存在運行時狀態中，並在啟動時由相應命令使用；變更不會自動覆蓋已建置的路徑。
- 傳回原始值顯示為正常完成。崩潰後，不會執行以下恢復行。
- 預設為1000。值0將載入的角色儲存為障礙物；值 >0 允許嘗試通過它們。這不是耐力閾值：值1和1000包含相同的狀態。伺服器的存取禁令仍然有效。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

<a name="uo-movethroughnpc-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-movethroughnpc-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.moveThroughNPC();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movethroughnpc-1讀取設定-直接腳本"></a>
#### 1。讀取設定-直接腳本

**參數與執行流程：**

- 沒有爭論，狀態就不會改變。
- value 是該設定的數值。

```csharp
var value = UO.moveThroughNPC();
UO.Print(Convert.ToString(value));
```

<a name="uo-movethroughnpc-2設定顯式值---腳本函數"></a>
#### 2。設定顯式值 - 腳本函數

**參數與執行流程：**

- 值=0。整數>=0，負數變成0；積極允許嘗試。顯式 avoidMobiles 指定單一呼叫的反向約束。
- 應用程式顯示的是節省的價值，而不是目標的成功實現。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveThroughNPC(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-movethroughnpc-3應用於腳本的某一部分---腳本類"></a>
#### 3。應用於腳本的某一部分 - 腳本類

**參數與執行流程：**

- previous 儲存初始設定； NewMoveXY 僅限於 3000 毫秒。
- 最後一條指令在正常運動返回後恢復設定。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var previous = UO.moveThroughNPC();
        UO.moveThroughNPC(0);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveThroughNPC(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-movethroughnpc-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-movethroughnpc-uomovethroughnpc--uomovethroughnpc"></a>
#### `UO.moveThroughNPC()` — `UO.moveThroughNPC()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-F#helper-f9b0c8595e148d08).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "movethroughnpc": if (arguments.Length > 0) state.MoveThroughNpc = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveThroughNpc);
```

<a name="uo-movethroughnpc-uomovethroughnpcvalue--uomovethroughnpcany"></a>
#### `UO.moveThroughNPC(value)` — `UO.moveThroughNPC(Any)`

**參數:** `value` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-F#helper-f9b0c8595e148d08).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "movethroughnpc": if (arguments.Length > 0) state.MoveThroughNpc = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveThroughNpc);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moveturncost"></a>
## UO.moveTurnCost

[Українська](UO-Topic-movement-Part-2#uo-moveturncost) · [Русский](RU-UO-Topic-movement-Part-2#uo-moveturncost) · [English](EN-UO-Topic-movement-Part-2#uo-moveturncost) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-moveturncost) · [Français](FR-UO-Topic-movement-Part-2#uo-moveturncost) · [Italiano](IT-UO-Topic-movement-Part-2#uo-moveturncost) · [Español](ES-UO-Topic-movement-Part-2#uo-moveturncost) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-moveturncost) · [日本語](JA-UO-Topic-movement-Part-2#uo-moveturncost) · [한국어](KO-UO-Topic-movement-Part-2#uo-moveturncost)

<a name="uo-moveturncost-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.moveTurnCost();
dynamic UO.moveTurnCost(object? value);
```

尋找路徑時改變方向的額外成本。

<a name="uo-moveturncost-參數"></a>
### 參數

- `value` — 可選的新值。整數>=0，負數變成0。這是路線的權重，而不是毫秒：直步花費 10，對角線花費 14，這是每轉的附加價值。

<a name="uo-moveturncost-傳回值"></a>
### 傳回值

int 是目前儲存的值。不帶參數僅讀取；帶參數傳回應用上述規則後的值。這是一種設置，而不是運動的結果。

<a name="uo-moveturncost-行為"></a>
### 行為

- 此設定儲存在運行時狀態中，並在啟動時由相應命令使用；變更不會自動覆蓋已建置的路徑。
- 傳回原始值顯示為正常完成。崩潰後，不會執行以下恢復行。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

<a name="uo-moveturncost-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-moveturncost-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.moveTurnCost();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveturncost-1讀取設定-直接腳本"></a>
#### 1。讀取設定-直接腳本

**參數與執行流程：**

- 沒有爭論，狀態就不會改變。
- value 是該設定的數值。

```csharp
var value = UO.moveTurnCost();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveturncost-2設定顯式值---腳本函數"></a>
#### 2。設定顯式值 - 腳本函數

**參數與執行流程：**

- 值=14。整數>=0，負數變成0。這是路線的權重，而不是毫秒：直步花費 10，對角線花費 14，這是每轉的附加價值。
- 應用程式顯示的是節省的價值，而不是目標的成功實現。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveTurnCost(14);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveturncost-3應用於腳本的某一部分---腳本類"></a>
#### 3。應用於腳本的某一部分 - 腳本類

**參數與執行流程：**

- previous 儲存初始設定； NewMoveXY 僅限於 3000 毫秒。
- 最後一條指令在正常運動返回後恢復設定。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var previous = UO.moveTurnCost();
        UO.moveTurnCost(14);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveTurnCost(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveturncost-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-moveturncost-uomoveturncost--uomoveturncost"></a>
#### `UO.moveTurnCost()` — `UO.moveTurnCost()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-0#helper-0e870fcf2f8238aa).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "moveturncost": if (arguments.Length > 0) state.MoveTurnCost = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveTurnCost);
```

<a name="uo-moveturncost-uomoveturncostvalue--uomoveturncostany"></a>
#### `UO.moveTurnCost(value)` — `UO.moveTurnCost(Any)`

**參數:** `value` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-0#helper-0e870fcf2f8238aa).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "moveturncost": if (arguments.Length > 0) state.MoveTurnCost = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveTurnCost);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
