[Українська](CSharp-Keyword-ulong) · [Русский](RU-CSharp-Keyword-ulong) · [English](EN-CSharp-Keyword-ulong) · [Deutsch](DE-CSharp-Keyword-ulong) · [Français](FR-CSharp-Keyword-ulong) · [Italiano](IT-CSharp-Keyword-ulong) · [Español](ES-CSharp-Keyword-ulong) · [繁體中文](ZH-TW-CSharp-Keyword-ulong) · [日本語](JA-CSharp-Keyword-ulong) · [한국어](KO-CSharp-Keyword-ulong)

# C#: `ulong`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Беззнакове 64-бітове ціле число.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
ulong amount = 12UL;
System.Console.WriteLine(amount + 2);
```

Результат:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
ulong value = 120UL;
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
        ulong first = 120UL;
        ulong second = 2;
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
        ulong[] values = [120UL, 2, 3];
        foreach (ulong value in values) Console.WriteLine(value);
        Console.WriteLine(ulong.MaxValue);
    }
}
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
