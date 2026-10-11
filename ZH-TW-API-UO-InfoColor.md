[Українська](API-UO-InfoColor) · [Русский](RU-API-UO-InfoColor) · [English](EN-API-UO-InfoColor) · [Deutsch](DE-API-UO-InfoColor) · [Français](FR-API-UO-InfoColor) · [Italiano](IT-API-UO-InfoColor) · [Español](ES-API-UO-InfoColor) · [繁體中文](ZH-TW-API-UO-InfoColor) · [日本語](JA-API-UO-InfoColor) · [한국어](KO-API-UO-InfoColor)

# UO.InfoColor

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.InfoColor();
void UO.InfoColor(object? arg0);
```

列印已知的hue物件。

## 參數

- `object` - 可選serial/別名。沒有參數 - 橋接。 LastTarget，而不是self。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ExecuteLegacyManualAlias讀取橋。 GetColor，從X4格式化0x並經由SystemMessage輸出。對於值int，使用GetColor；該指令的結果不回傳hue。
- 局部顏色可讀；未知物件依橋接法則給出值GetColor（通常為0）。空hue本身並不能證明物件不存在。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 列印已知的hue物件。

```csharp
UO.InfoColor();
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteLegacyManualAlias讀取橋。 GetColor，從X4格式化0x並經由SystemMessage輸出。對於值int，使用GetColor；該指令的結果不回傳hue。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoColor("self");
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 局部顏色可讀；未知物件依橋接法則給出值GetColor（通常為0）。空hue本身並不能證明物件不存在。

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
        if (Truth(UO.Exists("lasttarget")))
        {
            UO.InfoColor("lasttarget");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
