# UO.Salute

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert eine Begrüßungsanimation an.

## Genaue Syntax

```text
UO.Salute() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Salute ruft GameActions.EmoteAction("salute") über Invoke auf. Dies ist die Aktion des Charakters, nicht der Text von UO.Say.
- In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Fordert eine Begrüßungsanimation an.

Salute ruft GameActions.EmoteAction("salute") über Invoke auf. Dies ist die Aktion des Charakters, nicht der Text von UO.Say.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. Salute

Salute ruft GameActions.EmoteAction("salute") über Invoke auf. Dies ist die Aktion des Charakters, nicht der Text von UO.Say.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Salute`.

In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Fordert eine Begrüßungsanimation an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Fordert eine Begrüßungsanimation an.

    # Fordert eine Begrüßungsanimation an.
    UO.Salute()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Fordert eine Begrüßungsanimation an.

### Explizite Option

```vb
# Explizite Option
#
# Fordert eine Begrüßungsanimation an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Salute ruft GameActions.EmoteAction("salute") über Invoke auf. Dies ist keine Charakteraktion
    # Text UO.Say.

    # Salute ruft GameActions.EmoteAction("salute") über Invoke auf. Dies ist die Aktion des Charakters, nicht der Text von UO.Say.
    If UO.IsOnline() Then
        UO.Salute()
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Salute ruft GameActions.EmoteAction("salute") über Invoke auf. Dies ist die Aktion des Charakters, nicht der Text von UO.Say.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Fordert eine Begrüßungsanimation an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause ist kein Beweis dafür, dass die Anfrage abgeschlossen wurde
    # Server.

    # In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.
    UO.Salute()
    UO.Wait(1000)
    UO.Print("Salute requested")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

---

[ru](API-UO-Salute) · [en](API-UO-Salute-en) · [uk](API-UO-Salute-uk) · [de](API-UO-Salute-de) · [fr](API-UO-Salute-fr) · [it](API-UO-Salute-it) · [es](API-UO-Salute-es) · [zh-tw](API-UO-Salute-zh-tw) · [ja](API-UO-Salute-ja) · [ko](API-UO-Salute-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
