# UO.LastAttack

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest serial des letzten Angriffsziels.

## Genaue Syntax

```text
UO.LastAttack() -> Any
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
    Dim id = UO.LastAttack()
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
    Dim id = UO.LastAttack()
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
    Dim before = UO.LastAttack()
    UO.Wait(500)
    Dim after = UO.LastAttack()
    UO.Print(before = after)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

---

[ru](API-UO-LastAttack) · [en](API-UO-LastAttack-en) · [uk](API-UO-LastAttack-uk) · [de](API-UO-LastAttack-de) · [fr](API-UO-LastAttack-fr) · [it](API-UO-LastAttack-it) · [es](API-UO-LastAttack-es) · [zh-tw](API-UO-LastAttack-zh-tw) · [ja](API-UO-LastAttack-ja) · [ko](API-UO-LastAttack-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
