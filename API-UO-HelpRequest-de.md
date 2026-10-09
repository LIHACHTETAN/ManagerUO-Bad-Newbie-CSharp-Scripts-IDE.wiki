# UO.HelpRequest

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert das Server-Hilfemenü an.

## Genaue Syntax

```text
UO.HelpRequest() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- ExecuteClientApiCompatibility ruft HelpRequest auf, das GameActions.RequestHelp über Invoke überträgt. Der Inhalt des Menüs wird vom Server bestimmt.
- In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Fordert das Server-Hilfemenü an.

ExecuteClientApiCompatibility ruft HelpRequest auf, das GameActions.RequestHelp über Invoke überträgt. Der Inhalt des Menüs wird vom Server bestimmt.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. HelpRequest

ExecuteClientApiCompatibility ruft HelpRequest auf, das GameActions.RequestHelp über Invoke überträgt. Der Inhalt des Menüs wird vom Server bestimmt.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `HelpRequest`.

In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Fordert das Server-Hilfemenü an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Fordert das Server-Hilfemenü an.

    # Fordert das Server-Hilfemenü an.
    UO.HelpRequest()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Fordert das Server-Hilfemenü an.

### Explizite Option

```vb
# Explizite Option
#
# Fordert das Server-Hilfemenü an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # ExecuteClientApiCompatibility ruft HelpRequest auf, das über Invoke sendet
    # GameActions.RequestHelp. Der Inhalt des Menüs wird vom Server bestimmt.

    # ExecuteClientApiCompatibility ruft HelpRequest auf, das GameActions.RequestHelp über Invoke überträgt. Der Inhalt des Menüs wird vom Server bestimmt.
    If UO.IsOnline() Then
        UO.HelpRequest()
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- ExecuteClientApiCompatibility ruft HelpRequest auf, das GameActions.RequestHelp über Invoke überträgt. Der Inhalt des Menüs wird vom Server bestimmt.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Fordert das Server-Hilfemenü an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause ist kein Beweis dafür, dass die Anfrage abgeschlossen wurde
    # Server.

    # In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.
    If UO.IsOnline() Then
        UO.HelpRequest()
        UO.Print("Help requested")
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

---

[ru](API-UO-HelpRequest) · [en](API-UO-HelpRequest-en) · [uk](API-UO-HelpRequest-uk) · [de](API-UO-HelpRequest-de) · [fr](API-UO-HelpRequest-fr) · [it](API-UO-HelpRequest-it) · [es](API-UO-HelpRequest-es) · [zh-tw](API-UO-HelpRequest-zh-tw) · [ja](API-UO-HelpRequest-ja) · [ko](API-UO-HelpRequest-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
