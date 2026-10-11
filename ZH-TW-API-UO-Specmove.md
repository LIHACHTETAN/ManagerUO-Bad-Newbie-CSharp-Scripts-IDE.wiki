[Українська](API-UO-Specmove) · [Русский](RU-API-UO-Specmove) · [English](EN-API-UO-Specmove) · [Deutsch](DE-API-UO-Specmove) · [Français](FR-API-UO-Specmove) · [Italiano](IT-API-UO-Specmove) · [Español](ES-API-UO-Specmove) · [繁體中文](ZH-TW-API-UO-Specmove) · [日本語](JA-API-UO-Specmove) · [한국어](KO-API-UO-Specmove)

# UO.Specmove

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.Specmove(object? arg0);
void UO.Specmove(object? arg0, object? arg1);
```

直接向網橋發送一步請求。

## 參數

- `direction` — int；方向 & 7 daët 0..7 N，NE，E，SE，S，SW，W，NW。
- `running` - 可選數字標誌int：0/無 - 步行，非零 - 跑步。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ExecuteLegacyManualAlias 呼叫橋接器。Step(direction & 7, running != 0) 並丟棄所有結果代碼 0/2/3/4/5/7;返回外面 void。這是一步/轉彎，而不是路線。裡面等候 Step 到 10000 ms 已儲存，但腳本未收到確認、失敗或逾時程式碼。
- 此分支不滿足 UO.Step 的運行時條件 MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor。 Bridge/Player.Walk 本身和伺服器仍然檢查移動。
- 遊戲串流上的QueueStep檢查玩家、連接、方向、隊列、節奏和本地流量。在Player.Walk之前，每次呼叫分別記錄其序列和Walker的Confirm/Deny代；然後傳回 Result 以及此快照。 Step和pending StepControlled只檢查這個存儲的對，而不檢查下一個請求的公共字段；替補球員/沃克以普遍拒絕結束了等待。確認另一個常規命令不會確認此步驟。沒有移動的旋轉仍然是一個單獨的情況。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 直接向網橋發送一步請求。

```csharp
UO.Specmove(0);
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteLegacyManualAlias 呼叫bridge.Step(direction&7,running!=0)，然後丟棄回傳的1/0。這是一個步驟，而不是通往座標的路徑。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Specmove(2, 1);
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 此分支不滿足 UO.Step 的運行時條件 MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor。 Bridge/Player.Walk 本身和伺服器仍然檢查移動。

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
        var before = UO.GetX();
        UO.Specmove(2, 0);
        UO.Wait(500);
        UO.Print(UO.GetX() - before);
        return null;
    }
}
```
