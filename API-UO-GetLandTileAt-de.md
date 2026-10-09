# UO.GetLandTileAt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Gibt den erweiterten Grundbucheintrag der ausgewählten Zelle zurück.

## Genaue Syntax

```text
UO.GetLandTileAt(x:Any, y:Any) -> Any
UO.GetLandTileAt(x:Any, y:Any, map:Any) -> Any
```

## Parameter

- `x` — X Zellen der aktuell geladenen Karte; Weltkoordinate, nicht Position innerhalb des Gumps.
- `y` — Y Zellen der aktuell geladenen Karte; Weltkoordinate, nicht Position innerhalb des Gumps.
- `map` — Kartennummer. Wenn dieses Argument im ausgewählten Formular nicht vorhanden ist, wird die aktuelle Karte verwendet. Der echte Client liest nur Kacheln aus der aktuell geladenen Karte.

## Rückgabewert

Array aus 11-Feldern eines Datensatzes; Indizes beginnen mit 0:

- `[0] kind` - String: "land", "static" oder "object".
- `[1] serial` - Integer: Dynamisches Element serial; für land/static ist gleich 0.
- `[2] graphic` - Integer: type-Grafiken.
- `[3] x`, `[4] y` - Integer: Weltkoordinaten der Zelle.
- `[5] z` - Integer: Weltbasishöhe.
- `[6] hue` - Integer: Farbe, in Bodennähe 0.
- `[7] flags` - Integer: niederwertige 32-Flagbits tiledata.
- `[8] name` - String: Name von tiledata.
- `[9] layer` - Integer: eine Ausrüstungsschicht von tiledata, in Bodennähe 0; kein statischer Index.
- `[10] height` - Integer: Höhe von graphic von tiledata, in Bodennähe 0; nicht die Koordinate Z.

Ein leeres `[]`-Array bedeutet keinen Eintrag oder eine nicht zugängliche Karte/Zelle. Für GetStaticTileAt ergibt negativ/zu groß index auch `[]`; Der Indexüberlauf wählt nicht den Eintrag einer anderen Person aus.

## Verhalten

- Die Daten beziehen sich auf die aktuell geladene Karte. Eine weitere Karte oder nicht erreichbare Zelle führt zu einem leeren Array. Bei direkten Kachelabfragen können zusätzlich Karteninkongruenzen gemeldet werden. GetWorldCell und GetWorldTilesArray geben ohne eine solche Meldung sofort ein leeres Array zurück.
- Array-Indizes beginnen mit 0. Überprüfen Sie GetArrayLength, bevor Sie das Feld lesen. Z bedeutet Höhe in der Welt; layer ist das Eigentum der Ausrüstung von tiledata und index ist die Seriennummer des Zelleneintrags.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. GetLandTileAt

Gibt den erweiterten Grundbucheintrag der ausgewählten Zelle zurück. Die Daten beziehen sich auf die aktuell geladene Karte. Eine weitere Karte oder nicht erreichbare Zelle führt zu einem leeren Array. Bei direkten Kachelabfragen können zusätzlich Karteninkongruenzen gemeldet werden. GetWorldCell und GetWorldTilesArray geben ohne eine solche Meldung sofort ein leeres Array zurück. Array-Indizes beginnen mit 0. Überprüfen Sie GetArrayLength, bevor Sie das Feld lesen. Z bedeutet Höhe in der Welt; layer ist das Eigentum der Ausrüstung von tiledata und index ist die Seriennummer des Zelleneintrags.

```csharp
public InjectionValue GetLandTileAt(InjectionValue x, InjectionValue y)
            => GetLandTileAt(x, y, new InjectionValue(bridge.WorldNumber));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetLandTileAt`.

#### 2. GetLandTileAt

Die `GetLandTileAt`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `GetLandscapeTile` aufgerufen.

```csharp
public InjectionValue GetLandTileAt(InjectionValue x, InjectionValue y, InjectionValue map)
        {
            int cellX = NumberConversions.ToInt(x);
            int cellY = NumberConversions.ToInt(y);
            int world = NumberConversions.ToInt(map);
            int[] land = bridge.GetLandscapeTile(cellX, cellY, world) ?? Array.Empty<int>();
            return land.Length >= 2
                ? BuildWorldTileRecord("land", 0, land[0], cellX, cellY, land[1], 0, 0)
                : new InjectionValue(Array.Empty<InjectionValue>());
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetLandTileAt`.

#### 3. GetLandscapeTile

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

Ergebnis des externen Befehls: Array aus 11-Feldern eines Datensatzes; Indizes beginnen mit 0:

