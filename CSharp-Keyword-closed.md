[Українська](CSharp-Keyword-closed) · [Русский](RU-CSharp-Keyword-closed) · [English](EN-CSharp-Keyword-closed) · [Deutsch](DE-CSharp-Keyword-closed) · [Français](FR-CSharp-Keyword-closed) · [Italiano](IT-CSharp-Keyword-closed) · [Español](ES-CSharp-Keyword-closed) · [繁體中文](ZH-TW-CSharp-Keyword-closed) · [日本語](JA-CSharp-Keyword-closed) · [한국어](KO-CSharp-Keyword-closed)

# C#: `closed`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Preview-модифікатор закритої ієрархії: безпосередні нащадки мають належати тій самій збірці. Компілятор може аналізувати повноту switch за такими нащадками.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
sealed class Finished { }
```

Цей короткий приклад використовує C# 14. Він не реалізує preview-конструкцію `closed`: вона тут не підтримується.

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
public closed class Base { ... }
```

Офіційний довідник відносить closed до C# 15. Поточний C# 14 / .NET 10 ці приклади не приймає: потрібні сумісний preview-компілятор і відповідна runtime-платформа. Це огляд майбутньої можливості, а не команда ввімкнення підтримки.

**Статус: preview; поточна конфігурація C# 14 / .NET 10 ці приклади не підтримує.**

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
        Status status = new Ready();
        Console.WriteLine(status switch { Ready => "ready", Busy => "busy" });
    }
}
public closed record Status;
public sealed record Ready : Status;
public sealed record Busy : Status;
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
        Shape shape = new Circle(3);
        Console.WriteLine(shape switch { Circle(var radius) => radius * radius, Box(var width) => width * width });
    }
}
public closed record Shape;
public sealed record Circle(int Radius) : Shape;
public sealed record Box(int Width) : Shape;
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/closed).
