[Українська](Runtime-API-04-Gumps-and-Menus) · [Русский](RU-Runtime-API-04-Gumps-and-Menus) · [English](EN-Runtime-API-04-Gumps-and-Menus) · [Deutsch](DE-Runtime-API-04-Gumps-and-Menus) · [Français](FR-Runtime-API-04-Gumps-and-Menus) · [Italiano](IT-Runtime-API-04-Gumps-and-Menus) · [Español](ES-Runtime-API-04-Gumps-and-Menus) · [繁體中文](ZH-TW-Runtime-API-04-Gumps-and-Menus) · [日本語](JA-Runtime-API-04-Gumps-and-Menus) · [한국어](KO-Runtime-API-04-Gumps-and-Menus)

# Runtime API — Гампи та меню

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-automenu"></a>
### [UO.AutoMenu](UO-Topic-menus-context-menus#uo-automenu)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-cancelallmenuhooks"></a>
### [UO.CancelAllMenuHooks](UO-Topic-menus-context-menus#uo-cancelallmenuhooks)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-cancelgump"></a>
### [UO.CancelGump](UO-Topic-gumps#uo-cancelgump)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-cancelmenu"></a>
### [UO.CancelMenu](UO-Topic-menus-context-menus#uo-cancelmenu)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-closeclientgump"></a>
### [UO.CloseClientGump](UO-Topic-gumps#uo-closeclientgump)

[Вікна Gump](UO-Topic-gumps)

Закриває гамп із зазначеним ID на підключеному клієнті.

<a id="api-uo-closemenu"></a>
### [UO.CloseMenu](UO-Topic-menus-context-menus#uo-closemenu)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Скасує всі активні MenuGump клієнта через CancelForYoko. Це старе серверне меню, а не будь-які вікна інтерфейсу.

<a id="api-uo-closesimplegump"></a>
### [UO.CloseSimpleGump](UO-Topic-client-ui#uo-closesimplegump)

[Client UI](UO-Topic-client-ui)

Дозволяє селектор серверного вікна через ResolveGumpUnsafe та закриває його локально, лише якщо дозволено закриття правою кнопкою (CanCloseWithRightClick). Не надсилає довільний ButtonID; для відповіді на серверну кнопку використовуйте SendGumpSelect.

<a id="api-uo-getgump"></a>
### [UO.GetGump](UO-Topic-gumps#uo-getgump)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpbuttonsdescription"></a>
### [UO.GetGumpButtonsDescription](UO-Topic-gumps#uo-getgumpbuttonsdescription)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpcount"></a>
### [UO.GetGumpCount](UO-Topic-gumps#uo-getgumpcount)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpfulllines"></a>
### [UO.GetGumpFullLines](UO-Topic-gumps#uo-getgumpfulllines)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpid"></a>
### [UO.GetGumpID](UO-Topic-gumps#uo-getgumpid)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpinfo"></a>
### [UO.GetGumpInfo](UO-Topic-gumps#uo-getgumpinfo)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpscount"></a>
### [UO.GetGumpsCount](UO-Topic-gumps#uo-getgumpscount)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpserial"></a>
### [UO.GetGumpSerial](UO-Topic-gumps#uo-getgumpserial)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpshortlines"></a>
### [UO.GetGumpShortLines](UO-Topic-gumps#uo-getgumpshortlines)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getlastmenuitems"></a>
### [UO.GetLastMenuItems](UO-Topic-menus-context-menus#uo-getlastmenuitems)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getmenuitems"></a>
### [UO.GetMenuItems](UO-Topic-menus-context-menus#uo-getmenuitems)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getmenuitemsex"></a>
### [UO.GetMenuItemsEx](UO-Topic-menus-context-menus#uo-getmenuitemsex)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-gumpautocheckbox"></a>
### [UO.GumpAutoCheckBox](UO-Topic-gumps#uo-gumpautocheckbox)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-gumpautoradiobutton"></a>
### [UO.GumpAutoRadiobutton](UO-Topic-gumps#uo-gumpautoradiobutton)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-gumpexists"></a>
### [UO.GumpExists](UO-Topic-gumps#uo-gumpexists)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-gumpobject"></a>
### [UO.GumpObject](UO-Topic-gumps#uo-gumpobject)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-infogump"></a>
### [UO.InfoGump](UO-Topic-diagnostics-introspection#uo-infogump)

