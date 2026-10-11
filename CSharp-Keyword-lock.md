[Українська](CSharp-Keyword-lock) · [Русский](RU-CSharp-Keyword-lock) · [English](EN-CSharp-Keyword-lock) · [Deutsch](DE-CSharp-Keyword-lock) · [Français](FR-CSharp-Keyword-lock) · [Italiano](IT-CSharp-Keyword-lock) · [Español](ES-CSharp-Keyword-lock) · [繁體中文](ZH-TW-CSharp-Keyword-lock) · [日本語](JA-CSharp-Keyword-lock) · [한국어](KO-CSharp-Keyword-lock)

# C#: `lock`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Виконує блок із взаємним виключенням для заданого об’єкта або System.Threading.Lock. Не дозволяє await у заблокованому блоці.

## Синтаксис

```csharp
lock (gate) { ... }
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
        object gate = new(); int counter = 0;
        Parallel.For(0, 20, _ => { lock (gate) { counter++; } });
        Console.WriteLine(counter);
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
        System.Threading.Lock gate = new();
        List<int> values = [];
        Parallel.For(0, 10, i => { lock (gate) { values.Add(i); } });
        Console.WriteLine(values.Count);
    }
}
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/lock).
