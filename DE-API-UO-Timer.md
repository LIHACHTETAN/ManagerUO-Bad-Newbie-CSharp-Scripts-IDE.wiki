[Українська](API-UO-Timer) · [Русский](RU-API-UO-Timer) · [English](EN-API-UO-Timer) · [Deutsch](DE-API-UO-Timer) · [Français](FR-API-UO-Timer) · [Italiano](IT-API-UO-Timer) · [Español](ES-API-UO-Timer) · [繁體中文](ZH-TW-API-UO-Timer) · [日本語](JA-API-UO-Timer) · [한국어](KO-API-UO-Timer)

# UO.Timer

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.Timer();
```

Liest die Laufzeit der aktuellen Laufzeit in Zehntelsekunden. Geeignet für Ihre eigenen Verzögerungen und Aktionsmarken.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

int 0..2147483647; Einheit ist 100 ms. Bei 399 ms wird 3 zurückgegeben. Dies ist der Uhrstand, nicht true/false und nicht die verbleibende Ladung.

## Verhalten

- Es gibt keine Parameter, keine Formulare mit Argumenten. Leere Klammern geben nur die Zeit an: Der Anruf wartet nicht, startet keinen Timer und sendet keine Pakete an das Spiel.
- Der Ursprung gehört zu dieser Laufzeitinstanz. Eine neu laufende Prozedur erhält möglicherweise einen neuen Takt; Sie können Werte aus verschiedenen Läufen nicht vergleichen oder als absolutes Datum speichern. Während UO.Wait und einer Skriptpause tickt die Echtzeit weiter.
- Der Bruchteil der Zehntel wird verworfen. Nach etwa 2485.5 Tagen erreicht die Zahl 2147483647 und bleibt dort, ohne zu überlaufen.
- Dies ist Ihre Verzögerung, keine serverseitige Abklingzeit einer Fertigkeit/eines Zaubers oder eine Erfolgsbestätigung. Mit dem Befehl können Sie Serverbeschränkungen für Bewegung, Zauber oder Skripte nicht umgehen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Messen Sie die Dauer einer Operation – direktes Skript

**Parameter und Ablauf:**

- WaitAsync(250) fordert 250 ms an; Die tatsächliche Verzögerung kann länger sein. Die Differenz zwischen den beiden Markierungen wird durch 10.0 dividiert, um die Sekunden zu erhalten. Anzeigeschritt UO.Timer - 100 ms.

```csharp
var started = UO.Timer();
await Delay(250);
var elapsed = UO.Timer() - started;
var seconds = elapsed / 10.0;
UO.Print("Elapsed seconds: " + Convert.ToString(seconds));

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 2. Warten auf ein bereits angefordertes Fadenkreuz auf drei Sekunden beschränken – Skriptfunktion

**Parameter und Ablauf:**

- Der Grenzwert 30 wird in Einheiten dieser Funktion angegeben. UO.Wait(50) gibt die Ausführung zwischen den Prüfungen frei. UO.Targeting liest das Vorhandensein einer Sehenswürdigkeit; Beispiel wirft oder zielt nicht. Wenn das Visier nicht erscheint, endet der Zyklus.
- Eine zusätzliche Überprüfung des oberen Grenzwerts beendet die Wartezeit, auch wenn der Zähler am Grenzwert int stehen geblieben ist. Der Oszilloskopstatus wird wiederholt gelesen und kann sich zwischen den Lesungen ändern.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var started = UO.Timer();
    while (Truth(UO.Timer() - started < 30) && !(Truth(UO.Targeting())))
    {
        if (Truth(UO.Timer() >= 2147483647))
        {
            break;
        }

        await Delay(50);
    }

    if (Truth(UO.Targeting()))
    {
        UO.Print("Target cursor available");
    }
    else
    {
        UO.Print("Target wait ended");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Benutzerdefinierte Wiederholungsintervallfunktion – Skriptklasse

**Parameter und Ablauf:**

- IntervalPassed(gestartet, aktuell, Intervall) ist vollständig unter Main definiert. Intervall=5 – eine halbe Sekunde in Einheiten dieser Uhr. Negatives Intervall, Umkehrung und int an der Obergrenze ergeben false; Das exakte Erreichen des Intervalls ergibt true.
- Dies ist Ihre Verzögerung, keine serverseitige Abklingzeit einer Fertigkeit/eines Zaubers oder eine Erfolgsbestätigung. Mit dem Befehl können Sie Serverbeschränkungen für Bewegung, Zauber oder Skripte nicht umgehen.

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
        var started = UO.Timer();
        await Delay(500);
        var ready = IntervalPassed(started, UO.Timer(), 5);
        if (Truth(ready))
        {
            UO.Print("Local retry interval passed");
        }

        return null;
    }

    dynamic IntervalPassed(dynamic started, dynamic current, dynamic interval)
    {
        if (Truth(interval < 0) || Truth(current < started))
        {
            return false;
        }

        if (Truth(current >= 2147483647))
        {
            return false;
        }

        return current - started >= interval;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
