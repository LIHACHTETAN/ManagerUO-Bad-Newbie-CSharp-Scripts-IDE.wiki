# UO.DropItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Setzt einen Gegenstand zurück, der zuvor erfolgreich von Drag/DragItem im selben runtime eingenommen wurde.

## Genaue Syntax

```text
UO.DropItem(MoveIntoID:Any, X:Any, Y:Any, Z:Any) -> Any
```

## Parameter

- `MoveIntoID` — Ziel Serial, backpack oder Setname AddObject. Die Zahl 0 bedeutet Erde. Verwenden Sie backpack anstelle von self: Dieses Low-Level-Argument löst self in ein serial-Zeichen auf.
- `X` — Für einen Behälter – ein Platz im Gump (-1/65535 automatisch); für die Erde - Welt X.
- `Y` — Für einen Behälter – ein Platz im Gump (-1/65535 automatisch); für die Erde - Welt Y.
- `Z` — Fallhöhe; im Container normalerweise 0, am Boden ist der eigentliche Punkt Z.

## Rückgabewert

Integer 1 – Reset wurde gesendet und der Cursor ist mit Dropped markiert; 0 – Es gab keinen erfolgreichen DragItem, der Cursor hat sich geändert/ist nicht verfügbar oder die Zuweisung ist ungültig. Die Any-Kompatibilitätsmetadaten ändern dieses Ergebnis nicht. Dies ist keine Menge oder serial.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Alle vier Argumente sind erforderlich. Bei dieser Option wird der Gegenstand nicht erneut eingenommen; Drop und MoveItem führen eine vollständige Übertragung über serial durch.
- Es wird überprüft, ob das von diesem runtime gespeicherte Objekt gehalten wird. Ein von jemand anderem oder mit der Hand genommener Gegenstand darf nicht versehentlich fallen gelassen werden.
- Nach dem Senden wird der Aufnahmespeicher gelöscht. Durch das Festlegen von GrabDelay wird eine Pause zum Skriptfluss hinzugefügt. Nach Rückkehr ist ein Serverausfall möglich.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Setzt einen Gegenstand zurück, der zuvor erfolgreich von Drag/DragItem im selben runtime eingenommen wurde. Zu diesem Zeitpunkt werden `DropDraggedItem` aufgerufen. Alle vier Argumente sind erforderlich. Bei dieser Option wird der Gegenstand nicht erneut eingenommen; Drop und MoveItem führen eine vollständige Übertragung über serial durch. Es wird überprüft, ob das von diesem runtime gespeicherte Objekt gehalten wird. Ein von jemand anderem oder mit der Hand genommener Gegenstand darf nicht versehentlich fallen gelassen werden. Nach dem Senden wird der Aufnahmespeicher gelöscht. Installiertes GrabDelay fügt eine Pause im Skriptfluss hinzu. Nach Rückkehr ist ein Serverausfall möglich.

