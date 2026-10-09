# UO.PartyDeclineInvite

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Lehnt eine gespeicherte Gruppeneinladung ab.

## Genaue Syntax

```text
UO.PartyDeclineInvite() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- PartyDeclineInvite, wenn Party.Inviter ungleich Null ist, sendet Send_PartyDecline und löscht Inviter. Ohne Einladung gibt es keine Aktion.
- In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Lehnt eine gespeicherte Gruppeneinladung ab.

PartyDeclineInvite, wenn Party.Inviter ungleich Null ist, sendet Send_PartyDecline und löscht Inviter. Ohne Einladung gibt es keine Aktion.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. PartyDeclineInvite

PartyDeclineInvite, wenn Party.Inviter ungleich Null ist, sendet Send_PartyDecline und löscht Inviter. Ohne Einladung gibt es keine Aktion.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `PartyDeclineInvite`.

In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Lehnt eine gespeicherte Gruppeneinladung ab.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Lehnt eine gespeicherte Gruppeneinladung ab.

    # Lehnt eine gespeicherte Gruppeneinladung ab.
    UO.PartyDeclineInvite()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Lehnt eine gespeicherte Gruppeneinladung ab.

### Explizite Option

```vb
# Explizite Option
#
# Lehnt eine gespeicherte Gruppeneinladung ab.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # PartyDeclineInvite, wenn Party.Inviter ungleich Null ist, sendet Send_PartyDecline und löscht Inviter.
    # Ohne Einladung gibt es keine Aktion.

    # PartyDeclineInvite, wenn Party.Inviter ungleich Null ist, sendet Send_PartyDecline und löscht Inviter. Ohne Einladung gibt es keine Aktion.
    UO.PartyDeclineInvite()
    UO.Print(UO.InParty())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- PartyDeclineInvite, wenn Party.Inviter ungleich Null ist, sendet Send_PartyDecline und löscht Inviter. Ohne Einladung gibt es keine Aktion.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Lehnt eine gespeicherte Gruppeneinladung ab.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause ist kein Beweis dafür, dass die Anfrage abgeschlossen wurde
    # Server.

    # In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.
    UO.PartyDeclineInvite()
    UO.Wait(500)
    UO.Print(UO.GetArrayLength(UO.PartyMembersList()))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

---

[ru](API-UO-PartyDeclineInvite) · [en](API-UO-PartyDeclineInvite-en) · [uk](API-UO-PartyDeclineInvite-uk) · [de](API-UO-PartyDeclineInvite-de) · [fr](API-UO-PartyDeclineInvite-fr) · [it](API-UO-PartyDeclineInvite-it) · [es](API-UO-PartyDeclineInvite-es) · [zh-tw](API-UO-PartyDeclineInvite-zh-tw) · [ja](API-UO-PartyDeclineInvite-ja) · [ko](API-UO-PartyDeclineInvite-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
