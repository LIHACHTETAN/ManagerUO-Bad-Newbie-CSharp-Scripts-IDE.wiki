[Українська](Runtime-API-30-Targeting) · [Русский](RU-Runtime-API-30-Targeting) · [English](EN-Runtime-API-30-Targeting) · [Deutsch](DE-Runtime-API-30-Targeting) · [Français](FR-Runtime-API-30-Targeting) · [Italiano](IT-Runtime-API-30-Targeting) · [Español](ES-Runtime-API-30-Targeting) · [繁體中文](ZH-TW-Runtime-API-30-Targeting) · [日本語](JA-Runtime-API-30-Targeting) · [한국어](KO-Runtime-API-30-Targeting)

# Runtime API - Sight and targets

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-canceltarget"></a>
### [UO.CancelTarget](EN-UO-Topic-targeting#uo-canceltarget)

[Targeting](EN-UO-Topic-targeting)

Cancels the active cursor and clears prepared crosshair responses.


<a id="api-uo-cancelwaittarget"></a>
### [UO.CancelWaitTarget](EN-UO-Topic-targeting#uo-cancelwaittarget)

[Targeting](EN-UO-Topic-targeting)

Clears prepared crosshair responses.


<a id="api-uo-clientrequestobjecttarget"></a>
### [UO.ClientRequestObjectTarget](EN-UO-Topic-targeting#uo-clientrequestobjecttarget)

[Targeting](EN-UO-Topic-targeting)

Opens a local crosshair for manually selecting an item or character.


<a id="api-uo-clientrequesttiletarget"></a>
### [UO.ClientRequestTileTarget](EN-UO-Topic-targeting#uo-clientrequesttiletarget)

[Targeting](EN-UO-Topic-targeting)

Opens a local crosshair for manually selecting a point/tile or object.


<a id="api-uo-clienttargetresponse"></a>
### [UO.ClientTargetResponse](EN-UO-Topic-targeting#uo-clienttargetresponse)

[Targeting](EN-UO-Topic-targeting)

Copies the result of the last local ClientRequest* to an array.


<a id="api-uo-clienttargetresponsepresent"></a>
### [UO.ClientTargetResponsePresent](EN-UO-Topic-targeting#uo-clienttargetresponsepresent)

[Targeting](EN-UO-Topic-targeting)

Checks whether a response was received to the last local select request.


<a id="api-uo-iswaittargetactive"></a>
### [UO.IsWaitTargetActive](EN-UO-Topic-targeting#uo-iswaittargetactive)

[Targeting](EN-UO-Topic-targeting)

Checks whether prepared responses remain in the target queue.


<a id="api-uo-target"></a>
### [UO.Target](EN-UO-Topic-targeting#uo-target)

[Targeting](EN-UO-Topic-targeting)

Cancels/sets the expected target or sends an explicit target packet.


<a id="api-uo-targetbyresource"></a>
### [UO.TargetByResource](EN-UO-Topic-targeting#uo-targetbyresource)

[Targeting](EN-UO-Topic-targeting)

Searches for an item by graphic, prepares a given target and uses the found item.


<a id="api-uo-targetid"></a>
### [UO.TargetID](EN-UO-Topic-targeting#uo-targetid)

[Targeting](EN-UO-Topic-targeting)

Reads the ID of the current target cursor.


<a id="api-uo-targeting"></a>
### [UO.Targeting](EN-UO-Topic-targeting#uo-targeting)

[Targeting](EN-UO-Topic-targeting)

Checks for an active target selection cursor in the client.


<a id="api-uo-targetpresent"></a>
### [UO.TargetPresent](EN-UO-Topic-targeting#uo-targetpresent)

[Targeting](EN-UO-Topic-targeting)

Checks for an active target selection cursor in the client.


<a id="api-uo-targettoobject"></a>
### [UO.TargetToObject](EN-UO-Topic-targeting#uo-targettoobject)

[Targeting](EN-UO-Topic-targeting)

Immediately responds to an already active server target serial object.


<a id="api-uo-targettotile"></a>
### [UO.TargetToTile](EN-UO-Topic-targeting#uo-targettotile)

[Targeting](EN-UO-Topic-targeting)

Immediately responds to an already active server target with tile coordinates.


<a id="api-uo-targettoxyz"></a>
### [UO.TargetToXYZ](EN-UO-Topic-targeting#uo-targettoxyz)

[Targeting](EN-UO-Topic-targeting)

Immediately responds to an already active server target with tile coordinates.


<a id="api-uo-tickstarget"></a>
### [UO.TicksTarget](EN-UO-Topic-targeting#uo-tickstarget)

[Targeting](EN-UO-Topic-targeting)

Reads the target's last provisioning timestamp via WaitTargetObject/WaitTargetTile and their calling shells.


<a id="api-uo-waitforclienttargetresponse"></a>
### [UO.WaitForClientTargetResponse](EN-UO-Topic-targeting#uo-waitforclienttargetresponse)

[Targeting](EN-UO-Topic-targeting)

Waits for local selection ClientRequestObjectTarget/ClientRequestTileTarget to complete.


<a id="api-uo-waitfortarget"></a>
### [UO.WaitForTarget](EN-UO-Topic-targeting#uo-waitfortarget)

[Targeting](EN-UO-Topic-targeting)

Waits for the active target cursor to appear within the timeout.


<a id="api-uo-waittarget"></a>
### [UO.WaitTarget](EN-UO-Topic-targeting#uo-waittarget)

[Targeting](EN-UO-Topic-targeting)

Places serial in the queue of the next target request, or selects a target using filters.


<a id="api-uo-waittargetground"></a>
### [UO.WaitTargetGround](EN-UO-Topic-targeting#uo-waittargetground)

[Targeting](EN-UO-Topic-targeting)

Searches for an item by graphic/hue and puts it in the queue for the next target.


<a id="api-uo-waittargetlast"></a>
### [UO.WaitTargetLast](EN-UO-Topic-targeting#uo-waittargetlast)

[Targeting](EN-UO-Topic-targeting)

Prepares a response to the next server target via the alias lasttarget.


<a id="api-uo-waittargetobject"></a>
### [UO.WaitTargetObject](EN-UO-Topic-targeting#uo-waittargetobject)

[Targeting](EN-UO-Topic-targeting)

Prepares one or two sequential serial responses to server sights.


<a id="api-uo-waittargetobjecttype"></a>
### [UO.WaitTargetObjectType](EN-UO-Topic-targeting#uo-waittargetobjecttype)

[Targeting](EN-UO-Topic-targeting)

Prepares two sequential targets: a given object and a found object on the ground.


<a id="api-uo-waittargetself"></a>
### [UO.WaitTargetSelf](EN-UO-Topic-targeting#uo-waittargetself)

[Targeting](EN-UO-Topic-targeting)

Prepares a response to the next server target via the alias self.


<a id="api-uo-waittargettile"></a>
### [UO.WaitTargetTile](EN-UO-Topic-targeting#uo-waittargettile)

[Targeting](EN-UO-Topic-targeting)

Prepares a coordinate target with optional tile graphics.


<a id="api-uo-waittargettype"></a>
### [UO.WaitTargetType](EN-UO-Topic-targeting#uo-waittargettype)

[Targeting](EN-UO-Topic-targeting)

Searches for an item by graphic/hue and puts it in the queue for the next target.
