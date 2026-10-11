[Українська](API-UO-ClickOnObject) · [Русский](RU-API-UO-ClickOnObject) · [English](EN-API-UO-ClickOnObject) · [Deutsch](DE-API-UO-ClickOnObject) · [Français](FR-API-UO-ClickOnObject) · [Italiano](IT-API-UO-ClickOnObject) · [Español](ES-API-UO-ClickOnObject) · [繁體中文](ZH-TW-API-UO-ClickOnObject) · [日本語](JA-API-UO-ClickOnObject) · [한국어](KO-API-UO-ClickOnObject)

# UO.ClickOnObject

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.ClickOnObject(object? arg0);
```

透過 GameActions.SingleClick 發送物件的點選。

## 參數

- `ObjID` — 物件的序號或支援的 self/backpack/lasttarget/saved 物件名稱；數字字串和 0x 字串由執行時間解析。

## 傳回值

void - 無回傳值。

## 行為

- Click透過ObjectChecked解析連結。 ClickOnObject 首先使用serial 的Arg 并调用Click(int)。這是對物品簽名/資訊的請求，而不是 DoubleClick 或物品的使用。伺服器響應是異步的。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。點擊人物-直接腳本

**參數與執行流程：**

- 點選一下就會傳送到self。

```csharp
UO.ClickOnObject("self");
```

### 2。點擊最後一個目標-腳本功能

**參數與執行流程：**

- 在發送之前，會檢查目標的本地存在性。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.ClickOnObject(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。他們會點擊背包-腳本類

**參數與執行流程：**

- 點擊背包不會像雙擊那樣打開它。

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
        var bag = UO.Backpack();
        if (Truth(bag != 0))
        {
            UO.ClickOnObject(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
