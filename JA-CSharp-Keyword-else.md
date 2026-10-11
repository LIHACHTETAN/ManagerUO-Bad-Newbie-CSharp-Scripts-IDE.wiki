[Українська](CSharp-Keyword-else) · [Русский](RU-CSharp-Keyword-else) · [English](EN-CSharp-Keyword-else) · [Deutsch](DE-CSharp-Keyword-else) · [Français](FR-CSharp-Keyword-else) · [Italiano](IT-CSharp-Keyword-else) · [Español](ES-CSharp-Keyword-else) · [繁體中文](ZH-TW-CSharp-Keyword-else) · [日本語](JA-CSharp-Keyword-else) · [한국어](KO-CSharp-Keyword-else)

# C#: `else`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

前の if の false 結果に対する分岐を設定します。 else if は次のチェックを追加します。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int health = 80;
if (health < 50) System.Console.WriteLine("Low");
else System.Console.WriteLine("Ready");
```

結果:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
if (condition) { ... } else { ... }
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
        int health = 80;
        if (health < 50) Console.WriteLine("Heal"); else Console.WriteLine("Ready");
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
        int level = 2;
        if (level == 0) Console.WriteLine("None");
        else if (level == 1) Console.WriteLine("Low");
        else Console.WriteLine("High");
    }
}
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/selection-statements#the-if-statement)。
