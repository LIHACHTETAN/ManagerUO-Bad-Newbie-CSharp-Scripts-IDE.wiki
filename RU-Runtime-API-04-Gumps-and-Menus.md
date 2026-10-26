[Українська](Runtime-API-04-Gumps-and-Menus) · [Русский](RU-Runtime-API-04-Gumps-and-Menus) · [English](EN-Runtime-API-04-Gumps-and-Menus) · [Deutsch](DE-Runtime-API-04-Gumps-and-Menus) · [Français](FR-Runtime-API-04-Gumps-and-Menus) · [Italiano](IT-Runtime-API-04-Gumps-and-Menus) · [Español](ES-Runtime-API-04-Gumps-and-Menus) · [繁體中文](ZH-TW-Runtime-API-04-Gumps-and-Menus) · [日本語](JA-Runtime-API-04-Gumps-and-Menus) · [한국어](KO-Runtime-API-04-Gumps-and-Menus)

# Runtime API — Гампы и меню

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-automenu"></a>
### [UO.AutoMenu](RU-UO-Topic-menus-context-menus#uoautomenu)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Регистрирует постоянный menu hook: при появлении серверного меню с подходящей подписью клиент выбирает подходящий пункт. Вызов не открывает меню и не ждёт его синхронно.


<a id="api-uo-cancelallmenuhooks"></a>
### [UO.CancelAllMenuHooks](RU-UO-Topic-menus-context-menus#uocancelallmenuhooks)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Удаляет все зарегистрированные автоматические hooks старых серверных меню клиента.


<a id="api-uo-cancelgump"></a>
### [UO.CancelGump](RU-UO-Topic-gumps#uocancelgump)

[Окна Gump](RU-UO-Topic-gumps)

Закрывает выбранный серверный gump через совместимый резолвер CloseSimpleGump.


<a id="api-uo-cancelmenu"></a>
### [UO.CancelMenu](RU-UO-Topic-menus-context-menus#uocancelmenu)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Удаляет все зарегистрированные автоматические hooks старых серверных меню клиента.


<a id="api-uo-closeclientgump"></a>
### [UO.CloseClientGump](RU-UO-Topic-gumps#uocloseclientgump)

[Окна Gump](RU-UO-Topic-gumps)

Удаляет локальные серверные gump, чей ServerSerial совпадает с переданным ID.


<a id="api-uo-closemenu"></a>
### [UO.CloseMenu](RU-UO-Topic-menus-context-menus#uoclosemenu)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Отменяет все активные старые серверные меню через CancelForYoko.


<a id="api-uo-closesimplegump"></a>
### [UO.CloseSimpleGump](RU-UO-Topic-client-ui#uoclosesimplegump)

[Client UI](RU-UO-Topic-client-ui)

Локально закрывает разрешённый к закрытию серверный гамп по строгому индексу.


<a id="api-uo-getgump"></a>
### [UO.GetGump](RU-UO-Topic-gumps#uogetgump)

[Окна Gump](RU-UO-Topic-gumps)

Читает одно поле выбранного серверного гампа. Позволяет явно задать селектор окна.


<a id="api-uo-getgumpbuttonsdescription"></a>
### [UO.GetGumpButtonsDescription](RU-UO-Topic-gumps#uogetgumpbuttonsdescription)

[Окна Gump](RU-UO-Topic-gumps)

Возвращает описания обычных кнопок серверного гампа.


<a id="api-uo-getgumpcount"></a>
### [UO.GetGumpCount](RU-UO-Topic-gumps#uogetgumpcount)

[Окна Gump](RU-UO-Topic-gumps)

Короткий вариант GetGumpsCount: число активных серверных гампов.


<a id="api-uo-getgumpfulllines"></a>
### [UO.GetGumpFullLines](RU-UO-Topic-gumps#uogetgumpfulllines)

[Окна Gump](RU-UO-Topic-gumps)

Возвращает описания всех живых элементов, в том числе вложенных серверного гампа.


<a id="api-uo-getgumpid"></a>
### [UO.GetGumpID](RU-UO-Topic-gumps#uogetgumpid)

[Окна Gump](RU-UO-Topic-gumps)

Читает идентификатор типа окна GumpID по индексу серверного гампа.


<a id="api-uo-getgumpinfo"></a>
### [UO.GetGumpInfo](RU-UO-Topic-gumps#uogetgumpinfo-1)

