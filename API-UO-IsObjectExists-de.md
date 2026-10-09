# UO.IsObjectExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Überprüft das Vorhandensein eines nicht gelöschten Objekts in der lokalen Welt des Clients.

## Genaue Syntax

```text
UO.IsObjectExists(ObjID:Any) -> Integer
```

## Parameter

- `id` — Obligatorisches serial/ID eines bestimmten Objekts: Integer, hex-Zeichenfolge oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird in 0 aufgelöst; Der Befehl öffnet kein neues target.
- `ObjID` — Obligatorisches serial/ID eines bestimmten Objekts: Integer, hex-Zeichenfolge oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird in 0 aufgelöst; Der Befehl öffnet kein neues target.

## Rückgabewert

Integer 1 – serial wird jetzt zu einem geladenen Gegenstand oder mobile aufgelöst. Integer 0 – Das Objekt ist dem Client unbekannt, gelöscht oder der Alias ​​ist nicht festgelegt. Dies ist keine Serverantwort über die Existenz eines Objekts: Ein Element außerhalb des sichtbaren Bereichs kann auf dem Server vorhanden sein und hier 0 geben.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach WAIT oder einer anderen Aktion können sich das Objekt und seine Flags ändern.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Überprüft das Vorhandensein eines nicht gelöschten Objekts in der lokalen Welt des Clients.

Eingetragene Formulare:
```text
UO.IsObjectExists(ObjID:Any) -> Integer
```

Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.

Getestetes Fragment C#:
```csharp
case "isobjectexists": return new InjectionValue(bridge.Exists(Arg(0)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. Exists

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Das Ergebnis bezieht sich auf den Moment des Lesens. Nach WAIT oder einer anderen Aktion können sich das Objekt und seine Flags ändern.

Getestetes Fragment C#:
```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Exists`.

Integer 1 – serial wird jetzt zu einem geladenen Gegenstand oder mobile aufgelöst. Integer 0 – Das Objekt ist dem Client unbekannt, gelöscht oder der Alias ​​ist nicht festgelegt. Dies ist keine Serverantwort über die Existenz eines Objekts: Ein Element außerhalb des sichtbaren Bereichs kann auf dem Server vorhanden sein und hier 0 geben.


## Beispiele

### Prüfen Sie, ob ein Rucksack verfügbar ist

```vb
# Prüfen Sie, ob ein Rucksack verfügbar ist
#
# Überprüft das Vorhandensein eines nicht gelöschten Objekts in der lokalen Welt des Clients.
#
# Integer 1 – serial wird jetzt zu einem geladenen Gegenstand oder mobile aufgelöst. Integer 0 - Objekt
# Dem Client unbekannt, gelöscht oder Alias nicht installiert. Dies ist keine Serverantwort über die Existenz
# Objekt: Ein Objekt außerhalb des sichtbaren Bereichs kann auf dem Server vorhanden sein und hier 0 angeben.

SUB Main()
    # Das Argument backpack ist ein Alias für den Rucksack Ihres eigenen Charakters serial.
    # 1 bedeutet nicht, dass der Inhalt des Rucksacks bereits vollständig erhalten wurde oder dass er geöffnet wurde.

    VAR present = UO.IsObjectExists('backpack')
    IF present THEN
        UO.Print('Backpack is loaded')
    ELSE
        UO.Print('Backpack is unavailable')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Argument backpack ist ein Alias für den Rucksack Ihres eigenen Charakters serial.
- 1 bedeutet nicht, dass der Inhalt des Rucksacks bereits vollständig erhalten wurde oder dass er geöffnet wurde.

### Überprüfen Sie das gespeicherte serial erneut

```vb
# Überprüfen Sie das gespeicherte serial erneut
#
# Überprüft das Vorhandensein eines nicht gelöschten Objekts in der lokalen Welt des Clients.
#
# Integer 1 – serial wird jetzt zu einem geladenen Gegenstand oder mobile aufgelöst. Integer 0 - Objekt
# Dem Client unbekannt, gelöscht oder Alias nicht installiert. Dies ist keine Serverantwort über die Existenz
# Objekt: Ein Objekt außerhalb des sichtbaren Bereichs kann auf dem Server vorhanden sein und hier 0 angeben.

SUB Main()
    # target speichert den spezifischen serial. Der neue Wert lasttarget wird ihn nicht ersetzen.
    # Nach einer Pause von 500 ms könnte das Objekt nicht mehr sichtbar sein, daher wird die Prüfung erneut durchgeführt.

    VAR target = UO.GetSerial('lasttarget')
    WAIT(500)
    IF UO.IsObjectExists(target) THEN
        UO.Print(UO.GetName(target))
    ELSE
        UO.Print('Saved target is no longer loaded')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- target speichert den spezifischen serial. Der neue Wert lasttarget wird ihn nicht ersetzen.
- Nach einer Pause von 500 ms könnte das Objekt nicht mehr sichtbar sein, daher wird die Prüfung erneut durchgeführt.

### Unterscheiden Sie die ID-Formatierung vom Vorhandensein eines Objekts

```vb
# Unterscheiden Sie die ID-Formatierung vom Vorhandensein eines Objekts
#
# Überprüft das Vorhandensein eines nicht gelöschten Objekts in der lokalen Welt des Clients.
#
# Integer 1 – serial wird jetzt zu einem geladenen Gegenstand oder mobile aufgelöst. Integer 0 - Objekt
# Dem Client unbekannt, gelöscht oder Alias nicht installiert. Dies ist keine Serverantwort über die Existenz
# Objekt: Ein Objekt außerhalb des sichtbaren Bereichs kann auf dem Server vorhanden sein und hier 0 angeben.

SUB Main()
    # GetSerial formatiert die Zahl 1073746484 als 0x40001234, auch wenn kein Objekt vorhanden ist.
    # Erst die nächste Prüfung meldet die Anwesenheit dieses serial in der aktuellen lokalen Welt.

    VAR serial = UO.GetSerial('1073746484')
    UO.Print('Serial: ' + serial)
    VAR present = UO.IsObjectExists(serial)
    UO.Print('Present 1/0: ' + STR(present))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- GetSerial formatiert die Zahl 1073746484 als 0x40001234, auch wenn kein Objekt vorhanden ist.
- Erst die nächste Prüfung meldet die Anwesenheit dieses serial in der aktuellen lokalen Welt.

---

[ru](API-UO-IsObjectExists) · [en](API-UO-IsObjectExists-en) · [uk](API-UO-IsObjectExists-uk) · [de](API-UO-IsObjectExists-de) · [fr](API-UO-IsObjectExists-fr) · [it](API-UO-IsObjectExists-it) · [es](API-UO-IsObjectExists-es) · [zh-tw](API-UO-IsObjectExists-zh-tw) · [ja](API-UO-IsObjectExists-ja) · [ko](API-UO-IsObjectExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
