[Українська](CSharp-Keyword-file) · [Русский](RU-CSharp-Keyword-file) · [English](EN-CSharp-Keyword-file) · [Deutsch](DE-CSharp-Keyword-file) · [Français](FR-CSharp-Keyword-file) · [Italiano](IT-CSharp-Keyword-file) · [Español](ES-CSharp-Keyword-file) · [繁體中文](ZH-TW-CSharp-Keyword-file) · [日本語](JA-CSharp-Keyword-file) · [한국어](KO-CSharp-Keyword-file)

# C#: `file`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Ограничивает видимость типа исходного исходного файла. Это модификатор верхнеуровневого типа, а не члена класса.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(Helper.Double(3));
file static class Helper { public static int Double(int x) => x * 2; }
```

Результат:

```text
6
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
file class Helper { ... }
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
        Console.WriteLine(Helper.Double(3));
    }
}
file static class Helper { public static int Double(int value) => value * 2; }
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
        Token value = new(7);
        Console.WriteLine(value.Value);
    }
}
file readonly record struct Token(int Value);
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/file).
