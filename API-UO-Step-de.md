# UO.Step

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert einen einzelnen Schritt/eine einzelne Drehung an und wartet, wenn ein Schritt gesendet wurde, auf die Serverbestätigung.

## Genaue Syntax

```text
UO.Step(Direction:Any, Running:Any) -> Any
```

## Parameter

- `Direction` — Richtung 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Die Implementierung wendet ein bitweises &7; Verwenden Sie aus Gründen der Übersichtlichkeit 0..7.
- `Running` — TRUE/1 – Anforderung ausführen, FALSE/0 – Schritt. Es bestehen weiterhin Verzögerungen bei der Serverbewegung. Es ist kein Geschwindigkeitsmultiplikator.

## Rückgabewert

Integer: 7 – der Schritt wird bestätigt oder es wird nur eine Drehung ausgeführt; 5 – der Server hat den Schritt abgelehnt; 4 – Zeitüberschreitung bei der Bestätigung (bis zu 10000 ms); 3 – Schritt vom Client blockiert; 2 – Warteschlange ist voll; 0 – allgemeiner Fehler, Abschaltung oder unzureichende Ausdauer. Dies ist nicht true/false: Beispielsweise bedeutet ein Code ungleich Null 5 einen Fehler.

## Verhalten

- Ein Team kann den Charakter zuerst rotieren; Dies bedeutet nicht unbedingt, dass man zum nächsten Feld übergehen muss.
- Berücksichtigt werden moveCheckStamina, moveExitOnDisconnect und moveOpenDoor. Serververbot und lokales Verbot sind unterschiedlich.
- Wiederholen Sie den Befehl nicht in einer Schleife, ohne das Ergebnis zu analysieren und WAIT: Die Bewegungswarteschlange und die Servergeschwindigkeit sind begrenzt.
- QueueStep prüft Spieler, Verbindung, Richtung, Warteschlange, Schrittrate und lokale Durchgängigkeit im Spielthread. Jeder Aufruf speichert Confirm-/Deny-Generationen seiner sequence und Walker vor Player.Walk und liefert danach Result mit diesem Snapshot. Step und wartendes StepControlled vergleichen nur dieses eigene Paar statt gemeinsamer Felder eines anderen Auftrags; Spieler-/Walker-Wechsel beendet das Warten mit allgemeinem Fehler. Die Bestätigung eines anderen Befehls bestätigt diesen Schritt nicht. Drehen ohne Bewegung bleibt ein eigener Fall.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Fordert einen einzelnen Schritt/eine einzelne Drehung an und wartet, wenn ein Schritt gesendet wurde, auf die Serverbestätigung.

Eingetragene Formulare:
```text
UO.Step(Direction:Any, Running:Any) -> Any
```

Ein Team kann den Charakter zuerst rotieren; Dies bedeutet nicht unbedingt, dass man auf das nächste Feld wechselt.

Getestetes Fragment C#:
```csharp
case "step":
                    if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)
                        return new InjectionValue(0);
                    if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)
                        return new InjectionValue(0);
                    if (state.MoveOpenDoor != 0)
                        bridge.OpenDoor();
                    return new InjectionValue(bridge.Step(Arg(0) & 7, Arg(1) != 0));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. IsOnline

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Berücksichtigt werden moveCheckStamina, moveExitOnDisconnect und moveOpenDoor. Serververbot und lokales Verbot sind unterschiedlich.

Getestetes Fragment C#:
```csharp
public int IsOnline() => Invoke(() =>
            _world.InGame && NetClient.Socket.IsConnected ? 1 : 0
        );
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `IsOnline`.

#### 3. OpenDoor

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Wiederholen Sie den Befehl nicht in einer Schleife, ohne das Ergebnis zu analysieren. WAIT: Die Bewegungswarteschlange und die Servergeschwindigkeit sind begrenzt.

Getestetes Fragment C#:
```csharp
public void OpenDoor() => Invoke(GameActions.OpenDoor);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `OpenDoor`.

#### 4. Step

QueueStep prüft Spieler, Verbindung, Richtung, Warteschlange, Schrittrate und lokale Durchgängigkeit im Spielthread. Jeder Aufruf speichert Confirm-/Deny-Generationen seiner sequence und Walker vor Player.Walk und liefert danach Result mit diesem Snapshot. Step und wartendes StepControlled vergleichen nur dieses eigene Paar statt gemeinsamer Felder eines anderen Auftrags; Spieler-/Walker-Wechsel beendet das Warten mit allgemeinem Fehler. Die Bestätigung eines anderen Befehls bestätigt diesen Schritt nicht. Drehen ohne Bewegung bleibt ein eigener Fall.

```text
0 / 2 / 3 / 4 / 5 / 7
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Step`.

#### 5. QueueStep

QueueStep prüft Spieler, Verbindung, Richtung, Warteschlange, Schrittrate und lokale Durchgängigkeit im Spielthread. Jeder Aufruf speichert Confirm-/Deny-Generationen seiner sequence und Walker vor Player.Walk und liefert danach Result mit diesem Snapshot. Step und wartendes StepControlled vergleichen nur dieses eigene Paar statt gemeinsamer Felder eines anderen Auftrags; Spieler-/Walker-Wechsel beendet das Warten mit allgemeinem Fehler. Die Bestätigung eines anderen Befehls bestätigt diesen Schritt nicht. Drehen ohne Bewegung bleibt ein eigener Fall.

```text
(Result, ConfirmGeneration, DenyGeneration, Walker)
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `QueueStep`.

Integer: 7 – der Schritt wird bestätigt oder es wird nur eine Drehung ausgeführt; 5 – der Server hat den Schritt abgelehnt; 4 – Zeitüberschreitung bei der Bestätigung (bis zu 10000 ms); 3 – Schritt vom Client blockiert; 2 – Warteschlange ist voll; 0 – allgemeiner Fehler, Abschaltung oder unzureichende Ausdauer. Dies ist nicht true/false: Beispielsweise bedeutet ein Code ungleich Null 5 einen Fehler.


