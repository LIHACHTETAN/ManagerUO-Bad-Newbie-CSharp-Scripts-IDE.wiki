# UO.AddUserStatic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Adds a custom static entry to the local script state. Numeric graphic is used to locally check obstacles with pathfinder; the object is not created on the server. A two-argument call with unnumbered text preserves the legacy values ​​and does not add static to pathfinder.

## Exact syntax

```text
UO.AddUserStatic(StaticItem:Any, WorldNum:Any) -> Any
UO.AddUserStatic(graphic:Any, x:Any, y:Any, z:Any, hue:Any, map:Any) -> Integer
```

## Parameters

- `StaticItem` — numeric graphic or legacy text value.
- `WorldNum` — map index for recording or local static.
- `graphic` — ID statics from `0` to `65535`.
- `z` — height. When added to pathfinder, the value is limited to the range signed byte.
- `hue` — hue; when added, it is limited to the range from `0` to `65535`.
- `map` — map index; for manager processing, the range is limited to `0`–`255`.
- `x` — World X user statics; Integer. The manager accepts coordinates within the currently loaded map.
- `y` — World Y user statics; Integer. The manager accepts coordinates within the currently loaded map.

## Returns

Positive ID created entry. For the six-parameter form, negative `graphic`, `x`, `y` or `map`, as well as `graphic` above `65535`, result in `-1`. ID can be passed to `UO.UserStaticExists`, `UO.RemoveUserStatic` or used to check/delete a legacy entry. The returned ID itself does not confirm that the static will be visible or applied on the server.

## Behavior

- - `UO.AddUserStatic('tree', 0)` - since `tree` is not a number, stores a pair of original values as a legacy record in the runtime state; pathfinder does not use it.
- A two-parameter call with the numeric graphic adds the static of this graphic to the character's current coordinates, with the character's `z` and hue `0`.
- A six-parameter call adds a static with the given graphic, coordinates, height, hue and map. Pathfinding takes it into account only on the active card and in accordance with the graphic flags in the client tiledata.

These entries are local to the script client: they do not create a game object, make a network request, or change shard's data.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Adds a custom static entry to the local script state. Numerical graphic is used for local obstacle checking by pathfinder; the object is not created on the server. A two-argument call with unnumbered text preserves the legacy values ​​and does not add static to pathfinder. At this stage, `GetX`, `GetY`, `GetZ` are called. The status of `NextUserStaticId`, `UserStatics` is read or changed. Error branches throw NativeSubrutineException: conditions are given in the code. - `UO.AddUserStatic('tree', 0)` - since `tree` is not a number, stores the pair of original values ​​as a legacy record in the runtime state; pathfinder does not use it.
- A two-parameter call with the numeric graphic adds the static of this graphic to the character's current coordinates, with the character's `z` and hue `0`.
- A six-parameter call adds a static with the given graphic, coordinates, height, hue and map. Pathfinding takes it into account only on the active card and in accordance with the graphic flags in the client tiledata.

These entries are local to the script client: they do not create a game object, make a network request, or change shard's data.

```csharp
case "adduserstatic":
                {
                    int map = Arg(1, bridge.WorldNumber);
                    if (arguments[0].Kind != InjectionValueKind.Array)
                    {
                        int graphic = 0;
                        if (arguments[0].Kind == InjectionValueKind.String &&
                            !NumberConversions.TryStr2Int(arguments[0].String, out graphic))
                        {
                            int legacyId = state.NextUserStaticId++;
                            state.UserStatics[legacyId] = Text(0) + "|" + Text(1);
                            return new InjectionValue(legacyId);
                        }
                        graphic = arguments[0].Kind == InjectionValueKind.String
                            ? graphic
                            : NumberConversions.ToInt(arguments[0]);
                        return new InjectionValue(AddUserStatic(graphic, bridge.GetX(bridge.Self), bridge.GetY(bridge.Self),
                            bridge.GetZ(bridge.Self), 0, map));
                    }
                    if (arguments[0].Array.Length < 4)
                        throw new NativeSubrutineException("AddUserStatic expects [graphic,x,y,z,color] and world number, or graphic,x,y,z,color,world.");
                    InjectionValue[] item = arguments[0].Array;
                    return new InjectionValue(AddUserStatic(
                        NumberConversions.ToInt(item[0]), NumberConversions.ToInt(item[1]), NumberConversions.ToInt(item[2]),
                        NumberConversions.ToInt(item[3]), item.Length > 4 ? NumberConversions.ToInt(item[4]) : 0, map));
                }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. Register

The `Register` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.UserStaticExists", (Func<InjectionValue, int>)UserStaticExists));
            metadata.Add(new NativeSubrutineDefinition("UO.AddUserStatic", 6, values => new InjectionValue(AddUserStatic(
                    NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]),
                    NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5]))),
                new[] { "graphic", "x", "y", "z", "hue", "map" },
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Register`.

#### 3. AddUserStatic

The `AddUserStatic` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `AddUserStatic` are called. The status of `NextUserStaticId`, `UserStatics` is read or changed.

