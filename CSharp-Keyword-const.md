[Українська](CSharp-Keyword-const) · [Русский](RU-CSharp-Keyword-const) · [English](EN-CSharp-Keyword-const) · [Deutsch](DE-CSharp-Keyword-const) · [Français](FR-CSharp-Keyword-const) · [Italiano](IT-CSharp-Keyword-const) · [Español](ES-CSharp-Keyword-const) · [繁體中文](ZH-TW-CSharp-Keyword-const) · [日本語](JA-CSharp-Keyword-const) · [한국어](KO-CSharp-Keyword-const)

# C#: `const`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Оголошує значення, відоме під час компіляції; після оголошення його не змінюють.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
const int Limit = 3;
System.Console.WriteLine(Limit);
```

Результат:

```text
3
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
const int Limit = 5;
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
        const int Limit = 3;
        for (int i = 0; i < Limit; i++) Console.WriteLine(i);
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
        Console.WriteLine(Defaults.Prefix + Defaults.Maximum);
    }
}
public static class Defaults { public const string Prefix = "Limit="; public const int Maximum = 10; }
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/const).
