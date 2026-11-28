[Українська](Runtime-API-04-Gumps-and-Menus) · [Русский](RU-Runtime-API-04-Gumps-and-Menus) · [English](EN-Runtime-API-04-Gumps-and-Menus) · [Deutsch](DE-Runtime-API-04-Gumps-and-Menus) · [Français](FR-Runtime-API-04-Gumps-and-Menus) · [Italiano](IT-Runtime-API-04-Gumps-and-Menus) · [Español](ES-Runtime-API-04-Gumps-and-Menus) · [繁體中文](ZH-TW-Runtime-API-04-Gumps-and-Menus) · [日本語](JA-Runtime-API-04-Gumps-and-Menus) · [한국어](KO-Runtime-API-04-Gumps-and-Menus)

# Runtime API — Гампи та меню

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-automenu"></a>
### [UO.AutoMenu](UO-Topic-menus-context-menus#uo-automenu)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Реєструє постійний menu hook: з появою серверного меню з підписом клієнт вибирає відповідний пункт. Виклик не відкриває меню і не чекає на нього синхронно.


<a id="api-uo-cancelallmenuhooks"></a>
### [UO.CancelAllMenuHooks](UO-Topic-menus-context-menus#uo-cancelallmenuhooks)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Видаляє всі зареєстровані автоматичні hooks старих серверних меню клієнта.


<a id="api-uo-cancelgump"></a>
### [UO.CancelGump](UO-Topic-gumps#uo-cancelgump)

[Вікна Gump](UO-Topic-gumps)

Закриває вибраний серверний gump через сумісний резолвер CloseSimpleGump.


<a id="api-uo-cancelmenu"></a>
### [UO.CancelMenu](UO-Topic-menus-context-menus#uo-cancelmenu)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Видаляє всі зареєстровані автоматичні hooks старих серверних меню клієнта.


<a id="api-uo-closeclientgump"></a>
### [UO.CloseClientGump](UO-Topic-gumps#uo-closeclientgump)

[Вікна Gump](UO-Topic-gumps)

Видаляє локальні серверні gump, чий ServerSerial збігається з переданим ID.


<a id="api-uo-closemenu"></a>
### [UO.CloseMenu](UO-Topic-menus-context-menus#uo-closemenu)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Скасує всі активні старі серверні меню через CancelForBadNewbie.


<a id="api-uo-closesimplegump"></a>
### [UO.CloseSimpleGump](UO-Topic-client-ui#uo-closesimplegump)

[Client UI](UO-Topic-client-ui)

Локально закриває дозволений до закриття серверний гамп за суворим індексом.


<a id="api-uo-getgump"></a>
### [UO.GetGump](UO-Topic-gumps#uo-getgump)

[Вікна Gump](UO-Topic-gumps)

Читає поле вибраного серверного гампа. Дозволяє явно задати селектор вікна.


<a id="api-uo-getgumpbuttonsdescription"></a>
### [UO.GetGumpButtonsDescription](UO-Topic-gumps#uo-getgumpbuttonsdescription)

[Вікна Gump](UO-Topic-gumps)

Повертає опис звичайних кнопок серверного гампа.


<a id="api-uo-getgumpcount"></a>
### [UO.GetGumpCount](UO-Topic-gumps#uo-getgumpcount)

[Вікна Gump](UO-Topic-gumps)

Короткий варіант GetGumpsCount: кількість активних серверних гампів.


<a id="api-uo-getgumpfulllines"></a>
### [UO.GetGumpFullLines](UO-Topic-gumps#uo-getgumpfulllines)

[Вікна Gump](UO-Topic-gumps)

Повертає опис усіх живих елементів, у тому числі вкладених серверного гампа.


<a id="api-uo-getgumpid"></a>
### [UO.GetGumpID](UO-Topic-gumps#uo-getgumpid)

[Вікна Gump](UO-Topic-gumps)

Читає ідентифікатор типу вікна GumpID індексу серверного гампа.


<a id="api-uo-getgumpinfo"></a>
### [UO.GetGumpInfo](UO-Topic-gumps#uo-getgumpinfo)

[Вікна Gump](UO-Topic-gumps)

Повертає узгоджений знімок ідентифікаторів та елементів одного серверного гампа.


<a id="api-uo-getgumpscount"></a>
### [UO.GetGumpsCount](UO-Topic-gumps#uo-getgumpscount)

[Вікна Gump](UO-Topic-gumps)

Повертає кількість активних серверних гампів.


<a id="api-uo-getgumpserial"></a>
### [UO.GetGumpSerial](UO-Topic-gumps#uo-getgumpserial)

[Вікна Gump](UO-Topic-gumps)

Читає serial екземпляра/власника вікна за індексом серверного гампа.


<a id="api-uo-getgumpshortlines"></a>
### [UO.GetGumpShortLines](UO-Topic-gumps#uo-getgumpshortlines)

[Вікна Gump](UO-Topic-gumps)

Повертає описи текстових елементів та кнопок серверного гампа.


<a id="api-uo-getlastmenuitems"></a>
### [UO.GetLastMenuItems](UO-Topic-menus-context-menus#uo-getlastmenuitems)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Читає пункти відкритого старого серверного меню.


<a id="api-uo-getmenuitems"></a>
### [UO.GetMenuItems](UO-Topic-menus-context-menus#uo-getmenuitems)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Читає пункти відкритого старого серверного меню.


<a id="api-uo-getmenuitemsex"></a>
### [UO.GetMenuItemsEx](UO-Topic-menus-context-menus#uo-getmenuitemsex)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Читає пункти відкритого старого серверного меню.


