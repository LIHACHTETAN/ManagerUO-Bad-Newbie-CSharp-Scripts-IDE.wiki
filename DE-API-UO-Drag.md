[Українська](API-UO-Drag) · [Русский](RU-API-UO-Drag) · [English](EN-API-UO-Drag) · [Deutsch](DE-API-UO-Drag) · [Français](FR-API-UO-Drag) · [Italiano](IT-API-UO-Drag) · [Español](ES-API-UO-Drag) · [繁體中文](ZH-TW-API-UO-Drag) · [日本語](JA-API-UO-Drag) · [한국어](KO-API-UO-Drag)

# UO.Drag

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.Drag(object? arg0);
int UO.Drag(object? arg0, object? arg1);
int UO.Drag(object? arg0, object? arg1, object? arg2);
void UO.Drag(object? arg0, object? arg1, object? arg2, object? arg3);
```

Bringt ein bestimmtes Element zum Cursor; Ein separates Formular mit vier Argumenten zieht die Maus in einem Windows-Fenster.

## Parameter

- `id` – Seriennummer eines bestimmten Elements/Zeichens: Zahl, Hexadezimal-/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus oder gespeicherter Name AddObject. Das ist nicht type. Das Objekt muss geladen sein; Überprüfen Sie vor der Aktion Exists.
- `amount` – Anzahl der Einheiten in einem Stapel. 0 oder ein negativer Wert bedeutet den gesamten Stapel; Das Positive wird durch die verfügbare Menge begrenzt. Es ist NICHT die Anzahl der Stapel, die MassMove begrenzt. Wenn nicht vorhanden, entspricht 0.
- `timeout` – Optionales drittes Argument: auf beobachtbares Picking warten, bis die angegebene Anzahl von Millisekunden erreicht ist; Der Standardwert ist 0. Ein negativer Wert entspricht 0.
- `fromX` – Nur vier int-Formulare: das anfängliche X der Maus in Client-Fensterpixeln.
- `fromY` – Ursprüngliches Maus-Y in den Pixeln des Client-Fensters.
- `toX` – Das End-X der Maus in Pixel.
- `toY` – Das End-Y der Maus in Pixel.

## Rückgabewert

Mit 1..3 int-Argumenten: 1 — die Lift-Anfrage wurde vom Client akzeptiert (mit Timeout>0 wurde auch ein beschäftigter Cursor beobachtet); 0 – Aufzug abgelehnt oder Zeitüberschreitung abgelaufen. Wenn vier Argumente null sind: Es gibt keinen Rückgabewert. Dies ist kein ID-Artikel.

## Verhalten

- Für die Spielübertragung ist die bevorzugte Form id[,amount[,timeout]] gefolgt von DropItem oder einem einzelnen MoveItem.
- Das Formular fromX/fromY/toX/toY verwendet Windows-Mausereignisse: Bewegen, Drücken, Bewegen, Loslassen. Es gibt keine Serverbestätigung und hängt vom tatsächlichen Inhalt/Fokus des Fensters ab.
- Ein besetzter Cursor ist nicht gleichbedeutend mit einer erfolgreichen Übertragung zum Ziel. Erfassung und Freigabe sind separate Aktionen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Nehmen Sie den gesamten Stapel und stecken Sie ihn in Ihren Rucksack – direktes Skript

**Parameter und Ablauf:**

- Beute – serial bis AddObject. amount=0 bedeutet den gesamten Stapel; -1/-1 legt den automatischen Platz im Gump fest.
- DropItem beendet die Erfassung derselben Laufzeit. Eins bedeutet, dass die Anfrage gesendet wurde, nicht die Bestätigung des Servers.

```csharp
if (Truth(UO.Drag("loot", 0)))
{
    var dropped = UO.DropItem("backpack", -1, -1, 0);
    UO.Print("Drop request: " + Convert.ToString(dropped));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Mit begrenzter Wartezeit am Stack teilnehmen – Skriptfunktion

**Parameter und Ablauf:**

- Menge=10 — bis zu zehn Einheiten eines Stapels; Timeout=500 ms.
- 44/55 – Koordinaten im Rucksack, nicht auf der Karte. Wenn der Gegenstand nicht genommen werden kann, wird DropItem nicht aufgerufen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Drag("loot", 10, 500)))
    {
        var dropped = UO.DropItem("backpack", 44, 55, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Überprüfen Sie die beschäftigten Hände, bevor Sie greifen – Skriptunterricht

**Parameter und Ablauf:**

- Ein Drag-Argument bedeutet den gesamten Stapel und Timeout=0.
- Picking prüft den freigegebenen Cursor des Clients. Führen Sie nicht zwei unabhängige Migrationen gleichzeitig durch.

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
        if (Truth(UO.Picking() == 0))
        {
            if (Truth(UO.Drag("loot")))
            {
                var dropped = UO.DropItem("backpack", -1, -1, 0);
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Vier Mauskoordinaten – direktes Skript

**Parameter und Ablauf:**

- Dies sind die Fensterpixel: Start (100,120), Ende (260,180). Es gibt keinen serial, Betrag oder Timeout.
- Nur verwenden, wenn sich die gewünschten Elemente an diesen Stellen befinden; Bei Objekten ist die Adressierung über serial zuverlässiger.

```csharp
UO.Drag(100, 120, 260, 180);
```
