[Українська](API-UO-LastStepQUsedDoor) · [Русский](RU-API-UO-LastStepQUsedDoor) · [English](EN-API-UO-LastStepQUsedDoor) · [Deutsch](DE-API-UO-LastStepQUsedDoor) · [Français](FR-API-UO-LastStepQUsedDoor) · [Italiano](IT-API-UO-LastStepQUsedDoor) · [Español](ES-API-UO-LastStepQUsedDoor) · [繁體中文](ZH-TW-API-UO-LastStepQUsedDoor) · [日本語](JA-API-UO-LastStepQUsedDoor) · [한국어](KO-API-UO-LastStepQUsedDoor)

# UO.LastStepQUsedDoor

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.LastStepQUsedDoor();
dynamic UO.LastStepQUsedDoor(object? arg0);
```

Liest oder ändert manuell das Flag für den Türöffnungsversuch des letzten StepQ-Befehls.

## Parameter

- `value` – Optionale Ganzzahl. Genau diese Zahl wird mit dem Argument gespeichert; Ohne Argument wird der Lesevorgang durchgeführt.

## Rückgabewert

int – gespeicherte Markierung. Das übliche StepQ setzt es auf 0 zurück und zeichnet, wenn moveOpenDoor aktiviert ist, das Ergebnis von TryOpenDoorForStep auf: 1, wenn ein Versuch erkannt wird, andernfalls 0. Das manuelle Formular erlaubt andere Nummern. Dies ist keine serial-Tür oder Bestätigung ihrer Öffnung.

## Verhalten

- Die Prüfung liest den Türstatus nicht vom Server. Der Fallback-Aufruf OpenDoor verändert die Nullmarke nicht.
- Wenn StepQ aufgrund der Verbindung/Ausdauer vorzeitig fehlschlägt, ist der Reset noch nicht durchgeführt, sodass der vorherige Wert möglicherweise bestehen bleibt.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Lesemarkierung – direktes Skript

**Parameter und Ablauf:**

- Ohne Argumente wird die gespeicherte Nummer gelesen.
- Verwenden Sie es nicht wie ID für UseObject.

```csharp
UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
```

### 2. Vor dem Ausführen eines Schrittes zurücksetzen – Skriptfunktion

**Parameter und Ablauf:**

- value=0 löscht die vorherige Markierung. Richtung=2 — E; run=false.
- Das StepQ-Ergebnis und die Türmarke haben unterschiedliche Bedeutungen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.LastStepQUsedDoor(0);
    var status = UO.StepQ(2, false);
    UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
    return null;
}
```

### 3. Markierung speichern und wiederherstellen – Skriptklasse

**Parameter und Ablauf:**

- previous – gespeicherter Wert.
- Bei der manuellen Wiederherstellung wird keine Aktion an der Tür ausgeführt.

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
        var previous = UO.LastStepQUsedDoor();
        UO.LastStepQUsedDoor(0);
        UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
        UO.LastStepQUsedDoor(previous);
        return null;
    }
}
```
