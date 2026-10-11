[Українська](CSharp-Keyword-implicit) · [Русский](RU-CSharp-Keyword-implicit) · [English](EN-CSharp-Keyword-implicit) · [Deutsch](DE-CSharp-Keyword-implicit) · [Français](FR-CSharp-Keyword-implicit) · [Italiano](IT-CSharp-Keyword-implicit) · [Español](ES-CSharp-Keyword-implicit) · [繁體中文](ZH-TW-CSharp-Keyword-implicit) · [日本語](JA-CSharp-Keyword-implicit) · [한국어](KO-CSharp-Keyword-implicit)

# C#: `implicit`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Оголошує користувацьке перетворення, яке компілятор може застосувати без явного cast.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
Count count = 7;
System.Console.WriteLine(count.Value);
readonly record struct Count(int Value)
{
    public static implicit operator Count(int value) => new(value);
}
```

Результат:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
public static implicit operator Target(Source value) => ...;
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
