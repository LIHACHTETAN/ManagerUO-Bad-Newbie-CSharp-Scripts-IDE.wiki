# UO.SetRunMountTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Modus: Laufen mit Reittier. Setzt das Schrittintervall zum Verlangsamen oder Wiederherstellen der Standardgeschwindigkeit. Bewegung über das Standardtempo hinaus ist damit nicht möglich.

## Genaue Syntax

```text
UO.SetRunMountTimer(Value:Any) -> Unit
```

## Parameter

- `Value` — Erforderliche ganze Millisekunden, 100..2000. Kleinere Werte, einschließlich null und negativer Werte, werden auf 100 angehoben; größere auf 2000 begrenzt.

## Rückgabewert

Unit: kein Rückgabewert. Als eigene Anweisung aufrufen. UO.GetRunMountTimer() liest den angewendeten Wert. Die Einstellung bestätigt keinen Bewegungsschritt.

## Verhalten

- Nur dieser Modus wird geändert; die drei anderen haben eigene Timer. Der Aufruf bewegt die Figur nicht, lässt sie nicht aufsteigen und wählt weder Gehen noch Laufen.
- Die Einstellung gilt gemeinsam für manuelle Bewegung, Kartenrouten und Skripte dieses Clients. Vorübergehende Änderungen sichern und zurücksetzen; nicht gleichzeitig aus mehreren Prozeduren ändern.
- Serverseitiger Geschwindigkeitsmodus und Flug beeinflussen ebenfalls den Bewegungsmodus. Hindernisse, Drehungen, Serverbestätigungen und Verbindungsverzögerungen können zusätzliche Zeit brauchen. Ausgefallene Frames führen nicht zu beschleunigten Nachholpaketen.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Modus: Laufen mit Reittier. Setzt das Schrittintervall zum Verlangsamen oder Wiederherstellen der Standardgeschwindigkeit. Bewegung über das Standardtempo hinaus ist damit nicht möglich.

#### 1. ExecuteClientApiCompatibility

Value → ClampMoveTimer

Wandelt Value in Integer um und begrenzt es. SetMovementTimers übergibt vier Intervalle an den Spielthread. ConfigureYokoMovementTimers prüft die Grenzen erneut.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. SetMovementTimers

RunMount, RunUnmount, WalkMount, WalkUnmount

Wandelt Value in Integer um und begrenzt es. SetMovementTimers übergibt vier Intervalle an den Spielthread. ConfigureYokoMovementTimers prüft die Grenzen erneut.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SetMovementTimers`.

#### 3. ConfigureYokoMovementTimers

100 / 200 / 200 / 400 .. 2000 ms

Wandelt Value in Integer um und begrenzt es. SetMovementTimers übergibt vier Intervalle an den Spielthread. ConfigureYokoMovementTimers prüft die Grenzen erneut.

Projektquelle: `src/ClassicUO.Client/Game/Data/MovementSpeed.cs`; Funktion `ConfigureYokoMovementTimers`.

#### 4. Walk

LastStepRequestTime

PlayerMobile.Walk prüft Intervall, Warteschlangenlimit und den frühesten nächsten Anfragezeitpunkt. Mehr FPS verkürzen das Intervall nicht. Das Setzen sendet selbst kein Bewegungspaket.

Projektquelle: `src/ClassicUO.Client/Game/GameObjects/PlayerMobile.cs`; Funktion `Walk`.

PlayerMobile.Walk prüft Intervall, Warteschlangenlimit und den frühesten nächsten Anfragezeitpunkt. Mehr FPS verkürzen das Intervall nicht. Das Setzen sendet selbst kein Bewegungspaket.


## Beispiele

### Standardtempo wiederherstellen

```vb
# Standardtempo wiederherstellen
#
# Modus: Laufen mit Reittier. Setzt das Schrittintervall zum Verlangsamen oder Wiederherstellen
# der Standardgeschwindigkeit. Bewegung über das Standardtempo hinaus ist damit nicht möglich.
#
# Unit: kein Rückgabewert. Als eigene Anweisung aufrufen. UO.GetRunMountTimer() liest den
# angewendeten Wert. Die Einstellung bestätigt keinen Bewegungsschritt.