```csharp
case "dropitem": return new InjectionValue(bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. DropDraggedItem

Die `DropDraggedItem`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `Get` aufgerufen. Der Status von `GrabDelay` wird gelesen oder geändert.

```csharp
public int DropDraggedItem(int targetContainerId, int x, int y, int z)
        {
            int item = _draggedItem;
            if (item == 0)
            {
                Error("UO.DropItem: DragItem must successfully pick up an item first.");
                return 0;
            }
            bool dropped = Invoke(() =>
            {
                var hold = Client.UO?.World?.ItemHold;
                if (hold == null || !hold.Enabled || hold.Serial != (uint)item || hold.IsFixedPosition
                    || targetContainerId == item
                    || (targetContainerId > 0 && _world.Get((uint)targetContainerId) == null))
                    return false;
                GameActions.DropItem((uint)item, x, y, z, (uint)Math.Max(0, targetContainerId));
                return hold.Dropped;
            });
            if (dropped) _draggedItem = 0;
            if (dropped && State.GrabDelay > 0)
                Wait(State.GrabDelay);
            return dropped ? 1 : 0;
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `DropDraggedItem`.

Ergebnis des externen Befehls: Integer 1 - Reset wird gesendet und der Cursor wird mit Dropped markiert; 0 – Es gab keinen erfolgreichen DragItem, der Cursor hat sich geändert/ist nicht verfügbar oder die Zuweisung ist ungültig. Die Any-Kompatibilitätsmetadaten ändern dieses Ergebnis nicht. Dies ist keine Menge oder serial.


## Beispiele

### Automatischer Platz im Rucksack

```vb
# Automatischer Platz im Rucksack
#
# Setzt einen Gegenstand zurück, der zuvor erfolgreich von Drag/DragItem im selben runtime
# eingenommen wurde.
#
# Integer 1 – Reset wurde gesendet und der Cursor ist mit Dropped markiert; 0 – Es gab keinen
# erfolgreichen DragItem, der Cursor hat sich geändert/ist nicht verfügbar oder die Zuweisung
# ist ungültig. Die Any-Kompatibilitätsmetadaten ändern dieses Ergebnis nicht. Dies ist keine
# Menge oder serial.
#
# Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE
# THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result =
# 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf
# kann die Aktion wiederholen oder einen geänderten Zustand lesen.

SUB Main()
    # MoveIntoID=backpack, X/Y=-1, Z=0.
    # Die erfolgreiche Erfassung wird vor der Freigabe überprüft.

    # MoveIntoID=backpack, X/Y=-1, Z=0.
    IF UO.DragItem('loot', 0) THEN
        VAR ok = UO.DropItem('backpack', -1, -1, 0)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- MoveIntoID=backpack, X/Y=-1, Z=0.
- Die erfolgreiche Erfassung wird vor der Freigabe überprüft.

### Platz in der Brust

```vb
# Platz in der Brust
#
# Setzt einen Gegenstand zurück, der zuvor erfolgreich von Drag/DragItem im selben runtime
# eingenommen wurde.
#
# Integer 1 – Reset wurde gesendet und der Cursor ist mit Dropped markiert; 0 – Es gab keinen
# erfolgreichen DragItem, der Cursor hat sich geändert/ist nicht verfügbar oder die Zuweisung
# ist ungültig. Die Any-Kompatibilitätsmetadaten ändern dieses Ergebnis nicht. Dies ist keine
# Menge oder serial.
#
# Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE
# THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result =
# 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf
# kann die Aktion wiederholen oder einen geänderten Zustand lesen.

SUB Main()
    # chest wird über AddObject angegeben. X=60/Y=70 - Koordinaten in seinem Gump.
    # amount=10 bezieht sich auf Drag, DropItem hat keine eigene Menge.

    # chest wird über AddObject angegeben. X=60/Y=70 - Koordinaten in seinem Gump.
    IF UO.Drag('loot', 10) THEN
        VAR ok = UO.DropItem('chest', 60, 70, 0)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- chest wird über AddObject angegeben. X=60/Y=70 - Koordinaten in seinem Gump.
- amount=10 bezieht sich auf Drag, DropItem hat keine eigene Menge.

### Unter der Figur auf den Boden legen

```vb
# Unter der Figur auf den Boden legen
#
# Setzt einen Gegenstand zurück, der zuvor erfolgreich von Drag/DragItem im selben runtime
# eingenommen wurde.
#
# Integer 1 – Reset wurde gesendet und der Cursor ist mit Dropped markiert; 0 – Es gab keinen
# erfolgreichen DragItem, der Cursor hat sich geändert/ist nicht verfügbar oder die Zuweisung
# ist ungültig. Die Any-Kompatibilitätsmetadaten ändern dieses Ergebnis nicht. Dies ist keine
# Menge oder serial.
#
# Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE
# THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result =
# 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf
# kann die Aktion wiederholen oder einen geänderten Zustand lesen.

SUB Main()
    # MoveIntoID=0 wählt eindeutig Land.
    # X/Y/Z ist ein Weltpunkt, keine Containerkoordinaten.

    # MoveIntoID=0 wählt eindeutig Land.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    IF UO.DragItem('loot', 0) THEN
        VAR ok = UO.DropItem(0, x, y, z)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- MoveIntoID=0 wählt eindeutig Land.
- X/Y/Z ist ein Weltpunkt, keine Containerkoordinaten.

---

[ru](API-UO-DropItem) · [en](API-UO-DropItem-en) · [uk](API-UO-DropItem-uk) · [de](API-UO-DropItem-de) · [fr](API-UO-DropItem-fr) · [it](API-UO-DropItem-it) · [es](API-UO-DropItem-es) · [zh-tw](API-UO-DropItem-zh-tw) · [ja](API-UO-DropItem-ja) · [ko](API-UO-DropItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
