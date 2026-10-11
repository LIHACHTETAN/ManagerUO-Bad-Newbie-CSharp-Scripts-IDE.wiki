[Українська](CSharp-Variables) · [Русский](RU-CSharp-Variables) · [English](EN-CSharp-Variables) · [Deutsch](DE-CSharp-Variables) · [Français](FR-CSharp-Variables) · [Italiano](IT-CSharp-Variables) · [Español](ES-CSharp-Variables) · [繁體中文](ZH-TW-CSharp-Variables) · [日本語](JA-CSharp-Variables) · [한국어](KO-CSharp-Variables)

# Variablen, Konstanten und Geltungsbereich

[Handbuch C#](DE-CSharp-Language-Manual) · [Beispiele UO](DE-Runtime-API-Alphabetical-Index)

Eine Variable muss vor ihrer Verwendung deklariert werden und vor dem Lesen mit einem Wert versehen werden. Der lokale Name ist innerhalb seines Blocks sichtbar; Parameter – innerhalb der Methode. `const` gibt einen Wert zur Kompilierungszeit an, `readonly` begrenzt die Feldzuweisung auf einen Konstruktor oder eine Deklaration.

```csharp
const int MaximumAttempts = 3;
int completed = 0;
for (int attempt = 0; attempt < MaximumAttempts; attempt++)
{
    completed++;
}
UO.Print($"Completed: {completed}");
```

In einem Skript werden reguläre Variablen und einzelne Klasseninstanzen bevorzugt. Statische Felder gehören dem Typ, sodass das zwischengespeicherte kompilierte Skript sie zwischen den Ausführungen behalten kann. Verwenden Sie `static` nicht für bestimmte Zeichendaten.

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
