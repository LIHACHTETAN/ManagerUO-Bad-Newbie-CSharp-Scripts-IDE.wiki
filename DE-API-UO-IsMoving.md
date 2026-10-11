[Українська](API-UO-IsMoving) · [Русский](RU-API-UO-IsMoving) · [English](EN-API-UO-IsMoving) · [Deutsch](DE-API-UO-IsMoving) · [Français](FR-API-UO-IsMoving) · [Italiano](IT-API-UO-IsMoving) · [Español](ES-API-UO-IsMoving) · [繁體中文](ZH-TW-API-UO-IsMoving) · [日本語](JA-API-UO-IsMoving) · [한국어](KO-API-UO-IsMoving)

# UO.IsMoving

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.IsMoving();
```

Überprüft die Bewegung Ihres Charakters.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

int bool (1/0): 1 – automatischer Pathfinder ist aktiv oder es gibt noch Schritte in der Warteschlange des Charakters; 0 – beide fehlen oder das Zeichen ist nicht geladen. Dies ist keine Bestätigung über das Erreichen eines Ziels oder die Anzahl der Schritte.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

## Verhalten

- Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet den Status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern.
- Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Überprüfen Sie Ihren eigenen Status – direktes Skript

**Parameter und Ablauf:**

- Leere Klammern lauten self. aktiv – Nummer 1 oder 0; Der Nachrichtentext dient als Beispiel für die Verzweigungsverarbeitung.
- 1 – der automatische Pathfinder ist aktiv oder es befinden sich noch Schritte in der Warteschlange des Charakters; 0 – beide fehlen oder das Zeichen ist nicht geladen. Dies ist keine Bestätigung über das Erreichen eines Ziels oder die Anzahl der Schritte.

```csharp
var active = UO.IsMoving();
if (Truth(active))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Die Überprüfung der Anwesenheit eines Zeichens ist eine Funktion des Skripts

**Parameter und Ablauf:**

- Der Befehl hat kein Objektargument: Auch nach Exists(self) liest er nur seinen eigenen Zustand.
- Exists(self) prüft die Auslastung des Spielers getrennt von der angeforderten Flagge. Zwischen den Schecks kann sich die Welt verändern.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("self")))
    {
        var state = UO.IsMoving();
        UO.Print("State 1/0: " + Convert.ToString(state));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Bemerken Sie Zustandsänderungen, ohne endlos warten zu müssen – Skriptklasse

**Parameter und Ablauf:**

- Die beiden Aufrufe ohne Argumente lauten self; UO.Wait(500) – eine halbe Sekunde pausieren.
- Es werden zwei Flag-Snapshots verglichen. Übergänge zwischen den Aufnahmen können übersprungen werden; Es handelt sich nicht um ein Abonnement für alle Serverereignisse.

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
        var before = UO.IsMoving();
        await Delay(500);
        var after = UO.IsMoving();
        if (Truth(before != after))
        {
            UO.Print("State changed from " + Convert.ToString(before) + " to " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
