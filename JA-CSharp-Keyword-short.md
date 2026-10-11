[Українська](CSharp-Keyword-short) · [Русский](RU-CSharp-Keyword-short) · [English](EN-CSharp-Keyword-short) · [Deutsch](DE-CSharp-Keyword-short) · [Français](FR-CSharp-Keyword-short) · [Italiano](IT-CSharp-Keyword-short) · [Español](ES-CSharp-Keyword-short) · [繁體中文](ZH-TW-CSharp-Keyword-short) · [日本語](JA-CSharp-Keyword-short) · [한국어](KO-CSharp-Keyword-short)

# C#: `short`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

符号付き 16 ビット整数。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
short amount = 12;
System.Console.WriteLine(amount + 2);
```

結果:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
short value = 120;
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
        short first = 120;
        short second = 2;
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
        short[] values = [120, 2, 3];
        foreach (short value in values) Console.WriteLine(value);
        Console.WriteLine(short.MaxValue);
    }
}
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types)。
