[Українська](CSharp-Strings) · [Русский](RU-CSharp-Strings) · [English](EN-CSharp-Strings) · [Deutsch](DE-CSharp-Strings) · [Français](FR-CSharp-Strings) · [Italiano](IT-CSharp-Strings) · [Español](ES-CSharp-Strings) · [繁體中文](ZH-TW-CSharp-Strings) · [日本語](JA-CSharp-Strings) · [한국어](KO-CSharp-Strings)

# Zeichenfolgen, Formatierungen und reguläre Ausdrücke

[Handbuch C#](DE-CSharp-Language-Manual) · [Beispiele UO](DE-Runtime-API-Alphabetical-Index)

Zeichenfolgen sind unveränderlich. Eine reguläre Zeichenfolge verwendet Escape-Sequenzen, eine wörtliche Zeichenfolge `@"..."` behält Backslashes bei, eine interpolierte Zeichenfolge `$"..."` ersetzt Ausdrücke, eine unformatierte Zeichenfolge verwendet mehrere Anführungszeichen für mehrzeiligen Text. Die Zahlenformatierung hängt vom ausgewählten Zuschnitt ab.




<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string name = "ore";
System.Console.WriteLine(name.ToUpperInvariant());
System.Console.WriteLine($"Length={name.Length}");
```

Ergebnis:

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

Um großen Text anzusammeln, verwenden Sie `StringBuilder`. Wählen Sie für Vergleiche explizit `StringComparison` oder `StringComparer` aus. `char` stellt nicht immer das gesamte für den Benutzer sichtbare Zeichen dar; Berücksichtigen Sie bei der Verarbeitung von Unicode `Rune` und Textelemente.

Offizielle Dokumentation: [Strings, Formatierung und reguläre Ausdrücke – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/strings/).