<a id="api-uo-gumpautocheckbox"></a>
### [UO.GumpAutoCheckBox](UO-Topic-gumps#uo-gumpautocheckbox)

[Вікна Gump](UO-Topic-gumps)

Одноразово задає значення елемента у першому відповідному серверному гампі; якщо елемент ще немає, зберігає очікування.


<a id="api-uo-gumpautoradiobutton"></a>
### [UO.GumpAutoRadiobutton](UO-Topic-gumps#uo-gumpautoradiobutton)

[Вікна Gump](UO-Topic-gumps)

Одноразово задає значення елемента у першому відповідному серверному гампі; якщо елемент ще немає, зберігає очікування.


<a id="api-uo-gumpexists"></a>
### [UO.GumpExists](UO-Topic-gumps#uo-gumpexists)

[Вікна Gump](UO-Topic-gumps)

Перевіряє наявність серверного гампа по одному селектору або точній парі serial/GumpID.


<a id="api-uo-gumpobject"></a>
### [UO.GumpObject](UO-Topic-gumps#uo-gumpobject)

[Вікна Gump](UO-Topic-gumps)

Вибір існуючого серверного gump для подальших звернень.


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

Перевіряє, чи є хоча б один активний серверний гамп.


<a id="api-uo-isgumpcanbeclosed"></a>
### [UO.IsGumpCanBeClosed](UO-Topic-gumps#uo-isgumpcanbeclosed)

[Вікна Gump](UO-Topic-gumps)

Перевіряє, чи локальне закриття серверного гампу дозволено правою кнопкою.


<a id="api-uo-lastgump"></a>
### [UO.LastGump](UO-Topic-gumps#uo-lastgump)

[Вікна Gump](UO-Topic-gumps)

Читає поле вибраного серверного гампа. Використовує вікно, яке вибрано цим скриптом, або останній елемент поточного списку.


<a id="api-uo-menuhookpresent"></a>
### [UO.MenuHookPresent](UO-Topic-menus-context-menus#uo-menuhookpresent)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Читає наявність зареєстрованих menu hooks.


<a id="api-uo-menupresent"></a>
### [UO.MenuPresent](UO-Topic-menus-context-menus#uo-menupresent)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

MenuPresent прямо викликає WaitingMenu.


<a id="api-uo-numgumpbutton"></a>
### [UO.NumGumpButton](UO-Topic-gumps#uo-numgumpbutton)

[Вікна Gump](UO-Topic-gumps)

Активує існуючу кнопку серверного гампа по строгому індексу вікна та точному ButtonID.


<a id="api-uo-numgumpcheckbox"></a>
### [UO.NumGumpCheckBox](UO-Topic-gumps#uo-numgumpcheckbox)

[Вікна Gump](UO-Topic-gumps)

Встановлює стан прапорця у серверному гампі за індексом.


<a id="api-uo-numgumpradiobutton"></a>
### [UO.NumGumpRadiobutton](UO-Topic-gumps#uo-numgumpradiobutton)

[Вікна Gump](UO-Topic-gumps)

Встановлює стан радіокнопки у серверному гампі за індексом.


<a id="api-uo-reqvirtuesgump"></a>
### [UO.ReqVirtuesGump](UO-Topic-quests-virtues#uo-reqvirtuesgump)

[Завдання та чесноти](UO-Topic-quests-virtues)

Запрошує вікно чеснот персонажа.


<a id="api-uo-selectgump"></a>
### [UO.SelectGump](UO-Topic-gumps#uo-selectgump)

[Вікна Gump](UO-Topic-gumps)

Вибір існуючого серверного gump для подальших звернень.


<a id="api-uo-sendgumpselect"></a>
### [UO.SendGumpSelect](UO-Topic-gumps#uo-sendgumpselect)

[Вікна Gump](UO-Topic-gumps)

Надсилає ButtonID для вибраного серверного гампа.


<a id="api-uo-setgump"></a>
### [UO.SetGump](UO-Topic-gumps#uo-setgump)

[Вікна Gump](UO-Topic-gumps)

Змінює поле серверного gump.


<a id="api-uo-waitgump"></a>
### [UO.WaitGump](UO-Topic-gumps#uo-waitgump)

[Вікна Gump](UO-Topic-gumps)

Реєструє послідовність одноразових відповідей кнопки. Скрипт продовжує роботу одразу; відсутність вікна не викликає 30-секундну затримку.


<a id="api-uo-waitgumpcheck"></a>
### [UO.WaitGumpCheck](UO-Topic-gumps#uo-waitgumpcheck)

[Вікна Gump](UO-Topic-gumps)

Змінює до трьох полів checkbox у поточного gump.


<a id="api-uo-waitgumpentry"></a>
### [UO.WaitGumpEntry](UO-Topic-gumps#uo-waitgumpentry)

[Вікна Gump](UO-Topic-gumps)

Змінює до трьох полів текстовогоцентру у поточного gump.


<a id="api-uo-waitingformenu"></a>
### [UO.WaitingForMenu](UO-Topic-menus-context-menus#uo-waitingformenu)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Обмежено чекає необхідну кількість появи server menu.


<a id="api-uo-waitingmenu"></a>
### [UO.WaitingMenu](UO-Topic-menus-context-menus#uo-waitingmenu)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Читає _world.ServerMenus.Snapshot().Length != 0.


<a id="api-uo-waitmenu"></a>
### [UO.WaitMenu](UO-Topic-menus-context-menus#uo-waitmenu)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Реєструє три одноразові menu hooks.
