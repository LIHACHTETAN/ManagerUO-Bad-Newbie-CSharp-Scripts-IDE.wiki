# UO.GetStaticTileAt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Gibt einen erweiterten Datensatz eines einzelnen Datensatzes über dem Boden der ausgewählten Zelle zurück.

## Genaue Syntax

```text
UO.GetStaticTileAt(x:Any, y:Any, index:Any) -> Any
UO.GetStaticTileAt(x:Any, y:Any, map:Any, index:Any) -> Any
```

## Parameter

- `x` — X Zellen der aktuell geladenen Karte; Weltkoordinate, nicht Position innerhalb des Gumps.
- `y` — Y Zellen der aktuell geladenen Karte; Weltkoordinate, nicht Position innerhalb des Gumps.
- `map` — Kartennummer. Wenn dieses Argument im ausgewählten Formular nicht vorhanden ist, wird die aktuelle Karte verwendet. Der echte Client liest nur Kacheln aus der aktuell geladenen Karte.
- `index` — Die Seriennummer des Datensatzes in den Ergebnissen ist GetStaticTiles, beginnend mit 0. Dies ist nicht graphic, nicht Z und keine Ausrüstungsschicht. In Form von 3-Argumenten kommt index an dritter Stelle; in Form von 4-Argumenten, map an dritter Stelle und index an vierter Stelle.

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

#### 1. GetStaticTileAt

Gibt einen erweiterten Datensatz eines einzelnen Datensatzes über dem Boden der ausgewählten Zelle zurück. Die Daten beziehen sich auf die aktuell geladene Karte. Eine weitere Karte oder nicht erreichbare Zelle führt zu einem leeren Array. Bei direkten Kachelabfragen können zusätzlich Karteninkongruenzen gemeldet werden. GetWorldCell und GetWorldTilesArray geben ohne eine solche Meldung sofort ein leeres Array zurück. Array-Indizes beginnen mit 0. Überprüfen Sie GetArrayLength, bevor Sie das Feld lesen. Z bedeutet Höhe in der Welt; layer ist das Eigentum der Ausrüstung von tiledata und index ist die Seriennummer des Zelleneintrags.

```csharp
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue index)
            => GetStaticTileAt(x, y, new InjectionValue(bridge.WorldNumber), index);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetStaticTileAt`.

#### 2. GetStaticTileAt

Die `GetStaticTileAt`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `GetStaticTiles` aufgerufen.

```csharp
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue index)
        {
            int cellX = NumberConversions.ToInt(x);
            int cellY = NumberConversions.ToInt(y);
            int[] statics = bridge.GetStaticTiles(cellX, cellY, NumberConversions.ToInt(map)) ?? Array.Empty<int>();
            int tileIndex = NumberConversions.ToInt(index);
            if (tileIndex < 0 || tileIndex >= statics.Length / 3)
                return new InjectionValue(Array.Empty<InjectionValue>());
            int offset = tileIndex * 3;
            return offset + 2 < statics.Length
                ? BuildWorldTileRecord("static", 0, statics[offset], cellX, cellY, statics[offset + 1], statics[offset + 2], 1)
                : new InjectionValue(Array.Empty<InjectionValue>());
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetStaticTileAt`.

#### 3. GetStaticTiles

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
# Gibt einen erweiterten Datensatz eines einzelnen Datensatzes über dem Boden der ausgewählten
# Zelle zurück.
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
    VAR tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0)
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
# Gibt einen erweiterten Datensatz eines einzelnen Datensatzes über dem Boden der ausgewählten
# Zelle zurück.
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
    VAR tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0)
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
# Gibt einen erweiterten Datensatz eines einzelnen Datensatzes über dem Boden der ausgewählten
# Zelle zurück.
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
    VAR tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0)
    IF GetArrayLength(tile) = 11 THEN
        UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5])
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- WaitTargetTile empfängt graphic, x, y, z aus den Feldern 2…5.
- Dies ist nur eine Vorbereitung für das nächste target. Das Beispiel löst kein Werkzeug oder Zauber aus. serial=0 für Statik sollte nicht als ID des Elements übergeben werden.

---

[ru](API-UO-GetStaticTileAt) · [en](API-UO-GetStaticTileAt-en) · [uk](API-UO-GetStaticTileAt-uk) · [de](API-UO-GetStaticTileAt-de) · [fr](API-UO-GetStaticTileAt-fr) · [it](API-UO-GetStaticTileAt-it) · [es](API-UO-GetStaticTileAt-es) · [zh-tw](API-UO-GetStaticTileAt-zh-tw) · [ja](API-UO-GetStaticTileAt-ja) · [ko](API-UO-GetStaticTileAt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
