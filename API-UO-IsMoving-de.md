# UO.IsMoving

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Überprüft die Bewegung Ihres Charakters.

## Genaue Syntax

```text
UO.IsMoving() -> Integer
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer Boolean (1/0): 1 – automatisches Pathfinder ist aktiv oder es befinden sich noch Schritte in der Warteschlange des Charakters; 0 – beide fehlen oder das Zeichen ist nicht geladen. Dies ist keine Bestätigung über das Erreichen eines Ziels oder die Anzahl der Schritte.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern.
- Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. IsMoving

Überprüft die Bewegung Ihres Charakters.

Eingetragene Formulare:
```text
UO.IsMoving() -> Integer
```

Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern.

Getestetes Fragment C#:
```csharp
public int IsMoving() => bridge.IsMoving();
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `IsMoving`.

#### 2. IsMoving

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

Getestetes Fragment C#:
```csharp
public int IsMoving() => Invoke(() => _world.Player != null && (_world.Player.Pathfinder.AutoWalking || _world.Player.Steps.Count > 0) ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `IsMoving`.

Integer Boolean (1/0): 1 – automatisches Pathfinder ist aktiv oder es befinden sich noch Schritte in der Warteschlange des Charakters; 0 – beide fehlen oder das Zeichen ist nicht geladen. Dies ist keine Bestätigung über das Erreichen eines Ziels oder die Anzahl der Schritte.


## Beispiele

### Überprüfen Sie Ihren eigenen Zustand

```vb
# Überprüfen Sie Ihren eigenen Zustand
#
# Überprüft die Bewegung Ihres Charakters.
#
# Integer Boolean (1/0): 1 – automatisches Pathfinder ist aktiv oder es befindet sich noch ein Zeichen in der Warteschlange
# Schritte; 0 – beide fehlen oder das Zeichen ist nicht geladen. Dies stellt keine Bestätigung der Zielerreichung dar und ist dies auch nicht
# Anzahl der Schritte.

SUB Main()
    # Leere Klammern lauten self. active – Nummer 1 oder 0; Der Nachrichtentext dient als Beispiel für die Verarbeitung
    # Zweige.
    # 1 – automatisches Pathfinder ist aktiv oder es befinden sich noch Schritte in der Warteschlange des Charakters; 0 - beides
    # fehlen oder der Charakter ist nicht geladen. Dies ist keine Bestätigung der Zielerreichung oder Menge
    # Schritte.

    VAR active = UO.IsMoving()
    IF active THEN
        UO.Print('State is active')
    ELSE
        UO.Print('State is inactive or unavailable')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Leere Klammern lauten self. active – Nummer 1 oder 0; Der Nachrichtentext dient als Beispiel für die Verzweigungsverarbeitung.
- 1 – automatisches Pathfinder ist aktiv oder es befinden sich noch Schritte in der Warteschlange des Charakters; 0 – beide fehlen oder das Zeichen ist nicht geladen. Dies ist keine Bestätigung über das Erreichen eines Ziels oder die Anzahl der Schritte.

### Überprüfen Sie anhand der Charakterverfügbarkeit

```vb
# Überprüfen Sie anhand der Charakterverfügbarkeit
#
# Überprüft die Bewegung Ihres Charakters.
#
# Integer Boolean (1/0): 1 – automatisches Pathfinder ist aktiv oder es befindet sich noch ein Zeichen in der Warteschlange
# Schritte; 0 – beide fehlen oder das Zeichen ist nicht geladen. Dies stellt keine Bestätigung der Zielerreichung dar und ist dies auch nicht
# Anzahl der Schritte.

SUB Main()
    # Der Befehl hat kein Objektargument: Auch nach Exists(self) liest er nur sein eigenes
    # Zustand.
    # Exists(self) prüft die Arbeitsbelastung des Spielers getrennt vom angeforderten Flag. Zwischen Schecks
    # die Welt kann sich verändern.

    IF UO.Exists('self') THEN
        VAR state = UO.IsMoving()
        UO.Print('State 1/0: ' + STR(state))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Befehl hat kein Objektargument: Auch nach Exists(self) liest er nur seinen eigenen Status.
- Exists(self) prüft die Arbeitsbelastung des Spielers getrennt vom angeforderten Flag. Zwischen den Schecks kann sich die Welt verändern.

### Bemerken Sie die Zustandsänderung ohne endloses Warten

```vb
# Bemerken Sie die Zustandsänderung ohne endloses Warten
#
# Überprüft die Bewegung Ihres Charakters.
#
# Integer Boolean (1/0): 1 – automatisches Pathfinder ist aktiv oder es befindet sich noch ein Zeichen in der Warteschlange
# Schritte; 0 – beide fehlen oder das Zeichen ist nicht geladen. Dies stellt keine Bestätigung der Zielerreichung dar und ist dies auch nicht
# Anzahl der Schritte.

SUB Main()
    # Zwei Aufrufe ohne Argumente lauten self; WAIT(500) – eine halbe Sekunde pausieren.
    # Es werden zwei Flag-Snapshots verglichen. Übergänge zwischen den Aufnahmen können übersprungen werden; Dies ist kein Abonnement
    # für alle Serverereignisse.

    VAR before = UO.IsMoving()
    WAIT(500)
    VAR after = UO.IsMoving()
    IF before <> after THEN
        UO.Print('State changed from ' + STR(before) + ' to ' + STR(after))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Zwei Aufrufe ohne Argumente lauten self; WAIT(500) – eine halbe Sekunde pausieren.
- Es werden zwei Flag-Snapshots verglichen. Übergänge zwischen den Aufnahmen können übersprungen werden; Es handelt sich nicht um ein Abonnement für alle Serverereignisse.

---

[ru](API-UO-IsMoving) · [en](API-UO-IsMoving-en) · [uk](API-UO-IsMoving-uk) · [de](API-UO-IsMoving-de) · [fr](API-UO-IsMoving-fr) · [it](API-UO-IsMoving-it) · [es](API-UO-IsMoving-es) · [zh-tw](API-UO-IsMoving-zh-tw) · [ja](API-UO-IsMoving-ja) · [ko](API-UO-IsMoving-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
