# UO.Resend

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Sendet eine Anfrage zur Neusynchronisierung der Welt.

## Genaue Syntax

```text
UO.Resend() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Resync sendet NetClient.Socket.Send_Resync im Spielstream. Hierbei handelt es sich um eine Aktualisierungsanforderung, nicht um eine erneute Verbindung oder um eine Bestätigung, dass Daten empfangen wurden.
- In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Sendet eine Anfrage zur Neusynchronisierung der Welt.

Resync sendet NetClient.Socket.Send_Resync im Spielstream. Hierbei handelt es sich um eine Aktualisierungsanforderung, nicht um eine erneute Verbindung oder um eine Bestätigung, dass Daten empfangen wurden.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. Resync

Resync sendet NetClient.Socket.Send_Resync im Spielstream. Hierbei handelt es sich um eine Aktualisierungsanforderung, nicht um eine erneute Verbindung oder um eine Bestätigung, dass Daten empfangen wurden.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Resync`.

In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Sendet eine Anfrage zur Neusynchronisierung der Welt.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Sendet eine Anfrage zur Neusynchronisierung der Welt.

    # Sendet eine Anfrage zur Neusynchronisierung der Welt.
    UO.Resend()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Sendet eine Anfrage zur Neusynchronisierung der Welt.

### Explizite Option

```vb
# Explizite Option
#
# Sendet eine Anfrage zur Neusynchronisierung der Welt.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Resync sendet NetClient.Socket.Send_Resync im Spielstream. Dies ist keine Update-Anfrage
    # erneute Verbindung und fehlende Bestätigung des Datenempfangs.

    # Resync sendet NetClient.Socket.Send_Resync im Spielstream. Hierbei handelt es sich um eine Aktualisierungsanforderung, nicht um eine erneute Verbindung oder um eine Bestätigung, dass Daten empfangen wurden.
    If UO.IsOnline() Then
        UO.Resend()
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Resync sendet NetClient.Socket.Send_Resync im Spielstream. Hierbei handelt es sich um eine Aktualisierungsanforderung, nicht um eine erneute Verbindung oder um eine Bestätigung, dass Daten empfangen wurden.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Sendet eine Anfrage zur Neusynchronisierung der Welt.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause ist kein Beweis dafür, dass die Anfrage abgeschlossen wurde
    # Server.

    # In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.
    UO.Resend()
    UO.Wait(500)
    UO.Print(UO.GetX())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- In den Beispielen gibt WAIT nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

---

[ru](API-UO-Resend) · [en](API-UO-Resend-en) · [uk](API-UO-Resend-uk) · [de](API-UO-Resend-de) · [fr](API-UO-Resend-fr) · [it](API-UO-Resend-it) · [es](API-UO-Resend-es) · [zh-tw](API-UO-Resend-zh-tw) · [ja](API-UO-Resend-ja) · [ko](API-UO-Resend-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
