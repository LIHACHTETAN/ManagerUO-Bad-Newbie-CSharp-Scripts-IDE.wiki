[Українська](CSharp-Keyword-operator) · [Русский](RU-CSharp-Keyword-operator) · [English](EN-CSharp-Keyword-operator) · [Deutsch](DE-CSharp-Keyword-operator) · [Français](FR-CSharp-Keyword-operator) · [Italiano](IT-CSharp-Keyword-operator) · [Español](ES-CSharp-Keyword-operator) · [繁體中文](ZH-TW-CSharp-Keyword-operator) · [日本語](JA-CSharp-Keyword-operator) · [한국어](KO-CSharp-Keyword-operator)

# C#: `operator`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

カスタム タイプでサポートされる操作動作を指定します。パラメータの数と静的/インスタンス形式は演算子によって異なります。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var sum = new Count(2) + new Count(3);
System.Console.WriteLine(sum.Value);
readonly record struct Count(int Value)
{
    public static Count operator +(Count a, Count b) => new(a.Value + b.Value);
}
```

結果:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
public static Type operator +(Type left, Type right) => ...;
```

C# 14 にインスタンスメンバーとしての複合代入演算子とインスタンス ++/-- が追加されます。 ==/!= および対応する比較には、適切なペアごとの宣言が必要です。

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
        Amount total = new Amount(2) + new Amount(3);
        Console.WriteLine(total.Value);
    }
}
public readonly record struct Amount(int Value) { public static Amount operator +(Amount left, Amount right) => new(left.Value + right.Value); }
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
        Counter value = new();
        value += 5; value++;
        Console.WriteLine(value.Value);
    }
}
public class Counter { public int Value { get; private set; } public void operator +=(int amount) { Value += amount; } public void operator ++() { Value++; } }
```

## 例 3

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
        Flag value = new(true);
        if (value) Console.WriteLine("Enabled");
    }
}
public readonly record struct Flag(bool Enabled) { public static bool operator true(Flag value) => value.Enabled; public static bool operator false(Flag value) => !value.Enabled; }
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/operator-overloading)。
