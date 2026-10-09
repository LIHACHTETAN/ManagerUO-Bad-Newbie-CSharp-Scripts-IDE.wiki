# UO.AddChatUserIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Adds the sender's name to the local log message filtering list. The filter operates on this client and does not send a request to the server.

## Exact syntax

```text
UO.AddChatUserIgnore(UserName:Any) -> Unit
```

## Parameters

- `UserName` — log sender's name. A value that is empty or contains spaces is ignored; edge spaces are removed.

## Returns

`Unit`. The command does not return a successful addition.

## Behavior

- The sender name comparison is not case sensitive. Messages from a matched name are hidden by a local log filter; This is not blocking a player on the server. `UO.ClearChatUserIgnore()` clears the entire local list of names. Clearing the filter does not restore records that have already been excluded from display.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Adds the sender's name to the local log message filtering list. The filter operates on this client and does not send a request to the server. At this stage `AddChatUserIgnore` are called. The sender name comparison is not case sensitive. Messages from a matched name are hidden by a local log filter; This is not blocking a player on the server. `UO.ClearChatUserIgnore()` clears the entire local list of names. Clearing the filter does not restore records that have already been excluded from display.

```csharp
case "addchatuserignore": bridge.AddChatUserIgnore(Text(0)); return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. AddChatUserIgnore

The `AddChatUserIgnore` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void AddChatUserIgnore(string name) => Invoke(() => JournalManager.AddYokoIgnoredUser(name));
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `AddChatUserIgnore`.

#### 3. AddYokoIgnoredUser

The `AddYokoIgnoredUser` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
internal static void AddYokoIgnoredUser(string name)
        {
            if (!string.IsNullOrWhiteSpace(name))
                _yokoIgnoredUsers.Add(name.Trim());
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; function `AddYokoIgnoredUser`.

#### 4. ShouldDisplay

The `ShouldDisplay` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
internal static bool ShouldDisplay(JournalEntry entry)
        {
            if (entry == null)
                return false;
            if (!string.IsNullOrWhiteSpace(entry.Name) && _yokoIgnoredUsers.Contains(entry.Name.Trim()))
                return false;
            foreach (string ignored in _yokoIgnoredText)
            {
                if ((entry.Text ?? string.Empty).IndexOf(ignored, StringComparison.OrdinalIgnoreCase) >= 0)
                    return false;
            }
            return true;
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; function `ShouldDisplay`.

External command result: `Unit`. The command does not return a successful addition.


## Examples

### Hide new log entries under this name in the current tenant.

```vb
# Hide new log entries under this name in the current tenant.
#
# Adds the sender's name to the local log message filtering list. The filter operates on this
# client and does not send a request to the server.
#
# `Unit`. The command does not return a successful addition.

SUB Main()
    # Hide new log entries under this name in the current tenant.

    # Hide new log entries under this name in the current tenant.
    UO.AddChatUserIgnore('ExampleVendor')
END SUB
```

**Parameter and execution notes:**

- Hide new log entries under this name in the current tenant.

### Pass the name via a string variable.

```vb
# Pass the name via a string variable.
#
# Adds the sender's name to the local log message filtering list. The filter operates on this
# client and does not send a request to the server.
#
# `Unit`. The command does not return a successful addition.

SUB Main()
    # Pass the name via a string variable.

    # Pass the name via a string variable.
    VAR sender = 'ExampleVendor'
    UO.AddChatUserIgnore(sender)
END SUB
```

**Parameter and execution notes:**

- Pass the name via a string variable.

### Add two names to the local filter; the call does not block them on the server.

```vb
# Add two names to the local filter; the call does not block them on the server.
#
# Adds the sender's name to the local log message filtering list. The filter operates on this
# client and does not send a request to the server.
#
# `Unit`. The command does not return a successful addition.

SUB Main()
    # Add two names to the local filter; the call does not block them on the server.

    # Add two names to the local filter; the call does not block them on the server.
    UO.AddChatUserIgnore('ExampleVendor')
    UO.AddChatUserIgnore('ExamplePlayer')
END SUB
```

**Parameter and execution notes:**

- Add two names to the local filter; the call does not block them on the server.

---

[ru](API-UO-AddChatUserIgnore) · [en](API-UO-AddChatUserIgnore-en) · [uk](API-UO-AddChatUserIgnore-uk) · [de](API-UO-AddChatUserIgnore-de) · [fr](API-UO-AddChatUserIgnore-fr) · [it](API-UO-AddChatUserIgnore-it) · [es](API-UO-AddChatUserIgnore-es) · [zh-tw](API-UO-AddChatUserIgnore-zh-tw) · [ja](API-UO-AddChatUserIgnore-ja) · [ko](API-UO-AddChatUserIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
