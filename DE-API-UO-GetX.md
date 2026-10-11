[Українська](API-UO-GetX) · [Русский](RU-API-UO-GetX) · [English](EN-API-UO-GetX) · [Deutsch](DE-API-UO-GetX) · [Français](FR-API-UO-GetX) · [Italiano](IT-API-UO-GetX) · [Español](ES-API-UO-GetX) · [繁體中文](ZH-TW-API-UO-GetX) · [日本語](JA-API-UO-GetX) · [한국어](KO-API-UO-GetX)

# UO.GetX

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.GetX();
int UO.GetX(object? arg0);
```

Liest das X-Feld des geladenen Objekts oder des aktuellen Zeichens.

## Parameter

- `id` ist die Seriennummer/ID des Objekts, nicht graphic/type. Zahl, Hex-String, Standardname self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse oder Name AddObject. Der Alias ​​muss festgelegt werden; Die Existenz wird durch Exists überprüft. Das registrierte Formular ohne Argumente verwendet self.
- `ObjID` ist die Seriennummer/ID des Objekts, nicht graphic/type. Zahl, Hex-String, Standardname self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse oder Name AddObject. Der Alias ​​muss festgelegt werden; Die Existenz wird durch Exists überprüft. Das registrierte Formular ohne Argumente verwendet self.

## Rückgabewert

int ist die X-Koordinate. Für ein unbekanntes Objekt wird 0 zurückgegeben. Null ist auch eine gültige Koordinate. Gemessen in Zellen für Weltobjekte; Dies sind keine Bildschirmpixel.

## Verhalten

- Es werden die aktuellsten, dem Client bereits bekannten Daten gelesen; Die Update-Anfrage wird nicht an den Server gesendet.
- Ein unbekanntes Objekt und eine Eigenschaft, die noch nicht abgerufen wurde, können einen Null-/leeren Wert haben. Überprüfen Sie Exists und die Bedingungen einer bestimmten Aktion.
- Für eine Figur oder ein Objekt auf dem Boden ist dies die Weltkoordinate. Der Gegenstand im Behälter hat eine X/Y-Position innerhalb des Gummis; Der Befehl übersetzt sie nicht in die Weltkoordinaten des Besitzers.
- Die aktuelle Koordinate des Objekts wird gelesen. Ausstehende Schritte werden durch diesen Befehl nicht in Routenberechnungen umgewandelt.

## Beispiel .csx

```csharp
int x = UO.GetX();
UO.Print($"X = {x}");
```

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Lesen Sie Ihr Koordinaten-Direktskript

**Parameter und Ablauf:**

- Das Formular ohne Argument wählt self, das aktuelle Zeichen.
- Position enthält die Koordinate X, nicht serial.

```csharp
var position = UO.GetX();
UO.Print("X: " + Convert.ToString(position));
```

### 2. Mit ausgewähltem Zeichen vergleichen – Skriptfunktion

**Parameter und Ablauf:**

- lasttarget sollte auf den geladenen Charakter oder Gegenstand auf dem Boden zeigen.
- Delta – Differenz entlang einer Achse. Es kommt nicht auf die Länge der Strecke an; Der Wert kann negativ sein.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var other = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(other)))
    {
        var delta = UO.GetX(other) - UO.GetX();
        UO.Print("Difference: " + Convert.ToString(delta));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Merken Sie sich den Punkt und vergleichen Sie ihn später – Skriptklasse

**Parameter und Ablauf:**

- id="self" ist eine explizite Form der Zeichenauswahl. UO.Wait=500 Millisekunden.
- Der Vergleich zeigt nur die Änderung in der X-Achse. Änderungen in der anderen Achse oder Drehung werden hier nicht berücksichtigt.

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
        var before = UO.GetX("self");
        await Delay(500);
        var after = UO.GetX("self");
        if (Truth(before != after))
        {
            UO.Print("Coordinate changed");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
