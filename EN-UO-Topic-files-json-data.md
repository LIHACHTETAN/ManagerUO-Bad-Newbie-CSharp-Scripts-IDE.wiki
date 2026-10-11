[Українська](UO-Topic-files-json-data) · [Русский](RU-UO-Topic-files-json-data) · [English](EN-UO-Topic-files-json-data) · [Deutsch](DE-UO-Topic-files-json-data) · [Français](FR-UO-Topic-files-json-data) · [Italiano](IT-UO-Topic-files-json-data) · [Español](ES-UO-Topic-files-json-data) · [繁體中文](ZH-TW-UO-Topic-files-json-data) · [日本語](JA-UO-Topic-files-json-data) · [한국어](KO-UO-Topic-files-json-data)

# Files / JSON / Data

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Files, JSON, arrays and collections C#, and compatible helpers UO. Built-in functions C# are written without UO.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| File | [C# and standard library](EN-CSharp-Language-Manual) |
| JSON Parse | [C# and standard library](EN-CSharp-Language-Manual) |
| JSON Load | [C# and standard library](EN-CSharp-Language-Manual))) |
| JSON Save | [C# and standard library](EN-CSharp-Language-Manual) |
| JSON Stringify | [C# and standard library](EN-CSharp-Language-Manual) |
| List | [C# and standard library](EN-CSharp-Language-Manual) |
| Dictionary | [C# and standard library](EN-CSharp-Language-Manual) |
| Arrays | [C# and standard library](EN-CSharp-Language-Manual) · [C# and standard library](EN-CSharp-Language-Manual) |
| MemoryStream | [C# and standard library](EN-CSharp-Language-Manual) |

<a id="все-команды-темы"></a>
## All theme commands

### Compatibility Collections

UO.GetArrayLength · [UO.GetWord](EN-API-UO-GetWord) · [UO.GetWordCount](EN-API-UO-GetWordCount)

### Random Values

[UO.Random](EN-API-UO-Random)

[C# and standard library](EN-CSharp-Language-Manual) · [C# and standard library](EN-CSharp-Language-Manual) · [C# and standard library](EN-CSharp-Language-Manual)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.GetArrayLength

[Parameters, result and all scenarios](EN-API-UO-GetArrayLength)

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

[Parameters, result and all scenarios](EN-API-UO-GetWord)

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
