[Українська](CSharp-Keyword-with) · [Русский](RU-CSharp-Keyword-with) · [English](EN-CSharp-Keyword-with) · [Deutsch](DE-CSharp-Keyword-with) · [Français](FR-CSharp-Keyword-with) · [Italiano](IT-CSharp-Keyword-with) · [Español](ES-CSharp-Keyword-with) · [繁體中文](ZH-TW-CSharp-Keyword-with) · [日本語](JA-CSharp-Keyword-with) · [한국어](KO-CSharp-Keyword-with)

# C#: `with`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Створює змінену копію record, struct або анонімного об’єкта. Вкладені посилання копіюються поверхнево.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var original = new Item("ore", 1);
var copy = original with { Count = 3 };
System.Console.WriteLine($"{original.Count}:{copy.Count}");
record Item(string Name, int Count);
```

Результат:

```text
1:3
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
var changed = original with { Member = value };
```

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
        Person first = new("Archer", 2);
        Person next = first with { Level = 3 };
        Console.WriteLine($"{first.Level}:{next.Level}");
    }
}
public record Person(string Name, int Level);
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
        var first = new { Name = "Ore", Count = 5 };
        var next = first with { Count = 8 };
        Console.WriteLine($"{first.Count}:{next.Count}");
    }
}
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/with).
