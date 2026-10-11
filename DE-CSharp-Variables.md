[Українська](CSharp-Variables) · [Русский](RU-CSharp-Variables) · [English](EN-CSharp-Variables) · [Deutsch](DE-CSharp-Variables) · [Français](FR-CSharp-Variables) · [Italiano](IT-CSharp-Variables) · [Español](ES-CSharp-Variables) · [繁體中文](ZH-TW-CSharp-Variables) · [日本語](JA-CSharp-Variables) · [한국어](KO-CSharp-Variables)

# Variablen, Konstanten und Geltungsbereich

[Handbuch C#](DE-CSharp-Language-Manual) · [Beispiele UO](DE-Runtime-API-Alphabetical-Index)

Eine Variable muss vor ihrer Verwendung deklariert werden und vor dem Lesen mit einem Wert versehen werden. Der lokale Name ist innerhalb seines Blocks sichtbar; Parameter – innerhalb der Methode. `const` gibt einen Wert zur Kompilierungszeit an, `readonly` begrenzt die Feldzuweisung auf einen Konstruktor oder eine Deklaration.




<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 2;
count += 3;
const int Limit = 10;
System.Console.WriteLine($"{count}/{Limit}");
```

Ergebnis:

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

Ein statisches Feld gehört zum Typ und wird innerhalb einer Ausführung von dessen Instanzen gemeinsam verwendet. Jeder Start von `.csx`, `.cs` oder `.csproj` isoliert benutzerdefinierte Typen und ihre statischen Felder; der Cache für kompilierten Code bewahrt diese Felder nicht zwischen Starts. Statische Daten gemeinsamer .NET- und Hostbibliotheken bleiben gemeinsam: Speichern Sie dort keine charakterbezogenen Daten.

```csharp
sealed class Options
{
    public readonly int Delay;
    public Options(int delay) => Delay = delay;
}

var options = new Options(100);
await WaitAsync(options.Delay);
```

Offizielle Dokumentation: [Variablen, Konstanten und Umfang – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/declarations).

