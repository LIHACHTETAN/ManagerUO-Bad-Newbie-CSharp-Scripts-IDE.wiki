[Українська](API-UO-Hide) · [Русский](RU-API-UO-Hide) · [English](EN-API-UO-Hide) · [Deutsch](DE-API-UO-Hide) · [Français](FR-API-UO-Hide) · [Italiano](IT-API-UO-Hide) · [Español](ES-API-UO-Hide) · [繁體中文](ZH-TW-API-UO-Hide) · [日本語](JA-API-UO-Hide) · [한국어](KO-API-UO-Hide)

# UO.Hide

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.Hide();
void UO.Hide(object? arg0);
```

Entfernt einen geladenen Gegenstand oder einen anderen Charakter vom ClassicUO-Bildschirm. Hilft störende Objekte zu entfernen; Funktioniert mit Gegenständen in Containern und Handel, ausgerüsteten Gegenständen auf der Papierpuppe und in ihren kleinen Ausrüstungsslots.

## Parameter

- `serial` – Numerisch serial oder seine Hex-/Dezimalzeichenfolge. Das ist nicht type. Für ein benanntes Objekt erhalten Sie zunächst die numerische Zeichenfolge über GetSerial(Name). Ohne Argument erscheint ein lokales Ziel.

## Rückgabewert

void – kein Rückgabewert. Das Ergebnis kann nicht als serial, graphic/type, Menge oder true/false zugeordnet werden. Die Informationen werden an die Schnittstelle/das Protokoll ausgegeben und nicht an das Skript zurückgegeben.

## Verhalten

- Hide() öffnet ein lokales Fadenkreuz und gibt die Kontrolle sofort an das Skript zurück. Klicken Sie auf einen Gegenstand auf der Paperdoll, einen Gegenstand in einem offenen Behälter oder einen Gegenstand in der Welt. Escape bricht die Auswahl ab.
- Hide(serial) wirkt sofort auf ein bekanntes geladenes Objekt. Übergeben Sie serial eines bestimmten Stapels/Gegenstands anstelle von graphic/type. Der ausgewählte Stapel wird unabhängig von der Menge vollständig ausgeblendet.
- Der Artikel bleibt im Container: Menge, Eigentümer, Inhalt und Serverstatus ändern sich nicht. FindType/GetContent kann es immer noch finden. Beim Verstecken handelt es sich nicht um einen Suchfilter, eine Übertragung, ein Löschen, eine Fähigkeit zum Verstecken oder eine serverseitige Unsichtbarkeit.
- Der normale Container, das Handelsfenster und das Beutegitter zeichnen den versteckten Gegenstand nicht und akzeptieren keine Klicks/Ziehungen darauf. Das Flag bleibt bestehen, wenn das Fenster neu erstellt und erneut geöffnet wird, während dasselbe geladene Objekt verwendet wird.
- Der ausgerüstete Gegenstand verschwindet von der Paperdoll, vom kleinen Slot und vom Charakterbild. Es bleibt ausgerüstet: Die Ebene, die Panzerung und der Status auf dem Server ändern sich nicht. Das versteckte Gewand überlappt nicht mehr die Unterwäsche. Das Charakterbild im Manager wird mit demselben Flag aktualisiert; Die Liste der tatsächlichen Geräte bleibt verfügbar.
- Hide verbirgt seinen eigenen Charakter, sein Land und seine Statik nicht. Das nicht vorhandene serial gibt eine Nachricht. Durch das Ausblenden der Tasche selbst wird weder das bereits geöffnete Inhaltsfenster geschlossen, noch werden automatisch alle darin enthaltenen Artikel ausgeblendet.
- Im aktuellen API gibt es keinen separaten Befehl zum Einblenden. Das Ausblenden gehört zur geladenen Objektinstanz: Wenn Sie sie aus der Client-Welt entfernen und erneut laden (z. B. beim erneuten Verbinden), wird das Flag zurückgesetzt. Das einfache Schließen/Öffnen einer Truhe ist keine garantierte Möglichkeit, einen Artikel zurückzugeben.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Verstecke einen Gegenstand in einer offenen Truhe – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Parameter. Nach dem Klicken verschwindet nur das ausgewählte Element; Der Inhalt der Truhe auf dem Server ändert sich nicht.

```csharp
UO.Hide();
UO.Print("Select an item to hide locally");
```

### 2. Gefundenen Stapel im Rucksack verstecken – Skriptfunktion

**Parameter und Ablauf:**

- Hide erhält ID des Suchergebnisses, nicht 0x0EED. Liegt kein Ergebnis vor, wird der Aufruf nicht ausgeführt. Einheit aus Hide kann nicht mit true/false verglichen werden.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item == ""))
    {
        UO.Print("No loaded matching item");
        return null;
    }

    UO.Hide(item);
    UO.Print("Stack amount: " + Convert.ToString(UO.GetQuantity(item)));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Ein bestimmtes Element aus einem gespeicherten Objekt ausblenden – Skriptklasse

**Parameter und Ablauf:**

- Das benannte Objekt wird zunächst über GetSerial aufgelöst. Das Markieren von Exists bedeutet Anwesenheit im Speicher, nicht erfolgreiches Ausblenden oder Verfügbarkeit für die Übertragung.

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
            UO.Hide(item);
        }
        else
        {
            UO.Print("Select a loaded object other than self");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Entfernen Sie das Gewand vom Bild und lassen Sie es an – direktes Skript

**Parameter und Ablauf:**

- 22 ist die Layer-Nummer, nicht serial oder type. Zuerst empfängt ObjAtLayer serial, dann verbirgt Hide das Bild dieser bestimmten Sache. Eine Entnahme und Weitergabe der Sache erfolgt nicht; Beim erneuten Öffnen von Paperdoll wird es nicht wieder eingeblendet.

```csharp
var robe = UO.ObjAtLayer(22);
if (Truth(robe == 0))
{
    UO.Print("No robe equipped");
    return null;
}
UO.Hide(robe);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
