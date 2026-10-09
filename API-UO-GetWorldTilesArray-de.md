# UO.GetWorldTilesArray

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest erweiterte Bodenaufzeichnungen, oberirdische Aufzeichnungen und geladene Weltelemente im ausgewählten Bereich.

## Genaue Syntax

```text
UO.GetWorldTilesArray(minX:Any, minY:Any, maxX:Any, maxY:Any, map:Any) -> Any
```

## Parameter

- `minX` — Der erste Rand X des Rechtecks, inklusive; 0…65535.
- `minY` — Der erste Rand Y des Rechtecks, inklusive; 0…65535.
- `maxX` — Zweiter inklusive Rand X; der kleinere/größere der beiden X wird automatisch ausgewählt.
- `maxY` — Zweiter inklusive Rand Y; der kleinere/größere der beiden Y wird automatisch ausgewählt.
- `map` — Kartennummer. Wenn dieses Argument im ausgewählten Formular nicht vorhanden ist, wird die aktuelle Karte verwendet. Der echte Client liest nur Kacheln aus der aktuell geladenen Karte.

## Rückgabewert

Array-Datensätze. Jedes result[i]-Element hat das folgende Format:

Array aus 11 Feldern eines Datensatzes; Indizes beginnen mit 0:

- `[0] kind` - String: "land", "static" oder "object".
- `[1] serial` - Integer: Dynamisches Element serial; für land/static ist gleich 0.
- `[2] graphic` - Integer: type-Grafiken.
- `[3] x`, `[4] y` - Integer: Weltkoordinaten der Zelle.
- `[5] z` - Integer: Weltbasishöhe.
- `[6] hue` - Integer: Farbe, in Bodennähe 0.
- `[7] flags` - Integer: niederwertige 32-Flagbits tiledata.
- `[8] name` - String: Name von tiledata.
- `[9] layer` - Integer: eine Ausrüstungsschicht von tiledata, in Bodennähe 0; kein statischer Index.
- `[10] height` - Integer: Höhe graphic von tiledata, in Bodennähe 0; nicht koordinieren Z.

GetArrayLength(result) – die Anzahl der Datensätze, nicht die Anzahl der Zellen und nicht die Anzahl der Routenschritte. Das Ergebnis kann leer sein. Ein x/y kann mehrere Einträge mit unterschiedlichem Z haben. Der Eintrag "object" hat serial; Für den Eintrag "static" gibt es keinen passenden serial.

## Verhalten

- Die Daten beziehen sich auf die aktuell geladene Karte. Eine weitere Karte oder nicht erreichbare Zelle führt zu einem leeren Array. Bei direkten Kachelabfragen können zusätzlich Karteninkongruenzen gemeldet werden. GetWorldCell und GetWorldTilesArray geben ohne eine solche Meldung sofort ein leeres Array zurück.
- Array-Indizes beginnen mit 0. Überprüfen Sie GetArrayLength, bevor Sie das Feld lesen. Z bedeutet Höhe in der Welt; layer ist das Eigentum der Ausrüstung von tiledata und index ist die Seriennummer des Zelleneintrags.
- Der statische Teil verwendet GetStaticTiles: Die aktuelle Auswahl umfasst auch Multi/Item. Welt Item kann zusätzlich als "object" mit serial vorhanden sein; Behandeln Sie nicht jeden Eintrag als Einzelstück.
- GetWorldTilesArray begrenzt den Bereich der 1 000 000-Zellen. Überschreitungen oder Koordinaten außerhalb von 0...65535/map außerhalb von 0...255 führen eher zu einem Befehlsfehler als zu einem Teilarray. Wählen Sie für häufige Umfragen einen kleinen Bereich.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. GetWorldTilesArray

Liest erweiterte Bodenaufzeichnungen, oberirdische Aufzeichnungen und geladene Weltelemente im ausgewählten Bereich.

Eingetragene Formulare:
```text
UO.GetWorldTilesArray(minX:Any, minY:Any, maxX:Any, maxY:Any, map:Any) -> Any
```

Die Daten beziehen sich auf die aktuell geladene Karte. Eine weitere Karte oder nicht erreichbare Zelle führt zu einem leeren Array. Bei direkten Kachelabfragen können zusätzlich Karteninkongruenzen gemeldet werden. GetWorldCell und GetWorldTilesArray geben ohne eine solche Meldung sofort ein leeres Array zurück.

