[Українська](Runtime-API-Alphabetical-Index) · [Русский](RU-Runtime-API-Alphabetical-Index) · [English](EN-Runtime-API-Alphabetical-Index) · [Deutsch](DE-Runtime-API-Alphabetical-Index) · [Français](FR-Runtime-API-Alphabetical-Index) · [Italiano](IT-Runtime-API-Alphabetical-Index) · [Español](ES-Runtime-API-Alphabetical-Index) · [繁體中文](ZH-TW-Runtime-API-Alphabetical-Index) · [日本語](JA-Runtime-API-Alphabetical-Index) · [한국어](KO-Runtime-API-Alphabetical-Index)

# Игровой API UO: алфавитный указатель

[События игрового клиента](RU-CSharp-Events#uo-client-events)



[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Все зарегистрированные C#-имена представлены отдельными карточками. Регистр имени в C# значим; сигнатура и допустимые значения приведены в карточке.

[Когда использовать команды UO](RU-API-When-to-Use)

<!-- UO-ALPHABET-NAV -->
<!-- UO-PURPOSE-SUMMARIES -->

[A](#uo-letter-a) · [B](#uo-letter-b) · [C](#uo-letter-c) · [D](#uo-letter-d) · [E](#uo-letter-e) · [F](#uo-letter-f) · [G](#uo-letter-g) · [H](#uo-letter-h) · [I](#uo-letter-i) · [J](#uo-letter-j) · [K](#uo-letter-k) · [L](#uo-letter-l) · [M](#uo-letter-m) · [N](#uo-letter-n) · [O](#uo-letter-o) · [P](#uo-letter-p) · [Q](#uo-letter-q) · [R](#uo-letter-r) · [S](#uo-letter-s) · [T](#uo-letter-t) · [U](#uo-letter-u) · [V](#uo-letter-v) · [W](#uo-letter-w) · [X](#uo-letter-x) · [Y](#uo-letter-y) · [Z](#uo-letter-z)

<a name="uo-letter-a"></a>

## A

- [UO.ActivateHandle](RU-UO-Topic-client-ui#uo-activatehandle) — Передаёт Windows/SDL запрос поднять окно текущего клиента на передний план.
- [UO.AddChatUserIgnore](RU-UO-Topic-speech-chat#uo-addchatuserignore) — Добавляет имя отправителя в локальный список фильтрации сообщений журнала. Фильтр действует в этом клиенте и не отправляет запрос на сервер.
- [UO.AddDir](RU-UO-Topic-movement#uo-adddir) — Значение добавляется в список `AddDir` текущего состояния runtime.
- [UO.AddFigure](RU-UO-Topic-client-ui#uo-addfigure) — Добавляет локальную фигуру на карту мира ClassicUO и возвращает её идентификатор. Фигура хранится на стороне клиента, игровой сервер не уведомляется.
- [UO.AddFindList](RU-UO-Topic-search#uo-addfindlist) — Добавляет правило type/hue в именованный набор для UO.FindList. Набор позволяет повторно искать несколько видов предметов или тел mobiles и задавать приоритет типов порядком добавления.
- [UO.AddGate](RU-UO-Topic-magic#uo-addgate) — Значение добавляется в список `AddGate` текущего состояния runtime. В ClassicUO этот compatibility-list не вызывает игровое действие и не имеет документированного публичного getter для чтения.
- [UO.AddGumpIgnoreByID](RU-UO-Topic-gumps#uo-addgumpignorebyid) — Добавляет числовой ID gump в локальный список исключений, используемый `UO.GetGumpInfo`.
- [UO.AddGumpIgnoreBySerial](RU-UO-Topic-gumps#uo-addgumpignorebyserial) — Добавляет serial gump в локальный список исключений, используемый `UO.GetGumpInfo`.
- [UO.AddIgnoreList](RU-UO-Topic-search#uo-addignorelist) — Готовит именованный набор вещей, которые следует пропускать при поиске: например, не подбирать золото либо не выбирать вещи определённого цвета.
- [UO.AddJournalIgnore](RU-UO-Topic-journal#uo-addjournalignore) — Добавляет локальный текстовый фильтр для записей игрового журнала ClassicUO.
- [UO.AddObject](RU-UO-Topic-items#uo-addobject) — Сохраняет именованный serial объекта для последующего использования скриптами. Двухаргументная форма задаёт объект сразу; одноаргументная запускает выбор объекта курсором.
- [UO.AddRecall](RU-UO-Topic-magic#uo-addrecall) — Значение добавляется в список `AddRecall` текущего состояния runtime.
- [UO.AddStep](RU-UO-Topic-movement#uo-addstep) — Каждый вызов добавляет строковое представление аргумента в список `AddStep` текущего состояния runtime.
- [UO.AddToJournal](RU-UO-Topic-journal#uo-addtojournal) — Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.
- [UO.AddToSystemJournal](RU-UO-Topic-journal#uo-addtosystemjournal) — Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.
- [UO.AddToSystemJournalEx](RU-UO-Topic-journal#uo-addtosystemjournalex) — Выводит локальную строку в игровое окно и журнал с приближённым отображением заданного оформления. Полезно для различимых диагностических сообщений скрипта.
- [UO.AddType](RU-UO-Topic-items#uo-addtype) — Сохраняет понятное имя для графического типа предмета или тела mobile.
- [UO.AddUserStatic](RU-UO-Topic-world-geometry#uo-adduserstatic) — Добавляет запись пользовательского статика в локальное состояние скриптов.
- [UO.Alarm](RU-UO-Topic-sound-visual-environment#uo-alarm) — Печатает слово Alarm в локальный системный журнал ClassicUO. Используйте как заметку о наступившем условии в скрипте.
- [UO.Alive](RU-UO-Topic-character#uo-alive) — Проверяет наличие объекта без признака смерти.
- [UO.AllPrice](RU-UO-Topic-shops-vendors#uo-allprice) — Включает автоматический ввод цены после помещения предмета в инвентарь своего вендора.
- [UO.AlwaysRun](RU-UO-Topic-movement#uo-alwaysrun) — постоянный бег этого выполнения.
- [UO.ApiNameExists](RU-UO-Topic-diagnostics-introspection#uo-apinameexists) — Проверяет регистрацию имени вызываемой нативной функции.
- [UO.ApiParameterExists](RU-UO-Topic-diagnostics-introspection#uo-apiparameterexists) — Проверяет регистрацию значения runtime или именованного объекта.
- [UO.ApiSignatureExists](RU-UO-Topic-diagnostics-introspection#uo-apisignatureexists) — Проверяет регистрацию имени с заданным числом аргументов.
- [UO.Arm](RU-UO-Topic-character#uo-arm) — Восстанавливает ранее сохранённый именованный набор оружия и щита.
- [UO.Armor](RU-UO-Topic-character#uo-armor) — Читает поле сопротивления текущего персонажа: физическая броня/сопротивление.
- [UO.Attack](RU-UO-Topic-combat#uo-attack) — Направляет запрос атаки на конкретный serial. Подходит, когда цель уже выбрана пользователем или найдена другой командой; самостоятельного поиска по одежде/дистанции здесь нет.
- [UO.AttackNearest](RU-UO-Topic-combat#uo-attacknearest) — Выбирает одну подходящую боевую цель и передаёт её обработчику атаки.
- [UO.AutoBuy](RU-UO-Topic-shops-vendors#uo-autobuy) — Создаёт, обновляет или удаляет правило в списке default этого выполнения. Новое правило включено, но выключенный список автоматически не включается. Графический профиль не изменяется.
- [UO.AutoBuyDelay](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) — Без параметров читает; один параметр изменяет — задержка автоматической покупки.
- [UO.AutoBuyEnabled](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) — Без параметров читает; один параметр изменяет — автоматическая покупка.
- [UO.AutoBuyEx](RU-UO-Topic-shops-vendors#uo-autobuyex) — Создаёт, обновляет или удаляет правило в списке default этого выполнения. Новое правило включено, но выключенный список автоматически не включается. Графический профиль не изменяется.
- [UO.AutoBuyLists](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) — Без параметров читает; один параметр изменяет — списки правил покупки.
- [UO.AutoBuyRules](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) — Без параметров читает; один параметр изменяет — правила покупки.
- [UO.AutoCloseDoorDelayMs](RU-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) — Без параметров читает; один параметр изменяет — задержка закрытия двери.
- [UO.AutoCloseDoors](RU-UO-Topic-gameplay-settings#uo-autoclosedoors) — Без параметров читает; один параметр изменяет — закрытие дверей позади игрока.
- [UO.AutoloadFile](RU-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) — Без параметров читает; один параметр изменяет — выбор стартового файла.
- [UO.AutoLootBagSerial](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) — Без параметров читает; один параметр изменяет — сумка для добычи.
- [UO.AutoLootDelay](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) — Без параметров читает; один параметр изменяет — задержка сбора добычи.
- [UO.AutoLootEnabled](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) — Без параметров читает; один параметр изменяет — автоматический сбор добычи.
- [UO.AutoLootFromGround](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) — Без параметров читает; один параметр изменяет — сбор с земли.
- [UO.AutoLootLists](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) — Без параметров читает; один параметр изменяет — списки правил добычи.
- [UO.AutoLootRange](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) — Без параметров читает; один параметр изменяет — радиус сбора добычи.
- [UO.AutoLootRules](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) — Без параметров читает; один параметр изменяет — правила добычи.
- [UO.AutoMenu](RU-UO-Topic-menus-context-menus#uo-automenu) — При обновлении клиент ищет открытое меню с подстрокой `prompt` в заголовке и пункт с подстрокой `choice`, без учёта регистра.
- [UO.AutoNavigateAroundObstacles](RU-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) — Без параметров читает; один параметр изменяет — обход препятствий в командах Step.
- [UO.AutoSell](RU-UO-Topic-shops-vendors#uo-autosell) — Создаёт, обновляет или удаляет правило в списке default этого выполнения. Новое правило включено, но выключенный список автоматически не включается. Графический профиль не изменяется.
- [UO.AutoSellDelay](RU-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) — Без параметров читает; один параметр изменяет — задержка автоматической продажи.
- [UO.AutoSellEnabled](RU-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) — Без параметров читает; один параметр изменяет — автоматическая продажа.
- [UO.AutoSellLists](RU-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) — Без параметров читает; один параметр изменяет — списки правил продажи.
- [UO.AutoSellRules](RU-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) — Без параметров читает; один параметр изменяет — правила продажи.

<a name="uo-letter-b"></a>

## B

- [UO.Backpack](RU-UO-Topic-containers#uo-backpack) — Возвращает ID надетого рюкзака текущего персонажа.
- [UO.BandageSelf](RU-UO-Topic-combat#uo-bandageself) — Ставит персонажа в качестве UO.Wait-target и использует на себе бинт типа `0x0E21`, выбранный из рюкзака. Операция отправляется клиентом и выполняется сервером асинхронно.
- [UO.BookClearText](RU-UO-Topic-books#uo-bookcleartext) — Удаляет текст всех страниц открытой редактируемой книги, сохраняя заголовок и автора.
- [UO.BookGetPageText](RU-UO-Topic-books#uo-bookgetpagetext) — Читает текст одной страницы последней открытой книги.
- [UO.BookSetHeader](RU-UO-Topic-books#uo-booksetheader) — Задаёт заголовок и автора открытой редактируемой книги.
- [UO.BookSetPageText](RU-UO-Topic-books#uo-booksetpagetext) — Заменяет текст одной страницы открытой редактируемой книги.
- [UO.BookSetText](RU-UO-Topic-books#uo-booksettext) — Записывает текст с первой страницы открытой редактируемой книги.
- [UO.Bow](RU-UO-Topic-speech-chat#uo-bow) — Отправляет действие персонажа bow через GameActions.EmoteAction.
- [UO.Buy](RU-UO-Topic-shops-vendors#uo-buy) — Создаёт, обновляет или удаляет правило в списке default этого выполнения. Новое правило включено, но выключенный список автоматически не включается. Графический профиль не изменяется.

<a name="uo-letter-c"></a>

## C

- [UO.CalcDir](RU-UO-Topic-movement#uo-calcdir) — Вычисляет направление от одной мировой точки к другой. Персонаж при этом не передвигается.
- [UO.CallSub](RU-UO-Topic-scripts-runtime#uo-callsub) — Запускает C#-делегат, заранее зарегистрированный в текущем выполнении через RegisterRoutine(name, handler).
- [UO.CancelAllMenuHooks](RU-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) — Удаляет все зарегистрированные автоматические hooks старых серверных меню клиента.
- [UO.CancelGump](RU-UO-Topic-gumps#uo-cancelgump) — Закрывает выбранный серверный gump через совместимый резолвер CloseSimpleGump.
- [UO.CancelMenu](RU-UO-Topic-menus-context-menus#uo-cancelmenu) — Удаляет все зарегистрированные автоматические hooks старых серверных меню клиента.
- [UO.CancelMove](RU-UO-Topic-movement#uo-cancelmove) — Отключает разрешение дальнейшего движения скриптом через MoveOff.
- [UO.CancelTarget](RU-UO-Topic-targeting#uo-canceltarget) — Отменяет активный курсор и очищает подготовленные ответы на прицел.
- [UO.CancelTrade](RU-UO-Topic-trade#uo-canceltrade) — Отменяет выбранный обмен и закрывает его окно.
- [UO.CancelWaitTarget](RU-UO-Topic-targeting#uo-cancelwaittarget) — Очищает подготовленные ответы на прицел.
- [UO.CanChangeName](RU-UO-Topic-mobiles#uo-canchangename) — Проверяет известный клиенту признак возможности переименовать mobile.
- [UO.Cast](RU-UO-Topic-magic#uo-cast) — Запрашивает применение заклинания по названию.
- [UO.CastAbility](RU-UO-Topic-magic#uo-castability) — Переключает выбранную способность текущего оружия через UseAbility: повторный вызов уже выбранной способности снимает выбор.
- [UO.CastToObject](RU-UO-Topic-magic#uo-casttoobject) — Ставит ожидающую объектную цель и отправляет заклинание по имени или числовому ID.
- [UO.ChangeJournalLength](RU-UO-Topic-journal#uo-changejournallength) — Меняет предел сохраняемой истории журналов клиента.
- [UO.ChangeProfile](RU-UO-Topic-profiles-configuration#uo-changeprofile) — Меняет выбранный профиль следующего подключения самостоятельного клиента, когда сессия отключена.
- [UO.CharacterTitle](RU-UO-Topic-character#uo-charactertitle) — Читает титул персонажа.
- [UO.CharName](RU-UO-Topic-character#uo-charname) — Читает имя персонажа.
- [UO.CharPrint](RU-UO-Topic-client-ui#uo-charprint) — Создаёт видимую только вам надпись над загруженным объектом: например, пометку выбранной цели или предупреждение над своим персонажем. Это не речь персонажа и не сообщение внизу игрового окна.
- [UO.CharTitle](RU-UO-Topic-character#uo-chartitle) — Читает титул персонажа.
- [UO.CheckLag](RU-UO-Topic-client-connection#uo-checklag) — Проверяет, получен ли свежий ответ игрового сервера за отведённое время. Удобна перед продолжением скрипта после сетевой задержки.
- [UO.CheckLOS](RU-UO-Topic-world-geometry#uo-checklos) — Проверяет локальную проходимость линии между двумя точками карты через CheckPortableLineOfSight.
- [UO.CircleTrans](RU-UO-Topic-client-ui#uo-circletrans) — Читает или меняет настройку круга прозрачности активного профиля.
- [UO.ClearBadLocationList](RU-UO-Topic-search#uo-clearbadlocationlist) — Удаляет все пары, сохранённые SetBadLocation.
- [UO.ClearBadObjectList](RU-UO-Topic-search#uo-clearbadobjectlist) — Удаляет все правила type/hue/radius, добавленные SetBadObject в текущем runtime.
- [UO.ClearChatUserIgnore](RU-UO-Topic-speech-chat#uo-clearchatuserignore) — Удаляет все регистронезависимые фильтры имён отправителей JournalManager.
- [UO.ClearClassMask](RU-UO-Topic-combat#uo-clearclassmask) — Удаляет одно пользовательское правило экипировки либо все правила текущего скриптового runtime. Полезно перед перенастройкой наборов или отключением временного приоритета.
- [UO.ClearContextMenu](RU-UO-Topic-menus-context-menus#uo-clearcontextmenu) — Удаляет текущую локальную модель контекстного меню.
- [UO.ClearFigures](RU-UO-Topic-client-ui#uo-clearfigures) — Удаляет все пользовательские фигуры карты и их записи runtime.
- [UO.ClearFindList](RU-UO-Topic-search#uo-clearfindlist) — Удаляет определения одного именованного набора поиска или всех наборов AddFindList текущего runtime. Используется перед повторной настройкой фильтров, чтобы правила не накапливались.
- [UO.ClearGumpsIgnore](RU-UO-Topic-gumps#uo-cleargumpsignore) — Очищает оба набора игнорируемых gump ID и gump serial runtime.
- [UO.ClearIgnoreList](RU-UO-Topic-search#uo-clearignorelist) — Сбрасывает исключения поиска. С именем — только один набор type/hue.
- [UO.ClearInfoWindow](RU-UO-Topic-client-ui#uo-clearinfowindow) — Очищает строки клиентского текстового окна.
- [UO.ClearJournal](RU-UO-Topic-journal#uo-clearjournal) — Удаляет строки из общего локального журнала.
- [UO.ClearJournalIgnore](RU-UO-Topic-journal#uo-clearjournalignore) — Удаляет все текстовые фильтры JournalManager.
- [UO.ClearShopList](RU-UO-Topic-shops-vendors#uo-clearshoplist) — Очищает правила покупки/продажи этого владельца и отключает обе автоматизации. Определения списков и правила добычи остаются. Уже отправленный серверу запрос не отменяется.
- [UO.ClearSystemJournal](RU-UO-Topic-journal#uo-clearsystemjournal) — Удаляет строки с именем автора System.
- [UO.ClearUserStatics](RU-UO-Topic-world-geometry#uo-clearuserstatics) — Удаляет все пользовательские static записи runtime и локальные статические объекты менеджера.
- [UO.Click](RU-UO-Topic-mouse-keyboard#uo-click) — Отправляет одиночный щелчок по объекту через GameActions.SingleClick.
- [UO.ClickOnObject](RU-UO-Topic-items#uo-clickonobject) — Отправляет одиночный щелчок по объекту через GameActions.SingleClick.
- [UO.ClientHide](RU-UO-Topic-client-ui#uo-clienthide) — Скрывает по serial загруженный предмет или другого персонажа только в отображении ClassicUO, включая контейнеры, paperdoll и надетые вещи.
- [UO.ClientInfo](RU-UO-Topic-diagnostics-introspection#uo-clientinfo) — Читает краткие сведения о запущенном клиенте.
- [UO.ClientMarkChar](RU-UO-Topic-client-ui#uo-clientmarkchar) — Обновляет клиентские метки LastTarget и/или LastAttack.
- [UO.ClientPath](RU-UO-Topic-profiles-configuration#uo-clientpath) — Возвращает каталог установки/исполняемых файлов клиента.
- [UO.ClientPrint](RU-UO-Topic-client-ui#uo-clientprint) — Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.
- [UO.ClientPrintEx](RU-UO-Topic-client-ui#uo-clientprintex) — Создаёт видимую только вам надпись над загруженным объектом: например, пометку выбранной цели или предупреждение над своим персонажем. Это не речь персонажа и не сообщение внизу игрового окна.
- [UO.ClientProfilePath](RU-UO-Topic-profiles-configuration#uo-clientprofilepath) — Возвращает текущий каталог профиля клиента.
- [UO.ClientRequestObjectTarget](RU-UO-Topic-targeting#uo-clientrequestobjecttarget) — Открывает локальный прицел для ручного выбора предмета или персонажа.
- [UO.ClientRequestTileTarget](RU-UO-Topic-targeting#uo-clientrequesttiletarget) — Открывает локальный прицел для ручного выбора точки/тайла или объекта.
- [UO.ClientTargetResponse](RU-UO-Topic-targeting#uo-clienttargetresponse) — Копирует результат последнего локального ClientRequest* в массив.
- [UO.ClientTargetResponsePresent](RU-UO-Topic-targeting#uo-clienttargetresponsepresent) — Проверяет, получен ли ответ на последний локальный запрос выбора.
- [UO.CloseClientGump](RU-UO-Topic-gumps#uo-closeclientgump) — Удаляет локальные серверные gump, чей ServerSerial совпадает с переданным ID.
- [UO.CloseClientUIWindow](RU-UO-Topic-client-ui#uo-closeclientuiwindow) — Закрывает локальное окно клиента заданного вида для конкретного объекта.
- [UO.CloseHandle](RU-UO-Topic-client-ui#uo-closehandle) — Запрашивает выход текущего приложения клиента через Client.Game.Exit.
- [UO.CloseMenu](RU-UO-Topic-menus-context-menus#uo-closemenu) — Отменяет все активные старые серверные меню через CancelForBadNewbie.
- [UO.CloseSimpleGump](RU-UO-Topic-client-ui#uo-closesimplegump) — Локально закрывает разрешённый к закрытию серверный гамп по строгому индексу.
- [UO.CloseUO](RU-UO-Topic-client-connection#uo-closeuo) — Запрашивает выход текущего приложения клиента через Client.Game.Exit.
- [UO.ColdResist](RU-UO-Topic-character#uo-coldresist) — Читает поле сопротивления текущего персонажа: холод.
- [UO.ColorPrint](RU-UO-Topic-client-ui#uo-colorprint) — Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.
- [UO.CommandPrefix](RU-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) — Без параметров читает; один параметр изменяет — префикс команд чата.
- [UO.ConColor](RU-UO-Topic-client-ui#uo-concolor) — Задаёт UO hue для последующих системных сообщений данного скриптового runtime.
- [UO.ConfirmTrade](RU-UO-Topic-trade#uo-confirmtrade) — Устанавливает собственный флажок согласия в выбранном обмене.
- [UO.Connect](RU-UO-Topic-client-connection#uo-connect) — Запрашивает подключение или переподключение текущей клиентской сессии.
- [UO.Connected](RU-UO-Topic-client-connection#uo-connected) — Проверяет, находится ли текущий сеанс в игровом мире и открыто ли его игровое соединение. Используйте перед действием персонажа или при ожидании входа.
- [UO.ConnectedTime](RU-UO-Topic-client-connection#uo-connectedtime) — Возвращает календарную отметку последнего успешного входа персонажа в мир. Помогает понять, изменилось ли подключение за время ожидания или паузы, прежде чем продолжать прежнюю задачу.
- [UO.ConsoleEntryReply](RU-UO-Topic-menus-context-menus#uo-consoleentryreply) — Отвечает текстом на активный серверный prompt через MessageManager.SendServerPromptResponse.
- [UO.ConsoleEntryUnicodeReply](RU-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) — Отвечает текстом на активный серверный prompt через MessageManager.SendServerPromptResponse.
- [UO.ConsolePrint](RU-UO-Topic-client-ui#uo-consoleprint) — Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.
- [UO.ContainerOf](RU-UO-Topic-containers#uo-containerof) — Читает непосредственного родителя предмета.
- [UO.ContainerOff](RU-UO-Topic-containers#uo-containeroff) — Сбрасывает назначенный получающий контейнер runtime.
- [UO.ConvertIntegerToFlags](RU-UO-Topic-world-geometry#uo-convertintegertoflags) — Разбирает числовую маску tile flags в массив имён перечисления TileFlag.
- [UO.Count](RU-UO-Topic-search#uo-count) — Выполняет поиск и суммирует единицы найденных предметов.
- [UO.CountEx](RU-UO-Topic-search#uo-countex) — Возвращает количество единиц предметов непосредственно в контейнере; вложенные сумки не обходит.
- [UO.CountGround](RU-UO-Topic-search#uo-countground) — Выполняет поиск и суммирует единицы найденных предметов.

<a name="uo-letter-d"></a>

## D

- [UO.Date](RU-UO-Topic-scripts-runtime#uo-date) — Читает местную календарную дату компьютера числом YYMMDD. Удобна для названия дневной серии действий или обнаружения смены даты.
- [UO.Dead](RU-UO-Topic-character#uo-dead) — Проверяет смерть персонажа.
- [UO.DeleteFindList](RU-UO-Topic-search#uo-deletefindlist) — Удаляет все определения, совпадающие с указанным префиксом list, list/type или list/type/color. Позволяет убрать один вид предметов или конкретный hue, сохранив остальные правила набора.
- [UO.DeleteIgnoreList](RU-UO-Topic-search#uo-deleteignorelist) — Удаляет весь именованный фильтр либо выбранные правила внутри него. Используйте, когда определённый type или hue снова нужно допускать к поиску, сохранив остальные исключения.
- [UO.DeleteJournal](RU-UO-Topic-journal#uo-deletejournal) — Удаляет строки из общего локального журнала.
- [UO.DeleteObject](RU-UO-Topic-items#uo-deleteobject) — Удаляет сохранённое имя объекта из таблицы runtime.
- [UO.Dex](RU-UO-Topic-character#uo-dex) — Читает текущую ловкость (Dexterity, DEX) персонажа.
- [UO.Dexterity](RU-UO-Topic-character#uo-dexterity) — Читает текущую ловкость (Dexterity, DEX) персонажа.
- [UO.Dir](RU-UO-Topic-movement#uo-dir) — Читает направление персонажа из модели клиента.
- [UO.Direction](RU-UO-Topic-movement#uo-direction) — Читает направление персонажа из модели клиента.
- [UO.Disarm](RU-UO-Topic-character#uo-disarm) — Снимает оружие и щит из рук: слои 1 и 2. Одежду не затрагивает.
- [UO.Disconnect](RU-UO-Topic-client-connection#uo-disconnect) — Отключает текущий или устанавливаемый транспорт клиента и готовит скрипты к переподключению.
- [UO.DisconnectedTime](RU-UO-Topic-client-connection#uo-disconnectedtime) — Возвращает календарную отметку последней потери игрового подключения. Нужна для диагностики обрыва и оценки длительности завершённого подключения, а не для определения числа попыток входа.
- [UO.Dismount](RU-UO-Topic-character#uo-dismount) — Mount и Dismount отправляют протокольный запрос использования объекта без ручного двойного клика и без превращения действия в атаку в war mode.
- [UO.Dist](RU-UO-Topic-world-geometry#uo-dist) — Вычисляет расстояние в клетках между двумя мировыми точками: наибольшую из абсолютных разностей X и Y.
- [UO.Drag](RU-UO-Topic-items#uo-drag) — Поднимает конкретный предмет на курсор; отдельная четырёхаргументная форма перетаскивает мышь в окне Windows.
- [UO.DragItem](RU-UO-Topic-items#uo-dragitem) — Поднимает конкретный предмет и запоминает его для DropItem этого runtime.
- [UO.Dress](RU-UO-Topic-character#uo-dress) — Восстанавливает ранее сохранённый именованный набор одежды.
- [UO.DressSavedSet](RU-UO-Topic-character#uo-dresssavedset) — Восстанавливает набор одежды, сохранённый вызовом UO.SetDress() без имени.
- [UO.DressSpeed](RU-UO-Topic-character#uo-dressspeed) — Читает или задаёт паузу между операциями одевания/раздевания в текущем runtime. Помогает не отправлять серию действий слишком быстро для правил сервера.
- [UO.Drop](RU-UO-Topic-items#uo-drop) — Выполняет полный перенос указанного предмета, по умолчанию на землю под персонажем.
- [UO.DropCheckCoord](RU-UO-Topic-items#uo-dropcheckcoord) — Читает или меняет проверку дальности координат при сбросе предметов на землю.
- [UO.DropDelay](RU-UO-Topic-items#uo-dropdelay) — Читает или меняет задержку GrabDelay runtime, используемую переносами предметов.
- [UO.DropHere](RU-UO-Topic-items#uo-drophere) — Переносит весь указанный предмет/стек на землю в текущую точку персонажа.
- [UO.DropItem](RU-UO-Topic-items#uo-dropitem) — Сбрасывает предмет, ранее успешно взятый Drag/DragItem в том же runtime.
- [UO.Dump](RU-UO-Topic-diagnostics-introspection#uo-dump) — Печатает диагностический снимок известного клиенту объекта.
- [UO.Dye](RU-UO-Topic-items#uo-dye) — Использует переданный предмет окраски; при втором аргументе заранее ставит объектную UO.Wait-target.

<a name="uo-letter-e"></a>

## E

- [UO.EasyObject](RU-UO-Topic-items#uo-easyobject) — Сохраняет имя объекта без интерактивного запроса target.
- [UO.EmoteAction](RU-UO-Topic-speech-chat#uo-emoteaction) — Отправляет строковое имя действия/анимации персонажа в GameActions.EmoteAction.
- [UO.EmptyContainer](RU-UO-Topic-items#uo-emptycontainer) — Переносит всё прямое содержимое сундука, сумки или трупа в заданный контейнер.
- [UO.EnergyResist](RU-UO-Topic-character#uo-energyresist) — Читает поле сопротивления текущего персонажа: энергия.
- [UO.Equip](RU-UO-Topic-character#uo-equip) — Надевает выбранный предмет на указанный слой своего персонажа.
- [UO.EquipDressSet](RU-UO-Topic-character#uo-equipdressset) — Альтернативное имя DressSavedSet: восстанавливает тот же безымянный набор одежды.
- [UO.EquipItems](RU-UO-Topic-character#uo-equipitems) — Надевает один предмет или массив предметов. Слой каждой вещи определяется по её wearable-данным, поэтому вещь можно надеть из рюкзака.
- [UO.EquipLastWeapon](RU-UO-Topic-character#uo-equiplastweapon) — Запрашивает повторное экипирование последних сохранённых предметов правой и левой руки.
- [UO.EquipT](RU-UO-Topic-character#uo-equipt) — Находит предмет в рюкзаке по графическому типу и запрашивает его экипировку на выбранный слой.
- [UO.Equipt](RU-UO-Topic-character#uo-equipt-integer) — Запрашивает экипировку по числовому слою и типу предмета. Возвращает, принял ли клиент запрос.
- [UO.EUO2ID](RU-UO-Topic-conversion-compatibility#uo-euo2id) — Декодирует буквенную запись EasyUO по основанию 26 с A=0.
- [UO.EUO2Inj](RU-UO-Topic-conversion-compatibility#uo-euo2inj) — Декодирует буквенную запись EasyUO по основанию 26 с A=0.
- [UO.EUO2Type](RU-UO-Topic-conversion-compatibility#uo-euo2type) — Декодирует буквенную запись EasyUO по основанию 26 с A=0.
- [UO.Exec](RU-UO-Topic-scripts-runtime#uo-exec) — Выполняет текстовую игровую команду либо запускает зарегистрированный C#-делегат или загруженный C#-файл.
- [UO.Exists](RU-UO-Topic-items#uo-exists) — Проверяет наличие не удалённого объекта в локальном мире клиента.
- [UO.ExtChangeProfile](RU-UO-Topic-profiles-configuration#uo-extchangeprofile) — Меняет выбранный профиль следующего подключения самостоятельного клиента, когда сессия отключена.
- [UO.ExtendedInfo](RU-UO-Topic-diagnostics-introspection#uo-extendedinfo) — Возвращает четыре поля текущей клиентской конфигурации соединения.

<a name="uo-letter-f"></a>

## F

- [UO.FillInfoWindow](RU-UO-Topic-client-ui#uo-fillinfowindow) — Добавляет одну строку в текстовое окно и показывает его.
- [UO.FillNewWindow](RU-UO-Topic-client-ui#uo-fillnewwindow) — Заменяет содержимое клиентского текстового окна переданным текстом и показывает окно.
- [UO.FilterSpeech](RU-UO-Topic-speech-chat#uo-filterspeech) — Включает или выключает клиентский фильтр речи.
- [UO.FilterWeather](RU-UO-Topic-sound-visual-environment#uo-filterweather) — Включает или выключает клиентский фильтр погоды.
- [UO.FindAnyType](RU-UO-Topic-search#uo-findanytype) — Находит ближайшего загруженного mobile с одним из заданных graphic тела.
- [UO.FindAtCoord](RU-UO-Topic-search#uo-findatcoord) — Ищет загруженные объекты мира на одной точной клетке X/Y текущей карты.
- [UO.FindByNotoriety](RU-UO-Topic-search#uo-findbynotoriety) — Находит ближайшего другого персонажа/NPC с одним из указанных статусов notoriety.
- [UO.FindCount](RU-UO-Topic-search#uo-findcount) — Читает количество единиц в указанной стопке, если передан ID. Форма без аргументов сохраняет отдельный смысл: число объектов последнего поиска.
- [UO.FindDistance](RU-UO-Topic-search#uo-finddistance) — Читает или изменяет горизонтальный радиус поиска по умолчанию.
- [UO.FindFullQuantity](RU-UO-Topic-search#uo-findfullquantity) — Читает общее количество единиц в снимке последнего поиска.
- [UO.FindItem](RU-UO-Topic-search#uo-finditem) — Читает serial первого результата последнего обычного поиска.
- [UO.FindList](RU-UO-Topic-search#uo-findlist) — Ищет загруженные предметы или mobiles по нескольким type/hue. Возвращает первый serial строкой и сохраняет весь упорядоченный результат для FindItem, FindCount и GetFoundItems.
- [UO.FindMan](RU-UO-Topic-search-Part-2#uo-findman) — Находит один serial по notoriety, расстоянию, высоте, телу и hue. Применяется для предварительного выбора цели без автоматической атаки.
- [UO.FindMobile](RU-UO-Topic-search-Part-2#uo-findmobile) — Находит одного ближайшего загруженного персонажа/существо по совместным строковым фильтрам. Самого игрока исключает.
- [UO.FindNotoriety](RU-UO-Topic-search-Part-2#uo-findnotoriety) — Ищет другого mobile по одному body/type и разрешённой notoriety.
- [UO.FindQuantity](RU-UO-Topic-search-Part-2#uo-findquantity) — Читает текущее количество в первом результате поиска.
- [UO.FindType](RU-UO-Topic-search-Part-2#uo-findtype) — Ищет среди уже загруженных клиентом предметов и персонажей.
- [UO.FindTypeEx](RU-UO-Topic-search-Part-2#uo-findtypeex) — Ищет одну графику и цвет в контейнере либо на земле и возвращает один найденный ID.
- [UO.FindTypesArrayEx](RU-UO-Topic-search-Part-2#uo-findtypesarrayex) — За один обход ищет разные графики, цвета и контейнеры и возвращает один найденный ID. Полный список читается через GetFoundItems.
- [UO.FindVertical](RU-UO-Topic-search-Part-2#uo-findvertical) — Читает или изменяет допустимую разницу высоты при поиске по умолчанию.
- [UO.FireResist](RU-UO-Topic-character#uo-fireresist) — Читает поле сопротивления текущего персонажа: огонь.
- [UO.Flying](RU-UO-Topic-character#uo-flying) — Проверяет, летит ли сейчас персонаж. Обычно это нужно для Gargoyle: например, перед запуском маршрута или перед запросом включения полёта.
- [UO.Follow](RU-UO-Topic-movement#uo-follow) — Включает фоновое следование за загруженным персонажем/NPC либо движение к точке X, Y, Z.
- [UO.FollowAccuracyZ](RU-API-UO-FollowAccuracyZ) — Читает или задаёт максимальную разницу высот Z для `Follow` по ID персонажа или моба.
- [UO.Followers](RU-UO-Topic-mobiles#uo-followers) — Помогает заранее решить, хватит ли персонажу места для следующего приручённого или призванного существа.
- [UO.FollowersMax](RU-UO-Topic-mobiles#uo-followersmax) — Помогает заранее решить, хватит ли персонажу места для следующего приручённого или призванного существа.
- [UO.FollowState](RU-API-UO-FollowState) — Читает состояние фонового маршрута `UO.Follow`, запущенного текущим экземпляром скрипта.
- [UO.FontColor](RU-UO-Topic-client-ui#uo-fontcolor) — Устанавливает hue последующих локальных UO.UOAMessage данного скрипта. Не меняет цвет речи персонажа, обычного UO.Print, InfoFindList или тему IDE.
- [UO.Forget](RU-UO-Topic-items#uo-forget) — Без сообщения удаляет сохранённое имя из runtime Objects.
- [UO.FoundedParamId](RU-UO-Topic-journal#uo-foundedparamid) — Возвращает номер совпавшей альтернативы поискового шаблона.
- [UO.Frozen](RU-UO-Topic-character#uo-frozen) — Проверяет известный клиенту флаг паралича персонажа.
- [UO.FunRunning](RU-UO-Topic-scripts-runtime#uo-funrunning) — Проверяет, выполняется ли зарегистрированный C#-callback с указанным именем. Результат 1 включает ручную паузу; завершённая либо отменяющаяся задача даёт 0.

<a name="uo-letter-g"></a>

## G

- [UO.GameServerIPString](RU-UO-Topic-client-connection#uo-gameserveripstring) — Читает настроенный адрес сервера из глобальных настроек клиента.
- [UO.GetAbilityID](RU-UO-Topic-combat#uo-getabilityid) — Разрешает имя способности оружия или числовую строку в ID каталога клиента.
- [UO.GetAbilityName](RU-UO-Topic-combat#uo-getabilityname) — Возвращает имя способности оружия по её ID каталога.
- [UO.GetActiveAbility](RU-UO-Topic-combat#uo-getactiveability) — Читает имя активированной боевой способности своего персонажа.
- [UO.GetAlive](RU-UO-Topic-character#uo-getalive) — Проверяет наличие объекта без признака смерти.
- [UO.GetAltName](RU-UO-Topic-items#uo-getaltname) — Читает известный клиенту титул персонажа: например, профессию или подпись после имени.
- [UO.GetArmor](RU-UO-Topic-character#uo-getarmor) — Читает поле сопротивления текущего персонажа: физическая броня/сопротивление.
- [UO.GetArrayLength](RU-UO-Topic-files-json-data#uo-getarraylength) — Считает непосредственные ячейки массива для ограниченного перебора и безопасного чтения индекса.
- [UO.GetARStatus](RU-UO-Topic-character#uo-getarstatus) — Читает флаг автоматического переподключения текущей менеджерской сессии или глобального клиента.
- [UO.GetAutoBuyDelay](RU-UO-Topic-shops-vendors#uo-getautobuydelay) — задержка автоматической покупки.
- [UO.GetAutoSellDelay](RU-UO-Topic-shops-vendors#uo-getautoselldelay) — задержка автоматической продажи.
- [UO.GetBuffBarInfo](RU-UO-Topic-buffs-effects#uo-getbuffbarinfo) — Возвращает снимок buff icons текущего персонажа.
- [UO.GetCharsListForShard](RU-UO-Topic-client-connection#uo-getcharslistforshard) — Возвращает известные клиенту имена персонажей текущего shard.
- [UO.GetCliloc](RU-UO-Topic-localization#uo-getcliloc) — Читает готовый текст свойств объекта из OPL. GetTooltip и GetCliloc являются синонимами.
- [UO.GetClilocByID](RU-UO-Topic-localization#uo-getclilocbyid) — Переводит шаблон cliloc из игровых файлов и подставляет переданные параметры.
- [UO.GetColdResist](RU-UO-Topic-character#uo-getcoldresist) — Читает поле сопротивления текущего персонажа: холод.
- [UO.GetColor](RU-UO-Topic-items#uo-getcolor) — Читает hue объекта и форматирует его как шестнадцатеричную строку.
- [UO.GetContent](RU-UO-Topic-containers#uo-getcontent) — Читает прямое содержимое контейнера или загруженные предметы на земле.
- [UO.GetContextMenu](RU-UO-Topic-menus-context-menus#uo-getcontextmenu) — Читает строки пунктов текущей модели контекстного меню.
- [UO.GetDead](RU-UO-Topic-character#uo-getdead) — Проверяет смерть персонажа.
- [UO.GetDex](RU-UO-Topic-character#uo-getdex) — Читает текущую ловкость (Dexterity, DEX) персонажа.
- [UO.GetDexterity](RU-UO-Topic-character#uo-getdexterity) — Читает текущую ловкость (Dexterity, DEX) персонажа.
- [UO.GetDir](RU-UO-Topic-movement#uo-getdir) — Читает направление персонажа из модели клиента.
- [UO.GetDirection](RU-UO-Topic-movement#uo-getdirection) — Читает направление персонажа из модели клиента.
- [UO.GetDistance](RU-UO-Topic-world-geometry#uo-getdistance) — Измеряет расстояние в клетках по максимуму разностей X/Y. Это геометрическая оценка без поиска пути.
- [UO.GetEasyUO](RU-UO-Topic-profiles-configuration#uo-geteasyuo) — Читает строку из пользовательского Windows registry EasyUO.
- [UO.GetEnergyResist](RU-UO-Topic-character#uo-getenergyresist) — Читает поле сопротивления текущего персонажа: энергия.
- [UO.GetEquipment](RU-UO-Topic-character-Part-2#uo-getequipment) — Читает список экипировки на ненулевых слоях объекта.
- [UO.GetFindedList](RU-UO-Topic-search-Part-2#uo-getfindedlist) — Создаёт копию списка ID последнего обычного поиска.
- [UO.GetFireResist](RU-UO-Topic-character-Part-2#uo-getfireresist) — Читает поле сопротивления текущего персонажа: огонь.
- [UO.GetFlags](RU-UO-Topic-items#uo-getflags) — Читает битовую маску Entity.Flags из локального известного объекта.
- [UO.GetFlying](RU-UO-Topic-character-Part-2#uo-getflying) — Проверяет, летит ли сейчас персонаж. Обычно это нужно для Gargoyle: например, перед запуском маршрута или перед запросом включения полёта.
- [UO.GetFollowers](RU-UO-Topic-mobiles#uo-getfollowers) — Помогает заранее решить, хватит ли персонажу места для следующего приручённого или призванного существа.
- [UO.GetFollowersMax](RU-UO-Topic-mobiles#uo-getfollowersmax) — Помогает заранее решить, хватит ли персонажу места для следующего приручённого или призванного существа.
- [UO.GetFoundedText](RU-UO-Topic-journal#uo-getfoundedtext) — Возвращает текст выбранной записи журнала.
- [UO.GetFoundedTextColor](RU-UO-Topic-journal#uo-getfoundedtextcolor) — Возвращает цвет выбранной записи журнала.
- [UO.GetFoundedTextID](RU-UO-Topic-journal#uo-getfoundedtextid) — Возвращает номер совпавшей альтернативы поискового шаблона.
- [UO.GetFoundedTextIndex](RU-UO-Topic-journal#uo-getfoundedtextindex) — Возвращает текущий индекс выбранной записи, если она ещё хранится в журнале.
- [UO.GetFoundedTextSerial](RU-UO-Topic-journal#uo-getfoundedtextserial) — Возвращает serial автора выбранной записи журнала.
- [UO.GetFoundedTextTimer](RU-UO-Topic-journal#uo-getfoundedtexttimer) — Возвращает миллисекундную метку времени выбранной записи журнала.
- [UO.GetFoundItems](RU-UO-Topic-search-Part-2#uo-getfounditems) — Создаёт копию списка ID последнего обычного поиска.
- [UO.GetFrozen](RU-UO-Topic-character-Part-2#uo-getfrozen) — Проверяет известный клиенту флаг паралича персонажа.
- [UO.GetGlobal](RU-UO-Topic-profiles-configuration#uo-getglobal) — Читает текстовое значение по ключу из общего хранилища скриптов и профилей.
- [UO.GetGlobalShared](RU-API-UO-GetGlobalShared) — Читает текстовое значение по ключу из общего хранилища скриптов и профилей.
- [UO.GetGold](RU-UO-Topic-character-Part-2#uo-getgold) — Читает количество золота из статуса текущего персонажа.
- [UO.GetGraphic](RU-UO-Topic-items#uo-getgraphic) — Читает graphic предмета или body персонажа и возвращает его в шестнадцатеричном тексте.
- [UO.GetGump](RU-UO-Topic-gumps#uo-getgump) — Читает одно поле выбранного серверного гампа. Позволяет явно задать селектор окна.
- [UO.GetGumpButtonsDescription](RU-UO-Topic-gumps#uo-getgumpbuttonsdescription) — Возвращает описания обычных кнопок серверного гампа.
- [UO.GetGumpCount](RU-UO-Topic-gumps#uo-getgumpcount) — Короткий вариант GetGumpsCount: число активных серверных гампов.
- [UO.GetGumpFullLines](RU-UO-Topic-gumps#uo-getgumpfulllines) — Возвращает описания всех живых элементов, в том числе вложенных серверного гампа.
- [UO.GetGumpID](RU-UO-Topic-gumps#uo-getgumpid) — Читает идентификатор типа окна GumpID по индексу серверного гампа.
- [UO.GetGumpInfo](RU-UO-Topic-gumps#uo-getgumpinfo) — Возвращает согласованный снимок идентификаторов и элементов одного серверного гампа.
- [UO.GetGumpsCount](RU-UO-Topic-gumps#uo-getgumpscount) — Возвращает число активных серверных гампов.
- [UO.GetGumpSerial](RU-UO-Topic-gumps#uo-getgumpserial) — Читает serial экземпляра/владельца окна по индексу серверного гампа.
- [UO.GetGumpShortLines](RU-UO-Topic-gumps#uo-getgumpshortlines) — Возвращает описания текстовых элементов и кнопок серверного гампа.
- [UO.GetGumpTextLines](RU-UO-Topic-gumps#uo-getgumptextlines) — Возвращает непустые тексты меток, HTML, полей ввода и подписей переключателей серверного гампа.
- [UO.GetHidden](RU-UO-Topic-character-Part-2#uo-gethidden) — Проверяет скрытность персонажа.
- [UO.GetHP](RU-UO-Topic-character-Part-2#uo-gethp) — Читает текущее здоровье из локальной модели.
- [UO.GetIgnoreList](RU-UO-Topic-search-Part-2#uo-getignorelist) — Показывает конкретные ID, добавленные в serial-фильтр через Ignore.
- [UO.GetInfo](RU-UO-Topic-diagnostics-introspection#uo-getinfo) — Возвращает имя персонажа только для точного селектора character.
- [UO.GetInt](RU-UO-Topic-character-Part-2#uo-getint) — Читает текущий интеллект (Intelligence, INT) персонажа.
- [UO.GetIntelligence](RU-UO-Topic-character-Part-2#uo-getintelligence) — Читает текущий интеллект (Intelligence, INT) персонажа.
- [UO.GetJournal](RU-UO-Topic-journal#uo-getjournal) — Читает текст строки по текущему индексу и выбирает эту запись для GetFoundedText/Line*.
- [UO.GetJournalColor](RU-UO-Topic-journal#uo-getjournalcolor) — Читает поле hue строки по текущему индексу, не меняя выбранную запись.
- [UO.GetJournalSerial](RU-UO-Topic-journal#uo-getjournalserial) — Читает поле serial строки по текущему индексу, не меняя выбранную запись.
- [UO.GetLandscapeTile](RU-UO-Topic-world-geometry#uo-getlandscapetile) — Читает землю одной клетки текущей карты.
- [UO.GetLandTileAt](RU-UO-Topic-world-geometry#uo-getlandtileat) — Возвращает расширенную запись земли выбранной клетки.
- [UO.GetLandTileData](RU-UO-Topic-world-geometry#uo-getlandtiledata) — Читает расширенную справочную запись земли из tiledata.
- [UO.GetLandTilesArray](RU-UO-Topic-world-geometry#uo-getlandtilesarray) — Ищет тайлы земли по graphic/type в прямоугольнике.
- [UO.GetLandTilesArrayEx](RU-UO-Topic-world-geometry#uo-getlandtilesarrayex) — Ищет тайлы земли по graphic/type в прямоугольнике.
- [UO.GetLastMenuItems](RU-UO-Topic-menus-context-menus#uo-getlastmenuitems) — Читает пункты уже открытого старого серверного меню.
- [UO.GetLayer](RU-UO-Topic-items#uo-getlayer) — Читает название слоя экипировки предмета.
- [UO.GetLayerCount](RU-UO-Topic-world-geometry#uo-getlayercount) — Считает записи неземельной геометрии в одной клетке.
- [UO.GetLife](RU-UO-Topic-character-Part-2#uo-getlife) — Читает текущее здоровье из локальной модели.
- [UO.GetLocked](RU-UO-Topic-items#uo-getlocked) — Проверяет паралич mobile.
- [UO.GetLuck](RU-UO-Topic-character-Part-2#uo-getluck) — Читает счётчик статуса своего персонажа: очки удачи.
- [UO.GetMana](RU-UO-Topic-character-Part-2#uo-getmana) — Читает текущую ману из локальной модели.
- [UO.GetMapCell](RU-UO-Topic-world-geometry#uo-getmapcell) — Читает graphic, высоту и флаги земли в одной клетке карты.
- [UO.GetMaxHP](RU-UO-Topic-character-Part-2#uo-getmaxhp) — Читает максимальное здоровье из локальной модели.
- [UO.GetMaxLife](RU-UO-Topic-character-Part-2#uo-getmaxlife) — Читает максимальное здоровье из локальной модели.
- [UO.GetMaxMana](RU-UO-Topic-character-Part-2#uo-getmaxmana) — Читает максимальную ману из локальной модели.
- [UO.GetMaxStam](RU-UO-Topic-character-Part-2#uo-getmaxstam) — Читает максимальную выносливость из локальной модели.
- [UO.GetMaxStamina](RU-UO-Topic-character-Part-2#uo-getmaxstamina) — Читает максимальную выносливость из локальной модели.
- [UO.GetMaxWeight](RU-UO-Topic-character-Part-2#uo-getmaxweight) — Читает счётчик статуса своего персонажа: максимальный вес в stones.
- [UO.GetMenuItems](RU-UO-Topic-menus-context-menus#uo-getmenuitems) — Читает пункты уже открытого старого серверного меню.
- [UO.GetMenuItemsEx](RU-UO-Topic-menus-context-menus#uo-getmenuitemsex) — Читает пункты уже открытого старого серверного меню.
- [UO.GetMobile](RU-UO-Topic-mobiles#uo-getmobile) — Собирает компактную запись свойств по одному ID.
- [UO.GetMobiles](RU-UO-Topic-mobiles#uo-getmobiles) — Получает массив ID подходящих загруженных персонажей/NPC. Нужен, когда скрипту надо проверить несколько целей, выбрать свою, посчитать окружение или добавить собственное условие перед действием.
- [UO.GetMultiAllParts](RU-UO-Topic-multis-houses#uo-getmultiallparts) — Читает записи компонент одного дома.
- [UO.GetMultiPartsAtPosition](RU-UO-Topic-multis-houses#uo-getmultipartsatposition) — Читает компоненты домов в указанной мировой клетке.
- [UO.GetMultis](RU-UO-Topic-multis-houses#uo-getmultis) — Список загруженных объектов, распознанных клиентом как дома/multi.
- [UO.GetName](RU-UO-Topic-items#uo-getname) — Читает известное клиенту имя предмета или персонажа.
- [UO.GetNextStepZ](RU-UO-Topic-world-geometry#uo-getnextstepz) — Вычисляет предполагаемую высоту следующего шага в указанном направлении.
- [UO.GetNotoriety](RU-UO-Topic-mobiles#uo-getnotoriety) — Читает репутацию персонажа из модели клиента.
- [UO.GetParalisa](RU-UO-Topic-character-Part-2#uo-getparalisa) — Проверяет известный клиенту флаг паралича персонажа.
- [UO.GetParalysed](RU-UO-Topic-character-Part-2#uo-getparalysed) — Проверяет известный клиенту флаг паралича персонажа.
- [UO.GetParalyzed](RU-UO-Topic-character-Part-2#uo-getparalyzed) — Проверяет известный клиенту флаг паралича персонажа.
- [UO.GetParent](RU-UO-Topic-containers#uo-getparent) — Читает непосредственного родителя предмета.
- [UO.GetPathArray](RU-UO-Topic-movement#uo-getpatharray) — Возвращает путь от текущего положения персонажа к X/Y без выполнения движения.
- [UO.GetPathArray3D](RU-UO-Topic-movement#uo-getpatharray3d) — Рассчитывает массив полного пути между двумя точками мира с контролем высоты и дополнительными фильтрами.
- [UO.GetPauseScriptOnDisconnectStatus](RU-UO-Topic-scripts-runtime#uo-getpausescriptondisconnectstatus) — Читает политику паузы при потере соединения для текущего C# выполнения (владельца).
- [UO.GetPetsCurrent](RU-UO-Topic-mobiles#uo-getpetscurrent) — Помогает заранее решить, хватит ли персонажу места для следующего приручённого или призванного существа.
- [UO.GetPetsMax](RU-UO-Topic-mobiles#uo-getpetsmax) — Помогает заранее решить, хватит ли персонажу места для следующего приручённого или призванного существа.
- [UO.GetPhysicalResist](RU-UO-Topic-character-Part-2#uo-getphysicalresist) — Читает поле сопротивления текущего персонажа: физическая броня/сопротивление.
- [UO.GetPing](RU-UO-Topic-client-connection#uo-getping) — Читает задержку ответа игрового сервера. Без аргумента использует последнее измерение; с тайм-аутом запрашивает свежий ответ.
- [UO.GetPlayerStatusText](RU-UO-Topic-character-Part-2#uo-getplayerstatustext) — Формирует короткий текст имени и здоровья объекта.
- [UO.GetPoisoned](RU-UO-Topic-character-Part-2#uo-getpoisoned) — Проверяет отравление персонажа.
- [UO.GetPoisonResist](RU-UO-Topic-character-Part-2#uo-getpoisonresist) — Читает поле сопротивления текущего персонажа: яд.
- [UO.GetPrice](RU-UO-Topic-shops-vendors#uo-getprice) — Читает известную клиенту Item.Price для serial предмета.
- [UO.GetProfile](RU-UO-Topic-profiles-configuration#uo-getprofile) — Читает публичное описание персонажа, которое сервер присылает для окна Profile. Полезно для чтения заметок или поиска текста в описании выбранного персонажа. Это не настройки профиля менеджера.
- [UO.GetQuantity](RU-UO-Topic-items#uo-getquantity) — Читает количество единиц в одном стеке предмета.
- [UO.GetQuestArrow](RU-UO-Topic-quests-virtues#uo-getquestarrow) — Читает положение серверной стрелки задания. Позволяет скрипту узнать, куда указывает полученная от сервера стрелка; команду Track она не читает.
- [UO.GetRace](RU-UO-Topic-character-Part-2#uo-getrace) — Читает расу персонажа из модели клиента.
- [UO.GetResist](RU-UO-Topic-character-Part-2#uo-getresist) — Читает одно сопротивление своего персонажа по числовому или строковому селектору.
- [UO.GetResistCold](RU-UO-Topic-character-Part-2#uo-getresistcold) — Читает поле сопротивления текущего персонажа: холод.
- [UO.GetResistEnergy](RU-UO-Topic-character-Part-2#uo-getresistenergy) — Читает поле сопротивления текущего персонажа: энергия.
- [UO.GetResistFire](RU-UO-Topic-character-Part-2#uo-getresistfire) — Читает поле сопротивления текущего персонажа: огонь.
- [UO.GetResistPhysical](RU-UO-Topic-character-Part-2#uo-getresistphysical) — Читает поле сопротивления текущего персонажа: физическая броня/сопротивление.
- [UO.GetResistPoison](RU-UO-Topic-character-Part-2#uo-getresistpoison) — Читает поле сопротивления текущего персонажа: яд.
- [UO.GetRun](RU-UO-Topic-movement#uo-getrun) — Проверяет флаг бега в последнем известном направлении mobile.
- [UO.GetRunMountTimer](RU-UO-Topic-movement#uo-getrunmounttimer) — Показывает настроенный интервал одного шага бега верхом в миллисекундах. Полезна для проверки режима, оценки времени и сохранения настройки перед временным замедлением.
- [UO.GetRunUnMountTimer](RU-UO-Topic-movement#uo-getrununmounttimer) — Показывает настроенный интервал одного шага бега пешком в миллисекундах. Полезна для проверки режима, оценки времени и сохранения настройки перед временным замедлением.
- [UO.GetScriptName](RU-UO-Topic-scripts-runtime#uo-getscriptname) — Читает отображаемое имя активного запуска.
- [UO.GetScriptPath](RU-UO-Topic-scripts-runtime#uo-getscriptpath) — Читает путь исходного файла активного запуска.
- [UO.GetScriptsCount](RU-UO-Topic-scripts-runtime#uo-getscriptscount) — Считает активные запуски в этом клиенте.
- [UO.GetScriptsList](RU-UO-Topic-scripts-runtime#uo-getscriptslist) — Возвращает текущие числовые индексы скриптов.
- [UO.GetScriptState](RU-UO-Topic-scripts-runtime#uo-getscriptstate) — Читает состояние выполнения по индексу.
- [UO.GetSerial](RU-UO-Topic-items#uo-getserial) — Разрешает имя объекта в его serial и форматирует serial как hex-строку.
- [UO.GetSex](RU-UO-Topic-character-Part-3#uo-getsex) — Читает код пола и расы из модели клиента.
- [UO.GetShopList](RU-UO-Topic-shops-vendors#uo-getshoplist) — Читает товары последнего активного предложения NPC-продавца. Позволяет проверить тип, количество и цену перед покупкой или продажей.
- [UO.GetSkillCap](RU-UO-Topic-skills#uo-getskillcap) — Читает предел навыка, полученный от сервера.
- [UO.GetSkillCurrentValue](RU-UO-Topic-skills#uo-getskillcurrentvalue) — Читает эффективное значение навыка с модификаторами.
- [UO.GetSkillLockState](RU-UO-Topic-skills#uo-getskilllockstate) — Читает локальный режим изменения навыка.
- [UO.GetSkillValue](RU-UO-Topic-skills#uo-getskillvalue) — Читает базовое значение навыка без модификаторов.
- [UO.GetStam](RU-UO-Topic-character-Part-3#uo-getstam) — Читает текущую выносливость из локальной модели.
- [UO.GetStamina](RU-UO-Topic-character-Part-3#uo-getstamina) — Читает текущую выносливость из локальной модели.
- [UO.GetStaticArt](RU-UO-Topic-world-geometry#uo-getstaticart) — Получает изображение одного Graphic из установленных файлов графики Ultima Online и возвращает его в памяти в формате BMP.
- [UO.GetStaticTileAt](RU-UO-Topic-world-geometry#uo-getstatictileat) — Возвращает расширенную запись одной записи над землёй выбранной клетки.
- [UO.GetStaticTileData](RU-UO-Topic-world-geometry#uo-getstatictiledata) — Читает расширенную справочную запись static graphic из tiledata.
- [UO.GetStaticTiles](RU-UO-Topic-world-geometry#uo-getstatictiles) — Читает записи над землёй в одной клетке текущей карты.
- [UO.GetStaticTilesArray](RU-UO-Topic-world-geometry#uo-getstatictilesarray) — Ищет записи Static/Multi/Item по graphic/type в прямоугольнике.
- [UO.GetStaticTilesArrayEx](RU-UO-Topic-world-geometry#uo-getstatictilesarrayex) — Ищет записи Static/Multi/Item по graphic/type в прямоугольнике.
- [UO.GetStatLockState](RU-UO-Topic-character-Part-3#uo-getstatlockstate) — Читает локальный режим изменения характеристики.
- [UO.GetStatus](RU-UO-Topic-character-Part-3#uo-getstatus) — Отправляет серверный запрос статуса указанного mobile.
- [UO.GetStr](RU-UO-Topic-character-Part-3#uo-getstr) — Читает текущую силу (Strength, Str) персонажа.
- [UO.GetStrength](RU-UO-Topic-character-Part-3#uo-getstrength) — Читает текущую силу (Strength, Str) персонажа.
- [UO.GetSurfaceZ](RU-UO-Topic-world-geometry#uo-getsurfacez) — Читает среднюю высоту поверхности земли в клетке.
- [UO.GetTileFlags](RU-UO-Topic-world-geometry#uo-gettileflags) — Читает битовую маску свойств graphic из записи tiledata.
- [UO.GetTileHeight](RU-UO-Topic-world-geometry#uo-gettileheight) — Читает высоту graphic из записи tiledata.
- [UO.GetTileLayer](RU-UO-Topic-world-geometry#uo-gettilelayer) — Читает номер слоя экипировки из записи tiledata.
- [UO.GetTileName](RU-UO-Topic-world-geometry#uo-gettilename) — Читает название graphic из записи tiledata.
- [UO.GetTileXYM](RU-UO-Topic-world-geometry#uo-gettilexym) — Читает совпавшие graphic ID из цепочки объектов клетки текущей загруженной игровой карты.
- [UO.GetTitle](RU-UO-Topic-character-Part-3#uo-gettitle) — Читает известный клиенту титул персонажа: например, профессию или подпись после имени.
- [UO.GetTooltip](RU-UO-Topic-items#uo-gettooltip) — Читает готовый текст свойств объекта из OPL. GetTooltip и GetCliloc являются синонимами.
- [UO.GetTooltipRec](RU-UO-Topic-items#uo-gettooltiprec) — Читает структурированные свойства: cliloc ID и параметры каждой записи OPL.
- [UO.GetTradeContainer](RU-UO-Topic-trade#uo-gettradecontainer) — Возвращает числовой serial одного из двух контейнеров обмена.
- [UO.GetTradeOpponent](RU-UO-Topic-trade#uo-gettradeopponent) — Возвращает числовой serial персонажа-партнёра.
- [UO.GetTradeOpponentName](RU-UO-Topic-trade#uo-gettradeopponentname) — Возвращает имя партнёра, полученное вместе с окном обмена.
- [UO.GetType](RU-UO-Topic-items#uo-gettype) — Читает числовой graphic предмета или body персонажа.
- [UO.GetUserCodepage](RU-UO-Topic-localization#uo-getusercodepage) — Возвращает Encoding.Default.CodePage без чтения настроек профиля.
- [UO.GetUserStatic](RU-UO-Topic-world-geometry#uo-getuserstatic) — Читает сохранённую пользовательскую static-запись.
- [UO.GetUserStatics](RU-UO-Topic-world-geometry#uo-getuserstatics) — Читает state.UserStatics.
- [UO.GetWalkMountTimer](RU-UO-Topic-movement#uo-getwalkmounttimer) — Показывает настроенный интервал одного шага ходьбы верхом в миллисекундах. Полезна для проверки режима, оценки времени и сохранения настройки перед временным замедлением.
- [UO.GetWalkUnmountTimer](RU-UO-Topic-movement#uo-getwalkunmounttimer) — Показывает настроенный интервал одного шага ходьбы пешком в миллисекундах. Полезна для проверки режима, оценки времени и сохранения настройки перед временным замедлением.
- [UO.GetWeaponAbilities](RU-UO-Topic-combat#uo-getweaponabilities) — Bridge читает Player.Abilities, применяет ((byte)value & 0x7F), сохраняет положительные ID в исходном порядке.
- [UO.GetWeight](RU-UO-Topic-character-Part-3#uo-getweight) — Читает счётчик статуса своего персонажа: текущий вес в stones.
- [UO.GetWord](RU-UO-Topic-files-json-data#uo-getword) — Получает отдельное слово или поле из текста. Пригодится для разбора координат, списка приоритетов или сохранённой настройки скрипта.
- [UO.GetWordCount](RU-UO-Topic-files-json-data#uo-getwordcount) — Считает непустые поля текста. Позволяет проверить число координат перед разбором и определить границы перебора списка.
- [UO.GetWorldCell](RU-UO-Topic-world-geometry#uo-getworldcell) — Читает расширенные записи земли, записей над землёй и загруженных мировых предметов в выбранной области.
- [UO.GetWorldItems](RU-UO-Topic-search-Part-2#uo-getworlditems) — Возвращает массив ID предметов мира либо выбранного контейнера.
- [UO.GetWorldNum](RU-UO-Topic-world-geometry#uo-getworldnum) — Читает номер текущей карты из модели клиента.
- [UO.GetWorldTilesArray](RU-UO-Topic-world-geometry#uo-getworldtilesarray) — Читает расширенные записи земли, записей над землёй и загруженных мировых предметов в выбранной области.
- [UO.GetX](RU-UO-Topic-world-geometry#uo-getx) — Читает поле X загруженного объекта или текущего персонажа.
- [UO.GetY](RU-UO-Topic-world-geometry#uo-gety) — Читает поле Y загруженного объекта или текущего персонажа.
- [UO.GetYellowBar](RU-UO-Topic-character-Part-3#uo-getyellowbar) — Проверяет флаг жёлтой полосы здоровья mobile.
- [UO.GetZ](RU-UO-Topic-world-geometry-Part-2#uo-getz) — Читает поле Z загруженного объекта или текущего персонажа.
- [UO.GListClear](RU-UO-Topic-profiles-configuration#uo-glistclear) — Очищает весь временный список перед новой серией действий.
- [UO.GListGet](RU-UO-Topic-profiles-configuration#uo-glistget) — Читает значение из временного списка по имени правила или счётчика.
- [UO.GListPosName](RU-UO-Topic-profiles-configuration#uo-glistposname) — Читает имя записи по её позиции для перебора правил.
- [UO.GListPosValue](RU-UO-Topic-profiles-configuration#uo-glistposvalue) — Читает значение записи по позиции, например graphic из заранее заполненного списка.
- [UO.GListSet](RU-UO-Topic-profiles-configuration#uo-glistset) — Записывает именованное значение во временный список: например, graphic правила лута или счётчик обработанных предметов.
- [UO.GListSize](RU-UO-Topic-profiles-configuration#uo-glistsize) — Считает именованные записи временного списка, чтобы проверить пустоту или ограничить перебор.
- [UO.GlobalChatActiveChannel](RU-UO-Topic-speech-chat#uo-globalchatactivechannel) — Читает ChatManager.CurrentChannelName.
- [UO.GlobalChatChannelsList](RU-UO-Topic-speech-chat#uo-globalchatchannelslist) — Bridge возвращает ChatManager.Channels.Keys.OrderBy(name => name).
- [UO.GlobalChatJoinChannel](RU-UO-Topic-speech-chat#uo-globalchatjoinchannel) — Запрашивает вход в канал глобального чата.
- [UO.GlobalChatLeaveChannel](RU-UO-Topic-speech-chat#uo-globalchatleavechannel) — Запрашивает выход из канала глобального чата.
- [UO.GlobalChatSendMsg](RU-UO-Topic-speech-chat#uo-globalchatsendmsg) — Отправляет сообщение в глобальный чат.
- [UO.Gold](RU-UO-Topic-character-Part-3#uo-gold) — Читает количество золота из статуса текущего персонажа.
- [UO.Grab](RU-UO-Topic-items#uo-grab) — Переносит предмет в заданный/приёмный контейнер, либо открывает выбор предмета.
- [UO.Ground](RU-UO-Topic-containers#uo-ground) — Возвращает специальное обозначение земли для параметра контейнера поиска или места назначения переноса.
- [UO.GumpAutoCheckBox](RU-UO-Topic-gumps#uo-gumpautocheckbox) — Однократно задаёт значение элемента в первом подходящем серверном гампе; если элемента ещё нет, сохраняет ожидание.
- [UO.GumpAutoRadiobutton](RU-UO-Topic-gumps#uo-gumpautoradiobutton) — Однократно задаёт значение элемента в первом подходящем серверном гампе; если элемента ещё нет, сохраняет ожидание.
- [UO.GumpAutoTextEntry](RU-UO-Topic-gumps#uo-gumpautotextentry) — Однократно задаёт значение элемента в первом подходящем серверном гампе; если элемента ещё нет, сохраняет ожидание.
- [UO.GumpExists](RU-UO-Topic-gumps#uo-gumpexists) — Проверяет наличие серверного гампа по одному селектору или точной паре serial/GumpID.
- [UO.GumpObject](RU-UO-Topic-gumps#uo-gumpobject) — Выбирает существующий серверный gump для последующих обращений.

<a name="uo-letter-h"></a>

## H

- [UO.Help](RU-UO-Topic-diagnostics-introspection#uo-help) — Показывает локальную подсказку о C# Scripts IDE.
- [UO.HelpRequest](RU-UO-Topic-client-ui#uo-helprequest) — Запрашивает серверное меню помощи.
- [UO.Hex2Int](RU-UO-Topic-conversion-compatibility#uo-hex2int) — Преобразует числовое значение или числовой текст в int.
- [UO.Hidden](RU-UO-Topic-character-Part-3#uo-hidden) — Проверяет скрытность персонажа.
- [UO.Hide](RU-UO-Topic-client-ui#uo-hide) — Hide скрывает загруженный объект локально и не использует Hiding.
- [UO.HighJournal](RU-UO-Topic-journal#uo-highjournal) — Возвращает максимальный доступный индекс журнала.
- [UO.HP](RU-UO-Topic-character-Part-3#uo-hp) — Читает текущее здоровье из локальной модели.
- [UO.HTTP_Body](RU-UO-Topic-http#uo-http_body) — Читает текст последнего HTTP-ответа этого скрипта.
- [UO.HTTP_Get](RU-UO-Topic-http#uo-http_get) — Загружает данные по HTTP/HTTPS. Подходит для чтения настроек со своего сервиса или получения файла; не управляет игровым подключением и не запускает загруженный код.
- [UO.HTTP_Header](RU-UO-Topic-http#uo-http_header) — Читает заголовки последнего HTTP-ответа этого скрипта: например, Content-Type, чтобы узнать заявленный формат данных. Это не тело ответа, не заголовки запроса и не числовой код HTTP.
- [UO.HTTP_Post](RU-UO-Topic-http#uo-http_post) — Отправляет текст своему HTTP-сервису методом POST и возвращает текст ответа.

<a name="uo-letter-i"></a>

## I

- [UO.Ignore](RU-UO-Topic-search-Part-2#uo-ignore) — Добавляет или удаляет serial в обычном списке игнорирования поиска.
- [UO.IgnoreDistanceCheck](RU-UO-Topic-gameplay-settings#uo-ignoredistancecheck) — Без параметров читает; один параметр изменяет — пропуск локальной проверки расстояния.
- [UO.IgnoreOff](RU-UO-Topic-search-Part-2#uo-ignoreoff) — Убирает один serial из обычного списка игнорирования.
- [UO.IgnoreReset](RU-UO-Topic-search-Part-2#uo-ignorereset) — Очищает обычный список игнорируемых serial.
- [UO.IgnoreStaminaCheck](RU-UO-Topic-gameplay-settings#uo-ignorestaminacheck) — Без параметров читает; один параметр изменяет — пропуск локального порога выносливости.
- [UO.Info](RU-UO-Topic-diagnostics-introspection#uo-info) — Показывает сведения о загруженном предмете или существе. Скрипту возвращает текст отчёта.
- [UO.InfoColor](RU-UO-Topic-diagnostics-introspection#uo-infocolor) — Показывает цвет предмета или персонажа. Чат без аргументов просит выбрать цель, а скрипт берёт последнюю цель.
- [UO.InfoFindList](RU-UO-Topic-search-Part-2#uo-infofindlist) — Показывает сохранённые записи списка поиска и их число.
- [UO.InfoGump](RU-UO-Topic-diagnostics-introspection#uo-infogump) — Показывает данные одного открытого игрового окна по ID или индексу. Без аргументов выбирает последнее.
- [UO.InfoGumps](RU-UO-Topic-diagnostics-introspection#uo-infogumps) — Показывает список открытых игровых окон.
- [UO.InfoTile](RU-UO-Topic-diagnostics-introspection#uo-infotile) — Показывает сведения о клетке карты. Скрипт без аргументов читает клетку под персонажем.
- [UO.Inj2EUO](RU-UO-Topic-conversion-compatibility#uo-inj2euo) — Кодирует 32-битное число serial буквами A..Z для EasyUO.
- [UO.InJournal](RU-UO-Topic-journal#uo-injournal) — Ищет сообщение в локальном журнале и сохраняет найденную запись с её полями.
- [UO.InJournalBetweenTimes](RU-UO-Topic-journal#uo-injournalbetweentimes) — Ищет строку между двумя метками времени выполнения и сохраняет самую новую подходящую запись.
- [UO.InParty](RU-UO-Topic-party#uo-inparty) — Проверяет наличие текущей группы по состоянию Party клиента.
- [UO.Int](RU-UO-Topic-character-Part-3#uo-int) — Читает текущий интеллект (Intelligence, INT) персонажа.
- [UO.Int2Hex](RU-UO-Topic-conversion-compatibility#uo-int2hex) — Форматирует int как hexadecimal serial-строку.
- [UO.Intelligence](RU-UO-Topic-character-Part-3#uo-intelligence) — Читает текущий интеллект (Intelligence, INT) персонажа.
- [UO.InviteToParty](RU-UO-Topic-party#uo-invitetoparty) — Запрашивает приглашение персонажа в группу.
- [UO.IsActiveSpellAbility](RU-UO-Topic-magic#uo-isactivespellability) — Проверяет, сообщил ли сервер об активном состоянии выбранной способности/заклинания.
- [UO.IsAlive](RU-UO-Topic-character-Part-3#uo-isalive) — Проверяет наличие объекта без признака смерти.
- [UO.IsContainer](RU-UO-Topic-containers#uo-iscontainer) — Проверяет флаг Container в tiledata графического типа загруженного предмета.
- [UO.IsDead](RU-UO-Topic-character-Part-3#uo-isdead) — Проверяет смерть персонажа.
- [UO.IsFemale](RU-UO-Topic-character-Part-3#uo-isfemale) — Проверяет признак женского пола mobile.
- [UO.IsFlying](RU-UO-Topic-character-Part-3#uo-isflying) — Проверяет, летит ли сейчас персонаж. Обычно это нужно для Gargoyle: например, перед запуском маршрута или перед запросом включения полёта.
- [UO.IsFrozen](RU-UO-Topic-character-Part-3#uo-isfrozen) — Проверяет известный клиенту флаг паралича персонажа.
- [UO.IsGump](RU-UO-Topic-gumps#uo-isgump) — Проверяет, есть ли хотя бы один активный серверный гамп.
- [UO.IsGumpCanBeClosed](RU-UO-Topic-gumps#uo-isgumpcanbeclosed) — Проверяет, разрешено ли локальное закрытие серверного гампа правой кнопкой.
- [UO.IsHidden](RU-UO-Topic-character-Part-3#uo-ishidden) — Проверяет скрытность персонажа.
- [UO.IsHouse](RU-UO-Topic-multis-houses#uo-ishouse) — Проверяет признак multi у загруженного объекта: дома, корабля или другой многотайловой конструкции.
- [UO.IsMineTile](RU-UO-Topic-world-geometry-Part-2#uo-isminetile) — Проверяет признаки клетки по локальным данным карты.
- [UO.IsMovable](RU-UO-Topic-items#uo-ismovable) — Проверяет локальные признаки переносимости известного предмета по правилам подбора Classic UO.
- [UO.IsMoving](RU-UO-Topic-movement#uo-ismoving) — Текущее перемещение персонажа по карте клиента.
- [UO.IsNPC](RU-UO-Topic-mobiles#uo-isnpc-explicit) — Проверяет, принадлежит ли указанный ID загруженному существу. Игроки тоже подходят.
- [UO.IsNpc](RU-UO-Topic-mobiles#uo-isnpc) — Проверяет, загружено ли существо, в том числе игрок. Без аргументов проверяет своего персонажа.
- [UO.IsObjectExists](RU-UO-Topic-items#uo-isobjectexists) — Проверяет наличие не удалённого объекта в локальном мире клиента.
- [UO.IsOnline](RU-UO-Topic-client-connection#uo-isonline) — Проверяет, находится ли текущий сеанс в игровом мире и открыто ли его игровое соединение. Используйте перед действием персонажа или при ожидании входа.
- [UO.IsParalysed](RU-UO-Topic-character-Part-3#uo-isparalysed) — Проверяет известный клиенту флаг паралича персонажа.
- [UO.IsParalyzed](RU-UO-Topic-character-Part-3#uo-isparalyzed) — Проверяет известный клиенту флаг паралича персонажа.
- [UO.IsPoisoned](RU-UO-Topic-character-Part-3#uo-ispoisoned) — Проверяет отравление персонажа.
- [UO.IsRunning](RU-UO-Topic-movement#uo-isrunning) — Проверяет флаг бега в последнем известном направлении mobile.
- [UO.IsTrade](RU-UO-Topic-trade#uo-istrade) — Проверяет наличие открытого окна безопасного обмена.
- [UO.IsTreeTile](RU-UO-Topic-world-geometry-Part-2#uo-istreetile) — Проверяет признаки клетки по локальным данным карты.
- [UO.IsWaitTargetActive](RU-UO-Topic-targeting#uo-iswaittargetactive) — Проверяет, остались ли подготовленные ответы в очереди target.
- [UO.IsWarMode](RU-UO-Topic-combat#uo-iswarmode) — Проверяет боевую стойку mobile.
- [UO.IsWaterTile](RU-UO-Topic-world-geometry-Part-2#uo-iswatertile) — Проверяет признаки клетки по локальным данным карты.
- [UO.IsWorldCellPassable](RU-UO-Topic-world-geometry-Part-2#uo-isworldcellpassable) — Проверяет один переход в соседнюю мировую клетку и возвращает флаг проходимости вместе с высотой.
- [UO.IsYellowHits](RU-UO-Topic-character-Part-3#uo-isyellowhits) — Проверяет флаг жёлтой полосы здоровья mobile.

<a name="uo-letter-j"></a>

## J

- [UO.Journal](RU-UO-Topic-journal#uo-journal) — Читает текст строки по текущему индексу и выбирает эту запись для GetFoundedText/Line*.
- [UO.JournalColor](RU-UO-Topic-journal#uo-journalcolor) — Читает поле hue строки по текущему индексу, не меняя выбранную запись.
- [UO.JournalSerial](RU-UO-Topic-journal#uo-journalserial) — Читает поле serial строки по текущему индексу, не меняя выбранную запись.
- [UO.JournalTimer](RU-UO-Topic-journal#uo-journaltimer) — Читает поле timestamp строки по текущему индексу, не меняя выбранную запись.

<a name="uo-letter-k"></a>

## K

- [UO.KeepGumpOpen](RU-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) — удержание игрового окна открытым.
- [UO.KeyPress](RU-UO-Topic-mouse-keyboard#uo-keypress) — Синтезирует одно или несколько нажатий virtual-key.

<a name="uo-letter-l"></a>

## L

- [UO.LastAttack](RU-UO-Topic-combat#uo-lastattack) — Читает serial последней цели атаки.
- [UO.LastContainer](RU-UO-Topic-containers#uo-lastcontainer) — Читает serial последнего контейнера.
- [UO.LastGump](RU-UO-Topic-gumps#uo-lastgump) — Читает одно поле выбранного серверного гампа. Использует выбранное этим скриптом окно или последний элемент текущего списка.
- [UO.LastJournalMessage](RU-UO-Topic-journal#uo-lastjournalmessage) — Читает текст самой новой записи локального журнала.
- [UO.LastMessage](RU-UO-Topic-journal#uo-lastmessage) — Читает текст самой новой записи локального журнала.
- [UO.LastObject](RU-UO-Topic-items#uo-lastobject) — Читает serial последнего использованного объекта.
- [UO.LastStatus](RU-UO-Topic-character-Part-3#uo-laststatus) — Возвращает serial последнего объекта, для которого клиент принял статус.
- [UO.LastStatusX](RU-UO-Topic-character-Part-3#uo-laststatusx) — Возвращает сохранённую координату X объекта последнего принятого статуса.
- [UO.LastStatusY](RU-UO-Topic-character-Part-3#uo-laststatusy) — Возвращает сохранённую координату Y объекта последнего принятого статуса.
- [UO.LastStepQUsedDoor](RU-UO-Topic-movement#uo-laststepquseddoor) — Читает либо вручную изменяет отметку попытки открытия двери последней командой StepQ.
- [UO.LastTarget](RU-UO-Topic-targeting#uo-lasttarget) — Читает serial последней сохранённой цели-объекта.
- [UO.LastTargetX](RU-UO-Topic-targeting#uo-lasttargetx) — Читает координату X, сохранённую при выборе последней цели.
- [UO.LastTargetY](RU-UO-Topic-targeting#uo-lasttargety) — Читает координату Y, сохранённую при выборе последней цели.
- [UO.LastTile](RU-UO-Topic-targeting#uo-lasttile) — Читает сохранённую последнюю tile-цель.
- [UO.Launch](RU-UO-Topic-scripts-runtime#uo-launch) — Запускает внешнюю программу или открывает документ через Windows.
- [UO.LClick](RU-UO-Topic-mouse-keyboard#uo-lclick) — Синтезирует одиночное нажатие мыши: левая кнопка.
- [UO.LDblClick](RU-UO-Topic-mouse-keyboard#uo-ldblclick) — Синтезирует двойное нажатие мыши: левая кнопка.
- [UO.Life](RU-UO-Topic-character-Part-3#uo-life) — Читает текущее здоровье из локальной модели.
- [UO.Light](RU-UO-Topic-sound-visual-environment#uo-light) — Локально задаёт общую освещённость клиента.
- [UO.LimitMove](RU-API-UO-LimitMove) — UO.LimitMove() возвращает максимальное расстояние до цели в клетках; UO.LimitMove(distance) меняет его и возвращает новое значение.
- [UO.LineCount](RU-UO-Topic-journal#uo-linecount) — Читает количество подходящих строк последнего поиска.
- [UO.LineID](RU-UO-Topic-journal#uo-lineid) — Возвращает числовой serial автора выбранной записи журнала.
- [UO.LineIndex](RU-UO-Topic-journal#uo-lineindex) — Возвращает текущий индекс выбранной записи, если она ещё хранится в журнале.
- [UO.LineMsgType](RU-UO-Topic-journal#uo-linemsgtype) — Возвращает тип сетевого сообщения выбранной записи журнала.
- [UO.LineName](RU-UO-Topic-journal#uo-linename) — Возвращает имя автора выбранной записи журнала.
- [UO.LineTextColor](RU-UO-Topic-journal#uo-linetextcolor) — Возвращает числовой цвет выбранной записи журнала.
- [UO.LineTextFont](RU-UO-Topic-journal#uo-linetextfont) — Возвращает шрифт выбранной записи журнала.
- [UO.LineTime](RU-UO-Topic-journal#uo-linetime) — Возвращает календарную метку времени выбранной записи журнала.
- [UO.LineType](RU-UO-Topic-journal#uo-linetype) — Возвращает категорию текста выбранной записи журнала.
- [UO.LoadHotkeys](RU-UO-Topic-profiles-configuration#uo-loadhotkeys) — Загружает сохранённые макросы и горячие клавиши.
- [UO.LOSOptions](RU-UO-Topic-world-geometry-Part-2#uo-losoptions) — Читает или сохраняет локальную маску параметров LOS runtime.
- [UO.LowJournal](RU-UO-Topic-journal#uo-lowjournal) — Возвращает минимальный доступный индекс журнала.
- [UO.Luck](RU-UO-Topic-character-Part-3#uo-luck) — Читает счётчик статуса своего персонажа: очки удачи.

<a name="uo-letter-m"></a>

## M

- [UO.MakeFakeItem](RU-UO-Topic-items#uo-makefakeitem) — Создаёт или изменяет только локальный предмет клиента.
- [UO.Mana](RU-UO-Topic-character-Part-3#uo-mana) — Читает текущую ману из локальной модели.
- [UO.MassMove](RU-UO-Topic-items#uo-massmove) — Включает одноразовый массовый перенос предметов выбранного типа.
- [UO.MassPriceMove](RU-UO-Topic-shops-vendors#uo-masspricemove) — Включает массовый перенос предметов одного TYPE с автоматическим назначением цены в инвентаре своего вендора.
- [UO.MaxHP](RU-UO-Topic-character-Part-3#uo-maxhp) — Читает максимальное здоровье из локальной модели.
- [UO.MaxLife](RU-UO-Topic-character-Part-3#uo-maxlife) — Читает максимальное здоровье из локальной модели.
- [UO.MaxMana](RU-UO-Topic-character-Part-3#uo-maxmana) — Читает максимальную ману из локальной модели.
- [UO.MaxStam](RU-UO-Topic-character-Part-3#uo-maxstam) — Читает максимальную выносливость из локальной модели.
- [UO.MaxStamina](RU-UO-Topic-character-Part-4#uo-maxstamina) — Читает максимальную выносливость из локальной модели.
- [UO.MaxWeight](RU-UO-Topic-character-Part-4#uo-maxweight) — Читает счётчик статуса своего персонажа: максимальный вес в stones.
- [UO.MenuHookPresent](RU-UO-Topic-menus-context-menus#uo-menuhookpresent) — `UO.MenuHookPresent()` удаляет истёкшие регистрации и возвращает `1`, если в клиенте есть хотя бы одно действующее правило любого владельца, иначе `0`.
- [UO.MenuPresent](RU-UO-Topic-menus-context-menus#uo-menupresent) — MenuPresent прямо вызывает WaitingMenu.
- [UO.Messenger](RU-UO-Topic-http#uo-messenger) — Создаёт объект для текстовых уведомлений и приёма сообщений Telegram, Discord или Viber.
- [UO.MFGI](RU-UO-Topic-search-Part-2#uo-mfgi) — Печатает текущий список результатов поиска.
- [UO.MobileCanBeRenamed](RU-UO-Topic-mobiles#uo-mobilecanberenamed) — Проверяет известный клиенту признак возможности переименовать mobile.
- [UO.Morph](RU-UO-Topic-client-ui#uo-morph) — Локально меняет graphic текущего персонажа.
- [UO.Mount](RU-UO-Topic-character-Part-4#uo-mount) — Mount и Dismount отправляют протокольный запрос использования объекта без ручного двойного клика и без превращения действия в атаку в war mode.
- [UO.Move](RU-UO-Topic-movement#uo-move) — Текущее перемещение персонажа по карте клиента.
- [UO.moveBetweenTwoCorners](RU-UO-Topic-movement-Part-2#uo-movebetweentwocorners) — Разрешение диагонали при двух заблокированных боковых клетках.
- [UO.MoveBoat](RU-UO-Topic-boats#uo-moveboat) — Запрашивает направление и скорость движения лодки.
- [UO.moveCheckStamina](RU-UO-Topic-movement-Part-2#uo-movecheckstamina) — минимальная выносливость движения этого выполнения.
- [UO.moveExitOnDisconnect](RU-UO-Topic-movement-Part-2#uo-moveexitondisconnect) — Прекращение/отказ движения при отключённом соединении.
- [UO.moveHeuristicMult](RU-UO-Topic-movement-Part-2#uo-moveheuristicmult) — Множитель эвристики Pathfinder в процентах.
- [UO.moveHiddenObstacleRadius](RU-API-UO-moveHiddenObstacleRadius) — Читает или задаёт радиус обхода невидимых препятствий для текущего запуска. Начальное значение 10 клеток.
- [UO.MoveItem](RU-UO-Topic-items-Part-2#uo-moveitem) — Переносит один конкретный предмет/стек по serial: захват и сброс в контейнер либо на землю.
- [UO.MoveItems](RU-UO-Topic-items-Part-2#uo-moveitems) — Перекладывает все подходящие предметы непосредственно из одного контейнера в другой либо на землю.
- [UO.MoveOff](RU-UO-Topic-movement#uo-moveoff) — Меняет флаг MoveEnabled в состоянии runtime. Это не универсальная блокировка персонажа: MoveXYZ, Step и мышь не управляются этим флагом.
- [UO.MoveOn](RU-UO-Topic-movement#uo-moveon) — Меняет флаг MoveEnabled в состоянии runtime. Это не универсальная блокировка персонажа: MoveXYZ, Step и мышь не управляются этим флагом.
- [UO.moveOpenDoor](RU-UO-Topic-movement-Part-2#uo-moveopendoor) — Попытки открыть двери по ходу движения.
- [UO.MoverStop](RU-UO-Topic-movement#uo-moverstop) — Останавливает автоматический маршрут Pathfinder.
- [UO.moveThroughCorner](RU-UO-Topic-movement-Part-2#uo-movethroughcorner) — Разрешение диагонали между клетками при одной заблокированной боковой клетке.
- [UO.moveThroughNPC](RU-UO-Topic-movement-Part-2#uo-movethroughnpc) — Разрешение попытки прохода сквозь персонажей.
- [UO.moveTurnCost](RU-UO-Topic-movement-Part-2#uo-moveturncost) — Дополнительная стоимость изменения направления при поиске пути.
- [UO.MoveXY](RU-UO-Topic-movement#uo-movexy) — Перемещает персонажа к X/Y с пятью обязательными параметрами и ожидает результат. После пяти обязательных аргументов можно передать до восьми дополнительных аргументов в указанном порядке.
- [UO.MoveXYZ](RU-UO-Topic-movement#uo-movexyz) — Перемещает персонажа к точке мира с отдельными допусками по горизонтали и высоте.
- [UO.Moving](RU-UO-Topic-movement#uo-moving) — Текущее перемещение персонажа по карте клиента.
- [UO.Msg](RU-UO-Topic-speech-chat#uo-msg) — Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.

<a name="uo-letter-n"></a>

## N

- [UO.Name](RU-UO-Topic-items-Part-2#uo-name) — Читает имя персонажа.
- [UO.Notoriety](RU-UO-Topic-mobiles#uo-notoriety) — Читает репутацию персонажа из модели клиента.
- [UO.NumGumpButton](RU-UO-Topic-gumps#uo-numgumpbutton) — Активирует существующую кнопку серверного гампа по строгому индексу окна и точному ButtonID.
- [UO.NumGumpCheckBox](RU-UO-Topic-gumps#uo-numgumpcheckbox) — Устанавливает состояние флажка в серверном гампе по индексу.
- [UO.NumGumpRadiobutton](RU-UO-Topic-gumps#uo-numgumpradiobutton) — Устанавливает состояние радиокнопки в серверном гампе по индексу.
- [UO.NumGumpTextEntry](RU-UO-Topic-gumps#uo-numgumptextentry) — Устанавливает текст поля ввода в серверном гампе по индексу.

<a name="uo-letter-o"></a>

## O

- [UO.ObjAtLayer](RU-UO-Topic-character-Part-4#uo-objatlayer) — Находит предмет на указанном слое экипировки собственного персонажа.
- [UO.ObjAtLayerEx](RU-UO-Topic-character-Part-4#uo-objatlayerex) — Читает предмет/контейнер в заданном слое у указанного загруженного персонажа.
- [UO.ObstacleLookAhead](RU-UO-Topic-gameplay-settings#uo-obstaclelookahead) — Без параметров читает; один параметр изменяет — проверка маршрута вперёд.
- [UO.ObstacleScanDistance](RU-UO-Topic-gameplay-settings#uo-obstaclescandistance) — Без параметров читает; один параметр изменяет — боковой бюджет обхода.
- [UO.Online](RU-UO-Topic-client-connection#uo-online) — Проверяет, находится ли текущий сеанс в игровом мире и открыто ли его игровое соединение. Используйте перед действием персонажа или при ожидании входа.
- [UO.OpenContainer](RU-UO-Topic-containers#uo-opencontainer) — Запрашивает открытие контейнера.
- [UO.OpenDoor](RU-UO-Topic-movement-Part-2#uo-opendoor) — Запрашивает открывание двери перед персонажем.
- [UO.OpenIDE](RU-UO-Topic-client-ui#uo-openide) — Bridge.OpenIDE подготавливает requested path, затем Invoke вызывает BadNewbieScriptEditorGump.Open(_world,requested). Скрипт из файла не запускается командой OpenIDE.

<a name="uo-letter-p"></a>

## P

- [UO.Paralyzed](RU-UO-Topic-character-Part-4#uo-paralyzed) — Проверяет известный клиенту флаг паралича персонажа.
- [UO.PartyAcceptInvite](RU-UO-Topic-party#uo-partyacceptinvite) — Принимает сохранённое приглашение в группу.
- [UO.PartyCanLootMe](RU-UO-Topic-party#uo-partycanlootme) — Меняет разрешение участникам группы снимать вещи с трупа.
- [UO.PartyDeclineInvite](RU-UO-Topic-party#uo-partydeclineinvite) — Отклоняет сохранённое приглашение в группу.
- [UO.PartyLeave](RU-UO-Topic-party#uo-partyleave) — Запрашивает выход текущего персонажа из группы.
- [UO.PartyMembersList](RU-UO-Topic-party#uo-partymemberslist) — Bridge фильтрует непустые записи Party.Members и сохраняет их serial в порядке списка.
- [UO.PartyPrivateMessageTo](RU-UO-Topic-party#uo-partyprivatemessageto) — Отправляет приватное сообщение участнику группы.
- [UO.PartySay](RU-UO-Topic-party#uo-partysay) — Отправляет сообщение всей группе.
- [UO.PauseResumeScript](RU-UO-Topic-scripts-runtime#uo-pauseresumescript) — Переключает ручную паузу одного активного запуска. Используйте для временной остановки добычи или другой процедуры без потери её текущего выполнения.
- [UO.PauseScriptsOnDisconnect](RU-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) — Без параметров читает; один параметр изменяет — пауза после потери соединения.
- [UO.PetsCurrent](RU-UO-Topic-mobiles#uo-petscurrent) — Помогает заранее решить, хватит ли персонажу места для следующего приручённого или призванного существа.
- [UO.PetsMax](RU-UO-Topic-mobiles#uo-petsmax) — Помогает заранее решить, хватит ли персонажу места для следующего приручённого или призванного существа.
- [UO.PhysicalResist](RU-UO-Topic-character-Part-4#uo-physicalresist) — Читает поле сопротивления текущего персонажа: физическая броня/сопротивление.
- [UO.Picking](RU-UO-Topic-items-Part-2#uo-picking) — Проверяет, занят ли курсор клиента поднятым предметом.
- [UO.PlayWav](RU-UO-Topic-sound-visual-environment#uo-playwav) — Воспроизводит локальный звуковой файл.
- [UO.Poison](RU-UO-Topic-character-Part-4#uo-poison) — Использует навык Poisoning, при необходимости на заданной цели.
- [UO.Poisoned](RU-UO-Topic-character-Part-4#uo-poisoned) — Проверяет отравление персонажа.
- [UO.PoisonResist](RU-UO-Topic-character-Part-4#uo-poisonresist) — Читает поле сопротивления текущего персонажа: яд.
- [UO.PredictedDirection](RU-UO-Topic-movement-Part-2#uo-predicteddirection) — Читает прогнозируемую сторону направления после уже поставленных в очередь шагов персонажа.
- [UO.PredictedX](RU-UO-Topic-movement-Part-2#uo-predictedx) — Читает прогнозируемую координату X после уже поставленных в очередь шагов персонажа.
- [UO.PredictedY](RU-UO-Topic-movement-Part-2#uo-predictedy) — Читает прогнозируемую координату Y после уже поставленных в очередь шагов персонажа.
- [UO.PredictedZ](RU-UO-Topic-movement-Part-2#uo-predictedz) — Читает прогнозируемую высоту Z после уже поставленных в очередь шагов персонажа.
- [UO.Press](RU-UO-Topic-mouse-keyboard#uo-press) — Синтезирует одно или несколько нажатий virtual-key.
- [UO.Print](RU-UO-Topic-client-ui#uo-print) — Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.
- [UO.PrivateGetTile](RU-UO-Topic-world-geometry-Part-2#uo-privategettile) — Ищет первый graphic в заданном диапазоне в локальной клетке.
- [UO.ProfileName](RU-UO-Topic-profiles-configuration#uo-profilename) — Читает имя текущего профиля.
- [UO.ProfileShardName](RU-UO-Topic-profiles-configuration#uo-profileshardname) — Читает имя шарда.
- [UO.ProxyIP](RU-UO-Topic-proxy#uo-proxyip) — Читает адрес прокси текущего профиля, чтобы проверить выбранный маршрут перед подключением.
- [UO.ProxyPort](RU-UO-Topic-proxy#uo-proxyport) — Читает порт прокси текущего профиля для проверки пары адрес/порт.

<a name="uo-letter-q"></a>

## Q

- [UO.QuestRequest](RU-UO-Topic-quests-virtues#uo-questrequest) — Запрашивает серверное меню заданий.

<a name="uo-letter-r"></a>

## R

- [UO.Race](RU-UO-Topic-character-Part-4#uo-race) — Читает расу персонажа из модели клиента.
- [UO.Random](RU-UO-Topic-files-json-data#uo-random) — Возвращает случайное целое число. Новая форма UO.Random(min, max) выбирает число ОТ min ДО max включительно.
- [UO.RClick](RU-UO-Topic-mouse-keyboard#uo-rclick) — Синтезирует одиночное нажатие мыши: правая кнопка.
- [UO.RDblClick](RU-UO-Topic-mouse-keyboard#uo-rdblclick) — Синтезирует двойное нажатие мыши: правая кнопка.
- [UO.ReadStaticsXY](RU-UO-Topic-world-geometry-Part-2#uo-readstaticsxy) — Читает плоские static-записи текущей карты в клетке.
- [UO.ReceiveObjectName](RU-UO-Topic-items-Part-2#uo-receiveobjectname) — Запрашивает имя объекта single-click запросом.
- [UO.RemoveEarrings](RU-UO-Topic-character-Part-4#uo-removeearrings) — Запрашивает снятие предмета со слоя Ear.
- [UO.RemoveFigure](RU-UO-Topic-client-ui#uo-removefigure) — Удаляет локальную фигуру карты по её ID.
- [UO.RemoveFromParty](RU-UO-Topic-party#uo-removefromparty) — Запрашивает удаление участника группы по serial.
- [UO.RemoveHat](RU-UO-Topic-character-Part-4#uo-removehat) — Запрашивает снятие предмета со слоя Hat.
- [UO.RemoveNeckless](RU-UO-Topic-character-Part-4#uo-removeneckless) — Запрашивает снятие предмета со слоя Neck.
- [UO.RemoveRing](RU-UO-Topic-character-Part-4#uo-removering) — Запрашивает снятие предмета со слоя Ring.
- [UO.RemoveUserStatic](RU-UO-Topic-world-geometry-Part-2#uo-removeuserstatic) — Удаляет пользовательскую static-запись по ID.
- [UO.Rename](RU-UO-Topic-mobiles#uo-rename) — Запрашивает изменение имени персонажа/питомца.
- [UO.RenameMobile](RU-UO-Topic-mobiles#uo-renamemobile) — Запрашивает изменение имени персонажа/питомца.
- [UO.ReqProfile](RU-UO-Topic-profiles-configuration#uo-reqprofile) — Печатает известный profile-текст персонажа.
- [UO.RequestContextMenu](RU-UO-Topic-menus-context-menus#uo-requestcontextmenu) — Запрашивает контекстное меню объекта.
- [UO.RequestStats](RU-UO-Topic-character-Part-4#uo-requeststats) — Запрашивает status персонажа по serial.
- [UO.ReqVirtuesGump](RU-UO-Topic-quests-virtues#uo-reqvirtuesgump) — Запрашивает окно добродетелей персонажа.
- [UO.Resend](RU-UO-Topic-client-connection#uo-resend) — Посылает запрос повторной синхронизации мира.
- [UO.ResetProfile](RU-UO-Topic-profiles-configuration#uo-resetprofile) — Сбрасывает активный профиль к значениям по умолчанию.
- [UO.ResistCold](RU-UO-Topic-character-Part-4#uo-resistcold) — Читает поле сопротивления текущего персонажа: холод.
- [UO.ResistEnergy](RU-UO-Topic-character-Part-4#uo-resistenergy) — Читает поле сопротивления текущего персонажа: энергия.
- [UO.ResistFire](RU-UO-Topic-character-Part-4#uo-resistfire) — Читает поле сопротивления текущего персонажа: огонь.
- [UO.ResistPhysical](RU-UO-Topic-character-Part-4#uo-resistphysical) — Читает поле сопротивления текущего персонажа: физическая броня/сопротивление.
- [UO.ResistPoison](RU-UO-Topic-character-Part-4#uo-resistpoison) — Читает поле сопротивления текущего персонажа: яд.

<a name="uo-letter-s"></a>

## S

- [UO.Salute](RU-UO-Topic-speech-chat#uo-salute) — Запрашивает анимацию приветствия.
- [UO.SaveConfig](RU-UO-Topic-profiles-configuration#uo-saveconfig) — Сохраняет текущий профиль ClassicUO.
- [UO.SaveHotkeys](RU-UO-Topic-profiles-configuration#uo-savehotkeys) — Сохраняет макросы и горячие клавиши.
- [UO.Say](RU-UO-Topic-speech-chat#uo-say) — Отправляет обычную речь персонажа серверу: например, обращение к банкиру или команду питомцу.
- [UO.SayU](RU-UO-Topic-speech-chat#uo-sayu) — Отправляет обычную речь персонажа серверу: например, обращение к банкиру или команду питомцу.
- [UO.ScanInt](RU-UO-Topic-conversion-compatibility#uo-scanint) — Находит первое подписанное double/hex-число в строке, начиная с позиции.
- [UO.SelectGump](RU-UO-Topic-gumps#uo-selectgump) — Выбирает существующий серверный gump для последующих обращений.
- [UO.SelectIgnoreList](RU-UO-Topic-search-Part-2#uo-selectignorelist) — Переключает активный именованный фильтр поиска. Полезно менять набор исключений между добычей, сортировкой и выбором цели без удаления сохранённых правил. Сам поиск эта команда не выполняет.
- [UO.Self](RU-UO-Topic-character-Part-4#uo-self) — Возвращает ID текущего персонажа.
- [UO.Sell](RU-UO-Topic-shops-vendors#uo-sell) — Создаёт, обновляет или удаляет правило в списке default этого выполнения. Новое правило включено, но выключенный список автоматически не включается. Графический профиль не изменяется.
- [UO.SendGumpSelect](RU-UO-Topic-gumps#uo-sendgumpselect) — Отправляет ButtonID для выбранного серверного гампа.
- [UO.SendShopReply](RU-UO-Topic-shops-vendors#uo-sendshopreply) — Отправляет выбор товаров последнему активному предложению NPC-продавца. Направление сделки определяется предложением: покупка у NPC или продажа ему.
- [UO.ServerPrint](RU-UO-Topic-client-ui#uo-serverprint) — Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.
- [UO.Set](RU-UO-Topic-profiles-configuration#uo-set) — Меняет одну из трёх legacy-настроек.
- [UO.SetARExtParams](RU-UO-Topic-character-Part-4#uo-setarextparams) — Задаёт сервер из списка шардов и персонажа для последующего входа. Полезно, когда скрипт должен переподключиться определённым персонажем того же аккаунта.
- [UO.SetArm](RU-UO-Topic-character-Part-4#uo-setarm) — Запоминает текущие оружие и щит в именованном наборе.
- [UO.SetARStatus](RU-UO-Topic-character-Part-4#uo-setarstatus) — Включает или выключает автоматическое переподключение.
- [UO.SetAutoBuyDelay](RU-UO-Topic-shops-vendors#uo-setautobuydelay) — задержка автоматической покупки.
- [UO.SetAutoSellDelay](RU-UO-Topic-shops-vendors#uo-setautoselldelay) — задержка автоматической продажи.
- [UO.SetBadLocation](RU-UO-Topic-search-Part-2#uo-setbadlocation) — Добавляет X/Y в список запрещённых клеток для следующих маршрутов MoveXY, MoveXYZ и запросов GetPathArray/GetPathArray3D.
- [UO.SetBadObject](RU-UO-Topic-search-Part-2#uo-setbadobject) — Исключает из следующих маршрутов и запросов пути клетки вокруг загруженных предметов мира, выбранных по graphic и hue.
- [UO.SetCatchBag](RU-UO-Topic-containers#uo-setcatchbag) — Выбирает контейнер, куда `Grab` будет переносить предметы.
- [UO.SetClassMask](RU-UO-Topic-combat#uo-setclassmask) — Создаёт или заменяет собственный класс экипировки для classMask в UO.AttackNearest. Вы выбираете имя и graphic/type вещей; встроенные названия профессий не требуются.
- [UO.SetContextMenuHook](RU-UO-Topic-menus-context-menus#uo-setcontextmenuhook) — Регистрирует одноразовый выбор пункта контекстного меню.
- [UO.SetDefault](RU-UO-Topic-profiles-configuration#uo-setdefault) — Сохраняет именованный alias serial в состоянии runtime.
- [UO.SetDress](RU-UO-Topic-character-Part-4#uo-setdress) — Запоминает текущие надетые одежду и доспехи для последующего восстановления.
- [UO.SetDressSpeed](RU-UO-Topic-character-Part-4#uo-setdressspeed) — Задаёт паузу между запросами переодевания.
- [UO.SetEasyUO](RU-UO-Topic-profiles-configuration#uo-seteasyuo) — Записывает строковое значение в Windows registry EasyUO.
- [UO.SetEvent](RU-UO-Topic-scripts-runtime#uo-setevent) — Включает или выключает наблюдение за изменениями состояния персонажа и позволяет выбрать одноразовую либо повторяющуюся реакцию.
- [UO.SetEventProc](RU-UO-Topic-scripts-runtime#uo-seteventproc) — Назначает процедуру, которую клиент будет запускать при изменении наблюдаемого состояния: например, при потере здоровья, изменении маны или появлении нового mobile.
- [UO.SetGlobal](RU-UO-Topic-profiles-configuration#uo-setglobal) — Записывает текст по ключу в общее хранилище скриптов и профилей.
- [UO.SetGlobalShared](RU-API-UO-SetGlobalShared) — Записывает текст по ключу в общее хранилище скриптов и профилей.
- [UO.SetGump](RU-UO-Topic-gumps#uo-setgump) — Меняет поле существующего серверного gump.
- [UO.SetJournalLine](RU-UO-Topic-journal#uo-setjournalline) — Изменяет текст строки; отдельная одноаргументная форма задаёт нижнюю границу поиска.
- [UO.SetMulPath](RU-UO-Topic-profiles-configuration#uo-setmulpath) — Сохраняет строку пути mulPath в runtime.
- [UO.SetPauseScriptOnDisconnectStatus](RU-UO-Topic-scripts-runtime#uo-setpausescriptondisconnectstatus) — Меняет политику паузы текущего C# владельца при потере соединения.
- [UO.SetRec](RU-UO-Topic-record-playback#uo-setrec) — Готовит запись следующей legacy-команды UO.
- [UO.SetReceivingContainer](RU-UO-Topic-containers#uo-setreceivingcontainer) — Задаёт контейнер приёма для будущего Grab.
- [UO.SetRunMountTimer](RU-UO-Topic-movement-Part-2#uo-setrunmounttimer) — Задаёт интервал шага бега верхом. Используйте для намеренного замедления или возврата к стандартной скорости. Ускорить движение сверх стандартного темпа этой командой нельзя.
- [UO.SetRunUnmountTimer](RU-UO-Topic-movement-Part-2#uo-setrununmounttimer) — Задаёт интервал шага бега пешком. Используйте для намеренного замедления или возврата к стандартной скорости. Ускорить движение сверх стандартного темпа этой командой нельзя.
- [UO.SetScriptName](RU-UO-Topic-scripts-runtime#uo-setscriptname) — Меняет отображаемое имя одного активного запуска. Помогает различать выполняющиеся задачи в списке и через GetScriptName.
- [UO.SetSeason](RU-UO-Topic-sound-visual-environment#uo-setseason) — Локально меняет отображаемый сезон.
- [UO.SetShowZ](RU-UO-Topic-client-ui#uo-setshowz) — Меняет локальный флаг showZ runtime.
- [UO.SetSilentMode](RU-UO-Topic-client-ui#uo-setsilentmode) — Меняет локальный флаг SilentMode runtime.
- [UO.SetSkillLockState](RU-UO-Topic-skills#uo-setskilllockstate) — Запрашивает изменение режима навыка.
- [UO.SetStatLockState](RU-UO-Topic-character-Part-4#uo-setstatlockstate) — Запрашивает изменение режима характеристики.
- [UO.SetStatState](RU-UO-Topic-character-Part-4#uo-setstatstate) — Запрашивает изменение режима характеристики.
- [UO.SetWalkMountTimer](RU-UO-Topic-movement-Part-2#uo-setwalkmounttimer) — Задаёт интервал шага ходьбы верхом. Используйте для намеренного замедления или возврата к стандартной скорости. Ускорить движение сверх стандартного темпа этой командой нельзя.
- [UO.SetWalkUnmountTimer](RU-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) — Задаёт интервал шага ходьбы пешком. Используйте для намеренного замедления или возврата к стандартной скорости. Ускорить движение сверх стандартного темпа этой командой нельзя.
- [UO.SetWarMode](RU-UO-Topic-combat#uo-setwarmode) — Запрашивает боевой или мирный режим персонажа.
- [UO.Sex](RU-UO-Topic-character-Part-4#uo-sex) — Читает код пола и расы из модели клиента.
- [UO.ShardName](RU-UO-Topic-client-connection#uo-shardname) — Читает имя шарда.
- [UO.ShardPath](RU-UO-Topic-client-connection#uo-shardpath) — Читает путь текущего профиля.
- [UO.Shop](RU-UO-Topic-shops-vendors#uo-shop) — Печатает локальный список торговых строк.
- [UO.ShowJournal](RU-UO-Topic-client-ui#uo-showjournal) — Открывает локальное окно журнала клиента.
- [UO.ShutdownWindows](RU-UO-Topic-conversion-compatibility#uo-shutdownwindows) — Всегда отклоняет попытку выключения Windows из скрипта.
- [UO.SingleProcedureExecution](RU-UO-Topic-gameplay-settings#uo-singleprocedureexecution) — Без параметров читает; один параметр изменяет — допуск одной процедуры.
- [UO.SingleProcedurePerFile](RU-UO-Topic-gameplay-settings#uo-singleprocedureperfile) — Без параметров читает; один параметр изменяет — последовательные процедуры одного файла.
- [UO.SkillLockState](RU-UO-Topic-skills#uo-skilllockstate) — Запрашивает изменение режима навыка.
- [UO.SkillVal](RU-UO-Topic-skills#uo-skillval) — Читает legacy-значение навыкa или его режим/прирост.
- [UO.Snap](RU-UO-Topic-client-ui#uo-snap) — Сохраняет снимок графического окна клиента.
- [UO.Snoop](RU-UO-Topic-skills#uo-snoop) — Использует контейнер/объект, обычно запрашивая его открытие.
- [UO.Sound](RU-UO-Topic-sound-visual-environment#uo-sound) — Воспроизводит звук по ID из ресурсов клиента.
- [UO.Specmove](RU-UO-Topic-combat#uo-specmove) — Передаёт один запрос шага напрямую bridge.
- [UO.Stam](RU-UO-Topic-character-Part-4#uo-stam) — Читает текущую выносливость из локальной модели.
- [UO.Stamina](RU-UO-Topic-character-Part-4#uo-stamina) — Читает текущую выносливость из локальной модели.
- [UO.StartScript](RU-UO-Topic-scripts-runtime#uo-startscript) — Запускает скрипт C# по пути и возвращает число активных запусков или код ошибки.
- [UO.StealthCnt](RU-UO-Topic-skills#uo-stealthcnt) — Читает локальный счётчик смещения персонажа в скрытности.
- [UO.Step](RU-UO-Topic-movement-Part-2#uo-step) — Запрашивает одиночный шаг/поворот и, если был отправлен шаг, ждёт подтверждение сервера.
- [UO.StepQ](RU-UO-Topic-movement-Part-2#uo-stepq) — Запрашивает один шаг через очередь; дополнительная форма может ждать освобождения очереди и подтверждения.
- [UO.StopAllScripts](RU-UO-Topic-scripts-runtime#uo-stopallscripts) — Работает только с запусками текущего сеанса. Открытая вкладка без выполнения не является активным запуском. Остановка не удаляет исходный файл и не отключает соединение с сервером.
- [UO.StopBoat](RU-UO-Topic-boats#uo-stopboat) — Запрашивает остановку движения лодки.
- [UO.StopScript](RU-UO-Topic-scripts-runtime#uo-stopscript) — Запрашивает отмену одного активного запуска, в том числе стоящего на паузе. Используйте, когда работу этого запуска нужно закончить, а не продолжить позже.
- [UO.Str](RU-UO-Topic-character-Part-4#uo-str) — Читает текущую силу (Strength) персонажа.
- [UO.Strength](RU-UO-Topic-character-Part-4#uo-strength) — Читает текущую силу (Strength, Str) персонажа.
- [UO.SubExists](RU-UO-Topic-scripts-runtime#uo-subexists) — Проверяет, зарегистрирован ли C#-делегат с указанным именем в текущем выполнении.

<a name="uo-letter-t"></a>

## T

- [UO.Target](RU-UO-Topic-targeting#uo-target) — Отменяет/ставит ожидаемую цель либо отправляет явный target-пакет.
- [UO.TargetByResource](RU-UO-Topic-targeting#uo-targetbyresource) — Ищет предмет по graphic, готовит заданную цель и использует найденный предмет.
- [UO.TargetID](RU-UO-Topic-targeting#uo-targetid) — Читает идентификатор текущего курсора цели.
- [UO.Targeting](RU-UO-Topic-targeting#uo-targeting) — Проверяет наличие активного курсора выбора цели в клиенте.
- [UO.TargetPresent](RU-UO-Topic-targeting#uo-targetpresent) — Проверяет наличие активного курсора выбора цели в клиенте.
- [UO.TargetToObject](RU-UO-Topic-targeting#uo-targettoobject) — Немедленно отвечает на уже активный серверный прицел serial объекта.
- [UO.TargetToTile](RU-UO-Topic-targeting#uo-targettotile) — Немедленно отвечает на уже активный серверный прицел координатами тайла.
- [UO.TargetToXYZ](RU-UO-Topic-targeting#uo-targettoxyz) — Немедленно отвечает на уже активный серверный прицел координатами тайла.
- [UO.Terminate](RU-UO-Topic-scripts-runtime#uo-terminate) — Запрашивает остановку указанного, последнего либо всех запусков.
- [UO.TerminateAll](RU-UO-Topic-scripts-runtime#uo-terminateall) — Запрашивает остановку всех текущих запусков в сеансе.
- [UO.TextClear](RU-UO-Topic-client-ui#uo-textclear) — Очищает буфер локального текстового окна.
- [UO.TextClose](RU-UO-Topic-client-ui#uo-textclose) — Закрывает локальное текстовое окно, сохраняя буфер.
- [UO.TextOpen](RU-UO-Topic-client-ui#uo-textopen) — Открывает локальное текстовое окно.
- [UO.TextPrint](RU-UO-Topic-client-ui#uo-textprint) — Добавляет строку в локальное текстовое окно и открывает его.
- [UO.TicksAnim](RU-UO-Topic-sound-visual-environment#uo-ticksanim) — Читает сохранённую отметку TicksAnim.
- [UO.TicksDead](RU-UO-Topic-character-Part-4#uo-ticksdead) — Читает или впервые устанавливает отметку замеченной смерти.
- [UO.TicksSkill](RU-UO-Topic-skills#uo-ticksskill) — Читает сохранённую отметку TicksSkill.
- [UO.TicksSpell](RU-UO-Topic-magic#uo-ticksspell) — Читает сохранённую отметку TicksSpell.
- [UO.TicksTarget](RU-UO-Topic-targeting#uo-tickstarget) — Читает отметку времени последней подготовки цели через WaitTargetObject/WaitTargetTile и их вызывающие оболочки.
- [UO.TicksUse](RU-UO-Topic-items-Part-2#uo-ticksuse) — Читает сохранённую отметку TicksUse.
- [UO.Time](RU-UO-Topic-scripts-runtime#uo-time) — Читает местное время суток компьютера числом HHMMSS. Удобна для выбора разрешённого времени работы, не для измерения длительности.
- [UO.Timer](RU-UO-Topic-scripts-runtime#uo-timer) — Читает время работы текущего runtime в десятых долях секунды. Подходит для собственных задержек и отметок действий.
- [UO.ToggleFly](RU-UO-Topic-character-Part-4#uo-togglefly) — Запрашивает переключение полёта собственного Gargoyle: с земли — в полёт, из полёта — на землю.
- [UO.Track](RU-UO-Topic-skills#uo-track) — Создаёт или убирает локальную стрелку к координатам. Помогает отметить место возвращения. Не запускает навык Tracking, не ищет существ и не перемещает персонажа.
- [UO.TradeCheck](RU-UO-Topic-trade#uo-tradecheck) — Читает флажки согласия; трёхпараметровая форма также изменяет собственный флажок.
- [UO.TradeContainer](RU-UO-Topic-trade#uo-tradecontainer) — Возвращает serial своего контейнера обмена как hex-строку.
- [UO.TradeCount](RU-UO-Topic-trade#uo-tradecount) — Возвращает количество открытых окон обмена.
- [UO.TradeName](RU-UO-Topic-trade#uo-tradename) — Возвращает имя партнёра из окна обмена по индексу от нуля.
- [UO.TradeOpponent](RU-UO-Topic-trade#uo-tradeopponent) — Возвращает serial контейнера партнёра как hex-строку; это не ID персонажа.

<a name="uo-letter-u"></a>

## U

- [UO.Undress](RU-UO-Topic-character-Part-5#uo-undress) — Снимает одежду и доспехи со слоёв 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Руки, волосы, бороду, рюкзак, верховое животное и банк не затрагивает.
- [UO.Unequip](RU-UO-Topic-character-Part-5#uo-unequip) — Снимает свою вещь с указанного слоя в собственный рюкзак.
- [UO.UnequipItems](RU-UO-Topic-character-Part-5#uo-unequipitems) — Снимает перечисленные собственные надетые вещи в рюкзак. ID чужой вещи не снимает вашу вещь с того же слоя.
- [UO.UnsetArm](RU-UO-Topic-character-Part-5#uo-unsetarm) — Удаляет запись именованного набора оружия, не разоружая персонажа.
- [UO.UnsetCatchBag](RU-UO-Topic-containers#uo-unsetcatchbag) — Очищает контейнер приёма для Grab.
- [UO.UnsetDress](RU-UO-Topic-character-Part-5#uo-unsetdress) — Удаляет запись именованного набора одежды, не снимая вещи.
- [UO.UnsetReceivingContainer](RU-UO-Topic-containers#uo-unsetreceivingcontainer) — Очищает сохранённый контейнер приёма.
- [UO.UOAMessage](RU-UO-Topic-speech-chat#uo-uoamessage) — Печатает локальное сообщение в ClassicUO с hue, установленным UO.FontColor. Подходит для уведомлений скрипта о запасах, состоянии маршрута или завершении этапа.
- [UO.UOSay](RU-UO-Topic-speech-chat#uo-uosay) — Отправляет обычную речь персонажа серверу: например, обращение к банкиру или команду питомцу.
- [UO.UOSayColor](RU-UO-Topic-speech-chat#uo-uosaycolor) — Отправляет обычную речь персонажа серверу: например, обращение к банкиру или команду питомцу.
- [UO.UpdateFigure](RU-UO-Topic-client-ui#uo-updatefigure) — Заменяет описание существующей локальной фигуры карты.
- [UO.UpdateObject](RU-UO-Topic-items-Part-2#uo-updateobject) — Запрашивает обновление уже загруженного объекта.
- [UO.UseAbility](RU-UO-Topic-combat#uo-useability) — Запрашивает способность, доступную текущему оружию.
- [UO.UseFromGround](RU-UO-Topic-items-Part-2#uo-usefromground) — Ищет объект заданного graphic на земле/в мире и сразу вызывает его применение.
- [UO.UseItemOnMobile](RU-UO-Topic-items-Part-2#uo-useitemonmobile) — Готовит цель персонажа и использует предмет.
- [UO.UseObject](RU-UO-Topic-items-Part-2#uo-useobject) — Запрашивает использование объекта по serial. Bridge вызывает GameActions.DoubleClick; предмет не ищется по type.
- [UO.UseOtherPaperdollScroll](RU-UO-Topic-character-Part-5#uo-useotherpaperdollscroll) — Использует указанный serial через bridge.UseObject, обычно открывая paperdoll персонажа.
- [UO.UsePrimaryAbility](RU-UO-Topic-combat#uo-useprimaryability) — Вызывает основную способность оружия.
- [UO.UseProxy](RU-UO-Topic-proxy#uo-useproxy) — Проверяет, настроено ли подключение этого сеанса через прокси.
- [UO.UseRec](RU-UO-Topic-record-playback#uo-userec) — Повторяет сохранённую legacy-команду UO.
- [UO.UserObject](RU-UO-Topic-items-Part-2#uo-userobject) — Разрешает serialOrName через GetObject и вызывает UseObject. Строковое имя — алиас объекта, не имя graphic/type.
- [UO.UserStaticExists](RU-UO-Topic-world-geometry-Part-2#uo-userstaticexists) — Проверяет наличие ID в пользовательских static-записях.
- [UO.UseSecondaryAbility](RU-UO-Topic-combat#uo-usesecondaryability) — Вызывает дополнительную способность оружия.
- [UO.UseSelfPaperdollScroll](RU-UO-Topic-character-Part-5#uo-useselfpaperdollscroll) — Использует текущего персонажа, обычно открывая paperdoll.
- [UO.UseSkill](RU-UO-Topic-skills#uo-useskill) — Просит сервер применить навык по названию.
- [UO.UseType](RU-UO-Topic-items-Part-2#uo-usetype) — Находит один предмет нужного graphic/type и применяет его.
- [UO.UseVirtue](RU-UO-Topic-quests-virtues#uo-usevirtue) — Запрашивает применение добродетели.
- [UO.UseWorldObject](RU-UO-Topic-items-Part-2#uo-useworldobject) — Разрешает serialOrName через GetObject и вызывает UseObject. Строковое имя — алиас объекта, не имя graphic/type.

<a name="uo-letter-v"></a>

## V

- [UO.VendorMenu](RU-UO-Topic-shops-vendors#uo-vendormenu) — Использует продавца либо регистрирует постоянный menu hook.
- [UO.Version](RU-UO-Topic-diagnostics-introspection#uo-version) — Печатает название и версию runtime продукта.
- [UO.ViewRange](RU-UO-Topic-gameplay-settings#uo-viewrange) — Без параметров читает; один параметр изменяет — запрошенная дальность видимости.

<a name="uo-letter-w"></a>

## W

- [UO.Wait](RU-UO-Topic-scripts-runtime#uo-wait) — Приостанавливает текущий скрипт на заданное число миллисекунд. Полезно между повторными проверками состояния, чтобы скрипт не крутил непрерывный цикл.
- [UO.WaitForClientTargetResponse](RU-UO-Topic-targeting#uo-waitforclienttargetresponse) — Ждёт завершения локального выбора ClientRequestObjectTarget/ClientRequestTileTarget.
- [UO.WaitForTarget](RU-UO-Topic-targeting#uo-waitfortarget) — Ждёт появления активного курсора цели в пределах тайм-аута.
- [UO.WaitGump](RU-UO-Topic-gumps#uo-waitgump) — Регистрирует последовательность одноразовых ответов на кнопки. Скрипт продолжает работу сразу; отсутствие окна не вызывает 30-секундную задержку.
- [UO.WaitGumpCheck](RU-UO-Topic-gumps#uo-waitgumpcheck) — Меняет до трёх полей checkbox у текущего gump.
- [UO.WaitGumpEntry](RU-UO-Topic-gumps#uo-waitgumpentry) — Меняет до трёх полей textentry у текущего gump.
- [UO.Waiting](RU-UO-Topic-scripts-runtime#uo-waiting) — Проверяет, остались ли подготовленные ответы в очереди target.
- [UO.WaitingForJournalText](RU-UO-Topic-journal-Part-2#uo-waitingforjournaltext) — Ожидает текст с дополнительными режимами сравнения и необязательным запуском навыка/предмета.
- [UO.WaitingForMenu](RU-UO-Topic-menus-context-menus#uo-waitingformenu) — Ограниченно ждёт нужное количество появлений server menu.
- [UO.WaitingMenu](RU-UO-Topic-menus-context-menus#uo-waitingmenu) — Читает _world.ServerMenus.Snapshot().Length != 0.
- [UO.WaitJournalLine](RU-UO-Topic-journal-Part-2#uo-waitjournalline) — Ожидает подходящее сообщение в локальном журнале.
- [UO.WaitJournalLineSystem](RU-UO-Topic-journal-Part-2#uo-waitjournallinesystem) — Ожидает подходящее сообщение с именем автора System.
- [UO.WaitMenu](RU-UO-Topic-menus-context-menus#uo-waitmenu) — Каждая пара заголовок/пункт добавляет одно одноразовое правило; формы с 2/4/6 аргументами создают соответственно 1/2/3 правила.
- [UO.WaitTarget](RU-UO-Topic-targeting#uo-waittarget) — Ставит serial в очередь следующего target-запроса, либо выбирает цель по фильтрам.
- [UO.WaitTargetGround](RU-UO-Topic-targeting#uo-waittargetground) — Ищет предмет по graphic/hue и ставит его в очередь следующей цели.
- [UO.WaitTargetLast](RU-UO-Topic-targeting#uo-waittargetlast) — Готовит ответ на следующий серверный прицел через алиас lasttarget.
- [UO.WaitTargetObject](RU-UO-Topic-targeting#uo-waittargetobject) — Готовит один или два последовательных ответа serial на серверные прицелы.
- [UO.WaitTargetObjectType](RU-UO-Topic-targeting#uo-waittargetobjecttype) — Готовит две последовательные цели: заданный объект и найденный предмет на земле.
- [UO.WaitTargetSelf](RU-UO-Topic-targeting#uo-waittargetself) — Готовит ответ на следующий серверный прицел через алиас self.
- [UO.WaitTargetTile](RU-UO-Topic-targeting#uo-waittargettile) — Готовит координатную цель с необязательной графикой тайла.
- [UO.WaitTargetType](RU-UO-Topic-targeting#uo-waittargettype) — Ищет предмет по graphic/hue и ставит его в очередь следующей цели.
- [UO.WaitTargetXYZ](RU-UO-Topic-targeting#uo-waittargetxyz) — Готовит координатную цель с graphic=0 для следующего серверного прицела.
- [UO.WaitTextEntry](RU-UO-Topic-menus-context-menus#uo-waittextentry) — Пытается записать текст в textentry текущего gump.
- [UO.WarMode](RU-UO-Topic-combat#uo-warmode) — Читает или запрашивает боевой режим персонажа.
- [UO.WarTargetID](RU-UO-Topic-combat#uo-wartargetid) — Читает serial последней цели атаки.
- [UO.WearItem](RU-UO-Topic-character-Part-5#uo-wearitem) — Надевает выбранный предмет на числовой слой своего персонажа.
- [UO.Weight](RU-UO-Topic-character-Part-5#uo-weight) — Читает счётчик статуса своего персонажа: текущий вес в stones.
- [UO.WorldNum](RU-UO-Topic-world-geometry-Part-2#uo-worldnum) — Читает номер текущей карты из модели клиента.

<a name="uo-letter-x"></a>

## X

- [UO.X](RU-UO-Topic-world-geometry-Part-2#uo-x) — Читает координату X из модели клиента.

<a name="uo-letter-y"></a>

## Y

- [UO.Y](RU-UO-Topic-world-geometry-Part-2#uo-y) — Читает координату Y из модели клиента.

<a name="uo-letter-z"></a>

## Z

- [UO.Z](RU-UO-Topic-world-geometry-Part-2#uo-z) — Читает высоту Z из модели клиента.

<!-- GAMEPLAY-API -->

## Состояние выполнения и игровые настройки

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings)
