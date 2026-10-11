[Українська](CSharp-Operator-Comparison) · [Русский](RU-CSharp-Operator-Comparison) · [English](EN-CSharp-Operator-Comparison) · [Deutsch](DE-CSharp-Operator-Comparison) · [Français](FR-CSharp-Operator-Comparison) · [Italiano](IT-CSharp-Operator-Comparison) · [Español](ES-CSharp-Operator-Comparison) · [繁體中文](ZH-TW-CSharp-Operator-Comparison) · [日本語](JA-CSharp-Operator-Comparison) · [한국어](KO-CSharp-Operator-Comparison)

# Порівняння

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Порівнює порядок числових значень і повертає bool. Для типів користувача можуть бути оголошені оператори.

## Синтаксис

```csharp
left < right / left >= right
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
        int value = 12;
        Console.WriteLine($"{value < 15}:{value > 5}:{value <= 12}:{value >= 12}");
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
        decimal balance = 12.5M, price = 8M;
        Console.WriteLine(balance >= price ? "Enough" : "Missing");
    }
}
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/comparison-operators).
