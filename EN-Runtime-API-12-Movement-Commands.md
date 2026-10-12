[Українська](Runtime-API-12-Movement-Commands) · [Русский](RU-Runtime-API-12-Movement-Commands) · [English](EN-Runtime-API-12-Movement-Commands) · [Deutsch](DE-Runtime-API-12-Movement-Commands) · [Français](FR-Runtime-API-12-Movement-Commands) · [Italiano](IT-Runtime-API-12-Movement-Commands) · [Español](ES-Runtime-API-12-Movement-Commands) · [繁體中文](ZH-TW-Runtime-API-12-Movement-Commands) · [日本語](JA-Runtime-API-12-Movement-Commands) · [한국어](KO-Runtime-API-12-Movement-Commands)

# Runtime API — Movement commands

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-addstep"></a>
### [UO.AddStep](EN-UO-Topic-movement#uo-addstep)

[Movement](EN-UO-Topic-movement)

Adds the passed values ​​to the compatibility list of the same name for the current runtime. Elements are serialized via |; This is a change to the local list, not an independent game action.

<a id="api-uo-cancelmove"></a>
### [UO.CancelMove](EN-UO-Topic-movement#uo-cancelmove)

[Movement](EN-UO-Topic-movement)

Prevents further movement through the script manager. CancelMove calls the same path as MoveOff. For subsequent move commands, the resolution can be restored by MoveOn().

<a id="api-uo-fixwalk"></a>
### [UO.FixWalk](EN-UO-Topic-movement#uo-fixwalk)

[Movement](EN-UO-Topic-movement)

Outdated command to fix another native client. In ClassicUO it only prints a message that such a patch is not required. Does not alter movement, speech or containers.

<a id="api-uo-getdirection"></a>
### [UO.GetDirection](EN-UO-Topic-movement#uo-getdirection)

[Movement](EN-UO-Topic-movement)

Returns the direction (0–7) in which the mobile with ObjID is facing.

<a id="api-uo-getnextstepz"></a>
### [UO.GetNextStepZ](EN-UO-Topic-world-geometry#uo-getnextstepz)

[World & Geometry](EN-UO-Topic-world-geometry)

Computes the expected Z level for the next step from (CurrX, CurrY) in the direction (DestX, DestY) in world WorldNum, starting at CurrZ.

<a id="api-uo-getwalkmounttimer"></a>
### [UO.GetWalkMountTimer](EN-UO-Topic-movement#uo-getwalkmounttimer)

[Movement](EN-UO-Topic-movement)

Returns the current walk delay (in milliseconds) used when the character is mounted and walking.

<a id="api-uo-getwalkunmounttimer"></a>
### [UO.GetWalkUnmountTimer](EN-UO-Topic-movement#uo-getwalkunmounttimer)

[Movement](EN-UO-Topic-movement)

Returns the current walk delay (in milliseconds) used when the character is walking.

<a id="api-uo-laststepquseddoor"></a>
### [UO.LastStepQUsedDoor](EN-UO-Topic-movement#uo-laststepquseddoor)

[Movement](EN-UO-Topic-movement)

When `moveOpenDoor` is enabled, `StepQ` now probes the actual ClassicUO door in the step direction and updates this state automatically before queuing the step. If no represented door is found, the normal OpenDoor fallback is still attempted but the automatic recognized-door flag remains `0`.

<a id="api-uo-massmove"></a>
### [UO.MassMove](EN-UO-Topic-items#uo-massmove)

[Items](EN-UO-Topic-items)

Allows you to duplicate the movement of one reference item with many of the same type.

<a id="api-uo-masspricemove"></a>
### [UO.MassPriceMove](EN-UO-Topic-shops-vendors#uo-masspricemove)

[Shops & Vendors](EN-UO-Topic-shops-vendors)

For shards in which the price of an item is set at the moment the item is placed in the vendor's bag (for example, AoP, Wolfpack), you can use the MassPriceMove command to set the price for a large number of identical items.

<a id="api-uo-move"></a>
### [UO.Move](EN-UO-Topic-movement#uo-move)

