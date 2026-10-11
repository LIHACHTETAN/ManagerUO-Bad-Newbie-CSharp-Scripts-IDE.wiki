[Українська](API-UO-GetWord) · [Русский](RU-API-UO-GetWord) · [English](EN-API-UO-GetWord) · [Deutsch](DE-API-UO-GetWord) · [Français](FR-API-UO-GetWord) · [Italiano](IT-API-UO-GetWord) · [Español](ES-API-UO-GetWord) · [繁體中文](ZH-TW-API-UO-GetWord) · [日本語](JA-API-UO-GetWord) · [한국어](KO-API-UO-GetWord)

# UO.GetWord

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
string UO.GetWord(object? arg0, object? arg1);
string UO.GetWord(object? arg0, object? arg1, object? arg2);
```

從文字中取得單字或欄位。對於解析座標、優先列表或已儲存的腳本設定很有用。

## 參數

- `value` — 來源字串。此函數精確解析傳輸的文字：它本身不會讀取雜誌、文件、裝置或世界。
- `wordIndex` — 0 中單字的完整索引：0 是第一個，1 是第二個。負索引和不小於單字數的索引傳回空字串。
- `delimiter` — 可選分隔符號。如果沒有它，則使用“”或單一空格“”，文字將被任何 Unicode 空白字元（包括製表符和換行符）分隔。另一個分隔符號是完整的精確序列：「::」表示連續兩個冒號，而不是每個冒號。空零件被丟棄；非空部分不會被修剪。

## 傳回值

string — 選定的非空部分，若沒有索引則為「」。這是文本，而不是 ID、type 或數字：對於數字，請單獨檢查 IsNumeric 並轉換值。

## 行為

- 在本地工作，無需軟體包或遊戲操作。 GetWord和UO.GetWord呼叫同一個處理程序； GetWordCount和UO.GetWordCount也是一樣。每次呼叫都會重新分割整個文字。循環中，提前保存數量；對於大量重複解析，最好將已解析的欄位儲存在陣列中。這不是 CSV 解析器：引號不保護分隔符，空列會遺失。
- GetWord · GetWordCount · IsNumeric

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。 UO.GetWord - 1 - 直接脚本

**參數與執行流程：**

- ReadX 接收字串「move 1445 1690」。測試三個單字和名稱移動；索引1選擇X。 IsNumeric 檢查文本，轉換。 ToInt32 回傳1445。這只是設定的細分；角色不動。如果形式不正確，則回傳-1。
- ReadX 還需要在 Convert.ToInt32 之前獲得0..65535 範圍內的整個X； NaN、無窮大和分數 X 被拒絕。 Y這裡沒有測試。

```csharp
return ReadX("move   1445 1690");

dynamic ReadX(dynamic text)
{
    if (Truth(UO.GetWordCount(text) != 3))
    {
        return -1;
    }
    if (Truth(UO.GetWord(text, 0) != "move"))
    {
        return -1;
    }
    var xText = UO.GetWord(text, 1);
    if (!(Truth(IsNumeric(xText))))
    {
        return -1;
    }
    var x = Convert.ToDouble(xText);
    if (Truth(Convert.ToString(x) == "NaN") || Truth(x < 0) || Truth(x > 65535))
    {
        return -1;
    }
    if (Truth(x != Math.Truncate(x)))
    {
        return -1;
    }
    return Convert.ToInt32(x);
}

bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。 UO.GetWord — 2 — 腳本函數

**參數與執行流程：**

- PriorityAt 取得清單「法師||坦克|弓箭手|」索引=1。分隔符號|丟棄空元素，因此結果是坦克。名字是任意的；在這裡他們不登記ClassMask或檢查服裝。計數和選擇時使用相同的劃分規則。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return PriorityAt("mage||tank|archer|", 1);
    return null;
}

dynamic PriorityAt(dynamic names, dynamic index)
{
    return UO.GetWord(names, index, "|");
}
```

### 3。 UO.GetWord - 3 - 場景類

**參數與執行流程：**

- ReadPlace 用精確的分隔符號 :: 分隔「Britain::Bank:west」。索引 1 返回 Bank:west，保留內部單冒號。如果不存在兩個非空部分，則助手傳回「」。零件周圍的空間被保留。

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
        return ReadPlace("Britain::Bank:west");
        return null;
    }

    dynamic ReadPlace(dynamic text)
    {
        if (Truth(UO.GetWordCount(text, "::") != 2))
        {
            return "";
        }

        return UO.GetWord(text, 1, "::");
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
