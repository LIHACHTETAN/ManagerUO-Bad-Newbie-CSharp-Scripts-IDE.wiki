[Українська](UO-Topic-files-json-data) · [Русский](RU-UO-Topic-files-json-data) · [English](EN-UO-Topic-files-json-data) · [Deutsch](DE-UO-Topic-files-json-data) · [Français](FR-UO-Topic-files-json-data) · [Italiano](IT-UO-Topic-files-json-data) · [Español](ES-UO-Topic-files-json-data) · [繁體中文](ZH-TW-UO-Topic-files-json-data) · [日本語](JA-UO-Topic-files-json-data) · [한국어](KO-UO-Topic-files-json-data)

# Dateien / JSON / Daten

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Dateien, JSON, Arrays und Sammlungen C# und kompatible Helfer UO. Integrierte Funktionen C# werden ohne UO geschrieben.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Datei | [C# und Standardbibliothek](DE-CSharp-Language-Manual) |
| JSON Analysieren | [C# und Standardbibliothek](DE-CSharp-Language-Manual) |
| JSON Laden | [C# und Standardbibliothek](DE-CSharp-Language-Manual))) |
| JSON Speichern | [C# und Standardbibliothek](DE-CSharp-Language-Manual) |
| JSON Stringifizieren | [C# und Standardbibliothek](DE-CSharp-Language-Manual) |
| Liste | [C# und Standardbibliothek](DE-CSharp-Language-Manual) |
| Wörterbuch | [C# und Standardbibliothek](DE-CSharp-Language-Manual) |
| Arrays | [C# und Standardbibliothek](DE-CSharp-Language-Manual) · [C# und Standardbibliothek](DE-CSharp-Language-Manual) |
| MemoryStream | [C# und Standardbibliothek](DE-CSharp-Language-Manual) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Kompatibilitätssammlungen

UO.GetArrayLength · [UO.GetWord](DE-API-UO-GetWord) · [UO.GetWordCount](DE-API-UO-GetWordCount)

### Random Werte

[UO.Random](DE-API-UO-Random)

[C# und Standardbibliothek](DE-CSharp-Language-Manual) · [C# und Standardbibliothek](DE-CSharp-Language-Manual) · [C# und Standardbibliothek](DE-CSharp-Language-Manual)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.GetArrayLength

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-GetArrayLength)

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

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-GetWord)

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
