# UO.StopBoat

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert das Boot auf, die Bewegung einzustellen.

## Genaue Syntax

```text
UO.StopBoat() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- StopBoat ruft BoatMovingManager.MoveRequest mit der Richtung Player.Direction (oder North ohne Player) und speed=0 auf. Die Anfrage gibt nicht die Serverposition des Bootes zurück.
- In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Fordert das Boot auf, die Bewegung einzustellen.

StopBoat ruft BoatMovingManager.MoveRequest mit der Richtung Player.Direction (oder North ohne Player) und speed=0 auf. Die Anfrage gibt nicht die Serverposition des Bootes zurück.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. StopBoat

StopBoat ruft BoatMovingManager.MoveRequest mit der Richtung Player.Direction (oder North ohne Player) und speed=0 auf. Die Anfrage gibt nicht die Serverposition des Bootes zurück.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `StopBoat`.

In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Fordert das Boot auf, die Bewegung einzustellen.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Fordert das Boot auf, die Bewegung einzustellen.

    # Fordert das Boot auf, die Bewegung einzustellen.
    UO.StopBoat()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Fordert das Boot auf, die Bewegung einzustellen.

### Explizite Option

```vb
# Explizite Option
#
# Fordert das Boot auf, die Bewegung einzustellen.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # StopBoat ruft BoatMovingManager.MoveRequest mit Richtung Player.Direction (oder North ohne) auf
    # Player) und speed=0. Die Anfrage gibt nicht die Serverposition des Bootes zurück.

    # StopBoat ruft BoatMovingManager.MoveRequest mit der Richtung Player.Direction (oder North ohne Player) und speed=0 auf. Die Anfrage gibt nicht die Serverposition des Bootes zurück.
    If UO.IsOnline() Then
        UO.StopBoat()
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- StopBoat ruft BoatMovingManager.MoveRequest mit der Richtung Player.Direction (oder North ohne Player) und speed=0 auf. Die Anfrage gibt nicht die Serverposition des Bootes zurück.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Fordert das Boot auf, die Bewegung einzustellen.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause ist kein Beweis dafür, dass die Anfrage abgeschlossen wurde
    # Server.

    # In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.
    UO.StopBoat()
    UO.Wait(250)
    UO.Print(UO.GetX())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

---

[ru](API-UO-StopBoat) · [en](API-UO-StopBoat-en) · [uk](API-UO-StopBoat-uk) · [de](API-UO-StopBoat-de) · [fr](API-UO-StopBoat-fr) · [it](API-UO-StopBoat-it) · [es](API-UO-StopBoat-es) · [zh-tw](API-UO-StopBoat-zh-tw) · [ja](API-UO-StopBoat-ja) · [ko](API-UO-StopBoat-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
