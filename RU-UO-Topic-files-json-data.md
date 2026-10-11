[Українська](UO-Topic-files-json-data) · [Русский](RU-UO-Topic-files-json-data) · [English](EN-UO-Topic-files-json-data) · [Deutsch](DE-UO-Topic-files-json-data) · [Français](FR-UO-Topic-files-json-data) · [Italiano](IT-UO-Topic-files-json-data) · [Español](ES-UO-Topic-files-json-data) · [繁體中文](ZH-TW-UO-Topic-files-json-data) · [日本語](JA-UO-Topic-files-json-data) · [한국어](KO-UO-Topic-files-json-data)

# Файлы / JSON / Данные

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Файлы, JSON, массивы и коллекции C#, а также совместимые помощники UO. Встроенные функции C# записываются без UO.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| File | [C# и стандартная библиотека](RU-CSharp-Language-Manual) |
| JSON Parse | [C# и стандартная библиотека](RU-CSharp-Language-Manual) |
| JSON Load | [C# и стандартная библиотека](RU-CSharp-Language-Manual))) |
| JSON Save | [C# и стандартная библиотека](RU-CSharp-Language-Manual) |
| JSON Stringify | [C# и стандартная библиотека](RU-CSharp-Language-Manual) |
| List | [C# и стандартная библиотека](RU-CSharp-Language-Manual) |
| Dictionary | [C# и стандартная библиотека](RU-CSharp-Language-Manual) |
| Arrays | [C# и стандартная библиотека](RU-CSharp-Language-Manual) · [C# и стандартная библиотека](RU-CSharp-Language-Manual) |
| MemoryStream | [C# и стандартная библиотека](RU-CSharp-Language-Manual) |

<a id="все-команды-темы"></a>
## Все команды темы

### Коллекции совместимости

UO.GetArrayLength · [UO.GetWord](RU-API-UO-GetWord) · [UO.GetWordCount](RU-API-UO-GetWordCount)

### Random Значения

[UO.Random](RU-API-UO-Random)

[C# и стандартная библиотека](RU-CSharp-Language-Manual) · [C# и стандартная библиотека](RU-CSharp-Language-Manual) · [C# и стандартная библиотека](RU-CSharp-Language-Manual)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.GetArrayLength

[Параметры, результат и все сценарии](RU-API-UO-GetArrayLength)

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

[Параметры, результат и все сценарии](RU-API-UO-GetWord)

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
