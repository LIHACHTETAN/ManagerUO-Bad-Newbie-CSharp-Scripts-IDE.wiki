[Українська](CSharp-Keyword-if) · [Русский](RU-CSharp-Keyword-if) · [English](EN-CSharp-Keyword-if) · [Deutsch](DE-CSharp-Keyword-if) · [Français](FR-CSharp-Keyword-if) · [Italiano](IT-CSharp-Keyword-if) · [Español](ES-CSharp-Keyword-if) · [繁體中文](ZH-TW-CSharp-Keyword-if) · [日本語](JA-CSharp-Keyword-if) · [한국어](KO-CSharp-Keyword-if)

# C#: `if`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

論理式がtrueと等しい場合にブロックを実行します。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int health = 30;
if (health < 50) System.Console.WriteLine("Low");
```

結果:

```text
Low
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
if (condition) { ... }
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
        int health = 35;
        if (health < 50) Console.WriteLine("Heal");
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
        string? name = "Archer";
        if (name is { Length: > 0 }) Console.WriteLine(name.ToUpperInvariant());
    }
}
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/selection-statements#the-if-statement)。
