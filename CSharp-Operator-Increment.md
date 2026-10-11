[Українська](CSharp-Operator-Increment) · [Русский](RU-CSharp-Operator-Increment) · [English](EN-CSharp-Operator-Increment) · [Deutsch](DE-CSharp-Operator-Increment) · [Français](FR-CSharp-Operator-Increment) · [Italiano](IT-CSharp-Operator-Increment) · [Español](ES-CSharp-Operator-Increment) · [繁體中文](ZH-TW-CSharp-Operator-Increment) · [日本語](JA-CSharp-Operator-Increment) · [한국어](KO-CSharp-Operator-Increment)

# Інкремент і декремент

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Префікс повертає нове значення; постфікс повертає попереднє. Обидві форми змінюють змінну.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 2;
System.Console.WriteLine(count++);
System.Console.WriteLine(++count);
```

Результат:

```text
2
4
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
++value / value++ / --value / value--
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
        int value = 2;
        Console.WriteLine(value++); Console.WriteLine(++value);
        Console.WriteLine(value--); Console.WriteLine(--value);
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
        int[] values = [10, 20, 30];
        int index = 0;
        while (index < values.Length) Console.WriteLine(values[index++]);
    }
}
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/arithmetic-operators).
