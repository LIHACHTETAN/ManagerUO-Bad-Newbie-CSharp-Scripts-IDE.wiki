[Українська](Runtime-API-04-Gumps-and-Menus) · [Русский](RU-Runtime-API-04-Gumps-and-Menus) · [English](EN-Runtime-API-04-Gumps-and-Menus) · [Deutsch](DE-Runtime-API-04-Gumps-and-Menus) · [Français](FR-Runtime-API-04-Gumps-and-Menus) · [Italiano](IT-Runtime-API-04-Gumps-and-Menus) · [Español](ES-Runtime-API-04-Gumps-and-Menus) · [繁體中文](ZH-TW-Runtime-API-04-Gumps-and-Menus) · [日本語](JA-Runtime-API-04-Gumps-and-Menus) · [한국어](KO-Runtime-API-04-Gumps-and-Menus)

# Tiempo de ejecución API - Gumps y menús

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-automenu"></a>
### [UO.AutoMenu](ES-UO-Topic-menus-context-menus#uoautomenu)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Registra un enlace de menú persistente: cuando aparece un menú de servidor con un título adecuado, el cliente selecciona el elemento apropiado. La llamada no abre el menú y no lo espera de forma síncrona.


<a id="api-uo-cancelallmenuhooks"></a>
### [UO.CancelAllMenuHooks](ES-UO-Topic-menus-context-menus#uocancelallmenuhooks)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Elimina todos los enlaces automáticos registrados de los menús antiguos del servidor cliente.


<a id="api-uo-cancelgump"></a>
### [UO.CancelGump](ES-UO-Topic-gumps#uocancelgump)

[Ventanas Gump](ES-UO-Topic-gumps)

Cierra el servidor seleccionado mediante un solucionador compatible CloseSimpleGump.


<a id="api-uo-cancelmenu"></a>
### [UO.CancelMenu](ES-UO-Topic-menus-context-menus#uocancelmenu)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Elimina todos los enlaces automáticos registrados de los menús antiguos del servidor cliente.


<a id="api-uo-closeclientgump"></a>
### [UO.CloseClientGump](ES-UO-Topic-gumps#uocloseclientgump)

[Ventanas Gump](ES-UO-Topic-gumps)

Elimina los gumps del servidor local cuyo ServerSerial coincide con el ID pasado.


<a id="api-uo-closemenu"></a>
### [UO.CloseMenu](ES-UO-Topic-menus-context-menus#uoclosemenu)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Cancela todos los menús del servidor antiguo activo mediante CancelForYoko.


<a id="api-uo-closesimplegump"></a>
### [UO.CloseSimpleGump](ES-UO-Topic-client-ui#uoclosesimplegump)

[Client UI](ES-UO-Topic-client-ui)

Cierra localmente un servidor gump que puede cerrarse mediante un índice estricto.


<a id="api-uo-getgump"></a>
### [UO.GetGump](ES-UO-Topic-gumps#uogetgump)

[Ventanas Gump](ES-UO-Topic-gumps)

Lee un campo del servidor seleccionado. Le permite configurar explícitamente el selector de ventana.


<a id="api-uo-getgumpbuttonsdescription"></a>
### [UO.GetGumpButtonsDescription](ES-UO-Topic-gumps#uogetgumpbuttonsdescription)

[Ventanas Gump](ES-UO-Topic-gumps)

Devuelve descripciones de los botones regulares de gump del servidor.


<a id="api-uo-getgumpcount"></a>
### [UO.GetGumpCount](ES-UO-Topic-gumps#uogetgumpcount)

[Ventanas Gump](ES-UO-Topic-gumps)

Versión corta GetGumpsCount: número de servidores activos.


<a id="api-uo-getgumpfulllines"></a>
### [UO.GetGumpFullLines](ES-UO-Topic-gumps#uogetgumpfulllines)

[Ventanas Gump](ES-UO-Topic-gumps)

Devuelve descripciones de todos los elementos vivos, incluidos los gumps de servidor anidados.


<a id="api-uo-getgumpid"></a>
### [UO.GetGumpID](ES-UO-Topic-gumps#uogetgumpid)

[Ventanas Gump](ES-UO-Topic-gumps)

Lee el ID del tipo de ventana GumpID del índice gump del servidor.


<a id="api-uo-getgumpinfo"></a>
### [UO.GetGumpInfo](ES-UO-Topic-gumps#uogetgumpinfo-1)

[Ventanas Gump](ES-UO-Topic-gumps)

