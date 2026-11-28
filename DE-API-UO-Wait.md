[Українська](API-UO-Wait) · [Русский](RU-API-UO-Wait) · [English](EN-API-UO-Wait) · [Deutsch](DE-API-UO-Wait) · [Français](FR-API-UO-Wait) · [Italiano](IT-API-UO-Wait) · [Español](ES-API-UO-Wait) · [繁體中文](ZH-TW-API-UO-Wait) · [日本語](JA-API-UO-Wait) · [한국어](KO-API-UO-Wait)

# UO.Wait

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.Wait(object? waitTimeMS);
```

Hält das aktuelle Skript für die angegebene Anzahl von Millisekunden an. Nützlich zwischen wiederholten Statusprüfungen, um zu verhindern, dass das Skript in einer Endlosschleife ausgeführt wird.

## Parameter

- `waitTimeMS` – Ganzzahlige Zeit in Millisekunden: 1000 = eine Sekunde. Verwenden Sie 0..2147483647. Hierbei handelt es sich nicht um die Anzahl der Schritte, nicht um die Sekunden und nicht um das Zeitlimit für die Serverbestätigung.

## Rückgabewert

void - kein Ergebnis. Rufen Sie auf einer separaten Leitung an. Das Ende der Verzögerung bedeutet nicht, dass sich das Objekt bewegt hat, der Zauber abgeschlossen ist oder die Verbindung hergestellt wurde: Prüfen Sie den gewünschten Zustand separat.

## Verhalten

- Null erzeugt keine wirkliche Verzögerung und eignet sich nicht als Pause in einer schnellen Schleife. Negative Zeit bedeutet nicht Unendlichkeit: UO.Wait reduziert sie auf 0; UO.Wait/sleep kann es mit aktiven Rückrufen ablehnen, und in der Client-Bridge ohne diese wird es nicht warten. Verwenden Sie für ein portables Skript nur nicht negative Zeiten.

## Beispiel .csx

```csharp
UO.Wait(100);
// For an asynchronous script, use the host helper:
await WaitAsync(100);
```

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Wait");
UO.Wait(250);
```

### 1. UO.Wait – 1 – direktes Skript

**Parameter und Ablauf:**

- 250 – Viertelsekunde. Nach dem Warten wird die nächste Zeile ausgeführt; Die Meldung „Verzögerung abgeschlossen“ ist der Text des Beispiels, nicht das zurückgegebene Ergebnis.

```csharp
UO.Wait(250);
UO.Print("Delay complete");
```

### 2. UO.Wait — 2 — Skriptfunktion

**Parameter und Ablauf:**

- WaitForOnline ist in diesem Skript vollständig deklariert. Das Argument 20 bedeutet maximal zwanzig Pausen von 250 ms. Die Verbindung wird vor Pausen und nach der letzten erneut überprüft. Der Helfer gibt den Zustand Connected (1/0) zurück; Der Wartebefehl selbst gibt nichts zurück und stellt keine Verbindung zum Server her.

```csharp
return  RunScenario();
 object? RunScenario()
{
    return WaitForOnline(20);
    return null;
}

dynamic WaitForOnline(dynamic checks)
{
    while (Truth(checks > 0))
    {
        if (Truth(UO.Connected()))
        {
            return 1;
        }

        UO.Wait(250);
        checks = checks - 1;
    }

    return UO.Connected();
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. UO.Wait – 3 – Szenarioklasse

**Parameter und Ablauf:**

- Die Schleife führt genau drei Gewichtsmessungen durch. Zwischen den Messwerten gibt es zwei Pausen von 500 ms, nach der letzten gibt es keine Pause. Beim ersten Lesen und bei einer Gewichtsänderung wird eine Meldung ausgedruckt. Die vorherige Variable speichert den zu vergleichenden Wert, anstatt die Spielgewichtung anzupassen.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var previous = -1;
        var checks = 0;
        while (Truth(checks < 3))
        {
            var weight = UO.Weight();
            if (Truth(weight != previous))
            {
                UO.Print("Weight: " + Convert.ToString(weight));
                previous = weight;
            }

            checks = checks + 1;
            if (Truth(checks < 3))
            {
                UO.Wait(500);
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

### `UO.Wait(waitTimeMS)` — `UO.Wait(Any)`

**Parameter:** `waitTimeMS` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`ClassicUO.CSharp.CSharpScriptGlobals.WaitAsync`](DE-Runtime-Helpers-9#helper-9c101b0f584344bd).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-C#helper-cdc8797b38537800).
- [`InjectionScript.Runtime.InjectionApiUO.WaitWithEvents`](DE-Runtime-Helpers-0#helper-0b888612bd2babbf): `WaitWithEvents(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public async Task WaitAsync(int milliseconds)
    {
        ArgumentOutOfRangeException.ThrowIfNegative(milliseconds);
        Checkpoint();
        // Short slices allow Pause to suspend further script progress promptly.
        int remaining = milliseconds;
        while (remaining > 0)
        {
            int slice = Math.Min(remaining, 25);
            await Task.Delay(slice, Cancellation).ConfigureAwait(false);
            Checkpoint(); remaining -= slice;
        }
    }
```

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "wait": WaitWithEvents(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
