[Українська](CSharp-Keyword-args) · [Русский](RU-CSharp-Keyword-args) · [English](EN-CSharp-Keyword-args) · [Deutsch](DE-CSharp-Keyword-args) · [Français](FR-CSharp-Keyword-args) · [Italiano](IT-CSharp-Keyword-args) · [Español](ES-CSharp-Keyword-args) · [繁體中文](ZH-TW-CSharp-Keyword-args) · [日本語](JA-CSharp-Keyword-args) · [한국어](KO-CSharp-Keyword-args)

# C#: `args`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Неявный string[] параметр верхнеуровневой программы. В обычном Main такое имя параметра является договоренностью, а не обязательным словом.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(args.Length == 0 ? "No arguments" : args[0]);
```

Результат:

```text
No arguments
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
string[] args / top-level args
```

## Приклад 1: базова форма

```csharp
using System; Console.WriteLine(args.Length > 0 ? args[0] : "No arguments");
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
        for (int i = 0; i < args.Length; i++) Console.WriteLine($"{i}:{args[i]}");
    }
}
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/program-structure/top-level-statements#args).
