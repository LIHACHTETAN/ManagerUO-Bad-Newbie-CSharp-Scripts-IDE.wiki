[Українська](API-UO-IsGump) · [Русский](RU-API-UO-IsGump) · [English](EN-API-UO-IsGump) · [Deutsch](DE-API-UO-IsGump) · [Français](FR-API-UO-IsGump) · [Italiano](IT-API-UO-IsGump) · [Español](ES-API-UO-IsGump) · [繁體中文](ZH-TW-API-UO-IsGump) · [日本語](JA-API-UO-IsGump) · [한국어](KO-API-UO-IsGump)

# UO.IsGump

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.IsGump();
```

檢查是否至少有一台活動伺服器 Gump。

## 參數

沒有參數。

## 傳回值

int — 1，若列表不為空； 0 若為空。這是可用性的標誌，而不是視窗的數量。

## 行為

- 與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。條件讀取 - 直接腳本

**參數與執行流程：**

- 沒有爭論。 GetGumpInfo(0) ​​讀取第一個元素，如果視窗已關閉，則可能會傳回空數組。

```csharp
if (Truth(UO.IsGump()))
{
    var info = UO.GetGumpInfo(0);
    UO.Print(ArrayLength(info));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。區分數量和存在－腳本函數

**參數與執行流程：**

- 存在三個穩定視窗=1，計數=3。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var present = UO.IsGump();
    var count = UO.GetGumpsCount();
    UO.Print(Convert.ToString(present) + "/" + Convert.ToString(count));
    return null;
}
```

### 3。有界等待 - 腳本類

**參數與執行流程：**

- 等待時間不超過大約3000毫秒，每50毫秒檢查一次。最後呈現的是等待之後的狀態。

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
        var started = Now();
        while (Truth(UO.IsGump() == 0) && Truth(Now() - started < 3000))
        {
            await Delay(50);
        }

        var present = UO.IsGump();
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```
