# UO.Connected

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Prüft, ob die aktuelle Sitzung die Spielwelt betreten hat und ihre Spielverbindung offen ist. Vor einer Charakteraktion oder beim Warten auf die Anmeldung verwenden.

## Genaue Syntax

```text
UO.Connected() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer. 1 erfordert gleichzeitig Spieler, geladene Karte und aktiven Spielsocket; sonst 0. Ein offenes Fenster, eine Charakterliste oder eine TCP-Verbindung während der Anmeldung reicht nicht. Integer Boolean: 1 = TRUE, 0 = FALSE. Zahlen oder logische Konstanten ohne Anführungszeichen sind vergleichbar.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Keine Parameter: keine serial, type, Charakternamen oder IP übergeben. UO.Online(), UO.Connected() und UO.IsOnline() prüfen dieselbe Bedingung für diesen Sitzungsprozess, nicht ein anderes Managerprofil.
- Liest nur lokalen Zustand. Sendet keinen Ping, verbindet nicht, setzt keine Skripte fort und prüft nicht das Internet. Der Zustand kann danach wechseln; 1 garantiert keine erfolgreiche Folgeaktion.
- WAIT erwartet Millisekunden. Automatische Abbruchpause und manuelle Pause verzögern diese Beispiele; Zeitprüfungen laufen erst nach Fortsetzung weiter. Die Abfragen lösen weder Pausen noch automatische Neuanmeldung aus.

### Interne Funktionen: vom Aufruf zum Ergebnis

Dies sind die tatsächlichen internen C#-Schritte. ReadState ist eine vollständig definierte Hilfsfunktion im Beispiel, kein verborgener integrierter Befehl.

#### 1. ExecuteClientApiCompatibility

`UO.Connected()` → `bridge.IsOnline()`.

Keine Parameter: keine serial, type, Charakternamen oder IP übergeben. UO.Online(), UO.Connected() und UO.IsOnline() prüfen dieselbe Bedingung für diesen Sitzungsprozess, nicht ein anderes Managerprofil.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. IsOnline

IsOnline prüft World.InGame && NetClient.Socket.IsConnected im Sitzungsthread. World.InGame benötigt Player und Map. Das Ergebnis wird 1 oder 0.

Invoke liest im Spielthread; ein Arbeitsthread wartet auf die Verarbeitung durch den Manager. Skriptabbruch unterbricht das Warten. Keine zusätzliche Verzögerung oder Netzwerkanfrage.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `IsOnline`.

Liest nur lokalen Zustand. Sendet keinen Ping, verbindet nicht, setzt keine Skripte fort und prüft nicht das Internet. Der Zustand kann danach wechseln; 1 garantiert keine erfolgreiche Folgeaktion.


## Beispiele

### Eine Fertigkeit nicht offline ausführen

```vb
# Eine Fertigkeit nicht offline ausführen
#
# Prüft, ob die aktuelle Sitzung die Spielwelt betreten hat und ihre Spielverbindung offen ist.
# Vor einer Charakteraktion oder beim Warten auf die Anmeldung verwenden.
#
# Integer. 1 erfordert gleichzeitig Spieler, geladene Karte und aktiven Spielsocket; sonst 0.
# Ein offenes Fenster, eine Charakterliste oder eine TCP-Verbindung während der Anmeldung reicht
# nicht. Integer Boolean: 1 = TRUE, 0 = FALSE. Zahlen oder logische Konstanten ohne
# Anführungszeichen sind vergleichbar.
#
# Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE
# THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result =
# 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf
# kann die Aktion wiederholen oder einen geänderten Zustand lesen.

SUB Main()
    # FALSE entspricht 0. RETURN verlässt Main vor UseSkill. Hiding ist dessen einziger Parameter,
    # der Fertigkeitsname. Bei 1 wird die Fertigkeit lediglich angefordert; Erfolg hängt von
    # Charakter und Server ab.
    # Liest nur lokalen Zustand. Sendet keinen Ping, verbindet nicht, setzt keine Skripte fort und
    # prüft nicht das Internet. Der Zustand kann danach wechseln; 1 garantiert keine erfolgreiche
    # Folgeaktion.

    If UO.Connected() = FALSE Then
        Return
    End If
    UO.UseSkill("Hiding")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- FALSE entspricht 0. RETURN verlässt Main vor UseSkill. Hiding ist dessen einziger Parameter, der Fertigkeitsname. Bei 1 wird die Fertigkeit lediglich angefordert; Erfolg hängt von Charakter und Server ab.
- Liest nur lokalen Zustand. Sendet keinen Ping, verbindet nicht, setzt keine Skripte fort und prüft nicht das Internet. Der Zustand kann danach wechseln; 1 garantiert keine erfolgreiche Folgeaktion.

### Offline eine Verbindung anfordern

