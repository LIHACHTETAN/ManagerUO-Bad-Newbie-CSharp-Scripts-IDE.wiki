[Українська](CSharp-Directive-Nullable) · [Русский](RU-CSharp-Directive-Nullable) · [English](EN-CSharp-Directive-Nullable) · [Deutsch](DE-CSharp-Directive-Nullable) · [Français](FR-CSharp-Directive-Nullable) · [Italiano](IT-CSharp-Directive-Nullable) · [Español](ES-CSharp-Directive-Nullable) · [繁體中文](ZH-TW-CSharp-Directive-Nullable) · [日本語](JA-CSharp-Directive-Nullable) · [한국어](KO-CSharp-Directive-Nullable)

# Nullable-контекст

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Управляет nullable-аннотациями и nullable-предупреждениями. Не вставляет автоматические проверки null во время выполнения.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#nullable enable
string? name = null;
System.Console.WriteLine(name ?? "Unknown");
```

Результат:

```text
Unknown
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
#nullable enable / disable / restore / enable warnings / enable annotations
```

## Приклад 1

```csharp
#nullable enable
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
        string? name = null;
        Console.WriteLine(name ?? "Unknown");
    }
}
```

## Приклад 2

```csharp
#nullable enable annotations
#nullable enable warnings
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
        string? text = "ore";
        if (text is not null) Console.WriteLine(text.Length);
    }
}
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
