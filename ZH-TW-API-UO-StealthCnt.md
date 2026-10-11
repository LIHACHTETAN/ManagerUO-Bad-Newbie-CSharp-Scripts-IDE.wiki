[Українська](API-UO-StealthCnt) · [Русский](RU-API-UO-StealthCnt) · [English](EN-API-UO-StealthCnt) · [Deutsch](DE-API-UO-StealthCnt) · [Français](FR-API-UO-StealthCnt) · [Italiano](IT-API-UO-StealthCnt) · [Español](ES-API-UO-StealthCnt) · [繁體中文](ZH-TW-API-UO-StealthCnt) · [日本語](JA-API-UO-StealthCnt) · [한국어](KO-API-UO-StealthCnt)

# UO.StealthCnt

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.StealthCnt();
```

讀取角色的本機隱形偏移計數器。

## 參數

沒有參數。

## 傳回值

int 是 IsHidden 處呼叫之間的累積和 max(abs(deltaX),abs(deltaY))。這不是伺服器隱身步驟的保證數量或剩餘限制。

## 行為

- 沒有 Player 或 Player 未隱藏時，重設 count=0 並儲存目前 X/Y（或 -1）。隱身時，與先前儲存的X/Y進行比較，加入偏移量並更新座標。
- 計數器在讀取時發生變化。可以跳過通話之間的來回移動；在沒有 X/Y 的情況下更改 Z 不會增加計數器。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 讀取角色的本機隱形偏移計數器。

```csharp
UO.Print(UO.StealthCnt());
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 沒有 Player 或 Player 未隱藏時，重設 count=0 並儲存目前 X/Y（或 -1）。隱身時，與先前儲存的X/Y進行比較，加入偏移量並更新座標。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.StealthCnt();
    UO.Wait(500);
    UO.Print(UO.StealthCnt() - before);
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 計數器在讀取時發生變化。可以跳過通話之間的來回移動；在沒有 X/Y 的情況下更改 Z 不會增加計數器。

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
        if (Truth(UO.Hidden()))
        {
            UO.Print(UO.StealthCnt());
        }
        else
        {
            UO.Print(UO.StealthCnt());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
