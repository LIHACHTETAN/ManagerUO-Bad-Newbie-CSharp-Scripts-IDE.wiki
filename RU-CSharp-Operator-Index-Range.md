[Українська](CSharp-Operator-Index-Range) · [Русский](RU-CSharp-Operator-Index-Range) · [English](EN-CSharp-Operator-Index-Range) · [Deutsch](DE-CSharp-Operator-Index-Range) · [Français](FR-CSharp-Operator-Index-Range) · [Italiano](IT-CSharp-Operator-Index-Range) · [Español](ES-CSharp-Operator-Index-Range) · [繁體中文](ZH-TW-CSharp-Operator-Index-Range) · [日本語](JA-CSharp-Operator-Index-Range) · [한국어](KO-CSharp-Operator-Index-Range)

# Индексы с конца и диапазоны

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

^1 обозначает последний элемент. Диапазон исключает правый предел; .. без границ означает весь поддерживаемый объект.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int[] values = [10, 20, 30];
System.Console.WriteLine(values[^1]);
System.Console.WriteLine(string.Join(",", values[..2]));
```

Результат:

```text
30
10,20
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
items[^1] / items[start..end]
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
        int[] values = [10, 20, 30, 40];
        Console.WriteLine(values[^1]);
        Console.WriteLine(string.Join(",", values[1..3]));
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
        string name = "archer";
        Console.WriteLine(name[..3]);
        Console.WriteLine(name[^2..]);
    }
}
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/member-access-operators#range-operator-).
