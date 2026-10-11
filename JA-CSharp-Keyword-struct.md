[Українська](CSharp-Keyword-struct) · [Русский](RU-CSharp-Keyword-struct) · [English](EN-CSharp-Keyword-struct) · [Deutsch](DE-CSharp-Keyword-struct) · [Français](FR-CSharp-Keyword-struct) · [Italiano](IT-CSharp-Keyword-struct) · [Español](ES-CSharp-Keyword-struct) · [繁體中文](ZH-TW-CSharp-Keyword-struct) · [日本語](JA-CSharp-Keyword-struct) · [한국어](KO-CSharp-Keyword-struct)

# C#: `struct`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

値 type を宣言: 代入により値がコピーされます。小さな不変構造は、座標と結果に便利です。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
Point original = new() { X = 2 };
Point copy = original;
copy.X = 9;
System.Console.WriteLine($"{original.X}:{copy.X}");
struct Point { public int X; }
```

結果:

```text
2:9
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
struct Name { ... } / readonly struct Name { ... }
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
        Point first = new(2, 3);
        Point copy = first;
        copy.X = 9;
        Console.WriteLine($"{first.X}:{copy.X}");
    }
}
public struct Point(int x, int y) { public int X = x; public int Y = y; }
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
        Position position = new(2, 4);
        Console.WriteLine(position.X + position.Y);
    }
}
public readonly struct Position(int x, int y) { public int X { get; } = x; public int Y { get; } = y; }
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/struct)。
