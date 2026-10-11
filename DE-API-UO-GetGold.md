[Українська](API-UO-GetGold) · [Русский](RU-API-UO-GetGold) · [English](EN-API-UO-GetGold) · [Deutsch](DE-API-UO-GetGold) · [Français](FR-API-UO-GetGold) · [Italiano](IT-API-UO-GetGold) · [Español](ES-API-UO-GetGold) · [繁體中文](ZH-TW-API-UO-GetGold) · [日本語](JA-API-UO-GetGold) · [한국어](KO-API-UO-GetGold)

# UO.GetGold

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetGold();
```

Liest die Goldmenge aus dem Status des aktuellen Charakters.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

int/double ist die nichtnegative Summe 0..4294967295. Bis einschließlich 2147483647 wird int zurückgegeben, oberhalb von double (Double) und stellt genau jede 32-Bit-Ganzzahl ohne Vorzeichen dar. 0 bedeutet auch, dass es keinen aktuell wiederhergestellten Spieler oder empfangenen Betrag gibt. Es geht nicht um bool, ID, Anzahl der Stapel oder Rucksack-/Bank-Bypass.

## Verhalten

- Es gibt keine Parameter. Liest den Cache von Player.Gold von CharacterStatus (0x11). Der Server bestimmt, welches Gold in seinem Zähler enthalten ist; Das Team geht nicht durch die Taschen und fragt nicht nach dem Kontostand. Kein/zerstörter Spieler – 0; Ein vorhandener Geist kann einen Statuswert aufrechterhalten.
- ReadGoldValue liest einmal „bridge.Gold“. Die alte C#-Brücke behält die Int32-Signatur und überträgt UInt32-Bits. Eine ungeprüfte Konvertierung stellt die vorzeichenlose Summe wieder her. Eine kleine Menge wird zu int, eine große Menge zu double. Das höchstwertige Bit macht den Saldo nicht mehr negativ. Die Konvertierung erfolgt lokal, es gibt keine Pakete.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Den erhaltenen Betrag abheben – direktes Skript

**Parameter und Ablauf:**

- Betrag speichert ein Ergebnis; Convert.ToString formatiert es für das Magazin. Gold wird nicht gesucht, getragen oder ausgegeben.

```csharp
var amount = UO.GetGold();
UO.Print("Status gold: " + Convert.ToString(amount));
```

### 2. Volle Funktion CanAfford mit großem Preis – Skriptfunktion

**Parameter und Ablauf:**

- preis=3000000000.0 ist ein Beispiel für den Preis, nicht das Limit. CanAfford(Preis) lehnt einen negativen Preis oder keinen Player ab, liest den Betrag einmal und gibt bool zurück: true oder false, wenn Betrag >= Preis. Der Betrag selbst beträgt nicht bool. Die Funktion ist unten vollständig definiert.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var price = 3000000000.0;
    if (Truth(Truth(CanAfford(price)) == true))
    {
        UO.Print("Local balance is sufficient");
    }
    else
    {
        UO.Print("Local check failed");
    }

    return null;
}

dynamic CanAfford(dynamic price)
{
    if (Truth(price < 0) || Truth(UO.Self() == 0))
    {
        return false;
    }

    var amount = UO.GetGold();
    return amount >= price;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Beobachten Sie die Balance-Änderung – Skriptklasse

**Parameter und Ablauf:**

- Vorher/Nachher trennt UO.Wait(500) Millisekunden. differenz=nachher-vorher kann negativ sein, wenn der Saldo abnimmt; Dies ist kein behobener Überlauf eines vorzeichenlosen Zählers. Zwischenaktualisierungen und Charakteränderungen können unter Umständen übersehen werden.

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
        var before = UO.GetGold();
        await Delay(500);
        var after = UO.GetGold();
        var difference = after - before;
        UO.Print("Balance change: " + Convert.ToString(difference));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
