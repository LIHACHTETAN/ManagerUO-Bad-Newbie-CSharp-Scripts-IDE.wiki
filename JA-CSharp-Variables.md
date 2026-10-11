[Українська](CSharp-Variables) · [Русский](RU-CSharp-Variables) · [English](EN-CSharp-Variables) · [Deutsch](DE-CSharp-Variables) · [Français](FR-CSharp-Variables) · [Italiano](IT-CSharp-Variables) · [Español](ES-CSharp-Variables) · [繁體中文](ZH-TW-CSharp-Variables) · [日本語](JA-CSharp-Variables) · [한국어](KO-CSharp-Variables)

# 変数、定数、スコープ

[マニュアルC#](JA-CSharp-Language-Manual) · [例題UO](JA-Runtime-API-Alphabetical-Index)

変数は使用する前に宣言し、読み取る前に値を指定する必要があります。ローカル名はそのブロック内に表示されます。パラメータ - メソッド内。 `const` はコンパイル時の値を指定し、`readonly` はフィールドの割り当てをコンストラクターまたは宣言に制限します。




<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 2;
count += 3;
const int Limit = 10;
System.Console.WriteLine($"{count}/{Limit}");
```

結果:

```text
5/10
```

<!-- SIMPLE-CSharp-END -->

```csharp
const int MaximumAttempts = 3;
int completed = 0;
for (int attempt = 0; attempt < MaximumAttempts; attempt++)
{
    completed++;
}
UO.Print($"Completed: {completed}");
```

静的フィールドは型に属し、1 回の実行中ではその型のインスタンス間で共有されます。`.csx`、`.cs`、`.csproj` の各実行はユーザー定義型とその静的フィールドを分離し、コンパイル結果のキャッシュは実行間でこれらのフィールドを保持しません。共有される .NET とホストのライブラリの静的データは共有されたままなので、特定のキャラクターのデータを保存しないでください。

```csharp
sealed class Options
{
    public readonly int Delay;
    public Options(int delay) => Delay = delay;
}

var options = new Options(100);
await WaitAsync(options.Delay);
```

公式ドキュメント: [変数、定数、およびスコープ - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/declarations)。

