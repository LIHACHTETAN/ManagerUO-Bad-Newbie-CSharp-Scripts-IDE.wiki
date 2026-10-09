# UO.WaitTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Platziert serial in der Warteschlange der nächsten target-Anfrage oder wählt mithilfe von Filtern ein Ziel aus.

## Genaue Syntax

```text
UO.WaitTarget(target:Any) -> Unit
UO.WaitTarget(target:Any, type:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any, nearest:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> Unit
```

## Parameter

- `target` — Ein positiv aufgelöster serial/alias wird direkt gesetzt, andere Parameter werden ignoriert. 0 oder -1 ermöglicht die Suche; ein weiterer numerischer Wert sentinel bricht das nächste Ziel ab.
- `type` — Optional graphic/type oder Typmaske; -1 ohne Einschränkung. Benannte Typen sind von ResolveType/ParseTypeMask zulässig.
- `color` — Optional hue: -1 oder 0xFFFF ohne Einschränkung.
- `distance` — Optionaler maximaler Abstand in Zellen; Standard GetFindDistance. Das Parsen von ResolveCompactDistance ermöglicht spezielle Werte entsprechend der Sucheinstellung.
- `notoriety` — Optionale Nummer/Maske notoriety. Eine nicht leere Maske beschränkt die Kandidaten auf Mobile; ohne sie werden mobiles und world items berücksichtigt.
- `nearest` — Optional Boolean, Standard TRUE: Sortiert nach Entfernung, dann serial.
- `maxZ` — Optionaler Maximalwert abs(Z-selfZ), Standardwert GetFindVertical.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Bei der Suche werden self-, serial=0-, reguläre ignore list- und ausgewählte benannte type-Filter ausgeschlossen. Duplikate werden entfernt. Direkt positiv serial besteht diese Filter nicht.
- Die Suche liest nur geladene Objekte. Keine Übereinstimmungen/ungültige sentinel-Nachricht und CancelNextTarget. Eine erfolgreiche Auswahl ruft WaitTargetObject auf und aktualisiert TicksTarget. WaitTarget selbst verwendet das Element nicht, öffnet target nicht und wartet nicht darauf, dass der Server es verarbeitet.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. CompactWaitTarget

Platziert serial in der Warteschlange der nächsten target-Anfrage oder wählt mithilfe von Filtern ein Ziel aus.

Bei der Suche werden self-, serial=0-, reguläre ignore list- und ausgewählte benannte type-Filter ausgeschlossen. Duplikate werden entfernt. Direkt positiv serial besteht diese Filter nicht.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `CompactWaitTarget`.

#### 2. FindFilteredTargetSerial

Bei der Suche werden self-, serial=0-, reguläre ignore list- und ausgewählte benannte type-Filter ausgeschlossen. Duplikate werden entfernt. Direkt positiv serial besteht diese Filter nicht.

Die Suche liest nur geladene Objekte. Keine Übereinstimmungen/ungültige sentinel-Nachricht und CancelNextTarget. Eine erfolgreiche Auswahl ruft WaitTargetObject auf und aktualisiert TicksTarget. WaitTarget selbst verwendet das Element nicht, öffnet target nicht und wartet nicht darauf, dass der Server es verarbeitet.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `FindFilteredTargetSerial`.

#### 3. WaitTargetObject

Die Suche liest nur geladene Objekte. Keine Übereinstimmungen/ungültige sentinel-Nachricht und CancelNextTarget. Eine erfolgreiche Auswahl ruft WaitTargetObject auf und aktualisiert TicksTarget. WaitTarget selbst verwendet das Element nicht, öffnet target nicht und wartet nicht darauf, dass der Server es verarbeitet.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `WaitTargetObject`.

Die Suche liest nur geladene Objekte. Keine Übereinstimmungen/ungültige sentinel-Nachricht und CancelNextTarget. Eine erfolgreiche Auswahl ruft WaitTargetObject auf und aktualisiert TicksTarget. WaitTarget selbst verwendet das Element nicht, öffnet target nicht und wartet nicht darauf, dass der Server es verarbeitet.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Platziert serial in der Warteschlange der nächsten target-Anfrage oder wählt mithilfe von Filtern ein Ziel aus.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Platziert serial in der Warteschlange der nächsten target-Anfrage oder wählt mithilfe von Filtern ein Ziel aus.

    # Platziert serial in der Warteschlange der nächsten target-Anfrage oder wählt mithilfe von Filtern ein Ziel aus.
    UO.WaitTarget("self")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Platziert serial in der Warteschlange der nächsten target-Anfrage oder wählt mithilfe von Filtern ein Ziel aus.

### Explizite Option

```vb
# Explizite Option
#
# Platziert serial in der Warteschlange der nächsten target-Anfrage oder wählt mithilfe von Filtern ein Ziel aus.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Bei der Suche werden self-, serial=0-, reguläre ignore list- und ausgewählte benannte type-Filter ausgeschlossen.
    # Duplikate werden entfernt. Direkt positiv serial passiert diese Filter nicht.

    # Bei der Suche werden self-, serial=0-, reguläre ignore list- und ausgewählte benannte type-Filter ausgeschlossen. Duplikate werden entfernt. Direkt positiv serial besteht diese Filter nicht.
    UO.WaitTarget(0, -1, -1, 10, 3, True, 20)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bei der Suche werden self-, serial=0-, reguläre ignore list- und ausgewählte benannte type-Filter ausgeschlossen. Duplikate werden entfernt. Direkt positiv serial besteht diese Filter nicht.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Platziert serial in der Warteschlange der nächsten target-Anfrage oder wählt mithilfe von Filtern ein Ziel aus.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Die Suche liest nur geladene Objekte. Keine Übereinstimmungen/ungültige sentinel - Nachricht und
    # CancelNextTarget. Eine erfolgreiche Auswahl ruft WaitTargetObject auf und aktualisiert TicksTarget. Er selbst
    # WaitTarget verwendet das Element nicht, öffnet target nicht und wartet nicht darauf, dass der Server es verarbeitet.

    # Die Suche liest nur geladene Objekte. Keine Übereinstimmungen/ungültige sentinel-Nachricht und CancelNextTarget. Eine erfolgreiche Auswahl ruft WaitTargetObject auf und aktualisiert TicksTarget. WaitTarget selbst verwendet das Element nicht, öffnet target nicht und wartet nicht darauf, dass der Server es verarbeitet.
    UO.WaitTarget("lasttarget")
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Die Suche liest nur geladene Objekte. Keine Übereinstimmungen/ungültige sentinel-Nachricht und CancelNextTarget. Eine erfolgreiche Auswahl ruft WaitTargetObject auf und aktualisiert TicksTarget. WaitTarget selbst verwendet das Element nicht, öffnet target nicht und wartet nicht darauf, dass der Server es verarbeitet.

---

[ru](API-UO-WaitTarget) · [en](API-UO-WaitTarget-en) · [uk](API-UO-WaitTarget-uk) · [de](API-UO-WaitTarget-de) · [fr](API-UO-WaitTarget-fr) · [it](API-UO-WaitTarget-it) · [es](API-UO-WaitTarget-es) · [zh-tw](API-UO-WaitTarget-zh-tw) · [ja](API-UO-WaitTarget-ja) · [ko](API-UO-WaitTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
