# UO.GetCharsListForShard

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Returns the character names of the current shard known to the client.

## Exact syntax

```text
UO.GetCharsListForShard() -> Any
```

## Parameters

No parameters.

## Returns

Array lines. There are no known names and the current character is an empty array.

## Behavior

- The manager session reads SessionControl.Characters. standalone uses LastCharacterManager first for account/server; if the list is empty, read LoginScene.Characters without empty names; then the current Player.Name is used as the only element.
- These are locally famous names; the command does not request a complete list from the server and does not guarantee the freshness of the cache.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Returns the character names of the current shard known to the client. At this stage `GetCharactersForCurrentShard` are called. The manager session reads SessionControl.Characters. standalone uses LastCharacterManager for account/server first; if the list is empty, read LoginScene.Characters without empty names; then the current Player.Name is used as the only element. These are locally famous names; the command does not request a complete list from the server and does not guarantee the freshness of the cache.

```csharp
case "getcharslistforshard": return StringArray(bridge.GetCharactersForCurrentShard());
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. StringArray

The `StringArray` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
private static InjectionValue StringArray(IEnumerable<string> values)
            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `StringArray`.

#### 3. StringArray

The `StringArray` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
return StringArray(lines);
        }


        private int GetJournalStartAge(InjectionValue value)
        {
            double raw = value.Kind == InjectionValueKind.Decimal ? value.Decimal : NumberConversions.ToInt(value);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `StringArray`.

#### 4. GetCharactersForCurrentShard

The `GetCharactersForCurrentShard` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `ResolveProfileServerName` are called.

```csharp
public string[] GetCharactersForCurrentShard() => Invoke(() =>
        {
            if (_world.SessionControl is { } session)
                return session.Characters;
            string account = !string.IsNullOrEmpty(LoginScene.Account)
                ? LoginScene.Account
                : Settings.GlobalSettings.Username;
            string server = _world.ResolveProfileServerName();
            string[] known = LastCharacterManager.GetKnownCharacters(account, server);
            if (known.Length != 0)
                return known;

            LoginScene loginScene = Client.Game?.GetScene<LoginScene>();
            if (loginScene?.Characters != null)
            {
                string[] current = loginScene.Characters
                    .Where(name => !string.IsNullOrWhiteSpace(name))
                    .ToArray();
                if (current.Length != 0)
                    return current;
            }

            string currentName = _world.Player?.Name ?? string.Empty;
            return string.IsNullOrWhiteSpace(currentName)
                ? Array.Empty<string>()
                : new[] { currentName };
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetCharactersForCurrentShard`.

Result of the external command: Array lines. There are no known names and the current character is an empty array.


## Examples

### Print names

```vb
# Print names
#
# Returns the character names of the current shard known to the client.
#
# Array lines. There are no known names and the current character is an empty array.

SUB Main()
    # The loop operates on an actual array of known names.

    # The loop operates on an actual array of known names.
    VAR names = UO.GetCharsListForShard()
    FOR i = 0 TO GetArrayLength(names)-1
        UO.Print(names[i])
    NEXT
END SUB
```

**Parameter and execution notes:**

- The loop operates on an actual array of known names.

### First known name

```vb
# First known name
#
# Returns the character names of the current shard known to the client.
#
# Array lines. There are no known names and the current character is an empty array.

SUB Main()
    # The 0 index is used only for a non-empty array.

    # The 0 index is used only for a non-empty array.
    VAR names = UO.GetCharsListForShard()
    IF GetArrayLength(names) > 0 THEN
        UO.Print(names[0])
    END IF
END SUB
```

**Parameter and execution notes:**

- The 0 index is used only for a non-empty array.

### Number of names

```vb
# Number of names
#
# Returns the character names of the current shard known to the client.
#
# Array lines. There are no known names and the current character is an empty array.

SUB Main()
    # The list size does not indicate the number of account slots on the server.

    # The list size does not indicate the number of account slots on the server.
    VAR names = UO.GetCharsListForShard()
    UO.Print(STR(GetArrayLength(names)))
END SUB
```

**Parameter and execution notes:**

- The list size does not indicate the number of account slots on the server.

---

[ru](API-UO-GetCharsListForShard) · [en](API-UO-GetCharsListForShard-en) · [uk](API-UO-GetCharsListForShard-uk) · [de](API-UO-GetCharsListForShard-de) · [fr](API-UO-GetCharsListForShard-fr) · [it](API-UO-GetCharsListForShard-it) · [es](API-UO-GetCharsListForShard-es) · [zh-tw](API-UO-GetCharsListForShard-zh-tw) · [ja](API-UO-GetCharsListForShard-ja) · [ko](API-UO-GetCharsListForShard-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
