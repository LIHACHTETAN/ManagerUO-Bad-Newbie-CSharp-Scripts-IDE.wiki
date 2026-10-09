# UO.ClearSystemJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Removes rows with author name System.

## Exact syntax

```text
UO.ClearSystemJournal() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no return value. Does not return the number of rows deleted. The hit counter and current script selection are reset.

## Behavior

- The shared buffer is available to all scripts: deleted lines are no longer present. Snapshots previously saved by other scripts may remain, but their index will become -1.
- System is recognized by the author's name, case insensitive; this is the general log filter ClassicUO.
- Primary directory: 

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Removes rows with author name System. At this stage `DeleteSystemJournal` are called. The shared buffer is available to all scripts: deleted lines are no longer present. Snapshots previously saved by other scripts may remain, but their index will become -1. System is recognized by the author's name, case insensitive; This is the general log filter ClassicUO. Primary directory: 

```csharp
case "clearsystemjournal": bridge.DeleteSystemJournal(); SelectJournalEntry(null); return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. SelectJournalEntry

The `SelectJournalEntry` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
private void SelectJournalEntry(JournalEntrySnapshot entry)
        {
            selectedJournalEntry = entry;
            foundedTextIndex = entry?.Index ?? -1;
            foundedTextId = -1;
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `SelectJournalEntry`.

#### 3. DeleteSystemJournal

The `DeleteSystemJournal` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void DeleteSystemJournal() => Invoke(() =>
        {
            for (int i = JournalManager.Entries.Count - 1; i >= 0; --i)
            {
                if (string.Equals(JournalManager.Entries[i].Name, "System", StringComparison.OrdinalIgnoreCase))
                {
                    JournalManager.Entries.RemoveAt(i);
                }
            }
            _journalLine = Math.Min(_journalLine, JournalManager.Entries.Count);
            _journalMatchCount = 0;
            _lastJournalMatch = null;
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `DeleteSystemJournal`.

Result of the external command: Unit - no return value. Does not return the number of rows deleted. The hit counter and current script selection are reset.


## Examples

### Clear selected log area

```vb
# Clear selected log area
#
# Removes rows with author name System.
#
# Unit - no return value. Does not return the number of rows deleted. The hit counter and
# current script selection are reset.

SUB Main()
    # There are no arguments. Only rows System are deleted.
    # The last search counter becomes 0; Print may add a new row after clearing.

    # There are no arguments. Only rows System are deleted.
    UO.ClearSystemJournal()
    VAR count = UO.LineCount()
    UO.Print('Search matches after clear: ' + STR(count))
END SUB
```

**Parameter and execution notes:**

- There are no arguments. Only rows System are deleted.
- The last search counter becomes 0; Print may add a new row after clearing.

### Clear before waiting

```vb
# Clear before waiting
#
# Removes rows with author name System.
#
# Unit - no return value. Does not return the number of rows deleted. The hit counter and
# current script selection are reset.

SUB Main()
    # Clearing occurs before the timestamp is saved. 1000 - limited wait in milliseconds.
    # A timestamp is usually sufficient to exclude old messages; The cleanup also affects other
    # scripts.

    # Clearing occurs before the timestamp is saved. 1000 - limited wait in milliseconds.
    UO.ClearSystemJournal()
    VAR started = Now()
    VAR found = UO.WaitJournalLine(started, 'notice', 1000)
    UO.Print(STR(found))
END SUB
```

**Parameter and execution notes:**

- Clearing occurs before the timestamp is saved. 1000 - limited wait in milliseconds.
- A timestamp is usually sufficient to exclude old messages; The cleanup also affects other scripts.

### Check Reset Selected Entry

```vb
# Check Reset Selected Entry
#
# Removes rows with author name System.
#
# Unit - no return value. Does not return the number of rows deleted. The hit counter and
# current script selection are reset.

SUB Main()
    # After clearing through the current script index=-1, even if only part of the buffer was
    # deleted.
    # The variable text stores the previously read copy, and GetFoundedText is already cleared.

    # After clearing through the current script index=-1, even if only part of the buffer was deleted.
    VAR text = UO.Journal(0)
    UO.ClearSystemJournal()
    VAR index = UO.LineIndex()
    UO.Print(STR(index))
END SUB
```

**Parameter and execution notes:**

- After clearing through the current script index=-1, even if only part of the buffer was deleted.
- The variable text stores the previously read copy, and GetFoundedText is already cleared.

---

[ru](API-UO-ClearSystemJournal) · [en](API-UO-ClearSystemJournal-en) · [uk](API-UO-ClearSystemJournal-uk) · [de](API-UO-ClearSystemJournal-de) · [fr](API-UO-ClearSystemJournal-fr) · [it](API-UO-ClearSystemJournal-it) · [es](API-UO-ClearSystemJournal-es) · [zh-tw](API-UO-ClearSystemJournal-zh-tw) · [ja](API-UO-ClearSystemJournal-ja) · [ko](API-UO-ClearSystemJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
