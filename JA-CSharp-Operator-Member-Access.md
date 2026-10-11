[Українська](CSharp-Operator-Member-Access) · [Русский](RU-CSharp-Operator-Member-Access) · [English](EN-CSharp-Operator-Member-Access) · [Deutsch](DE-CSharp-Operator-Member-Access) · [Français](FR-CSharp-Operator-Member-Access) · [Italiano](IT-CSharp-Operator-Member-Access) · [Español](ES-CSharp-Operator-Member-Access) · [繁體中文](ZH-TW-CSharp-Operator-Member-Access) · [日本語](JA-CSharp-Operator-Member-Access) · [한국어](KO-CSharp-Operator-Member-Access)

# メンバー、呼び出しとインデックス作成

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

ドットはメンバーを選択し、() は呼び出し可能オブジェクトを呼び出し、[] は要素またはインデクサーを読み取ります。 ?。および ?[] は null でアクセスを終了します。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string? name = null;
System.Console.WriteLine(name?.Length ?? 0);
```

結果:

```text
0
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
value.Member / method(args) / items[index] / value?.Member
```

## 例 1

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
        string text = "ore";
        Console.WriteLine(text.ToUpperInvariant());
        Console.WriteLine(text[1]);
    }
}
```

## 例 2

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
        string[]? names = null;
        Console.WriteLine(names?[0] ?? "Missing");
        string? text = "wood";
        Console.WriteLine(text?.Length);
    }
}
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/member-access-operators)。
