[Українська](CSharp-Directive-Define) · [Русский](RU-CSharp-Directive-Define) · [English](EN-CSharp-Directive-Define) · [Deutsch](DE-CSharp-Directive-Define) · [Français](FR-CSharp-Directive-Define) · [Italiano](IT-CSharp-Directive-Define) · [Español](ES-CSharp-Directive-Define) · [繁體中文](ZH-TW-CSharp-Directive-Define) · [日本語](JA-CSharp-Directive-Define) · [한국어](KO-CSharp-Directive-Define)

# Символы компиляции

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

#define объявляет локальный символ, #undef отменяет его. Директивы размещают перед первым обычным токеном файла.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#define REPORT
#undef REPORT
#if REPORT
System.Console.WriteLine("Enabled");
#else
System.Console.WriteLine("Disabled");
#endif
```

Результат:

```text
Disabled
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
#define NAME / #undef NAME
```

## Приклад 1

```csharp
#define REPORT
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
        #if REPORT
        Console.WriteLine("Report");
        #endif
    }
}
```

## Приклад 2

```csharp
#define REPORT
#undef REPORT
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
        #if REPORT
        Console.WriteLine("Report");
        #else
        Console.WriteLine("Disabled");
        #endif
    }
}
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
