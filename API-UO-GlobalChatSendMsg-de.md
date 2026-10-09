# UO.GlobalChatSendMsg

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Sendet eine Nachricht an den globalen Chat.

## Genaue Syntax

```text
UO.GlobalChatSendMsg(MsgText:Any) -> Unit
```

## Parameter

- `MsgText` — Text über ToString; als übermittelt gespeichert.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Sendet Send_ChatMessageCommand mit dem übertragenen Text. Der Kanal verwendet den Client/Server-Chatstatus; Das Team wählt den Kanal nicht selbst aus.
- Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Sendet eine Nachricht an den globalen Chat.

Sendet Send_ChatMessageCommand mit dem übertragenen Text. Der Kanal verwendet den Client/Server-Chatstatus; Das Team wählt den Kanal nicht selbst aus.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GlobalChatSend

Sendet Send_ChatMessageCommand mit dem übertragenen Text. Der Kanal verwendet den Client/Server-Chatstatus; Das Team wählt den Kanal nicht selbst aus.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GlobalChatSend`.

Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Sendet eine Nachricht an den globalen Chat.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Sendet eine Nachricht an den globalen Chat.

    # Sendet eine Nachricht an den globalen Chat.
    UO.GlobalChatSendMsg("Hello")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Sendet eine Nachricht an den globalen Chat.

### Explizite Option

```vb
# Explizite Option
#
# Sendet eine Nachricht an den globalen Chat.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Sendet Send_ChatMessageCommand mit dem übertragenen Text. Der Kanal verwendet den Chat-Status
    # Client/Server; Das Team wählt den Kanal nicht selbst aus.

    # Sendet Send_ChatMessageCommand mit dem übertragenen Text. Der Kanal verwendet den Client/Server-Chatstatus; Das Team wählt den Kanal nicht selbst aus.
    Dim message = "Hello"
    If UO.IsOnline() Then
        UO.GlobalChatSendMsg(message)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Sendet Send_ChatMessageCommand mit dem übertragenen Text. Der Kanal verwendet den Client/Server-Chatstatus; Das Team wählt den Kanal nicht selbst aus.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Sendet eine Nachricht an den globalen Chat.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Integriertes Warten
    # keine Bestätigung.

    # Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.
    SendText("Hello")
End Sub

Sub SendText(message)
    # Das Beispiel überspringt hier die Leerzeile, nicht API
    If Len(message) > 0 Then
        UO.GlobalChatSendMsg(message)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

---

[ru](API-UO-GlobalChatSendMsg) · [en](API-UO-GlobalChatSendMsg-en) · [uk](API-UO-GlobalChatSendMsg-uk) · [de](API-UO-GlobalChatSendMsg-de) · [fr](API-UO-GlobalChatSendMsg-fr) · [it](API-UO-GlobalChatSendMsg-it) · [es](API-UO-GlobalChatSendMsg-es) · [zh-tw](API-UO-GlobalChatSendMsg-zh-tw) · [ja](API-UO-GlobalChatSendMsg-ja) · [ko](API-UO-GlobalChatSendMsg-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
