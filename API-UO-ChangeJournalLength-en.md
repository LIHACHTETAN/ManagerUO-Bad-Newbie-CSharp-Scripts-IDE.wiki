# UO.ChangeJournalLength

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Changes the client log history limit that is retained.

## Exact syntax

```text
UO.ChangeJournalLength(newLength:Any) -> Unit
```

## Parameters

- `newLength` — Number of records to convert to Integer. Runtime limits from below to 1; JournalManager limits from above Constants.MAX_JOURNAL_HISTORY_COUNT.

## Returns

Unit - There is no return value.

## Behavior

- Saves state.JournalLength, then calls SetJournalLength. JournalManager reduces the existing history by deleting the oldest entries up to the new limit. Filtered entries and log display are separate mechanisms.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteLegacyManualAlias

Changes the client log history limit that is retained. At this stage `SetJournalLength` are called. The status of `JournalLength` is read or changed. Saves state.JournalLength, then calls SetJournalLength. JournalManager reduces the existing history by deleting the oldest entries up to the new limit. Filtered entries and log display are separate mechanisms.

```csharp
case "changejournallength": state.JournalLength = Math.Max(1, Arg(0, 100)); bridge.SetJournalLength(state.JournalLength); break;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. SetJournalLength

The `SetJournalLength` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `SetJournalLength` are called.

```csharp
public void SetJournalLength(int length) => Invoke(() => _manager.SetJournalLength(length));
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SetJournalLength`.

#### 3. SetYokoHistoryLimit

The `SetYokoHistoryLimit` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
internal static void SetYokoHistoryLimit(int length)
        {
            _yokoHistoryLimit = Math.Clamp(length, 1, Constants.MAX_JOURNAL_HISTORY_COUNT);
            while (Entries.Count > _yokoHistoryLimit)
                Entries.RemoveFromFront();
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; function `SetYokoHistoryLimit`.

#### 4. SetJournalLength

The `SetJournalLength` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
internal void SetJournalLength(int length)
        {
            _journalLength = Math.Clamp(length, 1, Constants.MAX_JOURNAL_HISTORY_COUNT);
            JournalManager.SetYokoHistoryLimit(_journalLength);
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; function `SetJournalLength`.

Result of the external command: Unit - no return value.


## Examples

### History on 100 records

```vb
# History on 100 records
#
# Changes the client log history limit that is retained.
#
# Unit - There is no return value.

SUB Main()
    # The new limit limits the number of records saved.

    # The new limit limits the number of records saved.
    UO.ChangeJournalLength(100)
END SUB
```

**Parameter and execution notes:**

- The new limit limits the number of records saved.

### Minimal history

```vb
# Minimal history
#
# Changes the client log history limit that is retained.
#
# Unit - There is no return value.

SUB Main()
    # When the limit is reduced, old entries are deleted.

    # When the limit is reduced, old entries are deleted.
    UO.ChangeJournalLength(1)
END SUB
```

**Parameter and execution notes:**

- When the limit is reduced, old entries are deleted.

### Zero input

```vb
# Zero input
#
# Changes the client log history limit that is retained.
#
# Unit - There is no return value.

SUB Main()
    # The zero is normalized to 1 rather than clearing the log.

    # The zero is normalized to 1 rather than clearing the log.
    UO.ChangeJournalLength(0)
END SUB
```

**Parameter and execution notes:**

- The zero is normalized to 1 rather than clearing the log.

---

[ru](API-UO-ChangeJournalLength) · [en](API-UO-ChangeJournalLength-en) · [uk](API-UO-ChangeJournalLength-uk) · [de](API-UO-ChangeJournalLength-de) · [fr](API-UO-ChangeJournalLength-fr) · [it](API-UO-ChangeJournalLength-it) · [es](API-UO-ChangeJournalLength-es) · [zh-tw](API-UO-ChangeJournalLength-zh-tw) · [ja](API-UO-ChangeJournalLength-ja) · [ko](API-UO-ChangeJournalLength-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
