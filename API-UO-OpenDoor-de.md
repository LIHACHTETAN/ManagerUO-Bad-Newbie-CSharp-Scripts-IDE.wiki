# UO.OpenDoor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert an, dass die Tür für den Charakter geöffnet wird.

## Genaue Syntax

```text
UO.OpenDoor() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- OpenDoor ruft GameActions.OpenDoor über Invoke auf. Serial Türen werden nicht akzeptiert; Such- und Öffnungsregeln gehören zu GameActions/server.
- In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Fordert an, dass die Tür für den Charakter geöffnet wird.

OpenDoor ruft GameActions.OpenDoor über Invoke auf. Serial Türen werden nicht akzeptiert; Such- und Öffnungsregeln gehören zu GameActions/server.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. OpenDoor

OpenDoor ruft GameActions.OpenDoor über Invoke auf. Serial Türen werden nicht akzeptiert; Such- und Öffnungsregeln gehören zu GameActions/server.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `OpenDoor`.

In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Fordert an, dass die Tür für den Charakter geöffnet wird.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Fordert an, dass die Tür für den Charakter geöffnet wird.

    # Fordert an, dass die Tür für den Charakter geöffnet wird.
    UO.OpenDoor()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Fordert an, dass die Tür für den Charakter geöffnet wird.

### Explizite Option

```vb
# Explizite Option
#
# Fordert an, dass die Tür für den Charakter geöffnet wird.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # OpenDoor ruft GameActions.OpenDoor über Invoke auf. Serial Türen werden nicht akzeptiert; suchen und
    # Öffnungsregeln gehören zu GameActions/server.

    # OpenDoor ruft GameActions.OpenDoor über Invoke auf. Serial Türen werden nicht akzeptiert; Such- und Öffnungsregeln gehören zu GameActions/server.
    If UO.IsOnline() Then
        UO.OpenDoor()
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- OpenDoor ruft GameActions.OpenDoor über Invoke auf. Serial Türen werden nicht akzeptiert; Such- und Öffnungsregeln gehören zu GameActions/server.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Fordert an, dass die Tür für den Charakter geöffnet wird.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause ist kein Beweis dafür, dass die Anfrage abgeschlossen wurde
    # Server.

    # In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.
    UO.OpenDoor()
    UO.Wait(250)
    UO.Print("Door request sent")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

---

[ru](API-UO-OpenDoor) · [en](API-UO-OpenDoor-en) · [uk](API-UO-OpenDoor-uk) · [de](API-UO-OpenDoor-de) · [fr](API-UO-OpenDoor-fr) · [it](API-UO-OpenDoor-it) · [es](API-UO-OpenDoor-es) · [zh-tw](API-UO-OpenDoor-zh-tw) · [ja](API-UO-OpenDoor-ja) · [ko](API-UO-OpenDoor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
