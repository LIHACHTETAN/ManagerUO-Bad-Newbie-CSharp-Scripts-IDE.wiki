[Українська](API-UO-StepQ) · [Русский](RU-API-UO-StepQ) · [English](EN-API-UO-StepQ) · [Deutsch](DE-API-UO-StepQ) · [Français](FR-API-UO-StepQ) · [Italiano](IT-API-UO-StepQ) · [Español](ES-API-UO-StepQ) · [繁體中文](ZH-TW-API-UO-StepQ) · [日本語](JA-API-UO-StepQ) · [한국어](KO-API-UO-StepQ)

# UO.StepQ

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.StepQ(object? arg0, object? arg1);
int UO.StepQ(object? arg0, object? arg1, object? arg2);
int UO.StepQ(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.StepQ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

請求通過隊列一步；附加表格可以等待隊列空閒並確認。

## 參數

- `direction` - 方向 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW。此實作適用於按位 &7;使用 0..7 為了清楚起見。
- `run` - true/1 - 運行請求，false/0 - 步驟。伺服器運動延遲仍然存在；這不是速度倍增器。
- `timeout` — 可選的佇列等待時間（以毫秒為單位）。 0/負數不等待釋放；waitForAck=true 且超時 =0 預計在 10000 毫秒前確認。如果值為正數，則等待確認會收到相同持續時間的單獨時間段。
- `queue` — 可選標誌，預設true。請求步驟時，false傳輸forcePacket；不會覆寫伺服器限製或清除累積的佇列。
- `waitForAck` - false/缺席 - 立即回傳語句的結果。 true — 對於發送的步驟，等待確認/拒絕。

## 傳回值

int 沒有 waitForAck: 0..255 — 發送請求的序列，包括有效的 0; 256 - 僅轉彎； -2 ——對顧客造成的障礙； -1 - 一般故障/佇列已滿/關閉/耐力。和 waitForAck=true: 7 - 確認， 5 - 伺服器故障， 4 - 暫停; -1/-2/256 保留之前的意思。數位 7 以一種無需等待的形式 - 順序，而不是確認。檢查具體的數字代碼；如果（結果）為 int V C# 不可接受的。

## 行為

- 一支隊伍可以先輪換角色；這並不一定意味著要移動到下一個方塊。
- 考慮moveCheckStamina、moveExitOnDisconnect 和moveOpenDoor。伺服器封禁和本地封禁是不同的。
- 不要在沒有分析結果的情況下循環重複該命令，並且UO.Wait：運動隊列和伺服器速度受到限制。
- 如果不等待，則命令不會確認位置變更。 LastStepQUsedDoor 表示嘗試開門，而不是該步驟的結果。
- 遊戲串流上的QueueStep檢查玩家、連接、方向、隊列、節奏和本地流量。在Player.Walk之前，每次呼叫分別記錄其序列和Walker的Confirm/Deny代；然後傳回 Result 以及此快照。 Step和pending StepControlled只檢查這個存儲的對，而不檢查下一個請求的公共字段；替補球員/沃克以普遍拒絕結束了等待。確認另一個常規命令不會確認此步驟。沒有移動的旋轉仍然是一個單獨的情況。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。無需等待即可取得序列 - 直接腳本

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

### 2。等待確認-腳本功能

**參數與執行流程：**

- direction=4 — S, run=true, timeout=1500 多發性硬化症。隊列=true, waitForAck=true.
- 等待座位然後確認可能需要最多兩個 1500 毫秒的時間間隔。 256需要單獨考慮旋轉。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

### 3。單獨處理本地wall-script類

**參數與執行流程：**

- 方向 =6 — W，跑=false；timeout=0不排隊等待；隊列=false請求forcePacket，waitForAck=false。
- ForcePacket不賦予穿牆的權利。對於-2，計算不同的路由，而不是再次發送到相同的小區。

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
