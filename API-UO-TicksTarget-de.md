# UO.TicksTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest den letzten Bereitstellungszeitstempel des Ziels über WaitTargetObject/WaitTargetTile und deren aufrufende Shells.

## Genaue Syntax

```text
UO.TicksTarget() -> Integer
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer – der Wert von UO.Timer zum Zeitpunkt der Vorbereitung, in Zehntelsekunden ab dem Start von runtime. Vor der ersten derartigen Vorbereitung - 0. Dies ist eine Markierung, keine Wartedauer, keine Millisekunde und kein ID-Ziel.

## Verhalten

- Sofort TargetToObject/TargetToTile/TargetToXYZ bereitet die Warteschlange nicht vor und aktualisiert diese Markierung nicht.
- Einige Suchbefehle geben die Antwort direkt über bridge ein. TicksTarget ist nicht die universelle Zeit jeglicher Änderung target.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. TicksTarget

Liest den letzten Bereitstellungszeitstempel des Ziels über WaitTargetObject/WaitTargetTile und deren aufrufende Shells.

Eingetragene Formulare:
```text
UO.TicksTarget() -> Integer
```

Sofort TargetToObject/TargetToTile/TargetToXYZ bereitet die Warteschlange nicht vor und aktualisiert diese Markierung nicht.

Getestetes Fragment C#:
```csharp
public int TicksTarget() => ticksTarget;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `TicksTarget`.

Integer – der Wert von UO.Timer zum Zeitpunkt der Vorbereitung, in Zehntelsekunden ab dem Start von runtime. Vor der ersten derartigen Vorbereitung - 0. Dies ist eine Markierung, keine Wartedauer, keine Millisekunde und kein ID-Ziel.


## Beispiele

### Erinnern Sie sich an den Moment der Vorbereitung

```vb
# Erinnern Sie sich an den Moment der Vorbereitung
#
# Liest den Zeitstempel der letzten Vorbereitung des Ziels über WaitTargetObject/WaitTargetTile und deren
# Muscheln aufrufen.
#
# Integer – der Wert von UO.Timer zum Zeitpunkt der Vorbereitung, in Zehntelsekunden ab dem Start von runtime.
# Vor der ersten derartigen Vorbereitung - 0. Dies ist eine Markierung, kein Timeout, keine Millisekunden und kein ID
# Ziele.

SUB Main()
    # Es gibt keine Argumente; WaitTargetSelf aktualisiert die Höhe.
    # stamp wird in Zehntelsekunden gemessen.

    UO.WaitTargetSelf()
    VAR stamp = UO.TicksTarget()
    UO.Print(STR(stamp))
    UO.CancelWaitTarget()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Argumente; WaitTargetSelf aktualisiert die Höhe.
- stamp wird in Zehntelsekunden gemessen.

### Berechnen Sie die verstrichene Zeit

```vb
# Berechnen Sie die verstrichene Zeit
#
# Liest den Zeitstempel der letzten Vorbereitung des Ziels über WaitTargetObject/WaitTargetTile und deren
# Muscheln aufrufen.
#
# Integer – der Wert von UO.Timer zum Zeitpunkt der Vorbereitung, in Zehntelsekunden ab dem Start von runtime.
# Vor der ersten derartigen Vorbereitung - 0. Dies ist eine Markierung, kein Timeout, keine Millisekunden und kein ID
# Ziele.

SUB Main()
    # WAIT=250 Millisekunden.
    # Aufgrund der Diskretion der elapsed-Markierung handelt es sich normalerweise um 2 oder 3 und nicht um 250.

    UO.WaitTargetObject('self')
    WAIT(250)
    VAR elapsed = UO.Timer() - UO.TicksTarget()
    UO.Print('Tenths: ' + STR(elapsed))
    UO.CancelWaitTarget()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- WAIT=250 Millisekunden.
- Aufgrund der Diskretion der elapsed-Markierung handelt es sich normalerweise um 2 oder 3 und nicht um 250.

### Stellen Sie sicher, dass die gleiche Zeit für den numerischen Wert serial gilt

```vb
# Stellen Sie sicher, dass die gleiche Zeit für den numerischen Wert serial gilt
#
# Liest den Zeitstempel der letzten Vorbereitung des Ziels über WaitTargetObject/WaitTargetTile und deren
# Muscheln aufrufen.
#
# Integer – der Wert von UO.Timer zum Zeitpunkt der Vorbereitung, in Zehntelsekunden ab dem Start von runtime.
# Vor der ersten derartigen Vorbereitung - 0. Dies ist eine Markierung, kein Timeout, keine Millisekunden und kein ID
# Ziele.

SUB Main()
    # selfId - Integer serial deines Charakters.
    # Die numerische Form aktualisiert die Markierung wie die Zeichenfolgenform; TicksTarget hat keine Parameter.

    VAR selfId = UO.Hex2Int(UO.GetSerial('self'))
    UO.WaitTargetObject(selfId)
    UO.Print(STR(UO.TicksTarget()))
    UO.CancelWaitTarget()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- selfId - Integer serial deines Charakters.
- Die numerische Form aktualisiert die Markierung wie die Zeichenfolgenform; TicksTarget hat keine Parameter.

---

[ru](API-UO-TicksTarget) · [en](API-UO-TicksTarget-en) · [uk](API-UO-TicksTarget-uk) · [de](API-UO-TicksTarget-de) · [fr](API-UO-TicksTarget-fr) · [it](API-UO-TicksTarget-it) · [es](API-UO-TicksTarget-es) · [zh-tw](API-UO-TicksTarget-zh-tw) · [ja](API-UO-TicksTarget-ja) · [ko](API-UO-TicksTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