[Movement](EN-UO-Topic-movement)

Returns the current movement state via IsMoving: 1 - the character is moving, 0 - not moving. Does not accept coordinates and does not start route search. If the result is non-zero, updates TicksAnim. To move to a point, use MoveXY, NewMoveXY or MoveXYZ.

<a id="api-uo-movebetweentwocorners"></a>
### [UO.moveBetweenTwoCorners](EN-UO-Topic-movement-Part-2#uo-movebetweentwocorners)

[Movement](EN-UO-Topic-movement)

The getter returns the current flag; the setter stores true/false. The Pathfinder applies it separately from moveThroughCorner when both orthogonal side cells of a diagonal are blocked.

<a id="api-uo-moveboat"></a>
### [UO.MoveBoat](EN-UO-Topic-boats#uo-moveboat)

[Boats](EN-UO-Topic-boats)

Controls the boat piloted by the character through the HS batch control (the same mechanism as mouse control in the official client; 0xBF batch, 0x33 subcommand).

<a id="api-uo-moveexitondisconnect"></a>
### [UO.moveExitOnDisconnect](EN-UO-Topic-movement-Part-2#uo-moveexitondisconnect)

[Movement](EN-UO-Topic-movement)

The getter returns the current bool state; the setter normalizes to 0/1. When true, the wrapper and Pathfinder abort on disconnect. When false, out-of-game processing pauses without clearing the route, allowing later continuation after reconnection if the surrounding caller remains active.

<a id="api-uo-moveheuristicmult"></a>
### [UO.moveHeuristicMult](EN-UO-Topic-movement-Part-2#uo-moveheuristicmult)

[Movement](EN-UO-Topic-movement)

The getter returns the configured non-negative weight; the setter clamps negative input to 0. MoveTo applies max(1,value). Optimized=true uses that weight in the A* remaining-distance cost; Optimized=false forces an effective value of 1 for that request.

<a id="api-uo-moveitem"></a>
### [UO.MoveItem](EN-UO-Topic-items-Part-2#uo-moveitem)

[Items](EN-UO-Topic-items)

Moves an item to the specified container or to the ground.

<a id="api-uo-moveitems"></a>
### [UO.MoveItems](EN-UO-Topic-items-Part-2#uo-moveitems)

[Items](EN-UO-Topic-items)

Moves all items of the specified type and color from the source container to the destination container.

<a id="api-uo-moveoff"></a>
### [UO.MoveOff](EN-UO-Topic-movement#uo-moveoff)

[Movement](EN-UO-Topic-movement)

Prevents further movement through the script manager. CancelMove calls the same path as MoveOff. For subsequent move commands, the resolution can be restored by MoveOn().

<a id="api-uo-moveon"></a>
### [UO.MoveOn](EN-UO-Topic-movement#uo-moveon)

[Movement](EN-UO-Topic-movement)

Allows movement through the client script manager. Does not set a route and does not send the character to a point.

<a id="api-uo-moverstop"></a>
### [UO.MoverStop](EN-UO-Topic-movement#uo-moverstop)

[Movement](EN-UO-Topic-movement)

Stops the current client's pathfinding/movement through StopMoving. Doesn't set a new goal.

<a id="api-uo-moveturncost"></a>
### [UO.moveTurnCost](EN-UO-Topic-movement-Part-2#uo-moveturncost)

[Movement](EN-UO-Topic-movement)

The getter returns the stored non-negative cost; the setter clamps negative input to 0. Scripted A* adds this cost whenever a candidate route changes direction after the first step, preferring straighter routes as the value grows.

<a id="api-uo-movexy"></a>
### [UO.MoveXY](EN-UO-Topic-movement#uo-movexy)

[Movement](EN-UO-Topic-movement)

Moves the character to Xdst,Ydst with the current height and Accuracy tolerance. Returns 1 only when the final tolerance is reached, otherwise 0. Optimized includes checking the next four cells of the route; without it, the closest one is checked. A pre-calculated A* is used with rescheduling when obstacles change. Accuracy is limited to 0–20 cells, Running is converted to a boolean value. This is a separate mechanism from the manual mouse crawl sliders.

