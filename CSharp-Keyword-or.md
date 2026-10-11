[Українська](CSharp-Keyword-or) · [Русский](RU-CSharp-Keyword-or) · [English](EN-CSharp-Keyword-or) · [Deutsch](DE-CSharp-Keyword-or) · [Français](FR-CSharp-Keyword-or) · [Italiano](IT-CSharp-Keyword-or) · [Español](ES-CSharp-Keyword-or) · [繁體中文](ZH-TW-CSharp-Keyword-or) · [日本語](JA-CSharp-Keyword-or) · [한국어](KO-CSharp-Keyword-or)

# C#: `or`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Поєднує альтернативні образи. Це pattern-комбінатор, а не логічний оператор ||.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int value = 2;
System.Console.WriteLine(value is 1 or 2);
```

Результат:

```text
True
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
value is pattern1 or pattern2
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
        int value = 15;
        Console.WriteLine(value is > 10 and < 20);
        Console.WriteLine(value is 12 or 15);
        Console.WriteLine(value is not 0);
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
        string? text = "ore";
        Console.WriteLine(text is not null and { Length: > 1 });
        Console.WriteLine(text is "ore" or "wood");
    }
}
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/patterns#logical-patterns).
