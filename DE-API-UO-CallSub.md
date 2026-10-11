[Українська](API-UO-CallSub) · [Русский](RU-API-UO-CallSub) · [English](EN-API-UO-CallSub) · [Deutsch](DE-API-UO-CallSub) · [Français](FR-API-UO-CallSub) · [Italiano](IT-API-UO-CallSub) · [Español](ES-API-UO-CallSub) · [繁體中文](ZH-TW-API-UO-CallSub) · [日本語](JA-API-UO-CallSub) · [한국어](KO-API-UO-CallSub)

# UO.CallSub

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.CallSub(object? arg0);
```

Startet den C#-Delegaten, der zuvor in der aktuellen Ausführung über RegisterRoutine(Name, Handler) registriert wurde. Der Aufruf gibt die Kontrolle zurück, bevor der Helfer fertig ist. Eine registrierte Aufgabe kann sich nicht selbst auferlegt werden.

## Parameter

- `arg0` ist der durch RegisterRoutine gegebene Stringname. Leerzeichen an den Rändern werden entfernt; Bei der Suche nach registrierten Namen wird die Groß-/Kleinschreibung nicht beachtet.

## Rückgabewert

void – kein Ergebnis; Ein unbekannter Name CallSub verursacht einen Fehler und die erneute Ausführung eines bereits aktiven Namens wird übersprungen.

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

### 1. Starten Sie den Observer und fahren Sie mit dem Main-Direktskript fort

**Parameter und Ablauf:**

- WeightWatch ist der Name des folgenden Verfahrens. Main gibt 77 zurück, ohne auf drei Proben zu warten; 77 ist das Ergebnis von Main, nicht CallSub.
- Speichern Sie das Beispiel als separate Datei, laden Sie es in IDE/manager und führen Sie Main aus, sodass die restlichen Prozeduren im Verzeichnis landen. WeightWatch/ManaWatch – hier vollständig definierte Trainingsprozeduren: drei Gewichts-/Manamessungen mit einem Intervall von UO.Wait(1000), also 1000 ms, Ausgabe nur beim Betreten der Welt. Hierbei handelt es sich nicht um eine kontinuierliche Überwachung; Eine Pause kann die Zeit verlängern. Für das Beispiel mit zwei Aufgaben muss der gleichzeitige Start von Prozeduren erlaubt sein.

```csharp
var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
UO.CallSub("WeightWatch");
while (UO.FunRunning("WeightWatch") != 0) await WaitAsync(25);
return 77;

void WeightWatch()
{
    dynamic sample = 0;
    for (sample = (int)(1); sample <= 3; sample += (int)(1))
    {
        if (Truth(UO.Connected()))
        {
            UO.Print("Weight: " + Convert.ToString(UO.Weight()));
        }
        UO.Wait(1000);
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Starten Sie eine aktive oder angehaltene Aufgabe nicht neu – Skriptfunktion

**Parameter und Ablauf:**

- StartIfIdle prüft zuerst die Definition, dann die Aktivität. false bedeutet, dass die Anfrage nicht gesendet wurde. true bedeutet, dass nur die Anfrage CallSub gesendet wurde, keine Bestätigung des Starts oder Abschlusses.
- Speichern Sie das Beispiel als separate Datei, laden Sie es in IDE/manager und führen Sie Main aus, sodass die restlichen Prozeduren im Verzeichnis landen. WeightWatch/ManaWatch – hier vollständig definierte Trainingsprozeduren: drei Gewichts-/Manamessungen mit einem Intervall von UO.Wait(1000), also 1000 ms, Ausgabe nur beim Betreten der Welt. Hierbei handelt es sich nicht um eine kontinuierliche Überwachung; Eine Pause kann die Zeit verlängern. Für das Beispiel mit zwei Aufgaben muss der gleichzeitige Start von Prozeduren erlaubt sein.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
    var launched = StartIfIdle("WeightWatch");
    while (UO.FunRunning("WeightWatch") != 0)
        await WaitAsync(25);
    return launched;
    return null;
}

dynamic StartIfIdle(dynamic name)
{
    if (!(Truth(UO.SubExists(name))))
    {
        return false;
    }

    if (Truth(UO.FunRunning(name)))
    {
        return false;
    }

    UO.CallSub(name);
    return true;
}

void WeightWatch()
{
    dynamic sample = 0;
    for (sample = (int)(1); sample <= 3; sample += (int)(1))
    {
        if (Truth(UO.Connected()))
        {
            UO.Print("Weight: " + Convert.ToString(UO.Weight()));
        }

        UO.Wait(1000);
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Zwei unabhängige Beobachter – Szenarioklasse

**Parameter und Ablauf:**

- Der erste CallSub startet WeightWatch, der zweite - ManaWatch. Die Läufe sind unabhängig und tauschen keine lokalen Variablen aus; Die Reihenfolge ihrer Ausgabe ist nicht garantiert.
- Speichern Sie das Beispiel als separate Datei, laden Sie es in IDE/manager und führen Sie Main aus, sodass die restlichen Prozeduren im Verzeichnis landen. WeightWatch/ManaWatch – hier vollständig definierte Trainingsprozeduren: drei Gewichts-/Manamessungen mit einem Intervall von UO.Wait(1000), also 1000 ms, Ausgabe nur beim Betreten der Welt. Hierbei handelt es sich nicht um eine kontinuierliche Überwachung; Eine Pause kann die Zeit verlängern. Für das Beispiel mit zwei Aufgaben muss der gleichzeitige Start von Prozeduren erlaubt sein.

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
        var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
        var registrationManaWatch = RegisterRoutine("ManaWatch", ManaWatch);
        UO.CallSub("WeightWatch");
        UO.CallSub("ManaWatch");
        while (UO.FunRunning("WeightWatch") != 0 || UO.FunRunning("ManaWatch") != 0)
            await WaitAsync(25);
        return null;
    }

    void WeightWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Weight: " + Convert.ToString(UO.Weight()));
            }

            UO.Wait(1000);
        }
    }

    void ManaWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Mana: " + Convert.ToString(UO.Mana()));
            }

            UO.Wait(1000);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```
