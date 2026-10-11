[Українська](CSharp-Keyword-args) · [Русский](RU-CSharp-Keyword-args) · [English](EN-CSharp-Keyword-args) · [Deutsch](DE-CSharp-Keyword-args) · [Français](FR-CSharp-Keyword-args) · [Italiano](IT-CSharp-Keyword-args) · [Español](ES-CSharp-Keyword-args) · [繁體中文](ZH-TW-CSharp-Keyword-args) · [日本語](JA-CSharp-Keyword-args) · [한국어](KO-CSharp-Keyword-args)

# C#: `args`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Неявний string[] параметр верхньорівневої програми. У звичайному Main таке ім’я параметра є домовленістю, а не обов’язковим словом.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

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

## Приклад 2: інша практична форма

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

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/program-structure/top-level-statements#args).
