[Українська](Runtime-API-04-Gumps-and-Menus) · [Русский](RU-Runtime-API-04-Gumps-and-Menus) · [English](EN-Runtime-API-04-Gumps-and-Menus) · [Deutsch](DE-Runtime-API-04-Gumps-and-Menus) · [Français](FR-Runtime-API-04-Gumps-and-Menus) · [Italiano](IT-Runtime-API-04-Gumps-and-Menus) · [Español](ES-Runtime-API-04-Gumps-and-Menus) · [繁體中文](ZH-TW-Runtime-API-04-Gumps-and-Menus) · [日本語](JA-Runtime-API-04-Gumps-and-Menus) · [한국어](KO-Runtime-API-04-Gumps-and-Menus)

# Tiempo de ejecución API - Gumps y menús

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-automenu"></a>
### [UO.AutoMenu](ES-API-UO-AutoMenu)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-cancelallmenuhooks"></a>
### [UO.CancelAllMenuHooks](ES-API-UO-CancelAllMenuHooks)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-cancelgump"></a>
### [UO.CancelGump](ES-API-UO-CancelGump)

[Ventanas Gump](ES-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-cancelmenu"></a>
### [UO.CancelMenu](ES-API-UO-CancelMenu)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-closeclientgump"></a>
### [UO.CloseClientGump](ES-API-UO-CloseClientGump)

[Ventanas Gump](ES-UO-Topic-gumps)

Cierra un gump con el ID especificado en el cliente conectado.

<a id="api-uo-closemenu"></a>
### [UO.CloseMenu](ES-API-UO-CloseMenu)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Cancela todos los MenuGump activos del cliente a través de CancelForYoko. Estos son los menús del servidor antiguo, no ventanas de interfaz.

<a id="api-uo-closesimplegump"></a>
### [UO.CloseSimpleGump](ES-API-UO-CloseSimpleGump)

[Client UI](ES-UO-Topic-client-ui)

Habilita el selector de ventana del servidor a través de ResolveGumpUnsafe y lo cierra localmente solo si el cierre con clic derecho está habilitado (CanCloseWithRightClick). No envía ButtonID arbitrario; para responder al botón del servidor use SendGumpSelect.

<a id="api-uo-getgump"></a>
### [UO.GetGump](ES-API-UO-GetGump)

[Ventanas Gump](ES-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpbuttonsdescription"></a>
### [UO.GetGumpButtonsDescription](ES-API-UO-GetGumpButtonsDescription)

[Ventanas Gump](ES-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpcount"></a>
### [UO.GetGumpCount](ES-API-UO-GetGumpCount)

[Ventanas Gump](ES-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpfulllines"></a>
### [UO.GetGumpFullLines](ES-API-UO-GetGumpFullLines)

[Ventanas Gump](ES-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpid"></a>
### [UO.GetGumpID](ES-API-UO-GetGumpID)

[Ventanas Gump](ES-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpinfo"></a>
### [UO.GetGumpInfo](ES-API-UO-GetGumpInfo)

[Ventanas Gump](ES-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpscount"></a>
### [UO.GetGumpsCount](ES-API-UO-GetGumpsCount)

[Ventanas Gump](ES-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpserial"></a>
### [UO.GetGumpSerial](ES-API-UO-GetGumpSerial)

[Ventanas Gump](ES-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpshortlines"></a>
### [UO.GetGumpShortLines](ES-API-UO-GetGumpShortLines)

[Ventanas Gump](ES-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getlastmenuitems"></a>
### [UO.GetLastMenuItems](ES-API-UO-GetLastMenuItems)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getmenuitems"></a>
### [UO.GetMenuItems](ES-API-UO-GetMenuItems)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getmenuitemsex"></a>
### [UO.GetMenuItemsEx](ES-API-UO-GetMenuItemsEx)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-gumpautocheckbox"></a>
### [UO.GumpAutoCheckBox](ES-API-UO-GumpAutoCheckBox)

[Ventanas Gump](ES-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-gumpautoradiobutton"></a>
### [UO.GumpAutoRadiobutton](ES-API-UO-GumpAutoRadiobutton)

[Ventanas Gump](ES-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-gumpexists"></a>
### [UO.GumpExists](ES-API-UO-GumpExists)

[Ventanas Gump](ES-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-gumpobject"></a>
### [UO.GumpObject](ES-API-UO-GumpObject)

[Ventanas Gump](ES-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-infogump"></a>
### [UO.InfoGump](ES-API-UO-InfoGump)

[Diagnóstico e introspección](ES-UO-Topic-diagnostics-introspection)

Abre un inspector detallado de la ventana del servidor: GumpID, Serial, posición, dimensiones, páginas, botones y ButtonID, texto, campos de entrada y botones de radio. Sin un argumento, se selecciona el servidor previamente seleccionado o el último servidor activo. El argumento se resuelve mediante GumpID/serial y luego mediante el índice de lista. Solo -1 significa ventana seleccionada/última; otros int negativos conservan el bit 32 ID, como 0x87654321. La ventana inspeccionada queda seleccionada para SendGumpSelect(buttonId). Si no hay una ventana adecuada, el cliente lo informa; el comando no devuelve nada.

<a id="api-uo-infogumps"></a>
### [UO.InfoGumps](ES-API-UO-InfoGumps)

[Diagnóstico e introspección](ES-UO-Topic-diagnostics-introspection)

Sin argumento, abre una lista de ventanas de servidor activas, sus índices, GumpID, serial y tamaños. Las ventanas interiores del cliente no están incluidas en esta lista. El formulario InfoGumps(gump) abre el inspector detallado de la ventana especificada, como InfoGump(gump). La lista refleja el estado en el momento de la apertura.

<a id="api-uo-isgump"></a>
### [UO.IsGump](ES-API-UO-IsGump)

[Ventanas Gump](ES-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-isgumpcanbeclosed"></a>
### [UO.IsGumpCanBeClosed](ES-API-UO-IsGumpCanBeClosed)

[Ventanas Gump](ES-UO-Topic-gumps)

Devuelve true si el usuario puede cerrar el gump en el índice especificado, false si está marcado como que no se puede cerrar.

<a id="api-uo-lastgump"></a>
### [UO.LastGump](ES-API-UO-LastGump)

[Ventanas Gump](ES-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-menuhookpresent"></a>
### [UO.MenuHookPresent](ES-API-UO-MenuHookPresent)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-menupresent"></a>
### [UO.MenuPresent](ES-API-UO-MenuPresent)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-numgumpbutton"></a>
### [UO.NumGumpButton](ES-API-UO-NumGumpButton)

[Ventanas Gump](ES-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-numgumpcheckbox"></a>
### [UO.NumGumpCheckBox](ES-API-UO-NumGumpCheckBox)

[Ventanas Gump](ES-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-numgumpradiobutton"></a>
### [UO.NumGumpRadiobutton](ES-API-UO-NumGumpRadiobutton)

[Ventanas Gump](ES-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-reqvirtuesgump"></a>
### [UO.ReqVirtuesGump](ES-API-UO-ReqVirtuesGump)

[Misiones y virtudes](ES-UO-Topic-quests-virtues)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-selectgump"></a>
### [UO.SelectGump](ES-API-UO-SelectGump)

[Ventanas Gump](ES-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-sendgumpselect"></a>
### [UO.SendGumpSelect](ES-API-UO-SendGumpSelect)

[Ventanas Gump](ES-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-setgump"></a>
### [UO.SetGump](ES-API-UO-SetGump)

[Ventanas Gump](ES-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-waitgump"></a>
### [UO.WaitGump](ES-API-UO-WaitGump)

[Ventanas Gump](ES-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-waitgumpcheck"></a>
### [UO.WaitGumpCheck](ES-API-UO-WaitGumpCheck)

[Ventanas Gump](ES-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-waitgumpentry"></a>
### [UO.WaitGumpEntry](ES-API-UO-WaitGumpEntry)

[Ventanas Gump](ES-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-waitingformenu"></a>
### [UO.WaitingForMenu](ES-API-UO-WaitingForMenu)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Waits for a server menu and returns 1 only when the requested occurrence/name is satisfied. menuCount selects the ordinal distinct menu appearance; menuName is matched case-sensitively. blockMenu=true sends the menu cancel/right-click response and closes the matched menu. skillOrSerial optionally uses a skill or object before the UO.Wait starts.

<a id="api-uo-waitingmenu"></a>
### [UO.WaitingMenu](ES-API-UO-WaitingMenu)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-waitmenu"></a>
### [UO.WaitMenu](ES-API-UO-WaitMenu)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.
