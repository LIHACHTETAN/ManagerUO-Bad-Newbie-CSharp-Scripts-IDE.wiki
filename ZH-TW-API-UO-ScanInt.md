[Українська](API-UO-ScanInt) · [Русский](RU-API-UO-ScanInt) · [English](EN-API-UO-ScanInt) · [Deutsch](DE-API-UO-ScanInt) · [Français](FR-API-UO-ScanInt) · [Italiano](IT-API-UO-ScanInt) · [Español](ES-API-UO-ScanInt) · [繁體中文](ZH-TW-API-UO-ScanInt) · [日本語](JA-API-UO-ScanInt) · [한국어](KO-API-UO-ScanInt)

# UO.ScanInt

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.ScanInt(object? arg0, object? arg1);
```

尋找字串中第一個帶符號的double/十六進位數字，從位置開始。

## 參數

- `textValue` — 透過 ToString 傳簡訊。搜尋正規表示式 [-+]?(?:0[xX][0-9A-Fa-f]+|\d+) 的第一個符合項。
- `startValue` - int，零位UTF-16。限制為0..text.Length；不是1的索引。

## 傳回值

int 是第一個被辨識的 32 位數字。沒有符合或號碼不適合 - 0；實數零也給0。

## 行為

- Regex.Match 套用於 Substring(start)。如果第一个匹配无法转换TryStr2Int，则不会搜索下一个数字。小数部分，例如 .5，不包含在数字标记中。
- 負數開頭變為0，超出行尾的開頭變為text.Length，結果為0。原線不變。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 尋找字串中第一個帶符號的double/十六進位數字，從位置開始。

```csharp
UO.Print(UO.ScanInt("gold=123", 0));
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Regex.Match 套用於 Substring(start)。如果第一个匹配无法转换TryStr2Int，则不会搜索下一个数字。小数部分，例如 .5，不包含在数字标记中。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ScanInt("-7 0xFF", 3));
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 負數開頭變為0，超出行尾的開頭變為text.Length，結果為0。原線不變。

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
        var text = "count=0x20";
        var amount = UO.ScanInt(text, 6);
        UO.Print(amount);
        return null;
    }
}
```
