[Українська](API-UO-CancelWaitTarget) · [Русский](RU-API-UO-CancelWaitTarget) · [English](EN-API-UO-CancelWaitTarget) · [Deutsch](DE-API-UO-CancelWaitTarget) · [Français](FR-API-UO-CancelWaitTarget) · [Italiano](IT-API-UO-CancelWaitTarget) · [Español](ES-API-UO-CancelWaitTarget) · [繁體中文](ZH-TW-API-UO-CancelWaitTarget) · [日本語](JA-API-UO-CancelWaitTarget) · [한국어](KO-API-UO-CancelWaitTarget)

# UO.CancelWaitTarget

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.CancelWaitTarget();
```

Löscht vorbereitete Fadenkreuzantworten.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Metadaten object? für kompatible Formulare ändert das tatsächliche Ergebnis nicht void.

## Verhalten

- Bereits an den Server gesendete Antworten werden nicht zurückgerufen.
- Der geöffnete Cursor bleibt aktiv; es kann später manuell bearbeitet werden.
- Die Warteschlange ist dem Client gemeinsam: Ihre Löschung gilt für die vorbereiteten Antworten aller Prozeduren.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Unvorbereitet – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente.
- Die ausstehende Antwort auf self wird gelöscht.

```csharp
UO.WaitTargetSelf();
UO.CancelWaitTarget();
```

### 2. Ersetzen Sie einen zuvor vorbereiteten Punkt – eine Skriptfunktion

**Parameter und Ablauf:**

- 1445/1690/0 ist ein Beispiel für einen neuen Punkt auf der Welt.
- Alte Antworten werden entfernt, bevor ein neues Ziel festgelegt wird.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelWaitTarget();
    UO.WaitTargetXYZ(1445, 1690, 0);
    return null;
}
```

### 3. Nach Zeitüberschreitung ablehnen – Skriptklasse

**Parameter und Ablauf:**

- UO.Wait=1000 ms ist eine Einschränkung dieses Beispiels.
- Die verbleibende Warteschlange wird überprüft, nicht der Erfolg des Skills. Wenn kein Server-Fadenkreuz vorhanden ist, erhält der nächste fremde Befehl nicht die alte Antwort.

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
        UO.WaitTargetSelf();
        UO.UseSkill("Anatomy");
        await Delay(1000);
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelWaitTarget();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
