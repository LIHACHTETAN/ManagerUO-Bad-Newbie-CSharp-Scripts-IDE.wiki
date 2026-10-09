# UO.WarTargetID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest serial des letzten Angriffsziels.

## Genaue Syntax

```text
UO.WarTargetID() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer – gespeichert serial; 0 bedeutet, dass serial nicht installiert ist. Dies ist nicht Boolean und nicht graphic/type; Ein ID ungleich Null existiert möglicherweise nicht mehr auf der Welt.

## Verhalten

- Feldquelle: bridge.LastAttack. Der Befehl wählt das Objekt nicht aus, verwendet es nicht und greift es auch nicht an.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Liest serial des letzten Angriffsziels.

Integer – gespeichert serial; 0 bedeutet, dass serial nicht installiert ist. Dies ist nicht Boolean und nicht graphic/type; Ein ID ungleich Null existiert möglicherweise nicht mehr auf der Welt.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Liest serial des letzten Angriffsziels.
#
# Integer – gespeichert serial; 0 bedeutet, dass serial nicht installiert ist. Dies ist nicht Boolean und nicht
# graphic/type; Ein ID ungleich Null existiert möglicherweise nicht mehr auf der Welt.

Sub Main()
    # Liest serial des letzten Angriffsziels.

    # Liest serial des letzten Angriffsziels.
    Dim id = UO.WarTargetID()
    UO.Print(Hex(id))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest serial des letzten Angriffsziels.

### Explizite Option

```vb
# Explizite Option
#
# Liest serial des letzten Angriffsziels.
#
# Integer – gespeichert serial; 0 bedeutet, dass serial nicht installiert ist. Dies ist nicht Boolean und nicht
# graphic/type; Ein ID ungleich Null existiert möglicherweise nicht mehr auf der Welt.

Sub Main()
    # Feldquelle: bridge.LastAttack. Der Befehl wählt das Objekt nicht aus, verwendet es nicht und greift es auch nicht an.

    # Feldquelle: bridge.LastAttack. Der Befehl wählt das Objekt nicht aus, verwendet es nicht und greift es auch nicht an.
    Dim id = UO.WarTargetID()
    If id <> 0 And UO.Exists(id) Then
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Feldquelle: bridge.LastAttack. Der Befehl wählt das Objekt nicht aus, verwendet es nicht und greift es auch nicht an.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Liest serial des letzten Angriffsziels.
#
# Integer – gespeichert serial; 0 bedeutet, dass serial nicht installiert ist. Dies ist nicht Boolean und nicht
# graphic/type; Ein ID ungleich Null existiert möglicherweise nicht mehr auf der Welt.

Sub Main()
    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; getrennt
    # Die Messwerte können verschiedene Zustände anzeigen.

    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.
    Dim before = UO.WarTargetID()
    UO.Wait(500)
    Dim after = UO.WarTargetID()
    UO.Print(before = after)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

---

[ru](API-UO-WarTargetID) · [en](API-UO-WarTargetID-en) · [uk](API-UO-WarTargetID-uk) · [de](API-UO-WarTargetID-de) · [fr](API-UO-WarTargetID-fr) · [it](API-UO-WarTargetID-it) · [es](API-UO-WarTargetID-es) · [zh-tw](API-UO-WarTargetID-zh-tw) · [ja](API-UO-WarTargetID-ja) · [ko](API-UO-WarTargetID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
