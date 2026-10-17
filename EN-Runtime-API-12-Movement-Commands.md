[Українська](Runtime-API-12-Movement-Commands) · [Русский](RU-Runtime-API-12-Movement-Commands) · [English](EN-Runtime-API-12-Movement-Commands) · [Deutsch](DE-Runtime-API-12-Movement-Commands) · [Français](FR-Runtime-API-12-Movement-Commands) · [Italiano](IT-Runtime-API-12-Movement-Commands) · [Español](ES-Runtime-API-12-Movement-Commands) · [繁體中文](ZH-TW-Runtime-API-12-Movement-Commands) · [日本語](JA-Runtime-API-12-Movement-Commands) · [한국어](KO-Runtime-API-12-Movement-Commands)

# Runtime API — Movement commands

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-addstep"></a>
### [UO.AddStep](EN-UO-Topic-movement#uo-addstep)

[Movement](EN-UO-Topic-movement)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-cancelmove"></a>
### [UO.CancelMove](EN-UO-Topic-movement#uo-cancelmove)

[Movement](EN-UO-Topic-movement)

Disables allowing further movement by the script via MoveOff.


<a id="api-uo-fixwalk"></a>
### [UO.FixWalk](EN-UO-Topic-movement#uo-fixwalk)

[Movement](EN-UO-Topic-movement)

Prints a notice that the legacy native client patch FixWalk is not required by ClassicUO.


<a id="api-uo-getdirection"></a>
### [UO.GetDirection](EN-UO-Topic-movement#uo-getdirection)

[Movement](EN-UO-Topic-movement)

Reads the character direction from the client model.


<a id="api-uo-getnextstepz"></a>
### [UO.GetNextStepZ](EN-UO-Topic-world-geometry#uo-getnextstepz)

[World & Geometry](EN-UO-Topic-world-geometry)

Calculates the estimated height of the next step in the specified direction.


<a id="api-uo-getwalkmounttimer"></a>
### [UO.GetWalkMountTimer](EN-UO-Topic-movement#uo-getwalkmounttimer)

[Movement](EN-UO-Topic-movement)

Shows the configured interval of one step of horseback walking in milliseconds. Useful for checking the mode, estimating the timing and saving the setting before slowing down temporarily.


<a id="api-uo-getwalkunmounttimer"></a>
### [UO.GetWalkUnmountTimer](EN-UO-Topic-movement#uo-getwalkunmounttimer)

[Movement](EN-UO-Topic-movement)

Shows the configured interval of one walking step in milliseconds. Useful for checking the mode, estimating the timing and saving the setting before slowing down temporarily.


<a id="api-uo-laststepquseddoor"></a>
### [UO.LastStepQUsedDoor](EN-UO-Topic-movement#uo-laststepquseddoor)

[Movement](EN-UO-Topic-movement)

Reads or manually changes the door opening attempt flag of the last StepQ command.


<a id="api-uo-massmove"></a>
### [UO.MassMove](EN-UO-Topic-items#uo-massmove)

[Items](EN-UO-Topic-items)

Enables a one-time mass transfer of items of the selected type. After Activate MassMove, drag one suitable item with the mouse: the source container is determined from it. Other items of this type from the same source follow automatically. The third parameter is TYPE/Graphic, not the item's ID. All forms include waiting for the first manual transfer; the explicit destination specifies where it will go.


<a id="api-uo-masspricemove"></a>
### [UO.MassPriceMove](EN-UO-Topic-shops-vendors#uo-masspricemove)

[Shops & Vendors](EN-UO-Topic-shops-vendors)

Enables mass transfer of items of one TYPE with automatic pricing in your vendor's inventory. The source is determined by the first manual transfer. Each stack is transferred entirely and is considered one item; after his price request, the client responds and only then continues the queue.


<a id="api-uo-move"></a>
### [UO.Move](EN-UO-Topic-movement#uo-move)

[Movement](EN-UO-Topic-movement)

Reads if there is an automatic route or character steps that have not yet been completed.


<a id="api-uo-movebetweentwocorners"></a>
### [UO.moveBetweenTwoCorners](EN-UO-Topic-movement-Part-2#uo-movebetweentwocorners)

[Movement](EN-UO-Topic-movement)

Diagonal resolution with two side squares blocked.


<a id="api-uo-moveboat"></a>
### [UO.MoveBoat](EN-UO-Topic-boats#uo-moveboat)

[Boats](EN-UO-Topic-boats)

Requests the direction and speed of the boat.


<a id="api-uo-moveexitondisconnect"></a>
### [UO.moveExitOnDisconnect](EN-UO-Topic-movement-Part-2#uo-moveexitondisconnect)

[Movement](EN-UO-Topic-movement)

Stop/refuse movement when the connection is disconnected.


<a id="api-uo-moveheuristicmult"></a>
### [UO.moveHeuristicMult](EN-UO-Topic-movement-Part-2#uo-moveheuristicmult)

[Movement](EN-UO-Topic-movement)

Pathfinder heuristic multiplier as a percentage.


<a id="api-uo-moveitem"></a>
### [UO.MoveItem](EN-UO-Topic-items-Part-2#uo-moveitem)

[Items](EN-UO-Topic-items)

