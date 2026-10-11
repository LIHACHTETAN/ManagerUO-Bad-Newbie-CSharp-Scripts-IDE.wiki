[Українська](CSharp-Operator-Logical) · [Русский](RU-CSharp-Operator-Logical) · [English](EN-CSharp-Operator-Logical) · [Deutsch](DE-CSharp-Operator-Logical) · [Français](FR-CSharp-Operator-Logical) · [Italiano](IT-CSharp-Operator-Logical) · [Español](ES-CSharp-Operator-Logical) · [繁體中文](ZH-TW-CSharp-Operator-Logical) · [日本語](JA-CSharp-Operator-Logical) · [한국어](KO-CSharp-Operator-Logical)

# Логические операции

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

&& и || могут пропустить правую часть; & и | вычисляют обе. ! отрицает, ^проверяет разность логических значений.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
bool ready = true;
bool stopped = false;
System.Console.WriteLine(ready && !stopped);
```

Результат:

```text
True
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
!condition / left && right / left || right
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
        bool ready = true, blocked = false;
        Console.WriteLine($"{!blocked}:{ready && !blocked}:{ready || blocked}:{ready ^ blocked}");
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
        int calls = 0;
        bool Check() { calls++; return true; }
        bool shortResult = false && Check();
        bool fullResult = false & Check();
        Console.WriteLine($"{shortResult}:{fullResult}:{calls}");
    }
}
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/boolean-logical-operators).
