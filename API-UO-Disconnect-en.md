# UO.Disconnect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Disconnects the current or installed client transport and prepares scripts for reconnection.

## Exact syntax

```text
UO.Disconnect() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - There is no return value.

## Behavior

- If automatic reconnect is turned off, BeginScriptControlledDisconnect saves the calling worker for the subsequent UO.Connect. The manager session receives RequestDisconnect.
- The standalone client calls Socket.Disconnect and PrepareForReconnect. When global is enabled, reconnect explicitly schedules the saved scene transition. The LoginScene clears popup and returns Main.
- Returning Unit does not report the result of the reconnection. The connection status is read separately; automatic reconnect settings can initiate a new entry.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Disconnects the current or installed client transport and prepares scripts for reconnection. At this stage `DisconnectClient` are called. If automatic reconnect is turned off, BeginScriptControlledDisconnect saves the calling worker for later UO.Connect. The manager session receives RequestDisconnect. The standalone client calls Socket.Disconnect and PrepareForReconnect. When global is enabled, reconnect explicitly schedules the saved scene transition. The LoginScene clears popup and returns Main. Return Unit does not report the result of the reconnection. The connection status is read separately; The automatic reconnect settings can initiate a new entry.

```csharp
case "disconnect": bridge.DisconnectClient(); return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. DisconnectClient

The `DisconnectClient` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage, `BeginScriptControlledDisconnect`, `PrepareForReconnect` are called.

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

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `DisconnectClient`.

Result of the external command: Unit - no return value.


## Examples

### Disable session

```vb
# Disable session
#
# Disconnects the current or installed client transport and prepares scripts for reconnection.
#
# Unit - There is no return value.

SUB Main()
    # The command cancels both the active and the installed transport.

    # The command cancels both the active and the installed transport.
    UO.Disconnect()
END SUB
```

**Parameter and execution notes:**

- The command cancels both the active and the installed transport.

### Explicit reconnection

```vb
# Explicit reconnection
#
# Disconnects the current or installed client transport and prepares scripts for reconnection.
#
# Unit - There is no return value.

SUB Main()
    # When AR is turned off, the caller of worker can reach Connect himself.

    # When AR is turned off, the caller of worker can reach Connect himself.
    UO.Disconnect()
    WAIT(1000)
    UO.Connect()
END SUB
```

**Parameter and execution notes:**

- When AR is turned off, the caller of worker can reach Connect himself.

### Disconnect only the connected session

```vb
# Disconnect only the connected session
#
# Disconnects the current or installed client transport and prepares scripts for reconnection.
#
# Unit - There is no return value.

SUB Main()
    # The condition uses a local flag for the current session.

    # The condition uses a local flag for the current session.
    IF UO.Connected THEN
        UO.Disconnect()
    END IF
END SUB
```

**Parameter and execution notes:**

- The condition uses a local flag for the current session.

---

[ru](API-UO-Disconnect) · [en](API-UO-Disconnect-en) · [uk](API-UO-Disconnect-uk) · [de](API-UO-Disconnect-de) · [fr](API-UO-Disconnect-fr) · [it](API-UO-Disconnect-it) · [es](API-UO-Disconnect-es) · [zh-tw](API-UO-Disconnect-zh-tw) · [ja](API-UO-Disconnect-ja) · [ko](API-UO-Disconnect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
