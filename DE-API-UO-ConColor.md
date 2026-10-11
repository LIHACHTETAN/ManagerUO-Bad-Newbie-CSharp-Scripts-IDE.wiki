[Українська](API-UO-ConColor) · [Русский](RU-API-UO-ConColor) · [English](EN-API-UO-ConColor) · [Deutsch](DE-API-UO-ConColor) · [Français](FR-API-UO-ConColor) · [Italiano](IT-API-UO-ConColor) · [Español](ES-API-UO-ConColor) · [繁體中文](ZH-TW-API-UO-ConColor) · [日本語](JA-API-UO-ConColor) · [한국어](KO-API-UO-ConColor)

# UO.ConColor

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.ConColor(object? arg0);
```

Setzt UO hue für nachfolgende Systemmeldungen dieser Skriptlaufzeit.

## Parameter

- `color` - UO hue, nicht RGB. Zahl oder Hexadezimalzeichenfolge; Die Brücke verwendet die niedrigen 16-Bits. Nicht zu verwechseln mit graphic/type. 0x0044 ist im Beispiel das ausgewählte hue.

## Rückgabewert

Ein Aufruf einer Methode mit einem Rückgabetyp `void` wird als eigenständige Anweisung C# geschrieben; Das Ergebnis ist nicht zuordenbar oder überprüfbar. Das Ausfüllen der Abrechnung stellt keine Bestätigung des Spielservers dar.

## Verhalten

- Betrifft nachfolgende UO.ClientPrint, UO.AddToJournal und UO.AddToSystemJournal. Färbt vorherige Zeilen nicht neu, ändert nicht das SpeechHue-Profil und ändert nicht die Farbe von UO.Print ohne Farbargument. Der alte Color Getter ist nicht hier: Speichern Sie den ausgewählten regulären hue in seiner Variablen.
- [UO.Print](DE-API-UO-Print) · [UO.CharPrint](DE-API-UO-CharPrint) · [UO.Say](DE-API-UO-Say) · [UO.ConColor](DE-API-UO-ConColor)

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. UO.ConColor – 1 – direktes Skript

**Parameter und Ablauf:**

- 0x0044 wird zur Farbe der nächsten Systemzeile. ConColor selbst druckt nichts.

```csharp
UO.ConColor(0x0044);
UO.AddToSystemJournal("Notice");
```

### 2. UO.ConColor — 2 — Skriptfunktion

**Parameter und Ablauf:**

- Das normale Print behält seine 0x03B2-Farbe und AddToJournal verwendet das angegebene 0x0044. Beide Nachrichten sind lokal.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ConColor(0x0044);
    UO.Print("Normal Print color");
    UO.AddToJournal("System color");
    return null;
}
```

### 3. UO.ConColor – 3 – Szenarioklasse

**Parameter und Ablauf:**

- usualHue=0x0440 ist eindeutig die ausgewählte Normalfarbe, nicht der alte gelesene Wert. Der Versuch verwendet das temporäre 0x0035; `finally` gibt usualHue zurück, dann wird die nächste Zeile wieder in normaler Farbe gedruckt.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var usualHue = 0x0440;
        UO.ConColor(usualHue);
        try
        {
            UO.ConColor(0x0035);
            UO.AddToSystemJournal("Temporary warning");
        }
        finally
        {
            UO.ConColor(usualHue);
        }

        UO.AddToSystemJournal("Normal messages again");
        return null;
    }
}
```
