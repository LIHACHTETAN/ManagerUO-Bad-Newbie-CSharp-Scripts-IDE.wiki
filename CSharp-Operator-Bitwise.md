[Українська](CSharp-Operator-Bitwise) · [Русский](RU-CSharp-Operator-Bitwise) · [English](EN-CSharp-Operator-Bitwise) · [Deutsch](DE-CSharp-Operator-Bitwise) · [Français](FR-CSharp-Operator-Bitwise) · [Italiano](IT-CSharp-Operator-Bitwise) · [Español](ES-CSharp-Operator-Bitwise) · [繁體中文](ZH-TW-CSharp-Operator-Bitwise) · [日本語](JA-CSharp-Operator-Bitwise) · [한국어](KO-CSharp-Operator-Bitwise)

# Біти та зсуви

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Обробляє біти цілих чисел. >> для signed значення зберігає знак; >>> виконує беззнаковий зсув із заповненням нулями.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int flags = 1 | 2;
System.Console.WriteLine(flags & 2);
```

Результат:

```text
2
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
mask & flag / value << count / value >>> count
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
        int flags = 0b0101;
        Console.WriteLine($"{flags & 0b0011}:{flags | 0b0010}:{flags ^ 0b0001}:{~flags}");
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
        int value = -8;
        Console.WriteLine($"{value << 1}:{value >> 1}:{value >>> 1}");
    }
}
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/bitwise-and-shift-operators).
