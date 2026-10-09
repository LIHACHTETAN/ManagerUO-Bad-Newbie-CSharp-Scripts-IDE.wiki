# UO.GlobalChatActiveChannel

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest ChatManager.CurrentChannelName.

## Genaue Syntax

```text
UO.GlobalChatActiveChannel() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

String – CurrentChannelName oder eine leere Zeile, wenn der Kanal nicht ausgewählt ist.

## Verhalten

- Liest ChatManager.CurrentChannelName. Leere Zeile – kein Name, kein Fehlercode; der Kanal selbst ist nicht eingetragen.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Liest ChatManager.CurrentChannelName.

Liest ChatManager.CurrentChannelName. Leere Zeile – kein Name, kein Fehlercode; der Kanal selbst ist nicht eingetragen.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GlobalChatActiveChannel

Liest ChatManager.CurrentChannelName. Leere Zeile – kein Name, kein Fehlercode; der Kanal selbst ist nicht eingetragen.

String – CurrentChannelName oder eine leere Zeile, wenn der Kanal nicht ausgewählt ist.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GlobalChatActiveChannel`.

Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Liest ChatManager.CurrentChannelName.
#
# String – CurrentChannelName oder eine leere Zeile, wenn der Kanal nicht ausgewählt ist.

Sub Main()
    # Liest ChatManager.CurrentChannelName.

    # Liest ChatManager.CurrentChannelName.
    UO.Print(UO.GlobalChatActiveChannel())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest ChatManager.CurrentChannelName.

### Explizite Option

```vb
# Explizite Option
#
# Liest ChatManager.CurrentChannelName.
#
# String – CurrentChannelName oder eine leere Zeile, wenn der Kanal nicht ausgewählt ist.

Sub Main()
    # Liest ChatManager.CurrentChannelName. Leere Zeile – kein Name, kein Fehlercode; Eingang zu
    # Der Kanal selbst wird nicht ausgeführt.

    # Liest ChatManager.CurrentChannelName. Leere Zeile – kein Name, kein Fehlercode; der Kanal selbst ist nicht eingetragen.
    Dim channel = UO.GlobalChatActiveChannel()
    If Len(channel) > 0 Then
        UO.Print(channel)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest ChatManager.CurrentChannelName. Leere Zeile – kein Name, kein Fehlercode; der Kanal selbst ist nicht eingetragen.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Liest ChatManager.CurrentChannelName.
#
# String – CurrentChannelName oder eine leere Zeile, wenn der Kanal nicht ausgewählt ist.

Sub Main()
    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; getrennt
    # Die Messwerte können verschiedene Zustände anzeigen.

    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.
    Dim before = UO.GlobalChatActiveChannel()
    UO.Wait(500)
    Dim after = UO.GlobalChatActiveChannel()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

---

[ru](API-UO-GlobalChatActiveChannel) · [en](API-UO-GlobalChatActiveChannel-en) · [uk](API-UO-GlobalChatActiveChannel-uk) · [de](API-UO-GlobalChatActiveChannel-de) · [fr](API-UO-GlobalChatActiveChannel-fr) · [it](API-UO-GlobalChatActiveChannel-it) · [es](API-UO-GlobalChatActiveChannel-es) · [zh-tw](API-UO-GlobalChatActiveChannel-zh-tw) · [ja](API-UO-GlobalChatActiveChannel-ja) · [ko](API-UO-GlobalChatActiveChannel-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
