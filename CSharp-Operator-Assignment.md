[Українська](CSharp-Operator-Assignment) · [Русский](RU-CSharp-Operator-Assignment) · [English](EN-CSharp-Operator-Assignment) · [Deutsch](DE-CSharp-Operator-Assignment) · [Français](FR-CSharp-Operator-Assignment) · [Italiano](IT-CSharp-Operator-Assignment) · [Español](ES-CSharp-Operator-Assignment) · [繁體中文](ZH-TW-CSharp-Operator-Assignment) · [日本語](JA-CSharp-Operator-Assignment) · [한국어](KO-CSharp-Operator-Assignment)

# Присвоєння

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Зберігає значення у змінній або writable-члені. Складені форми застосовують операцію та записують результат, не дублюючи обчислення лівої частини.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 2;
count += 3;
System.Console.WriteLine(count);
```

Результат:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
value = expression / value += amount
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
        int value = 10;
        value += 5; value -= 2; value *= 3; value /= 2; value %= 7;
        Console.WriteLine(value);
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
        int mask = 0b0011;
        mask |= 0b0100; mask &= 0b0111; mask ^= 0b0001;
        mask <<= 2; mask >>= 1; mask >>>= 1;
        Console.WriteLine(mask);
    }
}
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/assignment-operator).