Devuelve una instantánea coherente de los identificadores y elementos de un único servidor gump.


<a id="api-uo-getgumpscount"></a>
### [UO.GetGumpsCount](ES-UO-Topic-gumps#uogetgumpscount)

[Ventanas Gump](ES-UO-Topic-gumps)

Devuelve el número de gumps activos del servidor.


<a id="api-uo-getgumpserial"></a>
### [UO.GetGumpSerial](ES-UO-Topic-gumps#uogetgumpserial)

[Ventanas Gump](ES-UO-Topic-gumps)

Lee serial propietario de instancia/ventana por índice de gump del servidor.


<a id="api-uo-getgumpshortlines"></a>
### [UO.GetGumpShortLines](ES-UO-Topic-gumps#uogetgumpshortlines)

[Ventanas Gump](ES-UO-Topic-gumps)

Devuelve descripciones de elementos de texto y botones del servidor gump.


<a id="api-uo-getlastmenuitems"></a>
### [UO.GetLastMenuItems](ES-UO-Topic-menus-context-menus#uogetlastmenuitems)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Lee los elementos del menú del servidor antiguo ya abierto.


<a id="api-uo-getmenuitems"></a>
### [UO.GetMenuItems](ES-UO-Topic-menus-context-menus#uogetmenuitems)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Lee los elementos del menú del servidor antiguo ya abierto.


<a id="api-uo-getmenuitemsex"></a>
### [UO.GetMenuItemsEx](ES-UO-Topic-menus-context-menus#uogetmenuitemsex)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Lee los elementos del menú del servidor antiguo ya abierto.


<a id="api-uo-gumpautocheckbox"></a>
### [UO.GumpAutoCheckBox](ES-UO-Topic-gumps#uogumpautocheckbox)

[Ventanas Gump](ES-UO-Topic-gumps)

Establece el valor del elemento una vez en el primer servidor adecuado; si el elemento aún no existe, guarda la espera.


<a id="api-uo-gumpautoradiobutton"></a>
### [UO.GumpAutoRadiobutton](ES-UO-Topic-gumps#uogumpautoradiobutton)

[Ventanas Gump](ES-UO-Topic-gumps)

Establece el valor del elemento una vez en el primer servidor adecuado; si el elemento aún no existe, guarda la espera.


<a id="api-uo-gumpexists"></a>
### [UO.GumpExists](ES-UO-Topic-gumps#uogumpexists)

[Ventanas Gump](ES-UO-Topic-gumps)

Comprueba la presencia de un servidor gump utilizando un selector o el par exacto serial/GumpID.


<a id="api-uo-gumpobject"></a>
### [UO.GumpObject](ES-UO-Topic-gumps#uogumpobject)

[Ventanas Gump](ES-UO-Topic-gumps)

Selecciona un servidor existente para llamadas posteriores.


<a id="api-uo-infogump"></a>
### [UO.InfoGump](ES-UO-Topic-diagnostics-introspection#uoinfogump-1)

[Diagnóstico e introspección](ES-UO-Topic-diagnostics-introspection)

Abre un inspector detallado de la ventana del servidor: GumpID, Serial, posición, dimensiones, páginas, botones y ButtonID, texto, campos de entrada y botones de radio. Sin un argumento, se selecciona el servidor previamente seleccionado o el último servidor activo. El argumento se resuelve mediante GumpID/serial y luego mediante el índice de lista. Solo -1 significa ventana seleccionada/última; otros int negativos conservan el bit 32 ID, como 0x87654321. La ventana inspeccionada queda seleccionada para SendGumpSelect(buttonId). Si no hay una ventana adecuada, el cliente lo informa; el comando no devuelve nada.

<a id="api-uo-infogumps"></a>
### [UO.InfoGumps](ES-UO-Topic-diagnostics-introspection#uoinfogumps)

[Diagnóstico e introspección](ES-UO-Topic-diagnostics-introspection)

Sin argumento, abre una lista de ventanas de servidor activas, sus índices, GumpID, serial y tamaños. Las ventanas interiores del cliente no están incluidas en esta lista. El formulario InfoGumps(gump) abre el inspector detallado de la ventana especificada, como InfoGump(gump). La lista refleja el estado en el momento de la apertura.

<a id="api-uo-isgump"></a>
### [UO.IsGump](ES-UO-Topic-gumps#uoisgump)

[Ventanas Gump](ES-UO-Topic-gumps)

Comprueba si hay al menos un servidor activo.


<a id="api-uo-isgumpcanbeclosed"></a>
### [UO.IsGumpCanBeClosed](ES-UO-Topic-gumps#uoisgumpcanbeclosed)

