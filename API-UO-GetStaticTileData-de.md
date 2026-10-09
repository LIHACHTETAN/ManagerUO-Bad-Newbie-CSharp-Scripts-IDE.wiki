# UO.GetStaticTileData

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest den erweiterten Hilfeeintrag static graphic von tiledata.

## Genaue Syntax

```text
UO.GetStaticTileData(Tile:Any) -> Any
```

## Parameter

- `Tile` — Graphic/type-Datensätze, nicht serial und kein Index innerhalb der Zelle. Die statische Tabelle wird durch den Befehlsnamen selbst ausgewählt.

## Rückgabewert

Array aus 17-Feldern für gültiges graphic. Alle Felder Integer, außer name (String):

- `[0] graphic` - graphic/type-Datensätze.
- `[1] flags` – niederwertige 32-Flagbits.
- `[2] name` – Name von tiledata (String).
- `[3] weight` - Gewicht von tiledata.
- `[4] layer` – Nummer der Ausrüstungsschicht.
- `[5] count` ist das Count-Feld von tiledata, nicht die Anzahl der Artikel auf der Welt.
- `[6] animId` - ID-Animationen.
- `[7] hue` - hue von tiledata.
- `[8] lightIndex` – Lichtquellenindex.
- `[9] height` – Höhe graphic, nicht Welthöhe Z.
- `[10] wet` - 1, wenn wet installiert ist, sonst 0.
- `[11] impassable` - 1 wenn impassable, sonst 0.
- `[12] surface` - 1 wenn surface, sonst 0.
- `[13] foliage` - 1 wenn foliage, sonst 0.
- `[14] door` - 1 wenn door, sonst 0.
- `[15] wall` - 1 wenn wall, sonst 0.
- `[16] container` - 1 wenn container, sonst 0.

Für einen ungültigen graphic gibt es keine Referenzeigenschaften: Es wird das kurze Array `[переданный graphic, 0, ""]` zurückgegeben. Überprüfen Sie die vollständige Länge, bevor Sie die Eigenschaften lesen. Dies ist weder Pascal record noch eine Liste von Objekten.

## Verhalten

- Der Befehl lautet tiledata und erfordert weltweit kein Element mit diesem graphic. Flags beschreiben die Ressource; Das Ergebnis ersetzt keine vollständige Routenprüfung.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Liest den erweiterten Hilfeeintrag static graphic von tiledata. Der Befehl lautet tiledata und erfordert weltweit kein Element mit diesem graphic. Flags beschreiben die Ressource; Das Ergebnis ersetzt keine vollständige Routenprüfung.

