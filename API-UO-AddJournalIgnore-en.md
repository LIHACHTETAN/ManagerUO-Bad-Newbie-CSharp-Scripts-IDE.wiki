# UO.AddJournalIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Adds a local text filter for game log entries ClassicUO.

## Exact syntax

```text
UO.AddJournalIgnore(Str:Any) -> Unit
```

## Parameters

- `Str` — a non-empty text fragment to search within the text of the log entry.

## Returns

`Unit`. The command does not return the number of matches.

## Behavior

- The text is cut off at the edges; no empty line is added. When checking a record, the search for a substring is performed in a case-insensitive manner. The matched entry is hidden locally in the client log; the server does not receive the filter. `UO.ClearJournalIgnore()` clears all added text filters. Already displayed entries are not restored when cleared.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Adds a local text filter for ClassicUO game log entries. At this stage `AddJournalIgnore` are called. The text is cut off at the edges; no empty line is added. When checking a record, the search for a substring is performed in a case-insensitive manner. The matched entry is hidden locally in the client log; the server does not receive the filter. `UO.ClearJournalIgnore()` clears all added text filters. Already displayed entries are not restored when cleared.

```csharp
case "addjournalignore": bridge.AddJournalIgnore(Text(0)); return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. AddJournalIgnore

The `AddJournalIgnore` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void AddJournalIgnore(string text) => Invoke(() => JournalManager.AddYokoIgnoredText(text));
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `AddJournalIgnore`.

#### 3. AddYokoIgnoredText

The `AddYokoIgnoredText` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
internal static void AddYokoIgnoredText(string text)
        {
            if (!string.IsNullOrWhiteSpace(text))
                _yokoIgnoredText.Add(text.Trim());
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; function `AddYokoIgnoredText`.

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

External command result: `Unit`. The command does not return the number of matches.


## Examples

### Hide new posts containing this phrase.

```vb
# Hide new posts containing this phrase.
#
# Adds a local text filter for game log entries ClassicUO.
#
# `Unit`. The command does not return the number of matches.

SUB Main()
    # Hide new posts containing this phrase.

    # Hide new posts containing this phrase.
    UO.AddJournalIgnore('You see')
END SUB
```

**Parameter and execution notes:**

- Hide new posts containing this phrase.

### The filter searches for a substring that is not case sensitive.

```vb
# The filter searches for a substring that is not case sensitive.
#
# Adds a local text filter for game log entries ClassicUO.
#
# `Unit`. The command does not return the number of matches.

SUB Main()
    # The filter searches for a substring that is not case sensitive.

    # The filter searches for a substring that is not case sensitive.
    VAR phrase = 'vendor'
    UO.AddJournalIgnore(phrase)
END SUB
```

**Parameter and execution notes:**

- The filter searches for a substring that is not case sensitive.

### Multiple calls add independent text filters.

```vb
# Multiple calls add independent text filters.
#
# Adds a local text filter for game log entries ClassicUO.
#
# `Unit`. The command does not return the number of matches.

SUB Main()
    # Multiple calls add independent text filters.

    # Multiple calls add independent text filters.
    UO.AddJournalIgnore('You see')
    UO.AddJournalIgnore('vendor')
END SUB
```

**Parameter and execution notes:**

- Multiple calls add independent text filters.

---

[ru](API-UO-AddJournalIgnore) · [en](API-UO-AddJournalIgnore-en) · [uk](API-UO-AddJournalIgnore-uk) · [de](API-UO-AddJournalIgnore-de) · [fr](API-UO-AddJournalIgnore-fr) · [it](API-UO-AddJournalIgnore-it) · [es](API-UO-AddJournalIgnore-es) · [zh-tw](API-UO-AddJournalIgnore-zh-tw) · [ja](API-UO-AddJournalIgnore-ja) · [ko](API-UO-AddJournalIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
