[Українська](CSharp-Keyword-null) · [Русский](RU-CSharp-Keyword-null) · [English](EN-CSharp-Keyword-null) · [Deutsch](DE-CSharp-Keyword-null) · [Français](FR-CSharp-Keyword-null) · [Italiano](IT-CSharp-Keyword-null) · [Español](ES-CSharp-Keyword-null) · [繁體中文](ZH-TW-CSharp-Keyword-null) · [日本語](JA-CSharp-Keyword-null) · [한국어](KO-CSharp-Keyword-null)

# C#: `null`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

参照が欠落しているか、null 許容値が欠落しています。空の文字列または数値 0 ではありません。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string? name = null;
System.Console.WriteLine(name ?? "Unknown");
```

結果:

```text
Unknown
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
string? text = null;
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
        string? name = null;
        Console.WriteLine(name ?? "Unknown");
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
        int? amount = null;
        Console.WriteLine(amount.HasValue);
        amount = 5;
        Console.WriteLine(amount.GetValueOrDefault());
    }
}
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null)。
