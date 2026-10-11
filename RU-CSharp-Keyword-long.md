[Українська](CSharp-Keyword-long) · [Русский](RU-CSharp-Keyword-long) · [English](EN-CSharp-Keyword-long) · [Deutsch](DE-CSharp-Keyword-long) · [Français](FR-CSharp-Keyword-long) · [Italiano](IT-CSharp-Keyword-long) · [Español](ES-CSharp-Keyword-long) · [繁體中文](ZH-TW-CSharp-Keyword-long) · [日本語](JA-CSharp-Keyword-long) · [한국어](KO-CSharp-Keyword-long)

# C#: `long`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Знаковое 64-битовое целое число.

## Синтаксис

```csharp
long value = 120L;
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
        long first = 120L;
        long second = 2;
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
        long[] values = [120L, 2, 3];
        foreach (long value in values) Console.WriteLine(value);
        Console.WriteLine(long.MaxValue);
    }
}
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
