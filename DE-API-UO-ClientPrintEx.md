[Українська](API-UO-ClientPrintEx) · [Русский](RU-API-UO-ClientPrintEx) · [English](EN-API-UO-ClientPrintEx) · [Deutsch](DE-API-UO-ClientPrintEx) · [Français](FR-API-UO-ClientPrintEx) · [Italiano](IT-API-UO-ClientPrintEx) · [Español](ES-API-UO-ClientPrintEx) · [繁體中文](ZH-TW-API-UO-ClientPrintEx) · [日本語](JA-API-UO-ClientPrintEx) · [한국어](KO-API-UO-ClientPrintEx)

# UO.ClientPrintEx

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.ClientPrintEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

Erstellt eine nur für Sie sichtbare Inschrift über dem geladenen Objekt: zum Beispiel eine Markierung des ausgewählten Ziels oder eine Warnung über Ihrem Charakter. Dies ist weder die Rede des Charakters noch die Nachricht am unteren Rand des Spielfensters.

## Parameter

- `SenderID` ist die Seriennummer des Objekts, nicht graphic/type oder eine Koordinate. UO.CharPrint in der Form mit drei Argumenten versteht auch self, lasttarget und gespeicherte Objektnamen. Verwenden Sie für SenderID in UO.ClientPrintEx eine Zahl, z. B. UO.Hex2Int(UO.GetSerial("self")); String-Aliase werden dort nicht als Objekte aufgelöst.
- `Color` ist UO hue, nicht RGB. Die niedrigstwertigen 16 Bits der Zahl werden genommen; 0x0044 ist ein Beispiel. -1 wird zu 0xFFFF und bedeutet nicht „jede Farbe“. Die Farbe ConColor wird hier nicht verwendet.
- `Font` – Schriftartnummer UO, nicht die Punktgröße oder der Windows-Schriftartname. Die Anzahl ist auf den Bereich 0..255 beschränkt; Die Verfügbarkeit einer bestimmten Schriftart hängt von den Spieldateien ab. Im Beispiel ist 3 die normale Schriftartnummer.

## Rückgabewert

Ein Aufruf einer Methode mit einem Rückgabetyp `void` wird als eigenständige Anweisung C# geschrieben; Das Ergebnis ist nicht zuordenbar oder überprüfbar. Das Ausfüllen der Abrechnung stellt keine Bestätigung des Spielservers dar.

## Verhalten

- Das Objekt muss in der geladenen Welt vorhanden sein und darf nicht gelöscht werden; Leerer Text oder fehlendes Ziel werden nicht gezeichnet. Der Befehl lädt das Objekt nicht vom Server herunter. Der Server und andere Spieler erhalten diese Nachricht nicht. Ohne das Spielfenster ist die Inschrift in der Welt nicht zu sehen; Es ist kein Ersatz für das Syslog des Managers.
- UO.CharPrint(color, msg) wählt seinen Charakter aus. UO.CharPrint(id, color, msg) wählt das angegebene Objekt aus. Beide Formulare verwenden die Schriftart 3. UO.ClientPrintEx erfordert alle vier Argumente in der Reihenfolge SenderID, Farbe, Schriftart, Text.
- Die Schriftartnummer ist UO, nicht die Punktgröße oder der Windows-Schriftartname. Die Anzahl ist auf den Bereich 0..255 beschränkt; Die Verfügbarkeit einer bestimmten Schriftart hängt von den Spieldateien ab. Im Beispiel ist 3 die normale Schriftartnummer.
- GetSerial gibt eine Hex-Zeichenfolge zurück. Hex2Int wandelt es in ein int um, bevor es mit der Zahl 0 verglichen wird; Die Zeichenfolge „0x00000000“ kann nicht als Zahl 0 überprüft werden.
- [UO.Print](DE-API-UO-Print) · [UO.CharPrint](DE-API-UO-CharPrint) · [UO.ClientPrintEx](DE-API-UO-ClientPrintEx) · [UO.AddToSystemJournalEx](DE-API-UO-AddToSystemJournalEx)

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. UO.ClientPrintEx – 1 – direktes Skript

**Parameter und Ablauf:**

- Die erste Form CharPrint platziert „Ready“ über ihrem Zeichen. ClientPrintEx empfängt es serial über UO.Hex2Int(UO.GetSerial("self")) und übergibt die Schriftart explizit an 3. Die Aufschrift beinhaltet keinen Spielmodus.
- GetSerial gibt eine Hex-Zeichenfolge zurück. Hex2Int wandelt es in ein int um, bevor es mit der Zahl 0 verglichen wird; Die Zeichenfolge „0x00000000“ kann nicht als Zahl 0 überprüft werden.

```csharp
UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready");
```

### 2. UO.ClientPrintEx — 2 — Skriptfunktion

**Parameter und Ablauf:**

- Ziel – serial des letzten Ziels. Null bedeutet, dass in diesem Beispiel niemand markiert werden kann. Ausgewähltes Ziel – nur lokale Signatur: Das Ziel wird nicht angegriffen und das aktive Serverziel wird nicht gefüllt.
- GetSerial gibt eine Hex-Zeichenfolge zurück. Hex2Int wandelt es in ein int um, bevor es mit der Zahl 0 verglichen wird; Die Zeichenfolge „0x00000000“ kann nicht als Zahl 0 überprüft werden.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.Hex2Int(UO.GetSerial("lasttarget"));
    if (Truth(target != 0))
    {
        UO.ClientPrintEx(target, 0x0044, 3, "Selected target");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. UO.ClientPrintEx – 3 – Szenarioklasse

**Parameter und Ablauf:**

- ShowWeightWarning wird im Folgenden vollständig deklariert. Sie vergleicht das Gewicht mit einem positiven bekannten Grenzwert und überschreibt ihre Figur nur, wenn sie überlastet ist; wirft nichts weg. Convert.ToString wandelt die Gewichtung in Text um.
- GetSerial gibt eine Hex-Zeichenfolge zurück. Hex2Int wandelt es in ein int um, bevor es mit der Zahl 0 verglichen wird; Die Zeichenfolge „0x00000000“ kann nicht als Zahl 0 überprüft werden.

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
        ShowWeightWarning(UO.Weight(), UO.MaxWeight());
        return null;
    }

    void ShowWeightWarning(dynamic weight, dynamic maximum)
    {
        if (Truth(maximum > 0) && Truth(weight >= maximum))
        {
            UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Too heavy: " + Convert.ToString(weight));
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
