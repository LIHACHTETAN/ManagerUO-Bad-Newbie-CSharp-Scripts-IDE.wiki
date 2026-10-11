[Українська](Runtime-API-30-Targeting) · [Русский](RU-Runtime-API-30-Targeting) · [English](EN-Runtime-API-30-Targeting) · [Deutsch](DE-Runtime-API-30-Targeting) · [Français](FR-Runtime-API-30-Targeting) · [Italiano](IT-Runtime-API-30-Targeting) · [Español](ES-Runtime-API-30-Targeting) · [繁體中文](ZH-TW-Runtime-API-30-Targeting) · [日本語](JA-Runtime-API-30-Targeting) · [한국어](KO-Runtime-API-30-Targeting)

# Runtime API - Sight and targets

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-canceltarget"></a>
### [UO.CancelTarget](EN-UO-Topic-targeting#uo-canceltarget)

[Targeting](EN-UO-Topic-targeting)

Overrides the current target cursor if it is active.

<a id="api-uo-cancelwaittarget"></a>
### [UO.CancelWaitTarget](EN-UO-Topic-targeting#uo-cancelwaittarget)

[Targeting](EN-UO-Topic-targeting)

Cancels the current target trap (set via WaitTargetObject, WaitTargetXYZ, WaitTargetTile, etc.)

<a id="api-uo-clientrequestobjecttarget"></a>
### [UO.ClientRequestObjectTarget](EN-UO-Topic-targeting#uo-clientrequestobjecttarget)

[Targeting](EN-UO-Topic-targeting)

Opens the user's local item/character selection crosshair. Resets the previous response. This is not a server crosshair expectation or an automatic target. Read the result through ClientTargetResponse after ClientTargetResponsePresent/WaitForClientTargetResponse. The choice of land is not taken as an object; the stale callback of the previous request is ignored.

<a id="api-uo-clientrequesttiletarget"></a>
### [UO.ClientRequestTileTarget](EN-UO-Topic-targeting#uo-clientrequesttiletarget)

[Targeting](EN-UO-Topic-targeting)

Opens the user's local sight, which allows tile and object selection. The answer is taken through ClientTargetResponse; the new request resets the old response.

<a id="api-uo-clienttargetresponse"></a>
### [UO.ClientTargetResponse](EN-UO-Topic-targeting#uo-clienttargetresponse)

[Targeting](EN-UO-Topic-targeting)

Returns a copy of the array [serial, graphic, x, y, z]. For ground/static, serial is 0. Before the answer, if canceled or inappropriate selection, the array is empty. Check its length first; the fact that a selection has been completed does not guarantee five elements.

<a id="api-uo-clienttargetresponsepresent"></a>
### [UO.ClientTargetResponsePresent](EN-UO-Topic-targeting#uo-clienttargetresponsepresent)

[Targeting](EN-UO-Topic-targeting)

Returns 1 if the callback of the last user selection has already completed, otherwise 0. Completion may mean cancellation; check the length of ClientTargetResponse() separately.

<a id="api-uo-iswaittargetactive"></a>
### [UO.IsWaitTargetActive](EN-UO-Topic-targeting#uo-iswaittargetactive)

[Targeting](EN-UO-Topic-targeting)

Returns true if the target's trap is currently armed, that is, a previous call WaitTargetObject, WaitTargetSelf, WaitTargetLast, WaitTargetTile, WaitTargetXYZ, WaitTargetType, or WaitTargetGround queued a response to the target, which hasn't worked yet.

<a id="api-uo-target"></a>
### [UO.Target](EN-UO-Topic-targeting#uo-target)

[Targeting](EN-UO-Topic-targeting)

Different overloads perform different operations. Target() cancels the current/prepared target. Target(object) queues the object like WaitTargetObject. Target(targetKey,target) sends a protocol response with an explicit target ID; target can be serial, a named object, or the string 'lasttile'. The seven arguments specify targetKey, object, targetType, graphic/type, x,y,z; targetType=0 — object, 1 — cell. For a normal script, WaitTargetObject/WaitTargetTile are preferred: targetKey for a low-level form must match the server request.

<a id="api-uo-targetbyresource"></a>
### [UO.TargetByResource](EN-UO-Topic-targeting#uo-targetbyresource)

[Targeting](EN-UO-Topic-targeting)

Sends a "target by resource" packet to the server, targeting the specified object with the resource type.

<a id="api-uo-targetid"></a>
### [UO.TargetID](EN-UO-Topic-targeting#uo-targetid)

[Targeting](EN-UO-Topic-targeting)

Returns ID of the current target cursor.

<a id="api-uo-targeting"></a>
### [UO.Targeting](EN-UO-Topic-targeting#uo-targeting)

[Targeting](EN-UO-Topic-targeting)

Returns 1 if the server/client targeting engine TargetManager is currently active, 0 otherwise. The check does not select a target or queue a response.

<a id="api-uo-targetpresent"></a>
### [UO.TargetPresent](EN-UO-Topic-targeting#uo-targetpresent)

[Targeting](EN-UO-Topic-targeting)

Returns 1 if the server/client targeting engine TargetManager is currently active, 0 otherwise. The check does not select a target or queue a response.

<a id="api-uo-targettoobject"></a>
### [UO.TargetToObject](EN-UO-Topic-targeting#uo-targettoobject)

[Targeting](EN-UO-Topic-targeting)

