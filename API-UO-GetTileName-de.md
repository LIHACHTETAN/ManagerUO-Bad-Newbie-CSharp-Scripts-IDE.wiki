# UO.GetTileName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest den Namen graphic aus dem Eintrag tiledata.

## Genaue Syntax

```text
UO.GetTileName(group:Any, tileId:Any) -> String
```

## Parameter

- `group` — 0 – Landtabelle (land); 1 – Tabelle des statischen graphic. Die Implementierung betrachtet jeden group ungleich Null als zweite Tabelle; Verwenden Sie 0 oder 1.
- `tileId` — Graphic/type zeichnet in tiledata auf, normalerweise die Ganzzahl 0…65535. Dies ist nicht der serial eines Objekts oder ein Index der Statik innerhalb einer Zelle.

## Rückgabewert

String – Name aus Spieledateien tiledata. Eine leere Zeichenfolge bedeutet einen leeren Namen oder ein ungültiges tileId. Der Name stammt aus den Spielressourcen und wird nicht automatisch in die IDE-Schnittstellensprache übersetzt. Dies ist nicht der Name eines bestimmten Elements vom Server.

## Verhalten

- Dieser Befehl liest den Referenzeintrag graphic; Weltkoordinaten werden nicht benötigt. group=0 und group=1 wählen unterschiedliche Tabellen aus, auch wenn tileId gleich ist.
- Die Eigenschaft wird aus den graphic-Daten gelesen und nicht aus dem aktuellen Status eines bestimmten Elements.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. GetTileName

Liest den Namen graphic aus dem Eintrag tiledata. Zu diesem Zeitpunkt werden `GetTileDataName` aufgerufen. Dieser Befehl liest den Referenzeintrag graphic; Weltkoordinaten werden nicht benötigt. group=0 und group=1 wählen unterschiedliche Tabellen aus, auch wenn tileId gleich ist. Die Eigenschaft wird aus den graphic-Daten gelesen und nicht aus dem aktuellen Status eines bestimmten Elements.

```csharp
public string GetTileName(InjectionValue group, InjectionValue tileId)
            => bridge.GetTileDataName(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetTileName`.

#### 2. GetTileDataName

Die `GetTileDataName`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public string GetTileDataName(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
                return Client.UO.FileManager.TileData.LandData[tileId].Name ?? string.Empty;
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
                return Client.UO.FileManager.TileData.StaticData[tileId].Name ?? string.Empty;
            return string.Empty;
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetTileDataName`.

Ergebnis des externen Befehls: String – Name aus den Spieledateien tiledata. Eine leere Zeichenfolge bedeutet einen leeren Namen oder ein ungültiges tileId. Der Name stammt aus den Spielressourcen und wird nicht automatisch in die IDE-Schnittstellensprache übersetzt. Dies ist nicht der Name eines bestimmten Elements vom Server.


## Beispiele

### Lesen Sie die Eigenschaft des berühmten static graphic

```vb
# Lesen Sie die Eigenschaft des berühmten static graphic
#
# Liest den Namen graphic aus dem Eintrag tiledata.
#
# String – Name aus Spieledateien tiledata. Eine leere Zeichenfolge bedeutet einen leeren Namen
# oder ein ungültiges tileId. Der Name stammt aus den Spielressourcen und wird nicht automatisch
# in die IDE-Schnittstellensprache übersetzt. Dies ist nicht der Name eines bestimmten Elements
# vom Server.

SUB Main()
    # group=1 wählt static tiledata; tileId=0x0CCA - graphic-Baum.
    # value enthält das im Abschnitt „Rückgaben“ beschriebene Ergebnis. seine Bedeutung stimmt nicht
    # mit serial überein.

    # group=1 wählt static tiledata; tileId=0x0CCA - graphic-Baum.
    VAR value = UO.GetTileName(1, 0x0CCA)
    IF value <> '' THEN
        UO.Print(value)
    ELSE
        UO.Print('No tiledata name')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- group=1 wählt static tiledata; tileId=0x0CCA - graphic-Baum.
- value enthält das im Abschnitt „Rückgaben“ beschriebene Ergebnis. seine Bedeutung stimmt nicht mit serial überein.

### Lesen Sie die graphic-Eigenschaft des gefundenen Elements

```vb
# Lesen Sie die graphic-Eigenschaft des gefundenen Elements
#
# Liest den Namen graphic aus dem Eintrag tiledata.
#
# String – Name aus Spieledateien tiledata. Eine leere Zeichenfolge bedeutet einen leeren Namen
# oder ein ungültiges tileId. Der Name stammt aus den Spielressourcen und wird nicht automatisch
# in die IDE-Schnittstellensprache übersetzt. Dies ist nicht der Name eines bestimmten Elements
# vom Server.

SUB Main()
    # FindType gibt serial zurück. GetType wandelt es in den numerischen Wert graphic um.
    # group=1 wird für Artikel verwendet; in tileId wird graphic übertragen, nicht item.

    # FindType gibt serial zurück. GetType wandelt es in den numerischen Wert graphic um.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetType(item)
        VAR value = UO.GetTileName(1, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- FindType gibt serial zurück. GetType wandelt es in den numerischen Wert graphic um.
- group=1 wird für Artikel verwendet; in tileId wird graphic übertragen, nicht item.

### Lesen Sie den Grundstückseigentum unter dem Charakter

```vb
# Lesen Sie den Grundstückseigentum unter dem Charakter
#
# Liest den Namen graphic aus dem Eintrag tiledata.
#
# String – Name aus Spieledateien tiledata. Eine leere Zeichenfolge bedeutet einen leeren Namen
# oder ein ungültiges tileId. Der Name stammt aus den Spielressourcen und wird nicht automatisch
# in die IDE-Schnittstellensprache übersetzt. Dies ist nicht der Name eines bestimmten Elements
# vom Server.

SUB Main()
    # Die ersten beiden Argumente GetLandscapeTile sind die aktuelle Welt X/Y; Die dritte ist die
    # aktuelle Karte.
    # land[0] enthält graphic-Länder. group=0 wählt land tiledata. Für GetTileLayer/GetTileHeight
    # gibt der Boden 0.

    # Die ersten beiden Argumente GetLandscapeTile sind die aktuelle Welt X/Y; Die dritte ist die aktuelle Karte.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR graphic = land[0]
        VAR value = UO.GetTileName(0, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die ersten beiden Argumente GetLandscapeTile sind die aktuelle Welt X/Y; Die dritte ist die aktuelle Karte.
- land[0] enthält graphic-Länder. group=0 wählt land tiledata. Für GetTileLayer/GetTileHeight gibt der Boden 0.

---

[ru](API-UO-GetTileName) · [en](API-UO-GetTileName-en) · [uk](API-UO-GetTileName-uk) · [de](API-UO-GetTileName-de) · [fr](API-UO-GetTileName-fr) · [it](API-UO-GetTileName-it) · [es](API-UO-GetTileName-es) · [zh-tw](API-UO-GetTileName-zh-tw) · [ja](API-UO-GetTileName-ja) · [ko](API-UO-GetTileName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
