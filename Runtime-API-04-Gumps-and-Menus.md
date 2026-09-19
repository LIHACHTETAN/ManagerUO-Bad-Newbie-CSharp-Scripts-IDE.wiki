# Runtime API — Гампы и меню

**Символов: 43**

[Новые тематические разделы](UO-API-by-Topic) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-uo-automenu"></a>
### [UO.AutoMenu](API-UO-AutoMenu)

[Menus & Context Menus](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-cancelallmenuhooks"></a>
### [UO.CancelAllMenuHooks](API-UO-CancelAllMenuHooks)

[Menus & Context Menus](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-cancelgump"></a>
### [UO.CancelGump](API-UO-CancelGump)

[Gumps](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-cancelmenu"></a>
### [UO.CancelMenu](API-UO-CancelMenu)

[Menus & Context Menus](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-closeclientgump"></a>
### [UO.CloseClientGump](API-UO-CloseClientGump)

[Gumps](UO-Topic-gumps)

Закрывает гамп с указанным ID на подключённом клиенте.

<a id="api-uo-closemenu"></a>
### [UO.CloseMenu](API-UO-CloseMenu)

[Menus & Context Menus](UO-Topic-menus-context-menus)

Отменяет все активные MenuGump клиента через CancelForYoko. Это старые серверные меню, а не любые окна интерфейса.

<a id="api-uo-closesimplegump"></a>
### [UO.CloseSimpleGump](API-UO-CloseSimpleGump)

[Client UI](UO-Topic-client-ui)

Разрешает селектор серверного окна через ResolveGumpUnsafe и закрывает его локально, только если разрешено закрытие правой кнопкой (CanCloseWithRightClick). Не отправляет произвольный ButtonID; для ответа на серверную кнопку используйте SendGumpSelect.

<a id="api-uo-getgump"></a>
### [UO.GetGump](API-UO-GetGump)

[Gumps](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-getgumpbuttonsdescription"></a>
### [UO.GetGumpButtonsDescription](API-UO-GetGumpButtonsDescription)

[Gumps](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-getgumpcount"></a>
### [UO.GetGumpCount](API-UO-GetGumpCount)

[Gumps](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-getgumpfulllines"></a>
### [UO.GetGumpFullLines](API-UO-GetGumpFullLines)

[Gumps](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-getgumpid"></a>
### [UO.GetGumpID](API-UO-GetGumpID)

[Gumps](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-getgumpinfo"></a>
### [UO.GetGumpInfo](API-UO-GetGumpInfo)

[Gumps](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-getgumpscount"></a>
### [UO.GetGumpsCount](API-UO-GetGumpsCount)

[Gumps](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-getgumpserial"></a>
### [UO.GetGumpSerial](API-UO-GetGumpSerial)

[Gumps](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-getgumpshortlines"></a>
### [UO.GetGumpShortLines](API-UO-GetGumpShortLines)

[Gumps](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-getlastmenuitems"></a>
### [UO.GetLastMenuItems](API-UO-GetLastMenuItems)

[Menus & Context Menus](UO-Topic-menus-context-menus)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getmenuitems"></a>
### [UO.GetMenuItems](API-UO-GetMenuItems)

[Menus & Context Menus](UO-Topic-menus-context-menus)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getmenuitemsex"></a>
### [UO.GetMenuItemsEx](API-UO-GetMenuItemsEx)

[Menus & Context Menus](UO-Topic-menus-context-menus)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-gumpautocheckbox"></a>
### [UO.GumpAutoCheckBox](API-UO-GumpAutoCheckBox)

[Gumps](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-gumpautoradiobutton"></a>
### [UO.GumpAutoRadiobutton](API-UO-GumpAutoRadiobutton)

[Gumps](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-gumpexists"></a>
### [UO.GumpExists](API-UO-GumpExists)

[Gumps](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-gumpobject"></a>
### [UO.GumpObject](API-UO-GumpObject)

[Gumps](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-infogump"></a>
### [UO.InfoGump](API-UO-InfoGump)

[Diagnostics & Introspection](UO-Topic-diagnostics-introspection)

Открывает подробный инспектор серверного окна: GumpID, Serial, положение, размеры, страницы, кнопки и ButtonID, текст, поля ввода и переключатели. Без аргумента выбирается ранее выбранный или последний активный серверный gump. Аргумент разрешается по GumpID/serial, затем по индексу списка. Только -1 означает выбранное/последнее окно; другие отрицательные Integer сохраняют 32-битный ID, например 0x87654321. Инспектируемое окно становится выбранным для SendGumpSelect(buttonId). При отсутствии подходящего окна клиент сообщает об этом; команда ничего не возвращает.

<a id="api-uo-infogumps"></a>
### [UO.InfoGumps](API-UO-InfoGumps)

[Diagnostics & Introspection](UO-Topic-diagnostics-introspection)

Без аргумента открывает список активных серверных окон, их индексов, GumpID, serial и размеров. Внутренние окна клиента в этот список не входят. Форма InfoGumps(gump) открывает подробный инспектор указанного окна, как InfoGump(gump). Список отражает состояние на момент открытия.

<a id="api-uo-isgump"></a>
### [UO.IsGump](API-UO-IsGump)

[Gumps](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-isgumpcanbeclosed"></a>
### [UO.IsGumpCanBeClosed](API-UO-IsGumpCanBeClosed)

[Gumps](UO-Topic-gumps)

Возвращает True , если гамп с указанным индексом может быть закрыт пользователем, False — если он помечен как незакрываемый.

<a id="api-uo-lastgump"></a>
### [UO.LastGump](API-UO-LastGump)

[Gumps](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-menuhookpresent"></a>
### [UO.MenuHookPresent](API-UO-MenuHookPresent)

[Menus & Context Menus](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-menupresent"></a>
### [UO.MenuPresent](API-UO-MenuPresent)

[Menus & Context Menus](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-numgumpbutton"></a>
### [UO.NumGumpButton](API-UO-NumGumpButton)

[Gumps](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-numgumpcheckbox"></a>
### [UO.NumGumpCheckBox](API-UO-NumGumpCheckBox)

[Gumps](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-numgumpradiobutton"></a>
### [UO.NumGumpRadiobutton](API-UO-NumGumpRadiobutton)

[Gumps](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-reqvirtuesgump"></a>
### [UO.ReqVirtuesGump](API-UO-ReqVirtuesGump)

[Quests & Virtues](UO-Topic-quests-virtues)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-selectgump"></a>
### [UO.SelectGump](API-UO-SelectGump)

[Gumps](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-sendgumpselect"></a>
### [UO.SendGumpSelect](API-UO-SendGumpSelect)

[Gumps](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-setgump"></a>
### [UO.SetGump](API-UO-SetGump)

[Gumps](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-waitgump"></a>
### [UO.WaitGump](API-UO-WaitGump)

[Gumps](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-waitgumpcheck"></a>
### [UO.WaitGumpCheck](API-UO-WaitGumpCheck)

[Gumps](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-waitgumpentry"></a>
### [UO.WaitGumpEntry](API-UO-WaitGumpEntry)

[Gumps](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-waitingformenu"></a>
### [UO.WaitingForMenu](API-UO-WaitingForMenu)

[Menus & Context Menus](UO-Topic-menus-context-menus)

Waits for a server menu and returns 1 only when the requested occurrence/name is satisfied. menuCount selects the ordinal distinct menu appearance; menuName is matched case-sensitively. blockMenu=TRUE sends the menu cancel/right-click response and closes the matched menu. skillOrSerial optionally uses a skill or object before the wait starts.

<a id="api-uo-waitingmenu"></a>
### [UO.WaitingMenu](API-UO-WaitingMenu)

[Menus & Context Menus](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-waitmenu"></a>
### [UO.WaitMenu](API-UO-WaitMenu)

[Menus & Context Menus](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.
