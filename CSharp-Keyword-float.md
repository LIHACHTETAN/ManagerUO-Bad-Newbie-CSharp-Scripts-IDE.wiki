[Українська](CSharp-Keyword-float) · [Русский](RU-CSharp-Keyword-float) · [English](EN-CSharp-Keyword-float) · [Deutsch](DE-CSharp-Keyword-float) · [Français](FR-CSharp-Keyword-float) · [Italiano](IT-CSharp-Keyword-float) · [Español](ES-CSharp-Keyword-float) · [繁體中文](ZH-TW-CSharp-Keyword-float) · [日本語](JA-CSharp-Keyword-float) · [한국어](KO-CSharp-Keyword-float)

# C#: `float`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

32-бітове двійкове число з рухомою комою; приблизна арифметика.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
float amount = 12.5F;
var result = amount + 2;
System.Console.WriteLine(result.ToString(System.Globalization.CultureInfo.InvariantCulture));
```

Результат:

```text
14.5
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
float value = 12.5F;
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
        float first = 12.5F;
        float second = 2;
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
        float[] values = [12.5F, 2, 3];
        foreach (float value in values) Console.WriteLine(value);
        Console.WriteLine(float.MaxValue);
    }
}
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/floating-point-numeric-types).
