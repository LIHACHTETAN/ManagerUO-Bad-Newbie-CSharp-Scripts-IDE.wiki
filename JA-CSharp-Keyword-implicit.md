[Українська](CSharp-Keyword-implicit) · [Русский](RU-CSharp-Keyword-implicit) · [English](EN-CSharp-Keyword-implicit) · [Deutsch](DE-CSharp-Keyword-implicit) · [Français](FR-CSharp-Keyword-implicit) · [Italiano](IT-CSharp-Keyword-implicit) · [Español](ES-CSharp-Keyword-implicit) · [繁體中文](ZH-TW-CSharp-Keyword-implicit) · [日本語](JA-CSharp-Keyword-implicit) · [한국어](KO-CSharp-Keyword-implicit)

# C#: `implicit`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

コンパイラーが明示的なキャストなしで適用できるカスタム変換を宣言します。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
Count count = 7;
System.Console.WriteLine(count.Value);
readonly record struct Count(int Value)
{
    public static implicit operator Count(int value) => new(value);
}
```

結果:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
public static implicit operator Target(Source value) => ...;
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
        Distance distance = 12;
        Console.WriteLine((int)distance);
    }
}
public readonly record struct Distance(int Value) { public static implicit operator Distance(int value) => new(value); public static explicit operator int(Distance value) => value.Value; }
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
        Label label = "ore";
        Console.WriteLine((string)label);
    }
}
public readonly record struct Label(string Text) { public static implicit operator Label(string text) => new(text); public static explicit operator string(Label label) => label.Text; }
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/user-defined-conversion-operators)。
