# UO.TicksUse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest die gespeicherte Marke TicksUse.

## Genaue Syntax

```text
UO.TicksUse() -> Integer
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer – markiert UO.Timer in Zehntelsekunden nach dem Start von runtime. 0 – die Marke wurde noch nicht gesetzt oder das Ereignis trat in der ersten Zehntelsekunde auf; es handelt sich nicht um Millisekunden oder Kalenderzeit.

## Verhalten

- Gibt das Feld ticksUse zurück. Es wird von UseObject aktualisiert; Es handelt sich nicht um eine automatische Überwachung aller manuellen/Serveraktivitäten. Der Befehl selbst ändert die Markierung nicht.
- UO.Timer() – die Marke berechnet das Alter in Zehntelsekunden. Es werden keine Markierungen zwischen verschiedenen runtime verglichen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. TicksUse

Liest die gespeicherte Marke TicksUse.

Gibt das Feld ticksUse zurück. Es wird von UseObject aktualisiert; Es handelt sich nicht um eine automatische Überwachung aller manuellen/Serveraktivitäten. Der Befehl selbst ändert die Markierung nicht.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `TicksUse`.

#### 2. Timer

Gibt das Feld ticksUse zurück. Es wird von UseObject aktualisiert; Es handelt sich nicht um eine automatische Überwachung aller manuellen/Serveraktivitäten. Der Befehl selbst ändert die Markierung nicht.

Integer – markiert UO.Timer in Zehntelsekunden nach dem Start von runtime. 0 – die Marke wurde noch nicht gesetzt oder das Ereignis trat in der ersten Zehntelsekunde auf; es handelt sich nicht um Millisekunden oder Kalenderzeit.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Timer`.

UO.Timer() – die Marke berechnet das Alter in Zehntelsekunden. Es werden keine Markierungen zwischen verschiedenen runtime verglichen.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Liest die gespeicherte Marke TicksUse.
#
# Integer – markiert UO.Timer in Zehntelsekunden nach dem Start von runtime. 0 – noch nicht markiert
# eingestellt oder das Ereignis ist in der ersten Zehntelsekunde eingetreten; Dies sind keine Millisekunden und kein Kalender
# Zeit.

Sub Main()
    # Liest die gespeicherte Marke TicksUse.

    # Liest die gespeicherte Marke TicksUse.
    Dim stamp = UO.TicksUse()
    UO.Print(stamp)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest die gespeicherte Marke TicksUse.

### Explizite Option

```vb
# Explizite Option
#
# Liest die gespeicherte Marke TicksUse.
#
# Integer – markiert UO.Timer in Zehntelsekunden nach dem Start von runtime. 0 – noch nicht markiert
# eingestellt oder das Ereignis ist in der ersten Zehntelsekunde eingetreten; Dies sind keine Millisekunden und kein Kalender
# Zeit.

Sub Main()
    # Gibt das Feld ticksUse zurück. Es wird von UseObject aktualisiert; Es handelt sich nicht um eine automatische Überwachung aller
    # manuelle/Server-Aktionen. Der Befehl selbst ändert die Markierung nicht.

    # Gibt das Feld ticksUse zurück. Es wird von UseObject aktualisiert; Es handelt sich nicht um eine automatische Überwachung aller manuellen/Serveraktivitäten. Der Befehl selbst ändert die Markierung nicht.
    Dim stamp = UO.TicksUse()
    Dim ageTenths = UO.Timer() - stamp
    UO.Print(ageTenths)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Gibt das Feld ticksUse zurück. Es wird von UseObject aktualisiert; Es handelt sich nicht um eine automatische Überwachung aller manuellen/Serveraktivitäten. Der Befehl selbst ändert die Markierung nicht.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Liest die gespeicherte Marke TicksUse.
#
# Integer – markiert UO.Timer in Zehntelsekunden nach dem Start von runtime. 0 – noch nicht markiert
# eingestellt oder das Ereignis ist in der ersten Zehntelsekunde eingetreten; Dies sind keine Millisekunden und kein Kalender
# Zeit.

Sub Main()
    # UO.Timer() – die Marke berechnet das Alter in Zehntelsekunden. Es gibt keine Markierungen zwischen verschiedenen runtime
    # werden verglichen.

    # UO.Timer() – die Marke berechnet das Alter in Zehntelsekunden. Es werden keine Markierungen zwischen verschiedenen runtime verglichen.
    Dim before = UO.TicksUse()
    UO.Wait(250)
    Dim after = UO.TicksUse()
    UO.Print(before = after)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- UO.Timer() – die Marke berechnet das Alter in Zehntelsekunden. Es werden keine Markierungen zwischen verschiedenen runtime verglichen.

---

[ru](API-UO-TicksUse) · [en](API-UO-TicksUse-en) · [uk](API-UO-TicksUse-uk) · [de](API-UO-TicksUse-de) · [fr](API-UO-TicksUse-fr) · [it](API-UO-TicksUse-it) · [es](API-UO-TicksUse-es) · [zh-tw](API-UO-TicksUse-zh-tw) · [ja](API-UO-TicksUse-ja) · [ko](API-UO-TicksUse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
