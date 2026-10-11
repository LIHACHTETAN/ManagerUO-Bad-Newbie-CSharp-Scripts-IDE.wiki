[Українська](API-UO-TargetToObject) · [Русский](RU-API-UO-TargetToObject) · [English](EN-API-UO-TargetToObject) · [Deutsch](DE-API-UO-TargetToObject) · [Français](FR-API-UO-TargetToObject) · [Italiano](IT-API-UO-TargetToObject) · [Español](ES-API-UO-TargetToObject) · [繁體中文](ZH-TW-API-UO-TargetToObject) · [日本語](JA-API-UO-TargetToObject) · [한국어](KO-API-UO-TargetToObject)

# UO.TargetToObject

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.TargetToObject(object? arg0);
```

Reagiert sofort auf ein bereits aktives Serverzielobjekt serial.

## Parameter

- `ObjID` – Seriennummer/ID eines Elements oder Zeichens, einer Zahl oder einer Hex-/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject oder gespeicherter Name AddObject. Das ist nicht type. Bevor Sie auf ein benanntes Objekt einwirken, prüfen Sie Exists; Ein nicht aufgelöster Alias ​​ergibt serial 0.

## Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Metadaten object? für kompatible Formulare ändert das tatsächliche Ergebnis nicht void.

## Verhalten

- Ohne einen aktiven Server-Cursor erfolgt keine Aktion und es wird keine verzögerte Antwort erstellt. Zur vorbereitenden Vorbereitung verwenden Sie WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- Lokale ClientRequest* und andere Callback-Sichtungen werden von diesem Befehl nicht verarbeitet.
- Der Server bestimmt, ob das Ziel gültig ist. Bei serial, der nicht über genügend Arbeitsspeicher verfügt, wird ID mit null Grafik-/Koordinatenfeldern gesendet.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Antwort auf Open Sight – Direct Script

**Parameter und Ablauf:**

- Die Parameter definieren das Zeichen selbst.
- Der zukünftigen Bereichswarteschlange wird nichts hinzugefügt.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToObject("self");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Zuerst auf Sicht warten – Skriptfunktion

**Parameter und Ablauf:**

- 3000 – maximale Wartezeit in Millisekunden; Die Aktion, die die Sichtung angefordert hat, muss zuvor ausgeführt werden.
- Der Befehl wird erst aufgerufen, nachdem der Anblick erscheint; Die Spielaktion kann dann mit einem Serverausfall enden.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.WaitForTarget(3000)))
    {
        UO.TargetToObject("self");
    }
    else
    {
        UO.Print("Target timeout");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Auf verzögerte Antwort prüfen – Skriptklasse

**Parameter und Ablauf:**

- CancelTarget schließt die alte Sicht und löscht die Warteschlange.
- In Ermangelung eines neuen Spielraums weckt die Herausforderung keine Vorfreude. Die Warteschlangenausgabe bleibt 0, es sei denn, ein anderes Skript hat sie geändert.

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
        UO.CancelTarget();
        UO.TargetToObject("self");
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        return null;
    }
}
```
