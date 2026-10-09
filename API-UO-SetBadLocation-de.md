# UO.SetBadLocation

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fügt X/Y zur Liste verbotener Zellen für die folgenden Routen MoveXY, NewMoveXY, MoveXYZ, PMove hinzu und fordert GetPathArray/GetPathArray3D an.

## Genaue Syntax

```text
UO.SetBadLocation(X:Any, Y:Any) -> Unit
```

## Parameter

- `X` — Welt X ausgeschlossene Zelle.
- `Y` — Welt Y ausgeschlossene Zelle.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht true/false und nicht die Anzahl der Schritte.

## Verhalten

- Der Schlüssel besteht aus X/Y, ohne Karte und Z. Die Koordinaten müssen Ganzzahlen im Bereich 0..65535 sein; Das Verlassen des Bereichs führt zu einem Skriptfehler.
- Verbote gelten für runtime des aufrufenden Skripts. Die neue Route oder Anfrage erhält einen Snapshot davon. Eine bereits laufende Route speichert ihren Snapshot inklusive interner Neuberechnung. Starten Sie nach dem Ändern der Liste eine neue Route.
- Dies ist keine Kartenänderung: Normale manuelle Bewegungen und andere Routen von runtime unterliegen nicht diesem Verbot. Sie können den ursprünglichen Platz verlassen, auch wenn dieser als verboten markiert ist.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Fügt X/Y zur Liste der verbotenen Zellen für die folgenden Routen MoveXY, NewMoveXY, MoveXYZ, PMove hinzu und fordert GetPathArray/GetPathArray3D an.

Eingetragene Formulare:
```text
UO.SetBadLocation(X:Any, Y:Any) -> Unit
```

Der Schlüssel besteht aus X/Y, ohne Karte und Z. Die Koordinaten müssen Ganzzahlen im Bereich 0..65535 sein; Das Verlassen des Bereichs führt zu einem Skriptfehler.

Getestetes Fragment C#:
```csharp
case "setbadlocation":
                {
                    int x = Arg(0), y = Arg(1);
                    if (x < 0 || x > ushort.MaxValue || y < 0 || y > ushort.MaxValue)
                        throw new NativeSubrutineException("UO.SetBadLocation requires world X/Y in 0..65535.");
                    state.BadLocations.Add(x + "," + y);
                    return InjectionValue.Unit;
                }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht true/false und nicht die Anzahl der Schritte.


## Beispiele

### Benachbarte Zelle von der Berechnung ausschließen

```vb
# Benachbarte Zelle von der Berechnung ausschließen
#
# Fügt X/Y zur Liste der verbotenen Zellen für die folgenden Routen hinzu: MoveXY, NewMoveXY, MoveXYZ,
# PMove und fordert GetPathArray/GetPathArray3D an.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht true/false und keine Zahl
# Schritte.

SUB Main()
    # X/Y – Zelle östlich des Charakters.
    # Wenn eine Durchquerung möglich ist, wird ein anderer vollständiger Pfad zurückgegeben; Der Charakter bewegt sich nicht.

    UO.SetBadLocation(UO.GetX() + 1, UO.GetY())
    VAR path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), TRUE, 0)
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- X/Y – Zelle östlich des Charakters.
- Wenn eine Durchquerung möglich ist, wird ein anderer vollständiger Pfad zurückgegeben; Der Charakter bewegt sich nicht.

### Fügen Sie zwei Zellen hinzu

```vb
# Fügen Sie zwei Zellen hinzu
#
# Fügt X/Y zur Liste der verbotenen Zellen für die folgenden Routen hinzu: MoveXY, NewMoveXY, MoveXYZ,
# PMove und fordert GetPathArray/GetPathArray3D an.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht true/false und keine Zahl
# Schritte.

SUB Main()
    # Jeder Aufruf fügt ein Paar X/Y hinzu.
    # Die Wiederholung eines Paares führt nicht zu einem zweiten separaten Verbot; Z ist kein Parameter.

    UO.SetBadLocation(1445, 1690)
    UO.SetBadLocation(1445, 1691)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Jeder Aufruf fügt ein Paar X/Y hinzu.
- Die Wiederholung eines Paares führt nicht zu einem zweiten separaten Verbot; Z ist kein Parameter.

### Klare Anwendungsverbote vor neuer Route

```vb
# Klare Anwendungsverbote vor neuer Route
#
# Fügt X/Y zur Liste der verbotenen Zellen für die folgenden Routen hinzu: MoveXY, NewMoveXY, MoveXYZ,
# PMove und fordert GetPathArray/GetPathArray3D an.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht true/false und keine Zahl
# Schritte.

SUB Main()
    # ClearBadLocationList löscht alle gespeicherten Paare.
    # Natürliche Kartenhindernisse werden weiterhin berücksichtigt.

    UO.ClearBadLocationList()
    VAR path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), TRUE, 0)
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ClearBadLocationList löscht alle gespeicherten Paare.
- Natürliche Kartenhindernisse werden weiterhin berücksichtigt.

---

[ru](API-UO-SetBadLocation) · [en](API-UO-SetBadLocation-en) · [uk](API-UO-SetBadLocation-uk) · [de](API-UO-SetBadLocation-de) · [fr](API-UO-SetBadLocation-fr) · [it](API-UO-SetBadLocation-it) · [es](API-UO-SetBadLocation-es) · [zh-tw](API-UO-SetBadLocation-zh-tw) · [ja](API-UO-SetBadLocation-ja) · [ko](API-UO-SetBadLocation-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
