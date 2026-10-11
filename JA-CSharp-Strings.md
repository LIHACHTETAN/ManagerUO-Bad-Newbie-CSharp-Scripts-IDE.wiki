[Українська](CSharp-Strings) · [Русский](RU-CSharp-Strings) · [English](EN-CSharp-Strings) · [Deutsch](DE-CSharp-Strings) · [Français](FR-CSharp-Strings) · [Italiano](IT-CSharp-Strings) · [Español](ES-CSharp-Strings) · [繁體中文](ZH-TW-CSharp-Strings) · [日本語](JA-CSharp-Strings) · [한국어](KO-CSharp-Strings)

# 文字列、書式設定、正規表現

[マニュアルC#](JA-CSharp-Language-Manual) · [例題UO](JA-Runtime-API-Alphabetical-Index)

文字列は不変です。通常の文字列はエスケープ シーケンスを使用し、逐語的文字列 `@"..."` はバックスラッシュを保持し、補間文字列 `$"..."` は式を置き換え、生の文字列は複数行のテキストに複数の引用符を使用します。数値の書式設定は、選択したクロップによって異なります。




<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string name = "ore";
System.Console.WriteLine(name.ToUpperInvariant());
System.Console.WriteLine($"Length={name.Length}");
```

結果:

```text
ORE
Length=3
```

<!-- SIMPLE-CSharp-END -->

```csharp
string path = @"C:\Games\UltimaOnline";
int amount = 12;
string message = $"Amount={amount:D3}";
UO.Print(message);
UO.Print(path);
```

```csharp
using System.Text.RegularExpressions;
string text = "HP: 42";
Match match = Regex.Match(text, @"\d+");
if (match.Success && int.TryParse(match.Value, out int hp))
{
    UO.Print(hp.ToString());
}
```

大きなテキストを蓄積するには、`StringBuilder` を使用します。比較するには、`StringComparison` または `StringComparer` を明示的に選択します。 `char` は、ユーザーに表示される文字全体を常に表すわけではありません。 Unicode を処理するときは、`Rune` とテキスト要素を考慮してください。

公式ドキュメント: [文字列、書式設定、および正規表現 - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/strings/)。

