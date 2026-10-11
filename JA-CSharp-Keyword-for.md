[Українська](CSharp-Keyword-for) · [Русский](RU-CSharp-Keyword-for) · [English](EN-CSharp-Keyword-for) · [Deutsch](DE-CSharp-Keyword-for) · [Français](FR-CSharp-Keyword-for) · [Italiano](IT-CSharp-Keyword-for) · [Español](ES-CSharp-Keyword-for) · [繁體中文](ZH-TW-CSharp-Keyword-for) · [日本語](JA-CSharp-Keyword-for) · [한국어](KO-CSharp-Keyword-for)

# C#: `for`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

初期アクション、条件、および各反復後のアクションを含むループ。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
for (int i = 0; i < 3; i++)
    System.Console.WriteLine(i);
```

結果:

```text
0
1
2
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
for (int i = 0; i < count; i++) { ... }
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
        for (int i = 0; i < 3; i++) Console.WriteLine(i);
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
        int[] values = [4, 8, 12];
        for (int i = values.Length - 1; i >= 0; i--) Console.WriteLine(values[i]);
    }
}
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/iteration-statements#the-for-statement)。
