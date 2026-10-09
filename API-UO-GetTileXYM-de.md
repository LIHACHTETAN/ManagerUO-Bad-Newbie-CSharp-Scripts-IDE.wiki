# UO.GetTileXYM

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest den passenden graphic ID aus der Objektkette der Zelle der aktuell geladenen Spielkarte.

## Genaue Syntax

```text
UO.GetTileXYM(x:Any, y:Any, map:Any, tileStart:Any, tileEnd:Any, uoPath:Any) -> Any
```

## Parameter

- `x` — Koordinate X der Zelle, Integer.
- `y` — Koordinate Y der Zelle, Integer.
- `map` — Kartennummer; muss mit World.MapIndex übereinstimmen und World.Map muss vorhanden sein.
- `tileStart` — Unterer aktivierter Grenzwert Graphic.
- `tileEnd` — Oberer eingeschlossener Grenzwert Graphic. Der umgekehrte Bereich wird nicht neu angeordnet und erzeugt keine Übereinstimmungen.
- `uoPath` — Die Kompatibilitätseinstellung wird in String konvertiert, aber der aktuelle bridge verwendet sie nicht und lädt den anderen UO-Dateiordner nicht.

## Rückgabewert

Array Integer mit flachen Vieren [graphic,x,y,z,graphic,x,y,z,...]. Der Kartenfehler gibt ein leeres Array und eine Meldung aus; Keine Übereinstimmungen führen ebenfalls zu einem leeren Array.

## Verhalten

- Geht entlang World.Map.GetTile(x,y).TNext und prüft tileStart<=Graphic<=tileEnd. Objekttypen werden nicht separat gefiltert: Dies ist eine Kette von Zellen, nicht nur statics.
- Der Befehl liest die geladene Geometrie des Clients. Daten von einem anderen map/facet werden nicht geladen. Der Parameter uoPath wird nicht zum Herunterladen von Dateien verwendet. Die Anzahl der Einträge entspricht der Länge des Arrays/4.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. GetTileXYM

Liest den passenden graphic ID aus der Objektkette der Zelle der aktuell geladenen Spielkarte. Zu diesem Zeitpunkt werden `GetTileXYM` aufgerufen. Geht entlang World.Map.GetTile(x,y).TNext und prüft tileStart<=Graphic<=tileEnd. Objekttypen werden nicht separat gefiltert: Dies ist eine Zellkette, nicht nur statics. Der Befehl liest die geladene Geometrie des Clients. Daten von einem anderen map/facet werden nicht geladen. Der Parameter uoPath wird nicht zum Herunterladen von Dateien verwendet. Die Anzahl der Einträge entspricht der Länge des Arrays/4.

```csharp
public InjectionValue GetTileXYM(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue tileStart, InjectionValue tileEnd, InjectionValue uoPath)
            => ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetTileXYM`.

#### 2. GetTileXYM

Die `GetTileXYM`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int[] GetTileXYM(int x, int y, int map, int tileStart, int tileEnd, string uoPath) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
            {
                Error($"UO.GetTileXYM: map {map} is not the currently loaded map {_world.MapIndex}");
                return Array.Empty<int>();
            }
            var result = new List<int>();
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile.Graphic < tileStart || tile.Graphic > tileEnd)
                    continue;
                result.Add(tile.Graphic);
                result.Add(tile.X);
                result.Add(tile.Y);
                result.Add(tile.Z);
            }
            return result.ToArray();
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetTileXYM`.

Ergebnis des externen Befehls: Array Integer mit Flat Fours [graphic,x,y,z,graphic,x,y,z,...]. Der Kartenfehler gibt ein leeres Array und eine Meldung aus; Keine Übereinstimmungen führen ebenfalls zu einem leeren Array.


## Beispiele

### Alle Diagramme der aktuellen Zelle

```vb
# Alle Diagramme der aktuellen Zelle
#
# Liest den passenden graphic ID aus der Objektkette der Zelle der aktuell geladenen Spielkarte.
#
# Array Integer mit flachen Vieren [graphic,x,y,z,graphic,x,y,z,...]. Der Kartenfehler gibt ein
# leeres Array und eine Meldung aus; Keine Übereinstimmungen führen ebenfalls zu einem leeren
# Array.

SUB Main()
    # Jeder Eintrag benötigt vier Integer.

    # Jeder Eintrag benötigt vier Integer.
    VAR tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,'')
    UO.Print(STR(GetArrayLength(tiles)/4))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Jeder Eintrag benötigt vier Integer.

### Drucken Sie graphic und Höhe

```vb
# Drucken Sie graphic und Höhe
#
# Liest den passenden graphic ID aus der Objektkette der Zelle der aktuell geladenen Spielkarte.
#
# Array Integer mit flachen Vieren [graphic,x,y,z,graphic,x,y,z,...]. Der Kartenfehler gibt ein
# leeres Array und eine Meldung aus; Keine Übereinstimmungen führen ebenfalls zu einem leeren
# Array.

SUB Main()
    # Die Indizes i und i+3 entsprechen graphic und z eines Datensatzes.

    # Die Indizes i und i+3 entsprechen graphic und z eines Datensatzes.
    VAR tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,'')
    FOR i = 0 TO GetArrayLength(tiles)-1 STEP 4
        UO.Print(STR(tiles[i])+' '+STR(tiles[i+3]))
    NEXT
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Indizes i und i+3 entsprechen graphic und z eines Datensatzes.

### Reverse-Bereich

```vb
# Reverse-Bereich
#
# Liest den passenden graphic ID aus der Objektkette der Zelle der aktuell geladenen Spielkarte.
#
# Array Integer mit flachen Vieren [graphic,x,y,z,graphic,x,y,z,...]. Der Kartenfehler gibt ein
# leeres Array und eine Meldung aus; Keine Übereinstimmungen führen ebenfalls zu einem leeren
# Array.

SUB Main()
    # Der Bereich 100..99 enthält kein graphic und erzeugt ein leeres Array.

    # Der Bereich 100..99 enthält kein graphic und erzeugt ein leeres Array.
    VAR tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),100,99,'')
    UO.Print(STR(GetArrayLength(tiles)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Bereich 100..99 enthält kein graphic und erzeugt ein leeres Array.

---

[ru](API-UO-GetTileXYM) · [en](API-UO-GetTileXYM-en) · [uk](API-UO-GetTileXYM-uk) · [de](API-UO-GetTileXYM-de) · [fr](API-UO-GetTileXYM-fr) · [it](API-UO-GetTileXYM-it) · [es](API-UO-GetTileXYM-es) · [zh-tw](API-UO-GetTileXYM-zh-tw) · [ja](API-UO-GetTileXYM-ja) · [ko](API-UO-GetTileXYM-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
