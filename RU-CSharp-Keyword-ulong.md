[Українська](CSharp-Keyword-ulong) · [Русский](RU-CSharp-Keyword-ulong) · [English](EN-CSharp-Keyword-ulong) · [Deutsch](DE-CSharp-Keyword-ulong) · [Français](FR-CSharp-Keyword-ulong) · [Italiano](IT-CSharp-Keyword-ulong) · [Español](ES-CSharp-Keyword-ulong) · [繁體中文](ZH-TW-CSharp-Keyword-ulong) · [日本語](JA-CSharp-Keyword-ulong) · [한국어](KO-CSharp-Keyword-ulong)

# C#: `ulong`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Беззнаковое 64-битовое целое число.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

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
        ulong first = 120UL;
        ulong second = 2;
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
        ulong[] values = [120UL, 2, 3];
        foreach (ulong value in values) Console.WriteLine(value);
        Console.WriteLine(ulong.MaxValue);
    }
}
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
