[Українська](CSharp-Keyword-int) · [Русский](RU-CSharp-Keyword-int) · [English](EN-CSharp-Keyword-int) · [Deutsch](DE-CSharp-Keyword-int) · [Français](FR-CSharp-Keyword-int) · [Italiano](IT-CSharp-Keyword-int) · [Español](ES-CSharp-Keyword-int) · [繁體中文](ZH-TW-CSharp-Keyword-int) · [日本語](JA-CSharp-Keyword-int) · [한국어](KO-CSharp-Keyword-int)

# C#: `int`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Знакове 32-бітове ціле число; типовий вибір для лічильників.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int amount = 12;
System.Console.WriteLine(amount + 2);
```

Результат:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
int value = 120;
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
        int first = 120;
        int second = 2;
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
        int[] values = [120, 2, 3];
        foreach (int value in values) Console.WriteLine(value);
        Console.WriteLine(int.MaxValue);
    }
}
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
