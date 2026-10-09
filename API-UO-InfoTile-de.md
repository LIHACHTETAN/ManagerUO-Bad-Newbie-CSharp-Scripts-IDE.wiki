# UO.InfoTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Zeigt Informationen zum Land/statischen Objekt der aktuellen Karte an.

## Genaue Syntax

```text
UO.InfoTile() -> Unit
UO.InfoTile(x:Any) -> Unit
UO.InfoTile(x:Any, y:Any) -> Unit
```

## Parameter

- `x` — Weltkoordinate X. In der Einzelargumentform wird Y aus dem Zeichen übernommen.
- `y` — Weltkoordinate Y. Zwei Argumente geben X/Y an; Dieser Befehl verfügt nicht über die Parameter Z oder map.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert. Das Ergebnis kann nicht als serial, graphic/type, Menge oder true/false zugeordnet werden. Die Informationen werden an die Schnittstelle/das Protokoll ausgegeben und nicht an das Skript zurückgegeben.

## Verhalten

- Ein interaktiver Befehl ohne Argumente öffnet den Bereich für Ground/Static; Die Auswahl des Gegenstands oder Charakters wird abgelehnt. Die ausgewählte Kachel wird im Fenster und Journal angezeigt.
- Ein reguläres Skript ohne Argumente liest X/Y eines Zeichens ohne Gültigkeitsbereich. Koordinatenformen suchen speziell nach dem Boden (Land) der angegebenen Zelle: Sie wählen nicht die statische Ebene bei Z aus.
- Im Befehlsmodus wird auch das gefundene Land im Fenster angezeigt. In einem normalen Skript werden Informationen im Protokoll ausgegeben. Um statische Datensätze in einem Array zu lesen, verwenden Sie GetStaticTileData/GetWorldCell.
- Die Karte muss geladen sein. Wenn kein Land vorhanden ist, gibt es kein zurückgegebenes Objekt – eine Meldung wird angezeigt.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteLegacyManualAlias

Zeigt Informationen zum Land/statischen Objekt der aktuellen Karte an.

Eingetragene Formulare:
```text
UO.InfoTile() -> Unit
UO.InfoTile(x:Any) -> Unit
UO.InfoTile(x:Any, y:Any) -> Unit
```

Ein interaktiver Befehl ohne Argumente öffnet den Bereich für Ground/Static; Die Auswahl des Gegenstands oder Charakters wird abgelehnt. Die ausgewählte Kachel wird im Fenster und Journal angezeigt.

