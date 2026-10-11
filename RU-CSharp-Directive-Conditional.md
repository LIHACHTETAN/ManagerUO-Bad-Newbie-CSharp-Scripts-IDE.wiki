[Українська](CSharp-Directive-Conditional) · [Русский](RU-CSharp-Directive-Conditional) · [English](EN-CSharp-Directive-Conditional) · [Deutsch](DE-CSharp-Directive-Conditional) · [Français](FR-CSharp-Directive-Conditional) · [Italiano](IT-CSharp-Directive-Conditional) · [Español](ES-CSharp-Directive-Conditional) · [繁體中文](ZH-TW-CSharp-Directive-Conditional) · [日本語](JA-CSharp-Directive-Conditional) · [한국어](KO-CSharp-Directive-Conditional)

# Условная компиляция

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Выбор части исходного кода при компиляции по символам, а не по runtime-переменным.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#define REPORT
#if REPORT
System.Console.WriteLine("Enabled");
#else
System.Console.WriteLine("Disabled");
#endif
```

Результат:

```text
Enabled
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
#if FEATURE
// code
#elif OTHER
// other code
#else
// fallback
#endif
```

## Приклад 1

```csharp
#define FEATURE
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
        #if FEATURE
        Console.WriteLine("Feature enabled");
        #else
        Console.WriteLine("Fallback");
        #endif
    }
}
```

## Приклад 2

```csharp
#define SECOND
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
        #if FIRST
        Console.WriteLine("First");
        #elif SECOND
        Console.WriteLine("Second");
        #else
        Console.WriteLine("Neither");
        #endif
    }
}
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
