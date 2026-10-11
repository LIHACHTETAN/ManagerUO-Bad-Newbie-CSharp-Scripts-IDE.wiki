[Українська](API-UO-Date) · [Русский](RU-API-UO-Date) · [English](EN-API-UO-Date) · [Deutsch](DE-API-UO-Date) · [Français](FR-API-UO-Date) · [Italiano](IT-API-UO-Date) · [Español](ES-API-UO-Date) · [繁體中文](ZH-TW-API-UO-Date) · [日本語](JA-API-UO-Date) · [한국어](KO-API-UO-Date)

# UO.Date

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.Date();
```

Liest das lokale Kalenderdatum des Computers mit der Nummer YYMMDD. Nützlich zum Benennen einer täglichen Aktivitätsreihe oder zum Erkennen von Datumsänderungen.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

int YYMMDD: 2026-09-30 -> 260930. Es sind keine Trennzeichen oder führenden Nullen hinterlegt. Es ist keine Dauer, keine Unix-Zeit und nicht true/false.

## Verhalten

- Es gibt keine Parameter, keine Formulare mit Argumenten. Leere Klammern geben nur die Zeit an: Der Anruf wartet nicht, startet keinen Timer und sendet keine Pakete an das Spiel.
- RealTimeSource.Jetzt lautet DateTime.Jetzt: das lokale Datum/die lokale Uhrzeit des Computers, nicht UTC, nicht die Shard-Zeit und nicht die Spieluhr. Zeitzone, Sommerzeit und manuelle Zeitumstellung beeinflussen die Ergebnisse. Jeder Anruf fängt einen anderen Moment ein.
- Nur die letzten beiden Ziffern der Jahreszahl bleiben erhalten: Sowohl 2000-01-01 als auch 2100-01-01 ergeben 101. Verschiedene Jahrhunderte sind nicht unterschiedlich. Einzelne Rufe Date und Time können auf entgegengesetzten Seiten von Mitternacht landen.
- Subtrahieren Sie keine Kalendercodes, um die Verzögerung zu berechnen. Verwenden Sie Timer() und zwei Markierungen eines Laufs. Die Kalenderuhr kann zurückgestellt werden.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Nennen Sie die tägliche Ressourcensammlungsreihe – direktes Skript

**Parameter und Ablauf:**

- Das Ergebnis des Aufrufs ohne Parameter wird einmalig gespeichert. sessionLabel ist eine Zeichenfolge wie Harvest-260930. Print zeigt nur den Namen: Die Datei wird nicht erstellt, die Ressourcensammlung startet nicht.

```csharp
var dateStamp = UO.Date();
var sessionLabel = "harvest-" + Convert.ToString(dateStamp);
UO.Print(sessionLabel);
```

### 2. Serie beenden, wenn sich der lokale Tag ändert – Skriptfunktion

**Parameter und Ablauf:**

- originalDate speichert das Originaldatum. Timer begrenzt die Beobachtung auf 60 Sekunden, UO.Wait(1000) prüft ungefähr einmal pro Sekunde. Die Änderung des Datums endet am Main. Das Beispiel wartet nicht endlos auf Mitternacht und behauptet nicht, dass sich der Tag auf dem Server geändert hat.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var originalDate = UO.Date();
    var started = Environment.TickCount;
    while (Truth(Environment.TickCount - started < 60.0))
    {
        if (Truth(UO.Date() != originalDate))
        {
            UO.Print("Local date changed; end this batch");
            return null;
        }

        await Delay(1000);
    }

    UO.Print("No date change observed within one minute");
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Jahr, Monat und Tag auswählen – Skriptklasse

**Parameter und Ablauf:**

- MonthPart(Stempel) wird vollständig angezeigt: Division abgerundet und MOD 100 extrahiert den Monat. Tag – letzte zwei Ziffern; shortYear – unvollständiges Jahr. Für 260930 erhalten wir 26, 9, 30.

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
        var stamp = UO.Date();
        var month = MonthPart(stamp);
        var day = stamp % 100;
        var shortYear = stamp / 10000;
        UO.Print(Convert.ToString(shortYear) + "/" + Convert.ToString(month) + "/" + Convert.ToString(day));
        return null;
    }

    dynamic MonthPart(dynamic stamp)
    {
        return stamp / 100 % 100;
    }
}
```