In this build, calls WaitTargetObject and puts serial in the response queue. Therefore, the team can prepare a response even before the server sight appears. There is no return value; sending a response does not guarantee the success of the server action.

<a id="api-uo-targettotile"></a>
### [UO.TargetToTile](EN-UO-Topic-targeting#uo-targettotile)

[Targeting](EN-UO-Topic-targeting)

Queues the response type,x,y,z to the server target via WaitTargetTile. The name TargetToTile does not necessarily mean an immediate response: if there is no sight yet, the response remains prepared.

<a id="api-uo-targettoxyz"></a>
### [UO.TargetToXYZ](EN-UO-Topic-targeting#uo-targettoxyz)

[Targeting](EN-UO-Topic-targeting)

Places x,y,z coordinates in the response queue to the server sight with graphic/type=0. Game map coordinates are used, not screen pixels.

<a id="api-uo-tickstarget"></a>
### [UO.TicksTarget](EN-UO-Topic-targeting#uo-tickstarget)

[Targeting](EN-UO-Topic-targeting)

Returns the saved value of UO.Timer at the time the target was prepared in the corresponding commands. The unit is a tenth of a second; is not a ID sight.

<a id="api-uo-waitforclienttargetresponse"></a>
### [UO.WaitForClientTargetResponse](EN-UO-Topic-targeting#uo-waitforclienttargetresponse)

[Targeting](EN-UO-Topic-targeting)

Waits for the user to complete the last local selection: 1 - callback received, 0 - timeout. Parameter in milliseconds, polling step no more than 25 ms. Canceling also terminates the request, so check the ClientTargetResponse() array.

<a id="api-uo-waitfortarget"></a>
### [UO.WaitForTarget](EN-UO-Topic-targeting#uo-waitfortarget)

[Targeting](EN-UO-Topic-targeting)

Waits no more than the specified number of milliseconds for the server crosshair to appear. Returns 1 if target cursor is present and 0 if time has expired. Zero or negative timeout means checking without a long wait. The polling period in this build is no more than 25 ms; the old reference's statement about 100 ms does not apply here. Does not select an object or set an automatic target. The general TargetManager is checked: the active local selection cursor can also influence the result. Don't use ClientRequestObjectTarget as a way to wait for a server request.

<a id="api-uo-waittarget"></a>
### [UO.WaitTarget](EN-UO-Topic-targeting#uo-waittarget)

[Targeting](EN-UO-Topic-targeting)

Compact automatic target selection. The specific serial/named object is queued directly. The values ​​0 and -1 enable searching by loaded characters/items with filters type, color, distance, notoriety, nearest and maxZ; Ignore is taken into account. If there is no match, the prepared target is cleared. The team does not begin casting or using the item.

<a id="api-uo-waittargetground"></a>
### [UO.WaitTargetGround](EN-UO-Topic-targeting#uo-waittargetground)

[Targeting](EN-UO-Topic-targeting)

Searches for a loaded item on the ground based on graphics and optional color, then places it serial in the target queue. This is a search for an item, not a static map tile. If there is no result, cancels the next automatic response.

<a id="api-uo-waittargetlast"></a>
### [UO.WaitTargetLast](EN-UO-Topic-targeting#uo-waittargetlast)

[Targeting](EN-UO-Topic-targeting)

Places lasttarget in the response queue to the server target. Make sure the last target is still valid.

<a id="api-uo-waittargetobject"></a>
### [UO.WaitTargetObject](EN-UO-Topic-targeting#uo-waittargetobject)

[Targeting](EN-UO-Topic-targeting)

Places serial in the response queue to the server target. If the sight is already available, the manager can respond immediately; otherwise the target waits for the next sight. Two arguments specify a sequence of two objects. This command does not trigger the action itself (cast, use of a tool or skill). The string form allows named objects, such as self and lasttarget.

<a id="api-uo-waittargetobjecttype"></a>
### [UO.WaitTargetObjectType](EN-UO-Topic-targeting#uo-waittargetobjecttype)

[Targeting](EN-UO-Topic-targeting)

Prepares a sequence of two targets: an explicitly specified object id and a graphic object of type/color found on the ground. If one of the objects is not found, the next automatic target is canceled.

<a id="api-uo-waittargetself"></a>
### [UO.WaitTargetSelf](EN-UO-Topic-targeting#uo-waittargetself)

[Targeting](EN-UO-Topic-targeting)

Places the current character in the response queue for the server crosshair. Equivalent to WaitTargetObject("self").

<a id="api-uo-waittargettile"></a>
### [UO.WaitTargetTile](EN-UO-Topic-targeting#uo-waittargettile)

[Targeting](EN-UO-Topic-targeting)

Places tile coordinates in the response queue for the server target. The one-argument form only accepts the string 'lasttile'. If the last tile is missing, the next automatic response is canceled. The x,y,z form uses graphic/type=0; the type,x,y,z form allows you to specify graphics. Use valid map coordinates and elevation; This is not a mouse terrain selection command.

<a id="api-uo-waittargettype"></a>
### [UO.WaitTargetType](EN-UO-Topic-targeting#uo-waittargettype)

[Targeting](EN-UO-Topic-targeting)

Searches for an item of the specified graphic in the backpack, including the loaded contents of nested containers, and puts the found serial in the target queue. The omitted color is -1 (any color). If an item is missing, it reports this and cancels the next automatic response.
