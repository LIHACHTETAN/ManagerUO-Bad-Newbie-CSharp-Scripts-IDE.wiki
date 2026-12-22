[Українська](CSharp-14-Examples) · [Русский](RU-CSharp-14-Examples) · [English](EN-CSharp-14-Examples) · [Deutsch](DE-CSharp-14-Examples) · [Français](FR-CSharp-14-Examples) · [Italiano](IT-CSharp-14-Examples) · [Español](ES-CSharp-14-Examples) · [繁體中文](ZH-TW-CSharp-14-Examples) · [日本語](JA-CSharp-14-Examples) · [한국어](KO-CSharp-14-Examples)

# 例で学ぶ C# 14

[実践ガイド](JA-CSharp-Language-Manual) · [実践ガイド](JA-CSharp-Practical-Guide) · [ゲーム API](JA-Runtime-API-Alphabetical-Index)

各例は C# 14 と .NET 10 を対象にしています。コードブロックはそれぞれ独立した `.cs` ファイルに保存してください。SDK の更新後も特定の言語バージョンを使うには、SDK プロジェクトに `LangVersion` を指定します。スクリプトで使える構文は、エンジンに同梱されている Roslyn コンパイラで決まります。

- [拡張メンバー](JA-CSharp-14-Examples#extension-members)
- [?. による条件付き代入](JA-CSharp-14-Examples#conditional-assignment)
- [オープンジェネリック型に対する nameof](JA-CSharp-14-Examples#nameof-generics)
- [ReadOnlySpan の型推論](JA-CSharp-14-Examples#span-inference)
- [ラムダ式のパラメーター修飾子](JA-CSharp-14-Examples#lambda-parameters)
- [field を使うプロパティ](JA-CSharp-14-Examples#field-backed-properties)
- [部分コンストラクターとイベント](JA-CSharp-14-Examples#partial-members)
- [ユーザー定義の複合代入](JA-CSharp-14-Examples#compound-operators)
- [ファイルベースの SDK アプリ](JA-CSharp-14-Examples#file-based)

<a id="extension-members"></a>

## 拡張メンバー

`extension` ブロックで既存の型に計算プロパティやメソッドを追加できます。この例には空でない配列を渡します。型の状態を変更するには、その型が持つ API を使います。 [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#extension-members)

### 短い例

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(3.Twice);

public static class NumberExtensions
{
    extension(int value)
    {
        public int Twice => value * 2;
    }
}
```

出力

```text
6
```

### 実践例

```csharp
// PROJECT-EXAMPLE
using System;

Console.WriteLine(new[] { 4, 8, 12 }.Middle);

public static class Measurements
{
    extension(int[] values)
    {
        public int Middle => values[values.Length / 2];
    }
}
```

出力

```text
8
```

<a id="conditional-assignment"></a>

## ?. による条件付き代入

対象が存在しない可能性がある場合に使います。`null` のとき右辺は評価されません。対象の不在に対する処理やメッセージが必要なら明示的にチェックします。 [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#null-conditional-assignment)

### 短い例

```csharp
// PROJECT-EXAMPLE
Counter? counter = null;
counter?.Value = 9;
System.Console.WriteLine(counter?.Value ?? 0);

sealed class Counter
{
    public int Value { get; set; }
}
```

出力

```text
0
```

### 実践例

```csharp
// PROJECT-EXAMPLE
using System;

Counter? absent = null;
var present = new Counter();
int reads = 0;

absent?.Count = ++reads;
present?.Count += ++reads;
Console.WriteLine($"{reads}, {present?.Count}");

sealed class Counter
{
    public int Count { get; set; }
}
```

出力

```text
1, 1
```

<a id="nameof-generics"></a>

## オープンジェネリック型に対する nameof

リファクタリング時に名前と一緒に変更したいラベルには `nameof` を使います。型パラメーターが二つのオープン型では、`<,>` と書いて両方の引数を空にします。 [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#unbound-generic-types-and-nameof)

### 短い例

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(nameof(System.Collections.Generic.List<>));
```

出力

```text
List
```

### 実践例

```csharp
// PROJECT-EXAMPLE
using System;
using System.Collections.Generic;

Console.WriteLine(nameof(Dictionary<,>));
```

出力

```text
Dictionary
```

<a id="span-inference"></a>

## ReadOnlySpan の型推論

`ReadOnlySpan<T>` を受け取るジェネリックメソッドに、配列をコピーせずに渡せます。この例では `int[]` から `T` が推論されます。先頭要素を読むため、空でないデータを渡します。 [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#implicit-span-conversions)

### 短い例

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(First(new[] { 1 }));

static T First<T>(System.ReadOnlySpan<T> values) => values[0];
```

出力

```text
1
```

### 実践例

```csharp
// PROJECT-EXAMPLE
using System;

int[] offsets = [3, 7, 11];
Console.WriteLine(First(offsets));

static T First<T>(ReadOnlySpan<T> values) => values[0];
```

出力

```text
3
```

<a id="lambda-parameters"></a>

## ラムダ式のパラメーター修飾子

パラメーター型はデリゲートで決まります。`out` は明示されるので、ラムダ式が値を設定することが分かります。文脈から推論できない場合はデリゲートの型を宣言します。 [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#simple-lambda-parameters-with-modifiers)

### 短い例

```csharp
// PROJECT-EXAMPLE
Read read = (out value) => value = 5;
read(out int number);
System.Console.WriteLine(number);

delegate void Read(out int value);
```

出力

```text
5
```

### 実践例

```csharp
// PROJECT-EXAMPLE
using System;

Measure readWidth = (text, out width) =>
{
    width = text.Length;
    return width > 0;
};
if (readWidth("oak", out int width))
    Console.WriteLine(width);

delegate bool Measure(string text, out int width);
```

出力

```text
3
```

<a id="field-backed-properties"></a>

## field を使うプロパティ

setter で短い検証や正規化を行う場合は `field` を使えます。格納先のフィールドをコンパイラが作成します。複数の値にまたがるルールは、明示的なフィールドの方が読みやすい場合があります。 [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#the-field-keyword)

### 短い例

```csharp
// PROJECT-EXAMPLE
var counter = new Counter { Count = -2 };
System.Console.WriteLine(counter.Count);

sealed class Counter
{
    public int Count
    {
        get;
        set => field = System.Math.Max(0, value);
    }
}
```

出力

```text
0
```

### 実践例

```csharp
// PROJECT-EXAMPLE
using System;

var download = new Download { Progress = 140 };
Console.WriteLine(download.Progress);

sealed class Download
{
    public int Progress
    {
        get;
        set => field = Math.Clamp(value, 0, 100);
    }
}
```

出力

```text
100
```

<a id="partial-members"></a>

## 部分コンストラクターとイベント

コード生成などで型を複数の部分に分けるときに、宣言と実装を分離します。イベントの実装では `add` と `remove` を定義します。小さな型では通常のメンバーの方が単純です。 [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#more-partial-members)

### 短い例

```csharp
// PROJECT-EXAMPLE
_ = new Signal();

sealed partial class Signal
{
    public partial Signal();
}

sealed partial class Signal
{
    public partial Signal() => System.Console.WriteLine(1);
}
```

出力

```text
1
```

### 実践例

```csharp
// PROJECT-EXAMPLE
using System;

var meter = new Meter(7);
meter.Changed += () => Console.WriteLine(meter.Step);
meter.Raise();

sealed partial class Meter
{
    public partial Meter(int step);
    public partial event Action Changed;
    public int Step { get; }
}

sealed partial class Meter
{
    private Action? listeners;

    public partial Meter(int step) => Step = step;

    public partial event Action Changed
    {
        add => listeners += value;
        remove => listeners -= value;
    }

    public void Raise() => listeners?.Invoke();
}
```

出力

```text
7
```

<a id="compound-operators"></a>

## ユーザー定義の複合代入

インスタンスの `+=` は意図的に状態を変更する累積処理に使えます。処理の影響が分かりにくい場合は名前付きメソッドにします。呼び出し側から演算子の動作を予測できるようにします。 [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#user-defined-compound-assignment)

### 短い例

```csharp
// PROJECT-EXAMPLE
var sum = new Total();
sum += 2;
System.Console.WriteLine(sum.Value);

sealed class Total
{
    public int Value { get; private set; }
    public void operator +=(int number) => Value += number;
}
```

出力

```text
2
```

### 実践例

```csharp
// PROJECT-EXAMPLE
using System;

var total = new WorkingTotal();
total += 8;
Console.WriteLine(total.Value);

sealed class WorkingTotal
{
    public int Value { get; private set; }
    public void operator +=(int value) => Value += value;
}
```

出力

```text
8
```

<a id="file-based"></a>

## ファイルベースの SDK アプリ

小さなコンソールツールに使えます。コードを `Example.cs` に保存して `dotnet run --file Example.cs -- 12` を実行します。`#:property` は SDK ビルドを設定します。ゲームスクリプトは別の `.csx` フローで実行します。 [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/tutorials/file-based-programs)

### 短い例

```csharp
#:property PublishAot=false
// PROJECT-EXAMPLE
System.Console.WriteLine(4);
```

出力

```text
4
```

### 実践例

```csharp
#:property LangVersion=14.0
#:property PublishAot=false
// PROJECT-EXAMPLE
using System;

int cells = args.Length == 1 && int.TryParse(args[0], out int n) ? n : 4;
Console.WriteLine($"Cells: {cells}");
```

出力

```text
Cells: 12
```
