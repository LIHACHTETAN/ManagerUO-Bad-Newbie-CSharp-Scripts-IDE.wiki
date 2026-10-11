[Українська](CSharp-Operator-Interpolation) · [Русский](RU-CSharp-Operator-Interpolation) · [English](EN-CSharp-Operator-Interpolation) · [Deutsch](DE-CSharp-Operator-Interpolation) · [Français](FR-CSharp-Operator-Interpolation) · [Italiano](IT-CSharp-Operator-Interpolation) · [Español](ES-CSharp-Operator-Interpolation) · [繁體中文](ZH-TW-CSharp-Operator-Interpolation) · [日本語](JA-CSharp-Operator-Interpolation) · [한국어](KO-CSharp-Operator-Interpolation)

# Рядкові форми

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Інтерполяція обчислює вставки у рядку; verbatim зберігає зворотні слеші; raw-літерал полегшує вкладені лапки та багаторядковий текст.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 3;
System.Console.WriteLine($"Count={count}");
```

Результат:

```text
Count=3
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
$"{value:format}" / @"text" / """text"""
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
        decimal amount = 12.5M;
        string text = $"Amount: {amount:F2}";
        Console.WriteLine(text);
        Console.WriteLine(@"C:\Scripts\Data");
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
        string json = """{"name":"ore","count":3}""";
        Console.WriteLine(json);
    }
}
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/string-interpolation).
