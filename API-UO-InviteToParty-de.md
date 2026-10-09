# UO.InviteToParty

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert eine Einladung für einen Charakter an, der Gruppe beizutreten.

## Genaue Syntax

```text
UO.InviteToParty(ObjID:Any) -> Unit
```

## Parameter

- `id` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `ObjID` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `serialOrName` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- PartyInvite setzt serial bis _manager.QueueTarget und ruft dann RequestPartyInviteByTarget auf. Zuerst wird die Warteschlange des Ziels vorbereitet, dann wird die Einladungsanfrage gesendet.
- Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Fordert eine Einladung für einen Charakter an, der Gruppe beizutreten.

PartyInvite setzt serial bis _manager.QueueTarget und ruft dann RequestPartyInviteByTarget auf. Zuerst wird die Warteschlange des Ziels vorbereitet, dann wird die Einladungsanfrage gesendet.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. PartyInvite

PartyInvite setzt serial bis _manager.QueueTarget und ruft dann RequestPartyInviteByTarget auf. Zuerst wird die Warteschlange des Ziels vorbereitet, dann wird die Einladungsanfrage gesendet.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `PartyInvite`.

Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Fordert eine Einladung für einen Charakter an, der Gruppe beizutreten.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Fordert eine Einladung für einen Charakter an, der Gruppe beizutreten.

    # Fordert eine Einladung für einen Charakter an, der Gruppe beizutreten.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.InviteToParty(id)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Fordert eine Einladung für einen Charakter an, der Gruppe beizutreten.

### Explizite Option

```vb
# Explizite Option
#
# Fordert eine Einladung für einen Charakter an, der Gruppe beizutreten.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # PartyInvite leitet serial bis _manager.QueueTarget und ruft dann auf
    # RequestPartyInviteByTarget. Zuerst wird die Warteschlange des Ziels vorbereitet, dann wird die Anfrage gesendet
    # Einladungen.

    # PartyInvite setzt serial bis _manager.QueueTarget und ruft dann RequestPartyInviteByTarget auf. Zuerst wird die Warteschlange des Ziels vorbereitet, dann wird die Einladungsanfrage gesendet.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.InviteToParty(id)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- PartyInvite setzt serial bis _manager.QueueTarget und ruft dann RequestPartyInviteByTarget auf. Zuerst wird die Warteschlange des Ziels vorbereitet, dann wird die Einladungsanfrage gesendet.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Fordert eine Einladung für einen Charakter an, der Gruppe beizutreten.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Integriertes Warten
    # keine Bestätigung.

    # Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.
    ApplyToLoaded(UO.GetSerial("lasttarget"))
End Sub

Sub ApplyToLoaded(id)
    # Exists prüft nur, ob lokale Objekte geladen werden
    If UO.Exists(id) Then
        UO.InviteToParty(id)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

---

[ru](API-UO-InviteToParty) · [en](API-UO-InviteToParty-en) · [uk](API-UO-InviteToParty-uk) · [de](API-UO-InviteToParty-de) · [fr](API-UO-InviteToParty-fr) · [it](API-UO-InviteToParty-it) · [es](API-UO-InviteToParty-es) · [zh-tw](API-UO-InviteToParty-zh-tw) · [ja](API-UO-InviteToParty-ja) · [ko](API-UO-InviteToParty-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
