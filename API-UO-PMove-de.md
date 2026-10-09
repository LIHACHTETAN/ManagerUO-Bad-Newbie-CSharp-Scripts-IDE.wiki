# UO.PMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Kompatibler Bewegungsbefehl zu X/Y über separate Tastenschritte mit einer Begrenzung von 30 Sekunden.

## Genaue Syntax

```text
UO.PMove(targetX:Integer, targetY:Integer) -> Unit
UO.PMove(x:Integer, y:Integer, z:Integer) -> Unit
```

## Parameter

- `targetX` — Zielwelt X.
- `x` — Zielwelt X.
- `targetY` — Zielwelt Y.
- `y` — Zielwelt Y.
- `z` — Das dritte kompatible Argument wird akzeptiert, aber ignoriert. Zur Höhenkontrolle verwenden Sie MoveXYZ.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht true/false und nicht die Anzahl der Schritte.

## Verhalten

- Dies ist eine einfache Bewegung in Richtung des Ziels mit einer 75 ms-Pause zwischen den Versuchen, ohne eine vollständige Suche nach einem Umweg. Für neue Szenarien mit Hindernissen verwenden Sie NewMoveXY.
- Wenn der genaue Wert X/Y nicht innerhalb von 30 Sekunden erreicht wird, wird eine Meldung angezeigt. Aus dem Ergebnis Unit lässt sich kein Erfolg ableiten; Koordinaten vergleichen.
- MoveOff deaktiviert die wichtigsten Schritte dieses Befehls, MoveOn aktiviert ihn wieder. PMove kann bei ausgeschaltetem Uhrwerk noch bis zum Limit warten.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. PMove

Kompatibler Bewegungsbefehl zu X/Y über separate Tastenschritte mit einer Begrenzung von 30 Sekunden.

Eingetragene Formulare:
```text
UO.PMove(targetX:Integer, targetY:Integer) -> Unit
UO.PMove(x:Integer, y:Integer, z:Integer) -> Unit
```

Dies ist eine einfache Bewegung in Richtung des Ziels mit einer Pause von 75 ms zwischen den Versuchen, ohne eine umfassende Suche nach einem Umweg. Für neue Szenarien mit Hindernissen verwenden Sie NewMoveXY.

