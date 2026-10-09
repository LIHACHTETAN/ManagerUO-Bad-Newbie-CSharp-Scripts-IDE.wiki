# UO.FindType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Searches among items and characters already downloaded by the client. You can search by type, color, container, distance and additional filters. The result is hex-string serial of the selected object; an empty string means no match. The team itself does not open containers, does not pick up an item, and does not attack the found target.

## Exact syntax

```text
UO.FindType(type:Any) -> String
UO.FindType(type:Any, color:Any) -> String
UO.FindType(type:Any, color:Any, container:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any, nameMask:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, recursive:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, range:Any) -> String
```

## Parameters

- `type` — One graphic of an item or body of a character: an integer or a numeric string. 0x0EED - gold; 0x0190 (400) - human male; 0x0191 (401) - female human. One type 0x0190 does not include 0x0191. For a list of characters of both genders, use GetMobiles with body="0x0190|0x0191"; the mask is not passed to this single argument FindType. A negative value or 0xFFFF removes the type filter.
- `color` — Hue/color: integer or number string. -1 or 0xFFFF means any color; 0 - specifically hue 0. Feature of the two-argument form: the lines "ground", "backpack", "my" in the second position select the search area instead of the color. "my" enables bypass of loaded subcontainers.
- `container` — Search area: "ground" - the world, "backpack" - the top level of your backpack, "my" - a backpack with loaded subcontainers in a short form; You can also pass serial of the container or the saved object name. Containers do not open automatically. The extended forms 7–14 of the arguments iterate directly over the contents of the given container and do not have the recursive flag.
- `range` — The fourth argument of the four-argument form: distance in cells. A negative value uses the general FindDistance setting; 0 leaves only matches on the same cell. For an item in a container, the position of the container in the world is taken into account.
- `distance` — Distance in cells at position 4 in forms of five arguments. -1 uses FindDistance; the number 0 and higher sets an explicit limit. This is the search radius, not the length of the route.
- `recursive` — ONLY the fifth argument of the form of five arguments: 1/TRUE - also search in loaded subcontainers, 0/FALSE - only the top level. This is not notoriety. Switching to the six-argument form changes the meaning of the position 5.
- `notoriety` — Position 5 in argument forms 6–14. Character reputation: 0 unknown, 1 innocent, 2 ally, 3 attackable, 4 criminal, 5 enemy, 6 murderer, 7 invulnerable. You can pass a number, a string "3|6", or an array of values. -1, 0xFFFF or "any" disables the filter. When the filter is active, items are excluded: they do not have notoriety.
- `nearest` — Position 6: 1/TRUE - choose the closest suitable character, and in the extended form 7–14 - the closest candidate of any allowed type; if the distance is equal, serial is used. 0/FALSE preserves the search order. In the six-argument form, the normal item search order is used when proceeding to find items.
- `maxZ` — Position 7: maximum absolute height difference of Z with its own character. 0 - the same height; -1 takes FindVertical. For items inside a container, the height of the container is checked. This is not a floor number.
- `mobileOnly` — Position 8: 1/TRUE - leave only characters and mobs; 0/FALSE - also allow items. If there is no argument, FALSE.
- `itemOnly` — Position 9: 1/TRUE - leave only items; 0/FALSE - also allow characters. If missing, FALSE. Simultaneous mobileOnly=TRUE and itemOnly=TRUE give an empty result.
- `includeIgnored` — Position 10: 1/TRUE - allow objects from IgnoreList; 0/FALSE - exclude them. Default FALSE. The IgnoreList command itself does not change.
- `includeSelf` — Position 11: 1/TRUE - allow your own character among the mobile candidates; 0/FALSE - delete. Default FALSE. Does not affect items.
- `aliveOnly` — Position 12: 1/TRUE - exclude dead characters; 0/FALSE - allow both states. Default FALSE. This filter does not check item health.
- `visibleOnly` — Position 13: 1/TRUE - require a positive check of IsVisible; 0/FALSE - do not use it. Default FALSE. The command still only works with objects known to the client.
- `nameMask` — Position 14: text part of the name, case insensitive. The string "orc|troll" allows either of the two matches; delimiters can also be commas and semicolons. An empty string, "any" or "-1" removes the filter. This is a substring search, not a regular expression or a mask with *. If the argument is missing, the filter is disabled.

## Returns

