[Українська](CSharp-Keyword-null) · [Русский](RU-CSharp-Keyword-null) · [English](EN-CSharp-Keyword-null) · [Deutsch](DE-CSharp-Keyword-null) · [Français](FR-CSharp-Keyword-null) · [Italiano](IT-CSharp-Keyword-null) · [Español](ES-CSharp-Keyword-null) · [繁體中文](ZH-TW-CSharp-Keyword-null) · [日本語](JA-CSharp-Keyword-null) · [한국어](KO-CSharp-Keyword-null)

# C#: `null`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Відсутнє посилання або відсутнє значення nullable-типу. Не є порожнім рядком або числом 0.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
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
string? text = null;
```

## Приклад 1: базова форма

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
        string? name = null;
        Console.WriteLine(name ?? "Unknown");
    }
}
```

## Приклад 2: інша практична форма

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
        int? amount = null;
        Console.WriteLine(amount.HasValue);
        amount = 5;
        Console.WriteLine(amount.GetValueOrDefault());
    }
}
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null).
