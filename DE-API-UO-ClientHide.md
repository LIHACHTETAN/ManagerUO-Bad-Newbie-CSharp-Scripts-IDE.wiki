[Українська](API-UO-ClientHide) · [Русский](RU-API-UO-ClientHide) · [English](EN-API-UO-ClientHide) · [Deutsch](DE-API-UO-ClientHide) · [Français](FR-API-UO-ClientHide) · [Italiano](IT-API-UO-ClientHide) · [Español](ES-API-UO-ClientHide) · [繁體中文](ZH-TW-API-UO-ClientHide) · [日本語](JA-API-UO-ClientHide) · [한국어](KO-API-UO-ClientHide)

# UO.ClientHide

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.ClientHide(object? arg0);
```

Versteckt serial einen geladenen Gegenstand oder einen anderen Charakter nur in der ClassicUO-Anzeige, einschließlich Containern, Papierpuppen und ausgerüsteten Gegenständen.

## Parameter

- `ObjID` – Seriennummer des spezifischen geladenen Objekts: int oder Hexadezimal-/Dezimalzeichenfolge. Dies ist nicht graphic/type. Für einen gespeicherten Namen verwenden Sie GetSerial(Name). Der Parameter ist erforderlich; der Anblick erscheint nicht.

## Rückgabewert

int 1 nach der Übertragung des Bridge-Befehls. Das historische Ergebnis bestätigt nicht das Vorhandensein des Objekts: Selbst für ein unbekanntes serial oder self gibt die Brücke einen Fehler aus und die Laufzeit gibt 1 zurück. Verwenden Sie diesen Wert nicht als Test für das erfolgreiche Ausblenden. Die Kompatibilitätsmetadaten zeigen object?.

## Verhalten

- Es ist genau ein Argument erforderlich. Um mit der Maus auszuwählen, verwenden Sie UO.Hide().
- Hide(serial) wirkt sofort auf ein bekanntes geladenes Objekt. Übergeben Sie serial eines bestimmten Stapels/Gegenstands anstelle von graphic/type. Der ausgewählte Stapel wird unabhängig von der Menge vollständig ausgeblendet.
- Der Artikel bleibt im Container: Menge, Eigentümer, Inhalt und Serverstatus ändern sich nicht. FindType/GetContent kann es immer noch finden. Beim Verstecken handelt es sich nicht um einen Suchfilter, eine Übertragung, ein Löschen, eine Fähigkeit zum Verstecken oder eine serverseitige Unsichtbarkeit.
- Der normale Container, das Handelsfenster und das Beutegitter zeichnen den versteckten Gegenstand nicht und akzeptieren keine Klicks/Ziehungen darauf. Das Flag bleibt bestehen, wenn das Fenster neu erstellt und erneut geöffnet wird, während dasselbe geladene Objekt verwendet wird.
- Der ausgerüstete Gegenstand verschwindet von der Paperdoll, vom kleinen Slot und vom Charakterbild. Es bleibt ausgerüstet: Die Ebene, die Panzerung und der Status auf dem Server ändern sich nicht. Das versteckte Gewand überlappt nicht mehr die Unterwäsche. Das Charakterbild im Manager wird mit demselben Flag aktualisiert; Die Liste der tatsächlichen Geräte bleibt verfügbar.
- Hide verbirgt seinen eigenen Charakter, sein Land und seine Statik nicht. Das nicht vorhandene serial gibt eine Nachricht. Durch das Ausblenden der Tasche selbst wird weder das bereits geöffnete Inhaltsfenster geschlossen, noch werden automatisch alle darin enthaltenen Artikel ausgeblendet.
- Im aktuellen API gibt es keinen separaten Befehl zum Einblenden. Das Ausblenden gehört zur geladenen Objektinstanz: Wenn Sie sie aus der Client-Welt entfernen und erneut laden (z. B. beim erneuten Verbinden), wird das Flag zurückgesetzt. Das einfache Schließen/Öffnen einer Truhe ist keine garantierte Möglichkeit, einen Artikel zurückzugeben.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Element durch bekanntes ID ausblenden – direktes Skript

**Parameter und Ablauf:**

- ObjID ist ein bestimmtes Element, nicht sein type. Es verschwindet von der Anzeige und verbleibt in seinem Behälter.

```csharp
var item = 0x40001234;
if (Truth(UO.Exists(item)))
{
    UO.ClientHide(item);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Gefundenen Stapel ausblenden – Skriptfunktion

**Parameter und Ablauf:**

- FindType sucht nach graphic 0x0EED einer beliebigen Farbe in backpack. Das zurückgegebene serial wird an ClientHide übertragen; Der gesamte Stapel ist vollständig ausgeblendet.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        UO.ClientHide(item);
        UO.Print("Amount is still: " + Convert.ToString(UO.GetQuantity(item)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Benanntes Objekt verwenden – Skriptklasse

**Parameter und Ablauf:**

- GetSerial löst den zuvor gespeicherten Dekorationsnamen auf. Der Artikel muss zunächst geladen werden, beispielsweise durch Öffnen seines Behälters.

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
        var item = UO.GetSerial("decoration");
        if (Truth(UO.Exists(item)) && Truth(item != UO.GetSerial("self")))
        {
            UO.ClientHide(item);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
