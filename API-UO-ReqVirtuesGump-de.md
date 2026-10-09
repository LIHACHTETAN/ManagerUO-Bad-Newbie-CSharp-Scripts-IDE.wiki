# UO.ReqVirtuesGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert das Tugendfenster eines Charakters an.

## Genaue Syntax

```text
UO.ReqVirtuesGump() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- RequestVirtuesGump mit Player beschwört die Charaktere ReplyGump mit gumpID=0x1CD, button=1 und serial. Ohne Player gibt es keine Anfrage.
- In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Fordert das Tugendfenster eines Charakters an.

RequestVirtuesGump mit Player beschwört die Charaktere ReplyGump mit gumpID=0x1CD, button=1 und serial. Ohne Player gibt es keine Anfrage.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. RequestVirtuesGump

RequestVirtuesGump mit Player beschwört die Charaktere ReplyGump mit gumpID=0x1CD, button=1 und serial. Ohne Player gibt es keine Anfrage.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `RequestVirtuesGump`.

In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Fordert das Tugendfenster eines Charakters an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Fordert das Tugendfenster eines Charakters an.

    # Fordert das Tugendfenster eines Charakters an.
    UO.ReqVirtuesGump()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Fordert das Tugendfenster eines Charakters an.

### Explizite Option

```vb
# Explizite Option
#
# Fordert das Tugendfenster eines Charakters an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # RequestVirtuesGump mit Player ruft ReplyGump mit gumpID=0x1CD, button=1 und serial auf
    # Charakter. Ohne Player gibt es keine Anfrage.

    # RequestVirtuesGump mit Player beschwört die Charaktere ReplyGump mit gumpID=0x1CD, button=1 und serial. Ohne Player gibt es keine Anfrage.
    If UO.Self() <> 0 Then
        UO.ReqVirtuesGump()
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- RequestVirtuesGump mit Player beschwört die Charaktere ReplyGump mit gumpID=0x1CD, button=1 und serial. Ohne Player gibt es keine Anfrage.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Fordert das Tugendfenster eines Charakters an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause ist kein Beweis dafür, dass die Anfrage abgeschlossen wurde
    # Server.

    # In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.
    UO.ReqVirtuesGump()
    UO.Wait(500)
    UO.Print(UO.GetGumpsCount())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

---

[ru](API-UO-ReqVirtuesGump) · [en](API-UO-ReqVirtuesGump-en) · [uk](API-UO-ReqVirtuesGump-uk) · [de](API-UO-ReqVirtuesGump-de) · [fr](API-UO-ReqVirtuesGump-fr) · [it](API-UO-ReqVirtuesGump-it) · [es](API-UO-ReqVirtuesGump-es) · [zh-tw](API-UO-ReqVirtuesGump-zh-tw) · [ja](API-UO-ReqVirtuesGump-ja) · [ko](API-UO-ReqVirtuesGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
