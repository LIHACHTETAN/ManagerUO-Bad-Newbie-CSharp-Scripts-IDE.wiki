[Українська](API-UO-MoveItem) · [Русский](RU-API-UO-MoveItem) · [English](EN-API-UO-MoveItem) · [Deutsch](DE-API-UO-MoveItem) · [Français](FR-API-UO-MoveItem) · [Italiano](IT-API-UO-MoveItem) · [Español](ES-API-UO-MoveItem) · [繁體中文](ZH-TW-API-UO-MoveItem) · [日本語](JA-API-UO-MoveItem) · [한국어](KO-API-UO-MoveItem)

# UO.MoveItem

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.MoveItem(object? arg0);
int UO.MoveItem(object? arg0, object? arg1);
int UO.MoveItem(object? arg0, object? arg1, object? arg2);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
```

Transportiert einen bestimmten Gegenstand/Stapel durch serial: gefangen und in einen Behälter oder auf den Boden fallen gelassen.

## Parameter

- `id` – Seriennummer eines bestimmten Elements/Zeichens: Zahl, Hexadezimal-/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus oder gespeicherter Name AddObject. Das ist nicht type. Das Objekt muss geladen sein; Überprüfen Sie vor der Aktion Exists.
- `item` – Seriennummer eines bestimmten Elements/Zeichens: Zahl, Hexadezimal-/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus oder gespeicherter Name AddObject. Das ist nicht type. Das Objekt muss geladen sein; Überprüfen Sie vor der Aktion Exists.
- `amount` – Anzahl der Einheiten in einem Stapel. 0 oder ein negativer Wert bedeutet den gesamten Stapel; Das Positive wird durch die verfügbare Menge begrenzt. Es ist NICHT die Anzahl der Stapel, die MassMove begrenzt. Der Standardwert ist 0.
- `targetContainer` – Seriennummer des Containers oder Setname AddObject; backpack/self/my wähle einen Rucksack, receiving/catchbag - SetCatchBag, und ohne einen Rucksack. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sind gültig, wenn sie in den richtigen Container aufgelöst werden. ground oder 0 wählt explizit Land aus; -1 – der gleiche Rucksackwähler. Ein unbekannter oder nicht angegebener Name verursacht einen Fehler, bevor das Element erfasst wird. Ohne Zielargument wird der Rucksack verwendet.
- `container` – Seriennummer des Containers oder Setname AddObject; backpack/self/my wähle einen Rucksack, receiving/catchbag - SetCatchBag, und ohne einen Rucksack. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sind gültig, wenn sie in den richtigen Container aufgelöst werden. ground oder 0 wählt explizit Land aus; -1 – der gleiche Rucksackwähler. Ein unbekannter oder nicht angegebener Name verursacht einen Fehler, bevor das Element erfasst wird. Ohne Zielargument wird der Rucksack verwendet.
- `x` – Mit einem Container – X im Gump, Standard 65535 (automatisch). Am Boden – Welt X, Standardcharakter X.
- `y` — Y im Gump oder Welt Y; Standardmäßig ist 65535 für Container oder Y-Zeichen für Land.
- `z` – Höhe, standardmäßig 0 in einem Container oder Z eines Charakters auf dem Boden.
- `timeout` – Siebtes Argument: maximale Wartezeit in ms, Standard 1000; ein negativer Wert entspricht 0. Wird nur mit dem achten waitConfirmation=true verwendet.
- `waitConfirmation` – Achtes Argument: true/1 beinhaltet die Erwartung einer beobachteten Veränderung in der Welt; false/0 (Standard) gibt das Ergebnis des Sendens einer Anfrage zurück.

## Rückgabewert

int 1 – der Client hat die Erfassungs- und Rücksetzanforderung akzeptiert; 0 – Die Anfrage konnte nicht abgeschlossen werden. Bei waitConfirmation=true ist zusätzlich eine beobachtbare Änderung des Containers/der Koordinaten oder eine Verringerung des ursprünglichen Stapels erforderlich. Dies ist nicht der serial des neuen Stapels und nicht die Anzahl der übertragenen Gegenstände. Der Server kann den Betrieb verweigern.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

## Verhalten

- Alle Argumentlängen von 1 bis 8 werden unterstützt. Bei gegebenem x können Sie y/z weglassen: Für sie werden die beschriebenen Standardwerte verwendet.
- Der bekannte Zielname wird vor der Erfassung aufgelöst. Verwenden Sie für Erde explizit „ground/0“; Ein Tippfehler im Namen sollte den Artikel nicht auf den Boden werfen.
- Der Gegenstand kann sich in einer Truhe, einer Tasche oder einem Rucksack befinden: ground legt den Zielort auf dem Boden fest, unabhängig vom Originalbehälter. Das erste Argument gibt den serial des Gegenstands selbst an, nicht die Truhe oder type. Das Team führt den Tackling selbst aus; Es ist nicht erforderlich, das Element zuerst mit der Maus anzufassen.
- Wenn DropCheckCoord eingeschaltet ist, wird das Ablassen auf den Boden über zwei Zellen hinaus abgelehnt. Zusätzlich prüft der Server die Verfügbarkeit von Speicherplatz. X/Y sind Kartenzellen, keine Gump-Pixel; Z – Höhe der ausgewählten Fläche, einschließlich Negativ. Bei einem Container bedeutet X/Y immer noch die Position innerhalb seines Gummis.
- Beim Warten auf Bestätigung wird der Zustand der Welt des Kunden verwendet: für einen Teilstapel eine Mengenreduzierung, für einen Ganzen einen Container und für den Boden ein anderes X/Y/Z. Die genaue Lage des Kaugummis im Inneren des Behälters wird durch diese Erwartung nicht bestätigt; Verschwindende/verschmelzende Stapel können die Überprüfung erschweren.
- Dies ist keine Bestätigung einer separaten Transaktion ID. Wenn sich der Artikel bereits im selben Container befand, beweist die Zuordnung des Containers nicht, dass es sich um eine neue Bewegung innerhalb des Gumps handelt.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Der gesamte Gegenstand im Rucksack ist ein direktes Skript

**Parameter und Ablauf:**

- Beute – Name AddObject; Betrag fehlt und entspricht 0, Ziel ist Rucksack.
- Es wird ein Artikel/Stapel übertragen, nicht alle Artikel eines bestimmten Typs.

```csharp
var ok = UO.MoveItem("loot");
UO.Print("Move request: " + Convert.ToString(ok));
```

### 2. Teil des Stapels an einen bestimmten Ort der Truhe – Skriptfunktion

**Parameter und Ablauf:**

- Menge=10 Einheiten eines Stapels, Truhe ist der Name des Behälters, x/y=60/70 im Gump, z=0.
- Die Menge hat nicht den von MassMove übernommenen Wert „zehn Stapel“.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.MoveItem("loot", 10, "chest", 60, 70, 0);
    return null;
}
```

