[Українська](CSharp-Keyword-allows) · [Русский](RU-CSharp-Keyword-allows) · [English](EN-CSharp-Keyword-allows) · [Deutsch](DE-CSharp-Keyword-allows) · [Français](FR-CSharp-Keyword-allows) · [Italiano](IT-CSharp-Keyword-allows) · [Español](ES-CSharp-Keyword-allows) · [繁體中文](ZH-TW-CSharp-Keyword-allows) · [日本語](JA-CSharp-Keyword-allows) · [한국어](KO-CSharp-Keyword-allows)

# C#: `allows`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

allowed ref struct アンチ制限により、ref struct を引数としてジェネリック型またはメソッドに渡すことができます。各引数が ref 構造体である必要はありません。このような T を含むコードはリンク セーフティの規則に従う必要があり、ボクシングを実行できません。反制限は他の制限の後に書かれます。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
void Ignore<T>(T value) where T : allows ref struct { }
System.Span<int> values = stackalloc int[2];
Ignore(values);
System.Console.WriteLine(values.Length);
```

結果:

```text
2
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
static int Measure<T>(T value) where T : IMeasured, allows ref struct;
static void Reset<T>(scoped ref T value) where T : allows ref struct;
```

## ボックス化を行わない ref struct のインターフェイス コントラクト

```csharp
using System;

public interface IMeasured { int Length { get; } }
public readonly ref struct NumberView : IMeasured
{
    private readonly ReadOnlySpan<int> values;
    public NumberView(ReadOnlySpan<int> values) => this.values = values;
    public int Length => values.Length;
}
internal static class Program
{
    public static void Main()
    {
        ReadOnlySpan<int> values = stackalloc int[] { 4, 8, 15 };
        var view = new NumberView(values);
        Console.WriteLine(Measure(view));
    }
    private static int Measure<T>(T value) where T : IMeasured, allows ref struct
        => value.Length;
}
```

結果：

```text
3
```

## スパンと通常の数値のリセット機能 1 つ

```csharp
using System;

internal static class Program
{
    public static void Main()
    {
        Span<int> scratch = stackalloc int[] { 1, 2, 3 };
        int counter = 7;
        Reset(ref scratch);
        Reset(ref counter);
        Console.WriteLine($"Span length: {scratch.Length}; counter: {counter}");
    }
    private static void Reset<T>(scoped ref T value) where T : allows ref struct
        => value = default!;
}
```

結果：

```text
Span length: 0; counter: 0
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/where-generic-type-constraint)。
