# UO.ChangeProfile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Changes the selected profile for the next self-client connection when the session is disconnected.

## Exact syntax

```text
UO.ChangeProfile(Name:Any) -> Any
```

## Parameters

- `ProfileName` — The name of the saved profile/character resolved by TryResolveProfileCharacter for the selected shard. An empty/unknown name gives -4.
- `Name` — The name of the saved profile/character resolved by TryResolveProfileCharacter for the selected shard. An empty/unknown name gives -4.

## Returns

Integer: 0 - the choice is prepared; -2 — manager session or connection/game world is active; -3 - more than one script is executed; -4 - profile name/shard is not allowed.

## Behavior

- ChangeProfile transmits empty shard/character; ExtChangeProfile allows explicit shard and character. In the manager session, you need to select another session in ClassicUO Manager - the running session saves its profile.
- If successful, saves and unloads the current profile, changes LastServerName, saves the settings and assigns the next character. The connection itself does not start; Connect is called for it separately.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Changes the selected profile for the next self-client connection when the session is disconnected. At this stage `ChangeProfileSelection` are called. ChangeProfile transmits empty shard/character; ExtChangeProfile allows explicit shard and character. In the manager session, you need to select another session in ClassicUO Manager - the running session saves its profile. If successful, saves and unloads the current profile, changes LastServerName, saves the settings and assigns the next character. The connection itself does not start; Connect is called for it separately.

```csharp
case "changeprofile":
                    return new InjectionValue(bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. ChangeProfileSelection

The `ChangeProfileSelection` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int ChangeProfileSelection(string profileName, string shardName, string characterName) => Invoke(() =>
        {
            if (_world.SessionControl != null)
            {
                ReportStatus("Choose another profile in ClassicUO Manager. A running session keeps its own profile.");
                return -2;
            }
            if (NetClient.Socket.IsConnected || NetClient.Socket.IsConnecting || _world.InGame)
                return -2;
            if (_manager.RunningScriptCount > 1)
                return -3;
            if (string.IsNullOrWhiteSpace(profileName))
                return -4;

            string targetShard = !string.IsNullOrWhiteSpace(shardName)
                ? shardName.Trim()
                : !string.IsNullOrWhiteSpace(ProfileManager.CurrentProfile?.ServerName)
                    ? ProfileManager.CurrentProfile.ServerName
                    : !string.IsNullOrWhiteSpace(_world.ServerName) && _world.ServerName != "_"
                        ? _world.ServerName
                        : Settings.GlobalSettings.LastServerName;
            if (string.IsNullOrWhiteSpace(targetShard))
                return -4;

            if (!ProfileManager.TryResolveProfileCharacter(targetShard, profileName.Trim(), out string storedCharacter))
                return -4;

            string targetCharacter = !string.IsNullOrWhiteSpace(characterName)
                ? characterName.Trim()
                : storedCharacter;

            ProfileManager.SaveCurrentProfile();
            ProfileManager.UnLoadProfile();
            Settings.GlobalSettings.LastServerName = targetShard;
            Settings.GlobalSettings.Save();
            if (!string.IsNullOrWhiteSpace(targetCharacter))
                LastCharacterManager.OverrideLastCharacter(targetCharacter, false);
            return 0;
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `ChangeProfileSelection`.

Result of the external command: Integer: 0 - the choice is prepared; -2 — manager session or connection/game world is active; -3 - more than one script is executed; -4 - profile name/shard is not allowed.


## Examples

### Check fault code

```vb
# Check fault code
#
# Changes the selected profile for the next self-client connection when the session is
# disconnected.
#
# Integer: 0 - the choice is prepared; -2 — manager session or connection/game world is active;
# -3 - more than one script is executed; -4 - profile name/shard is not allowed.

SUB Main()
    # Use the actual saved profile name; a negative code describes a failure.

    # Use the actual saved profile name; a negative code describes a failure.
    VAR status = UO.ChangeProfile('ExampleProfile')
    UO.Print(STR(status))
END SUB
```

**Parameter and execution notes:**

- Use the actual saved profile name; a negative code describes a failure.

### Empty name

```vb
# Empty name
#
# Changes the selected profile for the next self-client connection when the session is
# disconnected.
#
# Integer: 0 - the choice is prepared; -2 — manager session or connection/game world is active;
# -3 - more than one script is executed; -4 - profile name/shard is not allowed.

SUB Main()
    # A disabled standalone client with no other violation returns -4 for an empty name.

    # A disabled standalone client with no other violation returns -4 for an empty name.
    VAR status = UO.ChangeProfile('')
    UO.Print(STR(status))
END SUB
```

**Parameter and execution notes:**

- A disabled standalone client with no other violation returns -4 for an empty name.

### Connection after successful selection

```vb
# Connection after successful selection
#
# Changes the selected profile for the next self-client connection when the session is
# disconnected.
#
# Integer: 0 - the choice is prepared; -2 — manager session or connection/game world is active;
# -3 - more than one script is executed; -4 - profile name/shard is not allowed.

SUB Main()
    # Connect is called only after the code 0; The server response has not yet been confirmed.

    # Connect is called only after the code 0; The server response has not yet been confirmed.
    VAR status = UO.ChangeProfile('ExampleProfile')
    IF status = 0 THEN
        UO.Connect()
    END IF
END SUB
```

**Parameter and execution notes:**

- Connect is called only after the code 0; The server response has not yet been confirmed.

---

[ru](API-UO-ChangeProfile) · [en](API-UO-ChangeProfile-en) · [uk](API-UO-ChangeProfile-uk) · [de](API-UO-ChangeProfile-de) · [fr](API-UO-ChangeProfile-fr) · [it](API-UO-ChangeProfile-it) · [es](API-UO-ChangeProfile-es) · [zh-tw](API-UO-ChangeProfile-zh-tw) · [ja](API-UO-ChangeProfile-ja) · [ko](API-UO-ChangeProfile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
