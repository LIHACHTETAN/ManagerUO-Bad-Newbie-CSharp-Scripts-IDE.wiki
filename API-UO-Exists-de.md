# UO.Exists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Überprüft das Vorhandensein eines nicht gelöschten Objekts in der lokalen Welt des Clients.

## Genaue Syntax

```text
UO.Exists(id:Integer) -> Integer
UO.Exists(id:String) -> Integer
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

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. Exists

Überprüft das Vorhandensein eines nicht gelöschten Objekts in der lokalen Welt des Clients. Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben. Das Ergebnis bezieht sich auf den Moment des Lesens. Nach WAIT oder einer anderen Aktion können sich das Objekt und seine Flags ändern.

```csharp
public int Exists(string id) => Exists(GetObject(id));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Exists`.

#### 2. Exists

Die `Exists`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `Exists` aufgerufen.

```csharp
public int Exists(int id) => bridge.Exists(id);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Exists`.

#### 3. Exists

Die `Exists`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `Get` aufgerufen.

```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Exists`.

Zusammenfassung der externen Befehle: Integer 1 – serial wird jetzt in geladenes Element oder mobile aufgelöst. Integer 0 – Das Objekt ist dem Client unbekannt, gelöscht oder der Alias ​​ist nicht festgelegt. Dies ist keine Serverantwort über die Existenz eines Objekts: Ein Element außerhalb des sichtbaren Bereichs kann auf dem Server vorhanden sein und hier 0 geben.


## Beispiele

### Prüfen Sie, ob ein Rucksack verfügbar ist

```vb
# Prüfen Sie, ob ein Rucksack verfügbar ist
#
# Überprüft das Vorhandensein eines nicht gelöschten Objekts in der lokalen Welt des Clients.
#
# Integer 1 – serial wird jetzt zu einem geladenen Gegenstand oder mobile aufgelöst. Integer 0 –
# Das Objekt ist dem Client unbekannt, gelöscht oder der Alias ​​ist nicht festgelegt. Dies ist
# keine Serverantwort über die Existenz eines Objekts: Ein Element außerhalb des sichtbaren
# Bereichs kann auf dem Server vorhanden sein und hier 0 geben.
#
# Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE
# THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result =
# 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf
# kann die Aktion wiederholen oder einen geänderten Zustand lesen.

SUB Main()
    # Das Argument backpack ist ein Alias für den Rucksack Ihres eigenen Charakters serial.
    # 1 bedeutet nicht, dass der Inhalt des Rucksacks bereits vollständig erhalten wurde oder dass
    # er geöffnet wurde.

    # Das Argument backpack ist ein Alias für den Rucksack Ihres eigenen Charakters serial.
    VAR present = UO.Exists('backpack')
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
# Integer 1 – serial wird jetzt zu einem geladenen Gegenstand oder mobile aufgelöst. Integer 0 –
# Das Objekt ist dem Client unbekannt, gelöscht oder der Alias ​​ist nicht festgelegt. Dies ist
# keine Serverantwort über die Existenz eines Objekts: Ein Element außerhalb des sichtbaren
# Bereichs kann auf dem Server vorhanden sein und hier 0 geben.
#
# Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE
# THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result =
# 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf
# kann die Aktion wiederholen oder einen geänderten Zustand lesen.

SUB Main()
    # target speichert den spezifischen serial. Der neue Wert lasttarget wird ihn nicht ersetzen.
    # Nach einer Pause von 500 ms könnte das Objekt nicht mehr sichtbar sein, daher wird die Prüfung
    # erneut durchgeführt.

    # target speichert den spezifischen serial. Der neue Wert lasttarget wird ihn nicht ersetzen.
    VAR target = UO.GetSerial('lasttarget')
    WAIT(500)
    IF UO.Exists(target) THEN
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
# Integer 1 – serial wird jetzt zu einem geladenen Gegenstand oder mobile aufgelöst. Integer 0 –
# Das Objekt ist dem Client unbekannt, gelöscht oder der Alias ​​ist nicht festgelegt. Dies ist
# keine Serverantwort über die Existenz eines Objekts: Ein Element außerhalb des sichtbaren
# Bereichs kann auf dem Server vorhanden sein und hier 0 geben.
#
# Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE
# THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result =
# 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf
# kann die Aktion wiederholen oder einen geänderten Zustand lesen.

SUB Main()
    # GetSerial formatiert die Zahl 1073746484 als 0x40001234, auch wenn kein Objekt vorhanden ist.
    # Erst die nächste Prüfung meldet die Anwesenheit dieses serial in der aktuellen lokalen Welt.

    # GetSerial formatiert die Zahl 1073746484 als 0x40001234, auch wenn kein Objekt vorhanden ist.
    VAR serial = UO.GetSerial('1073746484')
    UO.Print('Serial: ' + serial)
    VAR present = UO.Exists(serial)
    UO.Print('Present 1/0: ' + STR(present))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- GetSerial formatiert die Zahl 1073746484 als 0x40001234, auch wenn kein Objekt vorhanden ist.
- Erst die nächste Prüfung meldet die Anwesenheit dieses serial in der aktuellen lokalen Welt.

---

[ru](API-UO-Exists) · [en](API-UO-Exists-en) · [uk](API-UO-Exists-uk) · [de](API-UO-Exists-de) · [fr](API-UO-Exists-fr) · [it](API-UO-Exists-it) · [es](API-UO-Exists-es) · [zh-tw](API-UO-Exists-zh-tw) · [ja](API-UO-Exists-ja) · [ko](API-UO-Exists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
