[Українська](API-UO-AddUserStatic) · [Русский](RU-API-UO-AddUserStatic) · [English](EN-API-UO-AddUserStatic) · [Deutsch](DE-API-UO-AddUserStatic) · [Français](FR-API-UO-AddUserStatic) · [Italiano](IT-API-UO-AddUserStatic) · [Español](ES-API-UO-AddUserStatic) · [繁體中文](ZH-TW-API-UO-AddUserStatic) · [日本語](JA-API-UO-AddUserStatic) · [한국어](KO-API-UO-AddUserStatic)

# UO.AddUserStatic

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.AddUserStatic(object? arg0, object? arg1);
int UO.AddUserStatic(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Fügt einen benutzerdefinierten statischen Eintrag zum lokalen Skriptstatus hinzu. Numerisch graphic wird für die lokale Hindernisprüfung durch den Pathfinder verwendet; Das Objekt wird nicht auf dem Server erstellt. Ein Aufruf mit zwei Argumenten und nicht nummeriertem Text behält alte Werte bei und fügt dem Pathfinder keine statische Aufladung hinzu.

## Parameter

- `StaticItem` – numerischer graphic oder alter Textwert.
- `WorldNum` – Index der Karte für die Aufzeichnung oder lokale Statik.
- `graphic` - ID Statik von `0` bis `65535`.
- `z` – Höhe. Beim Hinzufügen zum Pathfinder ist der Wert auf den mit byte gekennzeichneten Bereich begrenzt.
- `hue` - hue; wenn hinzugefügt, begrenzt auf den Bereich von `0` bis `65535`.
- `map` – Kartenindex; Für die Managerverarbeitung ist der Bereich auf `0`–`255` begrenzt.
- `x` – Benutzerdefinierte Statistiken für World X; int. Der Manager akzeptiert Koordinaten innerhalb der aktuell geladenen Karte.
- `y` – Benutzerdefinierte Statistiken für World Y; int. Der Manager akzeptiert Koordinaten innerhalb der aktuell geladenen Karte.

## Rückgabewert

Positives ID des erstellten Eintrags. Für die Sechs-Parameter-Form führen negative `graphic`, `x`, `y` oder `map` sowie `graphic` über `65535` zu `-1`. ID kann an `UO.UserStaticExists`, `UO.RemoveUserStatic` übergeben oder zum Überprüfen/Löschen eines Legacy-Datensatzes verwendet werden. Das zurückgegebene ID allein bestätigt nicht, dass die statische Aufladung sichtbar ist oder auf dem Server angewendet wird.

## Verhalten

- - `UO.AddUserStatic('tree', 0)` – da `tree` keine Zahl ist, speichert ein Paar Originalwerte als Legacy-Datensatz im Laufzeitstatus; Pathfinder verwendet es nicht.
- Ein Zwei-Parameter-Aufruf mit dem numerischen graphic fügt die Statik dieses graphic zu den aktuellen Koordinaten des Zeichens hinzu, wobei `z` und hue des Zeichens `0` sind.
- Der Sechs-Parameter-Aufruf fügt eine Statik mit dem angegebenen graphic, den Koordinaten, der Höhe, hue und der Karte hinzu. Pathfinding berücksichtigt dies nur auf der aktiven Karte und gemäß den graphic-Flags in den Client-Kacheldaten.

Diese Einträge sind lokal für den Skript-Client: Sie erstellen kein Spielobjekt, stellen keine Netzwerkanfrage und ändern keine Shard-Daten.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Speichern Sie das Paar als Legacy-Daten. Text StaticItem stellt kein Hindernis für den Pfadfinder dar. - direktes Drehbuch

**Parameter und Ablauf:**

- Speichern Sie das Paar als Legacy-Daten. Text StaticItem stellt kein Hindernis für den Pfadfinder dar.

```csharp
var legacyId = UO.AddUserStatic("tree", 0);
UO.Print(Convert.ToString(legacyId));
```

### 2. Der numerische Wert graphic wird zur Position des Zeichens auf der aktuellen Karte hinzugefügt. - Skriptfunktion

**Parameter und Ablauf:**

- Der numerische Wert graphic wird zur Position des Zeichens auf der aktuellen Karte hinzugefügt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var staticId = UO.AddUserStatic(0x0CCA, UO.GetWorldNum());
    UO.Print(Convert.ToString(staticId));
    return null;
}
```

### 3. Fügen Sie der angegebenen Position und der angegebenen Karte explizit lokales statisches graphic hinzu. - Skriptklasse

**Parameter und Ablauf:**

- Fügen Sie der angegebenen Position und der angegebenen Karte explizit lokales statisches graphic hinzu.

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
        var staticId = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.GetWorldNum());
        UO.Print(Convert.ToString(staticId));
        return null;
    }
}
```
