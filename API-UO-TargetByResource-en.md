# UO.TargetByResource

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Searches for an item in graphic, prepares a given target and uses the found item.

## Exact syntax

```text
UO.TargetByResource(ObjID:Any, Resource:Any) -> Unit
```

## Parameters

- `ObjID` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.
- `Resource` — Graphic/type item to search, ResolveType allowed; this is not the field number resource from Pascal API.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- In this implementation, FindType(ResolveType(Resource), -1, 0, -1, true) searches for an item. If found != 0, first bridge.WaitTargetObject(ObjID), then bridge.UseObject(found).
- Nothing was found - nothing is installed or used. The command does not send a separate resource-target packet; scope=0 selects items with RootContainer=Player.Serial, including inventory contents/equipment; recursive=true is transmitted by bridge, but this branch scope0 itself uses RootContainer.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Searches for an item in graphic, prepares a given target and uses the found item.

In this implementation, FindType(ResolveType(Resource), -1, 0, -1, true) searches for an item. If found != 0, first bridge.WaitTargetObject(ObjID), then bridge.UseObject(found).

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. FindType

In this implementation, FindType(ResolveType(Resource), -1, 0, -1, true) searches for an item. If found != 0, first bridge.WaitTargetObject(ObjID), then bridge.UseObject(found).

Nothing was found - nothing is installed or used. The command does not send a separate resource-target packet; scope=0 selects items with RootContainer=Player.Serial, including inventory contents/equipment; recursive=true is transmitted by bridge, but this branch scope0 itself uses RootContainer.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `FindType`.

#### 3. WaitTargetObject

Nothing was found - nothing is installed or used. The command does not send a separate resource-target packet; scope=0 selects items with RootContainer=Player.Serial, including inventory contents/equipment; recursive=true is transmitted by bridge, but this branch scope0 itself uses RootContainer.

Nothing was found - nothing is installed or used. The command does not send a separate resource-target packet; scope=0 selects items with RootContainer=Player.Serial, including inventory contents/equipment; recursive=true is transmitted by bridge, but this branch scope0 itself uses RootContainer.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `WaitTargetObject`.

#### 4. UseObject

Nothing was found - nothing is installed or used. The command does not send a separate resource-target packet; scope=0 selects items with RootContainer=Player.Serial, including inventory contents/equipment; recursive=true is transmitted by bridge, but this branch scope0 itself uses RootContainer.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `UseObject`.

Nothing was found - nothing is installed or used. The command does not send a separate resource-target packet; scope=0 selects items with RootContainer=Player.Serial, including inventory contents/equipment; recursive=true is transmitted by bridge, but this branch scope0 itself uses RootContainer.


## Examples

### Direct call

```vb
# Direct call
#
# Searches for an item in graphic, prepares a given target and uses the found item.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Searches for an item in graphic, prepares a given target and uses the found item.

    # Searches for an item in graphic, prepares a given target and uses the found item.
    UO.TargetByResource("self", "0x0E21")
End Sub
```

**Parameter and execution notes:**

- Searches for an item in graphic, prepares a given target and uses the found item.

### Explicit option

```vb
# Explicit option
#
# Searches for an item in graphic, prepares a given target and uses the found item.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # In this implementation, FindType(ResolveType(Resource), -1, 0, -1, true) searches for an item. If found !=
    # 0, first bridge.WaitTargetObject(ObjID), then bridge.UseObject(found).

    # In this implementation, FindType(ResolveType(Resource), -1, 0, -1, true) searches for an item. If found != 0, first bridge.WaitTargetObject(ObjID), then bridge.UseObject(found).
    If UO.Exists("lasttarget") Then
        UO.TargetByResource("lasttarget", "0x0E21")
    End If
End Sub
```

**Parameter and execution notes:**

- In this implementation, FindType(ResolveType(Resource), -1, 0, -1, true) searches for an item. If found != 0, first bridge.WaitTargetObject(ObjID), then bridge.UseObject(found).

### Complete helper function

```vb
# Complete helper function
#
# Searches for an item in graphic, prepares a given target and uses the found item.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Nothing was found - nothing is installed or used. The command does not send a separate
    # resource-target-package; scope=0 selects items with RootContainer=Player.Serial, including
    # inventory contents/equipment; recursive=true is transmitted by bridge, but this branch is scope0 itself
    # uses RootContainer.

    # Nothing was found - nothing is installed or used. The command does not send a separate resource-target packet; scope=0 selects items with RootContainer=Player.Serial, including inventory contents/equipment; recursive=true is transmitted by bridge, but this branch scope0 itself uses RootContainer.
    UO.TargetByResource("self", "0x0E21")
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**Parameter and execution notes:**

- Nothing was found - nothing is installed or used. The command does not send a separate resource-target packet; scope=0 selects items with RootContainer=Player.Serial, including inventory contents/equipment; recursive=true is transmitted by bridge, but this branch scope0 itself uses RootContainer.

---

[ru](API-UO-TargetByResource) · [en](API-UO-TargetByResource-en) · [uk](API-UO-TargetByResource-uk) · [de](API-UO-TargetByResource-de) · [fr](API-UO-TargetByResource-fr) · [it](API-UO-TargetByResource-it) · [es](API-UO-TargetByResource-es) · [zh-tw](API-UO-TargetByResource-zh-tw) · [ja](API-UO-TargetByResource-ja) · [ko](API-UO-TargetByResource-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
