[Українська](CSharp-Keyword-explicit) · [Русский](RU-CSharp-Keyword-explicit) · [English](EN-CSharp-Keyword-explicit) · [Deutsch](DE-CSharp-Keyword-explicit) · [Français](FR-CSharp-Keyword-explicit) · [Italiano](IT-CSharp-Keyword-explicit) · [Español](ES-CSharp-Keyword-explicit) · [繁體中文](ZH-TW-CSharp-Keyword-explicit) · [日本語](JA-CSharp-Keyword-explicit) · [한국어](KO-CSharp-Keyword-explicit)

# C#: `explicit`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

明示的なキャストを必要とするカスタム変換を宣言します。データが失われたり、ログインを確認したりする可能性があります。

## 構文

```csharp
public static explicit operator Target(Source value) => ...;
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
