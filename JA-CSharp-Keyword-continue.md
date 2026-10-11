[Українська](CSharp-Keyword-continue) · [Русский](RU-CSharp-Keyword-continue) · [English](EN-CSharp-Keyword-continue) · [Deutsch](DE-CSharp-Keyword-continue) · [Français](FR-CSharp-Keyword-continue) · [Italiano](IT-CSharp-Keyword-continue) · [Español](ES-CSharp-Keyword-continue) · [繁體中文](ZH-TW-CSharp-Keyword-continue) · [日本語](JA-CSharp-Keyword-continue) · [한국어](KO-CSharp-Keyword-continue)

# C#: `continue`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

現在の反復の残りをスキップし、次の反復に進みます。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
for (int i = 0; i < 3; i++)
{
    if (i == 1) continue;
    System.Console.WriteLine(i);
}
```

結果:

```text
0
2
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
continue;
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
        for (int i = 0; i < 6; i++) { if (i % 2 == 0) continue; Console.WriteLine(i); }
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
        foreach (string name in new[] { "", "ore", " " }) { if (string.IsNullOrWhiteSpace(name)) continue; Console.WriteLine(name); }
    }
}
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/jump-statements#the-continue-statement)。
