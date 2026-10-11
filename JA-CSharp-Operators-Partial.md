[Українська](CSharp-Operators-Partial) · [Русский](RU-CSharp-Operators-Partial) · [English](EN-CSharp-Operators-Partial) · [Deutsch](DE-CSharp-Operators-Partial) · [Français](FR-CSharp-Operators-Partial) · [Italiano](IT-CSharp-Operators-Partial) · [Español](ES-CSharp-Operators-Partial) · [繁體中文](ZH-TW-CSharp-Operators-Partial) · [日本語](JA-CSharp-Operators-Partial) · [한국어](KO-CSharp-Operators-Partial)

# 演算子のオーバーロードと部分型

[マニュアルC#](JA-CSharp-Language-Manual) · [例題UO](JA-Runtime-API-Alphabetical-Index)

ネイティブ型は、許可された演算子をオーバーロードし、変換を宣言し、比較を指定できます。このような操作には明確な意味がなければなりません。 `partial` は型宣言を 1 つのコンパイルに結合します。一部の部分はスタンドアロン プロジェクトとして自動的に実行されません。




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

```csharp
readonly record struct Amount(int Value)
{
    public static Amount operator +(Amount left, Amount right) => new(left.Value + right.Value);
}
Amount total = new Amount(2) + new Amount(3);
UO.Print(total.Value.ToString());
```

```csharp
partial class Counter
{
    public int Value { get; private set; }
}
partial class Counter
{
    public void Increment() => Value++;
}
var counter = new Counter();
counter.Increment();
UO.Print(counter.Value.ToString());
```

公式ドキュメント: [演算子のオーバーロードと部分型 - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/operator-overloading)。

