[Українська](API-UO-TargetPresent) · [Русский](RU-API-UO-TargetPresent) · [English](EN-API-UO-TargetPresent) · [Deutsch](DE-API-UO-TargetPresent) · [Français](FR-API-UO-TargetPresent) · [Italiano](IT-API-UO-TargetPresent) · [Español](ES-API-UO-TargetPresent) · [繁體中文](ZH-TW-API-UO-TargetPresent) · [日本語](JA-API-UO-TargetPresent) · [한국어](KO-API-UO-TargetPresent)

# UO.TargetPresent

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.TargetPresent();
```

Prüft, ob im Client ein aktiver Zielauswahlcursor vorhanden ist.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

int 1 - TargetManager.IsTargeting installiert; 0 – kein aktiver Cursor. Dabei wird auch das lokale Rückrufziel berücksichtigt. Dies ist nicht serial oder der Warteschlangenstatus WaitTarget.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

## Verhalten

- Liest den Zustand einmal; wartet nicht darauf, dass der Cursor erscheint.
- Um nach einer Spielaktion auf ein Server-Fadenkreuz zu warten, verwenden Sie WaitForTarget. Für das Ergebnis von lokal ClientRequest* - WaitForClientTargetResponse.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Status anzeigen – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente.
- 1 oder 0 wird angezeigt.

```csharp
UO.Print(Convert.ToString(UO.TargetPresent()));
```

### 2. Offenen Cursor abbrechen – Skriptfunktion

**Parameter und Ablauf:**

- Die Bedingung wird vom aktiven Cursor überprüft.
- CancelTarget löscht in diesem Client auch vorbereitete Antworten.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.TargetPresent()))
    {
        UO.CancelTarget();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Nach Anforderung einer Spielaktion - Szenarioklasse

**Parameter und Ablauf:**

- UseSkill fordert den Skill an, WaitForTarget wartet bis 3000 ms.
- TargetToObject reagiert nur auf das aktive Serverziel; Bei einem Timeout wird die Verzweigung nicht ausgeführt.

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
        UO.UseSkill("Anatomy");
        if (Truth(UO.WaitForTarget(3000)))
        {
            if (Truth(UO.TargetPresent()))
            {
                UO.TargetToObject("self");
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