[Окна Gump](RU-UO-Topic-gumps)

Возвращает согласованный снимок идентификаторов и элементов одного серверного гампа.


<a id="api-uo-getgumpscount"></a>
### [UO.GetGumpsCount](RU-UO-Topic-gumps#uogetgumpscount)

[Окна Gump](RU-UO-Topic-gumps)

Возвращает число активных серверных гампов.


<a id="api-uo-getgumpserial"></a>
### [UO.GetGumpSerial](RU-UO-Topic-gumps#uogetgumpserial)

[Окна Gump](RU-UO-Topic-gumps)

Читает serial экземпляра/владельца окна по индексу серверного гампа.


<a id="api-uo-getgumpshortlines"></a>
### [UO.GetGumpShortLines](RU-UO-Topic-gumps#uogetgumpshortlines)

[Окна Gump](RU-UO-Topic-gumps)

Возвращает описания текстовых элементов и кнопок серверного гампа.


<a id="api-uo-getlastmenuitems"></a>
### [UO.GetLastMenuItems](RU-UO-Topic-menus-context-menus#uogetlastmenuitems)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Читает пункты уже открытого старого серверного меню.


<a id="api-uo-getmenuitems"></a>
### [UO.GetMenuItems](RU-UO-Topic-menus-context-menus#uogetmenuitems)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Читает пункты уже открытого старого серверного меню.


<a id="api-uo-getmenuitemsex"></a>
### [UO.GetMenuItemsEx](RU-UO-Topic-menus-context-menus#uogetmenuitemsex)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Читает пункты уже открытого старого серверного меню.


<a id="api-uo-gumpautocheckbox"></a>
### [UO.GumpAutoCheckBox](RU-UO-Topic-gumps#uogumpautocheckbox)

[Окна Gump](RU-UO-Topic-gumps)

Однократно задаёт значение элемента в первом подходящем серверном гампе; если элемента ещё нет, сохраняет ожидание.


<a id="api-uo-gumpautoradiobutton"></a>
### [UO.GumpAutoRadiobutton](RU-UO-Topic-gumps#uogumpautoradiobutton)

[Окна Gump](RU-UO-Topic-gumps)

Однократно задаёт значение элемента в первом подходящем серверном гампе; если элемента ещё нет, сохраняет ожидание.


<a id="api-uo-gumpexists"></a>
### [UO.GumpExists](RU-UO-Topic-gumps#uogumpexists)

[Окна Gump](RU-UO-Topic-gumps)

Проверяет наличие серверного гампа по одному селектору или точной паре serial/GumpID.


<a id="api-uo-gumpobject"></a>
### [UO.GumpObject](RU-UO-Topic-gumps#uogumpobject)

[Окна Gump](RU-UO-Topic-gumps)

Выбирает существующий серверный gump для последующих обращений.


<a id="api-uo-infogump"></a>
### [UO.InfoGump](RU-UO-Topic-diagnostics-introspection#uoinfogump-1)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Открывает подробный инспектор серверного окна: GumpID, Serial, положение, размеры, страницы, кнопки и ButtonID, текст, поля ввода и переключатели. Без аргумента выбирается ранее выбранный или последний активный серверный gump. Аргумент разрешается по GumpID/serial, затем по индексу списка. Только -1 означает выбранное/последнее окно; другие отрицательные int сохраняют 32-битный ID, например 0x87654321. Инспектируемое окно становится выбранным для SendGumpSelect(buttonId). При отсутствии подходящего окна клиент сообщает об этом; команда ничего не возвращает.

<a id="api-uo-infogumps"></a>
### [UO.InfoGumps](RU-UO-Topic-diagnostics-introspection#uoinfogumps)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Без аргумента открывает список активных серверных окон, их индексов, GumpID, serial и размеров. Внутренние окна клиента в этот список не входят. Форма InfoGumps(gump) открывает подробный инспектор указанного окна, как InfoGump(gump). Список отражает состояние на момент открытия.

<a id="api-uo-isgump"></a>
### [UO.IsGump](RU-UO-Topic-gumps#uoisgump)

[Окна Gump](RU-UO-Topic-gumps)

Проверяет, есть ли хотя бы один активный серверный гамп.


<a id="api-uo-isgumpcanbeclosed"></a>
### [UO.IsGumpCanBeClosed](RU-UO-Topic-gumps#uoisgumpcanbeclosed)

