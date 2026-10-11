[Українська](CSharp-Keyword-ushort) · [Русский](RU-CSharp-Keyword-ushort) · [English](EN-CSharp-Keyword-ushort) · [Deutsch](DE-CSharp-Keyword-ushort) · [Français](FR-CSharp-Keyword-ushort) · [Italiano](IT-CSharp-Keyword-ushort) · [Español](ES-CSharp-Keyword-ushort) · [繁體中文](ZH-TW-CSharp-Keyword-ushort) · [日本語](JA-CSharp-Keyword-ushort) · [한국어](KO-CSharp-Keyword-ushort)

# C#: `ushort`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

符号なし 16 ビット整数。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
ushort amount = 12;
System.Console.WriteLine(amount + 2);
```

結果:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
ushort value = 120;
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
        ushort first = 120;
        ushort second = 2;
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
        ushort[] values = [120, 2, 3];
        foreach (ushort value in values) Console.WriteLine(value);
        Console.WriteLine(ushort.MaxValue);
    }
}
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types)。
