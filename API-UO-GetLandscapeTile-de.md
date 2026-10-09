# UO.GetLandscapeTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest das Land einer Zelle der aktuellen Karte.

## Genaue Syntax

```text
UO.GetLandscapeTile(x:Any, y:Any, map:Any) -> Any
```

## Parameter

- `x` — X Zellen der aktuell geladenen Karte; Weltkoordinate, nicht Position innerhalb des Gumps.
- `y` — Y Zellen der aktuell geladenen Karte; Weltkoordinate, nicht Position innerhalb des Gumps.
- `map` — Kartennummer. Wenn dieses Argument im ausgewählten Formular nicht vorhanden ist, wird die aktuelle Karte verwendet. Der echte Client liest nur Kacheln aus der aktuell geladenen Karte.

## Rückgabewert

Array aus drei Integer: `[0] graphic` - type landet; `[1] z` – Welthöhe der Erde; `[2] flags` – niederwertige 32-Bits von tiledata-Flags. Wenn die Karte/das Plättchen nicht verfügbar ist oder kein Land vorhanden ist, wird ein leeres Array `[]` zurückgegeben. Dies ist eine flache Aufzeichnung, keine Liste mit drei Kacheln.

## Verhalten

- Die Daten beziehen sich auf die aktuell geladene Karte. Eine weitere Karte oder nicht erreichbare Zelle führt zu einem leeren Array. Bei direkten Kachelabfragen können zusätzlich Karteninkongruenzen gemeldet werden. GetWorldCell und GetWorldTilesArray geben ohne eine solche Meldung sofort ein leeres Array zurück.
- Array-Indizes beginnen mit 0. Überprüfen Sie GetArrayLength, bevor Sie das Feld lesen. Z bedeutet Höhe in der Welt; layer ist das Eigentum der Ausrüstung von tiledata und index ist die Seriennummer des Zelleneintrags.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. GetLandscapeTile

Liest das Land einer Zelle der aktuellen Karte. Zu diesem Zeitpunkt werden `GetLandscapeTile` aufgerufen. Die Daten beziehen sich auf die aktuell geladene Karte. Eine weitere Karte oder nicht erreichbare Zelle führt zu einem leeren Array. Bei direkten Kachelabfragen können zusätzlich Karteninkongruenzen gemeldet werden. GetWorldCell und GetWorldTilesArray geben ohne eine solche Meldung sofort ein leeres Array zurück. Array-Indizes beginnen mit 0. Bitte überprüfen Sie GetArrayLength, bevor Sie das Feld lesen. Z bedeutet Höhe in der Welt; layer ist das Eigentum der Ausrüstung von tiledata und index ist die Seriennummer des Zelleneintrags.

```csharp
public InjectionValue GetLandscapeTile(InjectionValue x, InjectionValue y, InjectionValue map)
            => ToArray(bridge.GetLandscapeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetLandscapeTile`.

#### 2. GetLandscapeTile

Die `GetLandscapeTile`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int[] GetLandscapeTile(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
            {
                Error($"UO.GetLandscapeTile: map {map} is not the currently loaded map {_world.MapIndex}");
                return Array.Empty<int>();
            }
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Land land)
                    return new[] { (int)land.Graphic, (int)land.Z, unchecked((int)(ulong)land.TileData.Flags) };
            }
            return Array.Empty<int>();
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetLandscapeTile`.

Ergebnis des externen Teams: Array von drei Integer: `[0] graphic` - type landet; `[1] z` – Welthöhe der Erde; `[2] flags` – niederwertige 32-Bits von tiledata-Flags. Wenn die Karte/das Plättchen nicht verfügbar ist oder kein Land vorhanden ist, wird ein leeres Array `[]` zurückgegeben. Dies ist eine flache Aufzeichnung, keine Liste mit drei Kacheln.


## Beispiele

### Zeigen Sie den Boden unter der Figur

```vb
# Zeigen Sie den Boden unter der Figur
#
# Liest das Land einer Zelle der aktuellen Karte.
#
# Array aus drei Integer: `[0] graphic` - type landet; `[1] z` – Welthöhe der Erde; `[2] flags`
# – niederwertige 32-Bits von tiledata-Flags. Wenn die Karte/das Plättchen nicht verfügbar ist
# oder kein Land vorhanden ist, wird ein leeres Array `[]` zurückgegeben. Dies ist eine flache
# Aufzeichnung, keine Liste mit drei Kacheln.

