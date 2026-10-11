[Українська](API-UO-moveThroughNPC) · [Русский](RU-API-UO-moveThroughNPC) · [English](EN-API-UO-moveThroughNPC) · [Deutsch](DE-API-UO-moveThroughNPC) · [Français](FR-API-UO-moveThroughNPC) · [Italiano](IT-API-UO-moveThroughNPC) · [Español](ES-API-UO-moveThroughNPC) · [繁體中文](ZH-TW-API-UO-moveThroughNPC) · [日本語](JA-API-UO-moveThroughNPC) · [한국어](KO-API-UO-moveThroughNPC)

# UO.moveThroughNPC

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.moveThroughNPC();
dynamic UO.moveThroughNPC(object? arg0);
```

Versuche zulassen, Zeichen durchzugehen.

## Parameter

- `value` – Optionaler neuer Wert. Ganzzahl >=0, negativ wird zu 0; positiv erlaubt den Versuch. Ein explizites avoidMobiles gibt die umgekehrte Einschränkung für einen einzelnen Aufruf an.

## Rückgabewert

int ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit einem Argument gibt den Wert nach Anwendung der oben genannten Regeln zurück. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.

## Verhalten

- Die Einstellung wird im Laufzeitzustand gespeichert und beim Start von den entsprechenden Befehlen verwendet; Die Änderung überschreibt nicht automatisch den bereits erstellten Pfad.
- Für den normalen Abschluss wird die Rückgabe des Originalwerts angezeigt. Nach einem Absturz werden die folgenden Wiederherstellungszeilen nicht ausgeführt.
- Der Standardwert ist 1000. Der Wert 0 speichert geladene Zeichen als Hindernisse; ein Wert >0 erlaubt einen Versuch, sie zu passieren. Dies ist keine Ausdauerschwelle: Die Werte 1 und 1000 umfassen das gleiche Regime. Das Server-Zugriffsverbot bleibt bestehen.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Leseeinstellung – Direktskript

**Parameter und Ablauf:**

- Es gibt keine Argumente, der Zustand ändert sich nicht.
- value ist der numerische Wert dieser Einstellung.

```csharp
var value = UO.moveThroughNPC();
UO.Print(Convert.ToString(value));
```

### 2. Expliziten Wert festlegen – Skriptfunktion

**Parameter und Ablauf:**

- Wert=0. Ganzzahl >=0, negativ wird zu 0; positiv erlaubt den Versuch. Ein explizites avoidMobiles gibt die umgekehrte Einschränkung für einen einzelnen Aufruf an.
- Angewendet zeigt den eingesparten Wert an, nicht die erfolgreiche Zielerreichung.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveThroughNPC(0);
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
        var previous = UO.moveThroughNPC();
        UO.moveThroughNPC(0);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveThroughNPC(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```
