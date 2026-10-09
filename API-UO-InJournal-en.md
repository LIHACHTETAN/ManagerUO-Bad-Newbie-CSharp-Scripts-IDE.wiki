# UO.InJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Searches for a message in the local log and saves the found record with its fields.

## Exact syntax

```text
UO.InJournal(Str:Any) -> Any
UO.InJournal(pattern:Any, serial:Any, color:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any, caseSensitive:Any) -> Integer
UO.InJournal(pattern:String) -> Integer
UO.InJournal(pattern:String, maxLinesOrIgnoreCase:Integer) -> Integer
```

## Parameters

- `pattern` — The searched substring or several alternatives via |, for example success|failed. Spaces at the edges of each alternative are removed, empty alternatives are skipped. This is plain text, not a regular expression. Use a non-empty template.
- `Str` — The searched substring or several alternatives via |, for example success|failed. Spaces at the edges of each alternative are removed, empty alternatives are skipped. This is plain text, not a regular expression. Use a non-empty template.
- `maxLinesOrIgnoreCase` — Only the form of two arguments: -1 - the entire available log, case insensitive; 0 - do not check any rows; positive number - check no more than this number of last lines, case sensitive. Other negative values ​​are limited to 0.
- `serial` — The third and subsequent arguments include the extended form. The second argument of this form is the numeric serial of the message author, not graphic/type. -1 disables the filter; 0 chooses serial=0. Hex-string with a number is also converted to a number; object alias name is not allowed here.
- `color` — The third argument of the extended form is the numeric UO hue; -1 or 0xFFFF disables the filter. 0 chooses hue=0. This is not RGB.
- `startTime` — Optional starting label Now(), Integer in milliseconds. When a positive endTime is specified, the value startTime=0 means the start of execution. If both marks are missing/non-positive, there is no time filter.
- `endTime` — Optional end label Now(), Integer in milliseconds. Absent or 0 - current time. The order of the positive boundaries is not significant. The future label is limited to the current time.
- `newestOnly` — Optional Boolean, default FALSE. TRUE stops searching after the first match; LineCount then 0 or 1. FALSE counts all matching lines, still choosing the newest one.
- `caseSensitive` — Optional extended form Boolean, default FALSE. TRUE is case sensitive. The pattern-only form, on the other hand, is always case-sensitive.

## Returns

Integer - 0, if there is no match; otherwise, the current index of the newest matching row plus 1 (1 is the newest entry, 2 is the previous one). This is not the number of matches or serial. Check out result > 0. For text use GetFoundedText(), for quantity use LineCount(). This BASIC API uses the index plus 1; zero means no match.

## Behavior

- Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.
- The search does not expect new text. The empty pattern in the current InJournal matches any string, but does not specify a ID alternative; to check for strings, use HighJournal/LowJournal.
- The two argument form specifies the limit/register, not serial. For serial, it is mandatory to also transmit color. The one-argument SetJournalLine can limit the search area.
- Primary directories: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. InJournal

Searches for a message in the local log and saves the found record with its fields.

Registered forms:
```text
UO.InJournal(pattern:String) -> Integer
UO.InJournal(Str:Any) -> Any
UO.InJournal(pattern:String, maxLinesOrIgnoreCase:Integer) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any, caseSensitive:Any) -> Integer
```

Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.

Tested fragment C#:
```csharp
public int InJournal(string pattern)
            => InJournalCore(pattern, -1, ignoreCase: false);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `InJournal`.

#### 2. InJournal

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The search does not expect new text. The empty pattern in the current InJournal matches any string, but does not specify a ID alternative; to check for strings, use HighJournal/LowJournal.

Tested fragment C#:
```csharp
public int InJournal(string pattern, int maxLinesOrIgnoreCase)
            => InJournalCore(pattern,
                maxLinesOrIgnoreCase == -1 ? -1 : Math.Max(0, maxLinesOrIgnoreCase),
                ignoreCase: maxLinesOrIgnoreCase == -1);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `InJournal`.

#### 3. ExecuteClientApiCompatibility

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The two argument form specifies the limit/register, not serial. For serial, it is mandatory to also transfer color. The one-argument SetJournalLine can limit the search area.

Tested fragment C#:
```csharp
case "injournal": return new InjectionValue(InJournal(Text(0)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 4. Register

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Primary directories: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

Verified fragment C#:
```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int>)InJournal));
            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int, int>)InJournal));
            // Compact journal search keeps the historical 1/2-argument meanings intact and
            // extends arities 3..7 with real serial/color/time/newest/case filters.
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Register`.

#### 5. Register

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Primary directories: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

Verified fragment C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int>)InJournal));
            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int, int>)InJournal));
            // Compact journal search keeps the historical 1/2-argument meanings intact and
            // extends arities 3..7 with real serial/color/time/newest/case filters.
            for (int arity = 3; arity <= 7; arity++)
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Register`.

#### 6. Register

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Primary directories: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

Verified fragment C#:
```csharp
                string[] names = { "pattern", "serial", "color", "startTime", "endTime", "newestOnly", "caseSensitive" };
                metadata.Add(new NativeSubrutineDefinition("UO.InJournal", capturedArity,
                    values => new InjectionValue(CompactInJournal(values)),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactInJournal", names, capturedArity,
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Register`.

Integer - 0, if there is no match; otherwise, the current index of the newest matching row plus 1 (1 is the newest entry, 2 is the previous one). This is not the number of matches or serial. Check out result > 0. For text use GetFoundedText(), for quantity use LineCount(). This BASIC API uses the index plus 1; zero means no match.


## Examples

### Check message with case sensitivity