SUB Main()
    # Value=100 ms setzt diesen Modus zurück, ohne eine Route zu starten oder andere Modi zu ändern.

    # Value=100 ms setzt diesen Modus zurück, ohne eine Route zu starten oder andere Modi zu ändern.
    UO.SetRunMountTimer(100)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Value=100 ms setzt diesen Modus zurück, ohne eine Route zu starten oder andere Modi zu ändern.

### Bewegungsanfrage vorübergehend verlangsamen

```vb
# Bewegungsanfrage vorübergehend verlangsamen
#
# Modus: Laufen mit Reittier. Setzt das Schrittintervall zum Verlangsamen oder Wiederherstellen
# der Standardgeschwindigkeit. Bewegung über das Standardtempo hinaus ist damit nicht möglich.
#
# Unit: kein Rückgabewert. Als eigene Anweisung aufrufen. UO.GetRunMountTimer() liest den
# angewendeten Wert. Die Einstellung bestätigt keinen Bewegungsschritt.

SUB Main()
    # Value=200 fügt 100 ms hinzu. Direction=2 bedeutet Osten; Running=TRUE. Eine freie Richtung
    # wählen; für einen Reitmodus bereits aufgesessen sein. Step liefert 7 bei bestätigter Anfrage
    # oder bloßer Drehung: kein Boolean und kein Nachweis eines Zellwechsels. FINALLY stellt nach
    # normalem Abschluss oder Fehlerbehandlung das alte Intervall wieder her.

    # Bewegungsanfrage vorübergehend verlangsamen
    VAR previous = UO.GetRunMountTimer()
    TRY
        UO.SetRunMountTimer(200)
        # Direction=2, Running=TRUE; 7: confirmed / turn only.
        VAR result = UO.Step(2, TRUE)
        IF result <> 7 THEN
            UO.Print(CStr(result))
        END IF
    FINALLY
        UO.SetRunMountTimer(previous)
    END TRY
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Value=200 fügt 100 ms hinzu. Direction=2 bedeutet Osten; Running=TRUE. Eine freie Richtung wählen; für einen Reitmodus bereits aufgesessen sein. Step liefert 7 bei bestätigter Anfrage oder bloßer Drehung: kein Boolean und kein Nachweis eines Zellwechsels. FINALLY stellt nach normalem Abschluss oder Fehlerbehandlung das alte Intervall wieder her.

### Untergrenze prüfen

```vb
# Untergrenze prüfen
#
# Modus: Laufen mit Reittier. Setzt das Schrittintervall zum Verlangsamen oder Wiederherstellen
# der Standardgeschwindigkeit. Bewegung über das Standardtempo hinaus ist damit nicht möglich.
#
# Unit: kein Rückgabewert. Als eigene Anweisung aufrufen. UO.GetRunMountTimer() liest den
# angewendeten Wert. Die Einstellung bestätigt keinen Bewegungsschritt.

SUB Main()
    # Value=1 wird auf 100 begrenzt. Das Beispiel sendet keine Bewegungsanfrage und stellt den
    # ursprünglichen Wert wieder her.

    # Untergrenze prüfen
    VAR previous = UO.GetRunMountTimer()
    TRY
        UO.SetRunMountTimer(1)
        VAR applied = UO.GetRunMountTimer()
        UO.Print(CStr(applied))
    FINALLY
        UO.SetRunMountTimer(previous)
    END TRY
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Value=1 wird auf 100 begrenzt. Das Beispiel sendet keine Bewegungsanfrage und stellt den ursprünglichen Wert wieder her.

---

[ru](API-UO-SetRunMountTimer) · [en](API-UO-SetRunMountTimer-en) · [uk](API-UO-SetRunMountTimer-uk) · [de](API-UO-SetRunMountTimer-de) · [fr](API-UO-SetRunMountTimer-fr) · [it](API-UO-SetRunMountTimer-it) · [es](API-UO-SetRunMountTimer-es) · [zh-tw](API-UO-SetRunMountTimer-zh-tw) · [ja](API-UO-SetRunMountTimer-ja) · [ko](API-UO-SetRunMountTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
