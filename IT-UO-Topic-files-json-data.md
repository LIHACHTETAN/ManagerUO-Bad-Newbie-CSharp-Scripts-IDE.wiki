[Українська](UO-Topic-files-json-data) · [Русский](RU-UO-Topic-files-json-data) · [English](EN-UO-Topic-files-json-data) · [Deutsch](DE-UO-Topic-files-json-data) · [Français](FR-UO-Topic-files-json-data) · [Italiano](IT-UO-Topic-files-json-data) · [Español](ES-UO-Topic-files-json-data) · [繁體中文](ZH-TW-UO-Topic-files-json-data) · [日本語](JA-UO-Topic-files-json-data) · [한국어](KO-UO-Topic-files-json-data)

# File / JSON / Dati

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

File, JSON, array e raccolte C# e helper compatibili UO. Le funzioni integrate C# sono scritte senza UO.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| File | [C# e libreria standard](IT-CSharp-Language-Manual) |
| JSON Analizza | [C# e libreria standard](IT-CSharp-Language-Manual) |
| JSON Carica | [C# e libreria standard](IT-CSharp-Language-Manual))) |
| JSON Salva | [C# e libreria standard](IT-CSharp-Language-Manual) |
| JSON Stringa | [C# e libreria standard](IT-CSharp-Language-Manual) |
| Elenco | [C# e libreria standard](IT-CSharp-Language-Manual) |
| Dizionario | [C# e libreria standard](IT-CSharp-Language-Manual) |
| Array | [C# e libreria standard](IT-CSharp-Language-Manual) · [C# e libreria standard](IT-CSharp-Language-Manual) |
| MemoryStream | [C# e libreria standard](IT-CSharp-Language-Manual) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Raccolte di compatibilità

UO.GetArrayLength · [UO.GetWord](IT-API-UO-GetWord) · [UO.GetWordCount](IT-API-UO-GetWordCount)

### Random Valori

[UO.Random](IT-API-UO-Random)

[C# e libreria standard](IT-CSharp-Language-Manual) · [C# e libreria standard](IT-CSharp-Language-Manual) · [C# e libreria standard](IT-CSharp-Language-Manual)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.GetArrayLength

[Parametri, risultato e tutti gli scenari](IT-API-UO-GetArrayLength)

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

[Parametri, risultato e tutti gli scenari](IT-API-UO-GetWord)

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
