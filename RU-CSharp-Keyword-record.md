[Українська](CSharp-Keyword-record) · [Русский](RU-CSharp-Keyword-record) · [English](EN-CSharp-Keyword-record) · [Deutsch](DE-CSharp-Keyword-record) · [Français](FR-CSharp-Keyword-record) · [Italiano](IT-CSharp-Keyword-record) · [Español](ES-CSharp-Keyword-record) · [繁體中文](ZH-TW-CSharp-Keyword-record) · [日本語](JA-CSharp-Keyword-record) · [한국어](KO-CSharp-Keyword-record)

# C#: `record`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Объявляет тип со сгенерированным сравнением по значению, форматированию и поддержке with. record class - ссылочный; record struct - value type.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var first = new Item("ore");
var second = new Item("ore");
System.Console.WriteLine(first == second);
record Item(string Name);
```

Результат:

```text
True
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
record Person(string Name); / readonly record struct Point(int X, int Y);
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
        Person first = new("Archer");
        Person second = new("Archer");
        Console.WriteLine(first == second);
    }
}
public record Person(string Name);
```

## Пример 2: другая практическая форма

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
        Point start = new(2, 3);
        Point next = start with { X = 8 };
        Console.WriteLine($"{start} -> {next}");
    }
}
public readonly record struct Point(int X, int Y);
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/records).
