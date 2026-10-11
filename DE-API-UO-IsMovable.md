[Українська](API-UO-IsMovable) · [Русский](RU-API-UO-IsMovable) · [English](EN-API-UO-IsMovable) · [Deutsch](DE-API-UO-IsMovable) · [Français](FR-API-UO-IsMovable) · [Italiano](IT-API-UO-IsMovable) · [Español](ES-API-UO-IsMovable) · [繁體中文](ZH-TW-API-UO-IsMovable) · [日本語](JA-API-UO-IsMovable) · [한국어](KO-API-UO-IsMovable)

# UO.IsMovable

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.IsMovable(object? arg0);
```

Überprüft lokale Anzeichen der Tragbarkeit eines bekannten Artikels mithilfe der klassischen UO-Auswahlregeln.

## Parameter

- `ObjID` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel.

## Rückgabewert

int 1 – Der Gegenstand wird nicht entfernt, nicht mehrfach und nicht durch die lokale Gewichts-/Beweglichkeitsregel für Gegenstände auf dem Boden blockiert. int 0 - mobile, mehrfach, unbekanntes/entferntes Objekt oder blockiertes Objekt am Boden. 1 garantiert keinen erfolgreichen Drag/MoveItem: Bereich, Zugriff, Cursorstatus und endgültige Serverentscheidung werden separat geprüft.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

## Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach UO.Wait oder einer anderen Aktion können sich das Objekt und seine Flags ändern.
- Am Boden gilt ein Gegenstand als gesperrt, wenn das Gewicht seines Kacheldateneintrags größer als 90 ist und das Flag „Movable server“ fehlt. Für Gewichte 90 und kleiner ist dieses Flag nicht erforderlich.
- Innerhalb eines Containers gilt die Regel, einen Gegenstand auf dem Boden zu blockieren, nicht. Die Gewichtung der Kacheldaten ist hier ein Dienstattribut, nicht GetQuantity und nicht die aktuelle Gewichtung des Zeichens.
- Andere Kundendokumentationen können abweichende Gewichtsbeschreibungen enthalten. Dies beschreibt die eigentliche Regel GameActions.PickUp dieses Clients.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Überprüfen Sie das letzte Element, ohne es zu verschieben – direktes Skript

**Parameter und Ablauf:**

- Artikel – serial des zuletzt verwendeten Artikels. Die Anzahl der beweglichen Dinge ist nicht ihre Menge.
- Das Beispiel holt nichts ab und sendet nichts an den Server.

```csharp
var item = UO.GetSerial("lastobject");
var movable = UO.IsMovable(item);
UO.Print("Locally movable 1/0: " + Convert.ToString(movable));
```

### 2. Schätzen Sie das Vorzeichen und den Abstand getrennt ab – eine Skriptfunktion

**Parameter und Ablauf:**

- Für einen Gegenstand am Boden zeigt GetDistance die bekannte Reichweite des Kunden an.
- Selbst mit beweglichen =1 kann es sein, dass der Gegenstand zu weit entfernt ist. Ein positives Ergebnis bedeutet nicht, dass der Server die Erlaubnis zur Übertragung erteilt hat.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(item)))
    {
        var movable = UO.IsMovable(item);
        var distance = UO.GetDistance(item);
        UO.Print("Movable: " + Convert.ToString(movable));
        UO.Print("Distance: " + Convert.ToString(distance));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Überprüfen Sie den gesamten gefundenen Stack – Skriptklasse

**Parameter und Ablauf:**

- FindType wählt ein serial Gold einer beliebigen Farbe im Rucksack aus.
- IsMovable prüft den gesamten Artikel. GetQuantity liest die Anzahl der Einheiten separat; das Ergebnis IsMovable ersetzt diesen Zähler nicht.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            if (Truth(UO.IsMovable(item)))
            {
                var units = UO.GetQuantity(item);
                UO.Print("Selected stack units: " + Convert.ToString(units));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
