# UO.GetTooltipRec

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads structured object properties, including each cliloc ID and its substitution parameters.

## Exact syntax

```text
UO.GetTooltipRec(ObjID:Any) -> Array
```

## Parameters

- `ObjID` — Required object serial, not a graphic/type or a cliloc ID. Accepts an integer, decimal/hex string, self, backpack, lasttarget, finditem or an AddObject name. 0 selects no object.

## Returns

Array<Array>: each row is [clilocID:Integer, parameters:Array<String>]. rows[i][0] is the message ID; rows[i][1] is its parameter array. GetArrayLength(rows) counts properties. An empty array means no received records or ObjID=0. These are not item serials.

## Behavior

- Cached data returns immediately. Missing OPL triggers a request and a wait of up to 120 ms, interrupted by procedure cancellation. A known empty OPL returns immediately.
- This BASIC array represents the external TClilocRec structure: Count is GetArrayLength(rows), and Items are the rows. Leading transport tabs are skipped; empty interior arguments retain their positions. #number stays a string for localization. Missing parameters produce an empty array. Editing the snapshot does not edit the client cache.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Reads structured properties: cliloc ID and parameters of each record OPL.

Registered forms:
```text
UO.GetTooltipRec(ObjID:Any) -> Array
```

Data TClilocRec from an external directory is represented by means of BASIC: an array of strings. Count corresponds to GetArrayLength(rows), Items[i].ClilocID - rows[i][0], Items[i].Params - rows[i][1].

Tested fragment C#:
```csharp
case "gettooltiprec":
                    return new InjectionValue(bridge.GetTooltipRecords(Arg(0)).Select(entry =>
                        new InjectionValue(new[]
                        {
                            new InjectionValue(entry.ClilocID),
                            new InjectionValue(entry.Parameters.Select(value => new InjectionValue(value)).ToArray())
                        })).ToArray());
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

Array<Array> is a separate snapshot of property lines. Each line is equal to [clilocID:Integer, parameters:Array<String>]. rows[i][0] is the localized message number, rows[i][1] is an array of parameters. GetArrayLength(rows) — number of properties; GetArrayLength(parameters) — the number of parameters of one property. An empty array if ObjID=0 or no records received. This is not a list of ID items or a finished text.


## Examples

### List property IDs

```vb
# List property IDs
#
# Reads structured object properties, including each cliloc ID and its substitution parameters.
#
# Array<Array>: each row is [clilocID:Integer, parameters:Array<String>]. rows[i][0] is the
# message ID; rows[i][1] is its parameter array. GetArrayLength(rows) counts properties. An
# empty array means no received records or ObjID=0. These are not item serials.

SUB Main()
    # ObjID=lasttarget selects the object. i starts at 0; row[0] is a cliloc ID. An empty array
    # skips the loop.

    VAR rows = UO.GetTooltipRec('lasttarget')
    VAR i = 0
    WHILE i < GetArrayLength(rows)
        VAR row = rows[i]
        UO.Print('Cliloc: ' + STR(row[0]))
        i = i + 1
    WEND
END SUB
```

**Parameter and execution notes:**

- ObjID=lasttarget selects the object. i starts at 0; row[0] is a cliloc ID. An empty array skips the loop.

### Localize every property

```vb
# Localize every property
#
# Reads structured object properties, including each cliloc ID and its substitution parameters.
#
# Array<Array>: each row is [clilocID:Integer, parameters:Array<String>]. rows[i][0] is the
# message ID; rows[i][1] is its parameter array. GetArrayLength(rows) counts properties. An
# empty array means no received records or ObjID=0. These are not item serials.

SUB Main()
    # GetClilocByID receives row[0] as ClilocID and row[1] as Params, preserving parameter order. Do
    # not pass the complete row as Params.

    VAR rows = UO.GetTooltipRec('lasttarget')
    VAR i = 0
    WHILE i < GetArrayLength(rows)
        VAR row = rows[i]
        VAR text = UO.GetClilocByID(row[0], row[1])
        UO.Print(text)
        i = i + 1
    WEND
END SUB
```

**Parameter and execution notes:**

- GetClilocByID receives row[0] as ClilocID and row[1] as Params, preserving parameter order. Do not pass the complete row as Params.

### Read a numeric property

```vb
# Read a numeric property
#
# Reads structured object properties, including each cliloc ID and its substitution parameters.
#
# Array<Array>: each row is [clilocID:Integer, parameters:Array<String>]. rows[i][0] is the
# message ID; rows[i][1] is its parameter array. GetArrayLength(rows) counts properties. An
# empty array means no received records or ObjID=0. These are not item serials.

SUB Main()
    # wanted=1060401 is an example property ID; replace it. args[0] is a String. Check array length
    # and IsNumeric before Val; a parameter may contain text or #cliloc.

    VAR rows = UO.GetTooltipRec('lasttarget')
    VAR wanted = 1060401
    VAR i = 0
    WHILE i < GetArrayLength(rows)
        VAR row = rows[i]
        VAR args = row[1]
        IF row[0] = wanted AND GetArrayLength(args) > 0 THEN
            IF IsNumeric(args[0]) THEN
                UO.Print('Value: ' + STR(Val(args[0])))
            END IF
        END IF
        i = i + 1
    WEND
END SUB
```

**Parameter and execution notes:**

- wanted=1060401 is an example property ID; replace it. args[0] is a String. Check array length and IsNumeric before Val; a parameter may contain text or #cliloc.

---

[ru](API-UO-GetTooltipRec) · [en](API-UO-GetTooltipRec-en) · [uk](API-UO-GetTooltipRec-uk) · [de](API-UO-GetTooltipRec-de) · [fr](API-UO-GetTooltipRec-fr) · [it](API-UO-GetTooltipRec-it) · [es](API-UO-GetTooltipRec-es) · [zh-tw](API-UO-GetTooltipRec-zh-tw) · [ja](API-UO-GetTooltipRec-ja) · [ko](API-UO-GetTooltipRec-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
