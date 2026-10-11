[Українська](UO-Topic-files-json-data) · [Русский](RU-UO-Topic-files-json-data) · [English](EN-UO-Topic-files-json-data) · [Deutsch](DE-UO-Topic-files-json-data) · [Français](FR-UO-Topic-files-json-data) · [Italiano](IT-UO-Topic-files-json-data) · [Español](ES-UO-Topic-files-json-data) · [繁體中文](ZH-TW-UO-Topic-files-json-data) · [日本語](JA-UO-Topic-files-json-data) · [한국어](KO-UO-Topic-files-json-data)

# ファイル / JSON / データ

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

ファイル、JSON、配列とコレクション C#、および互換性のあるヘルパー UO。組み込み関数 C# は UO なしで記述されます。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
|ファイル | [C# と標準ライブラリ](JA-CSharp-Language-Manual) |
| JSON 解析 | [C# と標準ライブラリ](JA-CSharp-Language-Manual) |
| JSON ロード | [C# と標準ライブラリ](JA-CSharp-Language-Manual))) |
| JSON 保存 | [C# と標準ライブラリ](JA-CSharp-Language-Manual) |
| JSON 文字列化 | [C# と標準ライブラリ](JA-CSharp-Language-Manual) |
|リスト | [C# と標準ライブラリ](JA-CSharp-Language-Manual) |
|辞書 | [C# と標準ライブラリ](JA-CSharp-Language-Manual) |
|配列 | [C# と標準ライブラリ](JA-CSharp-Language-Manual) · [C# と標準ライブラリ](JA-CSharp-Language-Manual) ​​|
| MemoryStream | [C# と標準ライブラリ](JA-CSharp-Language-Manual) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### 互換性コレクション

UO.GetArrayLength · [UO.GetWord](JA-API-UO-GetWord) · [UO.GetWordCount](JA-API-UO-GetWordCount)

### Random 値

[UO.Random](JA-API-UO-Random)

[C#と標準ライブラリ](JA-CSharp-Language-Manual) · [C#と標準ライブラリ](JA-CSharp-Language-Manual) ​​· [C#と標準ライブラリ](JA-CSharp-Language-Manual)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.GetArrayLength

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-GetArrayLength)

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

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-GetWord)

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
