[Українська](CSharp-Operator-Null-Coalescing) · [Русский](RU-CSharp-Operator-Null-Coalescing) · [English](EN-CSharp-Operator-Null-Coalescing) · [Deutsch](DE-CSharp-Operator-Null-Coalescing) · [Français](FR-CSharp-Operator-Null-Coalescing) · [Italiano](IT-CSharp-Operator-Null-Coalescing) · [Español](ES-CSharp-Operator-Null-Coalescing) · [繁體中文](ZH-TW-CSharp-Operator-Null-Coalescing) · [日本語](JA-CSharp-Operator-Null-Coalescing) · [한국어](KO-CSharp-Operator-Null-Coalescing)

# Значення при null

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

?? выбирает запасное значение только при null; ??= записывает его, только если левая часть еще null.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string? name = null;
name ??= "Player";
System.Console.WriteLine(name);
```

Результат:

```text
Player
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
value ?? fallback / value ??= fallback
```

## Приклад 1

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
        string? name = null;
        Console.WriteLine(name ?? "Unknown");
        name ??= "Archer";
        Console.WriteLine(name);
    }
}
```

## Приклад 2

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
        List<int>? values = null;
        (values ??= []).Add(3);
        Console.WriteLine(values.Count);
    }
}
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/null-coalescing-operator).
