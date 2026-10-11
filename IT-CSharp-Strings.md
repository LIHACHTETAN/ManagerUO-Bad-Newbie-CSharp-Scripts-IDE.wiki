[Українська](CSharp-Strings) · [Русский](RU-CSharp-Strings) · [English](EN-CSharp-Strings) · [Deutsch](DE-CSharp-Strings) · [Français](FR-CSharp-Strings) · [Italiano](IT-CSharp-Strings) · [Español](ES-CSharp-Strings) · [繁體中文](ZH-TW-CSharp-Strings) · [日本語](JA-CSharp-Strings) · [한국어](KO-CSharp-Strings)

# Stringhe, formattazione ed espressioni regolari

[Manuale C#](IT-CSharp-Language-Manual) · [Esempi UO](IT-Runtime-API-Alphabetical-Index)

Le stringhe sono immutabili. Una stringa regolare utilizza sequenze di escape, una stringa letterale `@"..."` conserva le barre rovesciate, una stringa interpolata `$"..."` sostituisce le espressioni, una stringa grezza utilizza più virgolette per il testo su più righe. La formattazione del numero dipende dal ritaglio selezionato.




<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string name = "ore";
System.Console.WriteLine(name.ToUpperInvariant());
System.Console.WriteLine($"Length={name.Length}");
```

Risultato:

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

Per accumulare testo di grandi dimensioni, utilizzare `StringBuilder`. Per i confronti, selezionare esplicitamente `StringComparison` o `StringComparer`. `char` non rappresenta sempre l'intero carattere visibile all'utente; Considera `Rune` e gli elementi di testo durante l'elaborazione di Unicode.

Documentazione ufficiale: [Stringhe, formattazione ed espressioni regolari - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/strings/).

