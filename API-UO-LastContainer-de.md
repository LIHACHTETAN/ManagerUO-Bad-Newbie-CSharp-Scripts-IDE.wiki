# UO.LastContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest serial des letzten Containers.

## Genaue Syntax

```text
UO.LastContainer() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer – gespeichert serial; 0 bedeutet, dass serial nicht installiert ist. Dies ist nicht Boolean und nicht graphic/type; Ein ID ungleich Null existiert möglicherweise nicht mehr auf der Welt.

## Verhalten

- Feldquelle: _world.LastContainer. Der Befehl wählt das Objekt nicht aus, verwendet es nicht und greift es auch nicht an.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Liest serial des letzten Containers.

Feldquelle: _world.LastContainer. Der Befehl wählt das Objekt nicht aus, verwendet es nicht und greift es auch nicht an.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GetLastContainer

Feldquelle: _world.LastContainer. Der Befehl wählt das Objekt nicht aus, verwendet es nicht und greift es auch nicht an.

Integer – gespeichert serial; 0 bedeutet, dass serial nicht installiert ist. Dies ist nicht Boolean und nicht graphic/type; Ein ID ungleich Null existiert möglicherweise nicht mehr auf der Welt.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetLastContainer`.

Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Liest serial des letzten Containers.
#
# Integer – gespeichert serial; 0 bedeutet, dass serial nicht installiert ist. Dies ist nicht Boolean und nicht
# graphic/type; Ein ID ungleich Null existiert möglicherweise nicht mehr auf der Welt.

Sub Main()
    # Liest serial des letzten Containers.

    # Liest serial des letzten Containers.
    Dim id = UO.LastContainer()
    UO.Print(Hex(id))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest serial des letzten Containers.

### Explizite Option

```vb
# Explizite Option
#
# Liest serial des letzten Containers.
#
# Integer – gespeichert serial; 0 bedeutet, dass serial nicht installiert ist. Dies ist nicht Boolean und nicht
# graphic/type; Ein ID ungleich Null existiert möglicherweise nicht mehr auf der Welt.

Sub Main()
    # Feldquelle: _world.LastContainer. Der Befehl wählt das Objekt nicht aus, verwendet es nicht und greift es auch nicht an.

    # Feldquelle: _world.LastContainer. Der Befehl wählt das Objekt nicht aus, verwendet es nicht und greift es auch nicht an.
    Dim id = UO.LastContainer()
    If id <> 0 And UO.Exists(id) Then
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Feldquelle: _world.LastContainer. Der Befehl wählt das Objekt nicht aus, verwendet es nicht und greift es auch nicht an.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Liest serial des letzten Containers.
#
# Integer – gespeichert serial; 0 bedeutet, dass serial nicht installiert ist. Dies ist nicht Boolean und nicht
# graphic/type; Ein ID ungleich Null existiert möglicherweise nicht mehr auf der Welt.

Sub Main()
    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; getrennt
    # Die Messwerte können verschiedene Zustände anzeigen.

    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.
    Dim before = UO.LastContainer()
    UO.Wait(500)
    Dim after = UO.LastContainer()
    UO.Print(before = after)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

---

[ru](API-UO-LastContainer) · [en](API-UO-LastContainer-en) · [uk](API-UO-LastContainer-uk) · [de](API-UO-LastContainer-de) · [fr](API-UO-LastContainer-fr) · [it](API-UO-LastContainer-it) · [es](API-UO-LastContainer-es) · [zh-tw](API-UO-LastContainer-zh-tw) · [ja](API-UO-LastContainer-ja) · [ko](API-UO-LastContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