### 3. Das Land unter dem Charakter ist eine Szenarioklasse

**Parameter und Ablauf:**

- ground wählt explizit Land aus; fehlende X/Y/Z werden aus dem Zeichen übernommen.
- Übergeben Sie für einen anderen Punkt dessen Weltkoordinaten unter Berücksichtigung der Entfernung und DropCheckCoord.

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
        var ok = UO.MoveItem("loot", 0, "ground");
        return null;
    }
}
```

### 4. Von der Truhe bis zum Boden neben der Figur – direktes Drehbuch

**Parameter und Ablauf:**

- ground_item – serial des ausgewählten Gegenstands in einer offenen Truhe gespeichert. Die ursprüngliche Truhe wird nicht als separater Parameter übergeben. amount=0 nimmt den gesamten Stapel; Beispielsweise nimmt 10 bis zu zehn Einheiten dieses Stapels ein.
- ground wählt eindeutig Land aus. x/y – absolute Koordinaten der Zelle eine Zelle entlang X vom Zeichen entfernt; z wird aus dem Zeichen übernommen und ist geeignet, wenn die angrenzende Fläche auf gleicher Höhe liegt. Stellen Sie auf einer Treppe, einem Tisch oder einem anderen Boden den tatsächlichen Z der gewünschten Oberfläche ein.
- sent=1 bedeutet das Senden einer Anfrage durch den Client; Ohne den achten Parameter wird keine Serverbestätigung erwartet. Der Wert 0 bedeutet, dass die Anfrage fehlgeschlagen ist. Dies ist das numerische Flag int 1/0: Scheck gesendet != 0 oder gesendet == 0; Der Vergleich mit bool ist ungültig.
- Um direkt vor Ihren Füßen zurückzusetzen, reicht UO.MoveItem('ground_item', 0, 'ground'): Alle drei Koordinaten werden vom Charakter übernommen. Um es in einer Truhe zu platzieren, geben Sie anstelle von ground serial/den Namen der Truhe und die Koordinaten ihres Zahnfleisches an.

```csharp
UO.AddObject("ground_item");
var x = UO.GetX() + 1;
var y = UO.GetY();
var z = UO.GetZ();
var sent = UO.MoveItem("ground_item", 0, "ground", x, y, z);
if (Truth(sent == 1))
{
    UO.Print("Ground move request sent");
}
else
{
    UO.Print("Ground move request was not sent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 5. Beobachtbare Bestätigung anfordern – Skriptfunktion

**Parameter und Ablauf:**

- timeout=1500 ms wird verwendet, weil waitConfirmation=true. x/y=-1 – automatische Platzierung.
- 0 kann auf eine Zeitüberschreitung für eine bereits gesendete Anfrage hinweisen. Wiederholen Sie die Übertragung nicht blind; Bitte überprüfen Sie zunächst den aktuellen Zustand des Artikels.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.MoveItem("loot", 0, "backpack", -1, -1, 0, 1500, true);
    if (Truth(ok == 0))
    {
        UO.Print("Move was rejected or not confirmed");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
