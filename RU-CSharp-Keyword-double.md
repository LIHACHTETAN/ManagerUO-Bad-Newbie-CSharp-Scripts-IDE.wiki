[Українська](CSharp-Keyword-double) · [Русский](RU-CSharp-Keyword-double) · [English](EN-CSharp-Keyword-double) · [Deutsch](DE-CSharp-Keyword-double) · [Français](FR-CSharp-Keyword-double) · [Italiano](IT-CSharp-Keyword-double) · [Español](ES-CSharp-Keyword-double) · [繁體中文](ZH-TW-CSharp-Keyword-double) · [日本語](JA-CSharp-Keyword-double) · [한국어](KO-CSharp-Keyword-double)

# C#: `double`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

64-битовое двоичное число с подвижной запятой; приблизительная арифметика.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
double amount = 12.5D;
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
double value = 12.5D;
```

Тип переменной определяет диапазон и правила арифметики. Для проверки переполнения целых чисел используйте checked; для преобразования текста - TryParse.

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
        double first = 12.5D;
        double second = 2;
        Console.WriteLine(first + second);
    }
}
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
        double[] values = [12.5D, 2, 3];
        foreach (double value in values) Console.WriteLine(value);
        Console.WriteLine(double.MaxValue);
    }
}
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/floating-point-numeric-types).
