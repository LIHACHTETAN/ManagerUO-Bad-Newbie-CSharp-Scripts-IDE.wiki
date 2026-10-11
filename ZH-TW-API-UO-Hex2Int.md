[Українська](API-UO-Hex2Int) · [Русский](RU-API-UO-Hex2Int) · [English](EN-API-UO-Hex2Int) · [Deutsch](DE-API-UO-Hex2Int) · [Français](FR-API-UO-Hex2Int) · [Italiano](IT-API-UO-Hex2Int) · [Español](ES-API-UO-Hex2Int) · [繁體中文](ZH-TW-API-UO-Hex2Int) · [日本語](JA-API-UO-Hex2Int) · [한국어](KO-API-UO-Hex2Int)

# UO.Hex2Int

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.Hex2Int(object? arg0);
```

將數值或數字文字轉換為 int。

## 參數

- `value` — int、double、double-文本或帶有 0x 的十六進位文字。邊緣和標誌周圍允許有空格。這裡不允許使用別名字串“self”/“lasttarget”。

## 傳回值

具有 32 位元的 int；十六進位0xFFFFFFFF給出-1。透過範圍檢查將 double 截斷為零。 NumberConversions.ToInt 中的陣列和 null 會導致 0。

## 行為

- 儘管有這個名稱，十進位文字仍然被接受。無效文字給出FormatException，不支援的類型給出InvalidCastException；溢出double—轉換錯誤。
- 反向格式化為UO.Int2Hex。變換並不能證明對象的存在。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 將數值或數字文字轉換為 int。

```csharp
UO.Print(UO.Hex2Int("0x40001234"));
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 儘管有這個名稱，十進位文字仍然被接受。無效文字給出FormatException，不支援的類型給出InvalidCastException；溢出double—轉換錯誤。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Hex2Int("255"));
    UO.Print(UO.Hex2Int("0xFFFFFFFF"));
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 反向格式化為UO.Int2Hex。變換並不能證明對象的存在。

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
        var number = UO.Hex2Int("0x000000FF");
        UO.Print(UO.Int2Hex(number));
        return null;
    }
}
```
