[Українська](CSharp-LINQ) · [Русский](RU-CSharp-LINQ) · [English](EN-CSharp-LINQ) · [Deutsch](DE-CSharp-LINQ) · [Français](FR-CSharp-LINQ) · [Italiano](IT-CSharp-LINQ) · [Español](ES-CSharp-LINQ) · [繁體中文](ZH-TW-CSharp-LINQ) · [日本語](JA-CSharp-LINQ) · [한국어](KO-CSharp-LINQ)

# LINQ, выборка и преобразование данных

[Руководство C#](RU-CSharp-Language-Manual) · [Примеры UO](RU-Runtime-API-Alphabetical-Index)

LINQ обрабатывает последовательности: `Where` фильтрует, `Select` преобразует, `OrderBy` сортирует, `GroupBy` группирует, `Any`/`All` проверяют условие, `Count`/`Sum` агрегируют. Многие операции выполняются отложенно, когда результат перечисляют; `ToArray` и `ToList` фиксируют снимок.




<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
using System.Linq;
int[] values = [1, 2, 3];
var selected = values.Where(value => value > 1);
System.Console.WriteLine(string.Join(",", selected));
```

Результат:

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

`First` бросает исключение, если элемента нет; `FirstOrDefault` возвращает значение по умолчанию. Повторное перечисление отложенного запроса может снова читать изменившиеся данные, поэтому снимок игрового списка делайте осознанно.

Официальная документация: [LINQ, выборка и преобразование данных — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/linq/).