## Beispiele

### Schritt nach Osten

```vb
# Schritt nach Osten
#
# Fordert einen einzelnen Schritt/eine einzelne Drehung an und wartet, wenn ein Schritt gesendet wurde, auf die Serverbestätigung.
#
# Integer: 7 – der Schritt wird bestätigt oder es wird nur eine Drehung ausgeführt; 5 – der Server hat den Schritt abgelehnt; 4 —
# Zeitüberschreitung bei der Bestätigung (bis zu 10000 ms); 3 – Schritt vom Client blockiert; 2 – Warteschlange
# überfüllt; 0 – allgemeiner Fehler, Abschaltung oder unzureichende Ausdauer. Dies ist nicht true/false:
# Beispielsweise bedeutet ein Code 5 ungleich Null einen Fehler.

SUB Main()
    # Direction=2 - E, Running=FALSE - Schritt.
    # Der genaue Code 7 wird überprüft; Um die Bewegung zu bestätigen, vergleichen Sie X/Y vorher und nachher.

    VAR result = UO.Step(2, FALSE)
    IF result == 7 THEN
        UO.Print('Step accepted or turn completed')
    ELSE
        UO.Print('Movement status: ' + STR(result))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Direction=2 - E, Running=FALSE - Schritt.
- Der genaue Code 7 wird überprüft; Um die Bewegung zu bestätigen, vergleichen Sie X/Y vorher und nachher.

### Unterscheiden Sie Rotation von Translation

```vb
# Unterscheiden Sie Rotation von Translation
#
# Fordert einen einzelnen Schritt/eine einzelne Drehung an und wartet, wenn ein Schritt gesendet wurde, auf die Serverbestätigung.
#
# Integer: 7 – der Schritt wird bestätigt oder es wird nur eine Drehung ausgeführt; 5 – der Server hat den Schritt abgelehnt; 4 —
# Zeitüberschreitung bei der Bestätigung (bis zu 10000 ms); 3 – Schritt vom Client blockiert; 2 – Warteschlange
# überfüllt; 0 – allgemeiner Fehler, Abschaltung oder unzureichende Ausdauer. Dies ist nicht true/false:
# Beispielsweise bedeutet ein Code 5 ungleich Null einen Fehler.

SUB Main()
    # Direction=0 - N. Die Koordinaten werden vor und nach dem Anruf gelesen.
    # Beim Drehen oder Ausfallen ist eine konstante Position möglich, daher ist result separat erforderlich.

    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR result = UO.Step(0, FALSE)
    IF UO.GetX() == x AND UO.GetY() == y THEN
        UO.Print('Position unchanged; status=' + STR(result))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Direction=0 - N. Die Koordinaten werden vor und nach dem Anruf gelesen.
- Beim Drehen oder Ausfallen ist eine konstante Position möglich, daher ist result separat erforderlich.

### Behandeln Sie Serverfehler beim Ausführen

```vb
# Behandeln Sie Serverfehler beim Ausführen
#
# Fordert einen einzelnen Schritt/eine einzelne Drehung an und wartet, wenn ein Schritt gesendet wurde, auf die Serverbestätigung.
#
# Integer: 7 – der Schritt wird bestätigt oder es wird nur eine Drehung ausgeführt; 5 – der Server hat den Schritt abgelehnt; 4 —
# Zeitüberschreitung bei der Bestätigung (bis zu 10000 ms); 3 – Schritt vom Client blockiert; 2 – Warteschlange
# überfüllt; 0 – allgemeiner Fehler, Abschaltung oder unzureichende Ausdauer. Dies ist nicht true/false:
# Beispielsweise bedeutet ein Code 5 ungleich Null einen Fehler.

SUB Main()
    # Direction=4 — S, Running=TRUE.
    # Code 5 – Serverfehler. WAIT=250 ms gibt eine Skriptpause an und garantiert nicht, dass das nächste
    # der Versuch wird erfolgreich sein.

    VAR result = UO.Step(4, TRUE)
    IF result == 5 THEN
        UO.Print('Server denied the step')
        WAIT(250)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Direction=4 — S, Running=TRUE.
- Code 5 – Serverfehler. WAIT=250 ms pausiert das Skript und garantiert nicht, dass der nächste Versuch erfolgreich ist.

## Normale Bewegungsgeschwindigkeit

Mindestabstand zwischen Schritten: zu Fuß — Gehen 400 ms, Laufen 200 ms; beritten — Gehen 200 ms, Laufen 100 ms.

Dies sind Client-Grenzen, keine automatisch erkannten Shard-Einstellungen. Server-Geschwindigkeitsmodi und Flug werden gesondert berücksichtigt. Skripttimer können verlangsamen, diese Grenzen aber nicht unterschreiten.

Schritte, Routen, Follow, Maus/Tastatur und Karte teilen die Warteschlange der Figur. Routenwechsel, Drehung oder serverseitige Positionskorrektur löschen die verbleibende Pause nach einer Schrittanfrage nicht. Nach einer Verzögerung werden keine beschleunigten Schritte nachgeholt. Bestätigungen, Hindernisse und schlechte Verbindung können die Bewegung verlangsamen.

---

[ru](API-UO-Step) · [en](API-UO-Step-en) · [uk](API-UO-Step-uk) · [de](API-UO-Step-de) · [fr](API-UO-Step-fr) · [it](API-UO-Step-it) · [es](API-UO-Step-es) · [zh-tw](API-UO-Step-zh-tw) · [ja](API-UO-Step-ja) · [ko](API-UO-Step-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
