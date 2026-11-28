[Українська](Runtime-API-04-Gumps-and-Menus) · [Русский](RU-Runtime-API-04-Gumps-and-Menus) · [English](EN-Runtime-API-04-Gumps-and-Menus) · [Deutsch](DE-Runtime-API-04-Gumps-and-Menus) · [Français](FR-Runtime-API-04-Gumps-and-Menus) · [Italiano](IT-Runtime-API-04-Gumps-and-Menus) · [Español](ES-Runtime-API-04-Gumps-and-Menus) · [繁體中文](ZH-TW-Runtime-API-04-Gumps-and-Menus) · [日本語](JA-Runtime-API-04-Gumps-and-Menus) · [한국어](KO-Runtime-API-04-Gumps-and-Menus)

# Runtime API - Gumps and menus

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-automenu"></a>
### [UO.AutoMenu](EN-UO-Topic-menus-context-menus#uo-automenu)

[Menus & Context Menus](EN-UO-Topic-menus-context-menus)

Registers a persistent menu hook: when a server menu with a suitable caption appears, the client selects the appropriate item. The call does not open the menu and does not wait for it synchronously.


<a id="api-uo-cancelallmenuhooks"></a>
### [UO.CancelAllMenuHooks](EN-UO-Topic-menus-context-menus#uo-cancelallmenuhooks)

[Menus & Context Menus](EN-UO-Topic-menus-context-menus)

Removes all registered automatic hooks from old client server menus.


<a id="api-uo-cancelgump"></a>
### [UO.CancelGump](EN-UO-Topic-gumps#uo-cancelgump)

[Gump windows](EN-UO-Topic-gumps)

Closes the selected server gump via a compatible resolver CloseSimpleGump.


<a id="api-uo-cancelmenu"></a>
### [UO.CancelMenu](EN-UO-Topic-menus-context-menus#uo-cancelmenu)

[Menus & Context Menus](EN-UO-Topic-menus-context-menus)

Removes all registered automatic hooks from old client server menus.


<a id="api-uo-closeclientgump"></a>
### [UO.CloseClientGump](EN-UO-Topic-gumps#uo-closeclientgump)

[Gump windows](EN-UO-Topic-gumps)

Removes local server gumps whose ServerSerial matches the passed ID.


<a id="api-uo-closemenu"></a>
### [UO.CloseMenu](EN-UO-Topic-menus-context-menus#uo-closemenu)

[Menus & Context Menus](EN-UO-Topic-menus-context-menus)

Cancels all active old server menus via CancelForBadNewbie.


<a id="api-uo-closesimplegump"></a>
### [UO.CloseSimpleGump](EN-UO-Topic-client-ui#uo-closesimplegump)

[Client UI](EN-UO-Topic-client-ui)

Locally closes a server gump that is allowed to be closed by a strict index.


<a id="api-uo-getgump"></a>
### [UO.GetGump](EN-UO-Topic-gumps#uo-getgump)

[Gump windows](EN-UO-Topic-gumps)

Reads one field of the selected server gump. Allows you to explicitly set the window selector.


<a id="api-uo-getgumpbuttonsdescription"></a>
### [UO.GetGumpButtonsDescription](EN-UO-Topic-gumps#uo-getgumpbuttonsdescription)

[Gump windows](EN-UO-Topic-gumps)

Returns descriptions of regular server gump buttons.


<a id="api-uo-getgumpcount"></a>
### [UO.GetGumpCount](EN-UO-Topic-gumps#uo-getgumpcount)

[Gump windows](EN-UO-Topic-gumps)

Short version GetGumpsCount: number of active server gumps.


<a id="api-uo-getgumpfulllines"></a>
### [UO.GetGumpFullLines](EN-UO-Topic-gumps#uo-getgumpfulllines)

[Gump windows](EN-UO-Topic-gumps)

Returns descriptions of all living elements, including nested server gumps.


<a id="api-uo-getgumpid"></a>
### [UO.GetGumpID](EN-UO-Topic-gumps#uo-getgumpid)

[Gump windows](EN-UO-Topic-gumps)

Reads the GumpID window type ID from the server gump index.


<a id="api-uo-getgumpinfo"></a>
### [UO.GetGumpInfo](EN-UO-Topic-gumps#uo-getgumpinfo)

[Gump windows](EN-UO-Topic-gumps)

Returns a consistent snapshot of the identifiers and elements of a single server gump.


