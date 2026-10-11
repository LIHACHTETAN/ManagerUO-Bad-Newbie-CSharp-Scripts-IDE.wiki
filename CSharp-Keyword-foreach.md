[Українська](CSharp-Keyword-foreach) · [Русский](RU-CSharp-Keyword-foreach) · [English](EN-CSharp-Keyword-foreach) · [Deutsch](DE-CSharp-Keyword-foreach) · [Français](FR-CSharp-Keyword-foreach) · [Italiano](IT-CSharp-Keyword-foreach) · [Español](ES-CSharp-Keyword-foreach) · [繁體中文](ZH-TW-CSharp-Keyword-foreach) · [日本語](JA-CSharp-Keyword-foreach) · [한국어](KO-CSharp-Keyword-foreach)

# C#: `foreach`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Перебирає елементи послідовності; await foreach читає асинхронну послідовність.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string[] names = ["ore", "wood"];
foreach (string name in names) System.Console.WriteLine(name);
```

Результат:

```text
ore
wood
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
foreach (var item in items) { ... }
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
        string[] names = ["ore", "wood"];
        foreach (string name in names) Console.WriteLine(name);
    }
}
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
        Dictionary<string, int> counts = new() { ["ore"] = 5, ["wood"] = 3 };
        foreach (var (name, count) in counts) Console.WriteLine($"{name}={count}");
    }
}
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/iteration-statements#the-foreach-statement).
