[Українська](CSharp-Keyword-sizeof) · [Русский](RU-CSharp-Keyword-sizeof) · [English](EN-CSharp-Keyword-sizeof) · [Deutsch](DE-CSharp-Keyword-sizeof) · [Français](FR-CSharp-Keyword-sizeof) · [Italiano](IT-CSharp-Keyword-sizeof) · [Español](ES-CSharp-Keyword-sizeof) · [繁體中文](ZH-TW-CSharp-Keyword-sizeof) · [日本語](JA-CSharp-Keyword-sizeof) · [한국어](KO-CSharp-Keyword-sizeof)

# C#: `sizeof`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Повертає розмір unmanaged-типу в байтах. Для певних примітивів не потребує unsafe-контексту.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(sizeof(int));
```

Результат:

```text
4
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
sizeof(Type)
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

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/sizeof).
