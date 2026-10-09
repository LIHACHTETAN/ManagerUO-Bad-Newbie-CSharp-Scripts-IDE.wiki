# UO.ClearJournalIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Removes all text filters JournalManager.

## Exact syntax

```text
UO.ClearJournalIgnore() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - There is no return value.

## Behavior

- Removing filters does not delete history or cancel AddChatUserIgnore name filters.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Removes all JournalManager text filters. At this stage `ClearJournalIgnore` are called. Removing filters does not delete history or cancel AddChatUserIgnore name filters.

```csharp
case "clearjournalignore": bridge.ClearJournalIgnore(); return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. ClearJournalIgnore

The `ClearJournalIgnore` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void ClearJournalIgnore() => Invoke(JournalManager.ClearYokoIgnoredText);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `ClearJournalIgnore`.

#### 3. ClearYokoIgnoredText

The `ClearYokoIgnoredText` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
internal static void ClearYokoIgnoredText() => _yokoIgnoredText.Clear();
```

Project source: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; function `ClearYokoIgnoredText`.

Result of the external command: Unit - no return value.


## Examples

### Clear state

```vb
# Clear state
#
# Removes all text filters JournalManager.
#
# Unit - There is no return value.

SUB Main()
    # Removes all text filters JournalManager.

    # Removes all text filters JournalManager.
    UO.ClearJournalIgnore()
END SUB
```

**Parameter and execution notes:**

- Removes all text filters JournalManager.

### Clear after setup

```vb
# Clear after setup
#
# Removes all text filters JournalManager.
#
# Unit - There is no return value.

SUB Main()
    # Allow the text You see to be displayed again.

    # Allow the text You see to be displayed again.
    UO.AddJournalIgnore('You see')
    UO.ClearJournalIgnore()
END SUB
```

**Parameter and execution notes:**

- Allow the text You see to be displayed again.

### Re-cleaning

```vb
# Re-cleaning
#
# Removes all text filters JournalManager.
#
# Unit - There is no return value.

SUB Main()
    # Clearing an empty set is acceptable and does not create a new setting.

    # Clearing an empty set is acceptable and does not create a new setting.
    UO.ClearJournalIgnore()
    UO.ClearJournalIgnore()
END SUB
```

**Parameter and execution notes:**

- Clearing an empty set is acceptable and does not create a new setting.

---

[ru](API-UO-ClearJournalIgnore) · [en](API-UO-ClearJournalIgnore-en) · [uk](API-UO-ClearJournalIgnore-uk) · [de](API-UO-ClearJournalIgnore-de) · [fr](API-UO-ClearJournalIgnore-fr) · [it](API-UO-ClearJournalIgnore-it) · [es](API-UO-ClearJournalIgnore-es) · [zh-tw](API-UO-ClearJournalIgnore-zh-tw) · [ja](API-UO-ClearJournalIgnore-ja) · [ko](API-UO-ClearJournalIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
