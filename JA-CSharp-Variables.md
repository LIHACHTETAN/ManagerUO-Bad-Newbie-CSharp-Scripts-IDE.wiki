[Українська](CSharp-Variables) · [Русский](RU-CSharp-Variables) · [English](EN-CSharp-Variables) · [Deutsch](DE-CSharp-Variables) · [Français](FR-CSharp-Variables) · [Italiano](IT-CSharp-Variables) · [Español](ES-CSharp-Variables) · [繁體中文](ZH-TW-CSharp-Variables) · [日本語](JA-CSharp-Variables) · [한국어](KO-CSharp-Variables)

# 変数、定数、スコープ

[マニュアルC#](JA-CSharp-Language-Manual) · [例題UO](JA-Runtime-API-Alphabetical-Index)

変数は使用する前に宣言し、読み取る前に値を指定する必要があります。ローカル名はそのブロック内に表示されます。パラメータ - メソッド内。 `const` はコンパイル時の値を指定し、`readonly` はフィールドの割り当てをコンストラクターまたは宣言に制限します。

```csharp
const int MaximumAttempts = 3;
int completed = 0;
for (int attempt = 0; attempt < MaximumAttempts; attempt++)
{
    completed++;
}
UO.Print($"Completed: {completed}");
```

スクリプトでは、通常の変数と個別のクラス インスタンスが優先されます。静的フィールドは型によって所有されるため、キャッシュされたコンパイル済みスクリプトは実行間で静的フィールドを保持できます。特定の文字データには `static` を使用しないでください。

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
