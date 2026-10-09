# UO.QuestRequest

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert das Server-Task-Menü an.

## Genaue Syntax

```text
UO.QuestRequest() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- QuestRequest überträgt GameActions.RequestQuestMenu(_world) an den Spielstream. Das Team liest oder erstellt keine Aufgaben.
- In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Fordert das Server-Task-Menü an.

QuestRequest überträgt GameActions.RequestQuestMenu(_world) an den Spielstream. Das Team liest oder erstellt keine Aufgaben.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. QuestRequest

QuestRequest überträgt GameActions.RequestQuestMenu(_world) an den Spielstream. Das Team liest oder erstellt keine Aufgaben.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `QuestRequest`.

In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Fordert das Server-Task-Menü an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Fordert das Server-Task-Menü an.

    # Fordert das Server-Task-Menü an.
    UO.QuestRequest()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Fordert das Server-Task-Menü an.

### Explizite Option

```vb
# Explizite Option
#
# Fordert das Server-Task-Menü an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # QuestRequest überträgt GameActions.RequestQuestMenu(_world) an den Spielstream. Das Team liest nicht
    # und erstellt keine Aufgaben.

    # QuestRequest überträgt GameActions.RequestQuestMenu(_world) an den Spielstream. Das Team liest oder erstellt keine Aufgaben.
    If UO.IsOnline() Then
        UO.QuestRequest()
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- QuestRequest überträgt GameActions.RequestQuestMenu(_world) an den Spielstream. Das Team liest oder erstellt keine Aufgaben.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Fordert das Server-Task-Menü an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause ist kein Beweis dafür, dass die Anfrage abgeschlossen wurde
    # Server.

    # In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.
    UO.QuestRequest()
    UO.Wait(500)
    UO.Print(UO.GetGumpsCount())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

---

[ru](API-UO-QuestRequest) · [en](API-UO-QuestRequest-en) · [uk](API-UO-QuestRequest-uk) · [de](API-UO-QuestRequest-de) · [fr](API-UO-QuestRequest-fr) · [it](API-UO-QuestRequest-it) · [es](API-UO-QuestRequest-es) · [zh-tw](API-UO-QuestRequest-zh-tw) · [ja](API-UO-QuestRequest-ja) · [ko](API-UO-QuestRequest-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
