# UO.GetTileFlags

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest die Bitmaske der Eigenschaft graphic aus dem Eintrag tiledata.

## Genaue Syntax

```text
UO.GetTileFlags(group:Any, tileId:Any) -> Any
```

## Parameter

- `group` — 0 – Landtabelle (land); 1 – Tabelle des statischen graphic. Die Implementierung betrachtet jeden group ungleich Null als zweite Tabelle; Verwenden Sie 0 oder 1.
- `tileId` — Graphic/type zeichnet in tiledata auf, normalerweise die Ganzzahl 0…65535. Dies ist nicht der serial eines Objekts oder ein Index der Statik innerhalb einer Zelle.

## Rückgabewert

Integer – niederwertige 32-Bits von tiledata-Flags. Das höchstwertige gesetzte Bit führt zu einer Zahl mit negativem Vorzeichen. 0 bedeutet das Fehlen dieser Flags oder ungültiges tileId; Dies ist kein eigenständiges Fehlerzeichen und kein Boolean. Es können mehrere Eigenschaften gleichzeitig festgelegt werden.

## Verhalten

- Dieser Befehl liest den Referenzeintrag graphic; Weltkoordinaten werden nicht benötigt. group=0 und group=1 wählen unterschiedliche Tabellen aus, auch wenn tileId gleich ist.
- Die Eigenschaft wird aus den graphic-Daten gelesen und nicht aus dem aktuellen Status eines bestimmten Elements.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. GetTileFlags

Liest die Bitmaske der Eigenschaft graphic aus dem Eintrag tiledata. Zu diesem Zeitpunkt werden `GetTileFlags` aufgerufen. Dieser Befehl liest den Referenzeintrag graphic; Weltkoordinaten werden nicht benötigt. group=0 und group=1 wählen unterschiedliche Tabellen aus, auch wenn tileId gleich ist. Die Eigenschaft wird aus den graphic-Daten gelesen und nicht aus dem aktuellen Status eines bestimmten Elements.

```csharp
public InjectionValue GetTileFlags(InjectionValue group, InjectionValue tileId)
            => new InjectionValue(unchecked((int)bridge.GetTileFlags(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetTileFlags`.

#### 2. GetTileFlags

Die `GetTileFlags`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public long GetTileFlags(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
                return unchecked((long)(ulong)Client.UO.FileManager.TileData.LandData[tileId].Flags);
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
                return unchecked((long)(ulong)Client.UO.FileManager.TileData.StaticData[tileId].Flags);
            return 0L;
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetTileFlags`.

Ergebnis des externen Befehls: Integer – niederwertige 32 Bits der Flags tiledata. Das höchstwertige gesetzte Bit führt zu einer Zahl mit negativem Vorzeichen. 0 bedeutet das Fehlen dieser Flags oder ungültiges tileId; Dies ist kein eigenständiges Fehlerzeichen und kein Boolean. Es können mehrere Eigenschaften gleichzeitig festgelegt werden.


## Beispiele

### Lesen Sie die Eigenschaft des berühmten static graphic

```vb
# Lesen Sie die Eigenschaft des berühmten static graphic
#
# Liest die Bitmaske der Eigenschaft graphic aus dem Eintrag tiledata.
#
# Integer – niederwertige 32-Bits von tiledata-Flags. Das höchstwertige gesetzte Bit führt zu
# einer Zahl mit negativem Vorzeichen. 0 bedeutet das Fehlen dieser Flags oder ungültiges
# tileId; Dies ist kein eigenständiges Fehlerzeichen und kein Boolean. Es können mehrere
# Eigenschaften gleichzeitig festgelegt werden.

SUB Main()
    # group=1 wählt static tiledata; tileId=0x0CCA - graphic-Baum.
    # value enthält das im Abschnitt „Rückgaben“ beschriebene Ergebnis. seine Bedeutung stimmt nicht
    # mit serial überein.

    # group=1 wählt static tiledata; tileId=0x0CCA - graphic-Baum.
    VAR value = UO.GetTileFlags(1, 0x0CCA)
    IF contains(value, 0x40) THEN
        UO.Print('Impassable flag is set')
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
# Liest die Bitmaske der Eigenschaft graphic aus dem Eintrag tiledata.
#
# Integer – niederwertige 32-Bits von tiledata-Flags. Das höchstwertige gesetzte Bit führt zu
# einer Zahl mit negativem Vorzeichen. 0 bedeutet das Fehlen dieser Flags oder ungültiges
# tileId; Dies ist kein eigenständiges Fehlerzeichen und kein Boolean. Es können mehrere
# Eigenschaften gleichzeitig festgelegt werden.

SUB Main()
    # FindType gibt serial zurück. GetType wandelt es in den numerischen Wert graphic um.
    # group=1 wird für Artikel verwendet; in tileId wird graphic übertragen, nicht item.

    # FindType gibt serial zurück. GetType wandelt es in den numerischen Wert graphic um.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetType(item)
        VAR value = UO.GetTileFlags(1, graphic)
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
# Liest die Bitmaske der Eigenschaft graphic aus dem Eintrag tiledata.
#
# Integer – niederwertige 32-Bits von tiledata-Flags. Das höchstwertige gesetzte Bit führt zu
# einer Zahl mit negativem Vorzeichen. 0 bedeutet das Fehlen dieser Flags oder ungültiges
# tileId; Dies ist kein eigenständiges Fehlerzeichen und kein Boolean. Es können mehrere
# Eigenschaften gleichzeitig festgelegt werden.

SUB Main()
    # Die ersten beiden Argumente GetLandscapeTile sind die aktuelle Welt X/Y; Die dritte ist die
    # aktuelle Karte.
    # land[0] enthält graphic-Länder. group=0 wählt land tiledata. Für GetTileLayer/GetTileHeight
    # gibt der Boden 0.

    # Die ersten beiden Argumente GetLandscapeTile sind die aktuelle Welt X/Y; Die dritte ist die aktuelle Karte.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR graphic = land[0]
        VAR value = UO.GetTileFlags(0, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die ersten beiden Argumente GetLandscapeTile sind die aktuelle Welt X/Y; Die dritte ist die aktuelle Karte.
- land[0] enthält graphic-Länder. group=0 wählt land tiledata. Für GetTileLayer/GetTileHeight gibt der Boden 0.

---

[ru](API-UO-GetTileFlags) · [en](API-UO-GetTileFlags-en) · [uk](API-UO-GetTileFlags-uk) · [de](API-UO-GetTileFlags-de) · [fr](API-UO-GetTileFlags-fr) · [it](API-UO-GetTileFlags-it) · [es](API-UO-GetTileFlags-es) · [zh-tw](API-UO-GetTileFlags-zh-tw) · [ja](API-UO-GetTileFlags-ja) · [ko](API-UO-GetTileFlags-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
