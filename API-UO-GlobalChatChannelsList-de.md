# UO.GlobalChatChannelsList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Bridge gibt ChatManager.Channels.Keys.OrderBy(name => name) zurück.

## Genaue Syntax

```text
UO.GlobalChatChannelsList() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Array Zeilen mit Kanalnamen, sortiert nach Namen. Eine leere lokale Tabelle erzeugt ein leeres Array.

## Verhalten

- Bridge gibt ChatManager.Channels.Keys.OrderBy(name => name) zurück. Die Liste ist dem Client bekannt und möglicherweise nicht vollständig, bis der Server aktualisiert wird.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Bridge gibt ChatManager.Channels.Keys.OrderBy(name => name) zurück.

Bridge gibt ChatManager.Channels.Keys.OrderBy(name => name) zurück. Die Liste ist dem Client bekannt und möglicherweise nicht vollständig, bis der Server aktualisiert wird.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GlobalChatChannels

Bridge gibt ChatManager.Channels.Keys.OrderBy(name => name) zurück. Die Liste ist dem Client bekannt und möglicherweise nicht vollständig, bis der Server aktualisiert wird.

Array Zeilen mit Kanalnamen, sortiert nach Namen. Eine leere lokale Tabelle erzeugt ein leeres Array.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GlobalChatChannels`.

Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Bridge gibt ChatManager.Channels.Keys.OrderBy(name => name) zurück.
#
# Array Zeilen mit Kanalnamen, sortiert nach Namen. Eine leere lokale Tabelle erzeugt eine leere
# Array.

Sub Main()
    # Bridge gibt ChatManager.Channels.Keys.OrderBy(name => name) zurück.

    # Bridge gibt ChatManager.Channels.Keys.OrderBy(name => name) zurück.
    Dim channels = UO.GlobalChatChannelsList()
    UO.Print(UO.GetArrayLength(channels))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge gibt ChatManager.Channels.Keys.OrderBy(name => name) zurück.

### Explizite Option

```vb
# Explizite Option
#
# Bridge gibt ChatManager.Channels.Keys.OrderBy(name => name) zurück.
#
# Array Zeilen mit Kanalnamen, sortiert nach Namen. Eine leere lokale Tabelle erzeugt eine leere
# Array.

Sub Main()
    # Bridge gibt ChatManager.Channels.Keys.OrderBy(name => name) zurück. Die Liste ist dem Kunden bekannt und
    # ist möglicherweise erst nach dem Server-Update abgeschlossen.

    # Bridge gibt ChatManager.Channels.Keys.OrderBy(name => name) zurück. Die Liste ist dem Client bekannt und möglicherweise nicht vollständig, bis der Server aktualisiert wird.
    Dim channels = UO.GlobalChatChannelsList()
    If UO.GetArrayLength(channels) > 0 Then
        UO.Print(channels[0])
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge gibt ChatManager.Channels.Keys.OrderBy(name => name) zurück. Die Liste ist dem Client bekannt und möglicherweise nicht vollständig, bis der Server aktualisiert wird.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Bridge gibt ChatManager.Channels.Keys.OrderBy(name => name) zurück.
#
# Array Zeilen mit Kanalnamen, sortiert nach Namen. Eine leere lokale Tabelle erzeugt eine leere
# Array.

Sub Main()
    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; getrennt
    # Die Messwerte können verschiedene Zustände anzeigen.

    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.
    Dim before = UO.GlobalChatChannelsList()
    UO.Wait(500)
    Dim after = UO.GlobalChatChannelsList()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

---

[ru](API-UO-GlobalChatChannelsList) · [en](API-UO-GlobalChatChannelsList-en) · [uk](API-UO-GlobalChatChannelsList-uk) · [de](API-UO-GlobalChatChannelsList-de) · [fr](API-UO-GlobalChatChannelsList-fr) · [it](API-UO-GlobalChatChannelsList-it) · [es](API-UO-GlobalChatChannelsList-es) · [zh-tw](API-UO-GlobalChatChannelsList-zh-tw) · [ja](API-UO-GlobalChatChannelsList-ja) · [ko](API-UO-GlobalChatChannelsList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