- `[0] kind` - String: "land", "static" oder "object".
- `[1] serial` - Integer: Dynamisches Element serial; für land/static ist gleich 0.
- `[2] graphic` - Integer: type-Grafiken.
- `[3] x`, `[4] y` - Integer: Weltkoordinaten der Zelle.
- `[5] z` - Integer: Weltbasishöhe.
- `[6] hue` - Integer: Farbe, in Bodennähe 0.
- `[7] flags` - Integer: niederwertige 32-Flagbits tiledata.
- `[8] name` - String: Name von tiledata.
- `[9] layer` - Integer: eine Ausrüstungsschicht von tiledata, in Bodennähe 0; kein statischer Index.
- `[10] height` - Integer: Höhe von graphic von tiledata, in Bodennähe 0; nicht die Koordinate Z.

Ein leeres `[]`-Array bedeutet keinen Eintrag oder eine nicht zugängliche Karte/Zelle. Für GetStaticTileAt ergibt negativ/zu groß index auch `[]`; Der Indexüberlauf wählt nicht den Eintrag einer anderen Person aus.


## Beispiele

### Lesen Sie type, Z und schichten Sie sie separat

```vb
# Lesen Sie type, Z und schichten Sie sie separat
#
# Gibt den erweiterten Grundbucheintrag der ausgewählten Zelle zurück.
#
# Array aus 11-Feldern eines Datensatzes; Indizes beginnen mit 0:
#
# - `[0] kind` - String: "land", "static" oder "object".
# - `[1] serial` - Integer: Dynamisches Element serial; für land/static ist gleich 0.
# - `[2] graphic` - Integer: type-Grafiken.
# - `[3] x`, `[4] y` - Integer: Weltkoordinaten der Zelle.
# - `[5] z` - Integer: Weltbasishöhe.
# - `[6] hue` - Integer: Farbe, in Bodennähe 0.
# - `[7] flags` - Integer: niederwertige 32-Flagbits tiledata.
# - `[8] name` - String: Name von tiledata.
# - `[9] layer` - Integer: eine Ausrüstungsschicht von tiledata, in Bodennähe 0; kein statischer
# Index.
# - `[10] height` - Integer: Höhe von graphic von tiledata, in Bodennähe 0; nicht die Koordinate
# Z.
#
# Ein leeres `[]`-Array bedeutet keinen Eintrag oder eine nicht zugängliche Karte/Zelle. Für
# GetStaticTileAt ergibt negativ/zu groß index auch `[]`; Der Indexüberlauf wählt nicht den
# Eintrag einer anderen Person aus.

SUB Main()
    # x/y – Zeichenposition; Die Karte wird automatisch abgesenkt und ausgewählt. Für
    # GetStaticTileAt bedeutet index=0 den ersten Eintrag.
    # Die Felder [2], [5], [9] haben unterschiedliche Bedeutungen; Alle sind schreibgeschützt,
    # nachdem die Länge von 11 überprüft wurde.

    # x/y – Zeichenposition; Die Karte wird automatisch abgesenkt und ausgewählt. Für GetStaticTileAt bedeutet index=0 den ersten Eintrag.
    VAR tile = UO.GetLandTileAt(UO.GetX(), UO.GetY())
    IF GetArrayLength(tile) = 11 THEN
        UO.Print('Type: ' + CStr(tile[2]))
        UO.Print('World Z: ' + CStr(tile[5]))
        UO.Print('Equipment layer: ' + CStr(tile[9]))
    ELSE
        UO.Print('Tile is unavailable')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- x/y – Zeichenposition; Die Karte wird automatisch abgesenkt und ausgewählt. Für GetStaticTileAt bedeutet index=0 den ersten Eintrag.
- Die Felder [2], [5], [9] haben unterschiedliche Bedeutungen; Alle sind schreibgeschützt, nachdem die Länge von 11 überprüft wurde.

### Rufen Sie den Namen und die Größe graphic ab

```vb
# Rufen Sie den Namen und die Größe graphic ab
#
# Gibt den erweiterten Grundbucheintrag der ausgewählten Zelle zurück.
#
# Array aus 11-Feldern eines Datensatzes; Indizes beginnen mit 0:
#
# - `[0] kind` - String: "land", "static" oder "object".
# - `[1] serial` - Integer: Dynamisches Element serial; für land/static ist gleich 0.
# - `[2] graphic` - Integer: type-Grafiken.
# - `[3] x`, `[4] y` - Integer: Weltkoordinaten der Zelle.
# - `[5] z` - Integer: Weltbasishöhe.
# - `[6] hue` - Integer: Farbe, in Bodennähe 0.
# - `[7] flags` - Integer: niederwertige 32-Flagbits tiledata.
# - `[8] name` - String: Name von tiledata.
# - `[9] layer` - Integer: eine Ausrüstungsschicht von tiledata, in Bodennähe 0; kein statischer
# Index.
# - `[10] height` - Integer: Höhe von graphic von tiledata, in Bodennähe 0; nicht die Koordinate
# Z.
#
# Ein leeres `[]`-Array bedeutet keinen Eintrag oder eine nicht zugängliche Karte/Zelle. Für
# GetStaticTileAt ergibt negativ/zu groß index auch `[]`; Der Indexüberlauf wählt nicht den
# Eintrag einer anderen Person aus.

