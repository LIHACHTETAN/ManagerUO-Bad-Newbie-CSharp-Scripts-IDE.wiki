[Українська](CSharp-Keyword-const) · [Русский](RU-CSharp-Keyword-const) · [English](EN-CSharp-Keyword-const) · [Deutsch](DE-CSharp-Keyword-const) · [Français](FR-CSharp-Keyword-const) · [Italiano](IT-CSharp-Keyword-const) · [Español](ES-CSharp-Keyword-const) · [繁體中文](ZH-TW-CSharp-Keyword-const) · [日本語](JA-CSharp-Keyword-const) · [한국어](KO-CSharp-Keyword-const)

# C#: `const`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

コンパイル時に既知の値を宣言します。発表後も変更はありません。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
const int Limit = 3;
System.Console.WriteLine(Limit);
```

結果:

```text
3
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
const int Limit = 5;
```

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
        const int Limit = 3;
        for (int i = 0; i < Limit; i++) Console.WriteLine(i);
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
        Console.WriteLine(Defaults.Prefix + Defaults.Maximum);
    }
}
public static class Defaults { public const string Prefix = "Limit="; public const int Maximum = 10; }
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/const)。