```csharp
private int AddUserStatic(int graphic, int x, int y, int z, int hue, int map)
        {
            if (graphic < 0 || graphic > ushort.MaxValue || x < 0 || y < 0 || map < 0)
                return -1;
            int id = state.NextUserStaticId++;
            state.UserStatics[id] = string.Join("|", graphic, x, y, z, hue, map);
            bridge.AddUserStatic(id, graphic, x, y, z, hue, map);
            return id;
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `AddUserStatic`.

#### 4. AddUserStatic

The `AddUserStatic` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
internal void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map)
        {
            if (id <= 0 || graphic < 0 || graphic > ushort.MaxValue || x < 0 || x > ushort.MaxValue
                || y < 0 || y > ushort.MaxValue || map < 0 || map > byte.MaxValue)
                return;
            _userStatics[id] = new UserStaticInfo(id, (ushort)graphic, (ushort)x, (ushort)y,
                (sbyte)Math.Clamp(z, sbyte.MinValue, sbyte.MaxValue), (ushort)Math.Clamp(hue, 0, ushort.MaxValue), (byte)map);
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; function `AddUserStatic`.

#### 5. GetX

The `GetX` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetX`.

#### 6. GetY

The `GetY` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetY`.

#### 7. GetZ

The `GetZ` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetZ`.

#### 8. AddUserStatic

The `AddUserStatic` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `AddUserStatic` are called.

```csharp
public void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map) =>
            Invoke(() => _manager.AddUserStatic(id, graphic, x, y, z, hue, map));
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `AddUserStatic`.

Result of the external command: Positive ID of the created record. For the six-parameter form, negative `graphic`, `x`, `y` or `map`, as well as `graphic` above `65535`, result in `-1`. ID can be passed to `UO.UserStaticExists`, `UO.RemoveUserStatic` or used to check/delete a legacy entry. The returned ID itself does not confirm that the static will be visible or applied on the server.


## Examples

### Save the pair as legacy-data; text StaticItem does not create an obstacle for pathfinder.

```vb
# Save the pair as legacy-data; text StaticItem does not create an obstacle for pathfinder.
#
# Adds a custom static entry to the local script state. Numeric graphic is used to locally check
# obstacles with pathfinder; the object is not created on the server. A two-argument call with
# unnumbered text preserves the legacy values ​​and does not add static to pathfinder.
#
# Positive ID created entry. For the six-parameter form, negative `graphic`, `x`, `y` or `map`,
# as well as `graphic` above `65535`, result in `-1`. ID can be passed to `UO.UserStaticExists`,
# `UO.RemoveUserStatic` or used to check/delete a legacy entry. The returned ID itself does not
# confirm that the static will be visible or applied on the server.

SUB Main()
    # Save the pair as legacy-data; text StaticItem does not create an obstacle for pathfinder.

    # Save the pair as legacy-data; text StaticItem does not create an obstacle for pathfinder.
    VAR legacyId = UO.AddUserStatic('tree', 0)
    UO.Print(CStr(legacyId))
END SUB
```

**Parameter and execution notes:**

- Save the pair as legacy-data; text StaticItem does not create an obstacle for pathfinder.

### The numeric graphic is added to the character's position on the current map.

```vb
# The numeric graphic is added to the character's position on the current map.
#
# Adds a custom static entry to the local script state. Numeric graphic is used to locally check
# obstacles with pathfinder; the object is not created on the server. A two-argument call with
# unnumbered text preserves the legacy values ​​and does not add static to pathfinder.
#
# Positive ID created entry. For the six-parameter form, negative `graphic`, `x`, `y` or `map`,
# as well as `graphic` above `65535`, result in `-1`. ID can be passed to `UO.UserStaticExists`,
# `UO.RemoveUserStatic` or used to check/delete a legacy entry. The returned ID itself does not
# confirm that the static will be visible or applied on the server.

SUB Main()
    # The numeric graphic is added to the character's position on the current map.

    # The numeric graphic is added to the character's position on the current map.
    VAR staticId = UO.AddUserStatic(0x0CCA, UO.GetWorldNum())
    UO.Print(CStr(staticId))
END SUB
```

**Parameter and execution notes:**

- The numeric graphic is added to the character's position on the current map.

### Explicitly add local static graphic to the specified position and to the specified map.

```vb
# Explicitly add local static graphic to the specified position and to the specified map.
#
# Adds a custom static entry to the local script state. Numeric graphic is used to locally check
# obstacles with pathfinder; the object is not created on the server. A two-argument call with
# unnumbered text preserves the legacy values ​​and does not add static to pathfinder.
#
# Positive ID created entry. For the six-parameter form, negative `graphic`, `x`, `y` or `map`,
# as well as `graphic` above `65535`, result in `-1`. ID can be passed to `UO.UserStaticExists`,
# `UO.RemoveUserStatic` or used to check/delete a legacy entry. The returned ID itself does not
# confirm that the static will be visible or applied on the server.

SUB Main()
    # Explicitly add local static graphic to the specified position and to the specified map.

    # Explicitly add local static graphic to the specified position and to the specified map.
    VAR staticId = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.GetWorldNum())
    UO.Print(CStr(staticId))
END SUB
```

**Parameter and execution notes:**

- Explicitly add local static graphic to the specified position and to the specified map.

---

[ru](API-UO-AddUserStatic) · [en](API-UO-AddUserStatic-en) · [uk](API-UO-AddUserStatic-uk) · [de](API-UO-AddUserStatic-de) · [fr](API-UO-AddUserStatic-fr) · [it](API-UO-AddUserStatic-it) · [es](API-UO-AddUserStatic-es) · [zh-tw](API-UO-AddUserStatic-zh-tw) · [ja](API-UO-AddUserStatic-ja) · [ko](API-UO-AddUserStatic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
