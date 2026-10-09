# UO.SetJournalLine

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Changes the text of a line; a separate one-argument form specifies the lower bound of the search.

## Exact syntax

```text
UO.SetJournalLine(StringIndex:Any, Text:Any) -> Unit
UO.SetJournalLine(index:Integer) -> Unit
UO.SetJournalLine(index:Integer, text:String) -> Unit
```

## Parameters

- `index` — For the form (index,text): the current index is from 0, where 0 is a new row. For the form (index): the number of old lines to be skipped from the beginning of the internal buffer, not the index Journal; 0 removes the restriction. A negative one-argument bound is limited to 0.
- `StringIndex` — Name index in compatible two-argument registration: current index Journal from 0.
- `text` — New text for an existing line, including the empty line. Required in text replacement form.
- `Text` — Same value of text in compatible registration.

## Returns

Unit - no return value. If the index is invalid, the two-argument form does not change anything. The one-argument form does not change the text.

## Behavior

- The replacement is local, nothing is sent to the server. Author/time fields are preserved. An already selected text snapshot remains the same until Journal or search is repeated.
- One-argument bound is a deprecated extension: the number of old lines in the current buffer; when records are ousted/deleted, its meaning shifts. For a reliable boundary between actions, use InJournalBetweenTimes with Now().
- Primary reference of two-argument form:  .

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. SetJournalLine

Changes the text of a line; a separate one-argument form specifies the lower bound of the search.

Registered forms:
```text
UO.SetJournalLine(index:Integer) -> Unit
UO.SetJournalLine(index:Integer, text:String) -> Unit
UO.SetJournalLine(StringIndex:Any, Text:Any) -> Unit
```

The replacement is local, nothing is sent to the server. Author/time fields are preserved. An already selected text snapshot remains the same until Journal or search is repeated.

Tested fragment C#:
```csharp
public void SetJournalLine(int index) => bridge.SetJournalLine(index);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `SetJournalLine`.

#### 2. SetJournalLine

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

One-argument bound is a deprecated extension: the number of old lines in the current buffer; when records are ousted/deleted, its meaning shifts. For a reliable boundary between actions, use InJournalBetweenTimes with Now().

Tested fragment C#:
```csharp
public void SetJournalLine(int index, string text) => bridge.SetJournalLine(index, text);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `SetJournalLine`.

#### 3. ExecuteClientApiCompatibility

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Primary reference of two-argument form:  .

Tested fragment C#:
```csharp
case "setjournalline":
                    if (arguments.Length > 1) bridge.SetJournalLine(Arg(0), Text(1));
                    else bridge.SetJournalLine(Arg(0));
                    return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 4. SetJournalLine

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Primary reference of two-argument form:  .

Tested fragment C#:
```csharp
public void SetJournalLine(int index) => _journalLine = Math.Max(0, index);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SetJournalLine`.

#### 5. SetJournalLine

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Primary reference of two-argument form:  .

Tested fragment C#:
```csharp
public void SetJournalLine(int index, string text) => Invoke(() =>
        {
            JournalEntry entry = GetJournalEntryUnsafe(index);
            if (entry != null)
            {
                entry.Text = text ?? string.Empty;
            }
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SetJournalLine`.

Unit - no return value. If the index is invalid, the two-argument form does not change anything. The one-argument form does not change the text.


## Examples

### Mark last line

```vb
# Mark last line
#
# Changes the text of a line; a separate one-argument form specifies the lower bound of the search.
#
# Unit - no return value. If the index is invalid, the two-argument form does nothing
# changes. The one-argument form does not change the text.

SUB Main()
    # 0 - new line; the second argument is its new full text.
    # This changes the local buffer. Between reading and writing, new messages may arrive; no index
    # is constant ID.

    IF UO.HighJournal() >= 0 THEN
        VAR text = UO.Journal(0)
        UO.SetJournalLine(0, '[read] ' + text)
    END IF
END SUB
```

**Parameter and execution notes:**

- 0 - new line; the second argument is its new full text.
- This changes the local buffer. Between reading and writing, new messages may arrive; the index is not constant ID.

### Replace text with empty string

```vb
# Replace text with empty string
#
# Changes the text of a line; a separate one-argument form specifies the lower bound of the search.
#
# Unit - no return value. If the index is invalid, the two-argument form does nothing
# changes. The one-argument form does not change the text.

SUB Main()
    # An empty line replaces the text, but does not remove the entry or its author.
    # Invalid index is skipped. exists can be TRUE even with text="".

    UO.SetJournalLine(0, '')
    VAR text = UO.Journal(0)
    VAR exists = UO.LineIndex() >= 0
    UO.Print(STR(exists))
END SUB
```

**Parameter and execution notes:**

- An empty line replaces the text, but does not remove the entry or its author.
- Invalid index is skipped. exists can be TRUE even with text="".

### Remove search restriction

```vb
# Remove search restriction
#
# Changes the text of a line; a separate one-argument form specifies the lower bound of the search.
#
# Unit - no return value. If the index is invalid, the two-argument form does nothing
# changes. The one-argument form does not change the text.

SUB Main()
    # One argument 0 means don't skip old lines; this is another form of command.
    # Search without restrictions and case insensitive. No text is replaced by this form.

    UO.SetJournalLine(0)
    VAR found = UO.InJournal('notice', -1)
    UO.Print(STR(found))
END SUB
```

**Parameter and execution notes:**

- One argument 0 means don't skip old lines; this is another form of command.
- Search without restrictions and case insensitive. No text is replaced by this form.

---

[ru](API-UO-SetJournalLine) · [en](API-UO-SetJournalLine-en) · [uk](API-UO-SetJournalLine-uk) · [de](API-UO-SetJournalLine-de) · [fr](API-UO-SetJournalLine-fr) · [it](API-UO-SetJournalLine-it) · [es](API-UO-SetJournalLine-es) · [zh-tw](API-UO-SetJournalLine-zh-tw) · [ja](API-UO-SetJournalLine-ja) · [ko](API-UO-SetJournalLine-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
