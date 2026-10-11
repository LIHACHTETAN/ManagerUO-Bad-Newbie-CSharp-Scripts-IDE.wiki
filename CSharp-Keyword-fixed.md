[Українська](CSharp-Keyword-fixed) · [Русский](RU-CSharp-Keyword-fixed) · [English](EN-CSharp-Keyword-fixed) · [Deutsch](DE-CSharp-Keyword-fixed) · [Français](FR-CSharp-Keyword-fixed) · [Italiano](IT-CSharp-Keyword-fixed) · [Español](ES-CSharp-Keyword-fixed) · [繁體中文](ZH-TW-CSharp-Keyword-fixed) · [日本語](JA-CSharp-Keyword-fixed) · [한국어](KO-CSharp-Keyword-fixed)

# C#: `fixed`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

На час блоку утримує managed-дані нерухомими для роботи через покажчик; fixed buffer — окреме оголошення поля структури.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int[] values = [3];
unsafe
{
    fixed (int* pointer = values) *pointer = 7;
}
System.Console.WriteLine(values[0]);
```

У проєкті ввімкніть `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>`. Покажчик чинний лише в показаній області.

Результат:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
fixed (Type* pointer = managedValue) { ... }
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
        string text = "ore";
        unsafe { fixed (char* pointer = text) Console.WriteLine(*pointer); }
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

## Приклад 3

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
        unsafe { Packet packet = default; packet.Bytes[0] = 7; Console.WriteLine(packet.Bytes[0]); }
    }
}
public unsafe struct Packet { public fixed byte Bytes[4]; }
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/fixed).