<a id="api-uo-getgumpscount"></a>
### [UO.GetGumpsCount](EN-UO-Topic-gumps#uo-getgumpscount)

[Gump windows](EN-UO-Topic-gumps)

Returns the number of active server gumps.


<a id="api-uo-getgumpserial"></a>
### [UO.GetGumpSerial](EN-UO-Topic-gumps#uo-getgumpserial)

[Gump windows](EN-UO-Topic-gumps)

Reads the serial of the window instance/owner by the server gump index.


<a id="api-uo-getgumpshortlines"></a>
### [UO.GetGumpShortLines](EN-UO-Topic-gumps#uo-getgumpshortlines)

[Gump windows](EN-UO-Topic-gumps)

Returns descriptions of text elements and buttons of the server gump.


<a id="api-uo-getlastmenuitems"></a>
### [UO.GetLastMenuItems](EN-UO-Topic-menus-context-menus#uo-getlastmenuitems)

[Menus & Context Menus](EN-UO-Topic-menus-context-menus)

Reads the items of the already open old server menu.


<a id="api-uo-getmenuitems"></a>
### [UO.GetMenuItems](EN-UO-Topic-menus-context-menus#uo-getmenuitems)

[Menus & Context Menus](EN-UO-Topic-menus-context-menus)

Reads the items of the already open old server menu.


<a id="api-uo-getmenuitemsex"></a>
### [UO.GetMenuItemsEx](EN-UO-Topic-menus-context-menus#uo-getmenuitemsex)

[Menus & Context Menus](EN-UO-Topic-menus-context-menus)

Reads the items of the already open old server menu.


<a id="api-uo-gumpautocheckbox"></a>
### [UO.GumpAutoCheckBox](EN-UO-Topic-gumps#uo-gumpautocheckbox)

[Gump windows](EN-UO-Topic-gumps)

Sets the value of the element once in the first suitable server gump; if the element does not exist yet, saves the wait.


<a id="api-uo-gumpautoradiobutton"></a>
### [UO.GumpAutoRadiobutton](EN-UO-Topic-gumps#uo-gumpautoradiobutton)

[Gump windows](EN-UO-Topic-gumps)

Sets the value of the element once in the first suitable server gump; if the element does not exist yet, saves the wait.


<a id="api-uo-gumpexists"></a>
### [UO.GumpExists](EN-UO-Topic-gumps#uo-gumpexists)

[Gump windows](EN-UO-Topic-gumps)

Checks for the presence of a server gump using one selector or an exact serial/GumpID pair.


<a id="api-uo-gumpobject"></a>
### [UO.GumpObject](EN-UO-Topic-gumps#uo-gumpobject)

[Gump windows](EN-UO-Topic-gumps)

Selects an existing server gump for subsequent calls.


<a id="api-uo-infogump"></a>
### [UO.InfoGump](EN-UO-Topic-diagnostics-introspection#uo-infogump)

[Diagnostics & Introspection](EN-UO-Topic-diagnostics-introspection)

Opens a detailed inspector of the server window: GumpID, Serial, position, dimensions, pages, buttons and ButtonID, text, input fields and radio buttons. Without an argument, the previously selected or last active server gump is selected. The argument is resolved by GumpID/serial, then by list index. Only -1 means selected/last window; other negative int retain the 32-bit ID, such as 0x87654321. The inspected window becomes selected for SendGumpSelect(buttonId). If there is no suitable window, the client reports this; the command does not return anything.

<a id="api-uo-infogumps"></a>
### [UO.InfoGumps](EN-UO-Topic-diagnostics-introspection#uo-infogumps)

[Diagnostics & Introspection](EN-UO-Topic-diagnostics-introspection)

Without an argument, opens a list of active server windows, their indexes, GumpID, serial and sizes. Client interior windows are not included in this list. The form InfoGumps(gump) opens the detailed inspector of the specified window, like InfoGump(gump). The list reflects the status at the time of opening.

<a id="api-uo-isgump"></a>
### [UO.IsGump](EN-UO-Topic-gumps#uo-isgump)

[Gump windows](EN-UO-Topic-gumps)

Checks if there is at least one active server gump.


<a id="api-uo-isgumpcanbeclosed"></a>
### [UO.IsGumpCanBeClosed](EN-UO-Topic-gumps#uo-isgumpcanbeclosed)

