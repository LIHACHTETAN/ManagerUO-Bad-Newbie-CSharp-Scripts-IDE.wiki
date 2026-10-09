# UO.CheckLag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Prüft, ob rechtzeitig eine neue Spielserverantwort eintrifft, etwa vor dem Fortsetzen nach einer Netzwerkverzögerung.

## Genaue Syntax

```text
UO.CheckLag() -> Integer
UO.CheckLag(timeout:Any, retries:Any) -> Integer
UO.CheckLag(timeoutMS:Any) -> Any
```

## Parameter

- `timeout` — timeout / timeoutMS: Wartezeit je Versuch in Millisekunden, als Integer mit Minimum 0. Bei 0 kann eine Anfrage gesendet werden, es wird aber nicht gewartet. Nicht unbegrenzt.
- `timeoutMS` — timeout / timeoutMS: Wartezeit je Versuch in Millisekunden, als Integer mit Minimum 0. Bei 0 kann eine Anfrage gesendet werden, es wird aber nicht gewartet. Nicht unbegrenzt.
- `retries` — retries ist die GESAMTZAHL der Versuche, nicht zusätzliche Wiederholungen. Integer mit Minimum 1. (250, 3): höchstens drei Versuche zu 250 ms, Ende beim ersten Erfolg.

## Rückgabewert

Integer Boolean: 1 = TRUE bei neuer Antwort, 0 = FALSE bei unmöglicher Anfrage oder Zeitablauf. Auch die einparametrige Any-Form liefert diesen Integer, keine Latenz oder Versuchszahl.

## Verhalten

- CheckLag(): ein Versuch bis 10000 ms. CheckLag(timeoutMS): ein Versuch mit diesem Limit. CheckLag(timeout, retries): bis Erfolg oder zum Verbrauch der Gesamtzahl.
- Warten betrifft den aufrufenden Skript, bestätigt aber keine Spielaktion. Kein Neuverbinden oder Ändern der Netzwerkeinstellungen. Server können Echo ignorieren; ein Fehlschlag beweist keine Trennung. Threadplanung beeinflusst die Dauer. Nicht jedes Bild prüfen; Skriptstopp unterbricht das Warten.
- [UO.GetPing](API-UO-GetPing-de) · [UO.CheckLag](API-UO-CheckLag-de) · [UO.IsOnline](API-UO-IsOnline-de)

### Interne Funktionen: vom Aufruf zum Ergebnis

Prüft, ob rechtzeitig eine neue Spielserverantwort eintrifft, etwa vor dem Fortsetzen nach einer Netzwerkverzögerung.

#### 1. CheckLag

timeout, retries

CheckLag(): ein Versuch bis 10000 ms. CheckLag(timeoutMS): ein Versuch mit diesem Limit. CheckLag(timeout, retries): bis Erfolg oder zum Verbrauch der Gesamtzahl.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `CheckLag`.

#### 2. TryProbeServerPing

timeoutMs

TryProbeServerPing prüft Welt und Verbindung im Spielthread, sendet einen Token mit SendPingProbe und wartet mit Wait-Intervallen bis 10 ms auf dessen neue Echogeneration. PingReceived aktualisiert ServerPing. Bei Zeitablauf wird kein alter Erfolgswert eingesetzt.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `TryProbeServerPing`.

#### 3. PingReceived

idx

TryProbeServerPing prüft Welt und Verbindung im Spielthread, sendet einen Token mit SendPingProbe und wartet mit Wait-Intervallen bis 10 ms auf dessen neue Echogeneration. PingReceived aktualisiert ServerPing. Bei Zeitablauf wird kein alter Erfolgswert eingesetzt.

Projektquelle: `src/ClassicUO.Client/Network/NetStatistics.cs`; Funktion `PingReceived`.

Warten betrifft den aufrufenden Skript, bestätigt aber keine Spielaktion. Kein Neuverbinden oder Ändern der Netzwerkeinstellungen. Server können Echo ignorieren; ein Fehlschlag beweist keine Trennung. Threadplanung beeinflusst die Dauer. Nicht jedes Bild prüfen; Skriptstopp unterbricht das Warten.


## Beispiele

### CheckLag — 1

