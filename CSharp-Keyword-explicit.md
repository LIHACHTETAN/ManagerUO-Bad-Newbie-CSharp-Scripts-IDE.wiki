[Українська](CSharp-Keyword-explicit) · [Русский](RU-CSharp-Keyword-explicit) · [English](EN-CSharp-Keyword-explicit) · [Deutsch](DE-CSharp-Keyword-explicit) · [Français](FR-CSharp-Keyword-explicit) · [Italiano](IT-CSharp-Keyword-explicit) · [Español](ES-CSharp-Keyword-explicit) · [繁體中文](ZH-TW-CSharp-Keyword-explicit) · [日本語](JA-CSharp-Keyword-explicit) · [한국어](KO-CSharp-Keyword-explicit)

# C#: `explicit`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Оголошує користувацьке перетворення, що вимагає явного cast; може втрачати дані або перевіряти вхід.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
Count count = (Count)7;
System.Console.WriteLine(count.Value);
readonly record struct Count(int Value)
{
    public static explicit operator Count(int value) => new(value);
}
```

Результат:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
public static explicit operator Target(Source value) => ...;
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
        Distance distance = 12;
        Console.WriteLine((int)distance);
    }
}
public readonly record struct Distance(int Value) { public static implicit operator Distance(int value) => new(value); public static explicit operator int(Distance value) => value.Value; }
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
        Label label = "ore";
        Console.WriteLine((string)label);
    }
}
public readonly record struct Label(string Text) { public static implicit operator Label(string text) => new(text); public static explicit operator string(Label label) => label.Text; }
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/user-defined-conversion-operators).
