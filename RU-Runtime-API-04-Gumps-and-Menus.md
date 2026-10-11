[Українська](Runtime-API-04-Gumps-and-Menus) · [Русский](RU-Runtime-API-04-Gumps-and-Menus) · [English](EN-Runtime-API-04-Gumps-and-Menus) · [Deutsch](DE-Runtime-API-04-Gumps-and-Menus) · [Français](FR-Runtime-API-04-Gumps-and-Menus) · [Italiano](IT-Runtime-API-04-Gumps-and-Menus) · [Español](ES-Runtime-API-04-Gumps-and-Menus) · [繁體中文](ZH-TW-Runtime-API-04-Gumps-and-Menus) · [日本語](JA-Runtime-API-04-Gumps-and-Menus) · [한국어](KO-Runtime-API-04-Gumps-and-Menus)

# Runtime API — Гампы и меню

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-automenu"></a>
### [UO.AutoMenu](RU-API-UO-AutoMenu)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-cancelallmenuhooks"></a>
### [UO.CancelAllMenuHooks](RU-API-UO-CancelAllMenuHooks)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-cancelgump"></a>
### [UO.CancelGump](RU-API-UO-CancelGump)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-cancelmenu"></a>
### [UO.CancelMenu](RU-API-UO-CancelMenu)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-closeclientgump"></a>
### [UO.CloseClientGump](RU-API-UO-CloseClientGump)

[Окна Gump](RU-UO-Topic-gumps)

Закрывает гамп с указанным ID на подключённом клиенте.

<a id="api-uo-closemenu"></a>
### [UO.CloseMenu](RU-API-UO-CloseMenu)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Отменяет все активные MenuGump клиента через CancelForYoko. Это старые серверные меню, а не любые окна интерфейса.

<a id="api-uo-closesimplegump"></a>
### [UO.CloseSimpleGump](RU-API-UO-CloseSimpleGump)

[Client UI](RU-UO-Topic-client-ui)

Разрешает селектор серверного окна через ResolveGumpUnsafe и закрывает его локально, только если разрешено закрытие правой кнопкой (CanCloseWithRightClick). Не отправляет произвольный ButtonID; для ответа на серверную кнопку используйте SendGumpSelect.

<a id="api-uo-getgump"></a>
### [UO.GetGump](RU-API-UO-GetGump)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpbuttonsdescription"></a>
### [UO.GetGumpButtonsDescription](RU-API-UO-GetGumpButtonsDescription)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpcount"></a>
### [UO.GetGumpCount](RU-API-UO-GetGumpCount)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpfulllines"></a>
### [UO.GetGumpFullLines](RU-API-UO-GetGumpFullLines)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpid"></a>
### [UO.GetGumpID](RU-API-UO-GetGumpID)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpinfo"></a>
### [UO.GetGumpInfo](RU-API-UO-GetGumpInfo)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpscount"></a>
### [UO.GetGumpsCount](RU-API-UO-GetGumpsCount)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpserial"></a>
### [UO.GetGumpSerial](RU-API-UO-GetGumpSerial)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpshortlines"></a>
### [UO.GetGumpShortLines](RU-API-UO-GetGumpShortLines)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getlastmenuitems"></a>
### [UO.GetLastMenuItems](RU-API-UO-GetLastMenuItems)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getmenuitems"></a>
### [UO.GetMenuItems](RU-API-UO-GetMenuItems)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getmenuitemsex"></a>
### [UO.GetMenuItemsEx](RU-API-UO-GetMenuItemsEx)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-gumpautocheckbox"></a>
### [UO.GumpAutoCheckBox](RU-API-UO-GumpAutoCheckBox)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-gumpautoradiobutton"></a>
### [UO.GumpAutoRadiobutton](RU-API-UO-GumpAutoRadiobutton)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-gumpexists"></a>
### [UO.GumpExists](RU-API-UO-GumpExists)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-gumpobject"></a>
### [UO.GumpObject](RU-API-UO-GumpObject)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-infogump"></a>
### [UO.InfoGump](RU-API-UO-InfoGump)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Открывает подробный инспектор серверного окна: GumpID, Serial, положение, размеры, страницы, кнопки и ButtonID, текст, поля ввода и переключатели. Без аргумента выбирается ранее выбранный или последний активный серверный gump. Аргумент разрешается по GumpID/serial, затем по индексу списка. Только -1 означает выбранное/последнее окно; другие отрицательные int сохраняют 32-битный ID, например 0x87654321. Инспектируемое окно становится выбранным для SendGumpSelect(buttonId). При отсутствии подходящего окна клиент сообщает об этом; команда ничего не возвращает.

<a id="api-uo-infogumps"></a>
### [UO.InfoGumps](RU-API-UO-InfoGumps)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Без аргумента открывает список активных серверных окон, их индексов, GumpID, serial и размеров. Внутренние окна клиента в этот список не входят. Форма InfoGumps(gump) открывает подробный инспектор указанного окна, как InfoGump(gump). Список отражает состояние на момент открытия.

<a id="api-uo-isgump"></a>
### [UO.IsGump](RU-API-UO-IsGump)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-isgumpcanbeclosed"></a>
### [UO.IsGumpCanBeClosed](RU-API-UO-IsGumpCanBeClosed)

[Окна Gump](RU-UO-Topic-gumps)

Возвращает true , если гамп с указанным индексом может быть закрыт пользователем, false — если он помечен как незакрываемый.

<a id="api-uo-lastgump"></a>
### [UO.LastGump](RU-API-UO-LastGump)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-menuhookpresent"></a>
### [UO.MenuHookPresent](RU-API-UO-MenuHookPresent)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-menupresent"></a>
### [UO.MenuPresent](RU-API-UO-MenuPresent)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-numgumpbutton"></a>
### [UO.NumGumpButton](RU-API-UO-NumGumpButton)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-numgumpcheckbox"></a>
### [UO.NumGumpCheckBox](RU-API-UO-NumGumpCheckBox)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-numgumpradiobutton"></a>
### [UO.NumGumpRadiobutton](RU-API-UO-NumGumpRadiobutton)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-reqvirtuesgump"></a>
### [UO.ReqVirtuesGump](RU-API-UO-ReqVirtuesGump)

[Квесты и добродетели](RU-UO-Topic-quests-virtues)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-selectgump"></a>
### [UO.SelectGump](RU-API-UO-SelectGump)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-sendgumpselect"></a>
### [UO.SendGumpSelect](RU-API-UO-SendGumpSelect)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-setgump"></a>
### [UO.SetGump](RU-API-UO-SetGump)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-waitgump"></a>
### [UO.WaitGump](RU-API-UO-WaitGump)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-waitgumpcheck"></a>
### [UO.WaitGumpCheck](RU-API-UO-WaitGumpCheck)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-waitgumpentry"></a>
### [UO.WaitGumpEntry](RU-API-UO-WaitGumpEntry)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-waitingformenu"></a>
### [UO.WaitingForMenu](RU-API-UO-WaitingForMenu)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Waits for a server menu and returns 1 only when the requested occurrence/name is satisfied. menuCount selects the ordinal distinct menu appearance; menuName is matched case-sensitively. blockMenu=true sends the menu cancel/right-click response and closes the matched menu. skillOrSerial optionally uses a skill or object before the UO.Wait starts.

<a id="api-uo-waitingmenu"></a>
### [UO.WaitingMenu](RU-API-UO-WaitingMenu)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-waitmenu"></a>
### [UO.WaitMenu](RU-API-UO-WaitMenu)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.
