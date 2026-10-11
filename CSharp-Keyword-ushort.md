[Українська](CSharp-Keyword-ushort) · [Русский](RU-CSharp-Keyword-ushort) · [English](EN-CSharp-Keyword-ushort) · [Deutsch](DE-CSharp-Keyword-ushort) · [Français](FR-CSharp-Keyword-ushort) · [Italiano](IT-CSharp-Keyword-ushort) · [Español](ES-CSharp-Keyword-ushort) · [繁體中文](ZH-TW-CSharp-Keyword-ushort) · [日本語](JA-CSharp-Keyword-ushort) · [한국어](KO-CSharp-Keyword-ushort)

# C#: `ushort`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Беззнакове 16-бітове ціле число.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
ushort amount = 12;
System.Console.WriteLine(amount + 2);
```

Результат:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
ushort value = 120;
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
        ushort first = 120;
        ushort second = 2;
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
        ushort[] values = [120, 2, 3];
        foreach (ushort value in values) Console.WriteLine(value);
        Console.WriteLine(ushort.MaxValue);
    }
}
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
