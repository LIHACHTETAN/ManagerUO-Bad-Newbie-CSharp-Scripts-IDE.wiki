# UO.GetTileLayer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest die Equipment-Layer-Nummer aus dem Eintrag tiledata.

## Genaue Syntax

```text
UO.GetTileLayer(group:Any, tileId:Any) -> Integer
```

## Parameter

- `group` — 0 – Landtabelle (land); 1 – Tabelle des statischen graphic. Die Implementierung betrachtet jeden group ungleich Null als zweite Tabelle; Verwenden Sie 0 oder 1.
- `tileId` — Graphic/type zeichnet in tiledata auf, normalerweise die Ganzzahl 0…65535. Dies ist nicht der serial eines Objekts oder ein Index der Statik innerhalb einer Zelle.

## Rückgabewert

Integer – Nummer der graphic-Geräteschicht: zum Beispiel 1=Rhand, 2=Lhand, 21=Backpack. Für Boden, fehlenden Eintrag oder Null-Layer wird 0 zurückgegeben. Dies ist nicht die Reihenfolge der Statik in einer Zelle, nicht in einem Boden und nicht Z.

## Verhalten

- Dieser Befehl liest den Referenzeintrag graphic; Weltkoordinaten werden nicht benötigt. group=0 und group=1 wählen unterschiedliche Tabellen aus, auch wenn tileId gleich ist.
- Die Eigenschaft wird aus den graphic-Daten gelesen und nicht aus dem aktuellen Status eines bestimmten Elements.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. GetTileLayer

Liest die Equipment-Layer-Nummer aus dem Eintrag tiledata. Zu diesem Zeitpunkt werden `GetTileDataProperties` aufgerufen. Dieser Befehl liest den Referenzeintrag graphic; Weltkoordinaten werden nicht benötigt. group=0 und group=1 wählen unterschiedliche Tabellen aus, auch wenn tileId gleich ist. Die Eigenschaft wird aus den graphic-Daten gelesen und nicht aus dem aktuellen Status eines bestimmten Elements.

```csharp
public int GetTileLayer(InjectionValue group, InjectionValue tileId)
        {
            int tileGroup = NumberConversions.ToInt(group);
            int[] properties = bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId)) ?? Array.Empty<int>();
            return tileGroup == 0 || properties.Length < 2 ? 0 : properties[1];
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetTileLayer`.

#### 2. GetTileDataProperties

Die `GetTileDataProperties`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int[] GetTileDataProperties(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
            {
                ref LandTiles data = ref Client.UO.FileManager.TileData.LandData[tileId];
                return new[] { (int)data.TexID, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsNoDiagonal ? 1 : 0 };
            }
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
            {
                ref StaticTiles data = ref Client.UO.FileManager.TileData.StaticData[tileId];
                return new[]
                {
                    (int)data.Weight, (int)data.Layer, data.Count, (int)data.AnimID, (int)data.Hue, (int)data.LightIndex,
                    (int)data.Height, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsSurface ? 1 : 0,
                    data.IsFoliage ? 1 : 0, data.IsDoor ? 1 : 0, data.IsWall ? 1 : 0, data.IsContainer ? 1 : 0
                };
            }
            return Array.Empty<int>();
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetTileDataProperties`.

Ergebnis des externen Befehls: Integer - Nummer der Ausrüstungsschicht graphic: zum Beispiel 1=Rhand, 2=Lhand, 21=Backpack. Für Boden, fehlenden Eintrag oder Null-Layer wird 0 zurückgegeben. Dies ist nicht die Reihenfolge der Statik in einer Zelle, nicht in einem Boden und nicht Z.


## Beispiele

### Lesen Sie die Eigenschaft des berühmten static graphic

```vb
# Lesen Sie die Eigenschaft des berühmten static graphic
#
# Liest die Equipment-Layer-Nummer aus dem Eintrag tiledata.
#
# Integer – Nummer der graphic-Geräteschicht: zum Beispiel 1=Rhand, 2=Lhand, 21=Backpack. Für
# Boden, fehlenden Eintrag oder Null-Layer wird 0 zurückgegeben. Dies ist nicht die Reihenfolge
# der Statik in einer Zelle, nicht in einem Boden und nicht Z.

SUB Main()
    # group=1 wählt static tiledata; tileId=0x0CCA - graphic-Baum.
    # value enthält das im Abschnitt „Rückgaben“ beschriebene Ergebnis. seine Bedeutung stimmt nicht
    # mit serial überein.

    # group=1 wählt static tiledata; tileId=0x0CCA - graphic-Baum.
    VAR value = UO.GetTileLayer(1, 0x0CCA)
    IF value = 1 THEN
        UO.Print('Right-hand graphic')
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
# Liest die Equipment-Layer-Nummer aus dem Eintrag tiledata.
#
# Integer – Nummer der graphic-Geräteschicht: zum Beispiel 1=Rhand, 2=Lhand, 21=Backpack. Für
# Boden, fehlenden Eintrag oder Null-Layer wird 0 zurückgegeben. Dies ist nicht die Reihenfolge
# der Statik in einer Zelle, nicht in einem Boden und nicht Z.

SUB Main()
    # FindType gibt serial zurück. GetType wandelt es in den numerischen Wert graphic um.
    # group=1 wird für Artikel verwendet; in tileId wird graphic übertragen, nicht item.

    # FindType gibt serial zurück. GetType wandelt es in den numerischen Wert graphic um.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetType(item)
        VAR value = UO.GetTileLayer(1, graphic)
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
# Liest die Equipment-Layer-Nummer aus dem Eintrag tiledata.
#
# Integer – Nummer der graphic-Geräteschicht: zum Beispiel 1=Rhand, 2=Lhand, 21=Backpack. Für
# Boden, fehlenden Eintrag oder Null-Layer wird 0 zurückgegeben. Dies ist nicht die Reihenfolge
# der Statik in einer Zelle, nicht in einem Boden und nicht Z.

SUB Main()
    # Die ersten beiden Argumente GetLandscapeTile sind die aktuelle Welt X/Y; Die dritte ist die
    # aktuelle Karte.
    # land[0] enthält graphic-Länder. group=0 wählt land tiledata. Für GetTileLayer/GetTileHeight
    # gibt der Boden 0.

    # Die ersten beiden Argumente GetLandscapeTile sind die aktuelle Welt X/Y; Die dritte ist die aktuelle Karte.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR graphic = land[0]
        VAR value = UO.GetTileLayer(0, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die ersten beiden Argumente GetLandscapeTile sind die aktuelle Welt X/Y; Die dritte ist die aktuelle Karte.
- land[0] enthält graphic-Länder. group=0 wählt land tiledata. Für GetTileLayer/GetTileHeight gibt der Boden 0.

---

[ru](API-UO-GetTileLayer) · [en](API-UO-GetTileLayer-en) · [uk](API-UO-GetTileLayer-uk) · [de](API-UO-GetTileLayer-de) · [fr](API-UO-GetTileLayer-fr) · [it](API-UO-GetTileLayer-it) · [es](API-UO-GetTileLayer-es) · [zh-tw](API-UO-GetTileLayer-zh-tw) · [ja](API-UO-GetTileLayer-ja) · [ko](API-UO-GetTileLayer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