```vb
# CheckLag — 1
#
# Prüft, ob rechtzeitig eine neue Spielserverantwort eintrifft, etwa vor dem Fortsetzen nach
# einer Netzwerkverzögerung.
#
# Integer Boolean: 1 = TRUE bei neuer Antwort, 0 = FALSE bei unmöglicher Anfrage oder
# Zeitablauf. Auch die einparametrige Any-Form liefert diesen Integer, keine Latenz oder
# Versuchszahl.

SUB Main()
    # Ohne Parameter bis zu zehn Sekunden Wartezeit. TRUE bedeutet neues Echo. Die getrennte
    # Hiding-Anfrage kann an Spielregeln scheitern.

    IF UO.CheckLag() = TRUE THEN
        UO.UseSkill("Hiding")
    ELSE
        UO.Print("No fresh server response")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Ohne Parameter bis zu zehn Sekunden Wartezeit. TRUE bedeutet neues Echo. Die getrennte Hiding-Anfrage kann an Spielregeln scheitern.

### CheckLag — 2

```vb
# CheckLag — 2
#
# Prüft, ob rechtzeitig eine neue Spielserverantwort eintrifft, etwa vor dem Fortsetzen nach
# einer Netzwerkverzögerung.
#
# Integer Boolean: 1 = TRUE bei neuer Antwort, 0 = FALSE bei unmöglicher Anfrage oder
# Zeitablauf. Auch die einparametrige Any-Form liefert diesen Integer, keine Latenz oder
# Versuchszahl.

SUB Main()
    # 250 ist die Wartezeit je Versuch, 3 die Gesamtzahl. Erfolg beendet Wiederholungen, 0
    # verhindert die Folgeaktion. Kein 250-ms-Messwert und keine drei zusätzlichen Versuche.

    VAR responsive = UO.CheckLag(250, 3)
    IF responsive = 0 THEN
        UO.Print("No response after the allowed attempts")
        RETURN
    END IF
    UO.Print("Fresh response received; the script can continue")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 250 ist die Wartezeit je Versuch, 3 die Gesamtzahl. Erfolg beendet Wiederholungen, 0 verhindert die Folgeaktion. Kein 250-ms-Messwert und keine drei zusätzlichen Versuche.

### CheckLag — 3

```vb
# CheckLag — 3
#
# Prüft, ob rechtzeitig eine neue Spielserverantwort eintrifft, etwa vor dem Fortsetzen nach
# einer Netzwerkverzögerung.
#
# Integer Boolean: 1 = TRUE bei neuer Antwort, 0 = FALSE bei unmöglicher Anfrage oder
# Zeitablauf. Auch die einparametrige Any-Form liefert diesen Integer, keine Latenz oder
# Versuchszahl.

SUB Main()
    # CanContinue(timeoutMs, attempts) prüft UO.IsOnline und eine neue Antwort. Für dieses Prädikat
    # gilt FALSE = 0. 500 ms und zwei Versuche sind getrennte Eingaben; kein automatisches
    # Neuverbinden.

    IF NOT CanContinue(500, 2) THEN
        RETURN
    END IF
    UO.UseSkill("Hiding")
END SUB

FUNCTION CanContinue(timeoutMs, attempts)
    IF UO.IsOnline() = FALSE THEN
        RETURN FALSE
    END IF
    RETURN UO.CheckLag(timeoutMs, attempts) = TRUE
END FUNCTION
```

**Erläuterung der Parameter und Ausführung:**

- CanContinue(timeoutMs, attempts) prüft UO.IsOnline und eine neue Antwort. Für dieses Prädikat gilt FALSE = 0. 500 ms und zwei Versuche sind getrennte Eingaben; kein automatisches Neuverbinden.

---

[ru](API-UO-CheckLag) · [en](API-UO-CheckLag-en) · [uk](API-UO-CheckLag-uk) · [de](API-UO-CheckLag-de) · [fr](API-UO-CheckLag-fr) · [it](API-UO-CheckLag-it) · [es](API-UO-CheckLag-es) · [zh-tw](API-UO-CheckLag-zh-tw) · [ja](API-UO-CheckLag-ja) · [ko](API-UO-CheckLag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
