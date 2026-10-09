# UO.IsParalyzed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest das dem Client bekannte Lähmungsmerkmal eines Mobiles.

## Genaue Syntax

```text
UO.IsParalyzed() -> Integer
UO.IsParalyzed(ObjID:Any) -> Integer
```

## Parameter

- `ObjID` — Optionale Serial/ID des Mobiles: Ganzzahl, Hex-Zeichenkette, self, lasttarget, anderer Standardalias oder AddObject-Name. Kein graphic/type. Ohne Argument wird self gewählt. Ein unbekannter Alias ergibt 0; es erscheint kein Zielcursor.

## Rückgabewert

Integer Boolean: 1 = TRUE, wenn ein geladenes Mobile IsParalyzed hat; 0 = FALSE, wenn das Merkmal fehlt, das Mobile unbekannt oder gelöscht ist oder das Objekt ein Gegenstand ist. Keine Restdauer; 0 garantiert keine freie Bewegung.

## Verhalten

- Paralyzed prüft das Lähmungsmerkmal. Die Is/Get-Varianten, GetParalisa, Frozen und GetLocked lesen dasselbe Merkmal.
- Die Abfrage liest lokale Daten. Sie verursacht oder heilt keine Lähmung, wartet nicht auf deren Ende und fordert keine Aktualisierung vom Server an.
- Für diese Prüfung sind value = TRUE, value = 1 und IF value gleichwertig. TRUE/FALSE stehen ohne Anführungszeichen. Das Ergebnis ist ein Merkmal, keine Menge oder ID.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. RegisterCharacterGetterAliases

Überprüft die dem Client bekannte Lähmungsflagge des Charakters.

Eingetragene Formulare:
```text
UO.IsParalyzed() -> Integer
UO.IsParalyzed(ObjID:Any) -> Integer
```

Verwenden Sie Paralyzed, um das Lähmungsflag zu testen. Die Varianten Is/Get, GetParalisa, Frozen und GetLocked lesen das gleiche Flag.

