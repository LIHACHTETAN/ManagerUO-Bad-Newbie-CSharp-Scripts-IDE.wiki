[Українська](API-UO-Int2Hex) · [Русский](RU-API-UO-Int2Hex) · [English](EN-API-UO-Int2Hex) · [Deutsch](DE-API-UO-Int2Hex) · [Français](FR-API-UO-Int2Hex) · [Italiano](IT-API-UO-Int2Hex) · [Español](ES-API-UO-Int2Hex) · [繁體中文](ZH-TW-API-UO-Int2Hex) · [日本語](JA-API-UO-Int2Hex) · [한국어](KO-API-UO-Int2Hex)

# UO.Int2Hex

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
string UO.Int2Hex(object? arg0);
```

將 int 格式化為十六進位 serial 字串。

## 參數

- `value` - int 或數字/十六進位文字；透過溢位檢查將double截斷為零。找不到物件別名。

## 傳回值

string「0xXXXXXXXX」：八個十六進位數字，所有32位int。負值以二進制補碼表示。

## 行為

- NumberConversions.ToInt 執行轉換，然後 ToHex 使用 X8 格式。例如 -1 給出「0xFFFFFFFF」。無效的數字文字會導致錯誤；這不是對serial是否存在的測試。
- 要表示一個數字，轉換就足夠了；物件的存在由UO.Exists單獨檢查。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 將 int 格式化為十六進位 serial 字串。

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- NumberConversions.ToInt 執行轉換，然後 ToHex 使用 X8 格式。例如 -1 給出「0xFFFFFFFF」。無效的數字文字會導致錯誤；這不是對serial是否存在的測試。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Int2Hex(-1));
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 要表示一個數字，轉換就足夠了；物件的存在由UO.Exists單獨檢查。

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
        var encoded = UO.Int2Hex(255);
        UO.Print(encoded);
        UO.Print(UO.Hex2Int(encoded));
        return null;
    }
}
```
