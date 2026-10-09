# UO.StepQ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert einen Schritt durch die Warteschlange an; Das zusätzliche Formular wartet möglicherweise darauf, dass die Warteschlange frei wird und bestätigt wird.

## Genaue Syntax

```text
UO.StepQ(direction:Any, run:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any, waitForAck:Any) -> Integer
```

## Parameter

- `direction` — Richtung 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Die Implementierung wendet ein bitweises &7; Verwenden Sie aus Gründen der Übersichtlichkeit 0..7.
- `run` — TRUE/1 – Anforderung ausführen, FALSE/0 – Schritt. Es bestehen weiterhin Verzögerungen bei der Serverbewegung. Es ist kein Geschwindigkeitsmultiplikator.
- `timeout` — Optionale Wartezeit in der Warteschlange in ms. 0/negativ wartet nicht auf die Veröffentlichung; mit waitForAck=TRUE und timeout=0 wird eine Bestätigung vor 10000 ms erwartet. Ist der Wert positiv, erhält das Warten auf die Bestätigung einen separaten Zeitraum gleicher Dauer.
- `queue` — Optionales Flag, Standard TRUE. FALSE sendet forcePacket, wenn ein Schritt angefordert wird; setzt Servereinschränkungen nicht außer Kraft und löscht nicht die angesammelte Warteschlange.
- `waitForAck` — FALSE/absence – das Ergebnis der Anweisung sofort zurückgeben. TRUE – Warten auf Bestätigung/Ablehnung für den gesendeten Schritt.

## Rückgabewert

Integer ohne waitForAck: 0..255 - sequence der gesendeten Anfrage, einschließlich gültigem 0; 256 – nur drehen; -2 – Hindernis auf dem Client; -1 – Allgemeiner Fehler/volle Warteschlange/Herunterfahren/Ausdauer. Mit waitForAck=TRUE: 7 – Bestätigung, 5 – Serverausfall, 4 – Timeout; -1/-2/256 behalten die bisherige Bedeutung. Die Nummer 7 im Formular ohne Wartezeit lautet sequence, keine Bestätigung. Die Überprüfung von IF result ist nicht ausreichend.

## Verhalten

- Ein Team kann den Charakter zuerst rotieren; Dies bedeutet nicht unbedingt, dass man zum nächsten Feld übergehen muss.
- Berücksichtigt werden moveCheckStamina, moveExitOnDisconnect und moveOpenDoor. Serververbot und lokales Verbot sind unterschiedlich.
- Wiederholen Sie den Befehl nicht in einer Schleife, ohne das Ergebnis zu analysieren und WAIT: Die Bewegungswarteschlange und die Servergeschwindigkeit sind begrenzt.
- Ohne zu warten, bestätigt der Befehl die Positionsänderung nicht. LastStepQUsedDoor zeigt einen Versuch, die Tür zu öffnen, nicht das Ergebnis des Schrittes.
- QueueStep prüft Spieler, Verbindung, Richtung, Warteschlange, Schrittrate und lokale Durchgängigkeit im Spielthread. Jeder Aufruf speichert Confirm-/Deny-Generationen seiner sequence und Walker vor Player.Walk und liefert danach Result mit diesem Snapshot. Step und wartendes StepControlled vergleichen nur dieses eigene Paar statt gemeinsamer Felder eines anderen Auftrags; Spieler-/Walker-Wechsel beendet das Warten mit allgemeinem Fehler. Die Bestätigung eines anderen Befehls bestätigt diesen Schritt nicht. Drehen ohne Bewegung bleibt ein eigener Fall.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. Register

Fordert einen Schritt durch die Warteschlange an; Das zusätzliche Formular wartet möglicherweise darauf, dass die Warteschlange frei wird und bestätigt wird.

Eingetragene Formulare:
```text
UO.StepQ(direction:Any, run:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any, waitForAck:Any) -> Integer
```

Ein Team kann den Charakter zuerst rotieren; Dies bedeutet nicht unbedingt, dass man auf das nächste Feld wechselt.

Getestetes Fragment C#:
```csharp
                string[] names = { "direction", "run", "timeout", "queue", "waitForAck" };
                metadata.Add(new NativeSubrutineDefinition("UO.StepQ", capturedArity,
                    values => new InjectionValue(CompactStepQ(values)),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactStepQ", names, capturedArity,
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Register`.

#### 2. QueueStep