Getestetes Fragment C#:
```csharp
public InjectionValue GetWorldTilesArray(InjectionValue minX, InjectionValue minY, InjectionValue maxX, InjectionValue maxY, InjectionValue map)
        {
            int firstX = Math.Min(NumberConversions.ToInt(minX), NumberConversions.ToInt(maxX));
            int lastX = Math.Max(NumberConversions.ToInt(minX), NumberConversions.ToInt(maxX));
            int firstY = Math.Min(NumberConversions.ToInt(minY), NumberConversions.ToInt(maxY));
            int lastY = Math.Max(NumberConversions.ToInt(minY), NumberConversions.ToInt(maxY));
            int world = NumberConversions.ToInt(map);
            if (firstX < 0 || firstY < 0 || lastX > ushort.MaxValue || lastY > ushort.MaxValue
                || world < 0 || world > byte.MaxValue)
                throw new NativeSubrutineException("World tile coordinates must be 0..65535 and the map must be 0..255.");
            if (((long)lastX - firstX + 1) * ((long)lastY - firstY + 1) > 1_000_000L)
                throw new NativeSubrutineException("World tile array is limited to 1,000,000 cells per call.");
            // Live world items have no per-result map field. Never combine the
            // current world's items with a request for a different map, or scan
            // every cell only to report the same unloaded-map failure repeatedly.
            if (world != bridge.WorldNumber)
                return new InjectionValue(Array.Empty<InjectionValue>());

            var result = new List<InjectionValue>();
            for (int cellX = firstX; cellX <= lastX; cellX++)
            for (int cellY = firstY; cellY <= lastY; cellY++)
            {
                InjectionValue cell = BuildWorldCell(cellX, cellY, world, false);
                if (cell.Kind == InjectionValueKind.Array)
                    result.AddRange(cell.Array);
            }

            foreach (int serial in bridge.GetWorldItems() ?? Array.Empty<int>())
            {
                int objectX = bridge.GetX(serial);
                int objectY = bridge.GetY(serial);
                if (objectX >= firstX && objectX <= lastX && objectY >= firstY && objectY <= lastY)
                    result.Add(BuildWorldTileRecord("object", serial, bridge.GetGraphics(serial), objectX, objectY,
                        bridge.GetZ(serial), bridge.GetColor(serial), 1));
            }
            return new InjectionValue(result.ToArray());
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetWorldTilesArray`.

#### 2. GetWorldItems

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Array-Indizes beginnen mit 0. Überprüfen Sie GetArrayLength, bevor Sie das Feld lesen. Z bedeutet Höhe in der Welt; layer ist das Eigentum der Ausrüstung von tiledata und index ist die Seriennummer des Zelleneintrags.

Getestetes Fragment C#:
```csharp
public int[] GetWorldItems() => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.OnGround)
            .Select(item => (int)item.Serial).ToArray());
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetWorldItems`.

#### 3. GetX

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Der statische Teil verwendet GetStaticTiles: Die aktuelle Auswahl umfasst auch Multi/Item. World Item kann zusätzlich als "object" mit serial vorhanden sein; Behandeln Sie nicht jeden Eintrag als Einzelstück.

Getestetes Fragment C#:
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetX`.

#### 4. GetY

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

GetWorldTilesArray begrenzt die Region der 1 000 000-Zellen. Überschreitungen oder Koordinaten außerhalb von 0...65535/map außerhalb von 0...255 führen eher zu einem Befehlsfehler als zu einem Teilarray. Wählen Sie für häufige Umfragen einen kleinen Bereich.

Getestetes Fragment C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetY`.

#### 5. GetGraphics

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

GetWorldTilesArray begrenzt die Region der 1 000 000-Zellen. Überschreitungen oder Koordinaten außerhalb von 0...65535/map außerhalb von 0...255 führen eher zu einem Befehlsfehler als zu einem Teilarray. Wählen Sie für häufige Umfragen einen kleinen Bereich.

Getestetes Fragment C#:
```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetGraphics`.

#### 6. GetZ

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

GetWorldTilesArray begrenzt die Region der 1 000 000-Zellen. Überschreitungen oder Koordinaten außerhalb von 0...65535/map außerhalb von 0...255 führen eher zu einem Befehlsfehler als zu einem Teilarray. Wählen Sie für häufige Umfragen einen kleinen Bereich.

