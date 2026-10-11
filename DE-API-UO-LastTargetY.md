[Українська](API-UO-LastTargetY) · [Русский](RU-API-UO-LastTargetY) · [English](EN-API-UO-LastTargetY) · [Deutsch](DE-API-UO-LastTargetY) · [Français](FR-API-UO-LastTargetY) · [Italiano](IT-API-UO-LastTargetY) · [Español](ES-API-UO-LastTargetY) · [繁體中文](ZH-TW-API-UO-LastTargetY) · [日本語](JA-API-UO-LastTargetY) · [한국어](KO-API-UO-LastTargetY)

# UO.LastTargetY

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.LastTargetY();
```

Liest die Y-Koordinate, die bei der letzten Auswahl des Ziels gespeichert wurde.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

int ist die gespeicherte Y-Koordinate, kein Bildschirmpixel. Vorher/nachher Löschen oder für ein unbekanntes Objekt – 0; die reale Koordinate 0 ist ebenfalls akzeptabel. Ist nicht bool. Für Erde/Statik funktioniert es auch mit LastTarget()=0.

## Verhalten

- Keine Parameter. Schaltet das Visier nicht ein, wählt kein neues Ziel aus, greift nicht an und sendet keine Pakete. LastTarget unterscheidet sich von LastAttack und LastStatus. Die normale Wahl self ersetzt nicht das letzte Ziel; ein explizites ClientMarkChar kann es ändern.
- Bei SetEntity bleibt die bekannte Entity.X/Y erhalten; Bei einem Artikel in einem Container könnten dies die Koordinaten des Inhalts sein. SetLand/SetStatic speichert die Welt X/Y des ausgewählten Punktes. Eine spätere Bewegung/Entfernung des Objekts verändert die gespeicherten Koordinaten nicht. Für die aktuelle Position verwenden Sie GetX/GetY(serial).
- Klare und klare Aufzeichnung, auch beim Speichern von Skripten. Das unbekannte serial erbt in einer expliziten Einstellung nicht das vorherige X/Y: Sie werden zu 0. Dies garantiert nicht, dass das Ziel auf dem Server vorhanden ist.
- Das Lesen von serial und X/Y durch separate Befehle ist nicht atomar. Für das Zielobjekt LastTile speichert das Netzwerk X/Y=65535; Dies ist keine gespeicherte Objektposition. Für Erde/statisch LastTile(1)/(2) lesen Sie die ausgewählten X/Y. lasttarget ohne Klammern ist ein integrierter Live-Wert, sofern er nicht durch eine Variable überschrieben wird.
- World.Clear-Anrufe ClearWorldState: Setzt den aktiven Rückruf, das gespeicherte Ziel und das Wiedergabepaket zurück. Ein normaler Reset speichert den Verlauf. Intern TargetLast sendet das gespeicherte Paket nur an das aktive Serverziel; Ohne Verlauf oder für einen lokalen Rückruf sendet es nichts und speichert das Ziel. Ein aktiver Client-Rückruf erhält einmal null als Stornierung: ClientTargetResponsePresent wird zu 1, wenn die Antwort leer ist. Eine abgeschlossene Auswahl wird nicht erneut benachrichtigt.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Gespeicherten Wert lesen – direktes Skript

**Parameter und Ablauf:**

- value ist das einzige Ergebnis des Befehls; HEX zeigt ID, Konvertieren.ToString ist die Koordinate. Der Anruf wählt nichts aus.

```csharp
var value = UO.LastTargetY();
UO.Print("Saved value: " + Convert.ToString(value));
```

### 2. Gespeicherte und aktuelle Position vergleichen – Script-Funktion

**Parameter und Ablauf:**

- id – gespeichert serial. Exists prüft vor GetX/GetY, ob ein Objekt vorhanden ist. Gespeicherte und aktuelle Koordinaten können abweichen. Mit serial=0 gibt das Beispiel den ausgewählten Punkt aus, aber 0 selbst beweist nicht, dass der Punkt ausgewählt wurde.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vollständiger Helfer ReadTargetValue – Skriptklasse

**Parameter und Ablauf:**

- Minimum/Maximum gibt den akzeptablen Bereich des Assistentenergebnisses an, nicht die API-Parameter. Der Assistent ist vollständig definiert; -1 ist ein eigenes Zeichen dafür, dass der Wert außerhalb des Bereichs liegt. Für ID speichert die Prüfung alle serial ungleich Null, einschließlich des höchstwertigen Bits, anstelle des Bereichs.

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
        var value = ReadTargetValue(0, 65535);
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue(dynamic minimum, dynamic maximum)
    {
        var value = UO.LastTargetY();
        if (Truth(value < minimum) || Truth(value > maximum))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
