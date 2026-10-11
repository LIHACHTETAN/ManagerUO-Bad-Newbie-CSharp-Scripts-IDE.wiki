[Українська](CSharp-LINQ) · [Русский](RU-CSharp-LINQ) · [English](EN-CSharp-LINQ) · [Deutsch](DE-CSharp-LINQ) · [Français](FR-CSharp-LINQ) · [Italiano](IT-CSharp-LINQ) · [Español](ES-CSharp-LINQ) · [繁體中文](ZH-TW-CSharp-LINQ) · [日本語](JA-CSharp-LINQ) · [한국어](KO-CSharp-LINQ)

# LINQ, échantillonnage et transformation de données

[Manuel C#](FR-CSharp-Language-Manual) · [Exemples UO](FR-Runtime-API-Alphabetical-Index)

LINQ traite les séquences : `Where` filtre, `Select` transforme, `OrderBy` trie, `GroupBy` groupe, `Any`/`All` vérifie la condition, `Count`/`Sum` agrège. De nombreuses opérations sont exécutées en différé pendant que le résultat est énuméré ; `ToArray` et `ToList` capturent l'image.

```csharp
int[] amounts = [1, 5, 2, 10];
var selected = amounts.Where(value => value >= 5).OrderBy(value => value).ToArray();
UO.Print(string.Join(", ", selected));
```

```csharp
var entries = new[]
{
    new { Name = "ore", Amount = 2 },
    new { Name = "wood", Amount = 3 },
    new { Name = "ore", Amount = 4 }
};
var totals = from entry in entries
             group entry by entry.Name into groupValue
             select new { Name = groupValue.Key, Total = groupValue.Sum(value => value.Amount) };
foreach (var total in totals)
{
    UO.Print($"{total.Name}: {total.Total}");
}
```

`First` lève une exception s'il n'y a aucun élément ; `FirstOrDefault` renvoie la valeur par défaut. La réénumération d'une requête différée peut à nouveau lire les données modifiées, alors prenez soigneusement un instantané de la liste des jeux.

Documentation officielle : [LINQ, Récupération et transformation de données - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/linq/).
