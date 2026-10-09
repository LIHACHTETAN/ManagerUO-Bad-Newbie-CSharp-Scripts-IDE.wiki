# UO.GetWalkMountTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Modus: Gehen mit Reittier. Liest das eingestellte Schrittintervall in Millisekunden. Vor einer vorübergehenden Verlangsamung den Wert aufbewahren.

## Genaue Syntax

```text
UO.GetWalkMountTimer() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer: 200..2000 ms, Standard 200. Eingestellte Verzögerung, kein Boolean, Ping, FPS, Serial oder gemessene Serverantwortzeit. Keine Argumente.

## Verhalten

- Nur dieser Modus wird geändert; die drei anderen haben eigene Timer. Der Aufruf bewegt die Figur nicht, lässt sie nicht aufsteigen und wählt weder Gehen noch Laufen.
- Die Einstellung gilt gemeinsam für manuelle Bewegung, Kartenrouten und Skripte dieses Clients. Vorübergehende Änderungen sichern und zurücksetzen; nicht gleichzeitig aus mehreren Prozeduren ändern.
- Serverseitiger Geschwindigkeitsmodus und Flug beeinflussen ebenfalls den Bewegungsmodus. Hindernisse, Drehungen, Serverbestätigungen und Verbindungsverzögerungen können zusätzliche Zeit brauchen. Ausgefallene Frames führen nicht zu beschleunigten Nachholpaketen.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Modus: Gehen mit Reittier. Liest das eingestellte Schrittintervall in Millisekunden. Vor einer vorübergehenden Verlangsamung den Wert aufbewahren.

#### 1. ExecuteClientApiCompatibility

state.WalkMountTimer

Liest die passende Zustandseigenschaft ohne Pakete oder Warten. Auch die Zustandswiederherstellung erzwingt die Untergrenze.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

PlayerMobile.Walk prüft Intervall, Warteschlangenlimit und den frühesten nächsten Anfragezeitpunkt. Mehr FPS verkürzen das Intervall nicht. Das Setzen sendet selbst kein Bewegungspaket.


## Beispiele

### Intervall lesen

```vb
# Intervall lesen
#
# Modus: Gehen mit Reittier. Liest das eingestellte Schrittintervall in Millisekunden. Vor einer
# vorübergehenden Verlangsamung den Wert aufbewahren.
#
# Integer: 200..2000 ms, Standard 200. Eingestellte Verzögerung, kein Boolean, Ping, FPS, Serial
# oder gemessene Serverantwortzeit. Keine Argumente.

SUB Main()
    # Keine Argumente. delayMs enthält nur das Intervall dieses Modus.

    # Keine Argumente. delayMs enthält nur das Intervall dieses Modus.
    VAR delayMs = UO.GetWalkMountTimer()
    UO.Print(CStr(delayMs))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Keine Argumente. delayMs enthält nur das Intervall dieses Modus.

### Fünf Schritte abschätzen

```vb
# Fünf Schritte abschätzen
#
# Modus: Gehen mit Reittier. Liest das eingestellte Schrittintervall in Millisekunden. Vor einer
# vorübergehenden Verlangsamung den Wert aufbewahren.
#
# Integer: 200..2000 ms, Standard 200. Eingestellte Verzögerung, kein Boolean, Ping, FPS, Serial
# oder gemessene Serverantwortzeit. Keine Argumente.

SUB Main()
    # steps=5 ist eine lokale Beispielvariable. Das Produkt schätzt nur den Verzögerungsanteil,
    # keine garantierte Ankunftszeit und kein Routenzeitlimit.

    # steps=5 ist eine lokale Beispielvariable. Das Produkt schätzt nur den Verzögerungsanteil, keine garantierte Ankunftszeit und kein Routenzeitlimit.
    VAR steps = 5
    VAR delayMs = UO.GetWalkMountTimer()
    VAR estimateMs = steps * delayMs
    UO.Print(CStr(estimateMs))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- steps=5 ist eine lokale Beispielvariable. Das Produkt schätzt nur den Verzögerungsanteil, keine garantierte Ankunftszeit und kein Routenzeitlimit.

### Standardtempo wiederherstellen

```vb
# Standardtempo wiederherstellen
#
# Modus: Gehen mit Reittier. Liest das eingestellte Schrittintervall in Millisekunden. Vor einer
# vorübergehenden Verlangsamung den Wert aufbewahren.
#
# Integer: 200..2000 ms, Standard 200. Eingestellte Verzögerung, kein Boolean, Ping, FPS, Serial
# oder gemessene Serverantwortzeit. Keine Argumente.

SUB Main()
    # Value=200 ms setzt diesen Modus zurück, ohne eine Route zu starten oder andere Modi zu ändern.

    # Value=200 ms setzt diesen Modus zurück, ohne eine Route zu starten oder andere Modi zu ändern.
    VAR previous = UO.GetWalkMountTimer()
    IF previous > 200 THEN
        UO.SetWalkMountTimer(200)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Value=200 ms setzt diesen Modus zurück, ohne eine Route zu starten oder andere Modi zu ändern.

---

[ru](API-UO-GetWalkMountTimer) · [en](API-UO-GetWalkMountTimer-en) · [uk](API-UO-GetWalkMountTimer-uk) · [de](API-UO-GetWalkMountTimer-de) · [fr](API-UO-GetWalkMountTimer-fr) · [it](API-UO-GetWalkMountTimer-it) · [es](API-UO-GetWalkMountTimer-es) · [zh-tw](API-UO-GetWalkMountTimer-zh-tw) · [ja](API-UO-GetWalkMountTimer-ja) · [ko](API-UO-GetWalkMountTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
