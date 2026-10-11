[Українська](CSharp-Strings) · [Русский](RU-CSharp-Strings) · [English](EN-CSharp-Strings) · [Deutsch](DE-CSharp-Strings) · [Français](FR-CSharp-Strings) · [Italiano](IT-CSharp-Strings) · [Español](ES-CSharp-Strings) · [繁體中文](ZH-TW-CSharp-Strings) · [日本語](JA-CSharp-Strings) · [한국어](KO-CSharp-Strings)

# Strings, formatting and regular expressions

[Manual C#](EN-CSharp-Language-Manual) · [Examples UO](EN-Runtime-API-Alphabetical-Index)

Strings are immutable. A regular string uses escape sequences, a verbatim string `@"..."` preserves backslashes, an interpolated string `$"..."` substitutes expressions, a raw string uses multiple quotes for multiline text. Number formatting depends on the selected crop.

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

To accumulate large text, use `StringBuilder`. For comparisons, explicitly select `StringComparison` or `StringComparer`. `char` does not always represent the entire character visible to the user; Consider `Rune` and text elements when processing Unicode.

Official Documentation: [Strings, Formatting, and Regular Expressions - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/strings/).
