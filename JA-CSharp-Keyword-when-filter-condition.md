[Українська](CSharp-Keyword-when-filter-condition) · [Русский](RU-CSharp-Keyword-when-filter-condition) · [English](EN-CSharp-Keyword-when-filter-condition) · [Deutsch](DE-CSharp-Keyword-when-filter-condition) · [Français](FR-CSharp-Keyword-when-filter-condition) · [Italiano](IT-CSharp-Keyword-when-filter-condition) · [Español](ES-CSharp-Keyword-when-filter-condition) · [繁體中文](ZH-TW-CSharp-Keyword-when-filter-condition) · [日本語](JA-CSharp-Keyword-when-filter-condition) · [한국어](KO-CSharp-Keyword-when-filter-condition)

# C#: `when` はフィルター条件です

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

キャッチ例外をフィルタリングするか、パターン マッチング ブランチに条件を追加します。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
try { throw new System.Exception("sample"); }
catch (System.Exception error) when (error.Message == "sample")
{
    System.Console.WriteLine("Matched");
}
```

結果:

```text
Matched
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
catch (Exception e) when (condition) / case pattern when condition:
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
        try { throw new ArgumentException("sample", "count"); }
        catch (ArgumentException error) when (error.ParamName == "count") { Console.WriteLine("Handled count"); }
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
        object value = 20;
        switch (value) { case int number when number > 10: Console.WriteLine("Large"); break; case int: Console.WriteLine("Small"); break; }
    }
}
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/when)。
