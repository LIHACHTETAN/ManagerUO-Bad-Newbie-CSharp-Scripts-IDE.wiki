[Українська](CSharp-Keyword-into) · [Русский](RU-CSharp-Keyword-into) · [English](EN-CSharp-Keyword-into) · [Deutsch](DE-CSharp-Keyword-into) · [Français](FR-CSharp-Keyword-into) · [Italiano](IT-CSharp-Keyword-into) · [Español](ES-CSharp-Keyword-into) · [繁體中文](ZH-TW-CSharp-Keyword-into) · [日本語](JA-CSharp-Keyword-into) · [한국어](KO-CSharp-Keyword-into)

# C#: `into`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Продовжує запит після group/select або називає результат group join.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
using System.Linq;
int[] values = [1, 2, 3];
var result = from n in values group n by n % 2 into groups select groups.Count();
System.Console.WriteLine(string.Join(",", result));
```

Результат:

```text
2,1
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
group value by key into groupName ...
```

Запит зазвичай виконується відкладено під час перебору. ToArray/ToList фіксує результат у новій колекції.

## Приклад 1: базова форма

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        int[] values = [1, 2, 3, 4, 5];
        var query = from value in values
                    let parity = value % 2
                    group value by parity into grouped
                    where grouped.Any()
                    orderby grouped.Key ascending
                    select new { Key = grouped.Key, Total = grouped.Sum() };
        foreach (var item in query) Console.WriteLine($"{item.Key}:{item.Total}");
    }
}
```

## Приклад 2: інша практична форма

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        string[] names = ["ore", "oak", "wood"];
        var query = from name in names
                    group name by name[0] into grouped
                    orderby grouped.Key descending
                    select new { Letter = grouped.Key, Names = string.Join(",", grouped) };
        foreach (var item in query) Console.WriteLine($"{item.Letter}:{item.Names}");
    }
}
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/into).
