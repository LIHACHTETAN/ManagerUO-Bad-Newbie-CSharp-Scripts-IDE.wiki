# UO.FoundedParamId

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Returns the number of the matched search pattern alternative.

## Exact syntax

```text
UO.FoundedParamId() -> Any
```

## Parameters

No parameters.

## Returns

Integer - index from 0 in the list of non-empty alternatives via |: success|failed gives 0 for success and 1 for failed. If there are several suitable alternatives, the first one in the template is taken. Without matching or after direct Journal also 0. This is not serial of the author, not the line number, and not type of the message.

## Behavior

- Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.
- First check the search result > 0. The 0 value in itself does not confirm success. Edge spaces and empty alternatives are removed before numbering.
- Primary directories: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  . In this adaptation, ID stands for alternative, the author and type fields are available separately via LineID/LineMsgType.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Returns the number of the matched search pattern alternative. Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex returns -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection. First check the search result > 0. The 0 value in itself does not confirm success. Edge spaces and empty alternatives are removed before numbering. Primary directories: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  . In this adaptation, ID stands for alternative, the author and type fields are available separately through LineID/LineMsgType.

```csharp
case "foundedparamid":
                    return new InjectionValue(foundedTextId >= 0 ? foundedTextId : 0);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

Result of the external command: Integer - index from 0 in the list of non-empty alternatives via |: success|failed gives 0 for success and 1 for failed. If there are several suitable alternatives, the first one in the template is taken. Without matching or after direct Journal also 0. This is not serial of the author, not the line number, and not type of the message.


## Examples

### Two outcomes

```vb
# Two outcomes
#
# Returns the number of the matched search pattern alternative.
#
# Integer - index from 0 in the list of non-empty alternatives via |: success|failed gives 0 for
# success and 1 for failed. If there are several suitable alternatives, the first one in the
# template is taken. Without matching or after direct Journal also 0. This is not serial of the
# author, not the line number, and not type of the message.

SUB Main()
    # success is an alternative to 0, failed is an alternative to 1. Search success is checked
    # separately.
    # This is text analysis, not confirmation of a game operation by the server.

    # success is an alternative to 0, failed is an alternative to 1. Search success is checked separately.
    IF UO.InJournal('success|failed') > 0 THEN
        VAR outcome = UO.FoundedParamId()
        IF outcome = 0 THEN
            UO.Print('Success text')
        ELSE
            UO.Print('Failure text')
        END IF
    END IF
END SUB
```

**Parameter and execution notes:**

- success is an alternative to 0, failed is an alternative to 1. Search success is checked separately.
- This is text analysis, not confirmation of a game operation by the server.

### Three selections without case

```vb
# Three selections without case
#
# Returns the number of the matched search pattern alternative.
#
# Integer - index from 0 in the list of non-empty alternatives via |: success|failed gives 0 for
# success and 1 for failed. If there are several suitable alternatives, the first one in the
# template is taken. Without matching or after direct Journal also 0. This is not serial of the
# author, not the line number, and not type of the message.

SUB Main()
    # -1 disables the register. The results 0, 1, 2 correspond to the order of alternatives.
    # If the string contains multiple options, the first matching pattern in order is returned.

    # -1 disables the register. The results 0, 1, 2 correspond to the order of alternatives.
    IF UO.InJournal('mining|ore|empty', -1) > 0 THEN
        VAR kind = UO.FoundedParamId()
        UO.Print('Alternative: ' + STR(kind))
    END IF
END SUB
```

**Parameter and execution notes:**

- -1 disables the register. The results 0, 1, 2 correspond to the order of alternatives.
- If the string contains multiple options, the first matching pattern in order is returned.

### Save outcome before reading another line

```vb
# Save outcome before reading another line
#
# Returns the number of the matched search pattern alternative.
#
# Integer - index from 0 in the list of non-empty alternatives via |: success|failed gives 0 for
# success and 1 for failed. If there are several suitable alternatives, the first one in the
# template is taken. Without matching or after direct Journal also 0. This is not serial of the
# author, not the line number, and not type of the message.

SUB Main()
    # Journal(0) reverses the selection and resets ID alternatives, so outcome is stored in advance.
    # The new call getter after Journal no longer describes the previous pattern.

    # Journal(0) reverses the selection and resets ID alternatives, so outcome is stored in advance.
    IF UO.InJournal('success|failed') > 0 THEN
        VAR outcome = UO.FoundedParamId()
        VAR latest = UO.Journal(0)
        UO.Print('Saved outcome: ' + STR(outcome))
    END IF
END SUB
```

**Parameter and execution notes:**

- Journal(0) reverses the selection and resets ID alternatives, so outcome is stored in advance.
- The new call getter after Journal no longer describes the previous pattern.

---

[ru](API-UO-FoundedParamId) · [en](API-UO-FoundedParamId-en) · [uk](API-UO-FoundedParamId-uk) · [de](API-UO-FoundedParamId-de) · [fr](API-UO-FoundedParamId-fr) · [it](API-UO-FoundedParamId-it) · [es](API-UO-FoundedParamId-es) · [zh-tw](API-UO-FoundedParamId-zh-tw) · [ja](API-UO-FoundedParamId-ja) · [ko](API-UO-FoundedParamId-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
