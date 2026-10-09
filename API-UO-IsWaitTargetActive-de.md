# UO.IsWaitTargetActive

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Prüft, ob vorbereitete Antworten in der target-Warteschlange verbleiben.

## Genaue Syntax

```text
UO.IsWaitTargetActive() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer 1 – es liegt ein nicht aufgehobenes verzögertes Ziel eines Objekts, einer Kachel oder eine Aufhebung der nächsten Sicht vor; 0 – Warteschlange ist leer. Es liegt daran, dass der Cursor nicht geöffnet ist. Für den Cursor verwenden Sie TargetPresent/Targeting.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Die gesamte Warteschlange des Clients wird gelesen. Wenn mehrere Prozeduren gleichzeitig laufen, werden die Reaktionen jedes einzelnen berücksichtigt.
- Null bedeutet nur, dass keine Antwort aussteht. Es bestätigt nicht den erfolgreichen Einsatz einer Fertigkeit oder eines Zaubers auf dem Server.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Prüft, ob vorbereitete Antworten in der target-Warteschlange verbleiben.

Eingetragene Formulare:
```text
UO.IsWaitTargetActive() -> Any
```

Die gesamte Warteschlange des Clients wird gelesen. Wenn mehrere Prozeduren gleichzeitig laufen, werden die Reaktionen jedes einzelnen berücksichtigt.

Getestetes Fragment C#:
```csharp
case "iswaittargetactive": return new InjectionValue(Waiting());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. Waiting

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Null bedeutet nur, dass keine Antwort aussteht. Es bestätigt nicht den erfolgreichen Einsatz einer Fertigkeit oder eines Zaubers auf dem Server.

Getestetes Fragment C#:
```csharp
public int Waiting() => bridge.GetWaitTargetQueue().Length > 0 ? 1 : 0;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Waiting`.

#### 3. GetWaitTargetQueue

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Null bedeutet nur, dass keine Antwort aussteht. Es bestätigt nicht den erfolgreichen Einsatz einer Fertigkeit oder eines Zaubers auf dem Server.

Getestetes Fragment C#:
```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetWaitTargetQueue`.

Integer 1 – es liegt ein nicht aufgehobenes verzögertes Ziel eines Objekts, einer Kachel oder eine Aufhebung der nächsten Sicht vor; 0 – Warteschlange ist leer. Es liegt daran, dass der Cursor nicht geöffnet ist. Für den Cursor verwenden Sie TargetPresent/Targeting.


## Beispiele

### Vorbereitung prüfen

```vb
# Vorbereitung prüfen
#
# Prüft, ob vorbereitete Antworten in der target-Warteschlange verbleiben.
#
# Integer 1 – es liegt ein nicht aufgehobenes verzögertes Ziel eines Objekts, einer Kachel oder eine Aufhebung der nächsten Sicht vor; 0
# — Die Warteschlange ist leer. Es liegt daran, dass der Cursor nicht geöffnet ist. für den Cursorgebrauch
# TargetPresent/Targeting.

SUB Main()
    # Nach WaitTargetSelf und vor dem Server target wird 1 erwartet.
    # CancelWaitTarget entfernt die Warteschlange; Die nächste Prüfung ergibt 0.

    UO.WaitTargetSelf()
    UO.Print(STR(UO.IsWaitTargetActive()))
    UO.CancelWaitTarget()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Nach WaitTargetSelf und vor dem Server target wird 1 erwartet.
- CancelWaitTarget entfernt die Warteschlange; Die nächste Prüfung ergibt 0.

### Es muss zwangsläufig auf die ausgegebene Antwort gewartet werden

```vb
# Es muss zwangsläufig auf die ausgegebene Antwort gewartet werden
#
# Prüft, ob vorbereitete Antworten in der target-Warteschlange verbleiben.
#
# Integer 1 – es liegt ein nicht aufgehobenes verzögertes Ziel eines Objekts, einer Kachel oder eine Aufhebung der nächsten Sicht vor; 0
# — Die Warteschlange ist leer. Es liegt daran, dass der Cursor nicht geöffnet ist. für den Cursorgebrauch
# TargetPresent/Targeting.

SUB Main()
    # Die Prüfung hat keine Parameter. WAIT=50 ms, maximale 20-Erwartungen.
    # Bleibt die Antwort bestehen, wird sie abgebrochen. Fügen Sie eine Prüfung für das Ergebnis der Serveraktion hinzu
    # separat.

    VAR attempts = 0
    WHILE UO.IsWaitTargetActive() AND attempts < 20
        WAIT(50)
        attempts = attempts + 1
    WEND
    IF UO.IsWaitTargetActive() THEN
        UO.CancelWaitTarget()
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Prüfung hat keine Parameter. WAIT=50 ms, maximale 20-Erwartungen.
- Bleibt die Antwort bestehen, wird sie abgebrochen. Fügen Sie separat eine Prüfung für das Ergebnis der Serveraktion hinzu.

### Zeigen Sie den Unterschied zwischen einem Feuerstoß und einem Anblick

```vb
# Zeigen Sie den Unterschied zwischen einem Feuerstoß und einem Anblick
#
# Prüft, ob vorbereitete Antworten in der target-Warteschlange verbleiben.
#
# Integer 1 – es liegt ein nicht aufgehobenes verzögertes Ziel eines Objekts, einer Kachel oder eine Aufhebung der nächsten Sicht vor; 0
# — Die Warteschlange ist leer. Es liegt daran, dass der Cursor nicht geöffnet ist. für den Cursorgebrauch
# TargetPresent/Targeting.

SUB Main()
    # Die erste Zeile zeigt die verzögerten Reaktionen, die zweite den Sehzustand.
    # Eine Warteschlange ohne Cursor und ein Cursor ohne Warteschlange sind möglich; diese Werte sind nicht austauschbar.

    UO.Print('Queued: ' + STR(UO.IsWaitTargetActive()))
    UO.Print('Cursor: ' + STR(UO.TargetPresent()))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die erste Zeile zeigt die verzögerten Reaktionen, die zweite den Sehzustand.
- Eine Warteschlange ohne Cursor und ein Cursor ohne Warteschlange sind möglich; diese Werte sind nicht austauschbar.

---

[ru](API-UO-IsWaitTargetActive) · [en](API-UO-IsWaitTargetActive-en) · [uk](API-UO-IsWaitTargetActive-uk) · [de](API-UO-IsWaitTargetActive-de) · [fr](API-UO-IsWaitTargetActive-fr) · [it](API-UO-IsWaitTargetActive-it) · [es](API-UO-IsWaitTargetActive-es) · [zh-tw](API-UO-IsWaitTargetActive-zh-tw) · [ja](API-UO-IsWaitTargetActive-ja) · [ko](API-UO-IsWaitTargetActive-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
