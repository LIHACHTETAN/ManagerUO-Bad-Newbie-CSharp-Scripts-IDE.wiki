[Українська](CSharp-Keyword-finally) · [Русский](RU-CSharp-Keyword-finally) · [English](EN-CSharp-Keyword-finally) · [Deutsch](DE-CSharp-Keyword-finally) · [Français](FR-CSharp-Keyword-finally) · [Italiano](IT-CSharp-Keyword-finally) · [Español](ES-CSharp-Keyword-finally) · [繁體中文](ZH-TW-CSharp-Keyword-finally) · [日本語](JA-CSharp-Keyword-finally) · [한국어](KO-CSharp-Keyword-finally)

# C#: `finally`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Выполнение завершающих действий при выходе из try, в частности во время исключения. Не гарантируется при аварийном завершении процесса.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
try { System.Console.WriteLine("Work"); }
finally { System.Console.WriteLine("Cleanup"); }
```

Результат:

```text
Work
Cleanup
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
finally { ... }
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
        try { int number = int.Parse("invalid"); Console.WriteLine(number); }
        catch (FormatException error) { Console.WriteLine(error.Message); }
        finally { Console.WriteLine("Finished"); }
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
        try { Validation.Positive(-1); }
        catch (ArgumentOutOfRangeException error) when (error.ParamName == "value") { Console.WriteLine("Negative value"); }
        finally { Console.WriteLine("Cleanup"); }
    }
}
public static class Validation { public static void Positive(int value) { if (value < 0) throw new ArgumentOutOfRangeException(nameof(value)); } }
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/exception-handling-statements#the-try-finally-statement).
