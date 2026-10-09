# UO.GumpExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks for the presence of server gump using one selector or the exact pair serial/GumpID.

## Exact syntax

```text
UO.GumpExists(firstId:Any, secondId:Any) -> Integer
UO.GumpExists(id:Any) -> Integer
```

## Parameters

- `id` — One-argument form: numeric serial, GumpID or index with 0. -1 does not select the last gump here.
- `firstId` — Two-argument form: numeric 32-bit serial, including negative Integer with most significant bit.
- `secondId` — Two-argument form: exact 32-bit GumpID. 0 is the exact number, not wildcard. Only -1 switches back to single-argument check firstId as serial/GumpID/index.

## Returns

Integer — 1, if the corresponding window exists now; 0 otherwise. Does not return index, serial, or number of matches.

## Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- The check does not select a window and does not reserve it. The ID pair is checked as a whole; ID with the most significant bit does not disable the filter.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. GumpExists

Checks for the presence of server gump using one selector or the exact pair serial/GumpID.

Registered forms:
```text
UO.GumpExists(id:Any) -> Integer
UO.GumpExists(firstId:Any, secondId:Any) -> Integer
```

Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.

Tested fragment C#:
```csharp
public int GumpExists(InjectionValue id) => bridge.GumpExists(NumberConversions.ToInt(id), -1);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GumpExists`.

#### 2. GumpExists

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The check does not select a window and does not reserve it. The ID pair is checked as a whole; ID with the most significant bit does not disable the filter.

Tested fragment C#:
```csharp
public int GumpExists(InjectionValue firstId, InjectionValue secondId)
            => bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GumpExists`.

#### 3. GumpExists

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The check does not select a window and does not reserve it. The ID pair is checked as a whole; ID with the most significant bit does not disable the filter.

Tested fragment C#:
```csharp
public int GumpExists(int firstId, int secondId) => Invoke(() =>
        {
            List<Gump> gumps = ServerGumpsUnsafe();
            if (secondId != -1)
            {
                return gumps.Any(g => g.LocalSerial == (uint)firstId && g.ServerSerial == (uint)secondId) ? 1 : 0;
            }
            return gumps.Any(g => g.LocalSerial == (uint)firstId || g.ServerSerial == (uint)firstId)
                || firstId >= 0 && firstId < gumps.Count ? 1 : 0;
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GumpExists`.

Integer — 1, if the corresponding window exists now; 0 otherwise. Does not return index, serial, or number of matches.


## Examples

### Check known ID

```vb
# Check known ID
#
# Checks for the presence of server gump using one selector or the exact pair serial/GumpID.
#
# Integer — 1, if the corresponding window exists now; 0 otherwise. Doesn't return index
# serial or number of matches.

SUB Main()
    # 0x87654321 - the desired GumpID or serial. One argument does not distinguish between these ID spaces.

    VAR exists = UO.GumpExists(0x87654321)
    UO.Print(STR(exists))
END SUB
```

**Parameter and execution notes:**

- 0x87654321 - the desired GumpID or serial. One argument does not distinguish between these ID spaces.

### Check exact pair

```vb
# Check exact pair
#
# Checks for the presence of server gump using one selector or the exact pair serial/GumpID.
#
# Integer — 1, if the corresponding window exists now; 0 otherwise. Doesn't return index
# serial or number of matches.

SUB Main()
    # The first number is serial, the second is GumpID. Both are negative in the signed Integer, but the comparison
    # saves all 32 bits.

    VAR exists = UO.GumpExists(0x87654321, 0x98765432)
    IF exists THEN
        UO.Print('Matching pair exists')
    END IF
END SUB
```

**Parameter and execution notes:**

- The first number is serial, the second is GumpID. Both are negative in signed Integer, but the comparison preserves all 32 bits.

### Check saved IDs

```vb
# Check saved IDs
#
# Checks for the presence of server gump using one selector or the exact pair serial/GumpID.
#
# Integer — 1, if the corresponding window exists now; 0 otherwise. Doesn't return index
# serial or number of matches.

SUB Main()
    # info[0]/info[1] belong to the same image. exists=1 means the pair is available now; again
    # an open window with the same pair is no different from the previous one.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR exists = UO.GumpExists(info[0], info[1])
        UO.Print(STR(exists))
    END IF
END SUB
```

**Parameter and execution notes:**

- info[0]/info[1] belong to the same image. exists=1 means the pair is available now; a re-opened window with the same pair is no different from the previous one.

---

[ru](API-UO-GumpExists) · [en](API-UO-GumpExists-en) · [uk](API-UO-GumpExists-uk) · [de](API-UO-GumpExists-de) · [fr](API-UO-GumpExists-fr) · [it](API-UO-GumpExists-it) · [es](API-UO-GumpExists-es) · [zh-tw](API-UO-GumpExists-zh-tw) · [ja](API-UO-GumpExists-ja) · [ko](API-UO-GumpExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