[Gump windows](EN-UO-Topic-gumps)

Checks whether local right-click closing of server gump is allowed.


<a id="api-uo-lastgump"></a>
### [UO.LastGump](EN-UO-Topic-gumps#uo-lastgump)

[Gump windows](EN-UO-Topic-gumps)

Reads one field of the selected server gump. Uses the window selected by this script or the last element of the current list.


<a id="api-uo-menuhookpresent"></a>
### [UO.MenuHookPresent](EN-UO-Topic-menus-context-menus#uo-menuhookpresent)

[Menus & Context Menus](EN-UO-Topic-menus-context-menus)

Reads the presence of registered menu hooks.


<a id="api-uo-menupresent"></a>
### [UO.MenuPresent](EN-UO-Topic-menus-context-menus#uo-menupresent)

[Menus & Context Menus](EN-UO-Topic-menus-context-menus)

MenuPresent directly calls WaitingMenu.


<a id="api-uo-numgumpbutton"></a>
### [UO.NumGumpButton](EN-UO-Topic-gumps#uo-numgumpbutton)

[Gump windows](EN-UO-Topic-gumps)

Activates an existing server gump button based on the strict window index and exact ButtonID.


<a id="api-uo-numgumpcheckbox"></a>
### [UO.NumGumpCheckBox](EN-UO-Topic-gumps#uo-numgumpcheckbox)

[Gump windows](EN-UO-Topic-gumps)

Sets the state of the flag in the server gump by index.


<a id="api-uo-numgumpradiobutton"></a>
### [UO.NumGumpRadiobutton](EN-UO-Topic-gumps#uo-numgumpradiobutton)

[Gump windows](EN-UO-Topic-gumps)

Sets the state of a radio button in a server gump by index.


<a id="api-uo-reqvirtuesgump"></a>
### [UO.ReqVirtuesGump](EN-UO-Topic-quests-virtues#uo-reqvirtuesgump)

[Quests & Virtues](EN-UO-Topic-quests-virtues)

Requests a character's virtues window.


<a id="api-uo-selectgump"></a>
### [UO.SelectGump](EN-UO-Topic-gumps#uo-selectgump)

[Gump windows](EN-UO-Topic-gumps)

Selects an existing server gump for subsequent calls.


<a id="api-uo-sendgumpselect"></a>
### [UO.SendGumpSelect](EN-UO-Topic-gumps#uo-sendgumpselect)

[Gump windows](EN-UO-Topic-gumps)

Sends the ButtonID for the selected server gump.


<a id="api-uo-setgump"></a>
### [UO.SetGump](EN-UO-Topic-gumps#uo-setgump)

[Gump windows](EN-UO-Topic-gumps)

Changes the field of an existing server gump.


<a id="api-uo-waitgump"></a>
### [UO.WaitGump](EN-UO-Topic-gumps#uo-waitgump)

[Gump windows](EN-UO-Topic-gumps)

Registers a sequence of one-time responses to buttons. The script continues running immediately; the absence of a window does not cause a 30-second delay.


<a id="api-uo-waitgumpcheck"></a>
### [UO.WaitGumpCheck](EN-UO-Topic-gumps#uo-waitgumpcheck)

[Gump windows](EN-UO-Topic-gumps)

Changes up to three checkbox fields of the current gump.


<a id="api-uo-waitgumpentry"></a>
### [UO.WaitGumpEntry](EN-UO-Topic-gumps#uo-waitgumpentry)

[Gump windows](EN-UO-Topic-gumps)

Changes up to three textentry fields of the current gump.


<a id="api-uo-waitingformenu"></a>
### [UO.WaitingForMenu](EN-UO-Topic-menus-context-menus#uo-waitingformenu)

[Menus & Context Menus](EN-UO-Topic-menus-context-menus)

The required number of server menu appearances is limited.


<a id="api-uo-waitingmenu"></a>
### [UO.WaitingMenu](EN-UO-Topic-menus-context-menus#uo-waitingmenu)

[Menus & Context Menus](EN-UO-Topic-menus-context-menus)

Reads _world.ServerMenus.Snapshot().Length != 0.


<a id="api-uo-waitmenu"></a>
### [UO.WaitMenu](EN-UO-Topic-menus-context-menus#uo-waitmenu)

[Menus & Context Menus](EN-UO-Topic-menus-context-menus)

Registers up to three one-time menu hooks.
