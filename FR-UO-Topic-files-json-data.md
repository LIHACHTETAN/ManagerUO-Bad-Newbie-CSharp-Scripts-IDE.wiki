[Українська](UO-Topic-files-json-data) · [Русский](RU-UO-Topic-files-json-data) · [English](EN-UO-Topic-files-json-data) · [Deutsch](DE-UO-Topic-files-json-data) · [Français](FR-UO-Topic-files-json-data) · [Italiano](IT-UO-Topic-files-json-data) · [Español](ES-UO-Topic-files-json-data) · [繁體中文](ZH-TW-UO-Topic-files-json-data) · [日本語](JA-UO-Topic-files-json-data) · [한국어](KO-UO-Topic-files-json-data)

# Fichiers / JSON / Données

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Fichiers, JSON, tableaux et collections C# et assistants compatibles UO. Les fonctions intégrées C# sont écrites sans UO.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Fichier | [C# et bibliothèque standard](FR-CSharp-Language-Manual) |
| JSON Analyser | [C# et bibliothèque standard](FR-CSharp-Language-Manual) |
| JSON Charger | [C# et bibliothèque standard](FR-CSharp-Language-Manual))) |
| JSON Enregistrer | [C# et bibliothèque standard](FR-CSharp-Language-Manual) |
| JSON Stringifier | [C# et bibliothèque standard](FR-CSharp-Language-Manual) |
| Liste | [C# et bibliothèque standard](FR-CSharp-Language-Manual) |
| Dictionnaire | [C# et bibliothèque standard](FR-CSharp-Language-Manual) |
| Tableaux | [C# et bibliothèque standard](FR-CSharp-Language-Manual) · [C# et bibliothèque standard](FR-CSharp-Language-Manual) |
| MemoryStream | [C# et bibliothèque standard](FR-CSharp-Language-Manual) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Collections de compatibilité

UO.GetArrayLength · [UO.GetWord](FR-API-UO-GetWord) · [UO.GetWordCount](FR-API-UO-GetWordCount)

### Random Valeurs

[UO.Random](FR-API-UO-Random)

[C# et bibliothèque standard](FR-CSharp-Language-Manual) · [C# et bibliothèque standard](FR-CSharp-Language-Manual) · [C# et bibliothèque standard](FR-CSharp-Language-Manual)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.GetArrayLength

[Paramètres, résultat et tous les scénarios](FR-API-UO-GetArrayLength)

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

[Paramètres, résultat et tous les scénarios](FR-API-UO-GetWord)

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
