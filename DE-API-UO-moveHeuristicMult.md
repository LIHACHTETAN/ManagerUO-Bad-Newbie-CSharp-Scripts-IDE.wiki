[Українська](API-UO-moveHeuristicMult) · [Русский](RU-API-UO-moveHeuristicMult) · [English](EN-API-UO-moveHeuristicMult) · [Deutsch](DE-API-UO-moveHeuristicMult) · [Français](FR-API-UO-moveHeuristicMult) · [Italiano](IT-API-UO-moveHeuristicMult) · [Español](ES-API-UO-moveHeuristicMult) · [繁體中文](ZH-TW-API-UO-moveHeuristicMult) · [日本語](JA-API-UO-moveHeuristicMult) · [한국어](KO-API-UO-moveHeuristicMult)

# UO.moveHeuristicMult

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.moveHeuristicMult();
dynamic UO.moveHeuristicMult(object? arg0);
```

Heuristischer Pathfinder-Multiplikator in Prozent.

## Parameter

- `value` – Optionaler neuer Wert. Ganzzahl >=0 bleibt erhalten; vor der Suche mindestens 1. Der 100-Wert entspricht der üblichen Schätzung; >100 bevorzugt möglicherweise eine schnellere Suche ohne Mindestkostengarantie. Wenn Optimized=false ist, wird 1 verwendet.

## Rückgabewert

int ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit einem Argument gibt den Wert nach Anwendung der oben genannten Regeln zurück. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.

## Verhalten

- Die Einstellung wird im Laufzeitzustand gespeichert und beim Start von den entsprechenden Befehlen verwendet; Die Änderung überschreibt nicht automatisch den bereits erstellten Pfad.
- Für den normalen Abschluss wird die Rückgabe des Originalwerts angezeigt. Nach einem Absturz werden die folgenden Wiederherstellungszeilen nicht ausgeführt.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Leseeinstellung – Direktskript

**Parameter und Ablauf:**

- Es gibt keine Argumente, der Zustand ändert sich nicht.
- value ist der numerische Wert dieser Einstellung.

```csharp
var value = UO.moveHeuristicMult();
UO.Print(Convert.ToString(value));
```

### 2. Expliziten Wert festlegen – Skriptfunktion

**Parameter und Ablauf:**

- Wert=100. Ganzzahl >=0 bleibt erhalten; vor der Suche mindestens 1. Der 100-Wert entspricht der üblichen Schätzung; >100 bevorzugt möglicherweise eine schnellere Suche ohne Mindestkostengarantie. Wenn Optimized=false, wird 1 verwendet.
- Angewendet zeigt den eingesparten Wert an, nicht die erfolgreiche Zielerreichung.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveHeuristicMult(100);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

### 3. Auf einen Abschnitt des Skripts anwenden – Skriptklasse

**Parameter und Ablauf:**

- previous speichert die Anfangseinstellung; NewMoveXY ist auf 3000 ms begrenzt.
- Der letzte Befehl stellt die Einstellung nach der Rückkehr zur normalen Bewegung wieder her.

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
        var previous = UO.moveHeuristicMult();
        UO.moveHeuristicMult(100);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveHeuristicMult(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```