```csharp
case "getstatictiledata":
                    return BuildTileData(1, Arg(0));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. BuildTileData

Die `BuildTileData`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
return BuildTileData(0, Arg(0));
                case "getstatictiledata":
                    return BuildTileData(1, Arg(0));
                case "getlandtilesarray":
                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `BuildTileData`.

#### 3. BuildTileData

Die `BuildTileData`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
return BuildTileData(1, Arg(0));
                case "getlandtilesarray":
                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `BuildTileData`.

#### 4. BuildTileData

Die `BuildTileData`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `GetTileFlags`, `GetTileDataName` und `GetTileDataProperties` aufgerufen.

```csharp
private InjectionValue BuildTileData(int group, int tileId)
        {
            // Preserve the old [graphic, flags] indexes and append richer data.
            // Land: [graphic, flags, name, texId, wet, impassable, noDiagonal].
            // Static: [graphic, flags, name, weight, layer, count, animId, hue,
            //          lightIndex, height, wet, impassable, surface, foliage,
            //          door, wall, container].
            var values = new List<InjectionValue>
            {
                new InjectionValue(tileId),
                new InjectionValue(unchecked((int)bridge.GetTileFlags(group, tileId))),
                new InjectionValue(bridge.GetTileDataName(group, tileId))
            };
            values.AddRange(bridge.GetTileDataProperties(group, tileId).Select(value => new InjectionValue(value)));
            return new InjectionValue(values.ToArray());
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `BuildTileData`.

#### 5. GetTileFlags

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

#### 6. GetTileDataName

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

#### 7. GetTileDataProperties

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

Ergebnis des externen Befehls: Array aus 17-Feldern für gültiges graphic. Alle Felder Integer, außer name (String):

- `[0] graphic` - graphic/type-Datensätze.
- `[1] flags` – niederwertige 32-Flagbits.
- `[2] name` – Name von tiledata (String).
- `[3] weight` - Gewicht von tiledata.
- `[4] layer` – Nummer der Ausrüstungsschicht.
- `[5] count` ist das Count-Feld von tiledata, nicht die Anzahl der Artikel auf der Welt.
- `[6] animId` - ID-Animationen.
- `[7] hue` - hue von tiledata.
- `[8] lightIndex` – Lichtquellenindex.
- `[9] height` – Höhe graphic, nicht Welthöhe Z.
- `[10] wet` - 1, wenn wet installiert ist, sonst 0.
- `[11] impassable` - 1 wenn impassable, sonst 0.
- `[12] surface` - 1 wenn surface, sonst 0.
- `[13] foliage` - 1 wenn foliage, sonst 0.
- `[14] door` - 1 wenn door, sonst 0.
- `[15] wall` - 1 wenn wall, sonst 0.
- `[16] container` - 1 wenn container, sonst 0.

Für einen ungültigen graphic gibt es keine Referenzeigenschaften: Es wird das kurze Array `[переданный graphic, 0, ""]` zurückgegeben. Überprüfen Sie die vollständige Länge, bevor Sie die Eigenschaften lesen. Dies ist weder Pascal record noch eine Liste von Objekten.


## Beispiele

### Eintragsnamen lesen

```vb
# Eintragsnamen lesen
#
# Liest den erweiterten Hilfeeintrag static graphic von tiledata.
#
# Array aus 17-Feldern für gültiges graphic. Alle Felder Integer, außer name (String):
#
# - `[0] graphic` - graphic/type-Datensätze.
# - `[1] flags` – niederwertige 32-Flagbits.
# - `[2] name` – Name von tiledata (String).
# - `[3] weight` - Gewicht von tiledata.
# - `[4] layer` – Nummer der Ausrüstungsschicht.
# - `[5] count` ist das Count-Feld von tiledata, nicht die Anzahl der Artikel auf der Welt.
# - `[6] animId` - ID-Animationen.
# - `[7] hue` - hue von tiledata.
# - `[8] lightIndex` – Lichtquellenindex.
# - `[9] height` – Höhe graphic, nicht Welthöhe Z.
# - `[10] wet` - 1, wenn wet installiert ist, sonst 0.
# - `[11] impassable` - 1 wenn impassable, sonst 0.
# - `[12] surface` - 1 wenn surface, sonst 0.
# - `[13] foliage` - 1 wenn foliage, sonst 0.
# - `[14] door` - 1 wenn door, sonst 0.
# - `[15] wall` - 1 wenn wall, sonst 0.
# - `[16] container` - 1 wenn container, sonst 0.
#
# Für einen ungültigen graphic gibt es keine Referenzeigenschaften: Es wird das kurze Array
# `[переданный graphic, 0, ""]` zurückgegeben. Überprüfen Sie die vollständige Länge, bevor Sie
# die Eigenschaften lesen. Dies ist weder Pascal record noch eine Liste von Objekten.

SUB Main()
    # Tile – numerischer graphic der ausgewählten Tabelle.
    # data[2] enthält den Namen. Die Längenprüfung trennt einen vollständigen Eintrag von einem
    # kurzen Eintrag eines ungültigen graphic.

    # Tile – numerischer graphic der ausgewählten Tabelle.
    VAR data = UO.GetStaticTileData(0x0CCA)
    IF GetArrayLength(data) = 17 THEN
        UO.Print(data[2])
    ELSE
        UO.Print('Tiledata entry is unavailable')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Tile – numerischer graphic der ausgewählten Tabelle.
- data[2] enthält den Namen. Die Längenprüfung trennt einen vollständigen Eintrag von einem kurzen Eintrag eines ungültigen graphic.

### Überprüfen Sie die einzelnen booleschen Flags

```vb
# Überprüfen Sie die einzelnen booleschen Flags
#
# Liest den erweiterten Hilfeeintrag static graphic von tiledata.
#
# Array aus 17-Feldern für gültiges graphic. Alle Felder Integer, außer name (String):
#
# - `[0] graphic` - graphic/type-Datensätze.
# - `[1] flags` – niederwertige 32-Flagbits.
# - `[2] name` – Name von tiledata (String).
# - `[3] weight` - Gewicht von tiledata.
# - `[4] layer` – Nummer der Ausrüstungsschicht.
# - `[5] count` ist das Count-Feld von tiledata, nicht die Anzahl der Artikel auf der Welt.
# - `[6] animId` - ID-Animationen.
# - `[7] hue` - hue von tiledata.
# - `[8] lightIndex` – Lichtquellenindex.
# - `[9] height` – Höhe graphic, nicht Welthöhe Z.
# - `[10] wet` - 1, wenn wet installiert ist, sonst 0.
# - `[11] impassable` - 1 wenn impassable, sonst 0.
# - `[12] surface` - 1 wenn surface, sonst 0.
# - `[13] foliage` - 1 wenn foliage, sonst 0.
# - `[14] door` - 1 wenn door, sonst 0.
# - `[15] wall` - 1 wenn wall, sonst 0.
# - `[16] container` - 1 wenn container, sonst 0.
#
# Für einen ungültigen graphic gibt es keine Referenzeigenschaften: Es wird das kurze Array
# `[переданный graphic, 0, ""]` zurückgegeben. Überprüfen Sie die vollständige Länge, bevor Sie
# die Eigenschaften lesen. Dies ist weder Pascal record noch eine Liste von Objekten.

SUB Main()
    # data[11] – separates Feld impassable: 1=true, 0=false.
    # Bei dieser Prüfung werden andere Objekte in der Zelle oder die Fähigkeiten des Charakters
    # nicht berücksichtigt.

    # data[11] – separates Feld impassable: 1=true, 0=false.
    VAR data = UO.GetStaticTileData(0x0CCA)
    IF GetArrayLength(data) = 17 THEN
        IF data[11] THEN
            UO.Print('Impassable flag is set')
        ELSE
            UO.Print('Impassable flag is not set')
        END IF
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- data[11] – separates Feld impassable: 1=true, 0=false.
- Bei dieser Prüfung werden andere Objekte in der Zelle oder die Fähigkeiten des Charakters nicht berücksichtigt.

### Drucken Sie graphic und die allgemeine Flag-Maske

```vb
# Drucken Sie graphic und die allgemeine Flag-Maske
#
# Liest den erweiterten Hilfeeintrag static graphic von tiledata.
#
# Array aus 17-Feldern für gültiges graphic. Alle Felder Integer, außer name (String):
#
# - `[0] graphic` - graphic/type-Datensätze.
# - `[1] flags` – niederwertige 32-Flagbits.
# - `[2] name` – Name von tiledata (String).
# - `[3] weight` - Gewicht von tiledata.
# - `[4] layer` – Nummer der Ausrüstungsschicht.
# - `[5] count` ist das Count-Feld von tiledata, nicht die Anzahl der Artikel auf der Welt.
# - `[6] animId` - ID-Animationen.
# - `[7] hue` - hue von tiledata.
# - `[8] lightIndex` – Lichtquellenindex.
# - `[9] height` – Höhe graphic, nicht Welthöhe Z.
# - `[10] wet` - 1, wenn wet installiert ist, sonst 0.
# - `[11] impassable` - 1 wenn impassable, sonst 0.
# - `[12] surface` - 1 wenn surface, sonst 0.
# - `[13] foliage` - 1 wenn foliage, sonst 0.
# - `[14] door` - 1 wenn door, sonst 0.
# - `[15] wall` - 1 wenn wall, sonst 0.
# - `[16] container` - 1 wenn container, sonst 0.
#
# Für einen ungültigen graphic gibt es keine Referenzeigenschaften: Es wird das kurze Array
# `[переданный graphic, 0, ""]` zurückgegeben. Überprüfen Sie die vollständige Länge, bevor Sie
# die Eigenschaften lesen. Dies ist weder Pascal record noch eine Liste von Objekten.

SUB Main()
    # data[0] wiederholt das übertragene graphic, data[1] ist eine allgemeine Flag-Maske.
    # Die Maske kann mehrere Bits gleichzeitig enthalten; sein numerischer Wert ist nicht serial.

    # data[0] wiederholt das übertragene graphic, data[1] ist eine allgemeine Flag-Maske.
    VAR data = UO.GetStaticTileData(0x0CCA)
    IF GetArrayLength(data) = 17 THEN
        UO.Print('Graphic: ' + CStr(data[0]))
        UO.Print('Flags: ' + CStr(data[1]))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- data[0] wiederholt das übertragene graphic, data[1] ist eine allgemeine Flag-Maske.
- Die Maske kann mehrere Bits gleichzeitig enthalten; sein numerischer Wert ist nicht serial.

---

[ru](API-UO-GetStaticTileData) · [en](API-UO-GetStaticTileData-en) · [uk](API-UO-GetStaticTileData-uk) · [de](API-UO-GetStaticTileData-de) · [fr](API-UO-GetStaticTileData-fr) · [it](API-UO-GetStaticTileData-it) · [es](API-UO-GetStaticTileData-es) · [zh-tw](API-UO-GetStaticTileData-zh-tw) · [ja](API-UO-GetStaticTileData-ja) · [ko](API-UO-GetStaticTileData-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