Getestetes Fragment C#:
```csharp
case "infotile":
                    if (arguments.Length == 0 && bridge.RequestInteractiveTileInfoTarget() != 0)
                        break;
                    SystemMessage(bridge.GetTileInfoText(
                        arguments.Length > 0 ? Arg(0) : bridge.GetX(bridge.Self),
                        arguments.Length > 1 ? Arg(1) : bridge.GetY(bridge.Self),
                        bridge.WorldNumber));
                    break;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. RequestInteractiveTileInfoTarget

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Ein reguläres Skript ohne Argumente liest X/Y eines Zeichens ohne Gültigkeitsbereich. Koordinatenformulare suchen speziell nach dem Boden (Land) der angegebenen Zelle: Sie wählen nicht die statische Ebene bei Z aus.

Getestetes Fragment C#:
```csharp
public int RequestInteractiveTileInfoTarget()
        {
            if (!_interactiveCommands)
                return 0;

            return Invoke(() =>
            {
                _world.TargetManager.SetTargeting(selected =>
                {
                    bool valid = selected != null && selected is not Entity;
                    string result = valid
                        ? FormatTileInfo(selected, _world.MapIndex)
                        : "UO.InfoTile: select a land or static map tile, not an item or mobile.";
                    if (valid)
                        OpenInteractiveInfoGump("Basic Tile Information", result);
                    PrintInteractiveResult(result);
                }, 0, TargetType.Neutral);
                PrintInteractiveResult("UO.InfoTile: target a land or static map tile.");
                return 1;
            });
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `RequestInteractiveTileInfoTarget`.

#### 3. GetTileInfoText

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Im Befehlsmodus wird auch das gefundene Land im Fenster angezeigt. In einem normalen Skript werden Informationen im Protokoll ausgegeben. Um statische Datensätze in einem Array zu lesen, verwenden Sie GetStaticTileData/GetWorldCell.

Getestetes Fragment C#:
```csharp
public string GetTileInfoText(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
                return $"UO.InfoTile: map {map} is not the currently loaded map {_world.MapIndex}.";

            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Land)
                {
                    string result = FormatTileInfo(tile, map);
                    OpenInteractiveInfoGump("Basic Tile Information", result);
                    return result;
                }
            }
            return $"UO.InfoTile: no land tile is available at X={x}, Y={y}, map={map}.";
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetTileInfoText`.

#### 4. GetX

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Die Karte muss geladen sein. Wenn kein Land vorhanden ist, gibt es kein zurückgegebenes Objekt – eine Meldung wird angezeigt.

Getestetes Fragment C#:
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetX`.

#### 5. GetY

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Die Karte muss geladen sein. Wenn kein Land vorhanden ist, gibt es kein zurückgegebenes Objekt – eine Meldung wird angezeigt.

Getestetes Fragment C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetY`.

Unit – Es gibt keinen Rückgabewert. Das Ergebnis kann nicht als serial, graphic/type, Menge oder true/false zugeordnet werden. Die Informationen werden an die Schnittstelle/das Protokoll ausgegeben und nicht an das Skript zurückgegeben.


## Beispiele

### Der Boden unter der Figur

```vb
# Der Boden unter der Figur
#
# Zeigt Informationen zum Land/statischen Objekt der aktuellen Karte an.
#
# Unit – Es gibt keinen Rückgabewert. Das Ergebnis kann nicht als serial, graphic/type,
# Menge oder true/false. Die Informationen werden an die Schnittstelle/das Protokoll ausgegeben und nicht an das Skript zurückgegeben.

SUB Main()
    # Es gibt keine Argumente; in der Prozedur X/Y werden aus dem Zeichen übernommen.
    # Dies ist eine Informationsausgabe, nicht Array oder Layer-Nummer.

    UO.InfoTile()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Argumente; in der Prozedur X/Y werden aus dem Zeichen übernommen.
- Dies ist eine Informationsausgabe, nicht Array oder Layer-Nummer.

### Angegebene Zelle

```vb
# Angegebene Zelle
#
# Zeigt Informationen zum Land/statischen Objekt der aktuellen Karte an.
#
# Unit – Es gibt keinen Rückgabewert. Das Ergebnis kann nicht als serial, graphic/type,
# Menge oder true/false. Die Informationen werden an die Schnittstelle/das Protokoll ausgegeben und nicht an das Skript zurückgegeben.

SUB Main()
    # x=1445, y=1690 — Zelle der aktuellen Karte.
    # Der Befehl beschreibt den Boden dieser Zelle; Für ein statisches Objekt benötigen Sie ebenfalls eine interaktive Auswahl
    # API liest statisch.

    UO.InfoTile(1445, 1690)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- x=1445, y=1690 — Zelle der aktuellen Karte.
- Der Befehl beschreibt den Boden dieser Zelle; Für ein statisches Objekt benötigen Sie eine interaktive Auswahl oder API Lesestatik.

### Nachbarzelle entlang X

```vb
# Nachbarzelle entlang X
#
# Zeigt Informationen zum Land/statischen Objekt der aktuellen Karte an.
#
# Unit – Es gibt keinen Rückgabewert. Das Ergebnis kann nicht als serial, graphic/type,
# Menge oder true/false. Die Informationen werden an die Schnittstelle/das Protokoll ausgegeben und nicht an das Skript zurückgegeben.

SUB Main()
    # Es wurde nur x übertragen; Y bleibt die Koordinate des Zeichens.
    # Höhe und map werden nicht als Argumente angegeben.

    VAR x = UO.GetX() + 1
    UO.InfoTile(x)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es wurde nur x übertragen; Y bleibt die Koordinate des Zeichens.
- Höhe und map werden nicht als Argumente angegeben.

---

[ru](API-UO-InfoTile) · [en](API-UO-InfoTile-en) · [uk](API-UO-InfoTile-uk) · [de](API-UO-InfoTile-de) · [fr](API-UO-InfoTile-fr) · [it](API-UO-InfoTile-it) · [es](API-UO-InfoTile-es) · [zh-tw](API-UO-InfoTile-zh-tw) · [ja](API-UO-InfoTile-ja) · [ko](API-UO-InfoTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
