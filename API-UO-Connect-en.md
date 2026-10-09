# UO.Connect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests connection or reconnection of the current client session.

## Exact syntax

```text
UO.Connect() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - There is no return value.

## Behavior

- In a manager session, calls SessionControl.RequestConnect. In the standalone client, the active/prepared connection is left unchanged.
- For GameScene, it plans a saved reconnection so as not to change scene during its Update. In LoginScene, uses the current account and saved password, turns on Reconnect and calls Connect with shard/character remembered even when automatic reconnect is turned off.
- The team is not waiting to enter the world. Check UO.Connected after a separate wait if further actions require a connection.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Requests connection or reconnection of the current client session. At this stage `ConnectClient` are called. In a manager session, calls SessionControl.RequestConnect. In the standalone client, the active/prepared connection is left unchanged. For GameScene, it plans a saved reconnection so as not to change scene during its Update. In LoginScene, it uses the current account and saved password, turns on Reconnect and calls Connect with shard/character saved even when automatic reconnect is turned off. The team is not waiting to enter the world. Check the UO.Connected after a separate wait if further actions require a connection.

```csharp
case "connect": bridge.ConnectClient(); return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. ConnectClient

The `ConnectClient` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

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

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `ConnectClient`.

Result of the external command: Unit - no return value.


## Examples

### Connect

```vb
# Connect
#
# Requests connection or reconnection of the current client session.
#
# Unit - There is no return value.

SUB Main()
    # The call only initiates a connection.

    # The call only initiates a connection.
    UO.Connect()
END SUB
```

**Parameter and execution notes:**

- The call only initiates a connection.

### Connect when there is no connection

```vb
# Connect when there is no connection
#
# Requests connection or reconnection of the current client session.
#
# Unit - There is no return value.

SUB Main()
    # Verification can avoid re-request.

    # Verification can avoid re-request.
    IF NOT UO.Connected THEN
        UO.Connect()
    END IF
END SUB
```

**Parameter and execution notes:**

- Verification can avoid re-request.

### Check status later

```vb
# Check status later
#
# Requests connection or reconnection of the current client session.
#
# Unit - There is no return value.

SUB Main()
    # Waiting for 1000 ms does not guarantee entry; the output shows the actual current flag.

    # Waiting for 1000 ms does not guarantee entry; the output shows the actual current flag.
    UO.Connect()
    WAIT(1000)
    UO.Print(STR(UO.Connected))
END SUB
```

**Parameter and execution notes:**

- Waiting for 1000 ms does not guarantee entry; the output shows the actual current flag.

---

[ru](API-UO-Connect) · [en](API-UO-Connect-en) · [uk](API-UO-Connect-uk) · [de](API-UO-Connect-de) · [fr](API-UO-Connect-fr) · [it](API-UO-Connect-it) · [es](API-UO-Connect-es) · [zh-tw](API-UO-Connect-zh-tw) · [ja](API-UO-Connect-ja) · [ko](API-UO-Connect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
