[Українська](CSharp-Directive-Error) · [Русский](RU-CSharp-Directive-Error) · [English](EN-CSharp-Directive-Error) · [Deutsch](DE-CSharp-Directive-Error) · [Français](FR-CSharp-Directive-Error) · [Italiano](IT-CSharp-Directive-Error) · [Español](ES-CSharp-Directive-Error) · [繁體中文](ZH-TW-CSharp-Directive-Error) · [日本語](JA-CSharp-Directive-Error) · [한국어](KO-CSharp-Directive-Error)

# Явная ошибка компиляции

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Останавливает компиляцию с авторской ошибкой, если директива принадлежит активной ветке. Примеры показывают условия умышленного отказа.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#define CONFIGURED
#if !CONFIGURED
#error Missing configuration
#endif
System.Console.WriteLine("Configured");
```

Этот пример компилируется: CONFIGURED определён, поэтому ветка с #error неактивна. Намеренно ошибочные примеры ниже остаются отмеченными.

Результат:

```text
Configured
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
#error message
```

Эти примеры намеренно не компилируются. После установки нужной конфигурации уберите ошибку или переместите ее в неактивную ветвь.

**Статус: преднамеренная ошибка компиляции.**

## Приклад 1

```csharp
#error Missing required configuration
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
        Console.WriteLine("Never reached");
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
        #if !CONFIGURED
        #error Define CONFIGURED before compiling
        #endif
        Console.WriteLine("Configured");
    }
}
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
