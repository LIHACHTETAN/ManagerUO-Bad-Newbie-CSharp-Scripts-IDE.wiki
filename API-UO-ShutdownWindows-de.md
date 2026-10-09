# UO.ShutdownWindows

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Lehnt immer einen Versuch ab, Windows über das Skript herunterzufahren.

## Genaue Syntax

```text
UO.ShutdownWindows(state:Any) -> Unit
```

## Parameter

- `state` — Das Argument Legacy wird in der Signatur gespeichert, aber nicht verwendet: Jeder Aufruf wird blockiert.

## Rückgabewert

Kein normales Ergebnis: NativeSubrutineException mit Meldung "shutdownwindows is intentionally blocked: scripts may not shut down Windows."

## Verhalten

- ExecuteLegacyManualAlias löst sofort eine Ausnahme aus. Es erfolgt kein Herunterfahren, Neustarten oder Starten eines externen Prozesses.
- Alle drei Beispiele zeigen absichtlich verbotene Aufrufe an und schlagen bei der Ausführung fehl. Sie können nicht als Bedingung für ein erfolgreiches Herunterfahren verwendet werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteLegacyManualAlias

Lehnt immer einen Versuch ab, Windows über das Skript herunterzufahren.

Kein normales Ergebnis: NativeSubrutineException mit Meldung "shutdownwindows is intentionally blocked: scripts may not shut down Windows."

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

Alle drei Beispiele zeigen absichtlich verbotene Aufrufe an und schlagen bei der Ausführung fehl. Sie können nicht als Bedingung für ein erfolgreiches Herunterfahren verwendet werden.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Lehnt immer einen Versuch ab, Windows über das Skript herunterzufahren.
#
# Es gibt kein normales Ergebnis: NativeSubrutineException mit der Meldung „shutdownwindows is
# intentionally blocked: scripts may not shut down Windows."

Sub Main()
    # Lehnt immer einen Versuch ab, Windows über das Skript herunterzufahren.

    # Lehnt immer einen Versuch ab, Windows über das Skript herunterzufahren.
    UO.ShutdownWindows(0)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Lehnt immer einen Versuch ab, Windows über das Skript herunterzufahren.

### Explizite Option

```vb
# Explizite Option
#
# Lehnt immer einen Versuch ab, Windows über das Skript herunterzufahren.
#
# Es gibt kein normales Ergebnis: NativeSubrutineException mit der Meldung „shutdownwindows is
# intentionally blocked: scripts may not shut down Windows."

Sub Main()
    # ExecuteLegacyManualAlias löst sofort eine Ausnahme aus. Kein Herunterfahren, kein Neustart, kein Start
    # Es läuft kein externer Prozess.

    # ExecuteLegacyManualAlias löst sofort eine Ausnahme aus. Es erfolgt kein Herunterfahren, Neustarten oder Starten eines externen Prozesses.
    UO.ShutdownWindows(1)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- ExecuteLegacyManualAlias löst sofort eine Ausnahme aus. Es erfolgt kein Herunterfahren, Neustarten oder Starten eines externen Prozesses.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Lehnt immer einen Versuch ab, Windows über das Skript herunterzufahren.
#
# Es gibt kein normales Ergebnis: NativeSubrutineException mit der Meldung „shutdownwindows is
# intentionally blocked: scripts may not shut down Windows."

Sub Main()
    # Alle drei Beispiele zeigen absichtlich verbotene Aufrufe und schlagen bei der Ausführung fehl. Ihr
    # kann nicht als Bedingung für ein erfolgreiches Herunterfahren verwendet werden.

    # Alle drei Beispiele zeigen absichtlich verbotene Aufrufe an und schlagen bei der Ausführung fehl. Sie können nicht als Bedingung für ein erfolgreiches Herunterfahren verwendet werden.
    UO.Print("The next command is expected to fail")
    UO.ShutdownWindows(0)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Alle drei Beispiele zeigen absichtlich verbotene Aufrufe an und schlagen bei der Ausführung fehl. Sie können nicht als Bedingung für ein erfolgreiches Herunterfahren verwendet werden.

---

[ru](API-UO-ShutdownWindows) · [en](API-UO-ShutdownWindows-en) · [uk](API-UO-ShutdownWindows-uk) · [de](API-UO-ShutdownWindows-de) · [fr](API-UO-ShutdownWindows-fr) · [it](API-UO-ShutdownWindows-it) · [es](API-UO-ShutdownWindows-es) · [zh-tw](API-UO-ShutdownWindows-zh-tw) · [ja](API-UO-ShutdownWindows-ja) · [ko](API-UO-ShutdownWindows-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
