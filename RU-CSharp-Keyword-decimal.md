[Українська](CSharp-Keyword-decimal) · [Русский](RU-CSharp-Keyword-decimal) · [English](EN-CSharp-Keyword-decimal) · [Deutsch](DE-CSharp-Keyword-decimal) · [Français](FR-CSharp-Keyword-decimal) · [Italiano](IT-CSharp-Keyword-decimal) · [Español](ES-CSharp-Keyword-decimal) · [繁體中文](ZH-TW-CSharp-Keyword-decimal) · [日本語](JA-CSharp-Keyword-decimal) · [한국어](KO-CSharp-Keyword-decimal)

# C#: `decimal`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Десяткове число для обчислень, де важливе десяткове представлення.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
decimal amount = 12.5M;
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
decimal value = 12.5M;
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
        decimal first = 12.5M;
        decimal second = 2;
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
        decimal[] values = [12.5M, 2, 3];
        foreach (decimal value in values) Console.WriteLine(value);
        Console.WriteLine(decimal.MaxValue);
    }
}
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/floating-point-numeric-types).
