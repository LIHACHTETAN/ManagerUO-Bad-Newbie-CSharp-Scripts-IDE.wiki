[Українська](CSharp-Keyword-string) · [Русский](RU-CSharp-Keyword-string) · [English](EN-CSharp-Keyword-string) · [Deutsch](DE-CSharp-Keyword-string) · [Français](FR-CSharp-Keyword-string) · [Italiano](IT-CSharp-Keyword-string) · [Español](ES-CSharp-Keyword-string) · [繁體中文](ZH-TW-CSharp-Keyword-string) · [日本語](JA-CSharp-Keyword-string) · [한국어](KO-CSharp-Keyword-string)

# C#: `string`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

コード要素UTF-16の不変シーケンス。文字列操作は新しい文字列を返します。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string name = "Player";
System.Console.WriteLine($"Hello, {name}!");
```

結果:

```text
Hello, Player!
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
string message = "Ready";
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
        string name = "Player";
        string message = $"Hello, {name}!";
        Console.WriteLine(message);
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
        string text = " ore, wood, food ";
        string[] parts = text.Split(',', StringSplitOptions.TrimEntries);
        Console.WriteLine(string.Join(" | ", parts));
    }
}
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/reference-types)。
