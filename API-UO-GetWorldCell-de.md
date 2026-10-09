# UO.GetWorldCell

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest erweiterte Bodenaufzeichnungen, oberirdische Aufzeichnungen und geladene Weltelemente im ausgewählten Bereich.

## Genaue Syntax

```text
UO.GetWorldCell(x:Any, y:Any) -> Any
UO.GetWorldCell(x:Any, y:Any, map:Any) -> Any
```

## Parameter

- `x` — X Zellen der aktuell geladenen Karte; Weltkoordinate, nicht Position innerhalb des Gumps.
- `y` — Y Zellen der aktuell geladenen Karte; Weltkoordinate, nicht Position innerhalb des Gumps.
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

#### 1. GetWorldCell

Liest erweiterte Bodenaufzeichnungen, oberirdische Aufzeichnungen und geladene Weltelemente im ausgewählten Bereich.

Eingetragene Formulare:
```text
UO.GetWorldCell(x:Any, y:Any) -> Any
UO.GetWorldCell(x:Any, y:Any, map:Any) -> Any
```

Die Daten beziehen sich auf die aktuell geladene Karte. Eine weitere Karte oder nicht erreichbare Zelle führt zu einem leeren Array. Bei direkten Kachelabfragen können zusätzlich Karteninkongruenzen gemeldet werden. GetWorldCell und GetWorldTilesArray geben ohne eine solche Meldung sofort ein leeres Array zurück.

Getestetes Fragment C#:
```csharp
public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y)
            => GetWorldCell(x, y, new InjectionValue(bridge.WorldNumber));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetWorldCell`.

#### 2. GetWorldCell

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Array-Indizes beginnen mit 0. Überprüfen Sie GetArrayLength, bevor Sie das Feld lesen. Z bedeutet Höhe in der Welt; layer ist das Eigentum der Ausrüstung von tiledata und index ist die Seriennummer des Zelleneintrags.

Getestetes Fragment C#:
```csharp
public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y, InjectionValue map)
            => BuildWorldCell(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), true);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetWorldCell`.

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

    VAR cells = UO.GetWorldCell(UO.GetX(), UO.GetY())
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

    VAR cells = UO.GetWorldCell(UO.GetX(), UO.GetY())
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

    VAR cells = UO.GetWorldCell(UO.GetX(), UO.GetY())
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

[ru](API-UO-GetWorldCell) · [en](API-UO-GetWorldCell-en) · [uk](API-UO-GetWorldCell-uk) · [de](API-UO-GetWorldCell-de) · [fr](API-UO-GetWorldCell-fr) · [it](API-UO-GetWorldCell-it) · [es](API-UO-GetWorldCell-es) · [zh-tw](API-UO-GetWorldCell-zh-tw) · [ja](API-UO-GetWorldCell-ja) · [ko](API-UO-GetWorldCell-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
