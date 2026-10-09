# UO.GetARStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest das Flag für die automatische Wiederverbindung der aktuellen Managersitzung oder des globalen Clients.

## Genaue Syntax

```text
UO.GetARStatus() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer 1 – automatisches reconnect ist aktiviert; 0 – deaktiviert.

## Verhalten

- SessionControl.AutoReconnect hat Priorität. Fehlt SessionControl, wird Settings.GlobalSettings.Reconnect verwendet. Dies ist eine Einstellung, nicht der Status der aktuellen Verbindung oder die Anzahl der Versuche.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Liest das Flag für die automatische Wiederverbindung der aktuellen Managersitzung oder des globalen Clients. Zu diesem Zeitpunkt werden `GetAutoReconnect` aufgerufen. SessionControl.AutoReconnect hat Priorität. Wenn SessionControl nicht verfügbar ist, wird Settings.GlobalSettings.Reconnect verwendet. Dies ist eine Einstellung, nicht der Status der aktuellen Verbindung oder die Anzahl der Versuche.

```csharp
case "getarstatus": return new InjectionValue(bridge.GetAutoReconnect());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GetAutoReconnect

Die `GetAutoReconnect`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetAutoReconnect() => Invoke(() =>
            (_world.SessionControl?.AutoReconnect ?? Settings.GlobalSettings.Reconnect) ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetAutoReconnect`.

Ergebnis des externen Befehls: Integer 1 - automatisches reconnect ist aktiviert; 0 – deaktiviert.


## Beispiele

### Einstellung lesen

```vb
# Einstellung lesen
#
# Liest das Flag für die automatische Wiederverbindung der aktuellen Managersitzung oder des
# globalen Clients.
#
# Integer 1 – automatisches reconnect ist aktiviert; 0 – deaktiviert.

SUB Main()
    # Beim Lesen wird keine Verbindung hergestellt.

    # Beim Lesen wird keine Verbindung hergestellt.
    VAR enabled = UO.GetARStatus()
    UO.Print(STR(enabled))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Beim Lesen wird keine Verbindung hergestellt.

### Übereinstimmung mit Verbindung

```vb
# Übereinstimmung mit Verbindung
#
# Liest das Flag für die automatische Wiederverbindung der aktuellen Managersitzung oder des
# globalen Clients.
#
# Integer 1 – automatisches reconnect ist aktiviert; 0 – deaktiviert.

SUB Main()
    # Die AR-Einstellung und die tatsächliche Verbindung sind zwei separate Werte.

    # Die AR-Einstellung und die tatsächliche Verbindung sind zwei separate Werte.
    VAR enabled = UO.GetARStatus()
    VAR online = UO.Connected
    UO.Print(STR(enabled)+' '+STR(online))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die AR-Einstellung und die tatsächliche Verbindung sind zwei separate Werte.

### Manuelle Verbindung, wenn AR ausgeschaltet ist

```vb
# Manuelle Verbindung, wenn AR ausgeschaltet ist
#
# Liest das Flag für die automatische Wiederverbindung der aktuellen Managersitzung oder des
# globalen Clients.
#
# Integer 1 – automatisches reconnect ist aktiviert; 0 – deaktiviert.

SUB Main()
    # Manuelles Connect ist zulässig, wenn automatisches reconnect deaktiviert ist.

    # Manuelles Connect ist zulässig, wenn automatisches reconnect deaktiviert ist.
    IF UO.GetARStatus() = 0 AND NOT UO.Connected THEN
        UO.Connect()
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Manuelles Connect ist zulässig, wenn automatisches reconnect deaktiviert ist.

---

[ru](API-UO-GetARStatus) · [en](API-UO-GetARStatus-en) · [uk](API-UO-GetARStatus-uk) · [de](API-UO-GetARStatus-de) · [fr](API-UO-GetARStatus-fr) · [it](API-UO-GetARStatus-it) · [es](API-UO-GetARStatus-es) · [zh-tw](API-UO-GetARStatus-zh-tw) · [ja](API-UO-GetARStatus-ja) · [ko](API-UO-GetARStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
