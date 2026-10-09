# UO.PartyLeave

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert den aktuellen Charakter auf, die Gruppe zu verlassen.

## Genaue Syntax

```text
UO.PartyLeave() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- PartyLeave in Gegenwart von Player verursacht GameActions.RequestPartyQuit(_world.Player); ohne Player sendet es nichts.
- In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Fordert den aktuellen Charakter auf, die Gruppe zu verlassen.

PartyLeave in Gegenwart von Player verursacht GameActions.RequestPartyQuit(_world.Player); ohne Player sendet es nichts.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. PartyLeave

PartyLeave in Gegenwart von Player verursacht GameActions.RequestPartyQuit(_world.Player); ohne Player sendet es nichts.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `PartyLeave`.

In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Fordert den aktuellen Charakter auf, die Gruppe zu verlassen.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Fordert den aktuellen Charakter auf, die Gruppe zu verlassen.

    # Fordert den aktuellen Charakter auf, die Gruppe zu verlassen.
    UO.PartyLeave()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Fordert den aktuellen Charakter auf, die Gruppe zu verlassen.

### Explizite Option

```vb
# Explizite Option
#
# Fordert den aktuellen Charakter auf, die Gruppe zu verlassen.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # PartyLeave in Gegenwart von Player verursacht GameActions.RequestPartyQuit(_world.Player); ohne Player
    # sendet nichts.

    # PartyLeave in Gegenwart von Player verursacht GameActions.RequestPartyQuit(_world.Player); ohne Player sendet es nichts.
    If UO.InParty() Then
        UO.PartyLeave()
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- PartyLeave in Gegenwart von Player verursacht GameActions.RequestPartyQuit(_world.Player); ohne Player sendet es nichts.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Fordert den aktuellen Charakter auf, die Gruppe zu verlassen.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause ist kein Beweis dafür, dass die Anfrage abgeschlossen wurde
    # Server.

    # In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.
    UO.PartyLeave()
    UO.Wait(500)
    UO.Print(UO.InParty())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

---

[ru](API-UO-PartyLeave) · [en](API-UO-PartyLeave-en) · [uk](API-UO-PartyLeave-uk) · [de](API-UO-PartyLeave-de) · [fr](API-UO-PartyLeave-fr) · [it](API-UO-PartyLeave-it) · [es](API-UO-PartyLeave-es) · [zh-tw](API-UO-PartyLeave-zh-tw) · [ja](API-UO-PartyLeave-ja) · [ko](API-UO-PartyLeave-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
