[Українська](API-UO-GetGumpCount) · [Русский](RU-API-UO-GetGumpCount) · [English](EN-API-UO-GetGumpCount) · [Deutsch](DE-API-UO-GetGumpCount) · [Français](FR-API-UO-GetGumpCount) · [Italiano](IT-API-UO-GetGumpCount) · [Español](ES-API-UO-GetGumpCount) · [繁體中文](ZH-TW-API-UO-GetGumpCount) · [日本語](JA-API-UO-GetGumpCount) · [한국어](KO-API-UO-GetGumpCount)

# UO.GetGumpCount

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.GetGumpCount();
```

簡短版本GetGumpsCount：活動伺服器數量。

## 參數

沒有參數。

## 傳回值

int >= 0 — 視窗數，而非最後一個視窗的索引。 0 — 列表為空。

## 行為

- 與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。檢查伺服器視窗 - 直接腳本

**參數與執行流程：**

- 這是伺服器gumps的數量，而不是視窗索引；這裡不包括當地的背包和地圖。

```csharp
int count = UO.GetGumpCount();
UO.Print($"Active server gumps: {count}");
```

### 2。讀取開啟的視窗 ID - 腳本函數

**參數與執行流程：**

- 索引從零開始。此列表可能會在呼叫之間發生變化，因此在讀取之前會檢查當前數量。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int count = UO.GetGumpCount();
    for (int index = 0; index < count; index++)
    {
        if (index >= UO.GetGumpCount())
            break;
        UO.Print($"Gump {index}: ID={UO.GetGumpID(index)}, serial={UO.GetGumpSerial(index)}");
    }

    return null;
}
```

### 3。等待定時視窗-腳本類

**參數與執行流程：**

- 等待受到超時限制。僅僅存在一個視窗並不能證明這是必要的條件；要選擇，請勾選ID。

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
        bool appeared = await WaitForGump(3000);
        UO.Print(appeared ? "A server gump appeared" : "No server gump within the timeout");
        return null;
    }

    async Task<bool> WaitForGump(int timeoutMs)
    {
        var timer = System.Diagnostics.Stopwatch.StartNew();
        while (timer.ElapsedMilliseconds < timeoutMs)
        {
            if (UO.GetGumpCount() > 0)
                return true;
            await WaitAsync(50);
        }

        return false;
    }
}
```
