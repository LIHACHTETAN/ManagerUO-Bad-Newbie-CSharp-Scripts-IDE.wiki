[Українська](CSharp-Keyword-short) · [Русский](RU-CSharp-Keyword-short) · [English](EN-CSharp-Keyword-short) · [Deutsch](DE-CSharp-Keyword-short) · [Français](FR-CSharp-Keyword-short) · [Italiano](IT-CSharp-Keyword-short) · [Español](ES-CSharp-Keyword-short) · [繁體中文](ZH-TW-CSharp-Keyword-short) · [日本語](JA-CSharp-Keyword-short) · [한국어](KO-CSharp-Keyword-short)

# C#: `short`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Знаковое 16-битовое целое число.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
short amount = 12;
System.Console.WriteLine(amount + 2);
```

Результат:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
short value = 120;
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
        short first = 120;
        short second = 2;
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
        short[] values = [120, 2, 3];
        foreach (short value in values) Console.WriteLine(value);
        Console.WriteLine(short.MaxValue);
    }
}
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
