# UO.ClearFigures

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Löscht alle benutzerdefinierten Kartenformen und ihre runtime-Einträge.

## Genaue Syntax

```text
UO.ClearFigures() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- Löscht WorldMapGump.ClearYokoMapFigures und state.MapFigures. Die Basiskarte und UserStatics werden nicht verändert.
- ClearYokoMapFigures löscht dabei die statische Sammlung WorldMapGump, dann löscht der Befehl MapFigures von seinem runtime state. Dieser Bereinigungsbereich wird durch die gesamte Clientsammlung bestimmt, nicht nur durch den Namen des aufrufenden Skripts.
- Normale benutzerdefinierte Kartenmarkierungen (userMarkers.usr) bleiben erhalten.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Löscht alle benutzerdefinierten Kartenformen und ihre runtime-Einträge. Zu diesem Zeitpunkt werden `ClearMapFigures` aufgerufen. Der Status von `MapFigures` wird gelesen oder geändert. Reinigt WorldMapGump.ClearYokoMapFigures und state.MapFigures. Die Basiskarte und UserStatics werden nicht verändert. Normale benutzerdefinierte Kartenmarkierungen (userMarkers.usr) bleiben erhalten.

```csharp
case "clearfigures":
                    bridge.ClearMapFigures();
                    state.MapFigures.Clear();
                    return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. ClearMapFigures

Die `ClearMapFigures`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void ClearMapFigures() => Invoke(WorldMapGump.ClearYokoMapFigures);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `ClearMapFigures`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Klarer Zustand

```vb
# Klarer Zustand
#
# Löscht alle benutzerdefinierten Kartenformen und ihre runtime-Einträge.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Löscht alle benutzerdefinierten Kartenformen und ihre runtime-Einträge.

    # Löscht alle benutzerdefinierten Kartenformen und ihre runtime-Einträge.
    UO.ClearFigures()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Löscht alle benutzerdefinierten Kartenformen und ihre runtime-Einträge.

### Nach der Einrichtung löschen

```vb
# Nach der Einrichtung löschen
#
# Löscht alle benutzerdefinierten Kartenformen und ihre runtime-Einträge.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Erstellen Sie eine lokale Form für die aktuelle Karte und löschen Sie dann alle
    # benutzerdefinierten Formen.

    # Erstellen Sie eine lokale Form für die aktuelle Karte und löschen Sie dann alle benutzerdefinierten Formen.
    DIM figure(9)
    figure[0] = 0
    figure[1] = 0
    figure[2] = UO.GetX()
    figure[3] = UO.GetY()
    figure[4] = figure[2] + 1
    figure[5] = figure[3] + 1
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    figure[9] = UO.WorldNum()
    VAR figureId = UO.AddFigure(figure)
    UO.ClearFigures()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Erstellen Sie eine lokale Form für die aktuelle Karte und löschen Sie dann alle benutzerdefinierten Formen.

### Nachreinigung

```vb
# Nachreinigung
#
# Löscht alle benutzerdefinierten Kartenformen und ihre runtime-Einträge.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.

    # Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.
    UO.ClearFigures()
    UO.ClearFigures()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.

---

[ru](API-UO-ClearFigures) · [en](API-UO-ClearFigures-en) · [uk](API-UO-ClearFigures-uk) · [de](API-UO-ClearFigures-de) · [fr](API-UO-ClearFigures-fr) · [it](API-UO-ClearFigures-it) · [es](API-UO-ClearFigures-es) · [zh-tw](API-UO-ClearFigures-zh-tw) · [ja](API-UO-ClearFigures-ja) · [ko](API-UO-ClearFigures-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