```vb
# Check message with case sensitivity
#
# Searches for a message in the local log and saves the found record with its fields.
#
# Integer — 0, if there is no match; otherwise the current index of the newest matching row plus 1 (1
# - the newest entry, 2 - the previous one). This is not the number of matches or serial. Check
# result > 0. For text use GetFoundedText(), for quantity use LineCount(). In this
# BASIC API the index plus 1 is used; zero means no match.

SUB Main()
    # pattern=You see is a substring, case is important. found=0 means absence.
    # The text is copied from the found entry; the arrival of a new message does not replace it.

    VAR found = UO.InJournal('You see')
    IF found > 0 THEN
        VAR text = UO.GetFoundedText()
        UO.Print(text)
    END IF
END SUB
```

**Parameter and execution notes:**

- pattern=You see is a substring, case is important. found=0 means absence.
- The text is copied from the found entry; the arrival of a new message does not replace it.

### Multiple selections are case insensitive

```vb
# Multiple selections are case insensitive
#
# Searches for a message in the local log and saves the found record with its fields.
#
# Integer — 0, if there is no match; otherwise the current index of the newest matching row plus 1 (1
# - the newest entry, 2 - the previous one). This is not the number of matches or serial. Check
# result > 0. For text use GetFoundedText(), for quantity use LineCount(). In this
# BASIC API the index plus 1 is used; zero means no match.

SUB Main()
    # The second argument -1 removes the line limit and disables case sensitivity.
    # outcome=0 for success, 1 for failed; this is the number of the alternative, not the speaker's ID.

    VAR found = UO.InJournal('success|failed', -1)
    IF found > 0 THEN
        VAR outcome = UO.GetFoundedTextID()
        UO.Print('Alternative: ' + STR(outcome))
    END IF
END SUB
```

**Parameter and execution notes:**

- The second argument -1 removes the line limit and disables case sensitivity.
- outcome=0 for success, 1 for failed; this is the number of the alternative, not the speaker's ID.

### Check only the last twenty lines

```vb
# Check only the last twenty lines
#
# Searches for a message in the local log and saves the found record with its fields.
#
# Integer — 0, if there is no match; otherwise the current index of the newest matching row plus 1 (1
# - the newest entry, 2 - the previous one). This is not the number of matches or serial. Check
# result > 0. For text use GetFoundedText(), for quantity use LineCount(). In this
# BASIC API the index plus 1 is used; zero means no match.

SUB Main()
    # 20 - maximum lines to be checked, case is important. matches - number of suitable lines in
    # checked area.
    # found contains the position plus 1, not matches. Recording diagnostic text can also
    # replenish the magazine.

    VAR found = UO.InJournal('bank', 20)
    VAR matches = UO.LineCount()
    UO.Print('Matches: ' + STR(matches))
END SUB
```

**Parameter and execution notes:**

- 20 - maximum lines to be checked, case is important. matches is the number of matching rows in the checked area.
- found contains the position plus 1, not matches. Writing diagnostic text can also add to the log.

### All advanced options

```vb
# All advanced options
#
# Searches for a message in the local log and saves the found record with its fields.
#
# Integer — 0, if there is no match; otherwise the current index of the newest matching row plus 1 (1
# - the newest entry, 2 - the previous one). This is not the number of matches or serial. Check
# result > 0. For text use GetFoundedText(), for quantity use LineCount(). In this
# BASIC API the index plus 1 is used; zero means no match.

SUB Main()
    # serial=0x00001234 - author's example, color=0x0044 - hue. Replace with real values.
    # started/endTime - millisecond marks.
    # TRUE stops the search at the first line; FALSE is not case sensitive. Waiting for 350 ms
    # separately, InJournal himself does not wait.

    VAR started = Now()
    UO.Wait(350)
    VAR found = UO.InJournal('hello', 0x00001234, 0x0044, started, Now(), TRUE, FALSE)
    IF found > 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**Parameter and execution notes:**

- serial=0x00001234 - author's example, color=0x0044 - hue. Replace with real values. started/endTime - millisecond marks.
- TRUE stops the search at the first line; FALSE is not case sensitive. 350 waits for ms separately, InJournal does not wait for itself.

### Filter by time only

```vb
# Filter by time only
#
# Searches for a message in the local log and saves the found record with its fields.
#
# Integer — 0, if there is no match; otherwise the current index of the newest matching row plus 1 (1
# - the newest entry, 2 - the previous one). This is not the number of matches or serial. Check
# result > 0. For text use GetFoundedText(), for quantity use LineCount(). In this
# BASIC API the index plus 1 is used; zero means no match.

SUB Main()
    # serial=-1 and color=-1 disable both filters. Two markers limit the time.
    # newestOnly and caseSensitive are omitted: FALSE and FALSE. Without a match, 0 is returned.

    VAR started = Now()
    UO.Wait(100)
    VAR found = UO.InJournal('notice', -1, -1, started, Now())
    IF found = 0 THEN
        UO.Print('No matching message')
    END IF
END SUB
```

**Parameter and execution notes:**

- serial=-1 and color=-1 disable both filters. Two markers limit the time.
- newestOnly and caseSensitive are omitted: FALSE and FALSE. Without a match, 0 is returned.

---

[ru](API-UO-InJournal) · [en](API-UO-InJournal-en) · [uk](API-UO-InJournal-uk) · [de](API-UO-InJournal-de) · [fr](API-UO-InJournal-fr) · [it](API-UO-InJournal-it) · [es](API-UO-InJournal-es) · [zh-tw](API-UO-InJournal-zh-tw) · [ja](API-UO-InJournal-ja) · [ko](API-UO-InJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
