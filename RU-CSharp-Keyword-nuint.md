[Українська](CSharp-Keyword-nuint) · [Русский](RU-CSharp-Keyword-nuint) · [English](EN-CSharp-Keyword-nuint) · [Deutsch](DE-CSharp-Keyword-nuint) · [Français](FR-CSharp-Keyword-nuint) · [Italiano](IT-CSharp-Keyword-nuint) · [Español](ES-CSharp-Keyword-nuint) · [繁體中文](ZH-TW-CSharp-Keyword-nuint) · [日本語](JA-CSharp-Keyword-nuint) · [한국어](KO-CSharp-Keyword-nuint)

# C#: `nuint`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Беззнаковое целое число размера машинного указателя.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
nuint amount = 12;
System.Console.WriteLine(amount + 2);
```

Результат:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
nuint value = 120;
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
        nuint first = 120;
        nuint second = 2;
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
        nuint[] values = [120, 2, 3];
        foreach (nuint value in values) Console.WriteLine(value);
        Console.WriteLine(nuint.MaxValue);
    }
}
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
