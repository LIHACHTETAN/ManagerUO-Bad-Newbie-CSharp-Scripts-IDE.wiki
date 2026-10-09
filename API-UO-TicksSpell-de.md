# UO.TicksSpell

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest die gespeicherte Marke TicksSpell.

## Genaue Syntax

```text
UO.TicksSpell() -> Integer
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer – markiert UO.Timer in Zehntelsekunden nach dem Start von runtime. 0 – die Marke wurde noch nicht gesetzt oder das Ereignis trat in der ersten Zehntelsekunde auf; es handelt sich nicht um Millisekunden oder Kalenderzeit.

## Verhalten

- Gibt das Feld ticksSpell zurück. Es wird durch das erfolgreich akzeptierte Cast/CastAtTarget aktualisiert; Es handelt sich nicht um eine automatische Überwachung aller manuellen/Serveraktivitäten. Der Befehl selbst ändert die Markierung nicht.
- UO.Timer() – die Marke berechnet das Alter in Zehntelsekunden. Es werden keine Markierungen zwischen verschiedenen runtime verglichen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. TicksSpell

Liest die gespeicherte Marke TicksSpell.

Gibt das Feld ticksSpell zurück. Es wird durch das erfolgreich akzeptierte Cast/CastAtTarget aktualisiert; Es handelt sich nicht um eine automatische Überwachung aller manuellen/Serveraktivitäten. Der Befehl selbst ändert die Markierung nicht.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `TicksSpell`.

#### 2. Timer

Gibt das Feld ticksSpell zurück. Es wird durch das erfolgreich akzeptierte Cast/CastAtTarget aktualisiert; Es handelt sich nicht um eine automatische Überwachung aller manuellen/Serveraktivitäten. Der Befehl selbst ändert die Markierung nicht.

Integer – markiert UO.Timer in Zehntelsekunden nach dem Start von runtime. 0 – die Marke wurde noch nicht gesetzt oder das Ereignis trat in der ersten Zehntelsekunde auf; es handelt sich nicht um Millisekunden oder Kalenderzeit.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Timer`.

UO.Timer() – die Marke berechnet das Alter in Zehntelsekunden. Es werden keine Markierungen zwischen verschiedenen runtime verglichen.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Liest die gespeicherte Marke TicksSpell.
#
# Integer – markiert UO.Timer in Zehntelsekunden nach dem Start von runtime. 0 – noch nicht markiert
# eingestellt oder das Ereignis ist in der ersten Zehntelsekunde eingetreten; Dies sind keine Millisekunden und kein Kalender
# Zeit.

Sub Main()
    # Liest die gespeicherte Marke TicksSpell.

    # Liest die gespeicherte Marke TicksSpell.
    Dim stamp = UO.TicksSpell()
    UO.Print(stamp)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest die gespeicherte Marke TicksSpell.

### Explizite Option

```vb
# Explizite Option
#
# Liest die gespeicherte Marke TicksSpell.
#
# Integer – markiert UO.Timer in Zehntelsekunden nach dem Start von runtime. 0 – noch nicht markiert
# eingestellt oder das Ereignis ist in der ersten Zehntelsekunde eingetreten; Dies sind keine Millisekunden und kein Kalender
# Zeit.

Sub Main()
    # Gibt das Feld ticksSpell zurück. Es wird durch das erfolgreich akzeptierte Cast/CastAtTarget aktualisiert; das ist es nicht
    # Automatische Überwachung aller manuellen/Server-Aktionen. Der Befehl selbst ändert die Markierung nicht.

    # Gibt das Feld ticksSpell zurück. Es wird durch das erfolgreich akzeptierte Cast/CastAtTarget aktualisiert; Es handelt sich nicht um eine automatische Überwachung aller manuellen/Serveraktivitäten. Der Befehl selbst ändert die Markierung nicht.
    Dim stamp = UO.TicksSpell()
    Dim ageTenths = UO.Timer() - stamp
    UO.Print(ageTenths)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Gibt das Feld ticksSpell zurück. Es wird durch das erfolgreich akzeptierte Cast/CastAtTarget aktualisiert; Es handelt sich nicht um eine automatische Überwachung aller manuellen/Serveraktivitäten. Der Befehl selbst ändert die Markierung nicht.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Liest die gespeicherte Marke TicksSpell.
#
# Integer – markiert UO.Timer in Zehntelsekunden nach dem Start von runtime. 0 – noch nicht markiert
# eingestellt oder das Ereignis ist in der ersten Zehntelsekunde eingetreten; Dies sind keine Millisekunden und kein Kalender
# Zeit.

Sub Main()
    # UO.Timer() – die Marke berechnet das Alter in Zehntelsekunden. Es gibt keine Markierungen zwischen verschiedenen runtime
    # werden verglichen.

    # UO.Timer() – die Marke berechnet das Alter in Zehntelsekunden. Es werden keine Markierungen zwischen verschiedenen runtime verglichen.
    Dim before = UO.TicksSpell()
    UO.Wait(250)
    Dim after = UO.TicksSpell()
    UO.Print(before = after)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- UO.Timer() – die Marke berechnet das Alter in Zehntelsekunden. Es werden keine Markierungen zwischen verschiedenen runtime verglichen.

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-TicksSpell) · [en](API-UO-TicksSpell-en) · [uk](API-UO-TicksSpell-uk) · [de](API-UO-TicksSpell-de) · [fr](API-UO-TicksSpell-fr) · [it](API-UO-TicksSpell-it) · [es](API-UO-TicksSpell-es) · [zh-tw](API-UO-TicksSpell-zh-tw) · [ja](API-UO-TicksSpell-ja) · [ko](API-UO-TicksSpell-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