[Ventanas Gump](ES-UO-Topic-gumps)

Comprueba si se permite el cierre local del servidor gump con el botón derecho del ratón.


<a id="api-uo-lastgump"></a>
### [UO.LastGump](ES-UO-Topic-gumps#uolastgump)

[Ventanas Gump](ES-UO-Topic-gumps)

Lee un campo del servidor seleccionado. Utiliza la ventana seleccionada por este script o el último elemento de la lista actual.


<a id="api-uo-menuhookpresent"></a>
### [UO.MenuHookPresent](ES-UO-Topic-menus-context-menus#uomenuhookpresent)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Lee la presencia de ganchos de menú registrados.


<a id="api-uo-menupresent"></a>
### [UO.MenuPresent](ES-UO-Topic-menus-context-menus#uomenupresent)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

MenuPresent llama directamente a WaitingMenu.


<a id="api-uo-numgumpbutton"></a>
### [UO.NumGumpButton](ES-UO-Topic-gumps#uonumgumpbutton)

[Ventanas Gump](ES-UO-Topic-gumps)

Activa un botón de gump del servidor existente según el índice estricto de la ventana y el ID del botón exacto.


<a id="api-uo-numgumpcheckbox"></a>
### [UO.NumGumpCheckBox](ES-UO-Topic-gumps#uonumgumpcheckbox)

[Ventanas Gump](ES-UO-Topic-gumps)

Establece el estado de la bandera en el servidor por índice.


<a id="api-uo-numgumpradiobutton"></a>
### [UO.NumGumpRadiobutton](ES-UO-Topic-gumps#uonumgumpradiobutton)

[Ventanas Gump](ES-UO-Topic-gumps)

Establece el estado de un botón de opción en un servidor agrupado por índice.


<a id="api-uo-reqvirtuesgump"></a>
### [UO.ReqVirtuesGump](ES-UO-Topic-quests-virtues#uoreqvirtuesgump)

[Misiones y virtudes](ES-UO-Topic-quests-virtues)

Solicita la ventana de virtudes de un personaje.


<a id="api-uo-selectgump"></a>
### [UO.SelectGump](ES-UO-Topic-gumps#uoselectgump)

[Ventanas Gump](ES-UO-Topic-gumps)

Selecciona un servidor existente para llamadas posteriores.


<a id="api-uo-sendgumpselect"></a>
### [UO.SendGumpSelect](ES-UO-Topic-gumps#uosendgumpselect)

[Ventanas Gump](ES-UO-Topic-gumps)

Envía el ID del botón para el servidor seleccionado.


<a id="api-uo-setgump"></a>
### [UO.SetGump](ES-UO-Topic-gumps#uosetgump)

[Ventanas Gump](ES-UO-Topic-gumps)

Cambia el campo de un servidor existente.


<a id="api-uo-waitgump"></a>
### [UO.WaitGump](ES-UO-Topic-gumps#uowaitgump-1)

[Ventanas Gump](ES-UO-Topic-gumps)

Registra una secuencia de respuestas únicas a los botones. El script continúa ejecutándose inmediatamente; la ausencia de una ventana no provoca un retraso de 30 segundos.


<a id="api-uo-waitgumpcheck"></a>
### [UO.WaitGumpCheck](ES-UO-Topic-gumps#uowaitgumpcheck)

[Ventanas Gump](ES-UO-Topic-gumps)

Cambia hasta tres campos de casilla de verificación del gump actual.


<a id="api-uo-waitgumpentry"></a>
### [UO.WaitGumpEntry](ES-UO-Topic-gumps#uowaitgumpentry)

[Ventanas Gump](ES-UO-Topic-gumps)

Cambia hasta tres campos de entrada de texto del gump actual.


<a id="api-uo-waitingformenu"></a>
### [UO.WaitingForMenu](ES-UO-Topic-menus-context-menus#uowaitingformenu)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

El número requerido de apariciones del menú del servidor es limitado.


<a id="api-uo-waitingmenu"></a>
### [UO.WaitingMenu](ES-UO-Topic-menus-context-menus#uowaitingmenu)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Lee _world.ServerMenus.Snapshot().Length != 0.


<a id="api-uo-waitmenu"></a>
### [UO.WaitMenu](ES-UO-Topic-menus-context-menus#uowaitmenu-1)

[Menús y menús contextuales](ES-UO-Topic-menus-context-menus)

Registra hasta tres ganchos de menú de un solo uso.
