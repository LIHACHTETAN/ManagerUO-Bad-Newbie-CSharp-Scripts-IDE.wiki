# UO.PartyMembersList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Bridge filters the non-empty entries of Party.Members and stores them serial in list order.

## Exact syntax

```text
UO.PartyMembersList() -> Any
```

## Parameters

No parameters.

## Returns

Array Integer serial members from local Party.Members. Empty entries/Serial=0 are excluded. The array may be empty.

## Behavior

- Bridge filters the non-empty entries of Party.Members and stores them serial in list order. The call does not update the group from the server and does not invite members.
- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Bridge filters the non-empty entries of Party.Members and stores them serial in list order.

Bridge filters the non-empty entries of Party.Members and stores them serial in list order. The call does not update the group from the server and does not invite members.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. PartyMembersList

Bridge filters the non-empty entries of Party.Members and stores them serial in list order. The call does not update the group from the server and does not invite members.

Array Integer serial members from local Party.Members. Empty entries/Serial=0 are excluded. The array may be empty.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `PartyMembersList`.

Reads the current local state. There is no package, target and automatic update; individual reads may see different states.


## Examples

### Direct call

```vb
# Direct call
#
# Bridge filters the non-empty entries of Party.Members and stores them serial in list order.
#
# Array Integer serial members from local Party.Members. Empty entries/Serial=0
# are excluded. The array may be empty.

Sub Main()
    # Bridge filters the non-empty entries of Party.Members and stores them serial in list order.

    # Bridge filters the non-empty entries of Party.Members and stores them serial in list order.
    Dim members = UO.PartyMembersList()
    UO.Print(UO.GetArrayLength(members))
End Sub
```

**Parameter and execution notes:**

- Bridge filters the non-empty entries of Party.Members and stores them serial in list order.

### Explicit option

```vb
# Explicit option
#
# Bridge filters the non-empty entries of Party.Members and stores them serial in list order.
#
# Array Integer serial members from local Party.Members. Empty entries/Serial=0
# are excluded. The array may be empty.

Sub Main()
    # Bridge filters the non-empty entries of Party.Members and stores them serial in list order. Challenge
    # does not update the group from the server and does not invite participants.

    # Bridge filters the non-empty entries of Party.Members and stores them serial in list order. The call does not update the group from the server and does not invite members.
    Dim members = UO.PartyMembersList()
    If UO.GetArrayLength(members) > 0 Then
        UO.Print(Hex(members[0]))
    End If
End Sub
```

**Parameter and execution notes:**

- Bridge filters the non-empty entries of Party.Members and stores them serial in list order. The call does not update the group from the server and does not invite members.

### Complete helper function

```vb
# Complete helper function
#
# Bridge filters the non-empty entries of Party.Members and stores them serial in list order.
#
# Array Integer serial members from local Party.Members. Empty entries/Serial=0
# are excluded. The array may be empty.

Sub Main()
    # Reads the current local state. There is no package, target and automatic update; separate
    # readings can see different states.

    # Reads the current local state. There is no package, target and automatic update; individual reads may see different states.
    Dim before = UO.PartyMembersList()
    UO.Wait(500)
    Dim after = UO.PartyMembersList()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Parameter and execution notes:**

- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.

---

[ru](API-UO-PartyMembersList) · [en](API-UO-PartyMembersList-en) · [uk](API-UO-PartyMembersList-uk) · [de](API-UO-PartyMembersList-de) · [fr](API-UO-PartyMembersList-fr) · [it](API-UO-PartyMembersList-it) · [es](API-UO-PartyMembersList-es) · [zh-tw](API-UO-PartyMembersList-zh-tw) · [ja](API-UO-PartyMembersList-ja) · [ko](API-UO-PartyMembersList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
