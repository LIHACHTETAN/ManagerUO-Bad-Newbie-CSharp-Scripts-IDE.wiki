# UO.WaitingMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest _world.ServerMenus.Snapshot().Length != 0.

## Genaue Syntax

```text
UO.WaitingMenu() -> Integer
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer Boolean: 1 - ServerMenus hat mindestens ein Menü, 0 nicht. Hier geht es darum, ein Menü zu haben und nicht auf ein Skript zu warten.

## Verhalten

- Liest _world.ServerMenus.Snapshot().Length != 0. Legacy server menus sind von den üblichen Server-gumps und Kontextmenüs getrennt.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. WaitingMenu

Liest _world.ServerMenus.Snapshot().Length != 0.

Liest _world.ServerMenus.Snapshot().Length != 0. Legacy server menus sind von den üblichen Server-gumps und Kontextmenüs getrennt.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `WaitingMenu`.

#### 2. WaitingMenu

Liest _world.ServerMenus.Snapshot().Length != 0. Legacy server menus sind von den üblichen Server-gumps und Kontextmenüs getrennt.

Integer Boolean: 1 - ServerMenus hat mindestens ein Menü, 0 nicht. Hier geht es darum, ein Menü zu haben und nicht auf ein Skript zu warten.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `WaitingMenu`.

Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Liest _world.ServerMenus.Snapshot().Length != 0.
#
# Integer Boolean: 1 - ServerMenus hat mindestens ein Menü, 0 nicht. Dies liegt nicht am Vorhandensein eines Menüs
# warte auf das Drehbuch.

Sub Main()
    # Liest _world.ServerMenus.Snapshot().Length != 0.

    # Liest _world.ServerMenus.Snapshot().Length != 0.
    UO.Print(UO.WaitingMenu())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest _world.ServerMenus.Snapshot().Length != 0.

### Explizite Option

```vb
# Explizite Option
#
# Liest _world.ServerMenus.Snapshot().Length != 0.
#
# Integer Boolean: 1 - ServerMenus hat mindestens ein Menü, 0 nicht. Dies liegt nicht am Vorhandensein eines Menüs
# warte auf das Drehbuch.

Sub Main()
    # Liest _world.ServerMenus.Snapshot().Length != 0. Legacy server menus sind vom Üblichen getrennt
    # Server gumps und Kontextmenü.

    # Liest _world.ServerMenus.Snapshot().Length != 0. Legacy server menus sind von den üblichen Server-gumps und Kontextmenüs getrennt.
    If UO.WaitingMenu() Then
        UO.Print(UO.GetLastMenuItems())
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest _world.ServerMenus.Snapshot().Length != 0. Legacy server menus sind von den üblichen Server-gumps und Kontextmenüs getrennt.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Liest _world.ServerMenus.Snapshot().Length != 0.
#
# Integer Boolean: 1 - ServerMenus hat mindestens ein Menü, 0 nicht. Dies liegt nicht am Vorhandensein eines Menüs
# warte auf das Drehbuch.

Sub Main()
    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; getrennt
    # Die Messwerte können verschiedene Zustände anzeigen.

    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.
    Dim before = UO.WaitingMenu()
    UO.Wait(500)
    Dim after = UO.WaitingMenu()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

---

[ru](API-UO-WaitingMenu) · [en](API-UO-WaitingMenu-en) · [uk](API-UO-WaitingMenu-uk) · [de](API-UO-WaitingMenu-de) · [fr](API-UO-WaitingMenu-fr) · [it](API-UO-WaitingMenu-it) · [es](API-UO-WaitingMenu-es) · [zh-tw](API-UO-WaitingMenu-zh-tw) · [ja](API-UO-WaitingMenu-ja) · [ko](API-UO-WaitingMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
