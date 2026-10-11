[Українська](CSharp-Keyword-not) · [Русский](RU-CSharp-Keyword-not) · [English](EN-CSharp-Keyword-not) · [Deutsch](DE-CSharp-Keyword-not) · [Français](FR-CSharp-Keyword-not) · [Italiano](IT-CSharp-Keyword-not) · [Español](ES-CSharp-Keyword-not) · [繁體中文](ZH-TW-CSharp-Keyword-not) · [日本語](JA-CSharp-Keyword-not) · [한국어](KO-CSharp-Keyword-not)

# C#: `not`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Отрицает соответствие образа. Имеет более высокий приоритет, чем and и or.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string? name = null;
System.Console.WriteLine(name is not null);
```

Результат:

```text
False
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
value is not pattern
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
        int value = 15;
        Console.WriteLine(value is > 10 and < 20);
        Console.WriteLine(value is 12 or 15);
        Console.WriteLine(value is not 0);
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
        string? text = "ore";
        Console.WriteLine(text is not null and { Length: > 1 });
        Console.WriteLine(text is "ore" or "wood");
    }
}
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/patterns#logical-patterns).
