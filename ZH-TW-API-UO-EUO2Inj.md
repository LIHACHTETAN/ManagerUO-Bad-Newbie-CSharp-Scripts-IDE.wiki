[Українська](API-UO-EUO2Inj) · [Русский](RU-API-UO-EUO2Inj) · [English](EN-API-UO-EUO2Inj) · [Deutsch](DE-API-UO-EUO2Inj) · [Français](FR-API-UO-EUO2Inj) · [Italiano](IT-API-UO-EUO2Inj) · [Español](ES-API-UO-EUO2Inj) · [繁體中文](ZH-TW-API-UO-EUO2Inj) · [日本語](JA-API-UO-EUO2Inj) · [한국어](KO-API-UO-EUO2Inj)

# UO.EUO2Inj

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
string UO.EUO2Inj(object? arg0);
```

以 A=0 解碼基數 26 中的 EasyUO 文字表示法。

## 參數

- `easyValue` — EasyUO 字串/值。字母轉換為大寫；非字母字元將被跳過。

## 傳回值

string 是結果serial 注入的十六進位字串。

## 行為

- 依序計算value=value*26+(字母-A)。 uint 累加器運作時不受檢查，因此溢位會圍繞 32 位元。空字串和沒有字母的字串給出0。不要尋找世界上的任何物體。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。單字母值 - 直接腳本

**參數與執行流程：**

- B 編碼數字1。

```csharp
var value = UO.EUO2Inj("B");
UO.Print(Convert.ToString(value));
```

### 2。非字母字元 - 腳本函數

**參數與執行流程：**

- 大小寫並不重要；連字符和感嘆號被跳過。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.EUO2Inj("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

### 3。空條目 - 腳本類

**參數與執行流程：**

- A 代碼為零；結果並未表示找到了物件。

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
        var value = UO.EUO2Inj("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```
