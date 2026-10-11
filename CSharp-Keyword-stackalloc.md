[Українська](CSharp-Keyword-stackalloc) · [Русский](RU-CSharp-Keyword-stackalloc) · [English](EN-CSharp-Keyword-stackalloc) · [Deutsch](DE-CSharp-Keyword-stackalloc) · [Français](FR-CSharp-Keyword-stackalloc) · [Italiano](IT-CSharp-Keyword-stackalloc) · [Español](ES-CSharp-Keyword-stackalloc) · [繁體中文](ZH-TW-CSharp-Keyword-stackalloc) · [日本語](JA-CSharp-Keyword-stackalloc) · [한국어](KO-CSharp-Keyword-stackalloc)

# C#: `stackalloc`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Виділяє буфер у стеку поточного виклику; дозволяє pointer або Span-форму. Обсяг буфера має бути обмеженим.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Span<int> values = stackalloc int[] { 2, 3 };
System.Console.WriteLine(values[0] + values[1]);
```

Результат:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
Span<int> values = stackalloc int[3];
```

У .csproj задайте <AllowUnsafeBlocks>true</AllowUnsafeBlocks>. Для managed-даних зазвичай простіше працювати через Span<T> без сирих покажчиків.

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
        unsafe { int* values = stackalloc int[2]; values[0] = 3; values[1] = 7; Console.WriteLine(values[0] + values[1]); Console.WriteLine(sizeof(int)); }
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
        Span<int> values = stackalloc int[3];
        values[0] = 2; values[1] = 4; values[2] = 8;
        int sum = 0; foreach (int value in values) sum += value;
        Console.WriteLine(sum);
    }
}
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/stackalloc).
