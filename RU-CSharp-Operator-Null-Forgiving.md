[Українська](CSharp-Operator-Null-Forgiving) · [Русский](RU-CSharp-Operator-Null-Forgiving) · [English](EN-CSharp-Operator-Null-Forgiving) · [Deutsch](DE-CSharp-Operator-Null-Forgiving) · [Français](FR-CSharp-Operator-Null-Forgiving) · [Italiano](IT-CSharp-Operator-Null-Forgiving) · [Español](ES-CSharp-Operator-Null-Forgiving) · [繁體中文](ZH-TW-CSharp-Operator-Null-Forgiving) · [日本語](JA-CSharp-Operator-Null-Forgiving) · [한국어](KO-CSharp-Operator-Null-Forgiving)

# Подавление nullable-предупреждение

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Сообщает nullable-анализу, что выражение рассматривается как non-null. Не проверяет значение и не защищает от NullReferenceException.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string? name = "ore";
System.Console.WriteLine(name!.Length);
```

Результат:

```text
3
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
possiblyNull!.Member
```

## Приклад 1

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
        Console.WriteLine(text!.Length);
    }
}
```

## Приклад 2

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
        Dictionary<string, string> values = new() { ["name"] = "Archer" };
        values.TryGetValue("name", out string? name);
        Console.WriteLine(name!.ToUpperInvariant());
    }
}
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/null-forgiving).
