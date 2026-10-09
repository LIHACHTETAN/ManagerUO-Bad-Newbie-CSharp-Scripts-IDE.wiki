# UO.Disconnect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Trennt den aktuellen oder installierten Client-Transport und bereitet Skripts für die erneute Verbindung vor.

## Genaue Syntax

```text
UO.Disconnect() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- Wenn das automatische reconnect ausgeschaltet ist, speichert BeginScriptControlledDisconnect das aufrufende worker für das nachfolgende UO.Connect. Die Managersitzung empfängt RequestDisconnect.
- Der eigenständige Client ruft Socket.Disconnect und PrepareForReconnect auf. Wenn „Global“ aktiviert ist, plant reconnect den gespeicherten Szenenübergang explizit. Der LoginScene löscht popup und gibt Main zurück.
- Die Rückgabe von Unit meldet nicht das Ergebnis der erneuten Verbindung. Der Verbindungsstatus wird separat ausgelesen; Automatische reconnect-Einstellungen können einen neuen Eintrag initiieren.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Trennt den aktuellen oder installierten Client-Transport und bereitet Skripts für die erneute Verbindung vor. Zu diesem Zeitpunkt werden `DisconnectClient` aufgerufen. Wenn automatisches reconnect ausgeschaltet ist, speichert BeginScriptControlledDisconnect das aufrufende worker für späteres UO.Connect. Die Managersitzung empfängt RequestDisconnect. Der eigenständige Client ruft Socket.Disconnect und PrepareForReconnect auf. Wenn „Global“ aktiviert ist, plant reconnect den gespeicherten Szenenübergang explizit. Der LoginScene löscht popup und gibt Main zurück. Return Unit meldet das Ergebnis der erneuten Verbindung nicht. Der Verbindungsstatus wird separat ausgelesen; Die automatischen reconnect-Einstellungen können einen neuen Eintrag veranlassen.

```csharp
case "disconnect": bridge.DisconnectClient(); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. DisconnectClient

Die `DisconnectClient`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `BeginScriptControlledDisconnect` und `PrepareForReconnect` aufgerufen.

```csharp
public void DisconnectClient() => Invoke(() =>
        {
            // With AR enabled, let the automatic disconnect pause resume on
            // login. With AR disabled, this worker must reach its own Connect.
            if (!(_world.SessionControl?.AutoReconnect ?? Settings.GlobalSettings.Reconnect))
                _manager.BeginScriptControlledDisconnect(_scriptKey);
            if (_world.SessionControl is { } session)
            {
                session.RequestDisconnect();
                _manager.PrepareForReconnect();
                return;
            }
            LoginScene loginScene = Client.Game.GetScene<LoginScene>();

            // Disconnect also cancels any active or in-flight transport.
            NetClient.Socket.Disconnect();
            _manager.PrepareForReconnect();

            // Socket.Disconnect detaches its callback, so it does not trigger
            // GameScene's normal connection-loss handler. Schedule the same
            // preserving transition explicitly when automatic reconnect is on.
            // With AR off, keep the worker alive for a later UO.Connect call.
            if (Settings.GlobalSettings.Reconnect)
                Client.Game?.GetScene<GameScene>()?.RequestReconnectPreservingYoko();
            if (loginScene != null)
            {
                loginScene.Reconnect = Settings.GlobalSettings.Reconnect;
                loginScene.PopupMessage = null;
                loginScene.CurrentLoginStep = LoginSteps.Main;
            }
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `DisconnectClient`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Sitzung deaktivieren

```vb
# Sitzung deaktivieren
#
# Trennt den aktuellen oder installierten Client-Transport und bereitet Skripts für die erneute
# Verbindung vor.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Der Befehl bricht sowohl den aktiven als auch den installierten Transport ab.

    # Der Befehl bricht sowohl den aktiven als auch den installierten Transport ab.
    UO.Disconnect()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Befehl bricht sowohl den aktiven als auch den installierten Transport ab.

### Explizite Wiederverbindung

```vb
# Explizite Wiederverbindung
#
# Trennt den aktuellen oder installierten Client-Transport und bereitet Skripts für die erneute
# Verbindung vor.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Wenn AR ausgeschaltet ist, kann der Anrufer von worker selbst Connect erreichen.

    # Wenn AR ausgeschaltet ist, kann der Anrufer von worker selbst Connect erreichen.
    UO.Disconnect()
    WAIT(1000)
    UO.Connect()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Wenn AR ausgeschaltet ist, kann der Anrufer von worker selbst Connect erreichen.

### Trennen Sie nur die verbundene Sitzung

```vb
# Trennen Sie nur die verbundene Sitzung
#
# Trennt den aktuellen oder installierten Client-Transport und bereitet Skripts für die erneute
# Verbindung vor.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Die Bedingung verwendet ein lokales Flag für die aktuelle Sitzung.

    # Die Bedingung verwendet ein lokales Flag für die aktuelle Sitzung.
    IF UO.Connected THEN
        UO.Disconnect()
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Bedingung verwendet ein lokales Flag für die aktuelle Sitzung.

---

[ru](API-UO-Disconnect) · [en](API-UO-Disconnect-en) · [uk](API-UO-Disconnect-uk) · [de](API-UO-Disconnect-de) · [fr](API-UO-Disconnect-fr) · [it](API-UO-Disconnect-it) · [es](API-UO-Disconnect-es) · [zh-tw](API-UO-Disconnect-zh-tw) · [ja](API-UO-Disconnect-ja) · [ko](API-UO-Disconnect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
