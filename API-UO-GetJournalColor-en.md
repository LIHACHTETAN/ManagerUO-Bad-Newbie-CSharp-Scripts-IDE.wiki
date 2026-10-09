# UO.GetJournalColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the hue field of the row at the current index without changing the selected entry.

## Exact syntax

```text
UO.GetJournalColor(index:Integer) -> String
```

## Parameters

- `index` — Mandatory Integer is the current index: 0 means the newest row, 1 means the previous one. Indexes are shifted when messages arrive. This is not a serial, not a ID variant of the template, and not a positive result of InJournal.

## Returns

String - UO hue as 0x0044; if the index 0x0000 is incorrect. This is not RGB.

## Behavior

- Each call reads the current position. For consistent text and fields of the same record, first Journal(index), then GetFoundedText/Line*. Null values ​​may be real data.
- Family Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 . The millisecond mark is an adaptation to Now() of this runtime.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. JournalColor

Reads the hue field of the row at the current index without changing the selected entry. At this stage `JournalColor` are called. Each call reads the current position. For consistent text and fields of the same record, first Journal(index), then GetFoundedText/Line*. Null values ​​may be real data. Family Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 . The millisecond mark is an adaptation to Now() of this runtime.

```csharp
public string JournalColor(int index) => bridge.JournalColor(index);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `JournalColor`.

#### 2. JournalColor

The `JournalColor` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public string JournalColor(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Hue:X4}" : "0x0000";
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `JournalColor`.

Result of the external command: String - UO hue as 0x0044; if the index 0x0000 is incorrect. This is not RGB.


## Examples

### New entry field

```vb
# New entry field
#
# Reads the hue field of the row at the current index without changing the selected entry.
#
# String - UO hue as 0x0044; if the index 0x0000 is incorrect. This is not RGB.

SUB Main()
    # 0 is the index of the new line. The presence of a buffer is checked.
    # String - UO hue as 0x0044; if the index 0x0000 is incorrect. This is not RGB.

    # 0 is the index of the new line. The presence of a buffer is checked.
    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.GetJournalColor(0)
        UO.Print(STR(value))
    END IF
END SUB
```

**Parameter and execution notes:**

- 0 is the index of the new line. The presence of a buffer is checked.
- String - UO hue as 0x0044; if the index 0x0000 is incorrect. This is not RGB.

### Previous Post Field

```vb
# Previous Post Field
#
# Reads the hue field of the row at the current index without changing the selected entry.
#
# String - UO hue as 0x0044; if the index 0x0000 is incorrect. This is not RGB.

SUB Main()
    # 1 is the previous line, not serial=1.
    # The entry GetFoundedText/Line* selected by the search does not change.

    # 1 is the previous line, not serial=1.
    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.GetJournalColor(1)
        UO.Print(STR(value))
    END IF
END SUB
```

**Parameter and execution notes:**

- 1 is the previous line, not serial=1.
- The entry GetFoundedText/Line* selected by the search does not change.

### Save value before next action

```vb
# Save value before next action
#
# Reads the hue field of the row at the current index without changing the selected entry.
#
# String - UO hue as 0x0044; if the index 0x0000 is incorrect. This is not RGB.

SUB Main()
    # value copies the field at the time of the call. Waiting does not update the variable.
    # To read the current line 0 again, call the command again; this may already be another entry.

    # value copies the field at the time of the call. Waiting does not update the variable.
    VAR value = UO.GetJournalColor(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**Parameter and execution notes:**

- value copies the field at the time of the call. Waiting does not update the variable.
- To read the current line 0 again, call the command again; this may already be another entry.

---

[ru](API-UO-GetJournalColor) · [en](API-UO-GetJournalColor-en) · [uk](API-UO-GetJournalColor-uk) · [de](API-UO-GetJournalColor-de) · [fr](API-UO-GetJournalColor-fr) · [it](API-UO-GetJournalColor-it) · [es](API-UO-GetJournalColor-es) · [zh-tw](API-UO-GetJournalColor-zh-tw) · [ja](API-UO-GetJournalColor-ja) · [ko](API-UO-GetJournalColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
