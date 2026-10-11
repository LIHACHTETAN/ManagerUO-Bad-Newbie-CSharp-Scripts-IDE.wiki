[Українська](Runtime-API-04-Gumps-and-Menus) · [Русский](RU-Runtime-API-04-Gumps-and-Menus) · [English](EN-Runtime-API-04-Gumps-and-Menus) · [Deutsch](DE-Runtime-API-04-Gumps-and-Menus) · [Français](FR-Runtime-API-04-Gumps-and-Menus) · [Italiano](IT-Runtime-API-04-Gumps-and-Menus) · [Español](ES-Runtime-API-04-Gumps-and-Menus) · [繁體中文](ZH-TW-Runtime-API-04-Gumps-and-Menus) · [日本語](JA-Runtime-API-04-Gumps-and-Menus) · [한국어](KO-Runtime-API-04-Gumps-and-Menus)

# Runtime API — Гампи та меню

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-automenu"></a>
### [UO.AutoMenu](API-UO-AutoMenu)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-cancelallmenuhooks"></a>
### [UO.CancelAllMenuHooks](API-UO-CancelAllMenuHooks)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-cancelgump"></a>
### [UO.CancelGump](API-UO-CancelGump)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-cancelmenu"></a>
### [UO.CancelMenu](API-UO-CancelMenu)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-closeclientgump"></a>
### [UO.CloseClientGump](API-UO-CloseClientGump)

[Вікна Gump](UO-Topic-gumps)

Закриває гамп із зазначеним ID на підключеному клієнті.

<a id="api-uo-closemenu"></a>
### [UO.CloseMenu](API-UO-CloseMenu)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Скасує всі активні MenuGump клієнта через CancelForYoko. Це старе серверне меню, а не будь-які вікна інтерфейсу.

<a id="api-uo-closesimplegump"></a>
### [UO.CloseSimpleGump](API-UO-CloseSimpleGump)

[Client UI](UO-Topic-client-ui)

Дозволяє селектор серверного вікна через ResolveGumpUnsafe та закриває його локально, лише якщо дозволено закриття правою кнопкою (CanCloseWithRightClick). Не надсилає довільний ButtonID; для відповіді на серверну кнопку використовуйте SendGumpSelect.

<a id="api-uo-getgump"></a>
### [UO.GetGump](API-UO-GetGump)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpbuttonsdescription"></a>
### [UO.GetGumpButtonsDescription](API-UO-GetGumpButtonsDescription)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpcount"></a>
### [UO.GetGumpCount](API-UO-GetGumpCount)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpfulllines"></a>
### [UO.GetGumpFullLines](API-UO-GetGumpFullLines)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpid"></a>
### [UO.GetGumpID](API-UO-GetGumpID)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpinfo"></a>
### [UO.GetGumpInfo](API-UO-GetGumpInfo)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpscount"></a>
### [UO.GetGumpsCount](API-UO-GetGumpsCount)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpserial"></a>
### [UO.GetGumpSerial](API-UO-GetGumpSerial)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpshortlines"></a>
### [UO.GetGumpShortLines](API-UO-GetGumpShortLines)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getlastmenuitems"></a>
### [UO.GetLastMenuItems](API-UO-GetLastMenuItems)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getmenuitems"></a>
### [UO.GetMenuItems](API-UO-GetMenuItems)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getmenuitemsex"></a>
### [UO.GetMenuItemsEx](API-UO-GetMenuItemsEx)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-gumpautocheckbox"></a>
### [UO.GumpAutoCheckBox](API-UO-GumpAutoCheckBox)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-gumpautoradiobutton"></a>
### [UO.GumpAutoRadiobutton](API-UO-GumpAutoRadiobutton)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-gumpexists"></a>
### [UO.GumpExists](API-UO-GumpExists)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-gumpobject"></a>
### [UO.GumpObject](API-UO-GumpObject)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-infogump"></a>
### [UO.InfoGump](API-UO-InfoGump)

[Діагностика та самоаналіз](UO-Topic-diagnostics-introspection)

Відкриває докладний інспектор серверного вікна: GumpID, Serial, положення, розміри, сторінки, кнопки та ButtonID, текст, поля введення та перемикачі. Без аргументу вибирається раніше обраний чи останній активний серверний gump. Аргумент дозволяється GumpID/serial, потім за індексом списку. Тільки -1 означає вибране/останнє вікно; інші негативні int зберігають 32-бітний ID, наприклад 0x87654321. Вікно, що інспектується, стає обраним для SendGumpSelect(buttonId). За відсутності відповідного вікна клієнт повідомляє про це; команда нічого не повертає.

<a id="api-uo-infogumps"></a>
### [UO.InfoGumps](API-UO-InfoGumps)

[Діагностика та самоаналіз](UO-Topic-diagnostics-introspection)

Без аргументу відкриває список активних серверних вікон, їх індексів, GumpID, serial та розмірів. Внутрішні вікна клієнта цього списку не входять. Форма InfoGumps(gump) відкриває докладний інспектор зазначеного вікна, як InfoGump(gump). Список відображає стан на момент відкриття.

<a id="api-uo-isgump"></a>
### [UO.IsGump](API-UO-IsGump)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-isgumpcanbeclosed"></a>
### [UO.IsGumpCanBeClosed](API-UO-IsGumpCanBeClosed)

[Вікна Gump](UO-Topic-gumps)

Повертає true , якщо гамп із зазначеним індексом може бути закритий користувачем, false — якщо він позначений як незакривається.

<a id="api-uo-lastgump"></a>
### [UO.LastGump](API-UO-LastGump)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-menuhookpresent"></a>
### [UO.MenuHookPresent](API-UO-MenuHookPresent)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-menupresent"></a>
### [UO.MenuPresent](API-UO-MenuPresent)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-numgumpbutton"></a>
### [UO.NumGumpButton](API-UO-NumGumpButton)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-numgumpcheckbox"></a>
### [UO.NumGumpCheckBox](API-UO-NumGumpCheckBox)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-numgumpradiobutton"></a>
### [UO.NumGumpRadiobutton](API-UO-NumGumpRadiobutton)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-reqvirtuesgump"></a>
### [UO.ReqVirtuesGump](API-UO-ReqVirtuesGump)

[Завдання та чесноти](UO-Topic-quests-virtues)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-selectgump"></a>
### [UO.SelectGump](API-UO-SelectGump)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-sendgumpselect"></a>
### [UO.SendGumpSelect](API-UO-SendGumpSelect)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-setgump"></a>
### [UO.SetGump](API-UO-SetGump)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-waitgump"></a>
### [UO.WaitGump](API-UO-WaitGump)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-waitgumpcheck"></a>
### [UO.WaitGumpCheck](API-UO-WaitGumpCheck)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-waitgumpentry"></a>
### [UO.WaitGumpEntry](API-UO-WaitGumpEntry)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-waitingformenu"></a>
### [UO.WaitingForMenu](API-UO-WaitingForMenu)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Waits for a server menu and returns 1 only when the requested occurrence/name is satisfied. menuCount selects the ordinal distinct menu appearance; menuName is matched case-sensitively. blockMenu=true sends the menu cancel/right-click response and closes the matched menu. skillOrSerial optionally uses a skill or object before the UO.Wait starts.

<a id="api-uo-waitingmenu"></a>
### [UO.WaitingMenu](API-UO-WaitingMenu)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-waitmenu"></a>
### [UO.WaitMenu](API-UO-WaitMenu)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.
