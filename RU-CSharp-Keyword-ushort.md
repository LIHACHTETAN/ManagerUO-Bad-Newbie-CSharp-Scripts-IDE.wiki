[Українська](CSharp-Keyword-ushort) · [Русский](RU-CSharp-Keyword-ushort) · [English](EN-CSharp-Keyword-ushort) · [Deutsch](DE-CSharp-Keyword-ushort) · [Français](FR-CSharp-Keyword-ushort) · [Italiano](IT-CSharp-Keyword-ushort) · [Español](ES-CSharp-Keyword-ushort) · [繁體中文](ZH-TW-CSharp-Keyword-ushort) · [日本語](JA-CSharp-Keyword-ushort) · [한국어](KO-CSharp-Keyword-ushort)

# C#: `ushort`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Беззнаковое 16-битовое целое число.

## Синтаксис

```csharp
ushort value = 120;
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
        ushort first = 120;
        ushort second = 2;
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
        ushort[] values = [120, 2, 3];
        foreach (ushort value in values) Console.WriteLine(value);
        Console.WriteLine(ushort.MaxValue);
    }
}
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
