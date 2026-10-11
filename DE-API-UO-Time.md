[Українська](API-UO-Time) · [Русский](RU-API-UO-Time) · [English](EN-API-UO-Time) · [Deutsch](DE-API-UO-Time) · [Français](FR-API-UO-Time) · [Italiano](IT-API-UO-Time) · [Español](ES-API-UO-Time) · [繁體中文](ZH-TW-API-UO-Time) · [日本語](JA-API-UO-Time) · [한국어](KO-API-UO-Time)

# UO.Time

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.Time();
```

Liest die lokale Tageszeit des Computers anhand der Zahl HHMMSS. Praktisch für die Auswahl der zulässigen Betriebszeit, nicht für die Messung der Dauer.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

int HHMMSS, 0..235959 mit gültigen Minuten und Sekunden. 07:29:35 -> 72935; Mitternacht -> 0. Null ist eine gültige Zeit, kein Fehler oder ein logisches Flag false.

## Verhalten

- Es gibt keine Parameter, keine Formulare mit Argumenten. Leere Klammern geben nur die Zeit an: Der Anruf wartet nicht, startet keinen Timer und sendet keine Pakete an das Spiel.
- RealTimeSource.Jetzt lautet DateTime.Jetzt: das lokale Datum/die lokale Uhrzeit des Computers, nicht UTC, nicht die Shard-Zeit und nicht die Spieluhr. Zeitzone, Sommerzeit und manuelle Zeitumstellung beeinflussen die Ergebnisse. Jeder Anruf fängt einen anderen Moment ein.
- Führende Nullen bleiben nicht erhalten, Millisekunden bleiben nicht erhalten. Numerisch ergibt 13:00:00 minus 12:59:59 4041, obwohl eine Sekunde vergangen ist. Um Mitternacht wird der Wert wieder Null.
- Subtrahieren Sie keine Kalendercodes, um die Verzögerung zu berechnen. Verwenden Sie Timer() und zwei Markierungen eines Laufs. Die Kalenderuhr kann zurückgestellt werden.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Einzelne Zeitfelder anzeigen - direktes Skript

**Parameter und Ablauf:**

- Der Stempel wird einmal gelesen, um verschiedene Sekunden nicht zu vermischen. Int(stamp/10000) – Stunden; Int(stamp/100) MOD 100 — Minuten; MOD 100 – Sekunden. Eine einfache Zeichenfolge füllt Felder nicht mit Nullen auf.

```csharp
var stamp = UO.Time();
var hour = stamp / 10000;
var minute = stamp / 100 % 100;
var second = stamp % 100;
UO.Print(Convert.ToString(hour) + ":" + Convert.ToString(minute) + ":" + Convert.ToString(second));
```

### 2. Serien nur im Abendslot zulassen - Drehbuchfunktion

**Parameter und Ablauf:**

- 180000 - 18:00:00 einschließlich; 220000 - 22:00:00 nicht inklusive. Eine Prüfung entscheidet darüber, ob mit Main fortgefahren wird. Der Zeitplan ist nicht registriert und die Serie startet nicht automatisch.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var stamp = UO.Time();
    if (Truth(stamp >= 180000) && Truth(stamp < 220000))
    {
        UO.Print("Evening batch permitted by local schedule");
    }
    else
    {
        UO.Print("Outside the local schedule");
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Berücksichtigen Sie das Intervall nach Mitternacht – Szenarioklasse

**Parameter und Ablauf:**

- ClockInWindow(Stempel, erster, letzter) akzeptiert gültiges HHMMSS. 230000..20000 bedeutet von 23:00 inklusive bis 02:00 nicht inklusive: OR berücksichtigt Mitternacht. Gleiche Grenzen bedeuten leeres Intervall. Während der ruhigen Zeit endet Main; Die Funktion ist vollständig gegeben.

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
        if (Truth(ClockInWindow(UO.Time(), 230000, 20000)))
        {
            UO.Print("Local quiet period; do not start a new batch");
            return null;
        }

        UO.Print("Outside the local quiet period");
        return null;
    }

    dynamic ClockInWindow(dynamic stamp, dynamic first, dynamic last)
    {
        if (Truth(first == last))
        {
            return false;
        }

        if (Truth(first < last))
        {
            return Truth(stamp >= first) && Truth(stamp < last);
        }

        return Truth(stamp >= first) || Truth(stamp < last);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
