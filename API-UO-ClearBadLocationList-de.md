# UO.ClearBadLocationList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Löscht alle von SetBadLocation gespeicherten Paare.

## Genaue Syntax

```text
UO.ClearBadLocationList() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht true/false und nicht die Anzahl der Schritte.

## Verhalten

- Ändert nicht die Karte, Charaktere oder Hindernisse auf dem Server. Nur die Anwendungsliste runtime wird gelöscht.
- Das bereits empfangene Pfadarray und der Snapshot der Verbote der Laufroute werden nicht verändert. Für ein neues Ergebnis wiederholen Sie die Pfadanforderung oder starten die Bewegung erneut. Die Liste SetBadObject wird separat gelöscht.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Löscht alle von SetBadLocation gespeicherten Paare. Der Status von `BadLocations` wird gelesen oder geändert. Ändert nicht die Karte, Charaktere oder Hindernisse auf dem Server. Nur die Anwendungsliste runtime wird gelöscht. Das bereits empfangene Pfadarray und der Snapshot der Verbote der Laufroute werden nicht verändert. Für ein neues Ergebnis wiederholen Sie die Pfadanforderung oder starten die Bewegung erneut. Die SetBadObject-Liste wird separat gelöscht.

```csharp
case "clearbadlocationlist": state.BadLocations.Clear(); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht true/false und nicht die Anzahl der Schritte.


## Beispiele

### Übersichtliche Liste

```vb
# Übersichtliche Liste
#
# Löscht alle von SetBadLocation gespeicherten Paare.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht
# true/false und nicht die Anzahl der Schritte.

SUB Main()
    # Es gibt keine Parameter.
    # Es gibt keinen Rückgabewert.

    # Es gibt keine Parameter.
    UO.ClearBadLocationList()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Parameter.
- Es gibt keinen Rückgabewert.

### Starten Sie eine neue Reihe von Verboten

```vb
# Starten Sie eine neue Reihe von Verboten
#
# Löscht alle von SetBadLocation gespeicherten Paare.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht
# true/false und nicht die Anzahl der Schritte.

SUB Main()
    # Zuerst werden die vorherigen Paare gelöscht, dann wird ein neues hinzugefügt.
    # Dabei handelt es sich weder um ein physisches Hindernis noch um eine Änderung der Kundenkarte.

    # Zuerst werden die vorherigen Paare gelöscht, dann wird ein neues hinzugefügt.
    UO.ClearBadLocationList()
    UO.SetBadLocation(1445, 1690)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Zuerst werden die vorherigen Paare gelöscht, dann wird ein neues hinzugefügt.
- Dabei handelt es sich weder um ein physisches Hindernis noch um eine Änderung der Kundenkarte.

### Berechnung nach der Reinigung wiederholen

```vb
# Berechnung nach der Reinigung wiederholen
#
# Löscht alle von SetBadLocation gespeicherten Paare.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht
# true/false und nicht die Anzahl der Schritte.

SUB Main()
    # Das Ziel liegt vier Zellen östlich, Optimized=TRUE, Accuracy=0.
    # Ein leeres Array nach dem Löschen kann auf ein allgemeines Hindernis oder eine
    # Suchbeschränkung zurückzuführen sein.

    # Das Ziel liegt vier Zellen östlich, Optimized=TRUE, Accuracy=0.
    UO.ClearBadLocationList()
    VAR path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), TRUE, 0)
    IF GetArrayLength(path) == 0 THEN
        UO.Print("No complete path under current constraints")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Ziel liegt vier Zellen östlich, Optimized=TRUE, Accuracy=0.
- Ein leeres Array nach dem Löschen kann auf ein allgemeines Hindernis oder eine Suchbeschränkung zurückzuführen sein.

---

[ru](API-UO-ClearBadLocationList) · [en](API-UO-ClearBadLocationList-en) · [uk](API-UO-ClearBadLocationList-uk) · [de](API-UO-ClearBadLocationList-de) · [fr](API-UO-ClearBadLocationList-fr) · [it](API-UO-ClearBadLocationList-it) · [es](API-UO-ClearBadLocationList-es) · [zh-tw](API-UO-ClearBadLocationList-zh-tw) · [ja](API-UO-ClearBadLocationList-ja) · [ko](API-UO-ClearBadLocationList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
