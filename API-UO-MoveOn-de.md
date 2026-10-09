# UO.MoveOn

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Ermöglicht kompatible PMove-Schlüsselschritte.

## Genaue Syntax

```text
UO.MoveOn() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht true/false und nicht die Anzahl der Schritte.

## Verhalten

- Ändert das MoveEnabled-Flag im runtime-Status. Dies ist keine universelle Zeichensperre: NewMoveXY, MoveXYZ, Step und Maus werden von diesem Flag nicht gesteuert.
- MoveOff stoppt einen bereits laufenden Pathfinder nicht; es erfordert MoverStop.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. MoveOn

Ermöglicht kompatible PMove-Schlüsselschritte.

Eingetragene Formulare:
```text
UO.MoveOn() -> Unit
```

Ändert das MoveEnabled-Flag im runtime-Status. Dies ist keine universelle Zeichensperre: NewMoveXY, MoveXYZ, Step und Maus werden von diesem Flag nicht gesteuert.

Getestetes Fragment C#:
```csharp
public void MoveOn() => bridge.EnableMove(true);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `MoveOn`.

#### 2. EnableMove

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

MoveOff stoppt einen bereits laufenden Pathfinder nicht; es erfordert MoverStop.

Getestetes Fragment C#:
```csharp
public void EnableMove(bool enabled) => State.MoveEnabled = enabled;
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `EnableMove`.

Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht true/false und nicht die Anzahl der Schritte.


## Beispiele

### Ändern Sie die Auflösung wichtiger Schritte

```vb
# Ändern Sie die Auflösung wichtiger Schritte
#
# Ermöglicht kompatible PMove-Schlüsselschritte.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht true/false und keine Zahl
# Schritte.

SUB Main()
    # Es gibt keine Argumente.
    # Das PMove-Flag wird ohne Rückgabewert geändert.

    UO.MoveOn()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Argumente.
- Das PMove-Flag wird ohne Rückgabewert geändert.

### Erlauben Sie ausdrücklich Folgendes: PMove

```vb
# Erlauben Sie ausdrücklich Folgendes: PMove
#
# Ermöglicht kompatible PMove-Schlüsselschritte.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht true/false und keine Zahl
# Schritte.

SUB Main()
    # MoveOn enthält wichtige Schritte vor PMove; MoveOff wird nach dem normalen Abschluss heruntergefahren.
    # Dies sind sequentielle Befehle; Eine deaktivierte Flagge bedeutet nicht für alle Verfahren einen Notstopp.

    UO.MoveOn()
    UO.PMove(UO.GetX() + 1, UO.GetY())
    UO.MoveOff()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- MoveOn enthält wichtige Schritte vor PMove; MoveOff wird nach dem normalen Abschluss heruntergefahren.
- Dies sind sequentielle Befehle; Eine deaktivierte Flagge bedeutet nicht für alle Verfahren einen Notstopp.

### Schalten Sie Schritte aus und entfernen Sie die automatische Route separat

```vb
# Schalten Sie Schritte aus und entfernen Sie die automatische Route separat
#
# Ermöglicht kompatible PMove-Schlüsselschritte.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht true/false und keine Zahl
# Schritte.

SUB Main()
    # Die beiden Teams steuern unterschiedliche Bewegungsmechanismen.
    # Move() liest die automatische Route; Betrachten Sie es nicht als Test von MoveEnabled.

    UO.MoveOff()
    UO.MoverStop()
    UO.Print(STR(UO.Move()))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die beiden Teams steuern unterschiedliche Bewegungsmechanismen.
- Move() liest die automatische Route; Betrachten Sie es nicht als Test von MoveEnabled.

---

[ru](API-UO-MoveOn) · [en](API-UO-MoveOn-en) · [uk](API-UO-MoveOn-uk) · [de](API-UO-MoveOn-de) · [fr](API-UO-MoveOn-fr) · [it](API-UO-MoveOn-it) · [es](API-UO-MoveOn-es) · [zh-tw](API-UO-MoveOn-zh-tw) · [ja](API-UO-MoveOn-ja) · [ko](API-UO-MoveOn-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
