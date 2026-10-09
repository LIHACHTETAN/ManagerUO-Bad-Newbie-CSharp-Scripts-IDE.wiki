# UO.Move

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest, ob es eine automatische Route oder noch nicht abgeschlossene Zeichenschritte gibt.

## Genaue Syntax

```text
UO.Move() -> Integer
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer 1 – Pathfinder ist aktiv oder Schritte bleiben in der Zeichenanimationswarteschlange; 0 – beide fehlen oder das Zeichen ist nicht geladen. Dies ist nicht die Anzahl der Schritte, das Ergebnis des Erreichens eines früheren Ziels oder ein Zeichen dafür, dass man die Maus hält.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Der Befehl liest nur den Status. Wenn das Ergebnis ungleich Null ist, wird der kompatible Timer TicksAnim aktualisiert. Per Maus/Tasten angeforderte Schritte werden auch gezählt, solange sie in der Warteschlange verbleiben.
- Um die automatische Route zu stoppen, verwenden Sie MoverStop. MoveOff steuert andere Tastaturschritte.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. Move

Liest, ob es eine automatische Route oder noch nicht abgeschlossene Zeichenschritte gibt.

Eingetragene Formulare:
```text
UO.Move() -> Integer
```

Der Befehl liest nur den Status. Wenn das Ergebnis ungleich Null ist, wird der kompatible Timer TicksAnim aktualisiert. Per Maus/Tasten angeforderte Schritte werden auch gezählt, solange sie in der Warteschlange verbleiben.

Getestetes Fragment C#:
```csharp
public int Move()
        {
            int result = bridge.Move();
            if (result != 0)
                ticksAnim = Timer();
            return result;
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Move`.

#### 2. Move

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Um die automatische Route zu stoppen, verwenden Sie MoverStop. MoveOff steuert andere Tastaturschritte.

Getestetes Fragment C#:
```csharp
public int Move() => IsMoving();
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Move`.

Integer 1 – Pathfinder ist aktiv oder Schritte bleiben in der Zeichenanimationswarteschlange; 0 – beide fehlen oder das Zeichen ist nicht geladen. Dies ist nicht die Anzahl der Schritte, das Ergebnis des Erreichens eines früheren Ziels oder ein Zeichen dafür, dass man die Maus hält.


## Beispiele

### Status anzeigen

```vb
# Status anzeigen
#
# Liest, ob es eine automatische Route oder noch nicht abgeschlossene Zeichenschritte gibt.
#
# Integer 1 – Pathfinder ist aktiv oder Schritte bleiben in der Zeichenanimationswarteschlange; 0 - beides
# fehlen oder der Charakter ist nicht geladen. Dies ist nicht die Anzahl der Schritte, nicht das Ergebnis der Erreichung des vorherigen
# Ziele und kein Anzeichen dafür, dass die Maus gehalten wird.

SUB Main()
    # Es gibt keine Argumente.
    # 0 beweist nicht, dass das Ziel erreicht wurde: Die Route hätte gestrichen werden können.

    UO.Print('Movement active or queued: ' + STR(UO.Move()))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Argumente.
- 0 beweist nicht, dass das Ziel erreicht wurde: Die Route hätte gestrichen werden können.

### Begrenzte Wartezeit bis zum Stopp

```vb
# Begrenzte Wartezeit bis zum Stopp
#
# Liest, ob es eine automatische Route oder noch nicht abgeschlossene Zeichenschritte gibt.
#
# Integer 1 – Pathfinder ist aktiv oder Schritte bleiben in der Zeichenanimationswarteschlange; 0 - beides
# fehlen oder der Charakter ist nicht geladen. Dies ist nicht die Anzahl der Schritte, nicht das Ergebnis der Erreichung des vorherigen
# Ziele und kein Anzeichen dafür, dass die Maus gehalten wird.

SUB Main()
    # 100 wartet auf 50 ms und legt den ungefähren Grenzwert von 5 Sekunden fest.
    # Durch die Durchführung dieser Prüfung wird die Bewegung selbst nicht gestartet oder gestoppt.

    VAR attempts = 0
    WHILE UO.Move() AND attempts < 100
        WAIT(50)
        attempts = attempts + 1
    WEND
    UO.Print('Still moving: ' + STR(UO.Move()))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 100 wartet auf 50 ms und legt den ungefähren Grenzwert von 5 Sekunden fest.
- Durch die Durchführung dieser Prüfung wird die Bewegung selbst nicht gestartet oder gestoppt.

### Aktive Route stoppen

```vb
# Aktive Route stoppen
#
# Liest, ob es eine automatische Route oder noch nicht abgeschlossene Zeichenschritte gibt.
#
# Integer 1 – Pathfinder ist aktiv oder Schritte bleiben in der Zeichenanimationswarteschlange; 0 - beides
# fehlen oder der Charakter ist nicht geladen. Dies ist nicht die Anzahl der Schritte, nicht das Ergebnis der Erreichung des vorherigen
# Ziele und kein Anzeichen dafür, dass die Maus gehalten wird.

SUB Main()
    # Move() prüft die Aktivität, MoverStop() entfernt die Route.
    # Bereits gesendete Pakete können weiterhin vom Server bestätigt werden.

    IF UO.Move() THEN
        UO.MoverStop()
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Move() prüft die Aktivität, MoverStop() entfernt die Route.
- Bereits gesendete Pakete können weiterhin vom Server bestätigt werden.

---

[ru](API-UO-Move) · [en](API-UO-Move-en) · [uk](API-UO-Move-uk) · [de](API-UO-Move-de) · [fr](API-UO-Move-fr) · [it](API-UO-Move-it) · [es](API-UO-Move-es) · [zh-tw](API-UO-Move-zh-tw) · [ja](API-UO-Move-ja) · [ko](API-UO-Move-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