String: for example "0x40001234". If nothing is found - "". Check the result by comparing it with an empty string. Do not confuse it with the number of objects found or the number of steps to them.

## Behavior

- There are forms with 1–14 arguments, but this is not one long signature with arbitrarily skipped parameters. Select the exact syntax line; arguments are passed positionally.
- Forms 1–5 use normal search and update FindItem/FindCount/result list. For forms 6–14, use the returned string directly: character filtering is done in a separate way and does not promise to update these shared values.
- For short forms, by default the search is in the world, any color, distance FindDistance, without recursion. The line "my" is a special short form for a backpack with subcontainers.
- The six-argument form first looks for a matching character; In the absence of the notoriety filter and a suitable character, searching for objects is possible. Forms 7–14 combine allowed candidates and apply additional filters.
- The change from five to six arguments is particularly important: recursive becomes notoriety, and nearest becomes the sixth argument. The value 1 at position 5 then means innocent, not a recursive traversal.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. FindType

Searches among items and characters already downloaded by the client. You can search by type, color, container, distance and additional filters. The result is hex-string serial of the selected object; an empty string means no match. The team itself does not open containers, does not pick up an item, and does not attack the found target. There are forms with 1–14 arguments, but this is not one long signature with randomly skipped parameters. Select the exact syntax line; arguments are passed positionally. Forms 1–5 use normal search and update FindItem/FindCount/result list. For forms 6–14, use the returned string directly: character filtering is done in a separate way and does not promise to update these shared values. For short forms, by default the search is in the world, any color, distance FindDistance, without recursion. The line "my" is a special short form for a backpack with subcontainers. The six-argument form first looks for a matching character; In the absence of the notoriety filter and a suitable character, searching for objects is possible. Forms 7–14 combine allowed candidates and apply additional filters. The change in the number of arguments from five to six is ​​particularly important: recursive is replaced by notoriety, and nearest becomes the sixth argument. The value 1 at position 5 then means innocent, not a recursive traversal.

```csharp
public string FindType(InjectionValue type)
            => FindType(ResolveType(type));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `FindType`.

#### 2. FindType

The `FindType` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public string FindType(int type)
            => FindType(type, -1, -1);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `FindType`.

#### 3. FindType

The `FindType` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public string FindType(InjectionValue type, InjectionValue color)
        {
            if (color.Kind == InjectionValueKind.String
                && (color.String.Equals("ground", StringComparison.OrdinalIgnoreCase)
                    || color.String.Equals("backpack", StringComparison.OrdinalIgnoreCase)
                    || color.String.Equals("my", StringComparison.OrdinalIgnoreCase)))
            {
                return FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase));
            }

            return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `FindType`.

#### 4. FindType

The `FindType` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `FindType` are called.

```csharp
return FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase));
            }

            return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);
        }
        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)
            => FindType(type, color, container, new InjectionValue(-1));

        public string FindType(int type, int color, int containerId)
            => FindType(type, color, containerId, -1, false);

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)
        {
            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
            else
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);

        public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
            if (result == 0)
                return string.Empty;

            return NumberConversions.ToHex(result);
        }

        private void RegisterCompactSearchApi(Metadata targetMetadata)
        {
            RegisterClassMaskApi(targetMetadata);
            // FindNotoriety(type, notoriety [, distance [, nearest [, maxZ [, color [, container]]]]])
            for (int arity = 2; arity <= 7; arity++)
            {
                int capturedArity = arity;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `FindType`.

#### 5. FindType

The `FindType` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);
        }
        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)
            => FindType(type, color, container, new InjectionValue(-1));

        public string FindType(int type, int color, int containerId)
            => FindType(type, color, containerId, -1, false);

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)
        {
            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `FindType`.

#### 6. FindType

The `FindType` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)
            => FindType(type, color, container, new InjectionValue(-1));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `FindType`.

#### 7. FindType

The `FindType` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public string FindType(int type, int color, int containerId)
            => FindType(type, color, containerId, -1, false);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `FindType`.

#### 8. FindType

The `FindType` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)
        {
            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
            else
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `FindType`.

#### 9. FindType

The `FindType` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `FindType` are called.

```csharp
return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
            else
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);

        public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `FindType`.

#### 10. FindType

The `FindType` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `FindType` are called.

```csharp
return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);

        public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `FindType`.

#### 11. FindType

The `FindType` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `FindType`.

#### 12. FindType

The `FindType` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `FindType` are called.

