[Українська](CSharp-Keyword-nint) · [Русский](RU-CSharp-Keyword-nint) · [English](EN-CSharp-Keyword-nint) · [Deutsch](DE-CSharp-Keyword-nint) · [Français](FR-CSharp-Keyword-nint) · [Italiano](IT-CSharp-Keyword-nint) · [Español](ES-CSharp-Keyword-nint) · [繁體中文](ZH-TW-CSharp-Keyword-nint) · [日本語](JA-CSharp-Keyword-nint) · [한국어](KO-CSharp-Keyword-nint)

# C#: `nint`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

符号付き整数 マシン ポインタのサイズ。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
nint amount = 12;
System.Console.WriteLine(amount + 2);
```

結果:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
nint value = 120;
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
        nint first = 120;
        nint second = 2;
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
        nint[] values = [120, 2, 3];
        foreach (nint value in values) Console.WriteLine(value);
        Console.WriteLine(nint.MaxValue);
    }
}
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types)。