SUB Main()
    # x/y werden von der Position des Charakters übernommen; map=WorldNum() wählt die aktuelle Karte
    # aus.
    # Vor der Indizierung wird das Vorhandensein von drei Feldern überprüft; land[0] - graphic,
    # land[1] - Z.

    # x/y werden von der Position des Charakters übernommen; map=WorldNum() wählt die aktuelle Karte aus.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        UO.Print('Graphic: ' + CStr(land[0]))
        UO.Print('Ground Z: ' + CStr(land[1]))
    ELSE
        UO.Print('Land is unavailable')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- x/y werden von der Position des Charakters übernommen; map=WorldNum() wählt die aktuelle Karte aus.
- Vor der Indizierung wird das Vorhandensein von drei Feldern überprüft; land[0] - graphic, land[1] - Z.

### Vergleichen Sie die Höhe einer benachbarten Zelle

```vb
# Vergleichen Sie die Höhe einer benachbarten Zelle
#
# Liest das Land einer Zelle der aktuellen Karte.
#
# Array aus drei Integer: `[0] graphic` - type landet; `[1] z` – Welthöhe der Erde; `[2] flags`
# – niederwertige 32-Bits von tiledata-Flags. Wenn die Karte/das Plättchen nicht verfügbar ist
# oder kein Land vorhanden ist, wird ein leeres Array `[]` zurückgegeben. Dies ist eine flache
# Aufzeichnung, keine Liste mit drei Kacheln.

SUB Main()
    # x+1 ist eine Nachbarzelle, y und map bleiben erhalten.
    # deltaZ vergleicht das Land und den Charakter. Hierbei handelt es sich nicht um eine
    # Bestehensprüfung: Brücken und Statik werden getrennt gezählt.

    # x+1 ist eine Nachbarzelle, y und map bleiben erhalten.
    VAR land = UO.GetLandscapeTile(UO.GetX() + 1, UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR deltaZ = land[1] - UO.GetZ()
        UO.Print('Ground height difference: ' + CStr(deltaZ))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- x+1 ist eine Nachbarzelle, y und map bleiben erhalten.
- deltaZ vergleicht das Land und den Charakter. Hierbei handelt es sich nicht um eine Bestehensprüfung: Brücken und Statik werden getrennt gezählt.

### Lesen Sie den Namen des gefundenen Landes

```vb
# Lesen Sie den Namen des gefundenen Landes
#
# Liest das Land einer Zelle der aktuellen Karte.
#
# Array aus drei Integer: `[0] graphic` - type landet; `[1] z` – Welthöhe der Erde; `[2] flags`
# – niederwertige 32-Bits von tiledata-Flags. Wenn die Karte/das Plättchen nicht verfügbar ist
# oder kein Land vorhanden ist, wird ein leeres Array `[]` zurückgegeben. Dies ist eine flache
# Aufzeichnung, keine Liste mit drei Kacheln.

SUB Main()
    # group=0 wählt Land aus; land[0] - graphic.
    # GetTileName gibt Text zurück, während GetLandscapeTile ein Array zurückgibt.

    # group=0 wählt Land aus; land[0] - graphic.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR name = UO.GetTileName(0, land[0])
        UO.Print(name)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- group=0 wählt Land aus; land[0] - graphic.
- GetTileName gibt Text zurück, während GetLandscapeTile ein Array zurückgibt.

---

[ru](API-UO-GetLandscapeTile) · [en](API-UO-GetLandscapeTile-en) · [uk](API-UO-GetLandscapeTile-uk) · [de](API-UO-GetLandscapeTile-de) · [fr](API-UO-GetLandscapeTile-fr) · [it](API-UO-GetLandscapeTile-it) · [es](API-UO-GetLandscapeTile-es) · [zh-tw](API-UO-GetLandscapeTile-zh-tw) · [ja](API-UO-GetLandscapeTile-ja) · [ko](API-UO-GetLandscapeTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
