[Українська](CSharp-Strings) · [Русский](RU-CSharp-Strings) · [English](EN-CSharp-Strings) · [Deutsch](DE-CSharp-Strings) · [Français](FR-CSharp-Strings) · [Italiano](IT-CSharp-Strings) · [Español](ES-CSharp-Strings) · [繁體中文](ZH-TW-CSharp-Strings) · [日本語](JA-CSharp-Strings) · [한국어](KO-CSharp-Strings)

# 字串、格式和正規表示式

[手冊C#](ZH-TW-CSharp-Language-Manual) · [範例UO](ZH-TW-Runtime-API-Alphabetical-Index)

字串是不可變的。常規字串使用轉義序列，逐字字串 `@"..."` 保留反斜杠，內插字串 `$"..."` 替換表達式，原始字串對多行文字使用多個引號。數字格式取決於所選的裁剪。




<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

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

要累积大文本，请使用`StringBuilder`。為了比較，明確選擇`StringComparison`或`StringComparer`。 `char`并不总是代表用户可见的整个角色；处理 Unicode 时考虑`Rune` 和文本元素。

官方文件：[字串、格式和正規表示式 - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/strings/)。

