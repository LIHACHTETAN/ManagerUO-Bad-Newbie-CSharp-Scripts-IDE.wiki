[Українська](CSharp-Keyword-var) · [Русский](RU-CSharp-Keyword-var) · [English](EN-CSharp-Keyword-var) · [Deutsch](DE-CSharp-Keyword-var) · [Français](FR-CSharp-Keyword-var) · [Italiano](IT-CSharp-Keyword-var) · [Español](ES-CSharp-Keyword-var) · [繁體中文](ZH-TW-CSharp-Keyword-var) · [日本語](JA-CSharp-Keyword-var) · [한국어](KO-CSharp-Keyword-var)

# C#: `var`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

ローカル変数の静的型を初期化子から推測するようにコンパイラーに要求します。これは動的ではありません。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var count = 3;
System.Console.WriteLine(count.GetType().Name);
```

結果:

```text
Int32
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
var value = expression;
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
        var number = 12;
        var name = "ore";
        Console.WriteLine($"{number.GetType().Name}:{name.GetType().Name}");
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
        var item = new { Name = "ore", Count = 3 };
        var list = new List<int> { 1, 2, 3 };
        Console.WriteLine($"{item.Name}:{list.Sum()}");
    }
}
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/declarations#implicitly-typed-local-variables)。
