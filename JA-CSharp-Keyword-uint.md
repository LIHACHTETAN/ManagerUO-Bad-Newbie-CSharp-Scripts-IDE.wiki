[Українська](CSharp-Keyword-uint) · [Русский](RU-CSharp-Keyword-uint) · [English](EN-CSharp-Keyword-uint) · [Deutsch](DE-CSharp-Keyword-uint) · [Français](FR-CSharp-Keyword-uint) · [Italiano](IT-CSharp-Keyword-uint) · [Español](ES-CSharp-Keyword-uint) · [繁體中文](ZH-TW-CSharp-Keyword-uint) · [日本語](JA-CSharp-Keyword-uint) · [한국어](KO-CSharp-Keyword-uint)

# C#: `uint`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

符号なし 32 ビット整数。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
uint amount = 12U;
System.Console.WriteLine(amount + 2);
```

結果:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
uint value = 120U;
```

変数の型によって、演算の範囲と規則が決まります。 To check the overflow of integers, use checked; for text conversion — TryParse.

## 例 1: 基本形式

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
        uint first = 120U;
        uint second = 2;
        Console.WriteLine(first + second);
    }
}
```

## 例 2: 別の実用的な形式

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
        uint[] values = [120U, 2, 3];
        foreach (uint value in values) Console.WriteLine(value);
        Console.WriteLine(uint.MaxValue);
    }
}
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types)。