```csharp
public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
            if (result == 0)
                return string.Empty;

            return NumberConversions.ToHex(result);
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `FindType`.

#### 13. Register

The `Register` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Register`.

#### 14. Register

The `Register` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            // Public Basic contract: argument 5 is notoriety and argument 6 is nearest.
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Register`.

#### 15. Register

The `Register` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            // Public Basic contract: argument 5 is notoriety and argument 6 is nearest.
            // Legacy recursive semantics stay available internally through IApiBridge.FindType
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Register`.

#### 16. Register

The `Register` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            // Public Basic contract: argument 5 is notoriety and argument 6 is nearest.
            // Legacy recursive semantics stay available internally through IApiBridge.FindType
            // for Stealth compatibility calls (FindTypeEx/CountEx/etc.).
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Register`.

#### 17. Register

The `Register` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
            // notoriety/nearest search remains available in the six-argument overload.
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", 5, values =>
                new InjectionValue(FindType(values[0], values[1], values[2], values[3], values[4])),
                new[] { "type", "color", "container", "distance", "recursive" },
                CompactRoute("FindType", new[] { "type", "color", "container", "distance", "recursive" }, 5,
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Register`.

#### 18. Register

The `Register` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
                InjectionValueKind.String));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", 6, values =>
                CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5]),
                new[] { "type", "color", "container", "distance", "notoriety", "nearest" },
                CompactRoute("CompactFindType", new[] { "type", "color", "container", "distance", "notoriety", "nearest" }, 6,
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Register`.

#### 19. Register

The `Register` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
                string[] names = { "type", "color", "container", "distance", "notoriety", "nearest", "maxZ", "mobileOnly", "itemOnly", "includeIgnored", "includeSelf", "aliveOnly", "visibleOnly", "nameMask" };
                metadata.Add(new NativeSubrutineDefinition("UO.FindType", capturedArity,
                    values => CompactFindTypeExtended(values), names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactFindTypeExtended", names, capturedArity,
                        "BRIDGE CONTRACT -> IApiBridge.GetMobiles",
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Register`.

#### 20. FindType

The `FindType` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. The status of `IgnoreTypeLists`, `SelectedIgnoreList` is read or changed.

```csharp
public int FindType(int type, int color, int containerId, int range, bool recursive)
        {
            return Invoke(() =>
            {
                ResetFindResults();
                IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList);
                int effectiveRange = ResolveFindRange(range);

                foreach (Item item in _world.Items.Values)
                {
                    if (!MatchesFindIdentity(item, type, color, ignoredTypes)
                        || !MatchesFindContainer(item, containerId, effectiveRange, recursive))
                    {
                        continue;
                    }

                    RegisterFound(item);
                }

                // Mobiles (players, NPCs and monsters) live in World.Mobiles rather
                // than World.Items. Basic treats a mobile as a ground/world object,
                // so include it whenever FindType searches the ground.
                if (IsGroundFindContainer(containerId))
                {
                    foreach (Mobile mobile in _world.Mobiles.Values)
                    {
                        if (!MatchesFindMobile(mobile, type, color, effectiveRange, ignoredTypes))
                        {
                            continue;
                        }

                        RegisterFound(mobile);
                    }
                }

                return _findItem;
            });
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `FindType`.

Result of external command: String: for example, "0x40001234". If nothing is found - "". Check the result by comparing it with an empty string. Do not confuse it with the number of objects found or the number of steps to them.


## Examples

### Find gold in the top level of the backpack and process the lack of result

```vb
# Find gold in the top level of the backpack and process the lack of result
#
# Searches among items and characters already downloaded by the client. You can search by type,
# color, container, distance and additional filters. The result is hex-string serial of the
# selected object; an empty string means no match. The team itself does not open containers,
# does not pick up an item, and does not attack the found target.
#
# String: for example "0x40001234". If nothing is found - "". Check the result by comparing it
# with an empty string. Do not confuse it with the number of objects found or the number of
# steps to them.

SUB Main()
    # 1: type=0x0EED - looking for gold.
    # 2: color=-1 - any hue.
    # 3: container="backpack" - only the direct contents of your backpack.
    # gold receives the string serial. The gold="" check separates the absence of an object from the
    # found object. Info(gold) displays information; the gold doesn't move.

    # 1: type=0x0EED - looking for gold.
    VAR gold = UO.FindType(0x0EED, -1, 'backpack')
    IF gold = '' THEN
        UO.Print('Gold was not found in the loaded backpack')
    ELSE
        UO.Print('Gold serial: ' + gold)
        UO.Info(gold)
    END IF
END SUB
```

**Parameter and execution notes:**

- 1: type=0x0EED - looking for gold.
- 2: color=-1 - any hue.
- 3: container="backpack" - only the direct contents of your backpack.
- gold receives the string serial. The gold="" check separates the absence of an object from the found object. Info(gold) displays information; the gold doesn't move.

### Recursively search for an item in loaded backpack bags

```vb
# Recursively search for an item in loaded backpack bags
#
# Searches among items and characters already downloaded by the client. You can search by type,
# color, container, distance and additional filters. The result is hex-string serial of the
# selected object; an empty string means no match. The team itself does not open containers,
# does not pick up an item, and does not attack the found target.
#
# String: for example "0x40001234". If nothing is found - "". Check the result by comparing it
# with an empty string. Do not confuse it with the number of objects found or the number of
# steps to them.

SUB Main()
    # 1: wantedType contains graphic 0x0EED.
    # 2: -1 removes the color filter.
    # 3: "backpack" selects the root container.
    # 4: -1 uses the current FindDistance.
    # 5: recursive=1 enables subcontainer traversal; this is a five-argument form. The contents of a
    # closed bag that the server has not yet sent are not loaded this way.
    # AddObject saves the found serial under the name found_gold only after checking the result.

    # 1: wantedType contains graphic 0x0EED.
    VAR wantedType = 0x0EED
    VAR recursive = 1
    VAR found = UO.FindType(wantedType, -1, 'backpack', -1, recursive)
    IF found <> '' THEN
        UO.AddObject('found_gold', found)
        UO.Print('Saved object: ' + found)
    ELSE
        UO.Print('No matching item in loaded containers')
    END IF
END SUB
```

**Parameter and execution notes:**

- 1: wantedType contains graphic 0x0EED.
- 2: -1 removes the color filter.
- 3: "backpack" selects the root container.
- 4: -1 uses the current FindDistance.
- 5: recursive=1 enables subcontainer traversal; this is a five-argument form. The contents of a closed bag that the server has not yet sent are not loaded this way.
- AddObject saves the found serial under the name found_gold only after checking the result.

### Find the nearest character with one of two reputations

```vb
# Find the nearest character with one of two reputations
#
# Searches among items and characters already downloaded by the client. You can search by type,
# color, container, distance and additional filters. The result is hex-string serial of the
# selected object; an empty string means no match. The team itself does not open containers,
# does not pick up an item, and does not attack the found target.
#
# String: for example "0x40001234". If nothing is found - "". Check the result by comparing it
# with an empty string. Do not confuse it with the number of objects found or the number of
# steps to them.

SUB Main()
    # 1: body=-1 allows any body.
    # 2: color=-1 allows any color.
    # 3: "ground" means loaded world objects.
    # 4: radius=10 limits the distance to ten cells.
    # 5: reputation="3|6" - attackable or murderer. This is notoriety, not recursive.
    # 6: nearest=1 asks you to choose the closest one. The reputation filter excludes items. The
    # example only displays information and does not attack the target.

    # 1: body=-1 allows any body.
    VAR body = -1
    VAR radius = 10
    VAR reputation = '3|6'
    VAR nearest = 1
    VAR found = UO.FindType(body, -1, 'ground', radius, reputation, nearest)
    IF found <> '' THEN
        UO.Print('Matching mobile: ' + found)
        UO.Info(found)
    ELSE
        UO.Print('No matching mobile within the radius')
    END IF
END SUB
```

**Parameter and execution notes:**

- 1: body=-1 allows any body.
- 2: color=-1 allows any color.
- 3: "ground" means loaded world objects.
- 4: radius=10 limits the distance to ten cells.
- 5: reputation="3|6" - attackable or murderer. This is notoriety, not recursive.
- 6: nearest=1 asks you to choose the closest one. The reputation filter excludes items. The example only displays information and does not attack the target.

### All fourteen parameters: a living visible mob with a suitable name

```vb
# All fourteen parameters: a living visible mob with a suitable name
#
# Searches among items and characters already downloaded by the client. You can search by type,
# color, container, distance and additional filters. The result is hex-string serial of the
# selected object; an empty string means no match. The team itself does not open containers,
# does not pick up an item, and does not attack the found target.
#
# String: for example "0x40001234". If nothing is found - "". Check the result by comparing it
# with an empty string. Do not confuse it with the number of objects found or the number of
# steps to them.

SUB Main()
    # 1 body=-1 and 2 hue=-1 do not limit the type and color.
    # 3 scope="ground" - search in the world; 4 radius=5 - no further than five cells.
    # 5 reputation=-1 allows any notoriety; 6 nearest=1 chooses the closest one.
    # 7 maxZ=16 allows an absolute height difference of up to 16 units.
    # 8 mobileOnly=1 excludes items; 9 itemOnly=0 does not prohibit mobs.
    # 10 includeIgnored=0 retains the effect of IgnoreList.
    # 11 includeSelf=0 excludes his character.
    # 12 aliveOnly=1 and 13 visibleOnly=1 leave visible candidates alive.
    # 14 names="orc|troll" requires the substring orc or troll in a name already known to the
    # client. All filters must be executed simultaneously.

    # 1 body=-1 and 2 hue=-1 do not limit the type and color.
    VAR body = -1
    VAR hue = -1
    VAR scope = 'ground'
    VAR radius = 5
    VAR reputation = -1
    VAR nearest = 1
    VAR maxZ = 16
    VAR mobileOnly = 1
    VAR itemOnly = 0
    VAR includeIgnored = 0
    VAR includeSelf = 0
    VAR aliveOnly = 1
    VAR visibleOnly = 1
    VAR names = 'orc|troll'
    VAR found = UO.FindType(body, hue, scope, radius, reputation, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly, visibleOnly, names)
    IF found = '' THEN
        UO.Print('No loaded mobile satisfies every filter')
    ELSE
        UO.Print('Selected serial: ' + found)
    END IF
END SUB
```

**Parameter and execution notes:**

- 1 body=-1 and 2 hue=-1 do not limit the type and color.
- 3 scope="ground" - search in the world; 4 radius=5 - no further than five cells.
- 5 reputation=-1 allows any notoriety; 6 nearest=1 chooses the closest one.
- 7 maxZ=16 allows an absolute height difference of up to 16 units.
- 8 mobileOnly=1 excludes items; 9 itemOnly=0 does not prohibit mobs.
- 10 includeIgnored=0 retains the effect of IgnoreList.
- 11 includeSelf=0 excludes his character.
- 12 aliveOnly=1 and 13 visibleOnly=1 leave visible candidates alive.
- 14 names="orc|troll" requires the substring orc or troll in a name already known to the client. All filters must be executed simultaneously.

### Short form of backpack search

```vb
# Short form of backpack search
#
# Searches among items and characters already downloaded by the client. You can search by type,
# color, container, distance and additional filters. The result is hex-string serial of the
# selected object; an empty string means no match. The team itself does not open containers,
# does not pick up an item, and does not attack the found target.
#
# String: for example "0x40001234". If nothing is found - "". Check the result by comparing it
# with an empty string. Do not confuse it with the number of objects found or the number of
# steps to them.

SUB Main()
    # 1 wantedType=0x0EED - gold.
    # 2 "my" is a special string of two-argument form: selects a backpack, enables recursion and any
    # color. Here the second argument is not hue.
    # For the top level, pass "backpack" instead of "my"; for the world - "ground". The number in
    # the second position, on the contrary, will be a color filter.

    # 1 wantedType=0x0EED - gold.
    VAR wantedType = 0x0EED
    VAR found = UO.FindType(wantedType, 'my')
    IF found <> '' THEN
        UO.Print('Found in backpack or a loaded subcontainer: ' + found)
    ELSE
        UO.Print('Nothing found')
    END IF
END SUB
```

**Parameter and execution notes:**

- 1 wantedType=0x0EED - gold.
- 2 "my" is a special string of two-argument form: selects a backpack, enables recursion and any color. Here the second argument is not hue.
- For the top level, pass "backpack" instead of "my"; for the world - "ground". The number in the second position, on the contrary, will be a color filter.

---

[ru](API-UO-FindType) · [en](API-UO-FindType-en) · [uk](API-UO-FindType-uk) · [de](API-UO-FindType-de) · [fr](API-UO-FindType-fr) · [it](API-UO-FindType-it) · [es](API-UO-FindType-es) · [zh-tw](API-UO-FindType-zh-tw) · [ja](API-UO-FindType-ja) · [ko](API-UO-FindType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
