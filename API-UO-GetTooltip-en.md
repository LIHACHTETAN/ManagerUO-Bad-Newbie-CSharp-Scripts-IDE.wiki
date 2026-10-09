# UO.GetTooltip

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the finished object properties text from OPL. GetTooltip and GetCliloc are synonyms.

## Exact syntax

```text
UO.GetTooltip(ObjID:Any) -> Any
```

## Parameters

- `ObjID` — Mandatory serial/ID object, not type and not cliloc. Allowed are Integer, decimal/hex-string, self, backpack, lasttarget, finditem, or the name AddObject. 0 means no object.

## Returns

String — the name and text of the properties, separated by a newline, or only the non-empty part. Empty string if ObjID=0 or if properties are not received. This is a ready-made text; numeric ID cliloc and parameters are returned by GetTooltipRec.

## Behavior

- If the entry already exists in OPL, its text is returned immediately. If there is no entry, a properties request is sent and a response is expected up to 200 ms with a check every 10 ms. A pause does not guarantee a response.
- We need an accessible object and support for properties by the server. An empty result is not proof of the object's absence: use Exists alone.
- The text may contain server markup. Don't parse numeric properties by line position; for this use GetTooltipRec.
- Primary directory: 

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Reads the finished object properties text from OPL. GetTooltip and GetCliloc are synonyms.

Registered forms:
```text
UO.GetTooltip(ObjID:Any) -> Any
```

If the entry already exists in OPL, its text is returned immediately. If there is no entry, a properties request is sent and a response is expected up to 200 ms with a check every 10 ms. A pause does not guarantee a response.

Tested fragment C#:
```csharp
case "gettooltip":
                    return new InjectionValue(bridge.GetTooltip(Arg(0)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GetTooltip

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

We need an accessible object and support for properties by the server. An empty result is not proof of the object's absence: use Exists alone.

Tested fragment C#:
```csharp
public string GetTooltip(int objectId)
        {
            uint serial = unchecked((uint)objectId);
            if (serial == 0)
                return string.Empty;

            string ReadTooltip() => Invoke(() =>
            {
                if (!_world.OPL.TryGetNameAndData(serial, out string name, out string data))
                    return null;
                if (string.IsNullOrWhiteSpace(name)) return data ?? string.Empty;
                if (string.IsNullOrWhiteSpace(data)) return name;
                return name + Environment.NewLine + data;
            });

            string tooltip = ReadTooltip();
            if (tooltip != null)
                return tooltip;

            Invoke(() => _world.OPL.Contains(serial));
            const int timeoutMs = 200;
            const int pollMs = 10;
            for (int waited = 0; waited < timeoutMs && !_cancellationToken.IsCancellationRequested; waited += pollMs)
            {
                _cancellationToken.WaitHandle.WaitOne(pollMs);
                tooltip = ReadTooltip();
                if (tooltip != null)
                    return tooltip;
            }

            return string.Empty;
        }
        public int[] GetTooltipClilocs(int objectId)
        {
            uint serial = unchecked((uint)objectId);
            if (serial == 0)
                return Array.Empty<int>();

            int[] ReadClilocs() => Invoke(() => _world.OPL.GetClilocs(serial));
            int[] clilocs = ReadClilocs();
            if (clilocs.Length != 0)
                return clilocs;

            Invoke(() => _world.OPL.Contains(serial));
            const int timeoutMs = 120;
            const int pollMs = 10;
            for (int waited = 0; waited < timeoutMs && !_cancellationToken.IsCancellationRequested; waited += pollMs)
            {
                _cancellationToken.WaitHandle.WaitOne(pollMs);
                clilocs = ReadClilocs();
                if (clilocs.Length != 0)
                    return clilocs;
            }

            return Array.Empty<int>();
        }
        public (int ClilocID, string[] Parameters)[] GetTooltipRecords(int objectId)
        {
            uint serial = unchecked((uint)objectId);
            if (serial == 0)
                return Array.Empty<(int, string[])>();

            (int ClilocID, string[] Parameters)[] ReadRecords() => Invoke(() => _world.OPL.GetRecords(serial));
            var records = ReadRecords();
            if (records.Length != 0)
                return records;

            if (Invoke(() => _world.OPL.Contains(serial)))
                return records;
            for (int waited = 0; waited < 120; waited += 10)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                _cancellationToken.WaitHandle.WaitOne(10);
                records = ReadRecords();
                if (records.Length != 0)
                    return records;
            }

            _cancellationToken.ThrowIfCancellationRequested();
            return Array.Empty<(int, string[])>();
        }

        public string GetClilocById(int clilocId, string[] parameters) => Invoke(() =>
            Client.UO.FileManager?.Clilocs?.Translate(clilocId, string.Join("\t", parameters ?? Array.Empty<string>()))
            ?? string.Empty);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetTooltip`.

String — the name and text of the properties, separated by a newline, or only the non-empty part. Empty string if ObjID=0 or if properties are not received. This is a ready-made text; numeric ID cliloc and parameters are returned by GetTooltipRec.


## Examples

### Properties of the item in the backpack

```vb
# Properties of the item in the backpack
#
# Reads the finished object properties text from OPL. GetTooltip and GetCliloc are synonyms.
#
# String — the name and text of the properties, separated by a newline, or only the non-empty part. Empty
# string when ObjID=0 or if properties are not received. This is a ready-made text; numeric ID cliloc and
# parameters are returned by GetTooltipRec.

