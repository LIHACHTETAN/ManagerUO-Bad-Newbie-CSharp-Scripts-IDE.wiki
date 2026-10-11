[Українська](CSharp-Operator-Cast) · [Русский](RU-CSharp-Operator-Cast) · [English](EN-CSharp-Operator-Cast) · [Deutsch](DE-CSharp-Operator-Cast) · [Français](FR-CSharp-Operator-Cast) · [Italiano](IT-CSharp-Operator-Cast) · [Español](ES-CSharp-Operator-Cast) · [繁體中文](ZH-TW-CSharp-Operator-Cast) · [日本語](JA-CSharp-Operator-Cast) · [한국어](KO-CSharp-Operator-Cast)

# Явне перетворення

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Запитує явне перетворення, зокрема числове, reference cast або користувацький explicit operator. Неможливий reference cast кидає виняток.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
double value = 3.9;
System.Console.WriteLine((int)value);
```

Результат:

```text
3
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
(TargetType)value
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
        double value = 12.75;
        int whole = (int)value;
        Console.WriteLine(whole);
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
        object value = "ore";
        string name = (string)value;
        Console.WriteLine(name.Length);
    }
}
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/type-testing-and-cast#cast-expression).
