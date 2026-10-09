# UO.WaitingForJournalText

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Expects text with additional comparison modes and optional skill/item launch.

## Exact syntax

```text
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer, skillNameOrObjectId:Any) -> Unit
```

## Parameters

- `startTime` — Mandatory label Now(), Integer milliseconds from the start of runtime. Lines with a label not less than startTime are checked; 0 includes entries with a zero label.
- `maxDelay` — Mandatory maximum wait time in milliseconds. 0 and negative values ​​mean one immediate pass rather than an infinite wait.
- `text` — The searched substring or several alternatives via |, for example success|failed. Spaces at the edges of each alternative are removed, empty alternatives are skipped. This is plain text, not a regular expression. Use a non-empty template.
- `equals` — Optional Integer: 0 (default) - substring; non-zero value - all text must match one alternative.
- `ignoreCase` — Optional Integer: 0 (default) - case sensitive; non-zero - ignore.
- `skillNameOrObjectId` — Optional skill by name, serial/hex-string or resolvable object alias. The name of the skill is recognized first, otherwise the object is used. 0/empty string disables the action. The skill/item is triggered once before searching.

## Returns

Unit - no return value, do not assign the call to a variable. After completion GetFoundedTextIndex >= 0 means that the selected entry is still available; -1 - not found/record deleted. GetFoundedTextID shows the matching alternative only if the selection is successful.

## Behavior

- Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.
- Poll with pause up to 25 ms; stopping the script interrupts it. An empty list of alternatives does not find text. For the Boolean result, use WaitJournalLine with its own parameters and the meaning of a zero timeout.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. WaitingForJournalText

Expects text with additional comparison modes and optional skill/item launch.

Registered forms:
```text
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer, skillNameOrObjectId:Any) -> Unit
```

Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.

Tested fragment C#:
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text)
            => WaitingForJournalText(startTime, maxDelay, text, 0, 0, InjectionValue.Zero);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WaitingForJournalText`.

#### 2. WaitingForJournalText

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Poll with pause up to 25 ms; stopping the script interrupts it. An empty list of alternatives does not find text. For the Boolean result, use WaitJournalLine with its own parameters and the meaning of a zero timeout.

Tested fragment C#:
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals)
            => WaitingForJournalText(startTime, maxDelay, text, equals, 0, InjectionValue.Zero);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WaitingForJournalText`.

#### 3. WaitingForJournalText

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Poll with pause up to 25 ms; stopping the script interrupts it. An empty list of alternatives does not find text. For the Boolean result, use WaitJournalLine with its own parameters and the meaning of a zero timeout.

Tested fragment C#:
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase)
            => WaitingForJournalText(startTime, maxDelay, text, equals, ignoreCase, InjectionValue.Zero);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WaitingForJournalText`.

#### 4. WaitingForJournalText

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Poll with pause up to 25 ms; stopping the script interrupts it. An empty list of alternatives does not find text. For the Boolean result, use WaitJournalLine with its own parameters and the meaning of a zero timeout.

Tested fragment C#:
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase, InjectionValue skillNameOrObjectId)
        {
            int timeout = Math.Max(0, maxDelay);
            bool exactMatch = equals != 0;
            bool caseInsensitive = ignoreCase != 0;
            string pattern = text ?? string.Empty;
            DateTime deadline = timeSource.Now.AddMilliseconds(timeout);
            SelectJournalEntry(null);

            TriggerWaitAction(skillNameOrObjectId);

            do
            {
                int journalCount = Math.Max(0, bridge.JournalEntryCount());
                for (int index = 0; index < journalCount; index++)
                {
                    JournalEntrySnapshot entry = ReadJournalSnapshot(index);
                    int lineTime = entry == null ? -1 : JournalEntryTime(entry.Timestamp);
                    if (lineTime < 0 || lineTime < startTime)
                        continue;

                    string journalText = entry.Text;
                    int matchId = FindJournalPatternId(journalText, pattern, exactMatch, caseInsensitive);
                    if (matchId >= 0)
                    {
                        SelectJournalEntry(entry);
                        foundedTextId = matchId;
                        return;
                    }
                }
                if (timeSource.Now >= deadline)
                    break;
                bridge.Wait(Math.Min(25, Math.Max(1, timeout)));
            }
            while (true);
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WaitingForJournalText`.

