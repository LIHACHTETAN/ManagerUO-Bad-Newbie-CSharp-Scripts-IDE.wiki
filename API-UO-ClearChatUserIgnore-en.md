# UO.ClearChatUserIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Removes all case-insensitive sender name filters JournalManager.

## Exact syntax

```text
UO.ClearChatUserIgnore() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - There is no return value.

## Behavior

- Removing filters does not delete history entries or cancel AddJournalIgnore text filters.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Removes all case-insensitive sender name filters JournalManager. At this stage `ClearChatUserIgnore` are called. Removing filters does not delete history entries or cancel AddJournalIgnore text filters.

```csharp
case "clearchatuserignore": bridge.ClearChatUserIgnore(); return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. ClearChatUserIgnore

The `ClearChatUserIgnore` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void ClearChatUserIgnore() => Invoke(JournalManager.ClearYokoIgnoredUsers);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `ClearChatUserIgnore`.

#### 3. ClearYokoIgnoredUsers

The `ClearYokoIgnoredUsers` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
internal static void ClearYokoIgnoredUsers() => _yokoIgnoredUsers.Clear();
```

Project source: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; function `ClearYokoIgnoredUsers`.

Result of the external command: Unit - no return value.


## Examples

### Clear state

```vb
# Clear state
#
# Removes all case-insensitive sender name filters JournalManager.
#
# Unit - There is no return value.

SUB Main()
    # Removes all case-insensitive sender name filters JournalManager.

    # Removes all case-insensitive sender name filters JournalManager.
    UO.ClearChatUserIgnore()
END SUB
```

**Parameter and execution notes:**

- Removes all case-insensitive sender name filters JournalManager.

### Clear after setup

```vb
# Clear after setup
#
# Removes all case-insensitive sender name filters JournalManager.
#
# Unit - There is no return value.

SUB Main()
    # Allow messages to be displayed again on behalf of Vendor.

    # Allow messages to be displayed again on behalf of Vendor.
    UO.AddChatUserIgnore('Vendor')
    UO.ClearChatUserIgnore()
END SUB
```

**Parameter and execution notes:**

- Allow messages to be displayed again on behalf of Vendor.

### Re-cleaning

```vb
# Re-cleaning
#
# Removes all case-insensitive sender name filters JournalManager.
#
# Unit - There is no return value.

SUB Main()
    # Clearing an empty set is acceptable and does not create a new setting.

    # Clearing an empty set is acceptable and does not create a new setting.
    UO.ClearChatUserIgnore()
    UO.ClearChatUserIgnore()
END SUB
```

**Parameter and execution notes:**

- Clearing an empty set is acceptable and does not create a new setting.

---

[ru](API-UO-ClearChatUserIgnore) · [en](API-UO-ClearChatUserIgnore-en) · [uk](API-UO-ClearChatUserIgnore-uk) · [de](API-UO-ClearChatUserIgnore-de) · [fr](API-UO-ClearChatUserIgnore-fr) · [it](API-UO-ClearChatUserIgnore-it) · [es](API-UO-ClearChatUserIgnore-es) · [zh-tw](API-UO-ClearChatUserIgnore-zh-tw) · [ja](API-UO-ClearChatUserIgnore-ja) · [ko](API-UO-ClearChatUserIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
