[Українська](CSharp-LINQ) · [Русский](RU-CSharp-LINQ) · [English](EN-CSharp-LINQ) · [Deutsch](DE-CSharp-LINQ) · [Français](FR-CSharp-LINQ) · [Italiano](IT-CSharp-LINQ) · [Español](ES-CSharp-LINQ) · [繁體中文](ZH-TW-CSharp-LINQ) · [日本語](JA-CSharp-LINQ) · [한국어](KO-CSharp-LINQ)

# LINQ, Datenerfassung und -transformation

[Handbuch C#](DE-CSharp-Language-Manual) · [Beispiele UO](DE-Runtime-API-Alphabetical-Index)

LINQ verarbeitet die Sequenzen: `Where` filtert, `Select` transformiert, `OrderBy` sortiert, `GroupBy` gruppiert, `Any`/`All` prüft die Bedingung, `Count`/`Sum` Aggregate. Viele Operationen werden verzögert ausgeführt, während das Ergebnis aufgelistet wird; `ToArray` und `ToList` nehmen das Bild auf.




<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
using System.Linq;
int[] values = [1, 2, 3];
var selected = values.Where(value => value > 1);
System.Console.WriteLine(string.Join(",", selected));
```

Ergebnis:

```text
2,3
```

<!-- SIMPLE-CSharp-END -->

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

`First` löst eine Ausnahme aus, wenn kein Element vorhanden ist; `FirstOrDefault` gibt den Standardwert zurück. Durch die erneute Aufzählung einer zurückgestellten Anfrage werden die geänderten Daten möglicherweise erneut gelesen. Erstellen Sie daher sorgfältig einen Schnappschuss der Spieleliste.

Offizielle Dokumentation: [LINQ, Datenabruf und -transformation – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/linq/).

