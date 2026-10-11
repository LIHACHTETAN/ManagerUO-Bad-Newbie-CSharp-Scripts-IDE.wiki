[Українська](CSharp-Keyword-checked) · [Русский](RU-CSharp-Keyword-checked) · [English](EN-CSharp-Keyword-checked) · [Deutsch](DE-CSharp-Keyword-checked) · [Français](FR-CSharp-Keyword-checked) · [Italiano](IT-CSharp-Keyword-checked) · [Español](ES-CSharp-Keyword-checked) · [繁體中文](ZH-TW-CSharp-Keyword-checked) · [日本語](JA-CSharp-Keyword-checked) · [한국어](KO-CSharp-Keyword-checked)

# C#: `checked`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Включает проверку переполнения целочисленной арифметики и соответствующих преобразований в лексическом контексте.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int value = int.MaxValue;
try { System.Console.WriteLine(checked(value + 1)); }
catch (System.OverflowException) { System.Console.WriteLine("Overflow"); }
```

Результат:

```text
Overflow
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
checked(expression) / checked { ... }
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
