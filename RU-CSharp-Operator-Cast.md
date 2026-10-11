[Українська](CSharp-Operator-Cast) · [Русский](RU-CSharp-Operator-Cast) · [English](EN-CSharp-Operator-Cast) · [Deutsch](DE-CSharp-Operator-Cast) · [Français](FR-CSharp-Operator-Cast) · [Italiano](IT-CSharp-Operator-Cast) · [Español](ES-CSharp-Operator-Cast) · [繁體中文](ZH-TW-CSharp-Operator-Cast) · [日本語](JA-CSharp-Operator-Cast) · [한국어](KO-CSharp-Operator-Cast)

# Явне перетворення

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Запрашивает явное преобразование, в частности числовое, reference cast или пользовательский explicit operator. Невозможный reference cast бросает исключение.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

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

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/type-testing-and-cast#cast-expression).