QueueStep prüft Spieler, Verbindung, Richtung, Warteschlange, Schrittrate und lokale Durchgängigkeit im Spielthread. Jeder Aufruf speichert Confirm-/Deny-Generationen seiner sequence und Walker vor Player.Walk und liefert danach Result mit diesem Snapshot. Step und wartendes StepControlled vergleichen nur dieses eigene Paar statt gemeinsamer Felder eines anderen Auftrags; Spieler-/Walker-Wechsel beendet das Warten mit allgemeinem Fehler. Die Bestätigung eines anderen Befehls bestätigt diesen Schritt nicht. Drehen ohne Bewegung bleibt ein eigener Fall.

```text
(Result, ConfirmGeneration, DenyGeneration, Walker)
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `QueueStep`.

#### 3. StepControlled

QueueStep prüft Spieler, Verbindung, Richtung, Warteschlange, Schrittrate und lokale Durchgängigkeit im Spielthread. Jeder Aufruf speichert Confirm-/Deny-Generationen seiner sequence und Walker vor Player.Walk und liefert danach Result mit diesem Snapshot. Step und wartendes StepControlled vergleichen nur dieses eigene Paar statt gemeinsamer Felder eines anderen Auftrags; Spieler-/Walker-Wechsel beendet das Warten mit allgemeinem Fehler. Die Bestätigung eines anderen Befehls bestätigt diesen Schritt nicht. Drehen ohne Bewegung bleibt ein eigener Fall.

```text
sequence: 0..255; turn: 256; error: -1/-2; waitForAck: 7/5/4
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `StepControlled`.

Integer ohne waitForAck: 0..255 - sequence der gesendeten Anfrage, einschließlich gültigem 0; 256 – nur drehen; -2 – Hindernis auf dem Client; -1 – Allgemeiner Fehler/volle Warteschlange/Herunterfahren/Ausdauer. Mit waitForAck=TRUE: 7 – Bestätigung, 5 – Serverausfall, 4 – Timeout; -1/-2/256 behalten die bisherige Bedeutung. Die Nummer 7 im Formular ohne Wartezeit lautet sequence, keine Bestätigung. Die Überprüfung von IF result ist nicht ausreichend.


## Beispiele

### Holen Sie sich sequence, ohne zu warten

```vb
# Holen Sie sich sequence, ohne zu warten
#
# Fordert einen Schritt durch die Warteschlange an; Das zusätzliche Formular kann warten, bis die Warteschlange frei wird und
# Bestätigung.
#
# Integer ohne waitForAck: 0..255 - sequence der gesendeten Anfrage, einschließlich gültigem 0; 256 —
# nur drehen; -2 – Hindernis auf dem Client; -1 – allgemeiner Fehler/vollständig
# Warteschlange/Schnitt/Ausdauer. Mit waitForAck=TRUE: 7 - Bestätigung, 5 - Serverausfall, 4 -
# Auszeit; -1/-2/256 behalten die bisherige Bedeutung. Die Nummer 7 im Formular ohne Wartezeit lautet sequence, nicht
# Bestätigung. Die Überprüfung von IF result ist nicht ausreichend.

SUB Main()
    # direction=2 - E, run=FALSE. Zwei Argumente bedeuten normale Einstellung ohne Wartezeit
    # Bestätigung.
    # sequence=0 ist ein akzeptabler Staging-Erfolg; sequence=256 bedeutet drehen.

    VAR sequence = UO.StepQ(2, FALSE)
    IF sequence >= 0 AND sequence <= 255 THEN
        UO.Print('Queued sequence: ' + STR(sequence))
    ELSE
        UO.Print('Queue status: ' + STR(sequence))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- direction=2 - E, run=FALSE. Zwei Argumente bedeuten normale Einstellung, ohne auf Bestätigung zu warten.
- sequence=0 ist ein akzeptabler Staging-Erfolg; sequence=256 bedeutet drehen.

### Warten Sie auf die Bestätigung

```vb
# Warten Sie auf die Bestätigung
#
# Fordert einen Schritt durch die Warteschlange an; Das zusätzliche Formular kann warten, bis die Warteschlange frei wird und
# Bestätigung.
#
# Integer ohne waitForAck: 0..255 - sequence der gesendeten Anfrage, einschließlich gültigem 0; 256 —
# nur drehen; -2 – Hindernis auf dem Client; -1 – allgemeiner Fehler/vollständig
# Warteschlange/Schnitt/Ausdauer. Mit waitForAck=TRUE: 7 - Bestätigung, 5 - Serverausfall, 4 -
# Auszeit; -1/-2/256 behalten die bisherige Bedeutung. Die Nummer 7 im Formular ohne Wartezeit lautet sequence, nicht
# Bestätigung. Die Überprüfung von IF result ist nicht ausreichend.

