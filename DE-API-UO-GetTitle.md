[Українська](API-UO-GetTitle) · [Русский](RU-API-UO-GetTitle) · [English](EN-API-UO-GetTitle) · [Deutsch](DE-API-UO-GetTitle) · [Français](FR-API-UO-GetTitle) · [Italiano](IT-API-UO-GetTitle) · [Español](ES-API-UO-GetTitle) · [繁體中文](ZH-TW-API-UO-GetTitle) · [日本語](JA-API-UO-GetTitle) · [한국어](KO-API-UO-GetTitle)

# UO.GetTitle

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetTitle(object? arg0);
```

Liest den dem Kunden bekannten Titel des Charakters: zum Beispiel Beruf oder Unterschrift nach dem Namen.

## Parameter

- `ObjID` – Erforderliches serial/ID-Objekt, nicht type und nicht cliloc. Akzeptiert int, Dezimal-/Hex-Zeichenfolge, self, backpack, lasttarget, finditem oder den Namen AddObject. 0 bedeutet kein Objekt.

## Rückgabewert

string – Text des Titelfelds für Mobilgeräte. Leere Zeichenfolge, wenn der Titel unbekannt ist, das Objekt kein Zeichen ist oder ID fehlt. Es handelt sich nicht um serial, einen vollständigen Namen oder eine Reihe von Eigenschaften. GetAltName verwendet das gleiche Feld wie GetTitle.

## Verhalten

- Der Aufruf selbst liest lokale Daten, wartet nicht auf den Server und sendet keinen einzigen Klick. Um einen Namen/Titel anzufordern, verwenden Sie nur ClickOnObject; Die Antwort kommt asynchron.
- Für ein vorhandenes Zeichen ist auch eine leere Zeichenfolge akzeptabel. Die Exists-Prüfung beantwortet eine weitere Frage: ob das Objekt geladen ist.
- In dieser Implementierung wird der alternative Name dem Titelfeld des Charakters zugeordnet.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Titel Ihres Charakters – direktes Drehbuch

**Parameter und Ablauf:**

- ObjID=self – Charakter des aktuellen Clients.
- title enthält nur den Titel; Ein leeres Feld bedeutet keinen Skriptfehler.

```csharp
var title = UO.GetTitle("self");
UO.Print(title);
```

### 2. Ausgewähltes Zeichen prüfen – Skriptfunktion

**Parameter und Ablauf:**

- ObjID=id – serial des letzten Ziels. GetName und Titel werden separat gelesen.
- Das Elementziel verfügt über kein Titelfeld und gibt eine leere Zeichenfolge aus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)))
    {
        var title = UO.GetTitle(id);
        if (Truth(title != ""))
        {
            UO.Print(UO.GetName(id) + " " + title);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vor dem Lesen nach Namen fragen – Skriptklasse

**Parameter und Ablauf:**

- 350 – Beispiel einer Pause in Millisekunden nach einem einzelnen Klick; Dies ist kein Getter-Parameter.
- Der Server antwortet möglicherweise später oder überträgt den Titel nicht. Behalten Sie die Behandlung leerer Zeichenfolgen bei.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ClickOnObject(id);
            UO.Wait(350);
            UO.Print(UO.GetTitle(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