```vb
# Offline eine Verbindung anfordern
#
# Prüft, ob die aktuelle Sitzung die Spielwelt betreten hat und ihre Spielverbindung offen ist.
# Vor einer Charakteraktion oder beim Warten auf die Anmeldung verwenden.
#
# Integer. 1 erfordert gleichzeitig Spieler, geladene Karte und aktiven Spielsocket; sonst 0.
# Ein offenes Fenster, eine Charakterliste oder eine TCP-Verbindung während der Anmeldung reicht
# nicht. Integer Boolean: 1 = TRUE, 0 = FALSE. Zahlen oder logische Konstanten ohne
# Anführungszeichen sind vergleichbar.
#
# Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE
# THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result =
# 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf
# kann die Aktion wiederholen oder einen geänderten Zustand lesen.

SUB Main()
    # Der Vergleich mit 0 prüft die Verbindung, nicht die automatische Neuanmeldung. Connect ohne
    # Argumente verwendet gespeicherte Einstellungen und wartet nicht auf den Eintritt. Eine
    # Wiederholung während einer Anmeldung soll keine zweite Sitzung erzeugen.
    # Liest nur lokalen Zustand. Sendet keinen Ping, verbindet nicht, setzt keine Skripte fort und
    # prüft nicht das Internet. Der Zustand kann danach wechseln; 1 garantiert keine erfolgreiche
    # Folgeaktion.

    If UO.Connected() = 0 Then
        UO.Connect()
    End If
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Vergleich mit 0 prüft die Verbindung, nicht die automatische Neuanmeldung. Connect ohne Argumente verwendet gespeicherte Einstellungen und wartet nicht auf den Eintritt. Eine Wiederholung während einer Anmeldung soll keine zweite Sitzung erzeugen.
- Liest nur lokalen Zustand. Sendet keinen Ping, verbindet nicht, setzt keine Skripte fort und prüft nicht das Internet. Der Zustand kann danach wechseln; 1 garantiert keine erfolgreiche Folgeaktion.

### Mit Zeitbudget auf die Welt warten

```vb
# Mit Zeitbudget auf die Welt warten
#
# Prüft, ob die aktuelle Sitzung die Spielwelt betreten hat und ihre Spielverbindung offen ist.
# Vor einer Charakteraktion oder beim Warten auf die Anmeldung verwenden.
#
# Integer. 1 erfordert gleichzeitig Spieler, geladene Karte und aktiven Spielsocket; sonst 0.
# Ein offenes Fenster, eine Charakterliste oder eine TCP-Verbindung während der Anmeldung reicht
# nicht. Integer Boolean: 1 = TRUE, 0 = FALSE. Zahlen oder logische Konstanten ohne
# Anführungszeichen sind vergleichbar.
#
# Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE
# THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result =
# 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf
# kann die Aktion wiederholen oder einen geänderten Zustand lesen.

SUB Main()
    # WaitForWorld(timeoutMs) ist eine vollständig definierte Benutzerfunktion. 5000 ist das Budget
    # in ms, WAIT(50) das Prüfintervall. Negative Werte liefern FALSE; 0 akzeptiert nur eine bereits
    # bereite Welt. Timer liefert Sekunden, daher mal 1000. Automatische Abbruchpause vorher
    # deaktivieren, sonst endet Main. Die Funktion ruft Connect nicht auf und bricht eine laufende
    # Anmeldung bei Zeitablauf nicht ab.
    # Liest nur lokalen Zustand. Sendet keinen Ping, verbindet nicht, setzt keine Skripte fort und
    # prüft nicht das Internet. Der Zustand kann danach wechseln; 1 garantiert keine erfolgreiche
    # Folgeaktion.

    If UO.GetPauseScriptOnDisconnectStatus() Then
        Return
    End If
    If WaitForWorld(5000) Then
        UO.UseSkill("Hiding")
    End If
END SUB

Function WaitForWorld(timeoutMs) As Boolean
    If timeoutMs < 0 Then
        Return FALSE
    End If
    Dim started = Timer()
    While Not UO.Connected()
        If (Timer() - started) * 1000.0 >= timeoutMs Then
            Return FALSE
        End If
        WAIT(50)
    Wend
    Return TRUE
End Function
```

**Erläuterung der Parameter und Ausführung:**

- WaitForWorld(timeoutMs) ist eine vollständig definierte Benutzerfunktion. 5000 ist das Budget in ms, WAIT(50) das Prüfintervall. Negative Werte liefern FALSE; 0 akzeptiert nur eine bereits bereite Welt. Timer liefert Sekunden, daher mal 1000. Automatische Abbruchpause vorher deaktivieren, sonst endet Main. Die Funktion ruft Connect nicht auf und bricht eine laufende Anmeldung bei Zeitablauf nicht ab.
- Liest nur lokalen Zustand. Sendet keinen Ping, verbindet nicht, setzt keine Skripte fort und prüft nicht das Internet. Der Zustand kann danach wechseln; 1 garantiert keine erfolgreiche Folgeaktion.

---

[ru](API-UO-Connected) · [en](API-UO-Connected-en) · [uk](API-UO-Connected-uk) · [de](API-UO-Connected-de) · [fr](API-UO-Connected-fr) · [it](API-UO-Connected-it) · [es](API-UO-Connected-es) · [zh-tw](API-UO-Connected-zh-tw) · [ja](API-UO-Connected-ja) · [ko](API-UO-Connected-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
