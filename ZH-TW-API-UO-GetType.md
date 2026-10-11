[Українська](API-UO-GetType) · [Русский](RU-API-UO-GetType) · [English](EN-API-UO-GetType) · [Deutsch](DE-API-UO-GetType) · [Français](FR-API-UO-GetType) · [Italiano](IT-API-UO-GetType) · [Español](ES-API-UO-GetType) · [繁體中文](ZH-TW-API-UO-GetType) · [日本語](JA-API-UO-GetType) · [한국어](KO-API-UO-GetType)

# UO.GetType

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetType(object? arg0);
```

讀取項目的數字 graphic 或字元的 body。

## 參數

## 傳回值

物品的int - graphic/type 或角色的body，例如0x0EED (3821) 代表金幣。如果未找到對象，則傳回值0。 GetType 不回傳 serial 或文字「0x...」；字串形式由GetGraphic給出。

## 行為

- 此命令讀取客戶端的本機資料。它不發送目標，也不更改伺服器上的物件。
- 數字0可能是有效的數據值。透過 Exists(serial) 檢查物件是否不存在，而不僅僅是透過其屬性的值。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。比較數字 type 與常數 - 直接腳本

**參數與執行流程：**

- ObjID="lastobject" - 特定物件的別名。
- 0x0EED是graphic的個數；比較不會尋找具有此類 serial 的物件。

```csharp
var graphic = UO.GetType("lastobject");
if (Truth(graphic == 0x0EED))
{
    UO.Print("Gold graphic");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。取得type自己的背包-腳本函數

**參數與執行流程：**

- ObjID="backpack" - 目前背包。
- Convert.ToString 格式化傳回的數字以進行輸出。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var graphic = UO.GetType("backpack");
    UO.Print("Backpack type: " + Convert.ToString(graphic));
    return null;
}
```

### 3。在讀取type之前檢查物件是否存在 - 腳本類

**參數與執行流程：**

- 在 Exists 之前檢查空字串 FindType。
- Exists 返回布林值1/0；GetType 返回數字graphic。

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            if (Truth(UO.Exists(item)))
            {
                UO.Print("Type: " + Convert.ToString(UO.GetType(item)));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