Getestetes Fragment C#:
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetZ`.

#### 7. GetColor

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

GetWorldTilesArray begrenzt die Region der 1 000 000-Zellen. Überschreitungen oder Koordinaten außerhalb von 0...65535/map außerhalb von 0...255 führen eher zu einem Befehlsfehler als zu einem Teilarray. Wählen Sie für häufige Umfragen einen kleinen Bereich.

Getestetes Fragment C#:
```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetColor`.

Array-Datensätze. Jedes result[i]-Element hat das folgende Format:

Array aus 11 Feldern eines Datensatzes; Indizes beginnen mit 0:

- `[0] kind` - String: "land", "static" oder "object".
- `[1] serial` - Integer: Dynamisches Element serial; für land/static ist gleich 0.
- `[2] graphic` - Integer: type-Grafiken.
- `[3] x`, `[4] y` - Integer: Weltkoordinaten der Zelle.
- `[5] z` - Integer: Weltbasishöhe.
- `[6] hue` - Integer: Farbe, in Bodennähe 0.
- `[7] flags` - Integer: niederwertige 32-Flagbits tiledata.
- `[8] name` - String: Name von tiledata.
- `[9] layer` - Integer: eine Ausrüstungsschicht von tiledata, in Bodennähe 0; kein statischer Index.
- `[10] height` - Integer: Höhe graphic von tiledata, in Bodennähe 0; nicht koordinieren Z.

GetArrayLength(result) – die Anzahl der Datensätze, nicht die Anzahl der Zellen und nicht die Anzahl der Routenschritte. Das Ergebnis kann leer sein. Ein x/y kann mehrere Einträge mit unterschiedlichem Z haben. Der Eintrag "object" hat serial; Für den Eintrag "static" gibt es keinen passenden serial.


## Beispiele

### Datensätze zählen und auflisten

```vb
# Datensätze zählen und auflisten
#
# Liest erweiterte Bodenaufzeichnungen, oberirdische Aufzeichnungen und geladene Weltelemente ein
# ausgewählten Bereich.
#
# Array-Datensätze. Jedes Element von result[i] hat das folgende Format:
#
# Array aus 11 Feldern eines Datensatzes; Indizes beginnen mit 0:
#
# - `[0] kind` - String: "land", "static" oder "object".
# - `[1] serial` - Integer: Dynamisches Element serial; für land/static ist gleich 0.
# - `[2] graphic` - Integer: type-Grafiken.
# - `[3] x`, `[4] y` - Integer: Weltkoordinaten der Zelle.
# - `[5] z` - Integer: Höhe der Basis in der Welt.
# - `[6] hue` - Integer: Farbe, in Bodennähe 0.
# - `[7] flags` - Integer: niederwertige 32-Bits von tiledata-Flags.
# - `[8] name` - String: Name von tiledata.
# - `[9] layer` - Integer: eine Ausrüstungsschicht von tiledata, in Bodennähe 0; kein statischer Index.
# - `[10] height` - Integer: Höhe graphic von tiledata, in Bodennähe 0; nicht die Koordinate Z.
#
# GetArrayLength(result) – die Anzahl der Datensätze, nicht die Anzahl der Zellen und nicht die Anzahl der Routenschritte. Ergebnis
# kann leer sein. Ein x/y kann mehrere Datensätze mit unterschiedlichen Z haben. Eintrag "object"
# hat serial; Eintrag "static" hat keinen passenden serial.

SUB Main()
    # GetWorldCell liest eine Zelle; GetWorldTilesArray liest in diesem Beispiel das Quadrat 3×3 mit
    # eingeschlossene Grenzen.
    # cells[i] ist ein verschachteltes Array. tile[0] – Kategorie, [2] – graphic, [5] – Z.

    VAR cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum())
    VAR i = 0
    WHILE i < GetArrayLength(cells)
        VAR tile = cells[i]
        UO.Print(tile[0] + ': ' + CStr(tile[2]) + ', Z=' + CStr(tile[5]))
        i = i + 1
    WEND
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- GetWorldCell liest eine Zelle; GetWorldTilesArray liest in diesem Beispiel das Quadrat 3×3 mit aktivierten Rändern.
- cells[i] ist ein verschachteltes Array. tile[0] – Kategorie, [2] – graphic, [5] – Z.

### Nur Einträge mit serial-Element anzeigen