<a id="api-uo-movexyz"></a>
### [UO.MoveXYZ](EN-UO-Topic-movement#uo-movexyz)

[Movement](EN-UO-Topic-movement)

Moves to a 3D point x,y,z. accuracyXY — horizontal tolerance (0–20), accuracyZ — vertical tolerance (0–255), running — running mode. Returns 1 only if both tolerances are reached. In extended forms, timeout is specified in ms, maxSteps limits the number of steps; 0 means no additional restriction. The omitted avoidMobiles/openDoors are inherited from runtime.

<a id="api-uo-pmove"></a>
### [UO.PMove](EN-UO-Topic-movement-Part-2#uo-pmove)

[Movement](EN-UO-Topic-movement)

Legacy sequential move to x,y: chooses direction, takes a step and waits 75 ms, repeating until point is reached or 30 seconds. Does not use full A*. The three-argument form accepts z, but the current implementation does not use it. To account for heights and obstacles, use MoveXYZ.

<a id="api-uo-predicteddirection"></a>
### [UO.PredictedDirection](EN-UO-Topic-movement-Part-2#uo-predicteddirection)

[Movement](EN-UO-Topic-movement)

Returns the character's predicted direction based on the current motion path.

<a id="api-uo-removeearrings"></a>
### [UO.RemoveEarrings](EN-UO-Topic-character-Part-4#uo-removeearrings)

[Character](EN-UO-Topic-character)

Remove earrings

<a id="api-uo-removefigure"></a>
### [UO.RemoveFigure](EN-UO-Topic-client-ui#uo-removefigure)

[Client UI](EN-UO-Topic-client-ui)

Removes the corresponding client-side overlay from `WorldMapGump` and from C# runtime figure state.

<a id="api-uo-removefromparty"></a>
### [UO.RemoveFromParty](EN-UO-Topic-party#uo-removefromparty)

[Party](EN-UO-Topic-party)

Sends a request to exclude the specified mobile from the group (party).

<a id="api-uo-removehat"></a>
### [UO.RemoveHat](EN-UO-Topic-character-Part-4#uo-removehat)

[Character](EN-UO-Topic-character)

Removes an item from the Hat layer via Unequip. The result depends on the availability of the item and the server permission of the operation.

<a id="api-uo-removeneckless"></a>
### [UO.RemoveNeckless](EN-UO-Topic-character-Part-4#uo-removeneckless)

[Character](EN-UO-Topic-character)

Remove the necklace

<a id="api-uo-removering"></a>
### [UO.RemoveRing](EN-UO-Topic-character-Part-4#uo-removering)

[Character](EN-UO-Topic-character)

Removes an item from the Ring layer via Unequip.

<a id="api-uo-removeuserstatic"></a>
### [UO.RemoveUserStatic](EN-UO-Topic-world-geometry-Part-2#uo-removeuserstatic)

[World & Geometry](EN-UO-Topic-world-geometry)

Removes a custom static object by its ID from the local map data.

<a id="api-uo-specmove"></a>
### [UO.Specmove](EN-UO-Topic-combat#uo-specmove)

[Combat](EN-UO-Topic-combat)

Sends one step: direction normalized by AND 7, optional running enables running. This is not building a route to coordinates.

<a id="api-uo-step"></a>
### [UO.Step](EN-UO-Topic-movement-Part-2#uo-step)

[Movement](EN-UO-Topic-movement)

Queues the movement request and waits for the ACK/DENY associated with that exact sequence, returning the runtime movement result code.

<a id="api-uo-stepq"></a>
### [UO.StepQ](EN-UO-Topic-movement-Part-2#uo-stepq)

[Movement](EN-UO-Topic-movement)

Queues one movement request through PlayerMobile.Walker and returns the real walk sequence/request identifier without waiting for acknowledgement.

<a id="api-uo-stopboat"></a>
### [UO.StopBoat](EN-UO-Topic-boats#uo-stopboat)

[Boats](EN-UO-Topic-boats)

Stops the boat the character is driving.
