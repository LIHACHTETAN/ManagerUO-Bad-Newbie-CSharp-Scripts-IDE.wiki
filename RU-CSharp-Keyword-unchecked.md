[Українська](CSharp-Keyword-unchecked) · [Русский](RU-CSharp-Keyword-unchecked) · [English](EN-CSharp-Keyword-unchecked) · [Deutsch](DE-CSharp-Keyword-unchecked) · [Français](FR-CSharp-Keyword-unchecked) · [Italiano](IT-CSharp-Keyword-unchecked) · [Español](ES-CSharp-Keyword-unchecked) · [繁體中文](ZH-TW-CSharp-Keyword-unchecked) · [日本語](JA-CSharp-Keyword-unchecked) · [한국어](KO-CSharp-Keyword-unchecked)

# C#: `unchecked`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Выключает проверку соответствующих целочисленных переполнений; результат обрезается в диапазон типа.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int value = int.MaxValue;
System.Console.WriteLine(unchecked(value + 1));
```

Результат:

```text
-2147483648
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
unchecked(expression) / unchecked { ... }
```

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
        int maximum = int.MaxValue;
        try { Console.WriteLine(checked(maximum + 1)); } catch (OverflowException) { Console.WriteLine("Overflow"); }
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
        int maximum = int.MaxValue;
        int wrapped = unchecked(maximum + 1);
        Console.WriteLine(wrapped);
    }
}
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/checked-and-unchecked).
