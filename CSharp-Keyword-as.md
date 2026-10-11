[Українська](CSharp-Keyword-as) · [Русский](RU-CSharp-Keyword-as) · [English](EN-CSharp-Keyword-as) · [Deutsch](DE-CSharp-Keyword-as) · [Français](FR-CSharp-Keyword-as) · [Italiano](IT-CSharp-Keyword-as) · [Español](ES-CSharp-Keyword-as) · [繁體中文](ZH-TW-CSharp-Keyword-as) · [日本語](JA-CSharp-Keyword-as) · [한국어](KO-CSharp-Keyword-as)

# C#: `as`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Намагається перетворити посилання або nullable-значення; повертає null, якщо перетворення не підходить.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
object value = "ore";
string? text = value as string;
System.Console.WriteLine(text ?? "Missing");
```

Результат:

```text
ore
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
value as Type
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
        object value = "ore";
        string? text = value as string;
        Console.WriteLine(text ?? "Missing");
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
        object value = 12;
        int? number = value as int?;
        Console.WriteLine(number.GetValueOrDefault());
    }
}
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/type-testing-and-cast#the-as-operator).
