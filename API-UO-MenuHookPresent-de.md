# UO.MenuHookPresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest das Vorhandensein des registrierten menu hooks.

## Genaue Syntax

```text
UO.MenuHookPresent() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer Boolean: 1 - _manager.HasMenuHooks, 0 - hooks Nr. Möglicherweise fehlt noch das Menü selbst.

## Verhalten

- Liest das Vorhandensein des registrierten menu hooks. Wartet nicht auf ein Menü, prüft nicht, ob der Server gump vorhanden ist und verbraucht hook nicht.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Liest das Vorhandensein des registrierten menu hooks.

Liest das Vorhandensein des registrierten menu hooks. Wartet nicht auf ein Menü, prüft nicht, ob der Server gump vorhanden ist und verbraucht hook nicht.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. MenuHookPresent

Liest das Vorhandensein des registrierten menu hooks. Wartet nicht auf ein Menü, prüft nicht, ob der Server gump vorhanden ist und verbraucht hook nicht.

Integer Boolean: 1 - _manager.HasMenuHooks, 0 - hooks Nr. Möglicherweise fehlt noch das Menü selbst.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `MenuHookPresent`.

Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Liest das Vorhandensein des registrierten menu hooks.
#
# Integer Boolean: 1 - _manager.HasMenuHooks, 0 - hooks Nr. Möglicherweise fehlt noch das Menü selbst.

Sub Main()
    # Liest das Vorhandensein des registrierten menu hooks.

    # Liest das Vorhandensein des registrierten menu hooks.
    UO.Print(UO.MenuHookPresent())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest das Vorhandensein des registrierten menu hooks.

### Explizite Option

```vb
# Explizite Option
#
# Liest das Vorhandensein des registrierten menu hooks.
#
# Integer Boolean: 1 - _manager.HasMenuHooks, 0 - hooks Nr. Möglicherweise fehlt noch das Menü selbst.

Sub Main()
    # Liest das Vorhandensein des registrierten menu hooks. Wartet nicht auf Menüs und prüft nicht die Serververfügbarkeit
    # gump und verbraucht kein hook.

    # Liest das Vorhandensein des registrierten menu hooks. Wartet nicht auf ein Menü, prüft nicht, ob der Server gump vorhanden ist und verbraucht hook nicht.
    UO.WaitMenu("Craft", "Tools")
    UO.Print(UO.MenuHookPresent())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest das Vorhandensein des registrierten menu hooks. Wartet nicht auf ein Menü, prüft nicht, ob der Server gump vorhanden ist und verbraucht hook nicht.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Liest das Vorhandensein des registrierten menu hooks.
#
# Integer Boolean: 1 - _manager.HasMenuHooks, 0 - hooks Nr. Möglicherweise fehlt noch das Menü selbst.

Sub Main()
    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; getrennt
    # Die Messwerte können verschiedene Zustände anzeigen.

    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.
    Dim before = UO.MenuHookPresent()
    UO.Wait(500)
    Dim after = UO.MenuHookPresent()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

---

[ru](API-UO-MenuHookPresent) · [en](API-UO-MenuHookPresent-en) · [uk](API-UO-MenuHookPresent-uk) · [de](API-UO-MenuHookPresent-de) · [fr](API-UO-MenuHookPresent-fr) · [it](API-UO-MenuHookPresent-it) · [es](API-UO-MenuHookPresent-es) · [zh-tw](API-UO-MenuHookPresent-zh-tw) · [ja](API-UO-MenuHookPresent-ja) · [ko](API-UO-MenuHookPresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