[Діагностика та самоаналіз](UO-Topic-diagnostics-introspection)

Відкриває докладний інспектор серверного вікна: GumpID, Serial, положення, розміри, сторінки, кнопки та ButtonID, текст, поля введення та перемикачі. Без аргументу вибирається раніше обраний чи останній активний серверний gump. Аргумент дозволяється GumpID/serial, потім за індексом списку. Тільки -1 означає вибране/останнє вікно; інші негативні int зберігають 32-бітний ID, наприклад 0x87654321. Вікно, що інспектується, стає обраним для SendGumpSelect(buttonId). За відсутності відповідного вікна клієнт повідомляє про це; команда нічого не повертає.

<a id="api-uo-infogumps"></a>
### [UO.InfoGumps](UO-Topic-diagnostics-introspection#uo-infogumps)

[Діагностика та самоаналіз](UO-Topic-diagnostics-introspection)

Без аргументу відкриває список активних серверних вікон, їх індексів, GumpID, serial та розмірів. Внутрішні вікна клієнта цього списку не входять. Форма InfoGumps(gump) відкриває докладний інспектор зазначеного вікна, як InfoGump(gump). Список відображає стан на момент відкриття.

<a id="api-uo-isgump"></a>
### [UO.IsGump](UO-Topic-gumps#uo-isgump)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-isgumpcanbeclosed"></a>
### [UO.IsGumpCanBeClosed](UO-Topic-gumps#uo-isgumpcanbeclosed)

[Вікна Gump](UO-Topic-gumps)

Повертає true , якщо гамп із зазначеним індексом може бути закритий користувачем, false — якщо він позначений як незакривається.

<a id="api-uo-lastgump"></a>
### [UO.LastGump](UO-Topic-gumps#uo-lastgump)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-menuhookpresent"></a>
### [UO.MenuHookPresent](UO-Topic-menus-context-menus#uo-menuhookpresent)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-menupresent"></a>
### [UO.MenuPresent](UO-Topic-menus-context-menus#uo-menupresent)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-numgumpbutton"></a>
### [UO.NumGumpButton](UO-Topic-gumps#uo-numgumpbutton)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-numgumpcheckbox"></a>
### [UO.NumGumpCheckBox](UO-Topic-gumps#uo-numgumpcheckbox)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-numgumpradiobutton"></a>
### [UO.NumGumpRadiobutton](UO-Topic-gumps#uo-numgumpradiobutton)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-reqvirtuesgump"></a>
### [UO.ReqVirtuesGump](UO-Topic-quests-virtues#uo-reqvirtuesgump)

[Завдання та чесноти](UO-Topic-quests-virtues)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-selectgump"></a>
### [UO.SelectGump](UO-Topic-gumps#uo-selectgump)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-sendgumpselect"></a>
### [UO.SendGumpSelect](UO-Topic-gumps#uo-sendgumpselect)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-setgump"></a>
### [UO.SetGump](UO-Topic-gumps#uo-setgump)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-waitgump"></a>
### [UO.WaitGump](UO-Topic-gumps#uo-waitgump)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-waitgumpcheck"></a>
### [UO.WaitGumpCheck](UO-Topic-gumps#uo-waitgumpcheck)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-waitgumpentry"></a>
### [UO.WaitGumpEntry](UO-Topic-gumps#uo-waitgumpentry)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-waitingformenu"></a>
### [UO.WaitingForMenu](UO-Topic-menus-context-menus#uo-waitingformenu)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Waits for a server menu and returns 1 only when the requested occurrence/name is satisfied. menuCount selects the ordinal distinct menu appearance; menuName is matched case-sensitively. blockMenu=true sends the menu cancel/right-click response and closes the matched menu. skillOrSerial optionally uses a skill or object before the UO.Wait starts.

<a id="api-uo-waitingmenu"></a>
### [UO.WaitingMenu](UO-Topic-menus-context-menus#uo-waitingmenu)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-waitmenu"></a>
### [UO.WaitMenu](UO-Topic-menus-context-menus#uo-waitmenu)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.
