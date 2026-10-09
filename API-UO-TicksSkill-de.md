# UO.TicksSkill

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest die gespeicherte Marke TicksSkill.

## Genaue Syntax

```text
UO.TicksSkill() -> Integer
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer – markiert UO.Timer in Zehntelsekunden nach dem Start von runtime. 0 – die Marke wurde noch nicht gesetzt oder das Ereignis trat in der ersten Zehntelsekunde auf; es handelt sich nicht um Millisekunden oder Kalenderzeit.

## Verhalten

- Gibt das Feld ticksSkill zurück. Es wird durch das erfolgreich akzeptierte UseSkill/UseSkillAtTarget aktualisiert; Es handelt sich nicht um eine automatische Überwachung aller manuellen/Serveraktivitäten. Der Befehl selbst ändert die Markierung nicht.
- UO.Timer() – die Marke berechnet das Alter in Zehntelsekunden. Es werden keine Markierungen zwischen verschiedenen runtime verglichen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. TicksSkill

Liest die gespeicherte Marke TicksSkill.

Gibt das Feld ticksSkill zurück. Es wird durch das erfolgreich akzeptierte UseSkill/UseSkillAtTarget aktualisiert; Es handelt sich nicht um eine automatische Überwachung aller manuellen/Serveraktivitäten. Der Befehl selbst ändert die Markierung nicht.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `TicksSkill`.

#### 2. Timer

Gibt das Feld ticksSkill zurück. Es wird durch das erfolgreich akzeptierte UseSkill/UseSkillAtTarget aktualisiert; Es handelt sich nicht um eine automatische Überwachung aller manuellen/Serveraktivitäten. Der Befehl selbst ändert die Markierung nicht.

Integer – markiert UO.Timer in Zehntelsekunden nach dem Start von runtime. 0 – die Marke wurde noch nicht gesetzt oder das Ereignis trat in der ersten Zehntelsekunde auf; es handelt sich nicht um Millisekunden oder Kalenderzeit.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Timer`.

UO.Timer() – die Marke berechnet das Alter in Zehntelsekunden. Es werden keine Markierungen zwischen verschiedenen runtime verglichen.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Liest die gespeicherte Marke TicksSkill.
#
# Integer – markiert UO.Timer in Zehntelsekunden nach dem Start von runtime. 0 – noch nicht markiert
# eingestellt oder das Ereignis ist in der ersten Zehntelsekunde eingetreten; Dies sind keine Millisekunden und kein Kalender
# Zeit.

Sub Main()
    # Liest die gespeicherte Marke TicksSkill.

    # Liest die gespeicherte Marke TicksSkill.
    Dim stamp = UO.TicksSkill()
    UO.Print(stamp)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest die gespeicherte Marke TicksSkill.

### Explizite Option

```vb
# Explizite Option
#
# Liest die gespeicherte Marke TicksSkill.
#
# Integer – markiert UO.Timer in Zehntelsekunden nach dem Start von runtime. 0 – noch nicht markiert
# eingestellt oder das Ereignis ist in der ersten Zehntelsekunde eingetreten; Dies sind keine Millisekunden und kein Kalender
# Zeit.

Sub Main()
    # Gibt das Feld ticksSkill zurück. Es wird durch das erfolgreich akzeptierte UseSkill/UseSkillAtTarget aktualisiert; das ist es nicht
    # Automatische Überwachung aller manuellen/Server-Aktionen. Der Befehl selbst ändert die Markierung nicht.

    # Gibt das Feld ticksSkill zurück. Es wird durch das erfolgreich akzeptierte UseSkill/UseSkillAtTarget aktualisiert; Es handelt sich nicht um eine automatische Überwachung aller manuellen/Serveraktivitäten. Der Befehl selbst ändert die Markierung nicht.
    Dim stamp = UO.TicksSkill()
    Dim ageTenths = UO.Timer() - stamp
    UO.Print(ageTenths)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Gibt das Feld ticksSkill zurück. Es wird durch das erfolgreich akzeptierte UseSkill/UseSkillAtTarget aktualisiert; Es handelt sich nicht um eine automatische Überwachung aller manuellen/Serveraktivitäten. Der Befehl selbst ändert die Markierung nicht.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Liest die gespeicherte Marke TicksSkill.
#
# Integer – markiert UO.Timer in Zehntelsekunden nach dem Start von runtime. 0 – noch nicht markiert
# eingestellt oder das Ereignis ist in der ersten Zehntelsekunde eingetreten; Dies sind keine Millisekunden und kein Kalender
# Zeit.

Sub Main()
    # UO.Timer() – die Marke berechnet das Alter in Zehntelsekunden. Es gibt keine Markierungen zwischen verschiedenen runtime
    # werden verglichen.

    # UO.Timer() – die Marke berechnet das Alter in Zehntelsekunden. Es werden keine Markierungen zwischen verschiedenen runtime verglichen.
    Dim before = UO.TicksSkill()
    UO.Wait(250)
    Dim after = UO.TicksSkill()
    UO.Print(before = after)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- UO.Timer() – die Marke berechnet das Alter in Zehntelsekunden. Es werden keine Markierungen zwischen verschiedenen runtime verglichen.

## Skills / Навыки

[Skills / Навыки](Skill-Catalog)

---

[ru](API-UO-TicksSkill) · [en](API-UO-TicksSkill-en) · [uk](API-UO-TicksSkill-uk) · [de](API-UO-TicksSkill-de) · [fr](API-UO-TicksSkill-fr) · [it](API-UO-TicksSkill-it) · [es](API-UO-TicksSkill-es) · [zh-tw](API-UO-TicksSkill-zh-tw) · [ja](API-UO-TicksSkill-ja) · [ko](API-UO-TicksSkill-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
