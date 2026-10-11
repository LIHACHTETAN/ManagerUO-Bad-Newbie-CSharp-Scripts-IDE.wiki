[Українська](API-UO-GetWordCount) · [Русский](RU-API-UO-GetWordCount) · [English](EN-API-UO-GetWordCount) · [Deutsch](DE-API-UO-GetWordCount) · [Français](FR-API-UO-GetWordCount) · [Italiano](IT-API-UO-GetWordCount) · [Español](ES-API-UO-GetWordCount) · [繁體中文](ZH-TW-API-UO-GetWordCount) · [日本語](JA-API-UO-GetWordCount) · [한국어](KO-API-UO-GetWordCount)

# UO.GetWordCount

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.GetWordCount(object? arg0);
int UO.GetWordCount(object? arg0, object? arg1);
```

計算非空白文字欄位的數量。允许您在解析之前检查坐标数并确定列表枚举的边界。

## 參數

- `value` — 來源字串。此函數精確解析傳輸的文字：它本身不會讀取雜誌、文件、裝置或世界。
- `delimiter` — 可選分隔符號。如果沒有它，則使用“”或單一空格“”，文字將被任何 Unicode 空白字元（包括製表符和換行符）分隔。另一個分隔符號是完整的精確序列：「::」表示連續兩個冒號，而不是每個冒號。空零件被丟棄；非空部分不會被修剪。

## 傳回值

int — 非空部分的數量。空字串和僅分隔字串產生 0。這是一個計數器，不是bool：2也是一個有效結果；檢查數量 > 0 或您需要的確切數量。

## 行為

- 在本地工作，無需軟體包或遊戲操作。 GetWord和UO.GetWord呼叫同一個處理程序； GetWordCount和UO.GetWordCount也是一樣。每次呼叫都會重新分割整個文字。循環中，提前保存數量；對於大量重複解析，最好將已解析的欄位儲存在陣列中。這不是 CSV 解析器：引號不保護分隔符，空列會遺失。
- GetWord · GetWordCount · IsNumeric

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。 UO.GetWordCount - 1 - 直接脚本

**參數與執行流程：**

- HasPoint 接受「1445 1690 0」。需要正好三個單字和數字文本，然後返回 1；否則0。這只是對形式的檢查，而不是對地圖、座標邊界或通行性的有效性的檢查。 GetWordCount 這裡返回 3 並且 bool 由我們的助手返回。
- HasPoint 另外拒絕 NaN 和無窮大，而 IsNumeric 本身可以接受。允許使用有限小數；在移動之前，需要單獨檢查整個遊戲座標。

```csharp
return HasPoint("1445 1690 0");

dynamic HasPoint(dynamic text)
{
    if (Truth(UO.GetWordCount(text) != 3))
    {
        return 0;
    }
    var i = 0;
    while (Truth(i < 3))
    {
        if (!(Truth(IsNumeric(UO.GetWord(text, i)))))
        {
            return 0;
        }
        var value = Convert.ToString(Convert.ToDouble(UO.GetWord(text, i)));
        if (Truth(value == "NaN") || Truth(value == "Infinity") || Truth(value == "-Infinity"))
        {
            return 0;
        }
        i = i + 1;
    }
    return 1;
}

bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。 UO.GetWordCount — 2 — 腳本函數

**參數與執行流程：**

- JoinPriorities 取得「法師||坦克|弓箭手|」。計算一次三個非空元素，迭代索引 0..2 並返回「法師 > 坦克 > 弓箭手」。開始、結束和重複|不要建立單獨的優先順序。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return JoinPriorities("mage||tank|archer|");
    return null;
}

dynamic JoinPriorities(dynamic names)
{
    var count = UO.GetWordCount(names, "|");
    var i = 0;
    var result = "";
    while (Truth(i < count))
    {
        if (Truth(i > 0))
        {
            result = result + " > ";
        }

        result = result + UO.GetWord(names, i, "|");
        i = i + 1;
    }

    return result;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。 UO.GetWordCount - 3 - 場景類

**參數與執行流程：**

- CountPlaces 得到「Britain::Bank:west::」。 :: 分隔符號給出兩個字段，刪除尾隨的空白字段：結果是 2。 Single：Bank:west 不拆分其中的文字。這不是客戶端的城市列表，而是您的設定格式的範例。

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
        return CountPlaces("Britain::Bank:west::");
        return null;
    }

    dynamic CountPlaces(dynamic text)
    {
        return UO.GetWordCount(text, "::");
    }
}
```
