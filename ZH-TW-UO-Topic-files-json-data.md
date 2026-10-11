[Українська](UO-Topic-files-json-data) · [Русский](RU-UO-Topic-files-json-data) · [English](EN-UO-Topic-files-json-data) · [Deutsch](DE-UO-Topic-files-json-data) · [Français](FR-UO-Topic-files-json-data) · [Italiano](IT-UO-Topic-files-json-data) · [Español](ES-UO-Topic-files-json-data) · [繁體中文](ZH-TW-UO-Topic-files-json-data) · [日本語](JA-UO-Topic-files-json-data) · [한국어](KO-UO-Topic-files-json-data)

# 檔案/JSON/數據

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

檔案、JSON、陣列和集合C#以及相容的幫助程式UO。內建函數C#是在沒有UO的情況下編寫的。

## 部分

|主題 |命令與解釋 |
| --- | --- |
|文件 | [C#與標準函式庫](ZH-TW-CSharp-Language-Manual) |
| JSON 解析 | [C#與標準函式庫](ZH-TW-CSharp-Language-Manual) |
| JSON 載入 | [C#與標準函式庫](ZH-TW-CSharp-Language-Manual))) |
| JSON 保存 | [C#與標準函式庫](ZH-TW-CSharp-Language-Manual) |
| JSON Stringify | [C#和標準函式庫](ZH-TW-CSharp-Language-Manual) |
|列表 | [C#與標準函式庫](ZH-TW-CSharp-Language-Manual) |
|字典 | [C#與標準函式庫](ZH-TW-CSharp-Language-Manual) |
|陣列| [C# 與標準函式庫](ZH-TW-CSharp-Language-Manual) · [C# 與標準函式庫](ZH-TW-CSharp-Language-Manual) ​​|
| MemoryStream | [C#與標準函式庫](ZH-TW-CSharp-Language-Manual) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 相容性集合

UO.GetArrayLength · [UO.GetWord](ZH-TW-API-UO-GetWord) · [UO.GetWordCount](ZH-TW-API-UO-GetWordCount)

### Random 值

[UO.Random](ZH-TW-API-UO-Random)

[C# 與標準函式庫](ZH-TW-CSharp-Language-Manual) · [C# 與標準函式庫](ZH-TW-CSharp-Language-Manual) ​​· [C# 與標準函式庫](ZH-TW-CSharp-Language-Manual)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.GetArrayLength

[參數、結果及所有場景](ZH-TW-API-UO-GetArrayLength)

```csharp
dynamic[] amounts = new dynamic[checked((int)(2) + 1)];
amounts[0] = 50;
amounts[1] = 75;
amounts[2] = 25;
var total = 0;
for (int index = (int)(0); index <= UO.GetArrayLength(amounts) - 1; index += (int)(1))
{
    total += amounts[index];
}
return total;
```

### UO.GetWord

[參數、結果及所有場景](ZH-TW-API-UO-GetWord)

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
