# UO.Targeting

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Prüft, ob im Client ein aktiver Zielauswahlcursor vorhanden ist.

## Genaue Syntax

```text
UO.Targeting() -> Integer
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer 1 – TargetManager.IsTargeting installiert; 0 – Es gibt keinen aktiven Cursor. Das lokale Visier callback wird ebenfalls berücksichtigt. Dies ist nicht serial oder der Warteschlangenstatus WaitTarget.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Liest den Zustand einmal; wartet nicht darauf, dass der Cursor erscheint.
- Um nach einer Spielaktion auf ein Server-Fadenkreuz zu warten, verwenden Sie WaitForTarget. Für das lokale Ergebnis ClientRequest* - WaitForClientTargetResponse.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. IsTargeting

Prüft, ob im Client ein aktiver Zielauswahlcursor vorhanden ist.

Eingetragene Formulare:
```text
UO.Targeting() -> Integer
```

Liest den Zustand einmal; wartet nicht darauf, dass der Cursor erscheint.

Getestetes Fragment C#:
```csharp
public int IsTargeting() => bridge.IsTargeting();
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `IsTargeting`.

#### 2. IsTargeting

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Um nach einer Spielaktion auf ein Server-Fadenkreuz zu warten, verwenden Sie WaitForTarget. Für das lokale Ergebnis ClientRequest* - WaitForClientTargetResponse.

Getestetes Fragment C#:
```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `IsTargeting`.

Integer 1 – TargetManager.IsTargeting installiert; 0 – Es gibt keinen aktiven Cursor. Das lokale Visier callback wird ebenfalls berücksichtigt. Dies ist nicht serial oder der Warteschlangenstatus WaitTarget.


## Beispiele

### Status anzeigen

```vb
# Status anzeigen
#
# Prüft, ob im Client ein aktiver Zielauswahlcursor vorhanden ist.
#
# Integer 1 – TargetManager.IsTargeting installiert; 0 – Es gibt keinen aktiven Cursor. Es wird auch berücksichtigt
# lokaler callback-Anblick. Dies ist nicht serial oder der Warteschlangenstatus WaitTarget.

SUB Main()
    # Es gibt keine Argumente.
    # Ausgänge 1 oder 0.

    UO.Print(STR(UO.Targeting()))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Argumente.
- Ausgänge 1 oder 0.

### Offenen Cursor abbrechen

```vb
# Offenen Cursor abbrechen
#
# Prüft, ob im Client ein aktiver Zielauswahlcursor vorhanden ist.
#
# Integer 1 – TargetManager.IsTargeting installiert; 0 – Es gibt keinen aktiven Cursor. Es wird auch berücksichtigt
# lokaler callback-Anblick. Dies ist nicht serial oder der Warteschlangenstatus WaitTarget.

SUB Main()
    # Die Bedingung wird vom aktiven Cursor überprüft.
    # CancelTarget löscht in diesem Client auch vorbereitete Antworten.

    IF UO.Targeting() THEN
        UO.CancelTarget()
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Bedingung wird vom aktiven Cursor überprüft.
- CancelTarget löscht in diesem Client auch vorbereitete Antworten.

### Nach der Anforderung einer Spielaktion

```vb
# Nach der Anforderung einer Spielaktion
#
# Prüft, ob im Client ein aktiver Zielauswahlcursor vorhanden ist.
#
# Integer 1 – TargetManager.IsTargeting installiert; 0 – Es gibt keinen aktiven Cursor. Es wird auch berücksichtigt
# lokaler callback-Anblick. Dies ist nicht serial oder der Warteschlangenstatus WaitTarget.

SUB Main()
    # UseSkill fordert einen Skill an, WaitForTarget wartet bis 3000 ms.
    # TargetToObject antwortet nur auf den aktiven Server target; Bei einer Zeitüberschreitung funktioniert die Verzweigung nicht
    # läuft.

    UO.UseSkill('Anatomy')
    IF UO.WaitForTarget(3000) THEN
        IF UO.Targeting() THEN
            UO.TargetToObject('self')
        END IF
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- UseSkill fordert einen Skill an, WaitForTarget wartet bis 3000 ms.
- TargetToObject antwortet nur auf den aktiven Server target; Bei einem Timeout wird die Verzweigung nicht ausgeführt.

---

[ru](API-UO-Targeting) · [en](API-UO-Targeting-en) · [uk](API-UO-Targeting-uk) · [de](API-UO-Targeting-de) · [fr](API-UO-Targeting-fr) · [it](API-UO-Targeting-it) · [es](API-UO-Targeting-es) · [zh-tw](API-UO-Targeting-zh-tw) · [ja](API-UO-Targeting-ja) · [ko](API-UO-Targeting-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
