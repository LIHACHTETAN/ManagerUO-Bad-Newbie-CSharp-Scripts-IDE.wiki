# UO.X

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest die Koordinate X aus dem Client-Modell.

## Genaue Syntax

```text
UO.X() -> Integer
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer ist die X-Koordinate des geladenen Objekts. Für einen Charakter/Weltgegenstand ist dies die Weltzelle; Für einen Artikel in der Tasche ist dies die Koordinate im Behälter. Ein unbekanntes Objekt ergibt 0, aber X=0 ist auch akzeptabel.

## Verhalten

- Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern.
- Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. RegisterCharacterGetterAliases

Liest die X-Koordinate aus dem Clientmodell.

Eingetragene Formulare:
```text
UO.X() -> Integer
```

Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern.

Getestetes Fragment C#:
```csharp
            AddInteger(() => bridge.WorldNumber, "WorldNum", "GetWorldNum");
            AddInteger(() => bridge.GetX(bridge.Self), "X", "GetX");
            AddInteger(() => bridge.GetY(bridge.Self), "Y", "GetY");
            AddInteger(() => bridge.GetZ(bridge.Self), "Z", "GetZ");
            AddInteger(() => bridge.GetDir(bridge.Self), "Dir", "Direction", "GetDir", "GetDirection");
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `RegisterCharacterGetterAliases`.

#### 2. Dead

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

Getestetes Fragment C#:
```csharp
public int Dead() => Invoke(() => _world.Player?.IsDead == true ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Dead`.

#### 3. IsDead

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

Getestetes Fragment C#:
```csharp
public int IsDead(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsDead == true ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `IsDead`.

#### 4. GetHP

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

Getestetes Fragment C#:
```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetHP`.

#### 5. GetMaxHP

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

Getestetes Fragment C#:
```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetMaxHP`.

#### 6. GetX

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

Getestetes Fragment C#:
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetX`.

#### 7. GetY

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

Getestetes Fragment C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetY`.

#### 8. GetZ

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

Getestetes Fragment C#:
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetZ`.

#### 9. GetDir

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

Getestetes Fragment C#:
```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetDir`.

#### 10. GetNotoriety

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

Getestetes Fragment C#:
```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetNotoriety`.

#### 11. Exists

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

Getestetes Fragment C#:
```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Exists`.

#### 12. Hidden

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

Getestetes Fragment C#:
```csharp
public int Hidden(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Hidden`.

#### 13. Poisoned

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

Getestetes Fragment C#:
```csharp
public int Poisoned(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsPoisoned == true ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Poisoned`.

#### 14. GetLocked

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

Getestetes Fragment C#:
```csharp
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetLocked`.

#### 15. Flying

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

Getestetes Fragment C#:
```csharp
public int Flying(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFlying == true ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Flying`.

#### 16. IsMoving

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

Getestetes Fragment C#:
```csharp
public int IsMoving() => Invoke(() => _world.Player != null && (_world.Player.Pathfinder.AutoWalking || _world.Player.Steps.Count > 0) ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `IsMoving`.

#### 17. IsOnline

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

Getestetes Fragment C#:
```csharp
public int IsOnline() => Invoke(() =>
            _world.InGame && NetClient.Socket.IsConnected ? 1 : 0
        );
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `IsOnline`.

#### 18. GetName

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

Getestetes Fragment C#:
```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetName`.

Integer ist die X-Koordinate des geladenen Objekts. Für einen Charakter/Weltgegenstand ist dies die Weltzelle; Für einen Artikel in der Tasche ist dies die Koordinate im Behälter. Ein unbekanntes Objekt ergibt 0, aber X=0 ist auch akzeptabel.


## Beispiele

### Zeigt den aktuellen Wert Ihres Charakters an