SUB Main()
    # direction=4 - S, run=TRUE, timeout=1500 ms. queue=TRUE, waitForAck=TRUE.
    # Das Warten auf einen Sitzplatz und die anschließende Bestätigung können bis zu zwei 1500-ms-Intervalle dauern. 256 erfordert
    # separate Abrechnung der Rotation.

    VAR status = UO.StepQ(4, TRUE, 1500, TRUE, TRUE)
    IF status == 7 THEN
        UO.Print('Server confirmed')
    ELSE
        UO.Print('Step status: ' + STR(status))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- direction=4 - S, run=TRUE, timeout=1500 ms. queue=TRUE, waitForAck=TRUE.
- Das Warten auf einen Sitzplatz und die anschließende Bestätigung können bis zu zwei 1500-ms-Intervalle dauern. 256 erfordert eine gesonderte Betrachtung der Rotation.

### Behandeln Sie die örtliche Wand separat

```vb
# Behandeln Sie die örtliche Wand separat
#
# Fordert einen Schritt durch die Warteschlange an; Das zusätzliche Formular kann warten, bis die Warteschlange frei wird und
# Bestätigung.
#
# Integer ohne waitForAck: 0..255 - sequence der gesendeten Anfrage, einschließlich gültigem 0; 256 —
# nur drehen; -2 – Hindernis auf dem Client; -1 – allgemeiner Fehler/vollständig
# Warteschlange/Schnitt/Ausdauer. Mit waitForAck=TRUE: 7 - Bestätigung, 5 - Serverausfall, 4 -
# Auszeit; -1/-2/256 behalten die bisherige Bedeutung. Die Nummer 7 im Formular ohne Wartezeit lautet sequence, nicht
# Bestätigung. Die Überprüfung von IF result ist nicht ausreichend.

SUB Main()
    # direction=6 - W, run=FALSE; timeout=0 wartet nicht in der Schlange; queue=FALSE fordert forcePacket an,
    # waitForAck=FALSE.
    # ForcePacket berechtigt nicht, durch die Wand zu gehen. Berechnen Sie für -2 stattdessen eine andere Route
    # erneutes Senden an dieselbe Zelle.

    VAR status = UO.StepQ(6, FALSE, 0, FALSE, FALSE)
    IF status == -2 THEN
        UO.Print('Local obstacle; calculate another route')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- direction=6 - W, run=FALSE; timeout=0 wartet nicht in der Schlange; queue=FALSE fordert forcePacket, waitForAck=FALSE an.
- ForcePacket berechtigt nicht, durch die Wand zu gehen. Berechnen Sie mit -2 eine andere Route, anstatt sie erneut an dasselbe Feld zu senden.

## Normale Bewegungsgeschwindigkeit

Mindestabstand zwischen Schritten: zu Fuß — Gehen 400 ms, Laufen 200 ms; beritten — Gehen 200 ms, Laufen 100 ms.

Dies sind Client-Grenzen, keine automatisch erkannten Shard-Einstellungen. Server-Geschwindigkeitsmodi und Flug werden gesondert berücksichtigt. Skripttimer können verlangsamen, diese Grenzen aber nicht unterschreiten.

Schritte, Routen, Follow, Maus/Tastatur und Karte teilen die Warteschlange der Figur. Routenwechsel, Drehung oder serverseitige Positionskorrektur löschen die verbleibende Pause nach einer Schrittanfrage nicht. Nach einer Verzögerung werden keine beschleunigten Schritte nachgeholt. Bestätigungen, Hindernisse und schlechte Verbindung können die Bewegung verlangsamen.

---

[ru](API-UO-StepQ) · [en](API-UO-StepQ-en) · [uk](API-UO-StepQ-uk) · [de](API-UO-StepQ-de) · [fr](API-UO-StepQ-fr) · [it](API-UO-StepQ-it) · [es](API-UO-StepQ-es) · [zh-tw](API-UO-StepQ-zh-tw) · [ja](API-UO-StepQ-ja) · [ko](API-UO-StepQ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
