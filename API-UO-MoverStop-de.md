# UO.MoverStop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Stoppt die automatische Route Pathfinder.

## Genaue Syntax

```text
UO.MoverStop() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht true/false und nicht die Anzahl der Schritte.

## Verhalten

- Entfernt lokale automatische Bewegungen. Bereits gesendete Schritte und Serverbestätigungen werden nicht zurückgerufen.
- Dies ist nicht TerminateAll: Die Ausführung der verbleibenden Zeilen des Skripts und anderer Prozeduren wird fortgesetzt.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Stoppt die automatische Route Pathfinder.

Eingetragene Formulare:
```text
UO.MoverStop() -> Unit
```

Entfernt lokale automatische Bewegung. Bereits gesendete Schritte und Serverbestätigungen werden nicht zurückgerufen.

Getestetes Fragment C#:
```csharp
case "moverstop": bridge.StopMoving(); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. StopMoving

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Dies ist nicht TerminateAll: Die Ausführung der verbleibenden Zeilen des Skripts und anderer Prozeduren wird fortgesetzt.

Getestetes Fragment C#:
```csharp
public void StopMoving() => Invoke(() =>
        {
            _manager.StopFollowing();
            _world.Player?.Pathfinder.StopAutoWalk();
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `StopMoving`.

Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht true/false und nicht die Anzahl der Schritte.


## Beispiele

### Route entfernen

```vb
# Route entfernen
#
# Stoppt die automatische Route Pathfinder.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht true/false und keine Zahl
# Schritte.

SUB Main()
    # Es gibt keine Argumente.
    # Der Befehl gibt keinen Erfolgscode zurück.

    UO.MoverStop()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Argumente.
- Der Befehl gibt keinen Erfolgscode zurück.

### Stoppen Sie nur, wenn die Route aktiv ist

```vb
# Stoppen Sie nur, wenn die Route aktiv ist
#
# Stoppt die automatische Route Pathfinder.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht true/false und keine Zahl
# Schritte.

SUB Main()
    # Move() liest automatische Bewegung.
    # Print – lokale Skriptnachricht; Es handelt sich nicht um eine Serverbestätigung.

    IF UO.Move() THEN
        UO.MoverStop()
        UO.Print('Route stopped')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Move() liest automatische Bewegung.
- Print – lokale Skriptnachricht; Es handelt sich nicht um eine Serverbestätigung.

### Stoppen Sie die Bewegung und überprüfen Sie die Position

```vb
# Stoppen Sie die Bewegung und überprüfen Sie die Position
#
# Stoppt die automatische Route Pathfinder.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht true/false und keine Zahl
# Schritte.

SUB Main()
    # WAIT=100 ms ermöglichen dem Client, die nächsten Ereignisse zu verarbeiten.
    # Nach dem Anhalten werden die Koordinaten separat gelesen; Verzögerung garantiert nicht den Empfang aller Netzwerkdaten
    # Bestätigungen.

    UO.MoverStop()
    WAIT(100)
    UO.Print(STR(UO.GetX()) + ',' + STR(UO.GetY()))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- WAIT=100 ms ermöglichen dem Client, die nächsten Ereignisse zu verarbeiten.
- Nach dem Anhalten werden die Koordinaten separat gelesen; Die Verzögerung garantiert nicht den Empfang aller Netzwerkbestätigungen.

---

[ru](API-UO-MoverStop) · [en](API-UO-MoverStop-en) · [uk](API-UO-MoverStop-uk) · [de](API-UO-MoverStop-de) · [fr](API-UO-MoverStop-fr) · [it](API-UO-MoverStop-it) · [es](API-UO-MoverStop-es) · [zh-tw](API-UO-MoverStop-zh-tw) · [ja](API-UO-MoverStop-ja) · [ko](API-UO-MoverStop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
