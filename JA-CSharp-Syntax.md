[Українська](CSharp-Syntax) · [Русский](RU-CSharp-Syntax) · [English](EN-CSharp-Syntax) · [Deutsch](DE-CSharp-Syntax) · [Français](FR-CSharp-Syntax) · [Italiano](IT-CSharp-Syntax) · [Español](ES-CSharp-Syntax) · [繁體中文](ZH-TW-CSharp-Syntax) · [日本語](JA-CSharp-Syntax) · [한국어](KO-CSharp-Syntax)

# 構文、コメント、名前

[マニュアルC#](JA-CSharp-Language-Manual) · [例題UO](JA-Runtime-API-Alphabetical-Index)

名前では大文字と小文字が区別されます。`value` と `Value` は異なる識別子です。キーワードは、`@` を使用して名前として使用できます (例: `@event`)。通常、トークンはスペースで区切られ、`{ }` はブロックを定義します。コメント `//` は行末まで続き、`/* */` は複数行にまたがります。




<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
// A statement ends with a semicolon.
int count = 3;
System.Console.WriteLine(count);
```

結果:

```text
3
```

<!-- SIMPLE-CSharp-END -->

```csharp
// A short local report.
int @event = 1;
/* This block does not execute. */
UO.Print($"Event number: {@event}");
```

リテラルは、数値、文字列、文字、`true`、`false`、`null` を指定します。 Unicode は文字列と名前で使用できます。文字 `'A'` と文字列 `"A"` を混同しないでください。

```csharp
int graphic = 0x0EED;
int mask = 0b0011;
long large = 1_000_000L;
char letter = 'A';
bool ready = true;
UO.Print($"{graphic}, {mask}, {large}, {letter}, {ready}");
```

公式ドキュメント: [構文、コメント、名前 - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/tokens/)。

