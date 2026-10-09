# UO.TicksDead

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest oder markiert zum ersten Mal einen bemerkten Todesfall.

## Genaue Syntax

```text
UO.TicksDead() -> Integer
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer – UO.Timer in Zehntelsekunden vom Start von runtime, ursprünglich 0. Nicht die Anzahl der Todesfälle und nicht die Dauer des Todes.

## Verhalten

- Bei jedem Aufruf, wenn bridge.Dead()!=0 und ticksDead==0, wird Timer() gespeichert. Andernfalls wird das vorherige ticksDead zurückgegeben. Nach der Wiederbelebung wird das Feld durch diese Methode nicht zurückgesetzt.
- Dies ist der Zeitstempel des ersten TicksDead-Aufrufs zum Zeitpunkt des beobachteten Todes, nicht der genaue Zeitpunkt des Serverereignisses. In der ersten Zehntelsekunde kann der Wert von 0 zurückgesetzt werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. TicksDead

Liest oder markiert zum ersten Mal einen bemerkten Todesfall.

Bei jedem Aufruf, wenn bridge.Dead()!=0 und ticksDead==0, wird Timer() gespeichert. Andernfalls wird das vorherige ticksDead zurückgegeben. Nach der Wiederbelebung wird das Feld durch diese Methode nicht zurückgesetzt.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `TicksDead`.

#### 2. Timer

Bei jedem Aufruf, wenn bridge.Dead()!=0 und ticksDead==0, wird Timer() gespeichert. Andernfalls wird das vorherige ticksDead zurückgegeben. Nach der Wiederbelebung wird das Feld durch diese Methode nicht zurückgesetzt.

Integer – UO.Timer in Zehntelsekunden vom Start von runtime, ursprünglich 0. Nicht die Anzahl der Todesfälle und nicht die Dauer des Todes.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Timer`.

Dies ist der Zeitstempel des ersten TicksDead-Aufrufs zum Zeitpunkt des beobachteten Todes, nicht der genaue Zeitpunkt des Serverereignisses. In der ersten Zehntelsekunde kann der Wert von 0 zurückgesetzt werden.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Liest oder markiert zum ersten Mal einen bemerkten Todesfall.
#
# Integer – UO.Timer in Zehntelsekunden vom Start von runtime, ursprünglich 0. Nicht die Zahl der Todesfälle und nicht
# Dauer des Todes.

Sub Main()
    # Liest oder markiert zum ersten Mal einen bemerkten Todesfall.

    # Liest oder markiert zum ersten Mal einen bemerkten Todesfall.
    UO.Print(UO.TicksDead())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest oder markiert zum ersten Mal einen bemerkten Todesfall.

### Explizite Option

```vb
# Explizite Option
#
# Liest oder markiert zum ersten Mal einen bemerkten Todesfall.
#
# Integer – UO.Timer in Zehntelsekunden vom Start von runtime, ursprünglich 0. Nicht die Zahl der Todesfälle und nicht
# Dauer des Todes.

Sub Main()
    # Bei jedem Aufruf, wenn bridge.Dead()!=0 und ticksDead==0, wird Timer() gespeichert. Ansonsten kehrt zurück
    # ehemals ticksDead. Nach der Wiederbelebung wird das Feld durch diese Methode nicht zurückgesetzt.

    # Bei jedem Aufruf, wenn bridge.Dead()!=0 und ticksDead==0, wird Timer() gespeichert. Andernfalls wird das vorherige ticksDead zurückgegeben. Nach der Wiederbelebung wird das Feld durch diese Methode nicht zurückgesetzt.
    If UO.IsDead() Then
        Dim stamp = UO.TicksDead()
        UO.Print(UO.Timer() - stamp)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bei jedem Aufruf, wenn bridge.Dead()!=0 und ticksDead==0, wird Timer() gespeichert. Andernfalls wird das vorherige ticksDead zurückgegeben. Nach der Wiederbelebung wird das Feld durch diese Methode nicht zurückgesetzt.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Liest oder markiert zum ersten Mal einen bemerkten Todesfall.
#
# Integer – UO.Timer in Zehntelsekunden vom Start von runtime, ursprünglich 0. Nicht die Zahl der Todesfälle und nicht
# Dauer des Todes.

Sub Main()
    # Dies ist die Markierung des ersten Aufrufs von TicksDead zum Zeitpunkt des beobachteten Todes, nicht die genaue Zeit des Servers
    # Ereignisse. In der ersten Zehntelsekunde kann der Wert von 0 zurückgesetzt werden.

    # Dies ist der Zeitstempel des ersten TicksDead-Aufrufs zum Zeitpunkt des beobachteten Todes, nicht der genaue Zeitpunkt des Serverereignisses. In der ersten Zehntelsekunde kann der Wert von 0 zurückgesetzt werden.
    Dim before = UO.TicksDead()
    UO.Wait(500)
    UO.Print(before = UO.TicksDead())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Dies ist der Zeitstempel des ersten TicksDead-Aufrufs zum Zeitpunkt des beobachteten Todes, nicht der genaue Zeitpunkt des Serverereignisses. In der ersten Zehntelsekunde kann der Wert von 0 zurückgesetzt werden.

---

[ru](API-UO-TicksDead) · [en](API-UO-TicksDead-en) · [uk](API-UO-TicksDead-uk) · [de](API-UO-TicksDead-de) · [fr](API-UO-TicksDead-fr) · [it](API-UO-TicksDead-it) · [es](API-UO-TicksDead-es) · [zh-tw](API-UO-TicksDead-zh-tw) · [ja](API-UO-TicksDead-ja) · [ko](API-UO-TicksDead-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
