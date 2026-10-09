# UO.LastObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest serial des zuletzt verwendeten Objekts.

## Genaue Syntax

```text
UO.LastObject() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer – gespeichert serial; 0 bedeutet, dass serial nicht installiert ist. Dies ist nicht Boolean und nicht graphic/type; Ein ID ungleich Null existiert möglicherweise nicht mehr auf der Welt.

## Verhalten

- Feldquelle: _world.LastObject. Der Befehl wählt das Objekt nicht aus, verwendet es nicht und greift es auch nicht an.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Liest serial des zuletzt verwendeten Objekts.

Feldquelle: _world.LastObject. Der Befehl wählt das Objekt nicht aus, verwendet es nicht und greift es auch nicht an.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GetLastObject

Feldquelle: _world.LastObject. Der Befehl wählt das Objekt nicht aus, verwendet es nicht und greift es auch nicht an.

Integer – gespeichert serial; 0 bedeutet, dass serial nicht installiert ist. Dies ist nicht Boolean und nicht graphic/type; Ein ID ungleich Null existiert möglicherweise nicht mehr auf der Welt.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetLastObject`.

Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Liest serial des zuletzt verwendeten Objekts.
#
# Integer – gespeichert serial; 0 bedeutet, dass serial nicht installiert ist. Dies ist nicht Boolean und nicht
# graphic/type; Ein ID ungleich Null existiert möglicherweise nicht mehr auf der Welt.

Sub Main()
    # Liest serial des zuletzt verwendeten Objekts.

    # Liest serial des zuletzt verwendeten Objekts.
    Dim id = UO.LastObject()
    UO.Print(Hex(id))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest serial des zuletzt verwendeten Objekts.

### Explizite Option

```vb
# Explizite Option
#
# Liest serial des zuletzt verwendeten Objekts.
#
# Integer – gespeichert serial; 0 bedeutet, dass serial nicht installiert ist. Dies ist nicht Boolean und nicht
# graphic/type; Ein ID ungleich Null existiert möglicherweise nicht mehr auf der Welt.

Sub Main()
    # Feldquelle: _world.LastObject. Der Befehl wählt das Objekt nicht aus, verwendet es nicht und greift es auch nicht an.

    # Feldquelle: _world.LastObject. Der Befehl wählt das Objekt nicht aus, verwendet es nicht und greift es auch nicht an.
    Dim id = UO.LastObject()
    If id <> 0 And UO.Exists(id) Then
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Feldquelle: _world.LastObject. Der Befehl wählt das Objekt nicht aus, verwendet es nicht und greift es auch nicht an.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Liest serial des zuletzt verwendeten Objekts.
#
# Integer – gespeichert serial; 0 bedeutet, dass serial nicht installiert ist. Dies ist nicht Boolean und nicht
# graphic/type; Ein ID ungleich Null existiert möglicherweise nicht mehr auf der Welt.

Sub Main()
    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; getrennt
    # Die Messwerte können verschiedene Zustände anzeigen.

    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.
    Dim before = UO.LastObject()
    UO.Wait(500)
    Dim after = UO.LastObject()
    UO.Print(before = after)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

---

[ru](API-UO-LastObject) · [en](API-UO-LastObject-en) · [uk](API-UO-LastObject-uk) · [de](API-UO-LastObject-de) · [fr](API-UO-LastObject-fr) · [it](API-UO-LastObject-it) · [es](API-UO-LastObject-es) · [zh-tw](API-UO-LastObject-zh-tw) · [ja](API-UO-LastObject-ja) · [ko](API-UO-LastObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
