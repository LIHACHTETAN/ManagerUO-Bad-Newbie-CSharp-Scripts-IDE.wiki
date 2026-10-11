[Українська](API-UO-AddToSystemJournalEx) · [Русский](RU-API-UO-AddToSystemJournalEx) · [English](EN-API-UO-AddToSystemJournalEx) · [Deutsch](DE-API-UO-AddToSystemJournalEx) · [Français](FR-API-UO-AddToSystemJournalEx) · [Italiano](IT-API-UO-AddToSystemJournalEx) · [Español](ES-API-UO-AddToSystemJournalEx) · [繁體中文](ZH-TW-API-UO-AddToSystemJournalEx) · [日本語](JA-API-UO-AddToSystemJournalEx) · [한국어](KO-API-UO-AddToSystemJournalEx)

# UO.AddToSystemJournalEx

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.AddToSystemJournalEx(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Gibt eine lokale Zeile an das Spielfenster und Protokoll mit einer ungefähren Anzeige des angegebenen Designs aus. Nützlich für unterscheidbare Skriptdiagnosemeldungen.

## Parameter

- `TextColor` – Textfarbe im 0xRRGGBB-Format, nicht UO hue. Der Alphakanal wird nicht verwendet. Beispiel 0xFF8800 – orange; Die Engine wählt die nächstgelegene Farbe aus der UO-Palette aus.
- `BGColor` – Negative Zahl – Standardhintergrund; nicht negativ – RGB 0xRRGGBB. Der angeforderte Hintergrund wird in die Ausgabe von IDE geschrieben, aber im Spielfenster wird kein separates farbiges Rechteck hinter der Linie gezeichnet.
- `FontSize` – Angeforderte Größe in Punkten: Der Wert <= 0 wird durch 10 ersetzt, dann wird der Bereich 4..72 angewendet. Die Nummer der Spielschriftart wird ganzzahlig berechnet als (Größe + 1) / 3; Es gibt keine genaue Desktop-Größe im Spielfenster.
- `FontName` – Name der Schriftart zum Schreiben von Designinformationen in die Ausgabe IDE. Leerzeichen an den Rändern werden entfernt; leerer Wert bedeutet Consolas. Dieser Befehl lädt keine beliebige Windows-Schriftart in das Spielfenster.

## Rückgabewert

Ein Aufruf einer Methode mit einem Rückgabetyp `void` wird als eigenständige Anweisung C# geschrieben; Das Ergebnis ist nicht zuordenbar oder überprüfbar. Das Ausfüllen der Abrechnung stellt keine Bestätigung des Spielservers dar.

## Verhalten

- Alle fünf Argumente sind erforderlich: Text, TextColor, BGColor, FontSize, FontName. Der Text ist lokal sichtbar; in IDE wird zusätzlich das gewünschte Design gespeichert. Die Hintergrundfarbe und der Schriftname sind Designhinweise und es kann nicht garantiert werden, dass sie exakt reproduziert werden. ConColor ändert nichts an dem explizit übergebenen RGB.
- Die Nachricht wird im unteren linken Bereich des Spielfensters und im lokalen Protokoll angezeigt. Eine Kopie ist im Ausgang IDE verfügbar. Aktivieren Sie im allgemeinen Protokoll des Managers den Skriptnachrichtenfilter: Der Eintrag ist ohne das Spielfenster verfügbar. Der Nachrichtenfilter des Serversystems wählt solche Datensätze nicht aus. Das Netzwerk-Sprachpaket wird nicht gesendet. Für die Inschrift über dem Kopf steht UO.CharPrint.
- [UO.Print](DE-API-UO-Print) · [UO.CharPrint](DE-API-UO-CharPrint) · [UO.ClientPrintEx](DE-API-UO-ClientPrintEx) · [UO.AddToSystemJournalEx](DE-API-UO-AddToSystemJournalEx)

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. UO.AddToSystemJournalEx – 1 – direktes Skript

**Parameter und Ablauf:**

- Orangefarbene Nachricht, Standardhintergrund – 1, Größe 12: Dies ergibt die Schriftart des Spiels 4. Consolas wird in IDE-Informationen gespeichert. Die Farbe kann aufgrund der Spielpalette vom genauen RGB abweichen.

```csharp
UO.AddToSystemJournalEx("Route started", 0xFF8800, -1, 12, "Consolas");
```

### 2. UO.AddToSystemJournalEx — 2 — Skriptfunktion

**Parameter und Ablauf:**

- Ein positiver BGColor-Wert von 0x112233 speichert die Hintergrundanforderung in IDE. Für FontSize=0 wird 10 verwendet, leeres FontName wird zu Consolas. Im Spielfenster wird der Hintergrund entsprechend diesem Parameter nicht übermalt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddToSystemJournalEx("Formatting details", 0x33AAFF, 0x112233, 0, "");
    return null;
}
```

### 3. UO.AddToSystemJournalEx – 3 – Szenarioklasse

**Parameter und Ablauf:**

- ReportCount ist eine vollständig deklarierte Prozedur. Es werden nur Mengenänderungen gemeldet, wobei grün RGB für Erhöhung und Rot für Verringerung ausgewählt wird. Gibt eine neue Menge für den nächsten Vergleich zurück; Das Ergebnis gehört zu ReportCount, nicht zu AddToSystemJournalEx.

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
        var previous = 10;
        previous = ReportCount(previous, 12);
        return null;
    }

    dynamic ReportCount(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            var textColor = 0xCC3333;
            if (Truth(current > previous))
            {
                textColor = 0x33AA66;
            }

            UO.AddToSystemJournalEx("Count: " + Convert.ToString(current), textColor, -1, 10, "Consolas");
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
