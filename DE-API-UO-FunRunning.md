[Українська](API-UO-FunRunning) · [Русский](RU-API-UO-FunRunning) · [English](EN-API-UO-FunRunning) · [Deutsch](DE-API-UO-FunRunning) · [Français](FR-API-UO-FunRunning) · [Italiano](IT-API-UO-FunRunning) · [Español](ES-API-UO-FunRunning) · [繁體中文](ZH-TW-API-UO-FunRunning) · [日本語](JA-API-UO-FunRunning) · [한국어](KO-API-UO-FunRunning)

# UO.FunRunning

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.FunRunning(object? arg0);
```

Prüft, ob der registrierte C#-Callback mit dem angegebenen Namen ausgeführt wird. Ergebnis 1 ermöglicht manuelle Pause; Eine abgeschlossene oder abgebrochene Aufgabe ergibt 0.

## Parameter

- `arg0` ist der durch RegisterRoutine gegebene Stringname. Leerzeichen an den Rändern werden entfernt; Bei der Suche nach registrierten Namen wird die Groß-/Kleinschreibung nicht beachtet.

## Rückgabewert

int: 1 – Bedingung ist erfüllt, 0 – nicht erfüllt. Speichern Sie das Ergebnis eines Aufrufs, wenn es für mehrere Prüfungen erforderlich ist.

## Verhalten

- Anmeldung und Aufgaben gehören zur gleichen Ausführung. Ein anderer Charakter, ein anderes Profil oder ein nachfolgender Lauf verfügt über eine eigene Registrierung.
- RegisterRoutine akzeptiert `Action`, `Func<Task>` oder einen Delegaten mit einem Array von Zeichenfolgenargumenten für Exec. Durch das Entfernen der Registrierung wird der Code nicht ausgeführt und weitere Suchen nach dem Namen werden verhindert.
- Das Hauptskript muss aktiv bleiben, solange seine Helfer benötigt werden: Nach seiner Fertigstellung werden Aufgaben abgebrochen und Registrierungen und Abonnements freigegeben.
- FunRunning ist kein Managerindex. GetScriptsList und GetScriptState beschreiben unabhängige Dateistarts; Der lokale Callback erhält keinen separaten Index.
- Der Callback-Fehler wird bei der nächsten Prüfung an das Hauptskript übergeben. WaitAsync-, UO.Wait- und instrumentierte C#-Schleifen unterstützen Pause, Abbruch und Ereigniswarteschlangenverarbeitung.

## Hochgeladene C#-Dateien

Zusätzlich zu lokalen Delegaten unterstützt der aktuelle Manager explizit geladene C#-Einträge mit einem Schlüssel wie Child.csx::Main. SubExists und FunRunning akzeptieren einen solchen Schlüssel; CallSub führt die Datei ohne Args aus und Exec("exec Child.csx::Main 'north gate' 42") übergibt Args. Der Schlüssel mit Leerzeichen ist in Anführungszeichen innerhalb von Exec eingeschlossen. Ein eindeutiger Kurzname ist akzeptabel, ein mehrdeutiger Name wählt keine zufällige Datei aus. Die örtliche Anmeldung hat Vorrang. Ein Dateistart erhält seinen eigenen Kontext und seine eigene Lebensdauer in der aktuellen Welt/im aktuellen Manager; Lokale Delegierte gehören zu der Ausführung, die sie registriert hat.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Registrierten Beobachter ohne Overlay ausführen – direktes Skript

**Parameter und Ablauf:**

- Zunächst ordnet RegisterRoutine den Namen der Funktion C# zu. FunRunning prüft die Aufgabe dieser Ausführung, einschließlich der Pause. Das Hauptskript bleibt aktiv, bis das Hilfsskript abgeschlossen ist.

```csharp
var registration = RegisterRoutine("WeightWatch", WatchWeight);
if (UO.FunRunning("WeightWatch") == 0) UO.CallSub("WeightWatch");
while (UO.FunRunning("WeightWatch") != 0) await WaitAsync(25);

async Task WatchWeight()
{
    for (int sample = 0; sample < 3; sample++)
    {
        UO.Print($"Weight: {UO.Weight()}");
        await WaitAsync(250);
    }
}
```

### 2. Warten Sie auf den Abschluss und lesen Sie das Ergebnis der Hintergrundarbeit – Skriptfunktion

**Parameter und Ablauf:**

- Der asynchrone Delegat ändert den Shared Counter über `Interlocked`. Nach FunRunning=0 wird das Ergebnis bis `Volatile` gelesen. Dies ist ein lokaler Rückruf; es gibt keinen separaten Index GetScriptsList.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int completed = 0;
    var registration = RegisterRoutine("Worker", async () =>
    {
        await WaitAsync(150);
        Interlocked.Exchange(ref completed, 1);
    });
    UO.CallSub("Worker");
    UO.Print($"Worker active: {UO.FunRunning("Worker") != 0}");
    while (UO.FunRunning("Worker") != 0)
        await WaitAsync(25);
    return Volatile.Read(ref completed) == 1;
    return null;
}
```

### 3. Stornieren Sie den registrierten asynchronen Helfer – Skriptklasse

**Parameter und Ablauf:**

- Terminate wählt die registrierte Aufgabe der aktuellen Ausführung aus. Ich warte darauf, dass WaitAsync ihren Stornierungstoken verwendet. `finally` führt die Reinigung durch; Weitere Spielaktionen der abgebrochenen Aufgabe sind nicht zulässig.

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
        int cleanupDone = 0;
        var registration = RegisterRoutine("Worker", async () =>
        {
            try
            {
                await WaitAsync(5000);
            }
            finally
            {
                Interlocked.Exchange(ref cleanupDone, 1);
            }
        });
        UO.CallSub("Worker");
        await WaitAsync(100);
        if (UO.FunRunning("Worker") != 0)
            UO.Terminate("Worker");
        while (UO.FunRunning("Worker") != 0)
            await WaitAsync(25);
        while (Volatile.Read(ref cleanupDone) == 0)
            await WaitAsync(25);
        return true;
        return null;
    }

    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```
