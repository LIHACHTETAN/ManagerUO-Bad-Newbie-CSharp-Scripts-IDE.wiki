[Українська](Runtime-API-04-Gumps-and-Menus) · [Русский](RU-Runtime-API-04-Gumps-and-Menus) · [English](EN-Runtime-API-04-Gumps-and-Menus) · [Deutsch](DE-Runtime-API-04-Gumps-and-Menus) · [Français](FR-Runtime-API-04-Gumps-and-Menus) · [Italiano](IT-Runtime-API-04-Gumps-and-Menus) · [Español](ES-Runtime-API-04-Gumps-and-Menus) · [繁體中文](ZH-TW-Runtime-API-04-Gumps-and-Menus) · [日本語](JA-Runtime-API-04-Gumps-and-Menus) · [한국어](KO-Runtime-API-04-Gumps-and-Menus)

# Runtime API — Гампы и меню

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-automenu"></a>
### [UO.AutoMenu](RU-UO-Topic-menus-context-menus#uo-automenu)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-cancelallmenuhooks"></a>
### [UO.CancelAllMenuHooks](RU-UO-Topic-menus-context-menus#uo-cancelallmenuhooks)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-cancelgump"></a>
### [UO.CancelGump](RU-UO-Topic-gumps#uo-cancelgump)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-cancelmenu"></a>
### [UO.CancelMenu](RU-UO-Topic-menus-context-menus#uo-cancelmenu)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-closeclientgump"></a>
### [UO.CloseClientGump](RU-UO-Topic-gumps#uo-closeclientgump)

[Окна Gump](RU-UO-Topic-gumps)

Закрывает гамп с указанным ID на подключённом клиенте.

<a id="api-uo-closemenu"></a>
### [UO.CloseMenu](RU-UO-Topic-menus-context-menus#uo-closemenu)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Отменяет все активные MenuGump клиента через CancelForYoko. Это старые серверные меню, а не любые окна интерфейса.

<a id="api-uo-closesimplegump"></a>
### [UO.CloseSimpleGump](RU-UO-Topic-client-ui#uo-closesimplegump)

[Client UI](RU-UO-Topic-client-ui)

Разрешает селектор серверного окна через ResolveGumpUnsafe и закрывает его локально, только если разрешено закрытие правой кнопкой (CanCloseWithRightClick). Не отправляет произвольный ButtonID; для ответа на серверную кнопку используйте SendGumpSelect.

<a id="api-uo-getgump"></a>
### [UO.GetGump](RU-UO-Topic-gumps#uo-getgump)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpbuttonsdescription"></a>
### [UO.GetGumpButtonsDescription](RU-UO-Topic-gumps#uo-getgumpbuttonsdescription)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpcount"></a>
### [UO.GetGumpCount](RU-UO-Topic-gumps#uo-getgumpcount)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpfulllines"></a>
### [UO.GetGumpFullLines](RU-UO-Topic-gumps#uo-getgumpfulllines)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpid"></a>
### [UO.GetGumpID](RU-UO-Topic-gumps#uo-getgumpid)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpinfo"></a>
### [UO.GetGumpInfo](RU-UO-Topic-gumps#uo-getgumpinfo)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpscount"></a>
### [UO.GetGumpsCount](RU-UO-Topic-gumps#uo-getgumpscount)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpserial"></a>
### [UO.GetGumpSerial](RU-UO-Topic-gumps#uo-getgumpserial)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getgumpshortlines"></a>
### [UO.GetGumpShortLines](RU-UO-Topic-gumps#uo-getgumpshortlines)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getlastmenuitems"></a>
### [UO.GetLastMenuItems](RU-UO-Topic-menus-context-menus#uo-getlastmenuitems)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getmenuitems"></a>
### [UO.GetMenuItems](RU-UO-Topic-menus-context-menus#uo-getmenuitems)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getmenuitemsex"></a>
### [UO.GetMenuItemsEx](RU-UO-Topic-menus-context-menus#uo-getmenuitemsex)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-gumpautocheckbox"></a>
### [UO.GumpAutoCheckBox](RU-UO-Topic-gumps#uo-gumpautocheckbox)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-gumpautoradiobutton"></a>
### [UO.GumpAutoRadiobutton](RU-UO-Topic-gumps#uo-gumpautoradiobutton)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-gumpexists"></a>
### [UO.GumpExists](RU-UO-Topic-gumps#uo-gumpexists)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-gumpobject"></a>
### [UO.GumpObject](RU-UO-Topic-gumps#uo-gumpobject)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-infogump"></a>
### [UO.InfoGump](RU-UO-Topic-diagnostics-introspection#uo-infogump)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Открывает подробный инспектор серверного окна: GumpID, Serial, положение, размеры, страницы, кнопки и ButtonID, текст, поля ввода и переключатели. Без аргумента выбирается ранее выбранный или последний активный серверный gump. Аргумент разрешается по GumpID/serial, затем по индексу списка. Только -1 означает выбранное/последнее окно; другие отрицательные int сохраняют 32-битный ID, например 0x87654321. Инспектируемое окно становится выбранным для SendGumpSelect(buttonId). При отсутствии подходящего окна клиент сообщает об этом; команда ничего не возвращает.