```vb
# Zeigt den aktuellen Wert Ihres Charakters an
#
# Liest die Koordinate X aus dem Client-Modell.
#
# Integer ist die X-Koordinate des geladenen Objekts. Für einen Charakter/ein Objekt in der Welt ist dies eine Weltzelle, z
# Artikel in der Tasche – Koordinate im Behälter. Ein unbekanntes Objekt ergibt 0, aber auch X=0
# sagen wir mal.

SUB Main()
    # Der Aufruf ohne Argumente bezieht sich auf self. Die Koordinate x wird in value gespeichert.
    # STR wandelt die Zahl für die Ausgabe um und ändert die Bedeutung des Ergebnisses nicht.

    VAR value = UO.X()
    UO.Print('X: ' + STR(value))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Aufruf ohne Argumente bezieht sich auf self. Die Koordinate x wird in value gespeichert.
- STR wandelt die Zahl für die Ausgabe um und ändert die Bedeutung des Ergebnisses nicht.

### Nutzen Sie den Wert bei der Anwendungsvalidierung

```vb
# Nutzen Sie den Wert bei der Anwendungsvalidierung
#
# Liest die Koordinate X aus dem Client-Modell.
#
# Integer ist die X-Koordinate des geladenen Objekts. Für einen Charakter/ein Objekt in der Welt ist dies eine Weltzelle, z
# Artikel in der Tasche – Koordinate im Behälter. Ein unbekanntes Objekt ergibt 0, aber auch X=0
# sagen wir mal.

SUB Main()
    # Der Wert wird einmal ohne Argumente gelesen. Die x-Koordinate wird in der angezeigten Berechnung verwendet oder
    # Zustand.
    # Numerische Schwellenwerte sind Beispiele für Skriptbedingungen und keine neuen Client-Grenzwerte. Das Feld speichert Server
    # Einheiten und Einschränkungen wie oben beschrieben.

    VAR value = UO.X()
    UO.Print('Two tiles east would be X=' + STR(value + 2))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Wert wird einmal ohne Argumente gelesen. Die x-Koordinate wird in der angezeigten Berechnung oder Bedingung verwendet.
- Numerische Schwellenwerte sind Beispiele für Skriptbedingungen und keine neuen Client-Grenzwerte. Das Feld speichert die oben beschriebenen Servereinheiten und Einschränkungen.

### Sehen Sie die Veränderung in einer Sekunde

```vb
# Sehen Sie die Veränderung in einer Sekunde
#
# Liest die Koordinate X aus dem Client-Modell.
#
# Integer ist die X-Koordinate des geladenen Objekts. Für einen Charakter/ein Objekt in der Welt ist dies eine Weltzelle, z
# Artikel in der Tasche – Koordinate im Behälter. Ein unbekanntes Objekt ergibt 0, aber auch X=0
# sagen wir mal.

SUB Main()
    # Beide Aufrufe ohne Argument lesen ihren aktuellen Wert. WAIT(1000) gibt eine Pause in Millisekunden an
    # zwischen Bildern.
    # Die verglichene Änderung ist die Koordinate X. Ein Beispiel ändert nichts auf der Welt und wartet nicht endlos.
    # Ereignisse innerhalb dieser Sekunde können übersehen werden.

    VAR before = UO.X()
    WAIT(1000)
    VAR after = UO.X()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Beide Aufrufe ohne Argument lesen ihren aktuellen Wert. WAIT(1000) gibt eine Pause in Millisekunden zwischen Snapshots an.
- Die verglichene Änderung ist die Koordinate X. Ein Beispiel ändert nichts auf der Welt und wartet nicht endlos. Ereignisse innerhalb dieser Sekunde können übersehen werden.

---

[ru](API-UO-X) · [en](API-UO-X-en) · [uk](API-UO-X-uk) · [de](API-UO-X-de) · [fr](API-UO-X-fr) · [it](API-UO-X-it) · [es](API-UO-X-es) · [zh-tw](API-UO-X-zh-tw) · [ja](API-UO-X-ja) · [ko](API-UO-X-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
