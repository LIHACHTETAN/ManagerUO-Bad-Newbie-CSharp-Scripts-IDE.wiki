# UO.WaitTargetObjectType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Bereitet zwei aufeinanderfolgende Ziele vor: ein bestimmtes Objekt und ein gefundenes Objekt auf dem Boden.

## Genaue Syntax

```text
UO.WaitTargetObjectType(id:Any, type:Any) -> Unit
UO.WaitTargetObjectType(id:Any, type:Any, color:Any) -> Unit
```

## Parameter

- `id` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `type` — Graphic/type des zweiten Elements, Integer/hex/benannt type.
- `color` — Optionales hue Zweitfach; -1 ist standardmäßig „any“.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Ermöglicht das erste serial bis GetObject; der zweite sucht nach FindType(type,color,1,-1,false). Wenn beide positiv sind, wird bridge.WaitTargetObject(first,second) aufgerufen. Die Reihenfolge der Ziele bleibt erhalten.
- Wenn mindestens ein Ziel fehlt/nicht positiv ist – Meldung und CancelNextTarget, werden beide Ziele nicht gesetzt. Der Zweig aktualisiert TicksTarget nicht und verwendet das Element nicht.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. WaitTargetObjectType

Bereitet zwei aufeinanderfolgende Ziele vor: ein bestimmtes Objekt und ein gefundenes Objekt auf dem Boden.

Ermöglicht das erste serial bis GetObject; der zweite sucht nach FindType(type,color,1,-1,false). Wenn beide positiv sind, wird bridge.WaitTargetObject(first,second) aufgerufen. Die Reihenfolge der Ziele bleibt erhalten.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `WaitTargetObjectType`.

#### 2. FindType

Ermöglicht das erste serial bis GetObject; der zweite sucht nach FindType(type,color,1,-1,false). Wenn beide positiv sind, wird bridge.WaitTargetObject(first,second) aufgerufen. Die Reihenfolge der Ziele bleibt erhalten.

Wenn mindestens ein Ziel fehlt/nicht positiv ist – Meldung und CancelNextTarget, werden beide Ziele nicht gesetzt. Der Zweig aktualisiert TicksTarget nicht und verwendet das Element nicht.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `FindType`.

#### 3. WaitTargetObject

Wenn mindestens ein Ziel fehlt/nicht positiv ist – Meldung und CancelNextTarget, werden beide Ziele nicht gesetzt. Der Zweig aktualisiert TicksTarget nicht und verwendet das Element nicht.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `WaitTargetObject`.

Wenn mindestens ein Ziel fehlt/nicht positiv ist – Meldung und CancelNextTarget, werden beide Ziele nicht gesetzt. Der Zweig aktualisiert TicksTarget nicht und verwendet das Element nicht.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Bereitet zwei aufeinanderfolgende Ziele vor: ein bestimmtes Objekt und ein gefundenes Objekt auf dem Boden.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Bereitet zwei aufeinanderfolgende Ziele vor: ein bestimmtes Objekt und ein gefundenes Objekt auf dem Boden.

    # Bereitet zwei aufeinanderfolgende Ziele vor: ein bestimmtes Objekt und ein gefundenes Objekt auf dem Boden.
    UO.WaitTargetObjectType("self", "0x0E21")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bereitet zwei aufeinanderfolgende Ziele vor: ein bestimmtes Objekt und ein gefundenes Objekt auf dem Boden.

### Explizite Option

```vb
# Explizite Option
#
# Bereitet zwei aufeinanderfolgende Ziele vor: ein bestimmtes Objekt und ein gefundenes Objekt auf dem Boden.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Ermöglicht das erste serial bis GetObject; der zweite sucht nach FindType(type,color,1,-1,false). Wenn beides
    # positiv, verursacht bridge.WaitTargetObject(first,second). Die Reihenfolge der Ziele bleibt erhalten.

    # Ermöglicht das erste serial bis GetObject; der zweite sucht nach FindType(type,color,1,-1,false). Wenn beide positiv sind, wird bridge.WaitTargetObject(first,second) aufgerufen. Die Reihenfolge der Ziele bleibt erhalten.
    UO.WaitTargetObjectType("lasttarget", "0x0E21", -1)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ermöglicht das erste serial bis GetObject; der zweite sucht nach FindType(type,color,1,-1,false). Wenn beide positiv sind, wird bridge.WaitTargetObject(first,second) aufgerufen. Die Reihenfolge der Ziele bleibt erhalten.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Bereitet zwei aufeinanderfolgende Ziele vor: ein bestimmtes Objekt und ein gefundenes Objekt auf dem Boden.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Wenn mindestens ein Ziel fehlt/nicht positiv ist – Meldung und CancelNextTarget, ist dies bei beiden Zielen nicht der Fall
    # werden platziert. Der Zweig aktualisiert TicksTarget nicht und verwendet das Element nicht.

    # Wenn mindestens ein Ziel fehlt/nicht positiv ist – Meldung und CancelNextTarget, werden beide Ziele nicht gesetzt. Der Zweig aktualisiert TicksTarget nicht und verwendet das Element nicht.
    UO.WaitTargetObjectType("self", "0x0E21", -1)
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Wenn mindestens ein Ziel fehlt/nicht positiv ist – Meldung und CancelNextTarget, werden beide Ziele nicht gesetzt. Der Zweig aktualisiert TicksTarget nicht und verwendet das Element nicht.

---

[ru](API-UO-WaitTargetObjectType) · [en](API-UO-WaitTargetObjectType-en) · [uk](API-UO-WaitTargetObjectType-uk) · [de](API-UO-WaitTargetObjectType-de) · [fr](API-UO-WaitTargetObjectType-fr) · [it](API-UO-WaitTargetObjectType-it) · [es](API-UO-WaitTargetObjectType-es) · [zh-tw](API-UO-WaitTargetObjectType-zh-tw) · [ja](API-UO-WaitTargetObjectType-ja) · [ko](API-UO-WaitTargetObjectType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
