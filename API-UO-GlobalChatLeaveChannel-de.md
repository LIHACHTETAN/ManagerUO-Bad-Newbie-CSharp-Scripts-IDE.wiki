# UO.GlobalChatLeaveChannel

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Anfragen zum Verlassen des globalen Chat-Kanals.

## Genaue Syntax

```text
UO.GlobalChatLeaveChannel() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- GlobalChatLeave sendet Send_ChatLeaveChannelCommand. Der Name des lokalen Kanals ändert sich, nachdem die Chat-Daten verarbeitet wurden.
- In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Anfragen zum Verlassen des globalen Chat-Kanals.

GlobalChatLeave sendet Send_ChatLeaveChannelCommand. Der Name des lokalen Kanals ändert sich, nachdem die Chat-Daten verarbeitet wurden.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GlobalChatLeave

GlobalChatLeave sendet Send_ChatLeaveChannelCommand. Der Name des lokalen Kanals ändert sich, nachdem die Chat-Daten verarbeitet wurden.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GlobalChatLeave`.

In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Anfragen zum Verlassen des globalen Chat-Kanals.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Anfragen zum Verlassen des globalen Chat-Kanals.

    # Anfragen zum Verlassen des globalen Chat-Kanals.
    UO.GlobalChatLeaveChannel()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Anfragen zum Verlassen des globalen Chat-Kanals.

### Explizite Option

```vb
# Explizite Option
#
# Anfragen zum Verlassen des globalen Chat-Kanals.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # GlobalChatLeave sendet Send_ChatLeaveChannelCommand. Der Name des lokalen Kanals ändert sich danach
    # Verarbeitung von Chatdaten.

    # GlobalChatLeave sendet Send_ChatLeaveChannelCommand. Der Name des lokalen Kanals ändert sich, nachdem die Chat-Daten verarbeitet wurden.
    UO.Print(UO.GlobalChatActiveChannel())
    UO.GlobalChatLeaveChannel()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- GlobalChatLeave sendet Send_ChatLeaveChannelCommand. Der Name des lokalen Kanals ändert sich, nachdem die Chat-Daten verarbeitet wurden.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Anfragen zum Verlassen des globalen Chat-Kanals.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause ist kein Beweis dafür, dass die Anfrage abgeschlossen wurde
    # Server.

    # In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.
    UO.GlobalChatLeaveChannel()
    UO.Wait(500)
    UO.Print(UO.GlobalChatActiveChannel())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

---

[ru](API-UO-GlobalChatLeaveChannel) · [en](API-UO-GlobalChatLeaveChannel-en) · [uk](API-UO-GlobalChatLeaveChannel-uk) · [de](API-UO-GlobalChatLeaveChannel-de) · [fr](API-UO-GlobalChatLeaveChannel-fr) · [it](API-UO-GlobalChatLeaveChannel-it) · [es](API-UO-GlobalChatLeaveChannel-es) · [zh-tw](API-UO-GlobalChatLeaveChannel-zh-tw) · [ja](API-UO-GlobalChatLeaveChannel-ja) · [ko](API-UO-GlobalChatLeaveChannel-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
