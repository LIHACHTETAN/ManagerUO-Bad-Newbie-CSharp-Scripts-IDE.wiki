[Українська](CSharp-Keyword-extension) · [Русский](RU-CSharp-Keyword-extension) · [English](EN-CSharp-Keyword-extension) · [Deutsch](DE-CSharp-Keyword-extension) · [Français](FR-CSharp-Keyword-extension) · [Italiano](IT-CSharp-Keyword-extension) · [Español](ES-CSharp-Keyword-extension) · [繁體中文](ZH-TW-CSharp-Keyword-extension) · [日本語](JA-CSharp-Keyword-extension) · [한국어](KO-CSharp-Keyword-extension)

# C#: `extension`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

拡張ブロック (メソッド、プロパティ、および既存の型でサポートされるその他のメンバー) を宣言します。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine("ore".Size);
static class TextTools
{
    extension(string text) { public int Size => text.Length; }
}
```

結果:

```text
3
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
extension(Type receiver) { public ReturnType Member ... }
```

C# 14に拡張ブロックフォームを追加しました。このパラメータを使用した従来の拡張メソッドも引き続き有効です。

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
        Console.WriteLine("ore".Size);
    }
}
public static class TextTools { extension(string text) { public int Size => text.Length; } }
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
        Console.WriteLine((12).IsEven());
    }
}
public static class NumberTools { extension(int value) { public bool IsEven() => value % 2 == 0; } }
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/extension)。
