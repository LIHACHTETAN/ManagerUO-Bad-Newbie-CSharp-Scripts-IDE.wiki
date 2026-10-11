[Українська](API-UO-ToggleFly) · [Русский](RU-API-UO-ToggleFly) · [English](EN-API-UO-ToggleFly) · [Deutsch](DE-API-UO-ToggleFly) · [Français](FR-API-UO-ToggleFly) · [Italiano](IT-API-UO-ToggleFly) · [Español](ES-API-UO-ToggleFly) · [繁體中文](ZH-TW-API-UO-ToggleFly) · [日本語](JA-API-UO-ToggleFly) · [한국어](KO-API-UO-ToggleFly)

# UO.ToggleFly

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.ToggleFly();
```

Fordert den Wechsel des Fluges Ihres eigenen Gargoyle auf: vom Boden zum Flug, vom Flug zum Boden. Dies ist eine Aktion und UO.Flying() prüft nur den Status. Der Befehl ist vor einer Route nützlich, die einen bestimmten Modus erfordert.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

void – kein Wert. Dies ist keine true/false oder Serverbestätigung. Überprüfen Sie das tatsächliche Ergebnis über UO.Flying(), nachdem die Serverantwort verarbeitet wurde.

## Verhalten

- Die einzige Form ist UO.ToggleFly(), ohne ID, Koordinaten und Parameter true/false. Bezieht sich auf Ihren Charakter; Der Flug eines anderen mobile kann nicht geändert werden.
- Sendet eine Anfrage 0xBF mit einem Unterbefehl 0x0032. Der Aufruf selbst überprüft weder Rasse, Protokollversion, Serverberechtigungen noch den aktuellen Modus. Wählen Sie es für Ihren eigenen Gargoyle auf einem flugfähigen Server.
- Der Server fällt möglicherweise aus und die Statusaktualisierung erfolgt später. Rufen Sie ToggleFly nicht in einer Warteschleife auf: Ein erneuter Aufruf kann den vorherigen Wechsel abbrechen. Senden Sie eine Anfrage und lesen Sie Flying, bis das Zeitlimit überschritten wird.
- Die Höhe Z und das Flugzeichen sind unterschiedliche Daten. UO.Flying() gibt int 1/true oder 0/false zurück; false ist auch möglich, wenn kein Zeichen oder das alte Protokoll vorhanden ist.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Aktivieren Sie bei Bedarf den Flug und überprüfen Sie das Ergebnis - direktes Skript

**Parameter und Ablauf:**

- Das Beispiel gilt für Ihren Gargoyle auf einem flugunterstützenden Server. EnsureFlight(timeoutMs) gibt 1/true zurück, wenn ein Flug beobachtet wird, andernfalls 0/false. 2000 — Wartelimit in Millisekunden; prüft alle 50 ms. Wenn Sie bereits fliegen, wird ToggleFly nicht aufgerufen. Es wird höchstens eine Anfrage gesendet, dann wird der Antwortstatus überprüft. Skriptpausen/Scheduler-Verzögerungen können die Echtzeit verlängern.

```csharp
if (Truth(await EnsureFlight(2000)))
{
    UO.Print("Flight confirmed; ready for the next stage");
}
else
{
    UO.Print("Flight not confirmed; route was not started");
}

async Task<dynamic> EnsureFlight(dynamic timeoutMs)
{
    if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
    {
        return false;
    }
    if (Truth(UO.Flying()))
    {
        return true;
    }
    UO.ToggleFly();
    var waited = 0;
    while (Truth(waited < timeoutMs))
    {
        if (!(Truth(UO.Connected())))
        {
            return false;
        }
        if (Truth(UO.Flying()))
        {
            return true;
        }
        await Delay(50);
        waited += 50;
    }
    return UO.Flying();
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Boarding nur während des Fluges anfordern – Skriptfunktion

**Parameter und Ablauf:**

- Bis 40 wartet 50 ms, nur eine Anfrage. Die Connected-Prüfung verhindert, dass eine Verbindungsunterbrechung als erfolgreiche Landung akzeptiert wird. Durch das Anhalten des Skripts kann sich die tatsächliche Zeit verlängern.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()) && Truth(UO.Flying()))
    {
        UO.ToggleFly();
        var checks = 0;
        while (Truth(UO.Connected()) && Truth(UO.Flying()) && Truth(checks < 40))
        {
            await Delay(50);
            checks += 1;
        }

        if (Truth(UO.Connected()) && !(Truth(UO.Flying())))
        {
            UO.Print("Landing state observed");
        }
        else
        {
            UO.Print("Landing not confirmed");
        }
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Manueller Umschaltbefehl für Hotkey – Skriptklasse

**Parameter und Ablauf:**

- Weisen Sie Main einer Taste für eine Schaltanforderung zu. Dies ist nicht EnsureFlight: Erneutes Drücken während der Landung des Fluges. Eine Tastenwiederholung oder zwei parallele Skripte können mehrere Anfragen senden; Hier ist kein Limiter verbaut.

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
        if (Truth(UO.Connected()) && !(Truth(UO.Dead())))
        {
            UO.ToggleFly();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
