# UO.DragItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Nimmt einen bestimmten Gegenstand auf und merkt sich ihn für DropItem und runtime.

## Genaue Syntax

```text
UO.DragItem(ObjID:Any, Count:Any) -> Any
```

## Parameter

- `ObjID` — Serial eines bestimmten Elements/Zeichens: Zahl, hex/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus oder gespeicherter Name AddObject. Dies ist nicht type. Das Objekt muss geladen sein; Bitte überprüfen Sie Exists, bevor Sie fortfahren.
- `Count` — Die Anzahl der Einheiten in einem Stapel. 0 oder ein negativer Wert bedeutet den gesamten Stapel; Das Positive wird durch die verfügbare Menge begrenzt. Es ist NICHT die Anzahl der Stapel, die MassMove begrenzt.

## Rückgabewert

Integer 1 – der Kunde hat die Erhöhung akzeptiert; 0 – Element nicht gefunden oder PickUp fehlgeschlagen. Die Any-Kompatibilitätsmetadaten bedeuten nicht, dass es sich um einen beliebigen Ergebnistyp handelt. Das ist nicht serial.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Beide Argumente sind erforderlich. Es gibt kein eingebautes Warten auf Bestätigung; Die Form Drag(id,amount,timeout) fügt die Erwartung eines lokalen Picking hinzu.
- Führen Sie nach einer erfolgreichen Erfassung die Aktion DropItem aus. Ein manuell mit der Maus aufgenommenes Element setzt nicht den DragItem-Speicher des angegebenen runtime.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Nimmt einen bestimmten Gegenstand auf und merkt sich ihn für DropItem und runtime. Zu diesem Zeitpunkt werden `DragItem` aufgerufen. Beide Argumente sind erforderlich. Es gibt kein eingebautes Warten auf Bestätigung; Die Form Drag(id,amount,timeout) fügt die Erwartung eines lokalen Picking hinzu. Schließen Sie nach einer erfolgreichen Erfassung die Aktion DropItem ab. Ein manuell mit der Maus aufgenommenes Element setzt nicht den DragItem-Speicher des angegebenen runtime.

```csharp
case "dragitem": return new InjectionValue(bridge.DragItem(Arg(0), Arg(1)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. DragItem

Die `DragItem`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int DragItem(int id, int amount)
        {
            bool picked = Invoke(() =>
            {
                Item item = _world.Items.Get((uint)id);
                if (item == null) return false;
                ushort moveAmount = amount <= 0 ? item.Amount : (ushort)Math.Min(item.Amount, amount);
                return GameActions.PickUp(_world, item.Serial, 0, 0, moveAmount);
            });
            _draggedItem = picked ? id : 0;
            return picked ? 1 : 0;
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `DragItem`.

Ergebnis des externen Befehls: Integer 1 – der Client hat den Anstieg akzeptiert; 0 – Element nicht gefunden oder PickUp fehlgeschlagen. Die Any-Kompatibilitätsmetadaten bedeuten nicht, dass es sich um einen beliebigen Ergebnistyp handelt. Das ist nicht serial.


## Beispiele

### Heben Sie den gesamten Stapel an

```vb
# Heben Sie den gesamten Stapel an
#
# Nimmt einen bestimmten Gegenstand auf und merkt sich ihn für DropItem und runtime.
#
# Integer 1 – der Kunde hat die Erhöhung akzeptiert; 0 – Element nicht gefunden oder PickUp
# fehlgeschlagen. Die Any-Kompatibilitätsmetadaten bedeuten nicht, dass es sich um einen
# beliebigen Ergebnistyp handelt. Das ist nicht serial.
#
# Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE
# THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result =
# 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf
# kann die Aktion wiederholen oder einen geänderten Zustand lesen.

SUB Main()
    # ObjID=loot bis AddObject, Count=0 – der gesamte Stapel.
    # Das zweite Team lässt den gleichen aufgenommenen Gegenstand fallen.

    # ObjID=loot bis AddObject, Count=0 – der gesamte Stapel.
    IF UO.DragItem('loot', 0) THEN
        VAR ok = UO.DropItem('backpack', -1, -1, 0)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ObjID=loot bis AddObject, Count=0 – der gesamte Stapel.
- Das zweite Team lässt den gleichen aufgenommenen Gegenstand fallen.

### Erhöhen Sie fünf Einheiten

```vb
# Erhöhen Sie fünf Einheiten
#
# Nimmt einen bestimmten Gegenstand auf und merkt sich ihn für DropItem und runtime.
#
# Integer 1 – der Kunde hat die Erhöhung akzeptiert; 0 – Element nicht gefunden oder PickUp
# fehlgeschlagen. Die Any-Kompatibilitätsmetadaten bedeuten nicht, dass es sich um einen
# beliebigen Ergebnistyp handelt. Das ist nicht serial.
#
# Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE
# THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result =
# 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf
# kann die Aktion wiederholen oder einen geänderten Zustand lesen.

SUB Main()
    # Ersetzen Sie ObjID durch Ihr serial. Count=5 bezieht sich auf Einheiten desselben Stapels.
    # Die Position 44/55 befindet sich im Rucksackgummi.

    # Ersetzen Sie ObjID durch Ihr serial. Count=5 bezieht sich auf Einheiten desselben Stapels.
    IF UO.DragItem(0x40001234, 5) THEN
        VAR ok = UO.DropItem('backpack', 44, 55, 0)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Ersetzen Sie ObjID durch Ihr serial. Count=5 bezieht sich auf Einheiten desselben Stapels.
- Die Position 44/55 befindet sich im Rucksackgummi.

### Fehlgeschlagene Aufnahme anzeigen

```vb
# Fehlgeschlagene Aufnahme anzeigen
#
# Nimmt einen bestimmten Gegenstand auf und merkt sich ihn für DropItem und runtime.
#
# Integer 1 – der Kunde hat die Erhöhung akzeptiert; 0 – Element nicht gefunden oder PickUp
# fehlgeschlagen. Die Any-Kompatibilitätsmetadaten bedeuten nicht, dass es sich um einen
# beliebigen Ergebnistyp handelt. Das ist nicht serial.
#
# Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE
# THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result =
# 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf
# kann die Aktion wiederholen oder einen geänderten Zustand lesen.

SUB Main()
    # picked — Integer 1/0.
    # Rufen Sie DropItem nach einer fehlgeschlagenen Erfassung nicht auf: Der Cursor gehört
    # möglicherweise zu einer anderen Aktivität.

    # picked — Integer 1/0.
    VAR picked = UO.DragItem('loot', 0)
    IF picked = 0 THEN
        UO.Print('Item was not picked up')
    ELSE
        VAR ok = UO.DropItem('backpack', -1, -1, 0)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- picked — Integer 1/0.
- Rufen Sie DropItem nach einer fehlgeschlagenen Erfassung nicht auf: Der Cursor gehört möglicherweise zu einer anderen Aktivität.

---

[ru](API-UO-DragItem) · [en](API-UO-DragItem-en) · [uk](API-UO-DragItem-uk) · [de](API-UO-DragItem-de) · [fr](API-UO-DragItem-fr) · [it](API-UO-DragItem-it) · [es](API-UO-DragItem-es) · [zh-tw](API-UO-DragItem-zh-tw) · [ja](API-UO-DragItem-ja) · [ko](API-UO-DragItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