Getestetes Fragment C#:
```csharp
            AddState(serial => bridge.GetLocked(serial),
                "Paralyzed", "IsParalyzed", "GetParalyzed",
                "IsParalysed", "GetParalysed", "GetParalisa",
                "Frozen", "IsFrozen", "GetFrozen");
            AddState(serial => bridge.Flying(serial), "Flying", "IsFlying", "GetFlying");
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `RegisterCharacterGetterAliases`.

#### 2. ExecuteClientApiCompatibility

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Der Befehl liest nur lokale Daten. Es wendet keine Lähmung an oder entfernt sie, wartet nicht auf deren Ende und sendet keine Aktualisierungsanforderung an den Server.

Getestetes Fragment C#:
```csharp
case "isparalyzed": return new InjectionValue(bridge.GetLocked(Arg(0, bridge.Self)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 3. Dead

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Für das Ergebnis dieser Prüfung gelten die Bedingungen value = TRUE, value = 1 und IF value. TRUE/FALSE werden ohne Anführungszeichen geschrieben. Der Wert behält die Bedeutung des Flags bei, nicht die Menge oder ID.

Verifiziertes Fragment C#:
```csharp
public int Dead() => Invoke(() => _world.Player?.IsDead == true ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Dead`.

#### 4. IsDead

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Für das Ergebnis dieser Prüfung gelten die Bedingungen value = TRUE, value = 1 und IF value. TRUE/FALSE werden ohne Anführungszeichen geschrieben. Der Wert behält die Bedeutung des Flags bei, nicht die Menge oder ID.

Verifiziertes Fragment C#:
```csharp
public int IsDead(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsDead == true ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `IsDead`.

#### 5. GetHP

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Für das Ergebnis dieser Prüfung gelten die Bedingungen value = TRUE, value = 1 und IF value. TRUE/FALSE werden ohne Anführungszeichen geschrieben. Der Wert behält die Bedeutung des Flags bei, nicht die Menge oder ID.

Verifiziertes Fragment C#:
```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetHP`.

#### 6. GetMaxHP

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Für das Ergebnis dieser Prüfung gelten die Bedingungen value = TRUE, value = 1 und IF value. TRUE/FALSE werden ohne Anführungszeichen geschrieben. Der Wert behält die Bedeutung des Flags bei, nicht die Menge oder ID.

Verifiziertes Fragment C#:
```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetMaxHP`.

#### 7. GetX

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Für das Ergebnis dieser Prüfung gelten die Bedingungen value = TRUE, value = 1 und IF value. TRUE/FALSE werden ohne Anführungszeichen geschrieben. Der Wert behält die Bedeutung des Flags bei, nicht die Menge oder ID.

Verifiziertes Fragment C#:
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetX`.

#### 8. GetY

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Für das Ergebnis dieser Prüfung gelten die Bedingungen value = TRUE, value = 1 und IF value. TRUE/FALSE werden ohne Anführungszeichen geschrieben. Der Wert behält die Bedeutung des Flags bei, nicht die Menge oder ID.

Verifiziertes Fragment C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetY`.

#### 9. GetZ

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Für das Ergebnis dieser Prüfung gelten die Bedingungen value = TRUE, value = 1 und IF value. TRUE/FALSE werden ohne Anführungszeichen geschrieben. Der Wert behält die Bedeutung des Flags bei, nicht die Menge oder ID.

Verifiziertes Fragment C#:
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetZ`.

#### 10. GetDir

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Für das Ergebnis dieser Prüfung gelten die Bedingungen value = TRUE, value = 1 und IF value. TRUE/FALSE werden ohne Anführungszeichen geschrieben. Der Wert behält die Bedeutung des Flags bei, nicht die Menge oder ID.

Verifiziertes Fragment C#:
```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetDir`.

#### 11. GetNotoriety

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Für das Ergebnis dieser Prüfung gelten die Bedingungen value = TRUE, value = 1 und IF value. TRUE/FALSE werden ohne Anführungszeichen geschrieben. Der Wert behält die Bedeutung des Flags bei, nicht die Menge oder ID.

Verifiziertes Fragment C#:
```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetNotoriety`.

#### 12. Exists

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Für das Ergebnis dieser Prüfung gelten die Bedingungen value = TRUE, value = 1 und IF value. TRUE/FALSE werden ohne Anführungszeichen geschrieben. Der Wert behält die Bedeutung des Flags bei, nicht die Menge oder ID.

Verifiziertes Fragment C#:
```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Exists`.

#### 13. Hidden

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Für das Ergebnis dieser Prüfung gelten die Bedingungen value = TRUE, value = 1 und IF value. TRUE/FALSE werden ohne Anführungszeichen geschrieben. Der Wert behält die Bedeutung des Flags bei, nicht die Menge oder ID.

Verifiziertes Fragment C#:
```csharp
public int Hidden(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Hidden`.

#### 14. Poisoned

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Für das Ergebnis dieser Prüfung gelten die Bedingungen value = TRUE, value = 1 und IF value. TRUE/FALSE werden ohne Anführungszeichen geschrieben. Der Wert behält die Bedeutung des Flags bei, nicht die Menge oder ID.

Verifiziertes Fragment C#:
```csharp
public int Poisoned(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsPoisoned == true ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Poisoned`.

#### 15. GetLocked

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Für das Ergebnis dieser Prüfung gelten die Bedingungen value = TRUE, value = 1 und IF value. TRUE/FALSE werden ohne Anführungszeichen geschrieben. Der Wert behält die Bedeutung des Flags bei, nicht die Menge oder ID.

Verifiziertes Fragment C#:
```csharp
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetLocked`.

#### 16. Flying

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Für das Ergebnis dieser Prüfung gelten die Bedingungen value = TRUE, value = 1 und IF value. TRUE/FALSE werden ohne Anführungszeichen geschrieben. Der Wert behält die Bedeutung des Flags bei, nicht die Menge oder ID.

Verifiziertes Fragment C#:
```csharp
public int Flying(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFlying == true ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Flying`.

#### 17. IsMoving

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Für das Ergebnis dieser Prüfung gelten die Bedingungen value = TRUE, value = 1 und IF value. TRUE/FALSE werden ohne Anführungszeichen geschrieben. Der Wert behält die Bedeutung des Flags bei, nicht die Menge oder ID.

Verifiziertes Fragment C#:
```csharp
public int IsMoving() => Invoke(() => _world.Player != null && (_world.Player.Pathfinder.AutoWalking || _world.Player.Steps.Count > 0) ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `IsMoving`.

#### 18. IsOnline

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Für das Ergebnis dieser Prüfung gelten die Bedingungen value = TRUE, value = 1 und IF value. TRUE/FALSE werden ohne Anführungszeichen geschrieben. Der Wert behält die Bedeutung des Flags bei, nicht die Menge oder ID.

Verifiziertes Fragment C#:
```csharp
public int IsOnline() => Invoke(() =>
            _world.InGame && NetClient.Socket.IsConnected ? 1 : 0
        );
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `IsOnline`.

#### 19. GetName

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Für das Ergebnis dieser Prüfung gelten die Bedingungen value = TRUE, value = 1 und IF value. TRUE/FALSE werden ohne Anführungszeichen geschrieben. Der Wert behält die Bedeutung des Flags bei, nicht die Menge oder ID.

Verifiziertes Fragment C#:
```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetName`.

Integer Boolean: 1 = TRUE – geladenes mobile hat das IsParalyzed-Flag; 0 = FALSE – kein Flag, mobile ist unbekannt, gelöscht oder das Objekt ist ein Element. Dies ist keine Zeit der Lähmung und garantiert nicht die Bewegungsfähigkeit aufgrund von 0.


## Beispiele

### Self mit TRUE prüfen

```vb
# Self mit TRUE prüfen
#
# Liest das dem Client bekannte Lähmungsmerkmal eines Mobiles.
#
# Integer Boolean: 1 = TRUE, wenn ein geladenes Mobile IsParalyzed hat; 0 = FALSE, wenn das
# Merkmal fehlt, das Mobile unbekannt oder gelöscht ist oder das Objekt ein Gegenstand ist.
# Keine Restdauer; 0 garantiert keine freie Bewegung.

SUB Main()
    # Leere Klammern wählen self. state speichert eine Momentaufnahme; TRUE ist die numerische
    # Konstante 1.
    # FALSE schließt eine Wand, fehlende Ausdauer oder andere Bewegungshindernisse nicht aus.

    VAR state = UO.IsParalyzed()
    IF state = TRUE THEN
        UO.Print('Paralysis flag is set')
    ELSE
        UO.Print('Paralysis flag is absent or unavailable')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Leere Klammern wählen self. state speichert eine Momentaufnahme; TRUE ist die numerische Konstante 1.
- FALSE schließt eine Wand, fehlende Ausdauer oder andere Bewegungshindernisse nicht aus.

### Das ausgewählte Mobile prüfen

```vb
# Das ausgewählte Mobile prüfen
#
# Liest das dem Client bekannte Lähmungsmerkmal eines Mobiles.
#
# Integer Boolean: 1 = TRUE, wenn ein geladenes Mobile IsParalyzed hat; 0 = FALSE, wenn das
# Merkmal fehlt, das Mobile unbekannt oder gelöscht ist oder das Objekt ein Gegenstand ist.
# Keine Restdauer; 0 garantiert keine freie Bewegung.

SUB Main()
    # target speichert die Serial des letzten Ziels als Hex-Zeichenkette. IsNpc prüft ein geladenes
    # Mobile, einschließlich Spielern.
    # Das Argument wählt genau dieses gespeicherte target. Es öffnet keinen Cursor und ändert
    # lasttarget nicht.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsParalyzed(target)
        UO.Print('Selected mobile paralysis 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- target speichert die Serial des letzten Ziels als Hex-Zeichenkette. IsNpc prüft ein geladenes Mobile, einschließlich Spielern.
- Das Argument wählt genau dieses gespeicherte target. Es öffnet keinen Cursor und ändert lasttarget nicht.

### Mit einer Grenze auf das Ende warten

```vb
# Mit einer Grenze auf das Ende warten
#
# Liest das dem Client bekannte Lähmungsmerkmal eines Mobiles.
#
# Integer Boolean: 1 = TRUE, wenn ein geladenes Mobile IsParalyzed hat; 0 = FALSE, wenn das
# Merkmal fehlt, das Mobile unbekannt oder gelöscht ist oder das Objekt ein Gegenstand ist.
# Keine Restdauer; 0 garantiert keine freie Bewegung.

SUB Main()
    # Höchstens zehn Wartezeiten von 100 ms. Jeder Aufruf ohne Argument liest self erneut.
    # Nach der Schleife wird self separat auf Verfügbarkeit geprüft. Beobachtung für etwa eine
    # Sekunde plus Ausführungszeit; keine garantierte Heilung.

    VAR attempts = 0
    WHILE UO.IsParalyzed() = TRUE AND attempts < 10
        WAIT(100)
        attempts = attempts + 1
    WEND
    IF UO.IsNpc('self') THEN
        IF UO.IsParalyzed() = FALSE THEN
            UO.Print('Paralysis flag is clear')
        ELSE
            UO.Print('Still paralyzed')
        END IF
    ELSE
        UO.Print('Self is unavailable')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Höchstens zehn Wartezeiten von 100 ms. Jeder Aufruf ohne Argument liest self erneut.
- Nach der Schleife wird self separat auf Verfügbarkeit geprüft. Beobachtung für etwa eine Sekunde plus Ausführungszeit; keine garantierte Heilung.

---

[ru](API-UO-IsParalyzed) · [en](API-UO-IsParalyzed-en) · [uk](API-UO-IsParalyzed-uk) · [de](API-UO-IsParalyzed-de) · [fr](API-UO-IsParalyzed-fr) · [it](API-UO-IsParalyzed-it) · [es](API-UO-IsParalyzed-es) · [zh-tw](API-UO-IsParalyzed-zh-tw) · [ja](API-UO-IsParalyzed-ja) · [ko](API-UO-IsParalyzed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
