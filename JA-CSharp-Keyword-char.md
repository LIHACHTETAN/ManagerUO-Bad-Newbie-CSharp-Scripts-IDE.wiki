[Українська](CSharp-Keyword-char) · [Русский](RU-CSharp-Keyword-char) · [English](EN-CSharp-Keyword-char) · [Deutsch](DE-CSharp-Keyword-char) · [Français](FR-CSharp-Keyword-char) · [Italiano](IT-CSharp-Keyword-char) · [Español](ES-CSharp-Keyword-char) · [繁體中文](ZH-TW-CSharp-Keyword-char) · [日本語](JA-CSharp-Keyword-char) · [한국어](KO-CSharp-Keyword-char)

# C#: `char`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

1 つの 16 ビット コード要素 UTF ～ 16。シンボルは一重引用符で囲まれています。 1 つの Unicode 文字は複数の要素で構成されます。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
char letter = 'A';
System.Console.WriteLine((int)letter);
```

結果:

```text
65
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
char letter = 'A';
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
        char letter = 'A';
        Console.WriteLine(char.ToLowerInvariant(letter));
        Console.WriteLine((int)letter);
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
        char[] letters = ['a', '7', 'Я'];
        foreach (char letter in letters) Console.WriteLine($"{letter}: {char.IsLetter(letter)}");
    }
}
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/char)。