```vb
# Nur Einträge mit serial-Element anzeigen
#
# Liest erweiterte Bodenaufzeichnungen, oberirdische Aufzeichnungen und geladene Weltelemente ein
# ausgewählten Bereich.
#
# Array-Datensätze. Jedes Element von result[i] hat das folgende Format:
#
# Array aus 11 Feldern eines Datensatzes; Indizes beginnen mit 0:
#
# - `[0] kind` - String: "land", "static" oder "object".
# - `[1] serial` - Integer: Dynamisches Element serial; für land/static ist gleich 0.
# - `[2] graphic` - Integer: type-Grafiken.
# - `[3] x`, `[4] y` - Integer: Weltkoordinaten der Zelle.
# - `[5] z` - Integer: Höhe der Basis in der Welt.
# - `[6] hue` - Integer: Farbe, in Bodennähe 0.
# - `[7] flags` - Integer: niederwertige 32-Bits von tiledata-Flags.
# - `[8] name` - String: Name von tiledata.
# - `[9] layer` - Integer: eine Ausrüstungsschicht von tiledata, in Bodennähe 0; kein statischer Index.
# - `[10] height` - Integer: Höhe graphic von tiledata, in Bodennähe 0; nicht die Koordinate Z.
#
# GetArrayLength(result) – die Anzahl der Datensätze, nicht die Anzahl der Zellen und nicht die Anzahl der Routenschritte. Ergebnis
# kann leer sein. Ein x/y kann mehrere Datensätze mit unterschiedlichen Z haben. Eintrag "object"
# hat serial; Eintrag "static" hat keinen passenden serial.

SUB Main()
    # Der Bereich wird anhand der Koordinaten und nicht anhand des Containers ausgewählt.
    # Durch die Prüfung von kind="object" werden Serienartikel von Masse/statisch getrennt; [1] enthält serial.

    VAR cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum())
    VAR i = 0
    WHILE i < GetArrayLength(cells)
        VAR tile = cells[i]
        IF tile[0] = 'object' THEN
            UO.Print('Object serial: ' + CStr(tile[1]))
        END IF
        i = i + 1
    WEND
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Bereich wird anhand der Koordinaten und nicht anhand des Containers ausgewählt.
- Durch die Prüfung von kind="object" werden Serienartikel von Masse/statisch getrennt; [1] enthält serial.

### Wählen Sie Einträge in Zeichenhöhe aus

```vb
# Wählen Sie Einträge in Zeichenhöhe aus
#
# Liest erweiterte Bodenaufzeichnungen, oberirdische Aufzeichnungen und geladene Weltelemente ein
# ausgewählten Bereich.
#
# Array-Datensätze. Jedes Element von result[i] hat das folgende Format:
#
# Array aus 11 Feldern eines Datensatzes; Indizes beginnen mit 0:
#
# - `[0] kind` - String: "land", "static" oder "object".
# - `[1] serial` - Integer: Dynamisches Element serial; für land/static ist gleich 0.
# - `[2] graphic` - Integer: type-Grafiken.
# - `[3] x`, `[4] y` - Integer: Weltkoordinaten der Zelle.
# - `[5] z` - Integer: Höhe der Basis in der Welt.
# - `[6] hue` - Integer: Farbe, in Bodennähe 0.
# - `[7] flags` - Integer: niederwertige 32-Bits von tiledata-Flags.
# - `[8] name` - String: Name von tiledata.
# - `[9] layer` - Integer: eine Ausrüstungsschicht von tiledata, in Bodennähe 0; kein statischer Index.
# - `[10] height` - Integer: Höhe graphic von tiledata, in Bodennähe 0; nicht die Koordinate Z.
#
# GetArrayLength(result) – die Anzahl der Datensätze, nicht die Anzahl der Zellen und nicht die Anzahl der Routenschritte. Ergebnis
# kann leer sein. Ein x/y kann mehrere Datensätze mit unterschiedlichen Z haben. Eintrag "object"
# hat serial; Eintrag "static" hat keinen passenden serial.

SUB Main()
    # tile[5] und GetZ() werden in den gleichen Welthöheneinheiten verglichen.
    # Die Gleichheit Z filtert die Basis, bedeutet aber nicht, dass die gesamte Etage begehbar ist oder übereinstimmt.

    VAR cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum())
    VAR i = 0
    WHILE i < GetArrayLength(cells)
        VAR tile = cells[i]
        IF tile[5] = UO.GetZ() THEN
            UO.Print(tile[8])
        END IF
        i = i + 1
    WEND
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- tile[5] und GetZ() werden in den gleichen Welthöheneinheiten verglichen.
- Die Gleichheit Z filtert die Basis, bedeutet aber nicht, dass die gesamte Etage begehbar ist oder übereinstimmt.

---

[ru](API-UO-GetWorldTilesArray) · [en](API-UO-GetWorldTilesArray-en) · [uk](API-UO-GetWorldTilesArray-uk) · [de](API-UO-GetWorldTilesArray-de) · [fr](API-UO-GetWorldTilesArray-fr) · [it](API-UO-GetWorldTilesArray-it) · [es](API-UO-GetWorldTilesArray-es) · [zh-tw](API-UO-GetWorldTilesArray-zh-tw) · [ja](API-UO-GetWorldTilesArray-ja) · [ko](API-UO-GetWorldTilesArray-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
