[Українська](CSharp-Keyword-is) · [Русский](RU-CSharp-Keyword-is) · [English](EN-CSharp-Keyword-is) · [Deutsch](DE-CSharp-Keyword-is) · [Français](FR-CSharp-Keyword-is) · [Italiano](IT-CSharp-Keyword-is) · [Español](ES-CSharp-Keyword-is) · [繁體中文](ZH-TW-CSharp-Keyword-is) · [日本語](JA-CSharp-Keyword-is) · [한국어](KO-CSharp-Keyword-is)

# C#: `is`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Перевіряє тип або образ значення та може прив’язати відповідні частини до змінних.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
object value = 7;
if (value is int number) System.Console.WriteLine(number + 1);
```

Результат:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
value is Type variable / value is pattern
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
        object value = 12;
        if (value is int number) Console.WriteLine(number + 1);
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
        int[] values = [1, 2, 3];
        Console.WriteLine(values is [1, .., 3]);
    }
}
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/is).
