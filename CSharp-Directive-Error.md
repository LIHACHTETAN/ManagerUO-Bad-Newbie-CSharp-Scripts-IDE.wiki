[Українська](CSharp-Directive-Error) · [Русский](RU-CSharp-Directive-Error) · [English](EN-CSharp-Directive-Error) · [Deutsch](DE-CSharp-Directive-Error) · [Français](FR-CSharp-Directive-Error) · [Italiano](IT-CSharp-Directive-Error) · [Español](ES-CSharp-Directive-Error) · [繁體中文](ZH-TW-CSharp-Directive-Error) · [日本語](JA-CSharp-Directive-Error) · [한국어](KO-CSharp-Directive-Error)

# Явна помилка компіляції

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Зупиняє компіляцію з авторською помилкою, якщо директива належить активній гілці. Приклади показують умови навмисної відмови.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#define CONFIGURED
#if !CONFIGURED
#error Missing configuration
#endif
System.Console.WriteLine("Configured");
```

Цей приклад компілюється: CONFIGURED визначено, тому гілка з #error неактивна. Навмисно помилкові приклади нижче залишаються позначеними.

Результат:

```text
Configured
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
#error message
```

Ці приклади навмисно не компілюються. Після задавання потрібної конфігурації приберіть помилку або перемістіть її в неактивну гілку.

**Статус: навмисна помилка компіляції.**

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

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
