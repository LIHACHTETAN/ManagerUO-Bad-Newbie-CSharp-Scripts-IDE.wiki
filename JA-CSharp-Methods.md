[Українська](CSharp-Methods) · [Русский](RU-CSharp-Methods) · [English](EN-CSharp-Methods) · [Deutsch](DE-CSharp-Methods) · [Français](FR-CSharp-Methods) · [Italiano](IT-CSharp-Methods) · [Español](ES-CSharp-Methods) · [繁體中文](ZH-TW-CSharp-Methods) · [日本語](JA-CSharp-Methods) · [한국어](KO-CSharp-Methods)

# メソッド、パラメータ、ローカル関数

[マニュアルC#](JA-CSharp-Language-Manual) · [例題UO](JA-Runtime-API-Alphabetical-Index)

このメソッドは、結果の型、名前、パラメーターを宣言します。 `void` は結果がないことを意味します。他のメソッドは、`return` を介して値を返します。オーバーロードはパラメーターが異なります。名前付きパラメータとオプションのパラメータは、特定のメソッド宣言を参照します。




<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int Double(int value) => value * 2;
System.Console.WriteLine(Double(4));
```

結果:

```text
8
```

<!-- SIMPLE-CSharp-END -->

```csharp
string MakeMessage(string name, int count = 1)
{
    return $"{name}: {count}";
}
UO.Print(MakeMessage(name: "Items", count: 3));
UO.Print(MakeMessage("Attempt"));
```

```csharp
int Total(params int[] numbers) => numbers.Sum();
int value = Total(2, 3, 4);
UO.Print(value.ToString());
```

通常のパラメータは変数の値を渡します。オブジェクトへの参照の場合、参照自体がコピーされます。 `ref` では呼び出しコードの変数の読み取りと変更が可能です。`out` では出力値の割り当てが必要で、`in` では読み取り専用リンクを介して引数を渡します。結果を返すこと、メソッドを呼び出すこと、およびその宣言を行うことは、異なるアクションです。

```csharp
void Increment(ref int number) => number++;
int current = 1;
Increment(ref current);
bool parsed = int.TryParse("42", out int result);
UO.Print($"Current={current}, parsed={parsed}, result={result}");
```

公式ドキュメント: [メソッド、パラメーター、およびローカル関数 - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/methods)。

