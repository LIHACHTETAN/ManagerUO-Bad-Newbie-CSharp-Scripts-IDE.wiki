[Українська](UO-Topic-files-json-data) · [Русский](RU-UO-Topic-files-json-data) · [English](EN-UO-Topic-files-json-data) · [Deutsch](DE-UO-Topic-files-json-data) · [Français](FR-UO-Topic-files-json-data) · [Italiano](IT-UO-Topic-files-json-data) · [Español](ES-UO-Topic-files-json-data) · [繁體中文](ZH-TW-UO-Topic-files-json-data) · [日本語](JA-UO-Topic-files-json-data) · [한국어](KO-UO-Topic-files-json-data)

# Файли / JSON / Дані

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Файли, JSON, масиви та колекції C#, а також сумісні помічники UO. Вбудовані функції C# записуються без UO.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| File | [C# та стандартна бібліотека](CSharp-Language-Manual) |
| JSON Parse | [C# та стандартна бібліотека](CSharp-Language-Manual) |
| JSON Load | [C# та стандартна бібліотека](CSharp-Language-Manual))) |
| JSON Save | [C# та стандартна бібліотека](CSharp-Language-Manual) |
| JSON Stringify | [C# та стандартна бібліотека](CSharp-Language-Manual) |
| List | [C# та стандартна бібліотека](CSharp-Language-Manual) |
| Dictionary | [C# та стандартна бібліотека](CSharp-Language-Manual) |
| Arrays | [C# та стандартна бібліотека](CSharp-Language-Manual) · [C# та стандартна бібліотека](CSharp-Language-Manual) |
| MemoryStream | [C# та стандартна бібліотека](CSharp-Language-Manual) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Колекції сумісності

UO.GetArrayLength · [UO.GetWord](API-UO-GetWord) · [UO.GetWordCount](API-UO-GetWordCount)

### Random Значення

[UO.Random](API-UO-Random)

[C# та стандартна бібліотека](CSharp-Language-Manual) · [C# та стандартна бібліотека](CSharp-Language-Manual) · [C# та стандартна бібліотека](CSharp-Language-Manual)

## Приклади на тему

У кожній картці команди є кілька самостійних сценаріїв: прямий код, функції та класи. Нижче наведено окремі короткі сценарії; обмеження та повний розбір перебувають у картках.

### UO.GetArrayLength

[Параметри, результат та всі сценарії](API-UO-GetArrayLength)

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

[Параметри, результат та всі сценарії](API-UO-GetWord)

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
