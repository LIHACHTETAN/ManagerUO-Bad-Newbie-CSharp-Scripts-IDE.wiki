[Українська](API-UO-TicksDead) · [Русский](RU-API-UO-TicksDead) · [English](EN-API-UO-TicksDead) · [Deutsch](DE-API-UO-TicksDead) · [Français](FR-API-UO-TicksDead) · [Italiano](IT-API-UO-TicksDead) · [Español](ES-API-UO-TicksDead) · [繁體中文](ZH-TW-API-UO-TicksDead) · [日本語](JA-API-UO-TicksDead) · [한국어](KO-API-UO-TicksDead)

# UO.TicksDead

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.TicksDead();
```

第一次讀取或標記注意到的死亡。

## 參數

沒有參數。

## 傳回值

int — UO.Timer 從運行時開始算起的十分之一秒，最初為 0。不是死亡人數，也不是死亡持續時間。

## 行為

- 每次呼叫時，如果bridge.Dead()!=0且ticksDead==0，則儲存Timer()。否則返回前一個ticksDead。復活後，該欄位不會透過此方法重置。
- 這是第一個呼叫標記 TicksDead 观察到的死亡时间，而不是服务器事件的确切时间。在前十分之一秒內的值 0 可以重新安裝。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 第一次讀取或標記注意到的死亡。

```csharp
UO.Print(UO.TicksDead());
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 每次呼叫時，如果bridge.Dead()!=0且ticksDead==0，則儲存Timer()。否則返回前一個ticksDead。復活後，該欄位不會透過此方法重置。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsDead()))
    {
        var stamp = UO.TicksDead();
        UO.Print(UO.Timer() - stamp);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 這是第一個呼叫標記 TicksDead 观察到的死亡时间，而不是服务器事件的确切时间。在前十分之一秒內的值 0 可以重新安裝。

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
        var before = UO.TicksDead();
        UO.Wait(500);
        UO.Print(before = UO.TicksDead());
        return null;
    }
}
```
