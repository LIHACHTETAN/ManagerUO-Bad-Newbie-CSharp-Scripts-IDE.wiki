# UO.GetStaticTiles

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest Einträge über dem Boden in einer Zelle der aktuellen Karte.

## Genaue Syntax

```text
UO.GetStaticTiles(x:Any, y:Any, map:Any) -> Any
```

## Parameter

- `x` — X Zellen der aktuell geladenen Karte; Weltkoordinate, nicht Position innerhalb des Gumps.
- `y` — Y Zellen der aktuell geladenen Karte; Weltkoordinate, nicht Position innerhalb des Gumps.
- `map` — Kartennummer. Wenn dieses Argument im ausgewählten Formular nicht vorhanden ist, wird die aktuelle Karte verwendet. Der echte Client liest nur Kacheln aus der aktuell geladenen Karte.

## Rückgabewert

Array ist eine flache Folge von Integer-Tripeln `[graphic0, z0, hue0, graphic1, z1, hue1, …]`. Die Anzahl der Einträge entspricht der Länge des Arrays / 3. Für den Eintrag i ist graphic in `[i*3]`, Z in `[i*3+1]`, hue in `[i*3+2]`. Ein leeres Array bedeutet keine Einträge oder eine unzugängliche Karte/Zelle. Serial und Layer-Nummer werden hier nicht zurückgegeben.

## Verhalten

- Die Daten beziehen sich auf die aktuell geladene Karte. Eine weitere Karte oder nicht erreichbare Zelle führt zu einem leeren Array. Bei direkten Kachelabfragen können zusätzlich Karteninkongruenzen gemeldet werden. GetWorldCell und GetWorldTilesArray geben ohne eine solche Meldung sofort ein leeres Array zurück.
- Array-Indizes beginnen mit 0. Überprüfen Sie GetArrayLength, bevor Sie das Feld lesen. Z bedeutet Höhe in der Welt; layer ist das Eigentum der Ausrüstung von tiledata und index ist die Seriennummer des Zelleneintrags.
- Der aktuelle bridge listet Static, Multi und Welt-Item in der Zellkette auf. Der Name des Befehls beschränkt das Ergebnis nicht ausschließlich auf statics.mul-Datensätze. Die Kettenreihenfolge garantiert keine Sortierung nach Z.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. GetStaticTiles

Liest Einträge über dem Boden in einer Zelle der aktuellen Karte. Zu diesem Zeitpunkt werden `GetStaticTiles` aufgerufen. Die Daten beziehen sich auf die aktuell geladene Karte. Eine weitere Karte oder nicht erreichbare Zelle führt zu einem leeren Array. Bei direkten Kachelabfragen können zusätzlich Karteninkongruenzen gemeldet werden. GetWorldCell und GetWorldTilesArray geben ohne eine solche Meldung sofort ein leeres Array zurück. Array-Indizes beginnen mit 0. Bitte überprüfen Sie GetArrayLength, bevor Sie das Feld lesen. Z bedeutet Höhe in der Welt; layer ist das Eigentum der Ausrüstung von tiledata und index ist die Seriennummer des Zelleneintrags. Der aktuelle bridge listet Static, Multi und Welt-Item in der Zellkette auf. Der Name des Befehls beschränkt das Ergebnis nicht ausschließlich auf statics.mul-Datensätze. Die Kettenreihenfolge garantiert keine Sortierung nach Z.

```csharp
public InjectionValue GetStaticTiles(InjectionValue x, InjectionValue y, InjectionValue map)
            => ToArray(bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetStaticTiles`.

#### 2. GetStaticTiles

Die `GetStaticTiles`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int[] GetStaticTiles(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
            {
                Error($"UO.GetStaticTiles: map {map} is not the currently loaded map {_world.MapIndex}");
                return Array.Empty<int>();
            }
            var result = new List<int>();
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Static or Multi or Item)
                {
                    result.Add(tile.Graphic);
                    result.Add(tile.Z);
                    result.Add(tile.Hue);
                }
            }
            return result.ToArray();
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetStaticTiles`.

Das Ergebnis des externen Befehls: Array ist eine flache Folge von Integer-Tripeln `[graphic0, z0, hue0, graphic1, z1, hue1, …]`. Die Anzahl der Einträge entspricht der Länge des Arrays / 3. Für den Eintrag i ist graphic in `[i*3]`, Z in `[i*3+1]`, hue in `[i*3+2]`. Ein leeres Array bedeutet keine Einträge oder eine unzugängliche Karte/Zelle. Serial und Layer-Nummer werden hier nicht zurückgegeben.


## Beispiele

### Zelleneinträge zählen

```vb
# Zelleneinträge zählen
#
# Liest Einträge über dem Boden in einer Zelle der aktuellen Karte.
#
# Array ist eine flache Folge von Integer-Tripeln `[graphic0, z0, hue0, graphic1, z1, hue1, …]`.
# Die Anzahl der Einträge entspricht der Länge des Arrays / 3. Für den Eintrag i ist graphic in
# `[i*3]`, Z in `[i*3+1]`, hue in `[i*3+2]`. Ein leeres Array bedeutet keine Einträge oder eine
# unzugängliche Karte/Zelle. Serial und Layer-Nummer werden hier nicht zurückgegeben.

