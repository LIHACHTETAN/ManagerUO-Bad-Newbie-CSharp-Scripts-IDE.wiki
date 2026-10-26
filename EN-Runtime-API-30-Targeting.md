[Українська](Runtime-API-30-Targeting) · [Русский](RU-Runtime-API-30-Targeting) · [English](EN-Runtime-API-30-Targeting) · [Deutsch](DE-Runtime-API-30-Targeting) · [Français](FR-Runtime-API-30-Targeting) · [Italiano](IT-Runtime-API-30-Targeting) · [Español](ES-Runtime-API-30-Targeting) · [繁體中文](ZH-TW-Runtime-API-30-Targeting) · [日本語](JA-Runtime-API-30-Targeting) · [한국어](KO-Runtime-API-30-Targeting)

# Runtime API - Sight and targets

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-canceltarget"></a>
### [UO.CancelTarget](EN-UO-Topic-targeting#uocanceltarget)

[Targeting](EN-UO-Topic-targeting)

Cancels the active cursor and clears prepared crosshair responses.


<a id="api-uo-cancelwaittarget"></a>
### [UO.CancelWaitTarget](EN-UO-Topic-targeting#uocancelwaittarget)

[Targeting](EN-UO-Topic-targeting)

Clears prepared crosshair responses.


<a id="api-uo-clientrequestobjecttarget"></a>
### [UO.ClientRequestObjectTarget](EN-UO-Topic-targeting#uoclientrequestobjecttarget)

[Targeting](EN-UO-Topic-targeting)

Opens a local crosshair for manually selecting an item or character.


<a id="api-uo-clientrequesttiletarget"></a>
### [UO.ClientRequestTileTarget](EN-UO-Topic-targeting#uoclientrequesttiletarget)

[Targeting](EN-UO-Topic-targeting)

Opens a local crosshair for manually selecting a point/tile or object.


<a id="api-uo-clienttargetresponse"></a>
### [UO.ClientTargetResponse](EN-UO-Topic-targeting#uoclienttargetresponse)

[Targeting](EN-UO-Topic-targeting)

Copies the result of the last local ClientRequest* to an array.


<a id="api-uo-clienttargetresponsepresent"></a>
### [UO.ClientTargetResponsePresent](EN-UO-Topic-targeting#uoclienttargetresponsepresent)

[Targeting](EN-UO-Topic-targeting)

Checks whether a response was received to the last local select request.


<a id="api-uo-iswaittargetactive"></a>
### [UO.IsWaitTargetActive](EN-UO-Topic-targeting#uoiswaittargetactive)

[Targeting](EN-UO-Topic-targeting)

Checks whether prepared responses remain in the target queue.


<a id="api-uo-target"></a>
### [UO.Target](EN-UO-Topic-targeting#uotarget)

[Targeting](EN-UO-Topic-targeting)

Cancels/sets the expected target or sends an explicit target packet.


<a id="api-uo-targetbyresource"></a>
### [UO.TargetByResource](EN-UO-Topic-targeting#uotargetbyresource)

[Targeting](EN-UO-Topic-targeting)

Searches for an item by graphic, prepares a given target and uses the found item.


<a id="api-uo-targetid"></a>
### [UO.TargetID](EN-UO-Topic-targeting#uotargetid)

[Targeting](EN-UO-Topic-targeting)

Reads the ID of the current target cursor.


<a id="api-uo-targeting"></a>
### [UO.Targeting](EN-UO-Topic-targeting#uotargeting)

[Targeting](EN-UO-Topic-targeting)

Checks for an active target selection cursor in the client.


<a id="api-uo-targetpresent"></a>
### [UO.TargetPresent](EN-UO-Topic-targeting#uotargetpresent)

[Targeting](EN-UO-Topic-targeting)

Checks for an active target selection cursor in the client.


<a id="api-uo-targettoobject"></a>
### [UO.TargetToObject](EN-UO-Topic-targeting#uotargettoobject)

[Targeting](EN-UO-Topic-targeting)

Immediately responds to an already active server target serial object.


<a id="api-uo-targettotile"></a>
### [UO.TargetToTile](EN-UO-Topic-targeting#uotargettotile)

[Targeting](EN-UO-Topic-targeting)

Immediately responds to an already active server target with tile coordinates.


<a id="api-uo-targettoxyz"></a>
### [UO.TargetToXYZ](EN-UO-Topic-targeting#uotargettoxyz-1)

[Targeting](EN-UO-Topic-targeting)

Immediately responds to an already active server target with tile coordinates.


<a id="api-uo-tickstarget"></a>
### [UO.TicksTarget](EN-UO-Topic-targeting#uotickstarget)

[Targeting](EN-UO-Topic-targeting)

Reads the target's last provisioning timestamp via WaitTargetObject/WaitTargetTile and their calling shells.


<a id="api-uo-waitforclienttargetresponse"></a>
### [UO.WaitForClientTargetResponse](EN-UO-Topic-targeting#uowaitforclienttargetresponse)

[Targeting](EN-UO-Topic-targeting)

Waits for local selection ClientRequestObjectTarget/ClientRequestTileTarget to complete.


<a id="api-uo-waitfortarget"></a>
### [UO.WaitForTarget](EN-UO-Topic-targeting#uowaitfortarget)

[Targeting](EN-UO-Topic-targeting)

Waits for the active target cursor to appear within the timeout.


<a id="api-uo-waittarget"></a>
### [UO.WaitTarget](EN-UO-Topic-targeting#uowaittarget)

[Targeting](EN-UO-Topic-targeting)

Places serial in the queue of the next target request, or selects a target using filters.


<a id="api-uo-waittargetground"></a>
### [UO.WaitTargetGround](EN-UO-Topic-targeting#uowaittargetground)

[Targeting](EN-UO-Topic-targeting)

Searches for an item by graphic/hue and puts it in the queue for the next target.


<a id="api-uo-waittargetlast"></a>
### [UO.WaitTargetLast](EN-UO-Topic-targeting#uowaittargetlast)

[Targeting](EN-UO-Topic-targeting)

Prepares a response to the next server target via the alias lasttarget.


<a id="api-uo-waittargetobject"></a>
### [UO.WaitTargetObject](EN-UO-Topic-targeting#uowaittargetobject-1)

[Targeting](EN-UO-Topic-targeting)

Prepares one or two sequential serial responses to server sights.


<a id="api-uo-waittargetobjecttype"></a>
### [UO.WaitTargetObjectType](EN-UO-Topic-targeting#uowaittargetobjecttype)

[Targeting](EN-UO-Topic-targeting)

Prepares two sequential targets: a given object and a found object on the ground.


<a id="api-uo-waittargetself"></a>
### [UO.WaitTargetSelf](EN-UO-Topic-targeting#uowaittargetself)

[Targeting](EN-UO-Topic-targeting)

Prepares a response to the next server target via the alias self.


<a id="api-uo-waittargettile"></a>
### [UO.WaitTargetTile](EN-UO-Topic-targeting#uowaittargettile)

[Targeting](EN-UO-Topic-targeting)

Prepares a coordinate target with optional tile graphics.


<a id="api-uo-waittargettype"></a>
### [UO.WaitTargetType](EN-UO-Topic-targeting#uowaittargettype)

[Targeting](EN-UO-Topic-targeting)

Searches for an item by graphic/hue and puts it in the queue for the next target.
