[Українська](API-UO-GetGumpInfo) · [Русский](RU-API-UO-GetGumpInfo) · [English](EN-API-UO-GetGumpInfo) · [Deutsch](DE-API-UO-GetGumpInfo) · [Français](FR-API-UO-GetGumpInfo) · [Italiano](IT-API-UO-GetGumpInfo) · [Español](ES-API-UO-GetGumpInfo) · [繁體中文](ZH-TW-API-UO-GetGumpInfo) · [日本語](JA-API-UO-GetGumpInfo) · [한국어](KO-API-UO-GetGumpInfo)

# UO.GetGumpInfo

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetGumpInfo(object? arg0);
```

Gibt eine konsistente Momentaufnahme der Bezeichner und Elemente eines einzelnen Server-Gumps zurück.

## Parameter

- `GumpIndex` – Obligatorisch int – Index des aktiven Server-Gumps, von 0 bis GetGumpsCount()-1. Dies ist nicht GumpID/serial. Negative Zahlen und Indizes außerhalb der Liste sind ungültig. Das Öffnen, Schließen und Neuanordnen von Fenstern kann den Index ändern; Überprüfen Sie GetGumpID/GetGumpSerial, bevor Sie handeln.

## Rückgabewert

Array – genau fünf Elemente: [0] int serial; [1] int GumpID; [2] Array<string> nicht leerer Texte; [3] Array<string> Beschreibungen regulärer Schaltflächen; [4] Array<string> mit Beschreibungen aller lebenden Elemente, einschließlich verschachtelter Elemente. Ein ungültiger/geschlossener oder von diesem Skript ignorierter Gump erzeugt ein leeres Array []. ID mit dem höchstwertigen Bit wird durch einen negativen int dargestellt. Ein leeres Textarray an sich bedeutet nicht, dass kein Fenster vorhanden ist.

## Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- Der gesamte Snapshot wird in einer Game-Thread-Anfrage kopiert. Durch Ändern/Schließen des Fensters nach der Rückkehr wird das gespeicherte Array nicht geändert.
- Die Beschreibung des Steuerelements gibt den Typ, die Seite, ID, X/Y und die Abmessungen an. Schaltflächen enthalten zusätzlich ButtonID, Aktion, toPage und graphic; Schalter - ID, geprüft, inaktiv/aktiv. Texte dürfen Leerzeichen und = enthalten; Die Zeichenfolge kann nicht bedingungslos durch Leerzeichen analysiert werden.
- AddGumpIgnoreByID/AddGumpIgnoreBySerial verbirgt nur das Ergebnis dieser Lesung im aktuellen Skript; ClearGumpsIgnore entfernt diese Filter. GetGumpsCount verringert sich nicht.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Lesen Sie beide ID – direktes Skript

**Parameter und Ablauf:**

- GumpIndex=0 – der erste Server-Gump. Die Längenprüfung schützt den Zugriff auf fehlende Fensterfelder.
- info[0] – serial, info[1] – GumpID; beide gehören zur selben Aufnahme.

```csharp
var info = UO.GetGumpInfo(0);
if (Truth(ArrayLength(info) == 5))
{
    UO.Print("Serial=" + Hex(info[0]));
    UO.Print("GumpID=" + Hex(info[1]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Echte ButtonIDs auflisten – Skriptfunktion

**Parameter und Ablauf:**

- info[3] – Array von Schaltflächenbeschreibungen; Das ButtonID-Feld in der Zeile gibt ID für die Antwort an. i ist nur der Zeilenindex, nicht die ButtonID.
- Optionsfelder sind Optionsfelder und erscheinen in der Info[4], nicht in der Liste der regulären Schaltflächen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var info = UO.GetGumpInfo(0);
    if (Truth(ArrayLength(info) == 5))
    {
        var buttons = info[3];
        var i = 0;
        while (Truth(i < ArrayLength(buttons)))
        {
            UO.Print(buttons[i]);
            i = i + 1;
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Text bis zum Schließen speichern – Skriptklasse

**Parameter und Ablauf:**

- info[2] – Kopie der Texte. Das Schließen ist nur für das nicht gesperrte Fenster NoClose zulässig.
- Beim Schließen werden gespeicherte Texte nicht gelöscht; Für ein bestehendes Fenster ist auch ein leeres Textarray akzeptabel.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var texts = info[2];
            UO.CloseSimpleGump(0);
            if (Truth(ArrayLength(texts) > 0))
            {
                UO.Print(texts[0]);
            }
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