SUB Main()
    # Es werden die gleichen Koordinaten verwendet; GetStaticTileAt liest index=0.
    # tile[8] ist die Namenszeichenfolge, tile[10] ist die Höhenabmessung von tiledata, nicht von
    # der Basis Z.

    # Es werden die gleichen Koordinaten verwendet; GetStaticTileAt liest index=0.
    VAR tile = UO.GetLandTileAt(UO.GetX(), UO.GetY())
    IF GetArrayLength(tile) = 11 THEN
        UO.Print(tile[8])
        UO.Print('Graphic height: ' + CStr(tile[10]))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es werden die gleichen Koordinaten verwendet; GetStaticTileAt liest index=0.
- tile[8] ist die Namenszeichenfolge, tile[10] ist die Höhenabmessung von tiledata, nicht von der Basis Z.

### Bereiten Sie das Ziel mithilfe von type und Koordinaten vor

```vb
# Bereiten Sie das Ziel mithilfe von type und Koordinaten vor
#
# Gibt den erweiterten Grundbucheintrag der ausgewählten Zelle zurück.
#
# Array aus 11-Feldern eines Datensatzes; Indizes beginnen mit 0:
#
# - `[0] kind` - String: "land", "static" oder "object".
# - `[1] serial` - Integer: Dynamisches Element serial; für land/static ist gleich 0.
# - `[2] graphic` - Integer: type-Grafiken.
# - `[3] x`, `[4] y` - Integer: Weltkoordinaten der Zelle.
# - `[5] z` - Integer: Weltbasishöhe.
# - `[6] hue` - Integer: Farbe, in Bodennähe 0.
# - `[7] flags` - Integer: niederwertige 32-Flagbits tiledata.
# - `[8] name` - String: Name von tiledata.
# - `[9] layer` - Integer: eine Ausrüstungsschicht von tiledata, in Bodennähe 0; kein statischer
# Index.
# - `[10] height` - Integer: Höhe von graphic von tiledata, in Bodennähe 0; nicht die Koordinate
# Z.
#
# Ein leeres `[]`-Array bedeutet keinen Eintrag oder eine nicht zugängliche Karte/Zelle. Für
# GetStaticTileAt ergibt negativ/zu groß index auch `[]`; Der Indexüberlauf wählt nicht den
# Eintrag einer anderen Person aus.

SUB Main()
    # WaitTargetTile empfängt graphic, x, y, z aus den Feldern 2…5.
    # Dies ist nur eine Vorbereitung für das nächste target. Das Beispiel löst kein Werkzeug oder
    # Zauber aus. serial=0 für Statik sollte nicht als ID des Elements übergeben werden.

    # WaitTargetTile empfängt graphic, x, y, z aus den Feldern 2…5.
    VAR tile = UO.GetLandTileAt(UO.GetX(), UO.GetY())
    IF GetArrayLength(tile) = 11 THEN
        UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5])
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- WaitTargetTile empfängt graphic, x, y, z aus den Feldern 2…5.
- Dies ist nur eine Vorbereitung für das nächste target. Das Beispiel löst kein Werkzeug oder Zauber aus. serial=0 für Statik sollte nicht als ID des Elements übergeben werden.

---

[ru](API-UO-GetLandTileAt) · [en](API-UO-GetLandTileAt-en) · [uk](API-UO-GetLandTileAt-uk) · [de](API-UO-GetLandTileAt-de) · [fr](API-UO-GetLandTileAt-fr) · [it](API-UO-GetLandTileAt-it) · [es](API-UO-GetLandTileAt-es) · [zh-tw](API-UO-GetLandTileAt-zh-tw) · [ja](API-UO-GetLandTileAt-ja) · [ko](API-UO-GetLandTileAt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