[Окна Gump](RU-UO-Topic-gumps)

Проверяет, разрешено ли локальное закрытие серверного гампа правой кнопкой.


<a id="api-uo-lastgump"></a>
### [UO.LastGump](RU-UO-Topic-gumps#uolastgump)

[Окна Gump](RU-UO-Topic-gumps)

Читает одно поле выбранного серверного гампа. Использует выбранное этим скриптом окно или последний элемент текущего списка.


<a id="api-uo-menuhookpresent"></a>
### [UO.MenuHookPresent](RU-UO-Topic-menus-context-menus#uomenuhookpresent)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Читает наличие зарегистрированных menu hooks.


<a id="api-uo-menupresent"></a>
### [UO.MenuPresent](RU-UO-Topic-menus-context-menus#uomenupresent)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

MenuPresent прямо вызывает WaitingMenu.


<a id="api-uo-numgumpbutton"></a>
### [UO.NumGumpButton](RU-UO-Topic-gumps#uonumgumpbutton)

[Окна Gump](RU-UO-Topic-gumps)

Активирует существующую кнопку серверного гампа по строгому индексу окна и точному ButtonID.


<a id="api-uo-numgumpcheckbox"></a>
### [UO.NumGumpCheckBox](RU-UO-Topic-gumps#uonumgumpcheckbox)

[Окна Gump](RU-UO-Topic-gumps)

Устанавливает состояние флажка в серверном гампе по индексу.


<a id="api-uo-numgumpradiobutton"></a>
### [UO.NumGumpRadiobutton](RU-UO-Topic-gumps#uonumgumpradiobutton)

[Окна Gump](RU-UO-Topic-gumps)

Устанавливает состояние радиокнопки в серверном гампе по индексу.


<a id="api-uo-reqvirtuesgump"></a>
### [UO.ReqVirtuesGump](RU-UO-Topic-quests-virtues#uoreqvirtuesgump)

[Квесты и добродетели](RU-UO-Topic-quests-virtues)

Запрашивает окно добродетелей персонажа.


<a id="api-uo-selectgump"></a>
### [UO.SelectGump](RU-UO-Topic-gumps#uoselectgump)

[Окна Gump](RU-UO-Topic-gumps)

Выбирает существующий серверный gump для последующих обращений.


<a id="api-uo-sendgumpselect"></a>
### [UO.SendGumpSelect](RU-UO-Topic-gumps#uosendgumpselect)

[Окна Gump](RU-UO-Topic-gumps)

Отправляет ButtonID для выбранного серверного гампа.


<a id="api-uo-setgump"></a>
### [UO.SetGump](RU-UO-Topic-gumps#uosetgump)

[Окна Gump](RU-UO-Topic-gumps)

Меняет поле существующего серверного gump.


<a id="api-uo-waitgump"></a>
### [UO.WaitGump](RU-UO-Topic-gumps#uowaitgump-1)

[Окна Gump](RU-UO-Topic-gumps)

Регистрирует последовательность одноразовых ответов на кнопки. Скрипт продолжает работу сразу; отсутствие окна не вызывает 30-секундную задержку.


<a id="api-uo-waitgumpcheck"></a>
### [UO.WaitGumpCheck](RU-UO-Topic-gumps#uowaitgumpcheck)

[Окна Gump](RU-UO-Topic-gumps)

Меняет до трёх полей checkbox у текущего gump.


<a id="api-uo-waitgumpentry"></a>
### [UO.WaitGumpEntry](RU-UO-Topic-gumps#uowaitgumpentry)

[Окна Gump](RU-UO-Topic-gumps)

Меняет до трёх полей textentry у текущего gump.


<a id="api-uo-waitingformenu"></a>
### [UO.WaitingForMenu](RU-UO-Topic-menus-context-menus#uowaitingformenu)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Ограниченно ждёт нужное количество появлений server menu.


<a id="api-uo-waitingmenu"></a>
### [UO.WaitingMenu](RU-UO-Topic-menus-context-menus#uowaitingmenu)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Читает _world.ServerMenus.Snapshot().Length != 0.


<a id="api-uo-waitmenu"></a>
### [UO.WaitMenu](RU-UO-Topic-menus-context-menus#uowaitmenu-1)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Регистрирует до трёх одноразовых menu hooks.