Transfers one specific item/stack via serial: capture and drop into a container or onto the ground.


<a id="api-uo-moveitems"></a>
### [UO.MoveItems](EN-UO-Topic-items-Part-2#uo-moveitems)

[Items](EN-UO-Topic-items)

Transfers all suitable items directly from one container to another or to the ground. Items are selected by graphic and hue; each stack is transferred entirely. This is carrying things, not character walking or interactive activation of MassMove.


<a id="api-uo-moveoff"></a>
### [UO.MoveOff](EN-UO-Topic-movement#uo-moveoff)

[Movement](EN-UO-Topic-movement)

Disables compatible PMove key steps.


<a id="api-uo-moveon"></a>
### [UO.MoveOn](EN-UO-Topic-movement#uo-moveon)

[Movement](EN-UO-Topic-movement)

Enables compatible PMove key steps.


<a id="api-uo-moverstop"></a>
### [UO.MoverStop](EN-UO-Topic-movement#uo-moverstop)

[Movement](EN-UO-Topic-movement)

Stops Pathfinder's automatic route.


<a id="api-uo-moveturncost"></a>
### [UO.moveTurnCost](EN-UO-Topic-movement-Part-2#uo-moveturncost)

[Movement](EN-UO-Topic-movement)

Additional cost of changing direction when finding a path.


<a id="api-uo-movexy"></a>
### [UO.MoveXY](EN-UO-Topic-movement#uo-movexy)

[Movement](EN-UO-Topic-movement)

Moves the character to X/Y with five required parameters and waits for the result.


<a id="api-uo-movexyz"></a>
### [UO.MoveXYZ](EN-UO-Topic-movement#uo-movexyz)

[Movement](EN-UO-Topic-movement)

Moves the character to a point in the world with separate horizontal and vertical tolerances.


<a id="api-uo-pmove"></a>
### [UO.PMove](EN-UO-Topic-movement-Part-2#uo-pmove)

[Movement](EN-UO-Topic-movement)

Compatible move command to X/Y via separate key steps with a limit of 30 seconds.


<a id="api-uo-predicteddirection"></a>
### [UO.PredictedDirection](EN-UO-Topic-movement-Part-2#uo-predicteddirection)

[Movement](EN-UO-Topic-movement)

Reads the predicted direction side after the character's already queued steps.


<a id="api-uo-removeearrings"></a>
### [UO.RemoveEarrings](EN-UO-Topic-character-Part-4#uo-removeearrings)

[Character](EN-UO-Topic-character)

Requests removal of an item from the Ear layer.


<a id="api-uo-removefigure"></a>
### [UO.RemoveFigure](EN-UO-Topic-client-ui#uo-removefigure)

[Client UI](EN-UO-Topic-client-ui)

Deletes a local map figure by its ID.


<a id="api-uo-removefromparty"></a>
### [UO.RemoveFromParty](EN-UO-Topic-party#uo-removefromparty)

[Party](EN-UO-Topic-party)

Requests the removal of a group member via serial.


<a id="api-uo-removehat"></a>
### [UO.RemoveHat](EN-UO-Topic-character-Part-4#uo-removehat)

[Character](EN-UO-Topic-character)

Requests removal of an item from the Hat layer.


<a id="api-uo-removeneckless"></a>
### [UO.RemoveNeckless](EN-UO-Topic-character-Part-4#uo-removeneckless)

[Character](EN-UO-Topic-character)

Requests an item to be removed from the Neck layer.


<a id="api-uo-removering"></a>
### [UO.RemoveRing](EN-UO-Topic-character-Part-4#uo-removering)

[Character](EN-UO-Topic-character)

Requests removal of an item from the Ring layer.


<a id="api-uo-removeuserstatic"></a>
### [UO.RemoveUserStatic](EN-UO-Topic-world-geometry-Part-2#uo-removeuserstatic)

[World & Geometry](EN-UO-Topic-world-geometry)

Deletes the user static record at ID.


<a id="api-uo-specmove"></a>
### [UO.Specmove](EN-UO-Topic-combat#uo-specmove)

[Combat](EN-UO-Topic-combat)

Sends one step request directly to the bridge.


<a id="api-uo-step"></a>
### [UO.Step](EN-UO-Topic-movement-Part-2#uo-step)

[Movement](EN-UO-Topic-movement)

Requests a single step/rotation and, if a step was sent, waits for server confirmation.


<a id="api-uo-stepq"></a>
### [UO.StepQ](EN-UO-Topic-movement-Part-2#uo-stepq)

[Movement](EN-UO-Topic-movement)

Requests one step through the queue; the additional form may wait for the queue to become free and to be confirmed.


<a id="api-uo-stopboat"></a>
### [UO.StopBoat](EN-UO-Topic-boats#uo-stopboat)

[Boats](EN-UO-Topic-boats)

Requests the boat to stop moving.

[UO.LimitMove](EN-API-UO-LimitMove) — Movement distance limit. UO.LimitMove controls destination distance: default 2000, zero unlimited. There are no hidden 4096-step/node or 10000-node caps. Work is sliced and can be stopped. GetPathArray respects the numeric moveThroughNPC stamina threshold and moveOpenDoor.
