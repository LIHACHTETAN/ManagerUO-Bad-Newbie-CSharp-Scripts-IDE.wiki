# UO.DeleteJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Removes lines from the shared local log.

## Exact syntax

```text
UO.DeleteJournal() -> Unit
UO.DeleteJournal(text:Any) -> Unit
```

## Parameters

- `text` — The searched substring or several alternatives via |, for example success|failed. Spaces at the edges of each alternative are removed, empty alternatives are skipped. This is plain text, not a regular expression. Use a non-empty template. Optional only for DeleteJournal: when transferring, matching strings are deleted in a case-insensitive manner; without an argument, the entire buffer is deleted.

## Returns

Unit - no return value. Does not return the number of rows deleted. The hit counter and current script selection are reset.

## Behavior

- The shared buffer is available to all scripts: deleted lines are no longer present. Snapshots previously saved by other scripts may remain, but their index will become -1.
- Without a text filter, the entire buffer Classic UO is cleared, including System. The local log file and server messages are not deleted.
- Primary directory: 

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. DeleteJournal

Removes lines from the shared local log. At this stage `DeleteJournal` are called. The shared buffer is available to all scripts: deleted lines are no longer present. Snapshots previously saved by other scripts may remain, but their index will become -1. Without a text filter, the entire buffer Classic UO is cleared, including System. The local log file and server messages are not deleted. Primary directory: 

```csharp
public void DeleteJournal()
        {
            bridge.DeleteJournal();
            SelectJournalEntry(null);
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `DeleteJournal`.

#### 2. DeleteJournal

The `DeleteJournal` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void DeleteJournal(InjectionValue text) => DeleteJournal((string)text);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `DeleteJournal`.

#### 3. DeleteJournal

The `DeleteJournal` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `DeleteJournal` are called.

```csharp
public void DeleteJournal(string text)
        {
            bridge.DeleteJournal(text);
            SelectJournalEntry(null);
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `DeleteJournal`.

#### 4. DeleteJournal

The `DeleteJournal` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void DeleteJournal() => Invoke(() =>
        {
            JournalManager.Entries.Clear();
            _journalLine = 0;
            _journalMatchCount = 0;
            _lastJournalMatch = null;
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `DeleteJournal`.

#### 5. DeleteJournal

The `DeleteJournal` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void DeleteJournal(string text) => Invoke(() =>
        {
            string[] patterns = SplitPatterns(text);
            for (int i = JournalManager.Entries.Count - 1; i >= 0; --i)
            {
                if (Matches(JournalManager.Entries[i].Text, patterns))
                {
                    JournalManager.Entries.RemoveAt(i);
                }
            }
            _journalLine = Math.Min(_journalLine, JournalManager.Entries.Count);
            _journalMatchCount = 0;
            _lastJournalMatch = null;
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `DeleteJournal`.

Result of the external command: Unit - no return value. Does not return the number of rows deleted. The hit counter and current script selection are reset.


## Examples

### Clear selected log area

```vb
# Clear selected log area
#
# Removes lines from the shared local log.
#
# Unit - no return value. Does not return the number of rows deleted. The hit counter and
# current script selection are reset.

SUB Main()
    # There are no arguments. All lines of the shared buffer are deleted.
    # The last search counter becomes 0; Print may add a new row after clearing.

    # There are no arguments. All lines of the shared buffer are deleted.
    UO.DeleteJournal()
    VAR count = UO.LineCount()
    UO.Print('Search matches after clear: ' + STR(count))
END SUB
```

**Parameter and execution notes:**

- There are no arguments. All lines of the shared buffer are deleted.
- The last search counter becomes 0; Print may add a new row after clearing.

### Clear before waiting

```vb
# Clear before waiting
#
# Removes lines from the shared local log.
#
# Unit - no return value. Does not return the number of rows deleted. The hit counter and
# current script selection are reset.

SUB Main()
    # Clearing occurs before the timestamp is saved. 1000 - limited wait in milliseconds.
    # A timestamp is usually sufficient to exclude old messages; The cleanup also affects other
    # scripts.

    # Clearing occurs before the timestamp is saved. 1000 - limited wait in milliseconds.
    UO.DeleteJournal()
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
# Removes lines from the shared local log.
#
# Unit - no return value. Does not return the number of rows deleted. The hit counter and
# current script selection are reset.

SUB Main()
    # After clearing through the current script index=-1, even if only part of the buffer was
    # deleted.
    # The variable text stores the previously read copy, and GetFoundedText is already cleared.

    # After clearing through the current script index=-1, even if only part of the buffer was deleted.
    VAR text = UO.Journal(0)
    UO.DeleteJournal()
    VAR index = UO.LineIndex()
    UO.Print(STR(index))
END SUB
```

**Parameter and execution notes:**

- After clearing through the current script index=-1, even if only part of the buffer was deleted.
- The variable text stores the previously read copy, and GetFoundedText is already cleared.

### Remove only matching text

```vb
# Remove only matching text
#
# Removes lines from the shared local log.
#
# Unit - no return value. Does not return the number of rows deleted. The hit counter and
# current script selection are reset.

SUB Main()
    # text contains two substrings. Lines from any of them are deleted without taking into account
    # case; the remaining messages remain.
    # found=0 if there are no new suitable messages after deletion. The empty pattern in this
    # implementation matches all strings.

    # text contains two substrings. Lines from any of them are deleted without taking into account case; the remaining messages remain.
    UO.DeleteJournal('notice|warning')
    VAR found = UO.InJournal('notice|warning', -1)
    UO.Print(STR(found))
END SUB
```

**Parameter and execution notes:**

- text contains two substrings. Lines from any of them are deleted without taking into account case; the remaining messages remain.
- found=0 if there are no new suitable messages after deletion. The empty pattern in this implementation matches all strings.

---

[ru](API-UO-DeleteJournal) · [en](API-UO-DeleteJournal-en) · [uk](API-UO-DeleteJournal-uk) · [de](API-UO-DeleteJournal-de) · [fr](API-UO-DeleteJournal-fr) · [it](API-UO-DeleteJournal-it) · [es](API-UO-DeleteJournal-es) · [zh-tw](API-UO-DeleteJournal-zh-tw) · [ja](API-UO-DeleteJournal-ja) · [ko](API-UO-DeleteJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
