# UO.WaitForTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Wartet darauf, dass der aktive Zielcursor innerhalb des Timeouts erscheint.

## Genaue Syntax

```text
UO.WaitForTarget(MaxWaitTimeMS:Any) -> Any
```

## Parameter

- `MaxWaitTimeMS` — Maximale Wartezeit in Millisekunden. Null- und negative Werte ergeben eine sofortige Prüfung; Es ist kein endloses Warten.

## Rückgabewert

Integer 1 – der Cursor war während der Überprüfung aktiv; 0 – Timeout ohne Cursor. Auch das lokale Visier callback besteht diesen Test. Dies ist keine Bestätigung der Verwendung des vorbereiteten WaitTarget: Die automatische Antwort kann den Cursor bereits vor der Überprüfung aufbrauchen.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Die Prüfung erfolgt mit Pausen von bis zu 25 ms im Script-Thread und kann durch Stoppen unterbrochen werden.
- Die Methode selbst erstellt kein Fadenkreuz und wählt kein Ziel aus.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Wartet darauf, dass der aktive Zielcursor innerhalb des Timeouts erscheint.

Eingetragene Formulare:
```text
UO.WaitForTarget(MaxWaitTimeMS:Any) -> Any
```

Die Prüfung erfolgt mit Pausen von bis zu 25 ms im Script-Thread und kann durch Stoppen unterbrochen werden.

Getestetes Fragment C#:
```csharp
case "waitfortarget": return new InjectionValue(bridge.WaitUntilTargeting(Arg(0)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. WaitUntilTargeting

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Die Methode selbst erstellt kein Fadenkreuz und wählt kein Ziel aus.

Getestetes Fragment C#:
```csharp
public int WaitUntilTargeting(int maxWaitMs)
        {
            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, maxWaitMs));
            do
            {
                if (IsTargeting() != 0) return 1;
                if (DateTime.UtcNow >= deadline) return 0;
                Wait(Math.Min(25, Math.Max(1, maxWaitMs)));
            } while (true);
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `WaitUntilTargeting`.

Integer 1 – der Cursor war während der Überprüfung aktiv; 0 – Timeout ohne Cursor. Auch das lokale Visier callback besteht diesen Test. Dies ist keine Bestätigung der Verwendung des vorbereiteten WaitTarget: Die automatische Antwort kann den Cursor bereits vor der Überprüfung aufbrauchen.


## Beispiele

### Erwarten Sie Geschicklichkeit

```vb
# Erwarten Sie Geschicklichkeit
#
# Wartet darauf, dass der aktive Zielcursor innerhalb des Timeouts erscheint.
#
# Integer 1 – der Cursor war während des Tests aktiv; 0 – Timeout ohne Cursor. Lokal
# Auch das Visier callback besteht diesen Test. Dies ist kein Nutzungsnachweis
# Vorbereitet durch WaitTarget: Die automatische Antwort kann den Cursor bereits vor der Prüfung aufbrauchen.

SUB Main()
    # MaxWaitTimeMS=3000, dann wird self ausgewählt.
    # WaitTargetSelf ist nicht voreingestellt: Dieses Beispiel antwortet explizit.

    UO.UseSkill('Anatomy')
    IF UO.WaitForTarget(3000) THEN
        UO.TargetToObject('self')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- MaxWaitTimeMS=3000, dann wird self ausgewählt.
- WaitTargetSelf ist nicht voreingestellt: Dieses Beispiel antwortet explizit.

### Ein Scheck

```vb
# Ein Scheck
#
# Wartet darauf, dass der aktive Zielcursor innerhalb des Timeouts erscheint.
#
# Integer 1 – der Cursor war während des Tests aktiv; 0 – Timeout ohne Cursor. Lokal
# Auch das Visier callback besteht diesen Test. Dies ist kein Nutzungsnachweis
# Vorbereitet durch WaitTarget: Die automatische Antwort kann den Cursor bereits vor der Prüfung aufbrauchen.

SUB Main()
    # MaxWaitTimeMS=0.
    # ready - 1 oder 0; Es gibt keine lange Pause.

    VAR ready = UO.WaitForTarget(0)
    UO.Print(STR(ready))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- MaxWaitTimeMS=0.
- ready - 1 oder 0; Es gibt keine lange Pause.

### Timeout behandeln

```vb
# Timeout behandeln
#
# Wartet darauf, dass der aktive Zielcursor innerhalb des Timeouts erscheint.
#
# Integer 1 – der Cursor war während des Tests aktiv; 0 – Timeout ohne Cursor. Lokal
# Auch das Visier callback besteht diesen Test. Dies ist kein Nutzungsnachweis
# Vorbereitet durch WaitTarget: Die automatische Antwort kann den Cursor bereits vor der Prüfung aufbrauchen.

SUB Main()
    # 500 - eine halbe Sekunde.
    # Das Fehlen einer Sicht kann auf ein Scheitern der Aktion oder deren automatische Verarbeitung hinweisen: Überprüfen
    # Gaming-Magazin.

    IF UO.WaitForTarget(500) = 0 THEN
        UO.CancelWaitTarget()
        UO.Print('Cursor did not arrive')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 500 - eine halbe Sekunde.
- Das Fehlen einer Sicht kann bedeuten, dass die Aktion fehlgeschlagen ist oder automatisch ausgeführt wird: Überprüfen Sie das Spielprotokoll.

---

[ru](API-UO-WaitForTarget) · [en](API-UO-WaitForTarget-en) · [uk](API-UO-WaitForTarget-uk) · [de](API-UO-WaitForTarget-de) · [fr](API-UO-WaitForTarget-fr) · [it](API-UO-WaitForTarget-it) · [es](API-UO-WaitForTarget-es) · [zh-tw](API-UO-WaitForTarget-zh-tw) · [ja](API-UO-WaitForTarget-ja) · [ko](API-UO-WaitForTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
