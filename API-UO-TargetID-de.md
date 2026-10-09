# UO.TargetID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest die ID des aktuellen Zielcursors.

## Genaue Syntax

```text
UO.TargetID() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer ist das 32-Bit des ID des Cursors, nicht das serial des letzten Objekts. Wenn kein Cursor vorhanden ist, wird 0 zurückgegeben. Wenn das höchstwertige Bit gesetzt ist, ist Integer negativ; Int2Hex speichert seine Bits. Echter cursorID=0 und lokaler Bereich können auch 0 ergeben: Überprüfen Sie TargetPresent auf Aktivität. In diesem Client wird die spezielle Nicht-Null-Ersetzung für die Null ID nicht verwendet.

## Verhalten

- LastTarget/GetSerial("lasttarget") bezieht sich auf das ausgewählte Objekt, TargetID bezieht sich auf die Zielanforderung. Diese Werte können nicht untereinander ersetzt werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Liest die ID des aktuellen Zielcursors.

Eingetragene Formulare:
```text
UO.TargetID() -> Any
```

LastTarget/GetSerial("lasttarget") bezieht sich auf das ausgewählte Objekt, TargetID bezieht sich auf die Zielanforderung. Diese Werte können nicht untereinander ersetzt werden.

Getestetes Fragment C#:
```csharp
case "targetid": return new InjectionValue(bridge.GetTargetCursorId());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GetTargetCursorId

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

LastTarget/GetSerial("lasttarget") bezieht sich auf das ausgewählte Objekt, TargetID bezieht sich auf die Zielanforderung. Diese Werte können nicht untereinander ersetzt werden.

Getestetes Fragment C#:
```csharp
public int GetTargetCursorId() => Invoke(() => unchecked((int)_world.TargetManager.CurrentCursorId));
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetTargetCursorId`.

Integer ist das 32-Bit des ID des Cursors, nicht das serial des letzten Objekts. Wenn kein Cursor vorhanden ist, wird 0 zurückgegeben. Wenn das höchstwertige Bit gesetzt ist, ist Integer negativ; Int2Hex speichert seine Bits. Echter cursorID=0 und lokaler Bereich können auch 0 ergeben: Überprüfen Sie TargetPresent auf Aktivität. In diesem Client wird die spezielle Nicht-Null-Ersetzung für die Null ID nicht verwendet.


## Beispiele

### Gibt ID des aktiven Cursors aus

```vb
# Gibt ID des aktiven Cursors aus
#
# Liest die ID des aktuellen Zielcursors.
#
# Integer ist das 32-Bit des ID des Cursors, nicht das serial des letzten Objekts. Wenn kein Cursor vorhanden ist
# 0 kehrt zurück. Wenn das höchstwertige Bit gesetzt ist, ist Integer negativ; Int2Hex speichert seine Bits.
# Echtes cursorID=0 und lokale Sicht können auch 0 ergeben: Überprüfen Sie TargetPresent auf
# Aktivitätsbestimmung. In diesem Client gibt es die spezielle Nicht-Null-Ersetzung für Null ID nicht
# verwendet.

SUB Main()
    # Es gibt keine Argumente.
    # Mit Int2Hex können Sie alle Bits von ID sehen, einschließlich des höchstwertigen Bits.

    IF UO.TargetPresent() THEN
        UO.Print(UO.Int2Hex(UO.TargetID()))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Argumente.
- Mit Int2Hex können Sie alle Bits von ID sehen, einschließlich des höchstwertigen Bits.

### Unterscheiden Sie zwischen zwei Arten von ID

```vb
# Unterscheiden Sie zwischen zwei Arten von ID
#
# Liest die ID des aktuellen Zielcursors.
#
# Integer ist das 32-Bit des ID des Cursors, nicht das serial des letzten Objekts. Wenn kein Cursor vorhanden ist
# 0 kehrt zurück. Wenn das höchstwertige Bit gesetzt ist, ist Integer negativ; Int2Hex speichert seine Bits.
# Echtes cursorID=0 und lokale Sicht können auch 0 ergeben: Überprüfen Sie TargetPresent auf
# Aktivitätsbestimmung. In diesem Client gibt es die spezielle Nicht-Null-Ersetzung für Null ID nicht
# verwendet.

SUB Main()
    # cursor – ID Visier, object – serial Objekt.
    # Bei TargetToObject wird object übertragen, nicht cursor.

    VAR cursor = UO.TargetID()
    VAR object = UO.GetSerial('lasttarget')
    UO.Print('Cursor: ' + UO.Int2Hex(cursor))
    UO.Print('Object: ' + object)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- cursor – ID Visier, object – serial Objekt.
- Bei TargetToObject wird object übertragen, nicht cursor.

### Überprüfen Sie nach dem Warten

```vb
# Überprüfen Sie nach dem Warten
#
# Liest die ID des aktuellen Zielcursors.
#
# Integer ist das 32-Bit des ID des Cursors, nicht das serial des letzten Objekts. Wenn kein Cursor vorhanden ist
# 0 kehrt zurück. Wenn das höchstwertige Bit gesetzt ist, ist Integer negativ; Int2Hex speichert seine Bits.
# Echtes cursorID=0 und lokale Sicht können auch 0 ergeben: Überprüfen Sie TargetPresent auf
# Aktivitätsbestimmung. In diesem Client gibt es die spezielle Nicht-Null-Ersetzung für Null ID nicht
# verwendet.

SUB Main()
    # 1000 – Wartezeitüberschreitung in Millisekunden.
    # Das Vorzeichen des Auftretens ist das Ergebnis WaitForTarget; Das Vorzeichen von cursor wird hierfür nicht überprüft.

    IF UO.WaitForTarget(1000) THEN
        VAR cursor = UO.TargetID()
        UO.Print('Request: ' + UO.Int2Hex(cursor))
    ELSE
        UO.Print('No cursor arrived')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 1000 – Wartezeitüberschreitung in Millisekunden.
- Das Vorzeichen des Auftretens ist das Ergebnis WaitForTarget; Das Vorzeichen von cursor wird hierfür nicht überprüft.

---

[ru](API-UO-TargetID) · [en](API-UO-TargetID-en) · [uk](API-UO-TargetID-uk) · [de](API-UO-TargetID-de) · [fr](API-UO-TargetID-fr) · [it](API-UO-TargetID-it) · [es](API-UO-TargetID-es) · [zh-tw](API-UO-TargetID-zh-tw) · [ja](API-UO-TargetID-ja) · [ko](API-UO-TargetID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