SUB Main()
    # FindType: gold 0x0EED, any hue=-1, direct content of backpack. ObjID=item - found
    # serial.
    # The result of getter is the text, not the amount of gold. For quantity use FindCount(item).

    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        UO.Print(UO.GetTooltip(item))
    END IF
END SUB
```

**Parameter and execution notes:**

- FindType: gold 0x0EED, any hue=-1, direct content of backpack. ObjID=item - found serial.
- The result of getter is the text, not the amount of gold. For quantity use FindCount(item).

### Handle no response

```vb
# Handle no response
#
# Reads the finished object properties text from OPL. GetTooltip and GetCliloc are synonyms.
#
# String — the name and text of the properties, separated by a newline, or only the non-empty part. Empty
# string when ObjID=0 or if properties are not received. This is a ready-made text; numeric ID cliloc and
# parameters are returned by GetTooltipRec.

SUB Main()
    # ObjID=lasttarget should point to the desired object.
    # An empty string is processed separately; do not automatically repeat the request in an infinite loop
    # necessary.

    VAR text = UO.GetTooltip('lasttarget')
    IF text = '' THEN
        UO.Print('No properties received')
    ELSE
        UO.Print(text)
    END IF
END SUB
```

**Parameter and execution notes:**

- ObjID=lasttarget should point to the desired object.
- An empty string is processed separately; There is no need to automatically repeat the request in an endless loop.

### Save text until next action

```vb
# Save text until next action
#
# Reads the finished object properties text from OPL. GetTooltip and GetCliloc are synonyms.
#
# String — the name and text of the properties, separated by a newline, or only the non-empty part. Empty
# string when ObjID=0 or if properties are not received. This is a ready-made text; numeric ID cliloc and
# parameters are returned by GetTooltipRec.

SUB Main()
    # id and saved are separate variables: a unique ID of an object and a snapshot of its text.
    # saved will not change automatically if the properties on the server later change.

    VAR id = UO.GetSerial('lasttarget')
    VAR saved = UO.GetTooltip(id)
    UO.Print('Object: 0x' + Hex(id))
    UO.Print(saved)
END SUB
```

**Parameter and execution notes:**

- id and saved are separate variables: a unique ID of an object and a snapshot of its text.
- saved will not change automatically if the properties on the server later change.

---

[ru](API-UO-GetTooltip) · [en](API-UO-GetTooltip-en) · [uk](API-UO-GetTooltip-uk) · [de](API-UO-GetTooltip-de) · [fr](API-UO-GetTooltip-fr) · [it](API-UO-GetTooltip-it) · [es](API-UO-GetTooltip-es) · [zh-tw](API-UO-GetTooltip-zh-tw) · [ja](API-UO-GetTooltip-ja) · [ko](API-UO-GetTooltip-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
