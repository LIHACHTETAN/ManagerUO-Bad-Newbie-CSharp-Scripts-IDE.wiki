[Українська](CSharp-Operator-Member-Access) · [Русский](RU-CSharp-Operator-Member-Access) · [English](EN-CSharp-Operator-Member-Access) · [Deutsch](DE-CSharp-Operator-Member-Access) · [Français](FR-CSharp-Operator-Member-Access) · [Italiano](IT-CSharp-Operator-Member-Access) · [Español](ES-CSharp-Operator-Member-Access) · [繁體中文](ZH-TW-CSharp-Operator-Member-Access) · [日本語](JA-CSharp-Operator-Member-Access) · [한국어](KO-CSharp-Operator-Member-Access)

# Члени, виклик та індексація

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Крапка обирає член, () викликає callable, [] читає елемент або індексатор. ?. і ?[] припиняють доступ при null.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string? name = null;
System.Console.WriteLine(name?.Length ?? 0);
```

Результат:

```text
0
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
value.Member / method(args) / items[index] / value?.Member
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
        string text = "ore";
        Console.WriteLine(text.ToUpperInvariant());
        Console.WriteLine(text[1]);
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
        string[]? names = null;
        Console.WriteLine(names?[0] ?? "Missing");
        string? text = "wood";
        Console.WriteLine(text?.Length);
    }
}
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/member-access-operators).
