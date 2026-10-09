# UO.Specmove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Übergibt eine Schrittanforderung direkt an bridge.

## Genaue Syntax

```text
UO.Specmove(direction:Any) -> Unit
UO.Specmove(direction:Any, running:Any) -> Unit
```

## Parameter

- `direction` — Integer; direction und 7 ergeben 0..7 N,NE,E,SE,S,SW,W,NW.
- `running` — Optional Integer Boolean: 0/none – Gehen, ungleich Null – Laufen.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- ExecuteLegacyManualAlias ruft bridge.Step(direction & 7, running != 0) auf und verwirft den gesamten Status 0/2/3/4/5/7; öffentlich wird Unit zurückgegeben. Dies ist ein Schritt/eine Drehung, keine Route. Das interne Warten von Step bis 10000 ms bleibt, aber das Skript erhält keinen Bestätigungs-/Ablehnungs-/Zeitüberschreitungscode.
- Der Zweig erfüllt nicht die runtime-Bedingungen MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor von UO.Step. bridge/Player.Walk selbst und der Server überprüfen weiterhin die Bewegung.
- QueueStep prüft Spieler, Verbindung, Richtung, Warteschlange, Schrittrate und lokale Durchgängigkeit im Spielthread. Jeder Aufruf speichert Confirm-/Deny-Generationen seiner sequence und Walker vor Player.Walk und liefert danach Result mit diesem Snapshot. Step und wartendes StepControlled vergleichen nur dieses eigene Paar statt gemeinsamer Felder eines anderen Auftrags; Spieler-/Walker-Wechsel beendet das Warten mit allgemeinem Fehler. Die Bestätigung eines anderen Befehls bestätigt diesen Schritt nicht. Drehen ohne Bewegung bleibt ein eigener Fall.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteLegacyManualAlias

ExecuteLegacyManualAlias ruft bridge.Step(direction & 7, running != 0) auf und verwirft den gesamten Status 0/2/3/4/5/7; öffentlich wird Unit zurückgegeben. Dies ist ein Schritt/eine Drehung, keine Route. Das interne Warten von Step bis 10000 ms bleibt, aber das Skript erhält keinen Bestätigungs-/Ablehnungs-/Zeitüberschreitungscode.

ExecuteLegacyManualAlias ruft bridge.Step(direction&7,running!=0) auf und verwirft dann das zurückgegebene 1/0. Dies ist ein Schritt, kein Pfad zu einer Koordinate.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. Step

QueueStep prüft Spieler, Verbindung, Richtung, Warteschlange, Schrittrate und lokale Durchgängigkeit im Spielthread. Jeder Aufruf speichert Confirm-/Deny-Generationen seiner sequence und Walker vor Player.Walk und liefert danach Result mit diesem Snapshot. Step und wartendes StepControlled vergleichen nur dieses eigene Paar statt gemeinsamer Felder eines anderen Auftrags; Spieler-/Walker-Wechsel beendet das Warten mit allgemeinem Fehler. Die Bestätigung eines anderen Befehls bestätigt diesen Schritt nicht. Drehen ohne Bewegung bleibt ein eigener Fall.

```text
0 / 2 / 3 / 4 / 5 / 7
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Step`.

#### 3. QueueStep

QueueStep prüft Spieler, Verbindung, Richtung, Warteschlange, Schrittrate und lokale Durchgängigkeit im Spielthread. Jeder Aufruf speichert Confirm-/Deny-Generationen seiner sequence und Walker vor Player.Walk und liefert danach Result mit diesem Snapshot. Step und wartendes StepControlled vergleichen nur dieses eigene Paar statt gemeinsamer Felder eines anderen Auftrags; Spieler-/Walker-Wechsel beendet das Warten mit allgemeinem Fehler. Die Bestätigung eines anderen Befehls bestätigt diesen Schritt nicht. Drehen ohne Bewegung bleibt ein eigener Fall.

```text
(Result, ConfirmGeneration, DenyGeneration, Walker)
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `QueueStep`.

Der Zweig erfüllt nicht die runtime-Bedingungen MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor von UO.Step. bridge/Player.Walk selbst und der Server überprüfen weiterhin die Bewegung.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Übergibt eine Schrittanforderung direkt an bridge.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Übergibt eine Schrittanforderung direkt an bridge.

    # Übergibt eine Schrittanforderung direkt an bridge.
    UO.Specmove(0)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Übergibt eine Schrittanforderung direkt an bridge.

### Explizite Option

```vb
# Explizite Option
#
# Übergibt eine Schrittanforderung direkt an bridge.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # ExecuteLegacyManualAlias ruft bridge.Step(direction&7,running!=0) auf und verwirft es dann
    # zurückgegebene 1/0. Dies ist ein Schritt, kein Pfad zu einer Koordinate.

    # ExecuteLegacyManualAlias ruft bridge.Step(direction&7,running!=0) auf und verwirft dann das zurückgegebene 1/0. Dies ist ein Schritt, kein Pfad zu einer Koordinate.
    UO.Specmove(2, 1)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- ExecuteLegacyManualAlias ruft bridge.Step(direction&7,running!=0) auf und verwirft dann das zurückgegebene 1/0. Dies ist ein Schritt, kein Pfad zu einer Koordinate.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Übergibt eine Schrittanforderung direkt an bridge.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Der Zweig erfüllt nicht die runtime-Bedingungen MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor von
    # UO.Step. bridge/Player.Walk selbst und der Server überprüfen weiterhin die Bewegung.

    # Der Zweig erfüllt nicht die runtime-Bedingungen MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor von UO.Step. bridge/Player.Walk selbst und der Server überprüfen weiterhin die Bewegung.
    Dim before = UO.GetX()
    UO.Specmove(2, 0)
    UO.Wait(500)
    UO.Print(UO.GetX() - before)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Der Zweig erfüllt nicht die runtime-Bedingungen MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor von UO.Step. bridge/Player.Walk selbst und der Server überprüfen weiterhin die Bewegung.

## Normale Bewegungsgeschwindigkeit

Mindestabstand zwischen Schritten: zu Fuß — Gehen 400 ms, Laufen 200 ms; beritten — Gehen 200 ms, Laufen 100 ms.

Dies sind Client-Grenzen, keine automatisch erkannten Shard-Einstellungen. Server-Geschwindigkeitsmodi und Flug werden gesondert berücksichtigt. Skripttimer können verlangsamen, diese Grenzen aber nicht unterschreiten.

Schritte, Routen, Follow, Maus/Tastatur und Karte teilen die Warteschlange der Figur. Routenwechsel, Drehung oder serverseitige Positionskorrektur löschen die verbleibende Pause nach einer Schrittanfrage nicht. Nach einer Verzögerung werden keine beschleunigten Schritte nachgeholt. Bestätigungen, Hindernisse und schlechte Verbindung können die Bewegung verlangsamen.

---

[ru](API-UO-Specmove) · [en](API-UO-Specmove-en) · [uk](API-UO-Specmove-uk) · [de](API-UO-Specmove-de) · [fr](API-UO-Specmove-fr) · [it](API-UO-Specmove-it) · [es](API-UO-Specmove-es) · [zh-tw](API-UO-Specmove-zh-tw) · [ja](API-UO-Specmove-ja) · [ko](API-UO-Specmove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
