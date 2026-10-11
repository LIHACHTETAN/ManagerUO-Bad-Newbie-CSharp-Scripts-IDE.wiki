[Українська](API-UO-ClientRequestTileTarget) · [Русский](RU-API-UO-ClientRequestTileTarget) · [English](EN-API-UO-ClientRequestTileTarget) · [Deutsch](DE-API-UO-ClientRequestTileTarget) · [Français](FR-API-UO-ClientRequestTileTarget) · [Italiano](IT-API-UO-ClientRequestTileTarget) · [Español](ES-API-UO-ClientRequestTileTarget) · [繁體中文](ZH-TW-API-UO-ClientRequestTileTarget) · [日本語](JA-API-UO-ClientRequestTileTarget) · [한국어](KO-API-UO-ClientRequestTileTarget)

# UO.ClientRequestTileTarget

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.ClientRequestTileTarget();
```

Öffnet ein lokales Fadenkreuz zur manuellen Auswahl eines Punktes/einer Kachel oder eines Objekts.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Metadaten object? für kompatible Formulare ändert das tatsächliche Ergebnis nicht void.

## Verhalten

- Das vorherige Ergebnis dieser Laufzeit wird zurückgesetzt. Der Befehl kehrt sofort zurück, ohne auf einen Klick zu warten.
- Das Ergebnis wird ClientTargetResponse nach WaitForClientTargetResponse oder ClientTargetResponsePresent gelesen.
- Durch das Stoppen einer laufenden Prozedur wird der zu ihr gehörende Bereich im nächsten Frame entfernt. Wenn der Cursor bereits durch eine andere Anfrage ersetzt wurde, ist der Abbruch davon nicht betroffen.
- Ein Fadenkreuz der Client-Schnittstelle kann nicht gleichzeitig für zwei unabhängige manuelle Auswahlen verwendet werden. Starten Sie keine neue Anfrage, bis die vorherige bearbeitet wurde.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Lesen Sie die Koordinaten der ausgewählten Kachel – direktes Skript

**Parameter und Ablauf:**

- Ergebnis[1] - graphic, Ergebnis[2]/[3]/[4] - X/Y/Z. Das Weltplättchen serial hat ein Ergebnis[0] gleich 0.
- Typ, Koordinaten und serial sind separate Felder. In diesem Array gibt es keinen statischen Layer-Index.

```csharp
UO.ClientRequestTileTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Type: " + UO.Int2Hex(result[1]));
        UO.Print(Convert.ToString(result[2]) + "," + Convert.ToString(result[3]) + "," + Convert.ToString(result[4]));
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Speichern Sie die Koordinaten der ausgewählten Zelle – Skriptfunktion

**Parameter und Ablauf:**

- Für die Zelle stehen X/Y/Z in den Feldern 2/3/4. Globale Stores-Strings; graphic und serial ersetzen hier keine Koordinaten.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClientRequestTileTarget();
    if (UO.WaitForClientTargetResponse(5000) == 0)
        return false;
    var selection = (object? [])UO.ClientTargetResponse();
    if (selection.Length != 5)
        return false;
    UO.SetGlobal("route.x", Convert.ToString(selection[2]));
    UO.SetGlobal("route.y", Convert.ToString(selection[3]));
    UO.SetGlobal("route.z", Convert.ToString(selection[4]));
    return true;
    return null;
}
```

### 3. Lokale Zellenauswahl abbrechen – Skriptklasse

**Parameter und Ablauf:**

- CancelTarget überschreibt den lokalen Cursor. Das Vorliegen eines Rückrufs nach der Stornierung bedeutet nicht das Vorliegen einer erfolgreichen Auswahl.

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
        UO.ClientRequestTileTarget();
        await WaitAsync(1000);
        UO.CancelTarget();
        if (UO.ClientTargetResponsePresent() != 0)
        {
            var result = (object? [])UO.ClientTargetResponse();
            UO.Print($"Response after cancel: {result.Length} fields");
        }

        return null;
    }
}
```
