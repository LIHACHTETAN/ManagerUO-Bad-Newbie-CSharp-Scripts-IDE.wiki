# UO.Connect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert die Verbindung oder erneute Verbindung der aktuellen Clientsitzung an.

## Genaue Syntax

```text
UO.Connect() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- Ruft in einer Managersitzung SessionControl.RequestConnect auf. Im Standalone-Client bleibt die aktive/vorbereitete Verbindung unverändert.
- Für GameScene plant es eine gespeicherte Wiederverbindung, um scene während seines Update nicht zu ändern. Verwendet in LoginScene das aktuelle Konto und das gespeicherte Passwort, schaltet Reconnect ein und ruft Connect auf, wobei shard/character gespeichert wird, auch wenn automatisches reconnect ausgeschaltet ist.
- Das Team wartet nicht darauf, die Welt zu betreten. Überprüfen Sie UO.Connected nach einer separaten Wartezeit, ob für weitere Aktionen eine Verbindung erforderlich ist.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Fordert die Verbindung oder erneute Verbindung der aktuellen Clientsitzung an. Zu diesem Zeitpunkt werden `ConnectClient` aufgerufen. Ruft in einer Managersitzung SessionControl.RequestConnect auf. Im Standalone-Client bleibt die aktive/vorbereitete Verbindung unverändert. Für GameScene plant es eine gespeicherte Wiederverbindung, um scene während seines Update nicht zu ändern. In LoginScene verwendet es das aktuelle Konto und das gespeicherte Passwort, schaltet Reconnect ein und ruft Connect mit gespeichertem shard/character auf, auch wenn die automatische reconnect ausgeschaltet ist. Das Team wartet nicht darauf, die Welt zu betreten. Überprüfen Sie den UO.Connected nach einer separaten Wartezeit, ob für weitere Aktionen eine Verbindung erforderlich ist.

```csharp
case "connect": bridge.ConnectClient(); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. ConnectClient

Die `ConnectClient`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void ConnectClient() => Invoke(() =>
        {
            if (_world.SessionControl is { } session)
            {
                session.RequestConnect();
                return;
            }
            if (NetClient.Socket.IsConnected || NetClient.Socket.IsConnecting)
                return;

            LoginScene loginScene = Client.Game.GetScene<LoginScene>();

            if (loginScene == null)
            {
                GameScene gameScene = Client.Game.GetScene<GameScene>();
                if (gameScene != null)
                {
                    // This API normally runs from YokoScripts.Update inside
                    // GameScene.Update. Replacing the scene reentrantly would
                    // clear the world underneath the remainder of that frame.
                    gameScene.RequestReconnectPreservingYoko();
                    return;
                }

                loginScene = new LoginScene(_world);
                Client.Game.SetScene(loginScene);
            }

            string account = !string.IsNullOrEmpty(LoginScene.Account)
                ? LoginScene.Account
                : Settings.GlobalSettings.Username;
            string password = LoginScene.ResolveReconnectPassword(account);

            // UO.Connect means reconnect the current character, including the
            // remembered shard/character selection, even when global automatic
            // reconnect is disabled.
            loginScene.Reconnect = true;
            loginScene.Connect(
                account,
                password
            );
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `ConnectClient`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Verbinden

```vb
# Verbinden
#
# Fordert die Verbindung oder erneute Verbindung der aktuellen Clientsitzung an.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Durch den Anruf wird lediglich eine Verbindung aufgebaut.

    # Durch den Anruf wird lediglich eine Verbindung aufgebaut.
    UO.Connect()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Durch den Anruf wird lediglich eine Verbindung aufgebaut.

### Stellen Sie eine Verbindung her, wenn keine Verbindung besteht

```vb
# Stellen Sie eine Verbindung her, wenn keine Verbindung besteht
#
# Fordert die Verbindung oder erneute Verbindung der aktuellen Clientsitzung an.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Durch die Überprüfung kann eine erneute Anfrage vermieden werden.

    # Durch die Überprüfung kann eine erneute Anfrage vermieden werden.
    IF NOT UO.Connected THEN
        UO.Connect()
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Durch die Überprüfung kann eine erneute Anfrage vermieden werden.

### Überprüfen Sie den Status später

```vb
# Überprüfen Sie den Status später
#
# Fordert die Verbindung oder erneute Verbindung der aktuellen Clientsitzung an.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Das Warten auf 1000 ms garantiert keinen Eintritt; Die Ausgabe zeigt das tatsächliche aktuelle
    # Flag.

    # Das Warten auf 1000 ms garantiert keinen Eintritt; Die Ausgabe zeigt das tatsächliche aktuelle Flag.
    UO.Connect()
    WAIT(1000)
    UO.Print(STR(UO.Connected))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Warten auf 1000 ms garantiert keinen Eintritt; Die Ausgabe zeigt das tatsächliche aktuelle Flag.

---

[ru](API-UO-Connect) · [en](API-UO-Connect-en) · [uk](API-UO-Connect-uk) · [de](API-UO-Connect-de) · [fr](API-UO-Connect-fr) · [it](API-UO-Connect-it) · [es](API-UO-Connect-es) · [zh-tw](API-UO-Connect-zh-tw) · [ja](API-UO-Connect-ja) · [ko](API-UO-Connect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
