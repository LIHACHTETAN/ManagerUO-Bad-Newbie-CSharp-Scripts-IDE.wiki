[Українська](CSharp-Keyword-object) · [Русский](RU-CSharp-Keyword-object) · [English](EN-CSharp-Keyword-object) · [Deutsch](DE-CSharp-Keyword-object) · [Français](FR-CSharp-Keyword-object) · [Italiano](IT-CSharp-Keyword-object) · [Español](ES-CSharp-Keyword-object) · [繁體中文](ZH-TW-CSharp-Keyword-object) · [日本語](JA-CSharp-Keyword-object) · [한국어](KO-CSharp-Keyword-object)

# C#: `object`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Базовый тип объектов .NET. Значение value type при присвоении object упаковывается.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
object value = 7;
if (value is int number) System.Console.WriteLine(number + 1);
```

Результат:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
object value = 42;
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
        object value = 42;
        if (value is int number) Console.WriteLine(number + 1);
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
        object[] values = ["ore", 12, true];
        foreach (object value in values) Console.WriteLine(value.GetType().Name);
    }
}
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/reference-types).
