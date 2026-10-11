[Українська](API-UO-ClientTargetResponse) · [Русский](RU-API-UO-ClientTargetResponse) · [English](EN-API-UO-ClientTargetResponse) · [Deutsch](DE-API-UO-ClientTargetResponse) · [Français](FR-API-UO-ClientTargetResponse) · [Italiano](IT-API-UO-ClientTargetResponse) · [Español](ES-API-UO-ClientTargetResponse) · [繁體中文](ZH-TW-API-UO-ClientTargetResponse) · [日本語](JA-API-UO-ClientTargetResponse) · [한국어](KO-API-UO-ClientTargetResponse)

# UO.ClientTargetResponse

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.ClientTargetResponse();
```

Kopiert das Ergebnis des letzten lokalen ClientRequest* in ein Array.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

Array aus fünf int: [0]=serial Objekt (0 in Bodennähe/statisch), [1]=graphic/type, [2]=X, [3]=Y, [4]=Z. Vor der Auswahl, nach dem Zurücksetzen durch eine neue Anfrage oder bei Abbruch oder ungeeigneter Auswahl wird ein leeres Array zurückgegeben. Es fehlen hue, Karte, statischer Layer-Index und Land-/statisches Attribut. Dies ist kein Objekt mit benannten Feldern.

## Verhalten

- Beim Lesen wird das Ergebnis nicht verbraucht: Es kann erneut gelesen werden. Das neue ClientRequest* ersetzt es.
- Überprüfen Sie immer ArrayLength(result)=5, bevor Sie auf Indizes zugreifen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Wählen Sie einen Gegenstand oder Charakter aus – direktes Skript

**Parameter und Ablauf:**

- 5000 – Klick-Wartezeitüberschreitung in Millisekunden. Die neue Abfrage setzt das vorherige Ergebnis zurück.
- Ein Array aus fünf Feldern zeigt das ausgewählte Objekt an. Ergebnis[0] ist serial, nicht type.

```csharp
UO.ClientRequestObjectTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Serial: " + UO.Int2Hex(result[0]));
    }
    else
    {
        UO.Print("Selection cancelled");
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Lesen Sie die Koordinaten der ausgewählten Kachel aus – Skriptfunktion

**Parameter und Ablauf:**

- Ergebnis[1] - graphic, Ergebnis[2]/[3]/[4] - X/Y/Z. Das Weltplättchen serial hat ein Ergebnis[0] gleich 0.
- Typ, Koordinaten und serial sind separate Felder. In diesem Array gibt es keinen statischen Layer-Index.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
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

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Abbrechen ist eine Antwort, aber kein Objekt – eine Skriptklasse

**Parameter und Ablauf:**

- CancelTarget bricht die lokale Auswahl ab; Rückruf gibt leeres Ergebnis zurück.
- ClientTargetResponsePresent ergibt 1, aber die Länge des Arrays beträgt 0. Greifen Sie nicht auf result[0] zu, ohne die Länge zu überprüfen.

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
        UO.ClientRequestObjectTarget();
        UO.CancelTarget();
        if (Truth(UO.ClientTargetResponsePresent()))
        {
            var result = UO.ClientTargetResponse();
            UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