<a id="api-uo-infogumps"></a>
### [UO.InfoGumps](RU-UO-Topic-diagnostics-introspection#uo-infogumps)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Без аргумента открывает список активных серверных окон, их индексов, GumpID, serial и размеров. Внутренние окна клиента в этот список не входят. Форма InfoGumps(gump) открывает подробный инспектор указанного окна, как InfoGump(gump). Список отражает состояние на момент открытия.

<a id="api-uo-isgump"></a>
### [UO.IsGump](RU-UO-Topic-gumps#uo-isgump)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-isgumpcanbeclosed"></a>
### [UO.IsGumpCanBeClosed](RU-UO-Topic-gumps#uo-isgumpcanbeclosed)

[Окна Gump](RU-UO-Topic-gumps)

Возвращает true , если гамп с указанным индексом может быть закрыт пользователем, false — если он помечен как незакрываемый.

<a id="api-uo-lastgump"></a>
### [UO.LastGump](RU-UO-Topic-gumps#uo-lastgump)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-menuhookpresent"></a>
### [UO.MenuHookPresent](RU-UO-Topic-menus-context-menus#uo-menuhookpresent)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-menupresent"></a>
### [UO.MenuPresent](RU-UO-Topic-menus-context-menus#uo-menupresent)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-numgumpbutton"></a>
### [UO.NumGumpButton](RU-UO-Topic-gumps#uo-numgumpbutton)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-numgumpcheckbox"></a>
### [UO.NumGumpCheckBox](RU-UO-Topic-gumps#uo-numgumpcheckbox)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-numgumpradiobutton"></a>
### [UO.NumGumpRadiobutton](RU-UO-Topic-gumps#uo-numgumpradiobutton)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-reqvirtuesgump"></a>
### [UO.ReqVirtuesGump](RU-UO-Topic-quests-virtues#uo-reqvirtuesgump)

[Квесты и добродетели](RU-UO-Topic-quests-virtues)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-selectgump"></a>
### [UO.SelectGump](RU-UO-Topic-gumps#uo-selectgump)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-sendgumpselect"></a>
### [UO.SendGumpSelect](RU-UO-Topic-gumps#uo-sendgumpselect)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-setgump"></a>
### [UO.SetGump](RU-UO-Topic-gumps#uo-setgump)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-waitgump"></a>
### [UO.WaitGump](RU-UO-Topic-gumps#uo-waitgump)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-waitgumpcheck"></a>
### [UO.WaitGumpCheck](RU-UO-Topic-gumps#uo-waitgumpcheck)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-waitgumpentry"></a>
### [UO.WaitGumpEntry](RU-UO-Topic-gumps#uo-waitgumpentry)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-waitingformenu"></a>
### [UO.WaitingForMenu](RU-UO-Topic-menus-context-menus#uo-waitingformenu)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Waits for a server menu and returns 1 only when the requested occurrence/name is satisfied. menuCount selects the ordinal distinct menu appearance; menuName is matched case-sensitively. blockMenu=true sends the menu cancel/right-click response and closes the matched menu. skillOrSerial optionally uses a skill or object before the UO.Wait starts.

<a id="api-uo-waitingmenu"></a>
### [UO.WaitingMenu](RU-UO-Topic-menus-context-menus#uo-waitingmenu)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-waitmenu"></a>
### [UO.WaitMenu](RU-UO-Topic-menus-context-menus#uo-waitmenu)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.
