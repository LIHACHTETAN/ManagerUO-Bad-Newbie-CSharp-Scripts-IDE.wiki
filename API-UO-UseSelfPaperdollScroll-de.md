# UO.UseSelfPaperdollScroll

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Verwendet das aktuelle Zeichen und zeigt normalerweise paperdoll an.

## Genaue Syntax

```text
UO.UseSelfPaperdollScroll() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- ExecuteClientApiCompatibility ruft bridge.UseObject(bridge.Self) auf. Es erfolgt kein separates Auslesen oder Drücken des Elements paperdoll; Dies ist eine normale Anfrage UseObject für self.
- In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Verwendet das aktuelle Zeichen und zeigt normalerweise paperdoll an.

ExecuteClientApiCompatibility ruft bridge.UseObject(bridge.Self) auf. Es erfolgt kein separates Auslesen oder Drücken des Elements paperdoll; Dies ist eine normale Anfrage UseObject für self.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. UseObject

ExecuteClientApiCompatibility ruft bridge.UseObject(bridge.Self) auf. Es erfolgt kein separates Auslesen oder Drücken des Elements paperdoll; Dies ist eine normale Anfrage UseObject für self.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `UseObject`.

In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Verwendet das aktuelle Zeichen und zeigt normalerweise paperdoll an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Verwendet das aktuelle Zeichen und zeigt normalerweise paperdoll an.

    # Verwendet das aktuelle Zeichen und zeigt normalerweise paperdoll an.
    UO.UseSelfPaperdollScroll()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Verwendet das aktuelle Zeichen und zeigt normalerweise paperdoll an.

### Explizite Option

```vb
# Explizite Option
#
# Verwendet das aktuelle Zeichen und zeigt normalerweise paperdoll an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # ExecuteClientApiCompatibility ruft bridge.UseObject(bridge.Self) auf. Keine gesonderte Lektüre
    # oder Drücken des Elements paperdoll; Dies ist eine normale Anfrage UseObject für self.

    # ExecuteClientApiCompatibility ruft bridge.UseObject(bridge.Self) auf. Es erfolgt kein separates Auslesen oder Drücken des Elements paperdoll; Dies ist eine normale Anfrage UseObject für self.
    If UO.Self() <> 0 Then
        UO.UseSelfPaperdollScroll()
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- ExecuteClientApiCompatibility ruft bridge.UseObject(bridge.Self) auf. Es erfolgt kein separates Auslesen oder Drücken des Elements paperdoll; Dies ist eine normale Anfrage UseObject für self.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Verwendet das aktuelle Zeichen und zeigt normalerweise paperdoll an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause ist kein Beweis dafür, dass die Anfrage abgeschlossen wurde
    # Server.

    # In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.
    UO.UseSelfPaperdollScroll()
    UO.Wait(500)
    UO.Print(UO.Name())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

---

[ru](API-UO-UseSelfPaperdollScroll) · [en](API-UO-UseSelfPaperdollScroll-en) · [uk](API-UO-UseSelfPaperdollScroll-uk) · [de](API-UO-UseSelfPaperdollScroll-de) · [fr](API-UO-UseSelfPaperdollScroll-fr) · [it](API-UO-UseSelfPaperdollScroll-it) · [es](API-UO-UseSelfPaperdollScroll-es) · [zh-tw](API-UO-UseSelfPaperdollScroll-zh-tw) · [ja](API-UO-UseSelfPaperdollScroll-ja) · [ko](API-UO-UseSelfPaperdollScroll-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
