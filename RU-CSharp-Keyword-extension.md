[Українська](CSharp-Keyword-extension) · [Русский](RU-CSharp-Keyword-extension) · [English](EN-CSharp-Keyword-extension) · [Deutsch](DE-CSharp-Keyword-extension) · [Français](FR-CSharp-Keyword-extension) · [Italiano](IT-CSharp-Keyword-extension) · [Español](ES-CSharp-Keyword-extension) · [繁體中文](ZH-TW-CSharp-Keyword-extension) · [日本語](JA-CSharp-Keyword-extension) · [한국어](KO-CSharp-Keyword-extension)

# C#: `extension`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Объявляет блок расширений: методы, свойства и другие поддерживаемые члены существующего типа.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine("ore".Size);
static class TextTools
{
    extension(string text) { public int Size => text.Length; }
}
```

Результат:

```text
3
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
extension(Type receiver) { public ReturnType Member ... }
```

Форма extension block добавлена ​​в C# 14. Классический метод расширения с этим параметром также остается действующим.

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
        Console.WriteLine("ore".Size);
    }
}
public static class TextTools { extension(string text) { public int Size => text.Length; } }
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
        Console.WriteLine((12).IsEven());
    }
}
public static class NumberTools { extension(int value) { public bool IsEven() => value % 2 == 0; } }
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/extension).
