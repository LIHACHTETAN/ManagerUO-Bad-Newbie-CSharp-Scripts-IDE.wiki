[Українська](API-UO-Drop) · [Русский](RU-API-UO-Drop) · [English](EN-API-UO-Drop) · [Deutsch](DE-API-UO-Drop) · [Français](FR-API-UO-Drop) · [Italiano](IT-API-UO-Drop) · [Español](ES-API-UO-Drop) · [繁體中文](ZH-TW-API-UO-Drop) · [日本語](JA-API-UO-Drop) · [한국어](KO-API-UO-Drop)

# UO.Drop

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.Drop(object? arg0);
int UO.Drop(object? arg0, object? arg1);
int UO.Drop(object? arg0, object? arg1, object? arg2);
dynamic UO.Drop(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Führt eine vollständige Übertragung des angegebenen Gegenstands durch, standardmäßig auf den Boden unter dem Charakter.

## Parameter

- `object` – Seriennummer eines bestimmten Elements/Zeichens: Zahl, Hexadezimal-/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus oder gespeicherter Name AddObject. Das ist nicht type. Das Objekt muss geladen sein; Überprüfen Sie vor der Aktion Exists.
- `ObjID` – Seriennummer eines bestimmten Elements/Zeichens: Zahl, Hexadezimal-/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus oder gespeicherter Name AddObject. Das ist nicht type. Das Objekt muss geladen sein; Überprüfen Sie vor der Aktion Exists.
- `count` – Anzahl der Einheiten in einem Stapel. 0 oder ein negativer Wert bedeutet den gesamten Stapel; Das Positive wird durch die verfügbare Menge begrenzt. Es ist NICHT die Anzahl der Stapel, die MassMove begrenzt. In der Kurzform ohne Zählung lautet es 0.
- `Count` – Anzahl der Einheiten in einem Stapel. 0 oder ein negativer Wert bedeutet den gesamten Stapel; Das Positive wird durch die verfügbare Menge begrenzt. Es ist NICHT die Anzahl der Stapel, die MassMove begrenzt. In der Kurzform ohne Zählung lautet es 0.
- `destination` – Nur in der Form mit drei Argumenten: Seriennummer des Containers oder Setname AddObject; backpack/self/my wähle einen Rucksack, receiving/catchbag - SetCatchBag, und ohne einen Rucksack. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sind gültig, wenn sie in den richtigen Container aufgelöst werden. ground oder 0 wählt explizit Land aus; -1 – der gleiche Rucksackwähler. Ein unbekannter oder nicht angegebener Name verursacht einen Fehler, bevor das Element erfasst wird. Ohne Zielargument wird der Rucksack verwendet.
- `X` – Nur in Form mit fünf Argumenten: Welt-X-Ziel auf der Erde.
- `Y` – Welt Y für die Form mit fünf Argumenten.
- `Z` – Welthöhe für die Form mit fünf Argumenten.

## Rückgabewert

int 1 – vollständige Übertragungsanforderung vom Kunden akzeptiert; 0 – fehlgeschlagen. Das mit fünf Argumenten kompatible Formular hat die Metadaten object?, gibt aber tatsächlich auch int 1/0 zurück. Dies ist kein Zurücksetzen des zuvor genommenen DragItem: Verwenden Sie dafür DropItem.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

## Verhalten

- Formulare mit den Argumenten 1, 2, 3 und 5 werden registriert. Es gibt kein Formular mit vier Argumenten.
- Drop(item) überträgt den gesamten Stapel auf den Boden darunter; Drop(item,count) gibt Einheiten an; Drop(item,count,destination) ermöglicht den Container.
- Drop(item,count,X,Y,Z) bedeutet immer Land. Für einen Container mit Gump-Koordinaten verwenden Sie MoveItem.
- Es gelten Hebe-, DropCheckCoord- und Server-Check-Einschränkungen. Das Team wartet nicht auf eine gesonderte Lieferbestätigung.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Der ganze Stapel liegt unter Ihren Füßen – ein direktes Drehbuch

**Parameter und Ablauf:**

- object=loot über AddObject, count=0 standardmäßig.
- Ziel – der aktuelle Punkt des Charakters auf dem Boden.

```csharp
var ok = UO.Drop("loot");
```

### 2. Fünf Einheiten in einem Rucksack – Skriptfunktion

**Parameter und Ablauf:**

- count=5 Einheiten eines Stapels; Ziel=backpack.
- Das dritte Argument hier ist ein Container, nicht X.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.Drop("loot", 5, "backpack");
    return null;
}
```

### 3. Expliziter Punkt am Boden – Szenarioklasse

**Parameter und Ablauf:**

- Ersetzen Sie ObjID durch Ihr serial; Count=0 gesamter Stapel; X/Y/Z=1445/1690/0.
- Für dieses Formular ist der dritte Wert X. Vorläufiges Drag ist nicht erforderlich.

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
        var ok = UO.Drop(0x40001234, 0, 1445, 1690, 0);
        return null;
    }
}
```
