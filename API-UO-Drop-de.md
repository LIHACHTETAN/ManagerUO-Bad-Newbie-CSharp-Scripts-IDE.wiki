# UO.Drop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Führt eine vollständige Übertragung des angegebenen Gegenstands durch, standardmäßig auf den Boden unter dem Charakter.

## Genaue Syntax

```text
UO.Drop(ObjID:Any, Count:Any, X:Any, Y:Any, Z:Any) -> Any
UO.Drop(object:Any) -> Integer
UO.Drop(object:Any, count:Any) -> Integer
UO.Drop(object:Any, count:Any, destination:Any) -> Integer
```

## Parameter

- `object` — Serial eines bestimmten Elements/Zeichens: Zahl, hex/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus oder gespeicherter Name AddObject. Dies ist nicht type. Das Objekt muss geladen sein; Bitte überprüfen Sie Exists, bevor Sie fortfahren.
- `ObjID` — Serial eines bestimmten Elements/Zeichens: Zahl, hex/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus oder gespeicherter Name AddObject. Dies ist nicht type. Das Objekt muss geladen sein; Bitte überprüfen Sie Exists, bevor Sie fortfahren.
- `count` — Die Anzahl der Einheiten in einem Stapel. 0 oder ein negativer Wert bedeutet den gesamten Stapel; Das Positive wird durch die verfügbare Menge begrenzt. Es ist NICHT die Anzahl der Stapel, die MassMove begrenzt. In der Kurzform ohne count ist 0 gleich.
- `Count` — Die Anzahl der Einheiten in einem Stapel. 0 oder ein negativer Wert bedeutet den gesamten Stapel; Das Positive wird durch die verfügbare Menge begrenzt. Es ist NICHT die Anzahl der Stapel, die MassMove begrenzt. In der Kurzform ohne count ist 0 gleich.
- `destination` — Nur in der Form mit drei Argumenten: Serial Container- oder Setname AddObject; backpack/self/my wählen Sie einen Rucksack, receiving/catchbag - SetCatchBag und ohne Rucksack. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sind gültig, wenn sie in den richtigen Container aufgelöst werden. ground oder 0 wählt eindeutig Land aus; -1 ist der bisherige Rucksackselektor. Ein unbekannter oder nicht angegebener Name verursacht einen Fehler, bevor das Element erfasst wird. Ohne Zielargument wird der Rucksack verwendet.
- `X` — Nur in Form mit fünf Argumenten: Welt-X-Ziel auf der Erde.
- `Y` — Welt Y für die Form mit fünf Argumenten.
- `Z` — Welthöhe für die Form mit fünf Argumenten.

## Rückgabewert

Integer 1 – die vollständige Übertragungsanforderung wurde vom Client akzeptiert; 0 – fehlgeschlagen. Das mit fünf Argumenten kompatible Formular hat die Metadaten Any, gibt aber tatsächlich auch Integer 1/0 zurück. Dies ist kein Zurücksetzen auf den zuvor verwendeten DragItem: Verwenden Sie dafür DropItem.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Registrierte Formulare mit den Argumenten 1, 2, 3 und 5. Es gibt kein Formular mit vier Argumenten.
- Drop(item) überträgt den gesamten Stapel auf den Boden darunter; Drop(item,count) gibt Einheiten an; Drop(item,count,destination) ermöglicht Container.
- Drop(item,count,X,Y,Z) bedeutet immer Land. Für einen Container mit Gump-Koordinaten verwenden Sie MoveItem.
- Es gelten Aufhebungsbeschränkungen, DropCheckCoord und Serverprüfungen. Das Team wartet nicht auf eine gesonderte Lieferbestätigung.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteLegacyManualAlias

Führt eine vollständige Übertragung des angegebenen Gegenstands durch, standardmäßig auf den Boden unter dem Charakter. Registrierte Formulare mit den Argumenten 1, 2, 3 und 5. Es gibt kein Formular mit vier Argumenten. Drop(item) überträgt den gesamten Stapel auf den Boden darunter; Drop(item,count) gibt Einheiten an; Drop(item,count,destination) ermöglicht Container. Drop(item,count,X,Y,Z) bedeutet immer Land. Für einen Container mit Gump-Koordinaten verwenden Sie MoveItem. Es gelten Aufhebungsbeschränkungen, DropCheckCoord und Serverprüfungen. Das Team wartet nicht auf eine gesonderte Lieferbestätigung.

