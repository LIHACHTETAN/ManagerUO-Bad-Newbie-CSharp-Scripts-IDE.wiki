# UO.ToggleFly

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Anfragen, den Flug des eigenen Gargoyle umzustellen: von Boden auf Flug, von Flug auf Boden. Dies ist eine Aktion und UO.Flying() überprüft nur den Status. Der Befehl ist vor einer Route nützlich, die einen bestimmten Modus erfordert.

## Genaue Syntax

```text
UO.ToggleFly() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. Dies ist weder TRUE/FALSE noch eine Serverbestätigung. Überprüfen Sie das tatsächliche Ergebnis mit UO.Flying() nach der Verarbeitung der Serverantwort.

## Verhalten

- Die einzige Form ist UO.ToggleFly(), ohne ID, Koordinaten und Parameter TRUE/FALSE. Bezieht sich auf Ihren Charakter; Der Flug eines anderen mobile kann nicht geändert werden.
- Sendet die Anfrage 0xBF mit dem Unterbefehl 0x0032. Der Aufruf selbst überprüft weder Rasse, Protokollversion, Serverberechtigungen noch den aktuellen Modus. Wählen Sie es für Ihr eigenes Gargoyle auf einem Server mit Flugunterstützung.
- Der Server fällt möglicherweise aus und die Statusaktualisierung erfolgt später. Rufen Sie ToggleFly nicht in einer Warteschleife auf: Ein erneuter Aufruf kann den vorherigen Wechsel abbrechen. Senden Sie eine Anfrage und lesen Sie Flying bis zum Timeout.
- Die Höhe von Z und das Flugzeichen sind unterschiedliche Daten. UO.Flying() gibt Integer 1/TRUE oder 0/FALSE zurück; FALSE ist auch möglich, wenn kein Zeichen vorhanden ist oder das alte Protokoll verwendet wird.

### Interne Funktionen: Ausführungssequenz

Die Implementierung dieser Engine wird im Folgenden beschrieben. Interne Methodennamen sind keine zusätzlichen BASIC-Befehle.

#### 1. ExecuteClientApiCompatibility

Zweig togglefly ruft bridge.ToggleFly auf.

Gibt Unit sofort zurück, ohne auf die Modusbestätigung zu warten.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ToggleFly

Über Invoke sendet es den Gamestream weiter.

Weist das neue Flag Flying nicht lokal zu.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ToggleFly`.

#### 3. Send_ToggleGargoyleFlying

Erzeugt das Paket 0xBF / 0x0032.

Annahme und neuer Status werden vom Server bestimmt; API gibt keine Bestätigung zurück.

Исходник проекта: `src/ClassicUO.Client/Network/OutgoingPackets.cs`; функция `Send_ToggleGargoyleFlying`.

EnsureFlight unten ist die vollständige Funktion BASIC: prüft den Anfangsmodus, sendet einen Befehl und wartet für eine begrenzte Zeit auf den Status.


## Beispiele

### Aktivieren Sie ggf. den Flug und überprüfen Sie das Ergebnis

```vb
SUB Main()
    # timeoutMs = 2000; poll interval = 50 ms; at most one toggle request.
    IF EnsureFlight(2000) THEN
        UO.Print("Flight confirmed; ready for the next stage")
    ELSE
        UO.Print("Flight not confirmed; route was not started")
    END IF
END SUB

FUNCTION EnsureFlight(timeoutMs)
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN FALSE
    END IF
    IF UO.Flying() THEN
        RETURN TRUE
    END IF
    UO.ToggleFly()
    VAR waited = 0
    WHILE waited < timeoutMs
        IF NOT UO.Connected() THEN
            RETURN FALSE
        END IF
        IF UO.Flying() THEN
            RETURN TRUE
        END IF
        WAIT(50)
        waited += 50
    WEND
    RETURN UO.Flying()
END FUNCTION
```

**Erläuterung der Parameter und Ausführung:**

- Das Beispiel ist für seinen Gargoyle auf einem flugunterstützenden Server gedacht. EnsureFlight(timeoutMs) gibt 1/TRUE zurück, wenn ein Flug beobachtet wird, andernfalls 0/FALSE. 2000 – Wartelimit in Millisekunden; prüft alle 50 ms. Wenn Sie bereits fliegen, wird ToggleFly nicht aufgerufen. Es wird höchstens eine Anfrage gesendet, dann wird der Antwortstatus überprüft. Skriptpausen/Scheduler-Verzögerungen können die Echtzeit verlängern.

### Fordern Sie das Boarding nur während des Fluges an

```vb
SUB Main()
    # Wir ändern den Modus nicht, wenn der Flug bereits ausgeschaltet ist oder der Charakter fehlt.
    IF UO.Connected() AndAlso UO.Flying() THEN
        UO.ToggleFly()
        VAR checks = 0
        WHILE UO.Connected() AndAlso UO.Flying() AndAlso checks < 40
            WAIT(50)
            checks += 1
        WEND
        IF UO.Connected() AndAlso NOT UO.Flying() THEN
            UO.Print("Landing state observed")
        ELSE
            UO.Print("Landing not confirmed")
        END IF
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Bis 40 auf 50 ms wartet, nur eine Anfrage. Die Connected-Prüfung verhindert, dass das Herunterfahren als erfolgreiche Landung akzeptiert wird. Durch das Anhalten des Skripts kann sich die tatsächliche Zeit verlängern.

### Manueller Schaltbefehl für Hotkey

```vb
SUB Main()
    # Bewusstes toggle: Der Zustand ändert sich in die entgegengesetzte Richtung.
    IF UO.Connected() AndAlso NOT UO.Dead() THEN
        UO.ToggleFly()
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Weisen Sie Main einem Schlüssel für eine Schaltanforderung zu. Dies ist nicht EnsureFlight: Erneutes Drücken während der Fluganforderung für die Landung. Eine Tastenwiederholung oder zwei parallele Skripte können mehrere Anfragen senden; Hier ist kein Limiter verbaut.

---

[ru](API-UO-ToggleFly) · [en](API-UO-ToggleFly-en) · [uk](API-UO-ToggleFly-uk) · [de](API-UO-ToggleFly-de) · [fr](API-UO-ToggleFly-fr) · [it](API-UO-ToggleFly-it) · [es](API-UO-ToggleFly-es) · [zh-tw](API-UO-ToggleFly-zh-tw) · [ja](API-UO-ToggleFly-ja) · [ko](API-UO-ToggleFly-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
