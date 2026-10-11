[Українська](CSharp-Operator-Conditional) · [Русский](RU-CSharp-Operator-Conditional) · [English](EN-CSharp-Operator-Conditional) · [Deutsch](DE-CSharp-Operator-Conditional) · [Français](FR-CSharp-Operator-Conditional) · [Italiano](IT-CSharp-Operator-Conditional) · [Español](ES-CSharp-Operator-Conditional) · [繁體中文](ZH-TW-CSharp-Operator-Conditional) · [日本語](JA-CSharp-Operator-Conditional) · [한국어](KO-CSharp-Operator-Conditional)

# Умовний вираз

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Вычисляет только одну из двух ветвей по bool-условию и возвращает ее результат. Поддерживает также conditional ref.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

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

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/conditional-operator).
