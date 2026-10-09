# UO.PartyAcceptInvite

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Akzeptiert die gespeicherte Einladung zur Gruppe.

## Genaue Syntax

```text
UO.PartyAcceptInvite() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- PartyAcceptInvite, wenn Party.Inviter ungleich Null ist, sendet RequestPartyAccept, weist lokal Leader=Inviter zu und löscht Inviter. Ohne Einladung gibt es keine Aktion.
- In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Akzeptiert die gespeicherte Einladung zur Gruppe.

PartyAcceptInvite, wenn Party.Inviter ungleich Null ist, sendet RequestPartyAccept, weist lokal Leader=Inviter zu und löscht Inviter. Ohne Einladung gibt es keine Aktion.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. PartyAcceptInvite

PartyAcceptInvite, wenn Party.Inviter ungleich Null ist, sendet RequestPartyAccept, weist lokal Leader=Inviter zu und löscht Inviter. Ohne Einladung gibt es keine Aktion.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `PartyAcceptInvite`.

In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Akzeptiert die gespeicherte Einladung zur Gruppe.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Akzeptiert die gespeicherte Einladung zur Gruppe.

    # Akzeptiert die gespeicherte Einladung zur Gruppe.
    UO.PartyAcceptInvite()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Akzeptiert die gespeicherte Einladung zur Gruppe.

### Explizite Option

```vb
# Explizite Option
#
# Akzeptiert die gespeicherte Einladung zur Gruppe.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # PartyAcceptInvite, wenn Party.Inviter ungleich Null ist, sendet RequestPartyAccept lokal
    # weist Leader=Inviter zu und löscht Inviter. Ohne Einladung gibt es keine Aktion.

    # PartyAcceptInvite, wenn Party.Inviter ungleich Null ist, sendet RequestPartyAccept, weist lokal Leader=Inviter zu und löscht Inviter. Ohne Einladung gibt es keine Aktion.
    UO.PartyAcceptInvite()
    UO.Print(UO.InParty())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- PartyAcceptInvite, wenn Party.Inviter ungleich Null ist, sendet RequestPartyAccept, weist lokal Leader=Inviter zu und löscht Inviter. Ohne Einladung gibt es keine Aktion.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Akzeptiert die gespeicherte Einladung zur Gruppe.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause ist kein Beweis dafür, dass die Anfrage abgeschlossen wurde
    # Server.

    # In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.
    UO.PartyAcceptInvite()
    UO.Wait(500)
    UO.Print(UO.GetArrayLength(UO.PartyMembersList()))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

---

[ru](API-UO-PartyAcceptInvite) · [en](API-UO-PartyAcceptInvite-en) · [uk](API-UO-PartyAcceptInvite-uk) · [de](API-UO-PartyAcceptInvite-de) · [fr](API-UO-PartyAcceptInvite-fr) · [it](API-UO-PartyAcceptInvite-it) · [es](API-UO-PartyAcceptInvite-es) · [zh-tw](API-UO-PartyAcceptInvite-zh-tw) · [ja](API-UO-PartyAcceptInvite-ja) · [ko](API-UO-PartyAcceptInvite-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
