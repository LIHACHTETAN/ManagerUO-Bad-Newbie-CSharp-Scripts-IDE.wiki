[Українська](CSharp-Operator-Conditional) · [Русский](RU-CSharp-Operator-Conditional) · [English](EN-CSharp-Operator-Conditional) · [Deutsch](DE-CSharp-Operator-Conditional) · [Français](FR-CSharp-Operator-Conditional) · [Italiano](IT-CSharp-Operator-Conditional) · [Español](ES-CSharp-Operator-Conditional) · [繁體中文](ZH-TW-CSharp-Operator-Conditional) · [日本語](JA-CSharp-Operator-Conditional) · [한국어](KO-CSharp-Operator-Conditional)

# Умовний вираз

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Обчислює лише одну із двох гілок за bool-умовою та повертає її результат. Підтримує також conditional ref.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int health = 30;
string label = health < 50 ? "Low" : "Ready";
System.Console.WriteLine(label);
```

Результат:

```text
Low
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
condition ? whenTrue : whenFalse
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
        int health = 35;
        string action = health < 50 ? "Heal" : "Ready";
        Console.WriteLine(action);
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
        int left = 2, right = 5;
        ref int selected = ref (left > right ? ref left : ref right);
        selected++;
        Console.WriteLine($"{left}:{right}");
    }
}
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/conditional-operator).
