# UO.PartyPrivateMessageTo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Sendet eine private Nachricht an ein Gruppenmitglied.

## Genaue Syntax

```text
UO.PartyPrivateMessageTo(ObjID:Any, Msg:Any) -> Unit
```

## Parameter

- `ObjID` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `Msg` — Text über ToString; als übermittelt gespeichert.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- PartySay empfängt Text(1) und Arg(0); GameActions.SayParty(text, serial) adressiert die Nachricht an den übermittelten serial. Die Reihenfolge lautet zuerst ObjID, dann Msg.
- Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Sendet eine private Nachricht an ein Gruppenmitglied.

PartySay empfängt Text(1) und Arg(0); GameActions.SayParty(text, serial) adressiert die Nachricht an den übermittelten serial. Die Reihenfolge lautet zuerst ObjID, dann Msg.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. PartySay

PartySay empfängt Text(1) und Arg(0); GameActions.SayParty(text, serial) adressiert die Nachricht an den übermittelten serial. Die Reihenfolge lautet zuerst ObjID, dann Msg.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `PartySay`.

Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Sendet eine private Nachricht an ein Gruppenmitglied.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Sendet eine private Nachricht an ein Gruppenmitglied.

    # Sendet eine private Nachricht an ein Gruppenmitglied.
    UO.PartyPrivateMessageTo("lasttarget", "Ready")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Sendet eine private Nachricht an ein Gruppenmitglied.

### Explizite Option

```vb
# Explizite Option
#
# Sendet eine private Nachricht an ein Gruppenmitglied.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # PartySay empfängt Text(1) und Arg(0); GameActions.SayParty(text, serial) adressiert die Nachricht
    # übermittelt durch serial. Die Reihenfolge lautet zuerst ObjID, dann Msg.

    # PartySay empfängt Text(1) und Arg(0); GameActions.SayParty(text, serial) adressiert die Nachricht an den übermittelten serial. Die Reihenfolge lautet zuerst ObjID, dann Msg.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.PartyPrivateMessageTo(id, "Ready")
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- PartySay empfängt Text(1) und Arg(0); GameActions.SayParty(text, serial) adressiert die Nachricht an den übermittelten serial. Die Reihenfolge lautet zuerst ObjID, dann Msg.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Sendet eine private Nachricht an ein Gruppenmitglied.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Integriertes Warten
    # keine Bestätigung.

    # Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.
    SendPartyMessage(UO.GetSerial("lasttarget"), "Ready")
End Sub

Sub SendPartyMessage(id, message)
    # ID muss sich auf das richtige Gruppenmitglied beziehen
    If id <> "0x00000000" And Len(message) > 0 Then
        UO.PartyPrivateMessageTo(id, message)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

---

[ru](API-UO-PartyPrivateMessageTo) · [en](API-UO-PartyPrivateMessageTo-en) · [uk](API-UO-PartyPrivateMessageTo-uk) · [de](API-UO-PartyPrivateMessageTo-de) · [fr](API-UO-PartyPrivateMessageTo-fr) · [it](API-UO-PartyPrivateMessageTo-it) · [es](API-UO-PartyPrivateMessageTo-es) · [zh-tw](API-UO-PartyPrivateMessageTo-zh-tw) · [ja](API-UO-PartyPrivateMessageTo-ja) · [ko](API-UO-PartyPrivateMessageTo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