SUB Main()
    # x/y/map wählt die aktuelle Zelle aus.
    # Die Länge des Arrays ist die Anzahl der Felder. Die Division durch 3 ergibt die Anzahl der
    # Datensätze.

    # x/y/map wählt die aktuelle Zelle aus.
    VAR tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum())
    VAR count = GetArrayLength(tiles) / 3
    UO.Print('Tile records: ' + CStr(count))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- x/y/map wählt die aktuelle Zelle aus.
- Die Länge des Arrays ist die Anzahl der Felder. Die Division durch 3 ergibt die Anzahl der Datensätze.

### Iterieren Sie über graphic und die Höhe aller Datensätze

```vb
# Iterieren Sie über graphic und die Höhe aller Datensätze
#
# Liest Einträge über dem Boden in einer Zelle der aktuellen Karte.
#
# Array ist eine flache Folge von Integer-Tripeln `[graphic0, z0, hue0, graphic1, z1, hue1, …]`.
# Die Anzahl der Einträge entspricht der Länge des Arrays / 3. Für den Eintrag i ist graphic in
# `[i*3]`, Z in `[i*3+1]`, hue in `[i*3+2]`. Ein leeres Array bedeutet keine Einträge oder eine
# unzugängliche Karte/Zelle. Serial und Layer-Nummer werden hier nicht zurückgegeben.

SUB Main()
    # offset ist der Index des ersten Feldes des nächsten Tripels, erhöht um 3.
    # Die offset+2-Prüfung schützt das Lesen des gesamten Datensatzes.

    # offset ist der Index des ersten Feldes des nächsten Tripels, erhöht um 3.
    VAR tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum())
    VAR offset = 0
    WHILE offset + 2 < GetArrayLength(tiles)
        UO.Print('Type: ' + CStr(tiles[offset]) + ', Z: ' + CStr(tiles[offset + 1]))
        offset = offset + 3
    WEND
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- offset ist der Index des ersten Feldes des nächsten Tripels, erhöht um 3.
- Die offset+2-Prüfung schützt das Lesen des gesamten Datensatzes.

### Lesen Sie den ersten Eintrag von hue

```vb
# Lesen Sie den ersten Eintrag von hue
#
# Liest Einträge über dem Boden in einer Zelle der aktuellen Karte.
#
# Array ist eine flache Folge von Integer-Tripeln `[graphic0, z0, hue0, graphic1, z1, hue1, …]`.
# Die Anzahl der Einträge entspricht der Länge des Arrays / 3. Für den Eintrag i ist graphic in
# `[i*3]`, Z in `[i*3+1]`, hue in `[i*3+2]`. Ein leeres Array bedeutet keine Einträge oder eine
# unzugängliche Karte/Zelle. Serial und Layer-Nummer werden hier nicht zurückgegeben.

SUB Main()
    # x+1 wählt eine benachbarte Zelle aus.
    # tiles[2] – Farbe des ersten Datensatzes; Dies ist nicht die dritte Kachel.

    # x+1 wählt eine benachbarte Zelle aus.
    VAR tiles = UO.GetStaticTiles(UO.GetX() + 1, UO.GetY(), UO.WorldNum())
    IF GetArrayLength(tiles) >= 3 THEN
        VAR hue = tiles[2]
        UO.Print('First tile hue: ' + CStr(hue))
    ELSE
        UO.Print('No tile records')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- x+1 wählt eine benachbarte Zelle aus.
- tiles[2] – Farbe des ersten Datensatzes; Dies ist nicht die dritte Kachel.

---

[ru](API-UO-GetStaticTiles) · [en](API-UO-GetStaticTiles-en) · [uk](API-UO-GetStaticTiles-uk) · [de](API-UO-GetStaticTiles-de) · [fr](API-UO-GetStaticTiles-fr) · [it](API-UO-GetStaticTiles-it) · [es](API-UO-GetStaticTiles-es) · [zh-tw](API-UO-GetStaticTiles-zh-tw) · [ja](API-UO-GetStaticTiles-ja) · [ko](API-UO-GetStaticTiles-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
