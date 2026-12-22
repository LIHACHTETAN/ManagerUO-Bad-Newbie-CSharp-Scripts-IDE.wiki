# UO.MoveXYZ

[內部函式與原始程式碼](ZH-TW-Runtime-Movement-Internals#script-move)

[Українська](UO-Topic-movement#uo-movexyz) · [Русский](RU-UO-Topic-movement#uo-movexyz) · [English](EN-UO-Topic-movement#uo-movexyz) · [Deutsch](DE-UO-Topic-movement#uo-movexyz) · [Français](FR-UO-Topic-movement#uo-movexyz) · [Italiano](IT-UO-Topic-movement#uo-movexyz) · [Español](ES-UO-Topic-movement#uo-movexyz) · [繁體中文](ZH-TW-UO-Topic-movement#uo-movexyz) · [日本語](JA-UO-Topic-movement#uo-movexyz) · [한국어](KO-UO-Topic-movement#uo-movexyz)

<a name="uo-movexyz-c-簽章"></a>
## C# 簽章

```csharp
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps, object? avoidMobiles);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps, object? avoidMobiles, object? openDoors);
```

將角色移動到世界上具有單獨水平和垂直容差的點。

<a name="uo-movexyz-參數"></a>
## 參數

- `x` — 必需的 int：目前地圖上目的地0..65535 的世界 X 座標。不是阿甘座標。
- `y` — 必需的 int：當前地圖上目的地0..65535 的世界 Y 座標。
- `z` - 強制 int：目標世界海拔 -128..127。這是表面高度，而不是樓層數。
- `accuracyXY` - 強制int。單元格中X和Y的公差：兩個偏差都必須在其範圍內。該值限制在0..20範圍內；0需要精確的X/Y。
- `accuracyZ` - 強制int。高度公差：abs（實際Z - 要求Z），僅限於0..255。零需要精確的高度； 255實際上解除了Z的限制。
- `running` — 強制布爾標誌。 true/1 — 運行請求，false/0 — 步驟。伺服器運動延遲仍然存在；這不是速度倍增器。
- `timeout` — 可選的等待限制（以毫秒為單位）；缺少參數 0 和負值表示不存在此附加限制。路線被接受執行後開始倒數計時；這並不是對整個呼叫的持續時間以及路線準備的硬性限制。
- `maxSteps` — 觀察到的位置變化的可選限制，而不是網路封包。 0/負/缺席 - 無此限制。輪詢之間可能有幾個步驟，因此這不是準確的細胞計數器。
- `avoidMobiles` — 可選標誌：true 禁止通過正在考慮的字元； false 允許嘗試。如果沒有參數，則使用 moveThroughNPC。伺服器可能仍會拒絕存取。
- `openDoors` — 用於沿途開門的選購標誌。如果沒有參數，則使用moveOpenDoor； true 不提供進入上鎖的門的通道。

<a name="uo-movexyz-傳回值"></a>
## 傳回值

int 1 - 在檢查結束時，角色處於給定容差 X/Y/Z 內，包括當他在挑戰之前已經在那裡時。 int 0 - 座標無效、發射失敗、未到達點或觸發停止條件。不是步數或serial；如果緊急取消，程序將中止而不是正常返回0。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="uo-movexyz-行為"></a>
## 行為

- 工作原理，步驟1：檢查座標、配置的連接和耐久性條件。如果角色已經在accuracyXY和accuracyZ之內，則立即返回1，而不需要新的路線。
- 步 2：在目前地圖上建立路線，考慮表面高度、障礙物和選定的通行條件。最佳化模式在此處的命令中啟用；無需將此類參數傳遞給 MoveXYZ。
- 步驟3：開始沿著路線行走或跑步，並等待目前程序的結果。呼叫後的行在完成後執行；客戶端介面繼續工作。
- 步驟4：如果步驟失敗或出現新的障礙物，客戶端可以從目前位置重新計算路線。嘗試是有限的。當發生超時或達到超出目標的可觀察運動限制時，運動將停止並出現 0。
- 步驟5：運動結束後，將客戶的實際X/Y/Z與目標進行比較。需要有abs(X-x)<=accuracyXY、abs(Y-y)<=accuracyXY和abs(Z-z)<=accuracyZ。例如，對於1279/540/20，公差為1和2X=1278..1280是適當的， Y=539..541，Z=18..22。
- 最小形式包含六個參數：UO.MoveXYZ(1279,540,20,1,2,true)。其他參數依超時順序加到右側，maxSteps、avoidMobiles、openDoors。要指定openDoors，先前的位置也必須通過；不支援逗號之間的空格。
- 路線屬於啟動它的程序：其緊急停止會取消剩餘的自動路徑。如果另一個跑步或用戶已經替換了該路線，則取消前所有者不會影響新路線。已發送的步驟不會被撤銷。
- SetBadLocation和SetBadObject用作路徑啟動時當前運行時間禁止的快照。它們在內部重新計算期間被保存。更改或清除清單會影響下一條路線，而不是覆蓋已經在進行中的路線。
- UO.LimitMove 控制目的地距離：預設 2000，0 無限制。沒有隱藏的 4096 步／節點或 10000 節點上限。工作分批執行並可停止。GetPathArray 會套用 moveThroughNPC 的體力門檻與 moveOpenDoor。
- 超時在請求被接受後計算，包括搜尋和重新計算的後續部分。最後的1/0檢查實際座標，而不僅僅是路徑的準備。
- 結果考慮了客戶的本地位置；後續伺服器修正仍然是可能的。從不同的例程運行競爭的運動命令會改變角色的整體路線。
- 設定moveCheckStamina、moveExitOnDisconnect、moveOpenDoor、moveThroughCorner、moveThroughNPC、moveHeuristicMult、moveTurnCost 和 moveBetweenTwoCorners 會影響性能。顯式的avoidMobiles/openDoors會覆寫本次呼叫的對應值。
- 結果0並不能顯示確切的原因。檢查座標、連結、體力和日誌；不要在沒有 UO.Wait 和嘗試次數限制的情況下無休止地重複該動作。
- 主橋記錄請求編號、玩家/探路者/地圖實例和地圖索引。新請求、上下文變更或最終拒絕都會給予 0；在讀取座標後重複檢查。超時和maxSteps僅停止已儲存的請求，而不是新的外部路由。臨時封鎖，雖然恢復仍然有效，但不會失去控球權：等待繼續。對於沒有IApiMovementOwnershipBridge的外部legacy-bridge，保留先前的相容機制。
- 前往指定座標點的路線仍有步伐、且尚未抵達目的地時，用戶端會計算可送出下一步的時間。如果持續 2 秒都可以送出下一步，卻沒有任何步伐進入傳送佇列，用戶端會從目前位置重新規劃前往同一目的地的路線。只有移動節奏允許送出下一步、且沒有暫停、重新同步、路徑搜尋、等待確認的移動請求或步伐動畫時，才會計時。 只有收到伺服器的實際回應，才會確認或拒絕已送出的步伐。 設定的 `timeout`、`maxSteps` 上限或手動停止，都可能讓指令提早結束。
- 僅當相應活動請求被拒絕時，通用探路者最多可儲存 8 2000 毫秒的暫時 X/Y/Z 方向禁止。輪換、未知順序、重新同步和舊/外來請求不會產生此類禁止。新的外部請求和地圖/玩家上下文的遺失會清除它們。載入的幾何搜尋嘗試繞過過渡；它不知道所有伺服器障礙。在不更改玩家 X/Y/Z 的情況下，允許最多 8 內部重新計算，並暫停至少 40 毫秒。沒有完整的路徑或預算已用完 - 路線結束。處理完提交的步驟後，協調任務完成； mobile-Follow 可能會因延遲而重試。

<a name="uo-movexyz-獨立的-c-腳本"></a>
## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-movexyz-簡單範例"></a>
### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, false);
UO.Print("MoveXYZ: " + Convert.ToString(result));
```

<a name="uo-movexyz-1相同高度的相鄰單元格---直接腳本"></a>
### 1。相同高度的相鄰單元格 - 直接腳本

**參數與執行流程：**

- x/y/z 是目標點。 accuracyXY=0和accuracyZ=0需要精確的位置。
- running = false - 步行。如果相邻表面具有不同的高度，则结果可能是0。

```csharp
var ok = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, false);
UO.Print(Convert.ToString(ok));
```

<a name="uo-movexyz-2接近所需高度的點並檢查結果---腳本函數"></a>
### 2。接近所需高度的點並檢查結果 - 腳本函數

**參數與執行流程：**

- 準備：角色必須在遊戲中，並且該點必須存在於當前地圖上。 1279/540/20 是訓練座標：將它們替換為您可用的點，包括表面的實際高度。
- 1。 destinationX=1279 是第一個參數，目標的 X 世界座標。
- 2。 destinationY=540是第二個參數，目標的世界座標Y。
- 3。 destinationZ=20 — 第三個參數，高度。隊伍必須找到通道或樓梯；值20本身不會轉移到樓層。
- 4。 accuracyXY=1 允許您在沿著每個水平座標的一個單元格內完成。對角相鄰的單元格也適用。
- 5。 accuracyZ=2 允許高度從 18 到 22（含）。在另一層進行 X/Y 配對不足以取得成功。
- 6。 running=true 請求運行。對於步行，將 true 替換為 false。
- 7。 timeout=8000 將路由開始後的等待時間限制為八秒。此後，當運動仍在進行時，命令會停止運動並返回 0。
- 8。 maxSteps=100 限制觀察到的位置變化的數量。這並不是經過的確切的方格數；而是經過的方格數。民意調查之間可能會發生多個步驟。
- 9。 avoidMobiles=true 禁止傳遞計算路線時考慮的字元。
- 10。 openDoors=true 允許嘗試沿途打開門。此標誌不會繞過上鎖的門或伺服器限制。
- 通話結束後，reached 收到int 1 或0。如果到達 == 1 執行成功分支； else 處理未能實現目標的情況，而無需無休止地重複命令。
- 最後一行列印目前的 X/Y/Z 以供檢查。如果過程中止，則不再執行任何行（包括此輸出）。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var destinationX = 1279;
    var destinationY = 540;
    var destinationZ = 20;
    var accuracyXY = 1;
    var accuracyZ = 2;
    dynamic running = true;
    var timeout = 8000;
    var maxSteps = 100;
    dynamic avoidMobiles = true;
    dynamic openDoors = true;
    var reached = UO.MoveXYZ(destinationX, destinationY, destinationZ, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors);
    if (Truth(reached == 1))
    {
        UO.Print("Destination reached");
    }
    else
    {
        UO.Print("Destination not reached; check the path and limits");
    }

    UO.Print("Position: " + Convert.ToString(UO.GetX()) + "," + Convert.ToString(UO.GetY()) + "," + Convert.ToString(UO.GetZ()));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-movexyz-3限制運行並禁止開門---場景類"></a>
### 3。限制運行並禁止開門 - 場景類

**參數與執行流程：**

- x/y/z=1445/1690/0; accuracyXY=1, accuracyZ=3; running=true.
- 觀察到的運動超時=5000、maxSteps=60、avoidMobiles=true 且openDoors=false。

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
        var ok = UO.MoveXYZ(1445, 1690, 0, 1, 3, true, 5000, 60, true, false);
        UO.Print("Result: " + Convert.ToString(ok));
        return null;
    }
}
```

<a name="uo-movexyz-4腳本內有註解的現成函數---直接腳本"></a>
### 4。腳本內有註解的現成函數 - 直接腳本

**參數與執行流程：**

- 帶#的行是C#註解：複製時儲存，不執行。此範例包含兩個必要部分：函數 GoToPoint 和可運行過程 Main。
- 所有六個參數 GoToPoint 不加修改地傳輸到 MoveXYZ。函數內部指定了四個附加參數： 8000 多發性硬化症， 100 觀察位置的變化、角色走動、門的打開。
- 為了目的 1279/540/20 有公差 1/2 合身 X=1278..1280, Y=539..541, Z=18..22。外部不同高度的點 18..22 不被視為已實現。
- 這是真實命令的包裝，而不是腳本中尋路的第二次實現。它不會呼叫額外的GetPathArray，也不會觸發無休止的重試。如果沒有實現，呼叫過程接收0並選擇進一步的操作。

<a name="uo-movexyz-標準行駛速度"></a>
## 標準行駛速度

最小步數間隔：步行-步行400毫秒，跑步200毫秒；騎乘-步行200毫秒，跑步100毫秒。

這些是標準客戶端限制，而不是為您的分片自動定義的設定。伺服器速度和飛行模式是分開計算的。腳本計時器可以減慢移動速度，但不會減少這些限制。

步骤、路线、Follow、鼠标/按键控制和地图使用角色的共享队列。伺服器替換路線、轉彎或調整位置不會取消步驟請求後剩餘的暫停。延遲之後，沒有快速突發來補償遺失的幀。等待確認、障礙和溝通不良可能會減慢行動速度。

```csharp
var reached = GoToPoint(1279, 540, 20, 1, 2, true);
if (Truth(Truth(reached) == true))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

dynamic GoToPoint(dynamic x, dynamic y, dynamic z, dynamic accuracyXY, dynamic accuracyZ, dynamic running)
{
    var timeout = 8000;
    var maxSteps = 100;
    dynamic avoidMobiles = true;
    dynamic openDoors = true;
    var reached = UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors);
    return reached;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-movexyz-命令實作"></a>
## 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running--uomovexyzanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any)`

**參數:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](ZH-TW-Runtime-Helpers-B#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](ZH-TW-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout--uomovexyzanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any)`

**參數:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](ZH-TW-Runtime-Helpers-B#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](ZH-TW-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps--uomovexyzanyanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any)`

**參數:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](ZH-TW-Runtime-Helpers-B#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](ZH-TW-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps-avoidmobiles--uomovexyzanyanyanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**參數:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any), `avoidMobiles` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](ZH-TW-Runtime-Helpers-B#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](ZH-TW-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps-avoidmobiles-opendoors--uomovexyzanyanyanyanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**參數:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any), `avoidMobiles` (Any), `openDoors` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](ZH-TW-Runtime-Helpers-B#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](ZH-TW-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moverstop"></a>
