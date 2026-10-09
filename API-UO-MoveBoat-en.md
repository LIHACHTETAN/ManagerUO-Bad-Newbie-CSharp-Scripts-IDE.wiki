# UO.MoveBoat

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests the direction and speed of the boat.

## Exact syntax

```text
UO.MoveBoat(Direction:Any, Speed:Any) -> Unit
```

## Parameters

- `Direction` — Integer, low-order 3 bits set the direction 0..7: N,NE,E,SE,S,SW,W,NW.
- `Speed` — Integer, limited to 0..255 and reduced to byte; 0 - stop request. Protocol code, not speed in cells/second.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Bridge.MoveBoat calls BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). The current boat and control rights are determined by the client/server.
- Does not move the character along Pathfinder, does not wait for a step and does not return the coordinates of the boat. The server may reject the request.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Requests the direction and speed of the boat.

Bridge.MoveBoat calls BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). The current boat and control rights are determined by the client/server.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. MoveBoat

Bridge.MoveBoat calls BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). The current boat and control rights are determined by the client/server.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `MoveBoat`.

Does not move the character along Pathfinder, does not wait for a step and does not return the coordinates of the boat. The server may reject the request.


## Examples

### Direct call

```vb
# Direct call
#
# Requests the direction and speed of the boat.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Requests the direction and speed of the boat.

    # Requests the direction and speed of the boat.
    UO.MoveBoat(0, 1)
End Sub
```

**Parameter and execution notes:**

- Requests the direction and speed of the boat.

### Explicit option

```vb
# Explicit option
#
# Requests the direction and speed of the boat.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Bridge.MoveBoat calls BoatMovingManager.MoveRequest((Direction)(direction&7),
    # clamp(speed,0,255)). The current boat and control rights are determined by the client/server.

    # Bridge.MoveBoat calls BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). The current boat and control rights are determined by the client/server.
    UO.MoveBoat(2, 1)
    UO.Wait(500)
    UO.StopBoat()
End Sub
```

**Parameter and execution notes:**

- Bridge.MoveBoat calls BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). The current boat and control rights are determined by the client/server.

### Complete helper function

```vb
# Complete helper function
#
# Requests the direction and speed of the boat.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Does not move the character along Pathfinder, does not wait for a step and does not return the coordinates of the boat. Server
    # may reject the request.

    # Does not move the character along Pathfinder, does not wait for a step and does not return the coordinates of the boat. The server may reject the request.
    UO.MoveBoat(0, 0)
End Sub
```

**Parameter and execution notes:**

- Does not move the character along Pathfinder, does not wait for a step and does not return the coordinates of the boat. The server may reject the request.

---

[ru](API-UO-MoveBoat) · [en](API-UO-MoveBoat-en) · [uk](API-UO-MoveBoat-uk) · [de](API-UO-MoveBoat-de) · [fr](API-UO-MoveBoat-fr) · [it](API-UO-MoveBoat-it) · [es](API-UO-MoveBoat-es) · [zh-tw](API-UO-MoveBoat-zh-tw) · [ja](API-UO-MoveBoat-ja) · [ko](API-UO-MoveBoat-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
