[Українська](CSharp-Keyword-dynamic) · [Русский](RU-CSharp-Keyword-dynamic) · [English](EN-CSharp-Keyword-dynamic) · [Deutsch](DE-CSharp-Keyword-dynamic) · [Français](FR-CSharp-Keyword-dynamic) · [Italiano](IT-CSharp-Keyword-dynamic) · [Español](ES-CSharp-Keyword-dynamic) · [繁體中文](ZH-TW-CSharp-Keyword-dynamic) · [日本語](JA-CSharp-Keyword-dynamic) · [한국어](KO-CSharp-Keyword-dynamic)

# C#: `dynamic`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Откладывает выбор поддерживаемых операций для выполнения. Ошибки отсутствующих членов возникают при запуске.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
dynamic text = "ore";
System.Console.WriteLine(text.ToUpperInvariant());
```

Результат:

```text
ORE
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
dynamic value = expression;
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
        dynamic value = "ore";
        Console.WriteLine(value.ToUpperInvariant());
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
        dynamic value = new System.Dynamic.ExpandoObject();
        value.Name = "wood"; value.Count = 4;
        Console.WriteLine($"{value.Name}:{value.Count}");
    }
}
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/reference-types).