#### 5. JournalEntryCount

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Poll with pause up to 25 ms; stopping the script interrupts it. An empty list of alternatives does not find text. For the Boolean result, use WaitJournalLine with its own parameters and the meaning of a zero timeout.

Tested fragment C#:
```csharp
public int JournalEntryCount() => Invoke(() => JournalManager.Entries.Count);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `JournalEntryCount`.

#### 6. Wait

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Poll with pause up to 25 ms; stopping the script interrupts it. An empty list of alternatives does not find text. For the Boolean result, use WaitJournalLine with its own parameters and the meaning of a zero timeout.

Tested fragment C#:
```csharp
public void Wait(int ms)
        {
            if (ms <= 0)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                return;
            }

            if (_cancellationToken.WaitHandle.WaitOne(ms))
            {
                _cancellationToken.ThrowIfCancellationRequested();
            }
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Wait`.

Unit - no return value, do not assign the call to a variable. After completion GetFoundedTextIndex >= 0 means that the selected entry is still available; -1 - not found/record deleted. GetFoundedTextID shows the matching alternative only if the selection is successful.


## Examples

### Expect one substring

```vb
# Expect one substring
#
# Expects text with additional comparison modes and optional skill/item launch.
#
# Unit - no return value, do not assign the call to a variable. After completion
# GetFoundedTextIndex >= 0 means that the selected entry is still available; -1 - not found/record
# deleted. GetFoundedTextID shows the matching alternative only if the selection is successful.

SUB Main()
    # startTime — mark before waiting; maxDelay=2000 ms; case-sensitive substring comparison.
    # The command does not return TRUE/FALSE: the selected entry is checked.

    VAR started = Now()
    UO.WaitingForJournalText(started, 2000, 'notice')
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**Parameter and execution notes:**

- startTime — mark before waiting; maxDelay=2000 ms; case-sensitive substring comparison.
- The command does not return TRUE/FALSE: the selected entry is checked.

### Exact match without case

```vb
# Exact match without case
#
# Expects text with additional comparison modes and optional skill/item launch.
#
# Unit - no return value, do not assign the call to a variable. After completion
# GetFoundedTextIndex >= 0 means that the selected entry is still available; -1 - not found/record
# deleted. GetFoundedTextID shows the matching alternative only if the selection is successful.

SUB Main()
    # startTime=0; maxDelay=0 - one pass. equals=1 - all text, ignoreCase=1 - no case.
    # The alternative number 0 or 1 is displayed; a long line with additional words will not work.

    UO.WaitingForJournalText(0, 0, 'success|failed', 1, 1)
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(STR(UO.GetFoundedTextID()))
    END IF
END SUB
```

**Parameter and execution notes:**

- startTime=0; maxDelay=0 - one pass. equals=1 - all text, ignoreCase=1 - no case.
- The alternative number 0 or 1 is displayed; a long line with additional words will not work.

### Run the skill and expect results

```vb
# Run the skill and expect results
#
# Expects text with additional comparison modes and optional skill/item launch.
#
# Unit - no return value, do not assign the call to a variable. After completion
# GetFoundedTextIndex >= 0 means that the selected entry is still available; -1 - not found/record
# deleted. GetFoundedTextID shows the matching alternative only if the selection is successful.

SUB Main()
    # The sixth argument Hiding runs the skill once. equals=0 - substring, ignoreCase=1 - without
    # register.
    # The words hidden/failed are examples, replace them with the text of your server. Instead of a skill, you can specify
    # serial or lastobject to use the item.

    VAR started = Now()
    UO.WaitingForJournalText(started, 3000, 'hidden|failed', 0, 1, 'Hiding')
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**Parameter and execution notes:**

- The sixth argument Hiding runs the skill once. equals=0 - substring, ignoreCase=1 - no case.
- The words hidden/failed are examples, replace them with the text of your server. Instead of a skill, you can specify serial or lastobject to use the item.

---

[ru](API-UO-WaitingForJournalText) · [en](API-UO-WaitingForJournalText-en) · [uk](API-UO-WaitingForJournalText-uk) · [de](API-UO-WaitingForJournalText-de) · [fr](API-UO-WaitingForJournalText-fr) · [it](API-UO-WaitingForJournalText-it) · [es](API-UO-WaitingForJournalText-es) · [zh-tw](API-UO-WaitingForJournalText-zh-tw) · [ja](API-UO-WaitingForJournalText-ja) · [ko](API-UO-WaitingForJournalText-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
