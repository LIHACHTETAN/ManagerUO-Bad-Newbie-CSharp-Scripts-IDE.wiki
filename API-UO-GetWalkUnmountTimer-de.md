# UO.GetWalkUnmountTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Modus: Gehen zu Fuß. Liest das eingestellte Schrittintervall in Millisekunden. Vor einer vorübergehenden Verlangsamung den Wert aufbewahren.

## Genaue Syntax

```text
UO.GetWalkUnmountTimer() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer: 400..2000 ms, Standard 400. Eingestellte Verzögerung, kein Boolean, Ping, FPS, Serial oder gemessene Serverantwortzeit. Keine Argumente.

## Verhalten

- Nur dieser Modus wird geändert; die drei anderen haben eigene Timer. Der Aufruf bewegt die Figur nicht, lässt sie nicht aufsteigen und wählt weder Gehen noch Laufen.
- Die Einstellung gilt gemeinsam für manuelle Bewegung, Kartenrouten und Skripte dieses Clients. Vorübergehende Änderungen sichern und zurücksetzen; nicht gleichzeitig aus mehreren Prozeduren ändern.
- Serverseitiger Geschwindigkeitsmodus und Flug beeinflussen ebenfalls den Bewegungsmodus. Hindernisse, Drehungen, Serverbestätigungen und Verbindungsverzögerungen können zusätzliche Zeit brauchen. Ausgefallene Frames führen nicht zu beschleunigten Nachholpaketen.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Modus: Gehen zu Fuß. Liest das eingestellte Schrittintervall in Millisekunden. Vor einer vorübergehenden Verlangsamung den Wert aufbewahren.

#### 1. ExecuteClientApiCompatibility

state.WalkUnmountTimer

Liest die passende Zustandseigenschaft ohne Pakete oder Warten. Auch die Zustandswiederherstellung erzwingt die Untergrenze.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

PlayerMobile.Walk prüft Intervall, Warteschlangenlimit und den frühesten nächsten Anfragezeitpunkt. Mehr FPS verkürzen das Intervall nicht. Das Setzen sendet selbst kein Bewegungspaket.


## Beispiele

### Intervall lesen

```vb
# Intervall lesen
#
# Modus: Gehen zu Fuß. Liest das eingestellte Schrittintervall in Millisekunden. Vor einer
# vorübergehenden Verlangsamung den Wert aufbewahren.
#
# Integer: 400..2000 ms, Standard 400. Eingestellte Verzögerung, kein Boolean, Ping, FPS, Serial
# oder gemessene Serverantwortzeit. Keine Argumente.

SUB Main()
    # Keine Argumente. delayMs enthält nur das Intervall dieses Modus.

    # Keine Argumente. delayMs enthält nur das Intervall dieses Modus.
    VAR delayMs = UO.GetWalkUnmountTimer()
    UO.Print(CStr(delayMs))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Keine Argumente. delayMs enthält nur das Intervall dieses Modus.

### Fünf Schritte abschätzen

```vb
# Fünf Schritte abschätzen
#
# Modus: Gehen zu Fuß. Liest das eingestellte Schrittintervall in Millisekunden. Vor einer
# vorübergehenden Verlangsamung den Wert aufbewahren.
#
# Integer: 400..2000 ms, Standard 400. Eingestellte Verzögerung, kein Boolean, Ping, FPS, Serial
# oder gemessene Serverantwortzeit. Keine Argumente.

SUB Main()
    # steps=5 ist eine lokale Beispielvariable. Das Produkt schätzt nur den Verzögerungsanteil,
    # keine garantierte Ankunftszeit und kein Routenzeitlimit.

    # steps=5 ist eine lokale Beispielvariable. Das Produkt schätzt nur den Verzögerungsanteil, keine garantierte Ankunftszeit und kein Routenzeitlimit.
    VAR steps = 5
    VAR delayMs = UO.GetWalkUnmountTimer()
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
# Modus: Gehen zu Fuß. Liest das eingestellte Schrittintervall in Millisekunden. Vor einer
# vorübergehenden Verlangsamung den Wert aufbewahren.
#
# Integer: 400..2000 ms, Standard 400. Eingestellte Verzögerung, kein Boolean, Ping, FPS, Serial
# oder gemessene Serverantwortzeit. Keine Argumente.

SUB Main()
    # Value=400 ms setzt diesen Modus zurück, ohne eine Route zu starten oder andere Modi zu ändern.

    # Value=400 ms setzt diesen Modus zurück, ohne eine Route zu starten oder andere Modi zu ändern.
    VAR previous = UO.GetWalkUnmountTimer()
    IF previous > 400 THEN
        UO.SetWalkUnmountTimer(400)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Value=400 ms setzt diesen Modus zurück, ohne eine Route zu starten oder andere Modi zu ändern.

---

[ru](API-UO-GetWalkUnmountTimer) · [en](API-UO-GetWalkUnmountTimer-en) · [uk](API-UO-GetWalkUnmountTimer-uk) · [de](API-UO-GetWalkUnmountTimer-de) · [fr](API-UO-GetWalkUnmountTimer-fr) · [it](API-UO-GetWalkUnmountTimer-it) · [es](API-UO-GetWalkUnmountTimer-es) · [zh-tw](API-UO-GetWalkUnmountTimer-zh-tw) · [ja](API-UO-GetWalkUnmountTimer-ja) · [ko](API-UO-GetWalkUnmountTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
