[Українська](CSharp-Keyword-scoped) · [Русский](RU-CSharp-Keyword-scoped) · [English](EN-CSharp-Keyword-scoped) · [Deutsch](DE-CSharp-Keyword-scoped) · [Français](FR-CSharp-Keyword-scoped) · [Italiano](IT-CSharp-Keyword-scoped) · [Español](ES-CSharp-Keyword-scoped) · [繁體中文](ZH-TW-CSharp-Keyword-scoped) · [日本語](JA-CSharp-Keyword-scoped) · [한국어](KO-CSharp-Keyword-scoped)

# C#: `scoped`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

スコープ付きは、参照または参照に似たパラメータ値の有効な有効期間を制限します。コンパイラは、設定された有効期間を超えてそのような参照が返されることを許可しません。修飾子はデータを不変にしません。スコープ付き参照により呼び出し元の値を変更できます。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
void Add(scoped ref int value) { value += 2; }
int count = 3;
Add(ref count);
System.Console.WriteLine(count);
```

結果:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
static int Sum(scoped ReadOnlySpan<int> values);
static void Add(scoped ref int value, int amount);
```

## スコープ付きパラメータの stackalloc からのデータの読み取り

```csharp
using System;

internal static class Program
{
    public static void Main()
    {
        ReadOnlySpan<int> readings = stackalloc int[] { 3, 5, 7 };
        Console.WriteLine(Sum(readings));
    }
    private static int Sum(scoped ReadOnlySpan<int> values)
    {
        int total = 0;
        foreach (int value in values) total += value;
        return total;
    }
}
```

結果：

```text
15
```

## 参照を返さずにスコープ付き参照を介して数値を変更する

```csharp
using System;

internal static class Program
{
    public static void Main()
    {
        int points = 10;
        Add(ref points, 4);
        Add(ref points, 6);
        Console.WriteLine(points);
    }
    private static void Add(scoped ref int value, int amount)
    {
        value += amount;
    }
}
```

結果：

```text
20
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/declarations#scoped-ref)。
