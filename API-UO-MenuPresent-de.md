# UO.MenuPresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

MenuPresent ruft WaitingMenu direkt auf.

## Genaue Syntax

```text
UO.MenuPresent() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer Boolean: 1 – ja server menu, 0 – nein.

## Verhalten

- MenuPresent ruft WaitingMenu direkt auf. Überprüft weder GetGumpsCount, Kontextmenüs noch registrierte hooks.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

MenuPresent ruft WaitingMenu direkt auf.

MenuPresent ruft WaitingMenu direkt auf. Überprüft weder GetGumpsCount, Kontextmenüs noch registrierte hooks.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. MenuPresent

MenuPresent ruft WaitingMenu direkt auf. Überprüft weder GetGumpsCount, Kontextmenüs noch registrierte hooks.

Integer Boolean: 1 – ja server menu, 0 – nein.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `MenuPresent`.

Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# MenuPresent ruft WaitingMenu direkt auf.
#
# Integer Boolean: 1 – ja server menu, 0 – nein.

Sub Main()
    # MenuPresent ruft WaitingMenu direkt auf.

    # MenuPresent ruft WaitingMenu direkt auf.
    UO.Print(UO.MenuPresent())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- MenuPresent ruft WaitingMenu direkt auf.

### Explizite Option

```vb
# Explizite Option
#
# MenuPresent ruft WaitingMenu direkt auf.
#
# Integer Boolean: 1 – ja server menu, 0 – nein.

Sub Main()
    # MenuPresent ruft WaitingMenu direkt auf. Überprüft GetGumpsCount, Kontextmenüs usw. nicht
    # registriert hooks.

    # MenuPresent ruft WaitingMenu direkt auf. Überprüft weder GetGumpsCount, Kontextmenüs noch registrierte hooks.
    If UO.MenuPresent() Then
        UO.Print(UO.GetLastMenuItems())
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- MenuPresent ruft WaitingMenu direkt auf. Überprüft weder GetGumpsCount, Kontextmenüs noch registrierte hooks.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# MenuPresent ruft WaitingMenu direkt auf.
#
# Integer Boolean: 1 – ja server menu, 0 – nein.

Sub Main()
    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; getrennt
    # Die Messwerte können verschiedene Zustände anzeigen.

    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.
    Dim before = UO.MenuPresent()
    UO.Wait(500)
    Dim after = UO.MenuPresent()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

---

[ru](API-UO-MenuPresent) · [en](API-UO-MenuPresent-en) · [uk](API-UO-MenuPresent-uk) · [de](API-UO-MenuPresent-de) · [fr](API-UO-MenuPresent-fr) · [it](API-UO-MenuPresent-it) · [es](API-UO-MenuPresent-es) · [zh-tw](API-UO-MenuPresent-zh-tw) · [ja](API-UO-MenuPresent-ja) · [ko](API-UO-MenuPresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
