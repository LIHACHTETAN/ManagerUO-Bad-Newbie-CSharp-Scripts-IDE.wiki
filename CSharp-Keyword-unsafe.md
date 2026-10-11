[Українська](CSharp-Keyword-unsafe) · [Русский](RU-CSharp-Keyword-unsafe) · [English](EN-CSharp-Keyword-unsafe) · [Deutsch](DE-CSharp-Keyword-unsafe) · [Français](FR-CSharp-Keyword-unsafe) · [Italiano](IT-CSharp-Keyword-unsafe) · [Español](ES-CSharp-Keyword-unsafe) · [繁體中文](ZH-TW-CSharp-Keyword-unsafe) · [日本語](JA-CSharp-Keyword-unsafe) · [한국어](KO-CSharp-Keyword-unsafe)

# C#: `unsafe`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Дозволяє pointer-синтаксис у визначеній області. Компіляція звичайного проєкту потребує AllowUnsafeBlocks.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
unsafe
{
    int value = 3;
    int* pointer = &value;
    *pointer = 7;
    System.Console.WriteLine(value);
}
```

У проєкті ввімкніть `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>`. Покажчик чинний лише в показаній області.

Результат:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
unsafe { Type* pointer = ...; }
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
        int[] values = [2, 4, 6];
        unsafe { fixed (int* pointer = values) { pointer[1] = 9; Console.WriteLine(*(pointer + 1)); Console.WriteLine(sizeof(long)); } }
        Console.WriteLine(values[1]);
    }
}
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/unsafe).