Getestetes Fragment C#:
```csharp
public void PMove(int x, int y, int z) => PMove(x, y);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `PMove`.

#### 2. PMove

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Wenn der genaue X/Y nicht innerhalb von 30 Sekunden erreicht wird, wird eine Meldung angezeigt. Aus dem Ergebnis Unit lässt sich kein Erfolg ableiten; Koordinaten vergleichen.

Getestetes Fragment C#:
```csharp
public void PMove(int targetX, int targetY)
        {
            var currentX = GetX();
            var currentY = GetY();
            var timeout = timeSource.Now.AddSeconds(30);

            while ((targetX != currentX || targetY != currentY) && timeSource.Now < timeout)
            {
                var direction = GetDirection(currentX, currentY, targetX, targetY);
                var key = GetKey(direction);

                bridge.MakeStepByKey(key);
                bridge.Wait(75);

                currentX = GetX();
                currentY = GetY();
            }

            if (targetX != currentX || targetY != currentY)
                SystemMessage("PMove stopped: destination was not reached in 30 seconds.");
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `PMove`.

#### 3. MakeStepByKey

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

MoveOff deaktiviert die wichtigsten Schritte dieses Befehls, MoveOn aktiviert ihn wieder. PMove kann bei ausgeschaltetem Uhrwerk noch bis zum Limit warten.

Getestetes Fragment C#:
```csharp
public void MakeStepByKey(int key)
        {
            if (!State.MoveEnabled)
            {
                return;
            }

            Direction? direction = key switch
            {
                33 => (Direction)0,
                39 => (Direction)1,
                34 => (Direction)2,
                40 => (Direction)3,
                35 => (Direction)4,
                37 => (Direction)5,
                36 => (Direction)6,
                38 => (Direction)7,
                >= 0 and <= 7 => (Direction)key,
                _ => null
            };
            if (direction.HasValue)
            {
                Invoke(() =>
                {
                    _manager.StopFollowing();
                    _world.Player?.Walk(direction.Value, false);
                });
            }
        }
        private const int STEP_QUEUE_GENERAL_ERROR = -1;
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `MakeStepByKey`.

#### 4. Wait

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

MoveOff deaktiviert die wichtigsten Schritte dieses Befehls, MoveOn aktiviert ihn wieder. PMove kann bei ausgeschaltetem Uhrwerk noch bis zum Limit warten.

Getestetes Fragment C#:
```csharp
public void Wait(int ms)
        {
            if (ms <= 0)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                return;
            }

            if (_cancellationToken.WaitHandle.WaitOne(ms))
            {
                _cancellationToken.ThrowIfCancellationRequested();
            }
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Wait`.

Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht true/false und nicht die Anzahl der Schritte.


## Beispiele

### Passieren Sie den nächsten Platz

```vb
# Passieren Sie den nächsten Platz
#
# Kompatibler Bewegungsbefehl zu X/Y über separate Tastenschritte mit einer Begrenzung von 30 Sekunden.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht true/false und keine Zahl
# Schritte.

SUB Main()
    # x/y legt das Ziel fest. MoveOn ermöglicht Tastaturschritte.
    # PMove gibt keine Zahl zurück: Die Position wird separat gelesen.

    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    UO.MoveOn()
    UO.PMove(x, y)
    UO.Print('X=' + STR(UO.GetX()))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- x/y legt das Ziel fest. MoveOn ermöglicht Tastaturschritte.
- PMove gibt keine Zahl zurück: Die Position wird separat gelesen.

### Überprüfen Sie das Ergebnis anhand der Koordinaten

```vb
# Überprüfen Sie das Ergebnis anhand der Koordinaten
#
# Kompatibler Bewegungsbefehl zu X/Y über separate Tastenschritte mit einer Begrenzung von 30 Sekunden.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht true/false und keine Zahl
# Schritte.

SUB Main()
    # Ersetzen Sie 1445/1690 durch Ihren zugänglichen Punkt.
    # Die Prüfung vergleicht beide Koordinaten; Unit passt nicht zu IF UO.PMove(...).

    VAR x = 1445
    VAR y = 1690
    UO.PMove(x, y)
    IF UO.GetX() == x AND UO.GetY() == y THEN
        UO.Print('Exact XY reached')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Ersetzen Sie 1445/1690 durch Ihren zugänglichen Punkt.
- Die Prüfung vergleicht beide Koordinaten; Unit passt nicht zu IF UO.PMove(...).

### Kompatible Form mit drittem Argument

```vb
# Kompatible Form mit drittem Argument
#
# Kompatibler Bewegungsbefehl zu X/Y über separate Tastenschritte mit einer Begrenzung von 30 Sekunden.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Dies ist nicht true/false und keine Zahl
# Schritte.

SUB Main()
    # X/Y stimmen mit den aktuellen überein, es besteht also keine Notwendigkeit, hinzugehen.
    # z=20 wird ignoriert und nicht in die oberste Etage gehoben. Dazu benötigen Sie MoveXYZ mit einer echten Spitze
    # Treppen.

    UO.PMove(UO.GetX(), UO.GetY(), 20)
    UO.Print('Actual Z=' + STR(UO.GetZ()))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- X/Y stimmen mit den aktuellen überein, es besteht also keine Notwendigkeit, hinzugehen.
- z=20 wird ignoriert und nicht in die oberste Etage gehoben. Dafür benötigen Sie MoveXYZ mit einem echten Leiterpunkt.

## Normale Bewegungsgeschwindigkeit

Mindestabstand zwischen Schritten: zu Fuß — Gehen 400 ms, Laufen 200 ms; beritten — Gehen 200 ms, Laufen 100 ms.

Dies sind Client-Grenzen, keine automatisch erkannten Shard-Einstellungen. Server-Geschwindigkeitsmodi und Flug werden gesondert berücksichtigt. Skripttimer können verlangsamen, diese Grenzen aber nicht unterschreiten.

Schritte, Routen, Follow, Maus/Tastatur und Karte teilen die Warteschlange der Figur. Routenwechsel, Drehung oder serverseitige Positionskorrektur löschen die verbleibende Pause nach einer Schrittanfrage nicht. Nach einer Verzögerung werden keine beschleunigten Schritte nachgeholt. Bestätigungen, Hindernisse und schlechte Verbindung können die Bewegung verlangsamen.

---

[ru](API-UO-PMove) · [en](API-UO-PMove-en) · [uk](API-UO-PMove-uk) · [de](API-UO-PMove-de) · [fr](API-UO-PMove-fr) · [it](API-UO-PMove-it) · [es](API-UO-PMove-es) · [zh-tw](API-UO-PMove-zh-tw) · [ja](API-UO-PMove-ja) · [ko](API-UO-PMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
