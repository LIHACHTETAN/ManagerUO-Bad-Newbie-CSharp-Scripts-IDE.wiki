# UO.SetSeason

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Locally changes the displayed season.

## Exact syntax

```text
UO.SetSeason(season:Any) -> Unit
```

## Parameters

- `season` — Integer: 0..4; values ​​below 0/above 4 are limited to the nearest boundary. The number corresponds to enum Season of the client.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Bridge.SetSeason calls _world.ChangeSeason((Season)clamp(season,0,4), -1). This is a display of the client's world, and not a request to change the server season.
- Server data may later change the season again. The command does not change the map, server weather or calendar date.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteLegacyManualAlias

Locally changes the displayed season.

Bridge.SetSeason calls _world.ChangeSeason((Season)clamp(season,0,4), -1). This is a display of the client's world, and not a request to change the server season.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. SetSeason

Bridge.SetSeason calls _world.ChangeSeason((Season)clamp(season,0,4), -1). This is a display of the client's world, and not a request to change the server season.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SetSeason`.

Server data may later change the season again. The command does not change the map, server weather or calendar date.


## Examples

### Direct call

```vb
# Direct call
#
# Locally changes the displayed season.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Locally changes the displayed season.

    # Locally changes the displayed season.
    UO.SetSeason(0)
End Sub
```

**Parameter and execution notes:**

- Locally changes the displayed season.

### Explicit option

```vb
# Explicit option
#
# Locally changes the displayed season.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Bridge.SetSeason calls _world.ChangeSeason((Season)clamp(season,0,4), -1). This is a display
    # the client's world, and not a request to change the server season.

    # Bridge.SetSeason calls _world.ChangeSeason((Season)clamp(season,0,4), -1). This is a display of the client's world, and not a request to change the server season.
    UO.SetSeason(4)
End Sub
```

**Parameter and execution notes:**

- Bridge.SetSeason calls _world.ChangeSeason((Season)clamp(season,0,4), -1). This is a display of the client's world, and not a request to change the server season.

### Complete helper function

```vb
# Complete helper function
#
# Locally changes the displayed season.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Server data may later change the season again. The command does not change the map or server weather
    # or calendar date.

    # Server data may later change the season again. The command does not change the map, server weather or calendar date.
    UO.SetSeason(99)
    UO.Print("Season clamped to 4")
End Sub
```

**Parameter and execution notes:**

- Server data may later change the season again. The command does not change the map, server weather or calendar date.

---

[ru](API-UO-SetSeason) · [en](API-UO-SetSeason-en) · [uk](API-UO-SetSeason-uk) · [de](API-UO-SetSeason-de) · [fr](API-UO-SetSeason-fr) · [it](API-UO-SetSeason-it) · [es](API-UO-SetSeason-es) · [zh-tw](API-UO-SetSeason-zh-tw) · [ja](API-UO-SetSeason-ja) · [ko](API-UO-SetSeason-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
