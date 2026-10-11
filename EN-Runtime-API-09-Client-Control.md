[Українська](Runtime-API-09-Client-Control) · [Русский](RU-Runtime-API-09-Client-Control) · [English](EN-Runtime-API-09-Client-Control) · [Deutsch](DE-Runtime-API-09-Client-Control) · [Français](FR-Runtime-API-09-Client-Control) · [Italiano](IT-Runtime-API-09-Client-Control) · [Español](ES-Runtime-API-09-Client-Control) · [繁體中文](ZH-TW-Runtime-API-09-Client-Control) · [日本語](JA-Runtime-API-09-Client-Control) · [한국어](KO-Runtime-API-09-Client-Control)

# Runtime API - Client Management

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-click"></a>
### [UO.Click](EN-UO-Topic-mouse-keyboard#uo-click)

[Mouse & Keyboard](EN-UO-Topic-mouse-keyboard)

Makes a single click (not to be confused with using a crosshair) on an object, which usually brings up the object's name.

<a id="api-uo-clickonobject"></a>
### [UO.ClickOnObject](EN-UO-Topic-items#uo-clickonobject)

[Items](EN-UO-Topic-items)

Sends a single click on an object with the specified ObjID.

<a id="api-uo-clienthide"></a>
### [UO.ClientHide](EN-UO-Topic-client-ui#uo-clienthide)

[Client UI](EN-UO-Topic-client-ui)

Causes the specified serial to be hidden locally via the client bridge. Returns 1 when called, so this result does not prove that the object existed or was hidden. For interactive selection, use Hide().

<a id="api-uo-hide"></a>
### [UO.Hide](EN-UO-Topic-client-ui#uo-hide)

[Client UI](EN-UO-Topic-client-ui)

Without an argument, enables a crosshair to locally hide an item or character. Hide(serial) hides the specified loaded object on the client side. You can't hide yourself. The server object is not deleted, the Hiding skill is not applied; server updates may make the object visible again.

<a id="api-uo-lclick"></a>
### [UO.LClick](EN-UO-Topic-mouse-keyboard#uo-lclick)

[Mouse & Keyboard](EN-UO-Topic-mouse-keyboard)

Moves the pointer to x,y and emulates a left/right single/double click according to the command name. The coordinates refer to the client window, not the cells of the game world.

<a id="api-uo-ldblclick"></a>
### [UO.LDblClick](EN-UO-Topic-mouse-keyboard#uo-ldblclick)

[Mouse & Keyboard](EN-UO-Topic-mouse-keyboard)

Moves the pointer to x,y and emulates a left/right single/double click according to the command name. The coordinates refer to the client window, not the cells of the game world.

<a id="api-uo-rclick"></a>
### [UO.RClick](EN-UO-Topic-mouse-keyboard#uo-rclick)

[Mouse & Keyboard](EN-UO-Topic-mouse-keyboard)

Moves the pointer to x,y and emulates a left/right single/double click according to the command name. The coordinates refer to the client window, not the cells of the game world.

<a id="api-uo-rdblclick"></a>
### [UO.RDblClick](EN-UO-Topic-mouse-keyboard#uo-rdblclick)

[Mouse & Keyboard](EN-UO-Topic-mouse-keyboard)

Moves the pointer to x,y and emulates a left/right single/double click according to the command name. The coordinates refer to the client window, not the cells of the game world.
