[Українська](API-UO-GetCharsListForShard) · [Русский](RU-API-UO-GetCharsListForShard) · [English](EN-API-UO-GetCharsListForShard) · [Deutsch](DE-API-UO-GetCharsListForShard) · [Français](FR-API-UO-GetCharsListForShard) · [Italiano](IT-API-UO-GetCharsListForShard) · [Español](ES-API-UO-GetCharsListForShard) · [繁體中文](ZH-TW-API-UO-GetCharsListForShard) · [日本語](JA-API-UO-GetCharsListForShard) · [한국어](KO-API-UO-GetCharsListForShard)

# UO.GetCharsListForShard

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetCharsListForShard();
```

傳回客戶端已知的目前分片的角色名稱。

## 參數

沒有參數。

## 傳回值

字串數組。沒有已知的名稱，目前字元是空數組。

## 行為

- 管理器會話讀取SessionControl.Characters。在獨立模式下，LastCharacterManager首先用於帳戶/伺服器；如果清單為空，則讀取LoginScene。沒有空名稱的字元；那麼目前的 Player.Name 被用作唯一的元素。
- 這些都是當地有名的名字；該命令不會向伺服器請求完整列表，也不保證快取的新鮮度。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。列印姓名 - 直接腳本

**參數與執行流程：**

- 此循環對已知名稱的實際數組進行操作。

```csharp
var names = UO.GetCharsListForShard();
for (int i = (int)(0); i <= ArrayLength(names)-1; i += (int)(1))
{
    UO.Print(names[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2。第一個已知名稱 - 腳本函數

**參數與執行流程：**

- 索引0僅用於非空數組。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var names = UO.GetCharsListForShard();
    if (Truth(ArrayLength(names) > 0))
    {
        UO.Print(names[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。名稱數量 - 腳本類

**參數與執行流程：**

- 清單大小並不表示伺服器上的帳戶槽數。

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
        var names = UO.GetCharsListForShard();
        UO.Print(Convert.ToString(ArrayLength(names)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
