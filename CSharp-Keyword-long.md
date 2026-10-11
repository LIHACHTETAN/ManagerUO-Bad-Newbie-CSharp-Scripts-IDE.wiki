[Українська](CSharp-Keyword-long) · [Русский](RU-CSharp-Keyword-long) · [English](EN-CSharp-Keyword-long) · [Deutsch](DE-CSharp-Keyword-long) · [Français](FR-CSharp-Keyword-long) · [Italiano](IT-CSharp-Keyword-long) · [Español](ES-CSharp-Keyword-long) · [繁體中文](ZH-TW-CSharp-Keyword-long) · [日本語](JA-CSharp-Keyword-long) · [한국어](KO-CSharp-Keyword-long)

# C#: `long`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Знакове 64-бітове ціле число.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
long amount = 12L;
System.Console.WriteLine(amount + 2);
```

Результат:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
long value = 120L;
```

Тип змінної визначає діапазон і правила арифметики. Для перевірки переповнення цілих чисел використовуйте checked; для перетворення тексту — TryParse.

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
        long first = 120L;
        long second = 2;
        Console.WriteLine(first + second);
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
        long[] values = [120L, 2, 3];
        foreach (long value in values) Console.WriteLine(value);
        Console.WriteLine(long.MaxValue);
    }
}
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