```csharp
case "drop":
                    if (arguments.Length > 0)
                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));
                    return InjectionValue.False;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. ExecuteClientApiCompatibility

Die `ExecuteClientApiCompatibility`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
case "drop": return new InjectionValue(MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4)) ? 1 : 0);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 3. MoveItemChecked

Die `MoveItemChecked`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `GetX`, `GetY` und `MoveItem` aufgerufen. Der Status von `DropCheckCoord` wird gelesen oder geändert.

```csharp
private bool MoveItemChecked(int id, int amount, int targetContainer, int x, int y, int z)
        {
            if (id == 0)
                return false;
            if (targetContainer == 0 && state.DropCheckCoord != 0)
            {
                int playerX = bridge.GetX(bridge.Self);
                int playerY = bridge.GetY(bridge.Self);
                if (Math.Max(Math.Abs(x - playerX), Math.Abs(y - playerY)) > 2)
                {
                    SystemMessage("Drop cancelled: destination is more than 2 tiles away (DropCheckCoord is enabled).");
                    return false;
                }
            }

            return bridge.MoveItem(id, amount, targetContainer, x, y, z) != 0;
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `MoveItemChecked`.

#### 4. GetX

Die `GetX`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetX`.

#### 5. GetY

Die `GetY`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetY`.

#### 6. MoveItem

Die `MoveItem`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
return MoveItem(id, amount, destination);
        }
        public int MoveItem(int id, int amount, int targetContainerId)
        {
            bool moved = Invoke(() =>
            {
                // Keep the implicit grab-bag default for bridge callers, but never
                // silently redirect an explicitly requested missing destination.
                int destination = targetContainerId;
                if (destination == 0)
                    destination = (int)(ProfileManager.CurrentProfile?.GrabBagSerial ?? 0);
                if (destination == 0)
                    destination = (int)(_world.Player?.FindItemByLayer(Layer.Backpack)?.Serial ?? 0);
                return destination != 0 && TryMoveItemRequest(id, amount, destination, -1, -1, 0);
            }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `MoveItem`.

#### 7. MoveItem

Die `MoveItem`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Der Status von `GrabDelay` wird gelesen oder geändert.

```csharp
public int MoveItem(int id, int amount, int targetContainerId)
        {
            bool moved = Invoke(() =>
            {
                // Keep the implicit grab-bag default for bridge callers, but never
                // silently redirect an explicitly requested missing destination.
                int destination = targetContainerId;
                if (destination == 0)
                    destination = (int)(ProfileManager.CurrentProfile?.GrabBagSerial ?? 0);
                if (destination == 0)
                    destination = (int)(_world.Player?.FindItemByLayer(Layer.Backpack)?.Serial ?? 0);
                return destination != 0 && TryMoveItemRequest(id, amount, destination, -1, -1, 0);
            });
            if (moved && State.GrabDelay > 0)
            {
                Wait(State.GrabDelay);
            }
            return moved ? 1 : 0;
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `MoveItem`.

#### 8. MoveItem

Die `MoveItem`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Der Status von `GrabDelay` wird gelesen oder geändert.

```csharp
public int MoveItem(int id, int amount, int targetContainerId, int x, int y, int z)
        {
            bool moved = Invoke(() => TryMoveItemRequest(id, amount, targetContainerId, x, y, z));
            if (moved && State.GrabDelay > 0)
            {
                Wait(State.GrabDelay);
            }
            return moved ? 1 : 0;
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `MoveItem`.

Ergebnis des externen Befehls: Integer 1 – die vollständige Übertragungsanforderung wurde vom Client akzeptiert; 0 – fehlgeschlagen. Das mit fünf Argumenten kompatible Formular hat die Metadaten Any, gibt aber tatsächlich auch Integer 1/0 zurück. Dies ist kein Zurücksetzen auf den zuvor verwendeten DragItem: Verwenden Sie dafür DropItem.


## Beispiele

### Der ganze Stapel liegt unter Ihren Füßen

```vb
# Der ganze Stapel liegt unter Ihren Füßen
#
# Führt eine vollständige Übertragung des angegebenen Gegenstands durch, standardmäßig auf den
# Boden unter dem Charakter.
#
# Integer 1 – die vollständige Übertragungsanforderung wurde vom Client akzeptiert; 0 –
# fehlgeschlagen. Das mit fünf Argumenten kompatible Formular hat die Metadaten Any, gibt aber
# tatsächlich auch Integer 1/0 zurück. Dies ist kein Zurücksetzen auf den zuvor verwendeten
# DragItem: Verwenden Sie dafür DropItem.
#
# Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE
# THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result =
# 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf
# kann die Aktion wiederholen oder einen geänderten Zustand lesen.

SUB Main()
    # object=loot über AddObject, count=0 standardmäßig.
    # Ziel – der aktuelle Punkt des Charakters auf dem Boden.

    # object=loot über AddObject, count=0 standardmäßig.
    VAR ok = UO.Drop('loot')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- object=loot über AddObject, count=0 standardmäßig.
- Ziel – der aktuelle Punkt des Charakters auf dem Boden.

### Fünf Einheiten in einem Rucksack

```vb
# Fünf Einheiten in einem Rucksack
#
# Führt eine vollständige Übertragung des angegebenen Gegenstands durch, standardmäßig auf den
# Boden unter dem Charakter.
#
# Integer 1 – die vollständige Übertragungsanforderung wurde vom Client akzeptiert; 0 –
# fehlgeschlagen. Das mit fünf Argumenten kompatible Formular hat die Metadaten Any, gibt aber
# tatsächlich auch Integer 1/0 zurück. Dies ist kein Zurücksetzen auf den zuvor verwendeten
# DragItem: Verwenden Sie dafür DropItem.
#
# Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE
# THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result =
# 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf
# kann die Aktion wiederholen oder einen geänderten Zustand lesen.

SUB Main()
    # count=5 Einheiten eines Stapels; destination=backpack.
    # Das dritte Argument hier ist ein Container, nicht X.

    # count=5 Einheiten eines Stapels; destination=backpack.
    VAR ok = UO.Drop('loot', 5, 'backpack')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- count=5 Einheiten eines Stapels; destination=backpack.
- Das dritte Argument hier ist ein Container, nicht X.

### Ein klarer Punkt vor Ort

```vb
# Ein klarer Punkt vor Ort
#
# Führt eine vollständige Übertragung des angegebenen Gegenstands durch, standardmäßig auf den
# Boden unter dem Charakter.
#
# Integer 1 – die vollständige Übertragungsanforderung wurde vom Client akzeptiert; 0 –
# fehlgeschlagen. Das mit fünf Argumenten kompatible Formular hat die Metadaten Any, gibt aber
# tatsächlich auch Integer 1/0 zurück. Dies ist kein Zurücksetzen auf den zuvor verwendeten
# DragItem: Verwenden Sie dafür DropItem.
#
# Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE
# THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result =
# 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf
# kann die Aktion wiederholen oder einen geänderten Zustand lesen.

SUB Main()
    # Ersetzen Sie ObjID durch Ihr serial; Count=0 gesamter Stapel; X/Y/Z=1445/1690/0.
    # Für dieses Formular ist der dritte Wert X. Es ist kein vorläufiges Drag erforderlich.

    # Ersetzen Sie ObjID durch Ihr serial; Count=0 gesamter Stapel; X/Y/Z=1445/1690/0.
    VAR ok = UO.Drop(0x40001234, 0, 1445, 1690, 0)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Ersetzen Sie ObjID durch Ihr serial; Count=0 gesamter Stapel; X/Y/Z=1445/1690/0.
- Für dieses Formular ist der dritte Wert X. Es ist kein vorläufiges Drag erforderlich.

---

[ru](API-UO-Drop) · [en](API-UO-Drop-en) · [uk](API-UO-Drop-uk) · [de](API-UO-Drop-de) · [fr](API-UO-Drop-fr) · [it](API-UO-Drop-it) · [es](API-UO-Drop-es) · [zh-tw](API-UO-Drop-zh-tw) · [ja](API-UO-Drop-ja) · [ko](API-UO-Drop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
