[Українська](CSharp-Keyword-var) · [Русский](RU-CSharp-Keyword-var) · [English](EN-CSharp-Keyword-var) · [Deutsch](DE-CSharp-Keyword-var) · [Français](FR-CSharp-Keyword-var) · [Italiano](IT-CSharp-Keyword-var) · [Español](ES-CSharp-Keyword-var) · [繁體中文](ZH-TW-CSharp-Keyword-var) · [日本語](JA-CSharp-Keyword-var) · [한국어](KO-CSharp-Keyword-var)

# C#: `var`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Просит компилятор вывести статический тип локальной переменной из ее инициализатора. Это не dynamic.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var count = 3;
System.Console.WriteLine(count.GetType().Name);
```

Результат:

```text
Int32
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
var value = expression;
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
        var number = 12;
        var name = "ore";
        Console.WriteLine($"{number.GetType().Name}:{name.GetType().Name}");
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
        var item = new { Name = "ore", Count = 3 };
        var list = new List<int> { 1, 2, 3 };
        Console.WriteLine($"{item.Name}:{list.Sum()}");
    }
}
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/declarations#implicitly-typed-local-variables).
