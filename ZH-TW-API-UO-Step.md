[Українська](API-UO-Step) · [Русский](RU-API-UO-Step) · [English](EN-API-UO-Step) · [Deutsch](DE-API-UO-Step) · [Français](FR-API-UO-Step) · [Italiano](IT-API-UO-Step) · [Español](ES-API-UO-Step) · [繁體中文](ZH-TW-API-UO-Step) · [日本語](JA-API-UO-Step) · [한국어](KO-API-UO-Step)

# UO.Step

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.Step(object? arg0, object? arg1);
```

請求單步/旋轉，如果發送了一步，則等待伺服器確認。

## 參數

- `Direction` - 方向 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW。此實作適用於按位 &7;使用 0..7 為了清楚起見。
- `Running` - true/1 - 運行請求，false/0 - 步驟。伺服器運動延遲仍然存在；這不是速度倍增器。

## 傳回值

int: 7 — 此步驟已確認或僅執行轉彎； 5 — 伺服器拒絕了該步驟； 4 — 確認逾時（直到 10000 多發性硬化症）; 3 — 該步驟被客戶端阻止； 2 — 隊列已滿； 0 - 一般故障、關機或缺乏耐力。這不是 true/false：例如非零代碼 5 意味著拒絕。

## 行為

- 一支隊伍可以先輪換角色；這並不一定意味著要移動到下一個方塊。
- 考慮moveCheckStamina、moveExitOnDisconnect 和moveOpenDoor。伺服器封禁和本地封禁是不同的。
- 不要在沒有分析結果的情況下循環重複該命令，並且UO.Wait：運動隊列和伺服器速度受到限制。
- 遊戲串流上的QueueStep檢查玩家、連接、方向、隊列、節奏和本地流量。在Player.Walk之前，每次呼叫分別記錄其序列和Walker的Confirm/Deny代；然後傳回 Result 以及此快照。 Step和pending StepControlled只檢查這個存儲的對，而不檢查下一個請求的公共字段；替補球員/沃克以普遍拒絕結束了等待。確認另一個常規命令不會確認此步驟。沒有移動的旋轉仍然是一個單獨的情況。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。向東邁進 - 直接腳本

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

### 2。區分旋轉和平移 - 腳本函數

**參數與執行流程：**

- Direction=0 — N. 在呼叫之前和之後讀取座標。
- 旋轉或故障時可能位置不變，因此單獨需要結果。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

### 3。運行時處理伺服器故障 - 腳本類

**參數與執行流程：**

- Direction=4 — S, Running=true.
- 代碼5—伺服器故障。 UO.Wait=250 ms 指定腳本暫停，不保證下次嘗試會成功。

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
