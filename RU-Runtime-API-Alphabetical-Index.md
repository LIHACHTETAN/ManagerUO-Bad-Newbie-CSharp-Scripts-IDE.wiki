[Українська](Runtime-API-Alphabetical-Index) · [Русский](RU-Runtime-API-Alphabetical-Index) · [English](EN-Runtime-API-Alphabetical-Index) · [Deutsch](DE-Runtime-API-Alphabetical-Index) · [Français](FR-Runtime-API-Alphabetical-Index) · [Italiano](IT-Runtime-API-Alphabetical-Index) · [Español](ES-Runtime-API-Alphabetical-Index) · [繁體中文](ZH-TW-Runtime-API-Alphabetical-Index) · [日本語](JA-Runtime-API-Alphabetical-Index) · [한국어](KO-Runtime-API-Alphabetical-Index)

# Игровой API UO: алфавитный указатель

[События игрового клиента](RU-CSharp-Events#uo-client-events)



[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Все зарегистрированные C#-имена представлены отдельными карточками. Регистр имени в C# значим; сигнатура и допустимые значения приведены в карточке.

[Когда использовать команды UO](RU-API-When-to-Use)

<!-- UO-ALPHABET-NAV -->
<!-- UO-PURPOSE-SUMMARIES -->

[A](RU-Runtime-API-Alphabetical-Index#uo-letter-a) · [B](RU-Runtime-API-Alphabetical-Index#uo-letter-b) · [C](RU-Runtime-API-Alphabetical-Index#uo-letter-c) · [D](RU-Runtime-API-Alphabetical-Index#uo-letter-d) · [E](RU-Runtime-API-Alphabetical-Index#uo-letter-e) · [F](RU-Runtime-API-Alphabetical-Index#uo-letter-f) · [G](RU-Runtime-API-Alphabetical-Index#uo-letter-g) · [H](RU-Runtime-API-Alphabetical-Index#uo-letter-h) · [I](RU-Runtime-API-Alphabetical-Index#uo-letter-i) · [J](RU-Runtime-API-Alphabetical-Index#uo-letter-j) · [K](RU-Runtime-API-Alphabetical-Index#uo-letter-k) · [L](RU-Runtime-API-Alphabetical-Index#uo-letter-l) · [M](RU-Runtime-API-Alphabetical-Index#uo-letter-m) · [N](RU-Runtime-API-Alphabetical-Index#uo-letter-n) · [O](RU-Runtime-API-Alphabetical-Index#uo-letter-o) · [P](RU-Runtime-API-Alphabetical-Index#uo-letter-p) · [Q](RU-Runtime-API-Alphabetical-Index#uo-letter-q) · [R](RU-Runtime-API-Alphabetical-Index#uo-letter-r) · [S](RU-Runtime-API-Alphabetical-Index#uo-letter-s) · [T](RU-Runtime-API-Alphabetical-Index#uo-letter-t) · [U](RU-Runtime-API-Alphabetical-Index#uo-letter-u) · [V](RU-Runtime-API-Alphabetical-Index#uo-letter-v) · [W](RU-Runtime-API-Alphabetical-Index#uo-letter-w) · [X](RU-Runtime-API-Alphabetical-Index#uo-letter-x) · [Y](RU-Runtime-API-Alphabetical-Index#uo-letter-y) · [Z](RU-Runtime-API-Alphabetical-Index#uo-letter-z)

<a name="uo-letter-a"></a>

## A

- [UO.ActivateHandle](RU-UO-Commands-01#entry-api-uo-activatehandle) — Передаёт Windows/SDL запрос поднять окно текущего клиента на передний план.
- [UO.AddChatUserIgnore](RU-UO-Commands-01#entry-api-uo-addchatuserignore) — Добавляет имя отправителя в локальный список фильтрации сообщений журнала. Фильтр действует в этом клиенте и не отправляет запрос на сервер.
- [UO.AddDir](RU-UO-Commands-01#entry-api-uo-adddir) — Значение добавляется в список `AddDir` текущего состояния runtime.
- [UO.AddFigure](RU-UO-Commands-01#entry-api-uo-addfigure) — Добавляет локальную фигуру на карту мира ClassicUO и возвращает её идентификатор. Фигура хранится на стороне клиента, игровой сервер не уведомляется.
- [UO.AddFindList](RU-UO-Commands-01#entry-api-uo-addfindlist) — Добавляет правило type/hue в именованный набор для UO.FindList. Набор позволяет повторно искать несколько видов предметов или тел mobiles и задавать приоритет типов порядком добавления.
- [UO.AddGate](RU-UO-Commands-01#entry-api-uo-addgate) — Значение добавляется в список `AddGate` текущего состояния runtime. В ClassicUO этот compatibility-list не вызывает игровое действие и не имеет документированного публичного getter для чтения.
- [UO.AddGumpIgnoreByID](RU-UO-Commands-01#entry-api-uo-addgumpignorebyid) — Добавляет числовой ID gump в локальный список исключений, используемый `UO.GetGumpInfo`.
- [UO.AddGumpIgnoreBySerial](RU-UO-Commands-01#entry-api-uo-addgumpignorebyserial) — Добавляет serial gump в локальный список исключений, используемый `UO.GetGumpInfo`.
- [UO.AddIgnoreList](RU-UO-Commands-01#entry-api-uo-addignorelist) — Готовит именованный набор вещей, которые следует пропускать при поиске: например, не подбирать золото либо не выбирать вещи определённого цвета.
- [UO.AddJournalIgnore](RU-UO-Commands-01#entry-api-uo-addjournalignore) — Добавляет локальный текстовый фильтр для записей игрового журнала ClassicUO.
- [UO.AddObject](RU-UO-Commands-01#entry-api-uo-addobject) — Сохраняет именованный serial объекта для последующего использования скриптами. Двухаргументная форма задаёт объект сразу; одноаргументная запускает выбор объекта курсором.
- [UO.AddRecall](RU-UO-Commands-01#entry-api-uo-addrecall) — Значение добавляется в список `AddRecall` текущего состояния runtime.
- [UO.AddStep](RU-UO-Commands-01#entry-api-uo-addstep) — Каждый вызов добавляет строковое представление аргумента в список `AddStep` текущего состояния runtime.
- [UO.AddToJournal](RU-UO-Commands-01#entry-api-uo-addtojournal) — Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.
- [UO.AddToSystemJournal](RU-UO-Commands-01#entry-api-uo-addtosystemjournal) — Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.
- [UO.AddToSystemJournalEx](RU-UO-Commands-01#entry-api-uo-addtosystemjournalex) — Выводит локальную строку в игровое окно и журнал с приближённым отображением заданного оформления. Полезно для различимых диагностических сообщений скрипта.
- [UO.AddType](RU-UO-Commands-01#entry-api-uo-addtype) — Сохраняет понятное имя для графического типа предмета или тела mobile.
- [UO.AddUserStatic](RU-UO-Commands-01#entry-api-uo-adduserstatic) — Добавляет запись пользовательского статика в локальное состояние скриптов.
- [UO.Alarm](RU-UO-Commands-01#entry-api-uo-alarm) — Печатает слово Alarm в локальный системный журнал ClassicUO. Используйте как заметку о наступившем условии в скрипте.
- [UO.Alive](RU-UO-Commands-01#entry-api-uo-alive) — Проверяет наличие объекта без признака смерти.
- [UO.AllPrice](RU-UO-Commands-01#entry-api-uo-allprice) — Включает автоматический ввод цены после помещения предмета в инвентарь своего вендора.
- [UO.AlwaysRun](RU-UO-Commands-01#entry-api-uo-alwaysrun) — постоянный бег этого выполнения.
- [UO.ApiNameExists](RU-UO-Commands-01#entry-api-uo-apinameexists) — Проверяет регистрацию имени вызываемой нативной функции.
- [UO.ApiParameterExists](RU-UO-Commands-01#entry-api-uo-apiparameterexists) — Проверяет регистрацию значения runtime или именованного объекта.
- [UO.ApiSignatureExists](RU-UO-Commands-01#entry-api-uo-apisignatureexists) — Проверяет регистрацию имени с заданным числом аргументов.
- [UO.Arm](RU-UO-Commands-02#entry-api-uo-arm) — Восстанавливает ранее сохранённый именованный набор оружия и щита.
- [UO.Armor](RU-UO-Commands-02#entry-api-uo-armor) — Читает поле сопротивления текущего персонажа: физическая броня/сопротивление.
- [UO.Attack](RU-UO-Commands-02#entry-api-uo-attack) — Направляет запрос атаки на конкретный serial. Подходит, когда цель уже выбрана пользователем или найдена другой командой; самостоятельного поиска по одежде/дистанции здесь нет.
- [UO.AttackNearest](RU-UO-Commands-02#entry-api-uo-attacknearest) — Выбирает одну подходящую боевую цель и передаёт её обработчику атаки.
- [UO.AutoBuy](RU-UO-Commands-02#entry-api-uo-autobuy) — Создаёт, обновляет или удаляет правило в списке default этого выполнения. Новое правило включено, но выключенный список автоматически не включается. Графический профиль не изменяется.
- [UO.AutoBuyDelay](RU-UO-Commands-02#entry-api-uo-autobuydelay) — Без параметров читает; один параметр изменяет — задержка автоматической покупки.
- [UO.AutoBuyEnabled](RU-UO-Commands-02#entry-api-uo-autobuyenabled) — Без параметров читает; один параметр изменяет — автоматическая покупка.
- [UO.AutoBuyEx](RU-UO-Commands-02#entry-api-uo-autobuyex) — Создаёт, обновляет или удаляет правило в списке default этого выполнения. Новое правило включено, но выключенный список автоматически не включается. Графический профиль не изменяется.
- [UO.AutoBuyLists](RU-UO-Commands-02#entry-api-uo-autobuylists) — Без параметров читает; один параметр изменяет — списки правил покупки.
- [UO.AutoBuyRules](RU-UO-Commands-02#entry-api-uo-autobuyrules) — Без параметров читает; один параметр изменяет — правила покупки.
- [UO.AutoCloseDoorDelayMs](RU-UO-Commands-02#entry-api-uo-autoclosedoordelayms) — Без параметров читает; один параметр изменяет — задержка закрытия двери.
- [UO.AutoCloseDoors](RU-UO-Commands-02#entry-api-uo-autoclosedoors) — Без параметров читает; один параметр изменяет — закрытие дверей позади игрока.
- [UO.AutoloadFile](RU-UO-Commands-03#entry-api-uo-autoloadfile) — Без параметров читает; один параметр изменяет — выбор стартового файла.
- [UO.AutoLootBagSerial](RU-UO-Commands-02#entry-api-uo-autolootbagserial) — Без параметров читает; один параметр изменяет — сумка для добычи.
- [UO.AutoLootDelay](RU-UO-Commands-02#entry-api-uo-autolootdelay) — Без параметров читает; один параметр изменяет — задержка сбора добычи.
- [UO.AutoLootEnabled](RU-UO-Commands-02#entry-api-uo-autolootenabled) — Без параметров читает; один параметр изменяет — автоматический сбор добычи.
- [UO.AutoLootFromGround](RU-UO-Commands-02#entry-api-uo-autolootfromground) — Без параметров читает; один параметр изменяет — сбор с земли.
- [UO.AutoLootLists](RU-UO-Commands-02#entry-api-uo-autolootlists) — Без параметров читает; один параметр изменяет — списки правил добычи.
- [UO.AutoLootRange](RU-UO-Commands-02#entry-api-uo-autolootrange) — Без параметров читает; один параметр изменяет — радиус сбора добычи.
- [UO.AutoLootRules](RU-UO-Commands-02#entry-api-uo-autolootrules) — Без параметров читает; один параметр изменяет — правила добычи.
- [UO.AutoMenu](RU-UO-Commands-02#entry-api-uo-automenu) — При обновлении клиент ищет открытое меню с подстрокой `prompt` в заголовке и пункт с подстрокой `choice`, без учёта регистра.
- [UO.AutoNavigateAroundObstacles](RU-UO-Commands-02#entry-api-uo-autonavigatearoundobstacles) — Без параметров читает; один параметр изменяет — обход препятствий в командах Step.
- [UO.AutoSell](RU-UO-Commands-02#entry-api-uo-autosell) — Создаёт, обновляет или удаляет правило в списке default этого выполнения. Новое правило включено, но выключенный список автоматически не включается. Графический профиль не изменяется.
- [UO.AutoSellDelay](RU-UO-Commands-02#entry-api-uo-autoselldelay) — Без параметров читает; один параметр изменяет — задержка автоматической продажи.
- [UO.AutoSellEnabled](RU-UO-Commands-02#entry-api-uo-autosellenabled) — Без параметров читает; один параметр изменяет — автоматическая продажа.
- [UO.AutoSellLists](RU-UO-Commands-02#entry-api-uo-autoselllists) — Без параметров читает; один параметр изменяет — списки правил продажи.
- [UO.AutoSellRules](RU-UO-Commands-02#entry-api-uo-autosellrules) — Без параметров читает; один параметр изменяет — правила продажи.

<a name="uo-letter-b"></a>

## B

- [UO.Backpack](RU-UO-Commands-03#entry-api-uo-backpack) — Возвращает ID надетого рюкзака текущего персонажа.
- [UO.BandageSelf](RU-UO-Commands-03#entry-api-uo-bandageself) — Ставит персонажа в качестве UO.Wait-target и использует на себе бинт типа `0x0E21`, выбранный из рюкзака. Операция отправляется клиентом и выполняется сервером асинхронно.
- [UO.BookClearText](RU-UO-Commands-03#entry-api-uo-bookcleartext) — Удаляет текст всех страниц открытой редактируемой книги, сохраняя заголовок и автора.
- [UO.BookGetPageText](RU-UO-Commands-03#entry-api-uo-bookgetpagetext) — Читает текст одной страницы последней открытой книги.
- [UO.BookSetHeader](RU-UO-Commands-03#entry-api-uo-booksetheader) — Задаёт заголовок и автора открытой редактируемой книги.
- [UO.BookSetPageText](RU-UO-Commands-03#entry-api-uo-booksetpagetext) — Заменяет текст одной страницы открытой редактируемой книги.
- [UO.BookSetText](RU-UO-Commands-03#entry-api-uo-booksettext) — Записывает текст с первой страницы открытой редактируемой книги.
- [UO.Bow](RU-UO-Commands-03#entry-api-uo-bow) — Отправляет действие персонажа bow через GameActions.EmoteAction.
- [UO.Buy](RU-UO-Commands-03#entry-api-uo-buy) — Создаёт, обновляет или удаляет правило в списке default этого выполнения. Новое правило включено, но выключенный список автоматически не включается. Графический профиль не изменяется.

<a name="uo-letter-c"></a>

## C

- [UO.CalcDir](RU-UO-Commands-03#entry-api-uo-calcdir) — Вычисляет направление от одной мировой точки к другой. Персонаж при этом не передвигается.
- [UO.CallSub](RU-UO-Commands-03#entry-api-uo-callsub) — Запускает C#-делегат, заранее зарегистрированный в текущем выполнении через RegisterRoutine(name, handler).
- [UO.CancelAllMenuHooks](RU-UO-Commands-03#entry-api-uo-cancelallmenuhooks) — Удаляет все зарегистрированные автоматические hooks старых серверных меню клиента.
- [UO.CancelGump](RU-API-UO-CancelGump) — Закрывает выбранный серверный gump через совместимый резолвер CloseSimpleGump.
- [UO.CancelMenu](RU-API-UO-CancelMenu) — Удаляет все зарегистрированные автоматические hooks старых серверных меню клиента.
- [UO.CancelMove](RU-UO-Commands-03#entry-api-uo-cancelmove) — Отключает разрешение дальнейшего движения скриптом через MoveOff.
- [UO.CancelTarget](RU-API-UO-CancelTarget) — Отменяет активный курсор и очищает подготовленные ответы на прицел.
- [UO.CancelTrade](RU-UO-Commands-03#entry-api-uo-canceltrade) — Отменяет выбранный обмен и закрывает его окно.
- [UO.CancelWaitTarget](RU-UO-Commands-03#entry-api-uo-cancelwaittarget) — Очищает подготовленные ответы на прицел.
- [UO.CanChangeName](RU-UO-Commands-03#entry-api-uo-canchangename) — Проверяет известный клиенту признак возможности переименовать mobile.
- [UO.Cast](RU-UO-Commands-03#entry-api-uo-cast) — Запрашивает применение заклинания по названию.
- [UO.CastAbility](RU-UO-Commands-03#entry-api-uo-castability) — Переключает выбранную способность текущего оружия через UseAbility: повторный вызов уже выбранной способности снимает выбор.
- [UO.CastToObject](RU-UO-Commands-03#entry-api-uo-casttoobject) — Ставит ожидающую объектную цель и отправляет заклинание по имени или числовому ID.
- [UO.ChangeJournalLength](RU-UO-Commands-03#entry-api-uo-changejournallength) — Меняет предел сохраняемой истории журналов клиента.
- [UO.ChangeProfile](RU-UO-Commands-03#entry-api-uo-changeprofile) — Меняет выбранный профиль следующего подключения самостоятельного клиента, когда сессия отключена.
- [UO.CharacterTitle](RU-UO-Commands-04#entry-api-uo-charactertitle) — Читает титул персонажа.
- [UO.CharName](RU-UO-Commands-03#entry-api-uo-charname) — Читает имя персонажа.
- [UO.CharPrint](RU-UO-Commands-03#entry-api-uo-charprint) — Создаёт видимую только вам надпись над загруженным объектом: например, пометку выбранной цели или предупреждение над своим персонажем. Это не речь персонажа и не сообщение внизу игрового окна.
- [UO.CharTitle](RU-UO-Commands-03#entry-api-uo-chartitle) — Читает титул персонажа.
- [UO.CheckLag](RU-UO-Commands-04#entry-api-uo-checklag) — Проверяет, получен ли свежий ответ игрового сервера за отведённое время. Удобна перед продолжением скрипта после сетевой задержки.
- [UO.CheckLOS](RU-UO-Commands-04#entry-api-uo-checklos) — Проверяет локальную проходимость линии между двумя точками карты через CheckPortableLineOfSight.
- [UO.CircleTrans](RU-UO-Commands-04#entry-api-uo-circletrans) — Читает или меняет настройку круга прозрачности активного профиля.
- [UO.ClearBadLocationList](RU-UO-Commands-04#entry-api-uo-clearbadlocationlist) — Удаляет все пары, сохранённые SetBadLocation.
- [UO.ClearBadObjectList](RU-UO-Commands-04#entry-api-uo-clearbadobjectlist) — Удаляет все правила type/hue/radius, добавленные SetBadObject в текущем runtime.
- [UO.ClearChatUserIgnore](RU-UO-Commands-04#entry-api-uo-clearchatuserignore) — Удаляет все регистронезависимые фильтры имён отправителей JournalManager.
- [UO.ClearClassMask](RU-UO-Commands-04#entry-api-uo-clearclassmask) — Удаляет одно пользовательское правило экипировки либо все правила текущего скриптового runtime. Полезно перед перенастройкой наборов или отключением временного приоритета.
- [UO.ClearContextMenu](RU-UO-Commands-04#entry-api-uo-clearcontextmenu) — Удаляет текущую локальную модель контекстного меню.
- [UO.ClearFigures](RU-UO-Commands-04#entry-api-uo-clearfigures) — Удаляет все пользовательские фигуры карты и их записи runtime.
- [UO.ClearFindList](RU-UO-Commands-04#entry-api-uo-clearfindlist) — Удаляет определения одного именованного набора поиска или всех наборов AddFindList текущего runtime. Используется перед повторной настройкой фильтров, чтобы правила не накапливались.
- [UO.ClearGumpsIgnore](RU-UO-Commands-04#entry-api-uo-cleargumpsignore) — Очищает оба набора игнорируемых gump ID и gump serial runtime.
- [UO.ClearIgnoreList](RU-UO-Commands-04#entry-api-uo-clearignorelist) — Сбрасывает исключения поиска. С именем — только один набор type/hue.
- [UO.ClearInfoWindow](RU-UO-Commands-04#entry-api-uo-clearinfowindow) — Очищает строки клиентского текстового окна.
- [UO.ClearJournal](RU-UO-Commands-04#entry-api-uo-clearjournal) — Удаляет строки из общего локального журнала.
- [UO.ClearJournalIgnore](RU-UO-Commands-04#entry-api-uo-clearjournalignore) — Удаляет все текстовые фильтры JournalManager.
- [UO.ClearShopList](RU-UO-Commands-04#entry-api-uo-clearshoplist) — Очищает правила покупки/продажи этого владельца и отключает обе автоматизации. Определения списков и правила добычи остаются. Уже отправленный серверу запрос не отменяется.
- [UO.ClearSystemJournal](RU-UO-Commands-04#entry-api-uo-clearsystemjournal) — Удаляет строки с именем автора System.
- [UO.ClearUserStatics](RU-UO-Commands-04#entry-api-uo-clearuserstatics) — Удаляет все пользовательские static записи runtime и локальные статические объекты менеджера.
- [UO.Click](RU-UO-Commands-04#entry-api-uo-click) — Отправляет одиночный щелчок по объекту через GameActions.SingleClick.
- [UO.ClickOnObject](RU-UO-Commands-04#entry-api-uo-clickonobject) — Отправляет одиночный щелчок по объекту через GameActions.SingleClick.
- [UO.ClientHide](RU-UO-Commands-04#entry-api-uo-clienthide) — Скрывает по serial загруженный предмет или другого персонажа только в отображении ClassicUO, включая контейнеры, paperdoll и надетые вещи.
- [UO.ClientInfo](RU-UO-Commands-04#entry-api-uo-clientinfo) — Читает краткие сведения о запущенном клиенте.
- [UO.ClientMarkChar](RU-UO-Commands-04#entry-api-uo-clientmarkchar) — Обновляет клиентские метки LastTarget и/или LastAttack.
- [UO.ClientPath](RU-UO-Commands-04#entry-api-uo-clientpath) — Возвращает каталог установки/исполняемых файлов клиента.
- [UO.ClientPrint](RU-UO-Commands-04#entry-api-uo-clientprint) — Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.
- [UO.ClientPrintEx](RU-UO-Commands-04#entry-api-uo-clientprintex) — Создаёт видимую только вам надпись над загруженным объектом: например, пометку выбранной цели или предупреждение над своим персонажем. Это не речь персонажа и не сообщение внизу игрового окна.
- [UO.ClientProfilePath](RU-UO-Commands-04#entry-api-uo-clientprofilepath) — Возвращает текущий каталог профиля клиента.
- [UO.ClientRequestObjectTarget](RU-UO-Commands-05#entry-api-uo-clientrequestobjecttarget) — Открывает локальный прицел для ручного выбора предмета или персонажа.
- [UO.ClientRequestTileTarget](RU-UO-Commands-05#entry-api-uo-clientrequesttiletarget) — Открывает локальный прицел для ручного выбора точки/тайла или объекта.
- [UO.ClientTargetResponse](RU-UO-Commands-05#entry-api-uo-clienttargetresponse) — Копирует результат последнего локального ClientRequest* в массив.
- [UO.ClientTargetResponsePresent](RU-UO-Commands-05#entry-api-uo-clienttargetresponsepresent) — Проверяет, получен ли ответ на последний локальный запрос выбора.
- [UO.CloseClientGump](RU-UO-Commands-05#entry-api-uo-closeclientgump) — Удаляет локальные серверные gump, чей ServerSerial совпадает с переданным ID.
- [UO.CloseClientUIWindow](RU-UO-Commands-05#entry-api-uo-closeclientuiwindow) — Закрывает локальное окно клиента заданного вида для конкретного объекта.
- [UO.CloseHandle](RU-UO-Commands-05#entry-api-uo-closehandle) — Запрашивает выход текущего приложения клиента через Client.Game.Exit.
- [UO.CloseMenu](RU-UO-Commands-05#entry-api-uo-closemenu) — Отменяет все активные старые серверные меню через CancelForBadNewbie.
- [UO.CloseSimpleGump](RU-UO-Commands-05#entry-api-uo-closesimplegump) — Локально закрывает разрешённый к закрытию серверный гамп по строгому индексу.
- [UO.CloseUO](RU-UO-Commands-05#entry-api-uo-closeuo) — Запрашивает выход текущего приложения клиента через Client.Game.Exit.
- [UO.ColdResist](RU-UO-Commands-05#entry-api-uo-coldresist) — Читает поле сопротивления текущего персонажа: холод.
- [UO.ColorPrint](RU-UO-Commands-05#entry-api-uo-colorprint) — Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.
- [UO.CommandPrefix](RU-UO-Commands-05#entry-api-uo-commandprefix) — Без параметров читает; один параметр изменяет — префикс команд чата.
- [UO.ConColor](RU-UO-Commands-05#entry-api-uo-concolor) — Задаёт UO hue для последующих системных сообщений данного скриптового runtime.
- [UO.ConfirmTrade](RU-UO-Commands-05#entry-api-uo-confirmtrade) — Устанавливает собственный флажок согласия в выбранном обмене.
- [UO.Connect](RU-API-UO-Connect) — Запрашивает подключение или переподключение текущей клиентской сессии.
- [UO.Connected](RU-API-UO-Connected) — Проверяет, находится ли текущий сеанс в игровом мире и открыто ли его игровое соединение. Используйте перед действием персонажа или при ожидании входа.
- [UO.ConnectedTime](RU-UO-Commands-05#entry-api-uo-connectedtime) — Возвращает календарную отметку последнего успешного входа персонажа в мир. Помогает понять, изменилось ли подключение за время ожидания или паузы, прежде чем продолжать прежнюю задачу.
- [UO.ConsoleEntryReply](RU-UO-Commands-05#entry-api-uo-consoleentryreply) — Отвечает текстом на активный серверный prompt через MessageManager.SendServerPromptResponse.
- [UO.ConsoleEntryUnicodeReply](RU-UO-Commands-05#entry-api-uo-consoleentryunicodereply) — Отвечает текстом на активный серверный prompt через MessageManager.SendServerPromptResponse.
- [UO.ConsolePrint](RU-UO-Commands-05#entry-api-uo-consoleprint) — Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.
- [UO.ContainerOf](RU-UO-Commands-05#entry-api-uo-containerof) — Читает непосредственного родителя предмета.
- [UO.ContainerOff](RU-UO-Commands-05#entry-api-uo-containeroff) — Сбрасывает назначенный получающий контейнер runtime.
- [UO.ConvertIntegerToFlags](RU-UO-Commands-05#entry-api-uo-convertintegertoflags) — Разбирает числовую маску tile flags в массив имён перечисления TileFlag.
- [UO.Count](RU-UO-Commands-05#entry-api-uo-count) — Выполняет поиск и суммирует единицы найденных предметов.
- [UO.CountEx](RU-API-UO-CountEx) — Возвращает количество единиц предметов непосредственно в контейнере; вложенные сумки не обходит.
- [UO.CountGround](RU-UO-Commands-05#entry-api-uo-countground) — Выполняет поиск и суммирует единицы найденных предметов.

<a name="uo-letter-d"></a>

## D

- [UO.Date](RU-UO-Commands-05#entry-api-uo-date) — Читает местную календарную дату компьютера числом YYMMDD. Удобна для названия дневной серии действий или обнаружения смены даты.
- [UO.Dead](RU-UO-Commands-05#entry-api-uo-dead) — Проверяет смерть персонажа.
- [UO.DeleteFindList](RU-UO-Commands-05#entry-api-uo-deletefindlist) — Удаляет все определения, совпадающие с указанным префиксом list, list/type или list/type/color. Позволяет убрать один вид предметов или конкретный hue, сохранив остальные правила набора.
- [UO.DeleteIgnoreList](RU-UO-Commands-06#entry-api-uo-deleteignorelist) — Удаляет весь именованный фильтр либо выбранные правила внутри него. Используйте, когда определённый type или hue снова нужно допускать к поиску, сохранив остальные исключения.
- [UO.DeleteJournal](RU-UO-Commands-06#entry-api-uo-deletejournal) — Удаляет строки из общего локального журнала.
- [UO.DeleteObject](RU-UO-Commands-06#entry-api-uo-deleteobject) — Удаляет сохранённое имя объекта из таблицы runtime.
- [UO.Dex](RU-UO-Commands-06#entry-api-uo-dex) — Читает текущую ловкость (Dexterity, DEX) персонажа.
- [UO.Dexterity](RU-UO-Commands-06#entry-api-uo-dexterity) — Читает текущую ловкость (Dexterity, DEX) персонажа.
- [UO.Dir](RU-UO-Commands-06#entry-api-uo-dir) — Читает направление персонажа из модели клиента.
- [UO.Direction](RU-UO-Commands-06#entry-api-uo-direction) — Читает направление персонажа из модели клиента.
- [UO.Disarm](RU-UO-Commands-06#entry-api-uo-disarm) — Снимает оружие и щит из рук: слои 1 и 2. Одежду не затрагивает.
- [UO.Disconnect](RU-API-UO-Disconnect) — Отключает текущий или устанавливаемый транспорт клиента и готовит скрипты к переподключению.
- [UO.DisconnectedTime](RU-API-UO-DisconnectedTime) — Возвращает календарную отметку последней потери игрового подключения. Нужна для диагностики обрыва и оценки длительности завершённого подключения, а не для определения числа попыток входа.
- [UO.Dismount](RU-API-UO-Dismount) — Mount и Dismount отправляют протокольный запрос использования объекта без ручного двойного клика и без превращения действия в атаку в war mode.
- [UO.Dist](RU-UO-Commands-06#entry-api-uo-dist) — Вычисляет расстояние в клетках между двумя мировыми точками: наибольшую из абсолютных разностей X и Y.
- [UO.Drag](RU-UO-Commands-06#entry-api-uo-drag) — Поднимает конкретный предмет на курсор; отдельная четырёхаргументная форма перетаскивает мышь в окне Windows.
- [UO.DragItem](RU-UO-Commands-06#entry-api-uo-dragitem) — Поднимает конкретный предмет и запоминает его для DropItem этого runtime.
- [UO.Dress](RU-UO-Commands-06#entry-api-uo-dress) — Восстанавливает ранее сохранённый именованный набор одежды.
- [UO.DressSavedSet](RU-UO-Commands-06#entry-api-uo-dresssavedset) — Восстанавливает набор одежды, сохранённый вызовом UO.SetDress() без имени.
- [UO.DressSpeed](RU-UO-Commands-06#entry-api-uo-dressspeed) — Читает или задаёт паузу между операциями одевания/раздевания в текущем runtime. Помогает не отправлять серию действий слишком быстро для правил сервера.
- [UO.Drop](RU-UO-Commands-06#entry-api-uo-drop) — Выполняет полный перенос указанного предмета, по умолчанию на землю под персонажем.
- [UO.DropCheckCoord](RU-UO-Commands-06#entry-api-uo-dropcheckcoord) — Читает или меняет проверку дальности координат при сбросе предметов на землю.
- [UO.DropDelay](RU-UO-Commands-06#entry-api-uo-dropdelay) — Читает или меняет задержку GrabDelay runtime, используемую переносами предметов.
- [UO.DropHere](RU-UO-Commands-06#entry-api-uo-drophere) — Переносит весь указанный предмет/стек на землю в текущую точку персонажа.
- [UO.DropItem](RU-UO-Commands-06#entry-api-uo-dropitem) — Сбрасывает предмет, ранее успешно взятый Drag/DragItem в том же runtime.
- [UO.Dump](RU-UO-Commands-06#entry-api-uo-dump) — Печатает диагностический снимок известного клиенту объекта.
- [UO.Dye](RU-UO-Commands-06#entry-api-uo-dye) — Использует переданный предмет окраски; при втором аргументе заранее ставит объектную UO.Wait-target.

<a name="uo-letter-e"></a>

## E

- [UO.EasyObject](RU-UO-Commands-07#entry-api-uo-easyobject) — Сохраняет имя объекта без интерактивного запроса target.
- [UO.EmoteAction](RU-UO-Commands-07#entry-api-uo-emoteaction) — Отправляет строковое имя действия/анимации персонажа в GameActions.EmoteAction.
- [UO.EmptyContainer](RU-UO-Commands-07#entry-api-uo-emptycontainer) — Переносит всё прямое содержимое сундука, сумки или трупа в заданный контейнер.
- [UO.EnergyResist](RU-UO-Commands-07#entry-api-uo-energyresist) — Читает поле сопротивления текущего персонажа: энергия.
- [UO.Equip](RU-UO-Commands-07#entry-api-uo-equip) — Надевает выбранный предмет на указанный слой своего персонажа.
- [UO.EquipDressSet](RU-UO-Commands-07#entry-api-uo-equipdressset) — Альтернативное имя DressSavedSet: восстанавливает тот же безымянный набор одежды.
- [UO.EquipItems](RU-UO-Commands-07#entry-api-uo-equipitems) — Надевает один предмет или массив предметов. Слой каждой вещи определяется по её wearable-данным, поэтому вещь можно надеть из рюкзака.
- [UO.EquipLastWeapon](RU-UO-Commands-07#entry-api-uo-equiplastweapon) — Запрашивает повторное экипирование последних сохранённых предметов правой и левой руки.
- [UO.EquipT](RU-UO-Commands-07#entry-api-uo-equipt) — Находит предмет в рюкзаке по графическому типу и запрашивает его экипировку на выбранный слой.
- [UO.Equipt](RU-UO-Commands-07#entry-api-uo-equipt-integer) — Запрашивает экипировку по числовому слою и типу предмета. Возвращает, принял ли клиент запрос.
- [UO.EUO2ID](RU-UO-Commands-06#entry-api-uo-euo2id) — Декодирует буквенную запись EasyUO по основанию 26 с A=0.
- [UO.EUO2Inj](RU-UO-Commands-06#entry-api-uo-euo2inj) — Декодирует буквенную запись EasyUO по основанию 26 с A=0.
- [UO.EUO2Type](RU-UO-Commands-07#entry-api-uo-euo2type) — Декодирует буквенную запись EasyUO по основанию 26 с A=0.
- [UO.Exec](RU-UO-Commands-07#entry-api-uo-exec) — Выполняет текстовую игровую команду либо запускает зарегистрированный C#-делегат или загруженный C#-файл.
- [UO.Exists](RU-UO-Commands-07#entry-api-uo-exists) — Проверяет наличие не удалённого объекта в локальном мире клиента.
- [UO.ExtChangeProfile](RU-UO-Commands-07#entry-api-uo-extchangeprofile) — Меняет выбранный профиль следующего подключения самостоятельного клиента, когда сессия отключена.
- [UO.ExtendedInfo](RU-UO-Commands-07#entry-api-uo-extendedinfo) — Возвращает четыре поля текущей клиентской конфигурации соединения.

<a name="uo-letter-f"></a>

## F

- [UO.FillInfoWindow](RU-UO-Commands-07#entry-api-uo-fillinfowindow) — Добавляет одну строку в текстовое окно и показывает его.
- [UO.FillNewWindow](RU-UO-Commands-07#entry-api-uo-fillnewwindow) — Заменяет содержимое клиентского текстового окна переданным текстом и показывает окно.
- [UO.FilterSpeech](RU-UO-Commands-07#entry-api-uo-filterspeech) — Включает или выключает клиентский фильтр речи.
- [UO.FilterWeather](RU-UO-Commands-07#entry-api-uo-filterweather) — Включает или выключает клиентский фильтр погоды.
- [UO.FindAnyType](RU-UO-Commands-08#entry-api-uo-findanytype) — Находит ближайшего загруженного mobile с одним из заданных graphic тела.
- [UO.FindAtCoord](RU-UO-Commands-08#entry-api-uo-findatcoord) — Ищет загруженные объекты мира на одной точной клетке X/Y текущей карты.
- [UO.FindByNotoriety](RU-UO-Commands-08#entry-api-uo-findbynotoriety) — Находит ближайшего другого персонажа/NPC с одним из указанных статусов notoriety.
- [UO.FindCount](RU-UO-Commands-08#entry-api-uo-findcount) — Читает количество единиц в указанной стопке, если передан ID. Форма без аргументов сохраняет отдельный смысл: число объектов последнего поиска.
- [UO.FindDistance](RU-UO-Commands-08#entry-api-uo-finddistance) — Читает или изменяет горизонтальный радиус поиска по умолчанию.
- [UO.FindFullQuantity](RU-UO-Commands-09#entry-api-uo-findfullquantity) — Читает общее количество единиц в снимке последнего поиска.
- [UO.FindItem](RU-UO-Commands-09#entry-api-uo-finditem) — Читает serial первого результата последнего обычного поиска.
- [UO.FindList](RU-UO-Commands-09#entry-api-uo-findlist) — Ищет загруженные предметы или mobiles по нескольким type/hue. Возвращает первый serial строкой и сохраняет весь упорядоченный результат для FindItem, FindCount и GetFoundItems.
- [UO.FindMan](RU-UO-Commands-09#entry-api-uo-findman) — Находит один serial по notoriety, расстоянию, высоте, телу и hue. Применяется для предварительного выбора цели без автоматической атаки.
- [UO.FindMobile](RU-UO-Commands-09#entry-api-uo-findmobile) — Находит одного ближайшего загруженного персонажа/существо по совместным строковым фильтрам. Самого игрока исключает.
- [UO.FindNotoriety](RU-UO-Commands-09#entry-api-uo-findnotoriety) — Ищет другого mobile по одному body/type и разрешённой notoriety.
- [UO.FindQuantity](RU-UO-Commands-09#entry-api-uo-findquantity) — Читает текущее количество в первом результате поиска.
- [UO.FindType](RU-UO-Commands-09#entry-api-uo-findtype) — Ищет среди уже загруженных клиентом предметов и персонажей.
- [UO.FindTypeEx](RU-UO-Commands-09#entry-api-uo-findtypeex) — Ищет одну графику и цвет в контейнере либо на земле и возвращает один найденный ID.
- [UO.FindTypesArrayEx](RU-UO-Commands-09#entry-api-uo-findtypesarrayex) — За один обход ищет разные графики, цвета и контейнеры и возвращает один найденный ID. Полный список читается через GetFoundItems.
- [UO.FindVertical](RU-UO-Commands-09#entry-api-uo-findvertical) — Читает или изменяет допустимую разницу высоты при поиске по умолчанию.
- [UO.FireResist](RU-UO-Commands-09#entry-api-uo-fireresist) — Читает поле сопротивления текущего персонажа: огонь.
- [UO.Flying](RU-UO-Commands-09#entry-api-uo-flying) — Проверяет, летит ли сейчас персонаж. Обычно это нужно для Gargoyle: например, перед запуском маршрута или перед запросом включения полёта.
- [UO.Follow](RU-API-UO-Follow) — Включает фоновое следование за загруженным персонажем/NPC либо движение к точке X, Y, Z.
- [UO.FollowAccuracyZ](RU-API-UO-FollowAccuracyZ) — Читает или задаёт максимальную разницу высот Z для `Follow` по ID персонажа или моба.
- [UO.Followers](RU-UO-Commands-10#entry-api-uo-followers) — Помогает заранее решить, хватит ли персонажу места для следующего приручённого или призванного существа.
- [UO.FollowersMax](RU-UO-Commands-10#entry-api-uo-followersmax) — Помогает заранее решить, хватит ли персонажу места для следующего приручённого или призванного существа.
- [UO.FollowState](RU-API-UO-FollowState) — Читает состояние фонового маршрута `UO.Follow`, запущенного текущим экземпляром скрипта.
- [UO.FontColor](RU-UO-Commands-10#entry-api-uo-fontcolor) — Устанавливает hue последующих локальных UO.UOAMessage данного скрипта. Не меняет цвет речи персонажа, обычного UO.Print, InfoFindList или тему IDE.
- [UO.Forget](RU-UO-Commands-10#entry-api-uo-forget) — Без сообщения удаляет сохранённое имя из runtime Objects.
- [UO.FoundedParamId](RU-UO-Commands-10#entry-api-uo-foundedparamid) — Возвращает номер совпавшей альтернативы поискового шаблона.
- [UO.Frozen](RU-UO-Commands-10#entry-api-uo-frozen) — Проверяет известный клиенту флаг паралича персонажа.
- [UO.FunRunning](RU-UO-Commands-10#entry-api-uo-funrunning) — Проверяет, выполняется ли зарегистрированный C#-callback с указанным именем. Результат 1 включает ручную паузу; завершённая либо отменяющаяся задача даёт 0.

<a name="uo-letter-g"></a>

## G

- [UO.GameServerIPString](RU-UO-Commands-10#entry-api-uo-gameserveripstring) — Читает настроенный адрес сервера из глобальных настроек клиента.
- [UO.GetAbilityID](RU-UO-Commands-10#entry-api-uo-getabilityid) — Разрешает имя способности оружия или числовую строку в ID каталога клиента.
- [UO.GetAbilityName](RU-UO-Commands-10#entry-api-uo-getabilityname) — Возвращает имя способности оружия по её ID каталога.
- [UO.GetActiveAbility](RU-UO-Commands-10#entry-api-uo-getactiveability) — Читает имя активированной боевой способности своего персонажа.
- [UO.GetAlive](RU-UO-Commands-10#entry-api-uo-getalive) — Проверяет наличие объекта без признака смерти.
- [UO.GetAltName](RU-UO-Commands-10#entry-api-uo-getaltname) — Читает известный клиенту титул персонажа: например, профессию или подпись после имени.
- [UO.GetArmor](RU-UO-Commands-10#entry-api-uo-getarmor) — Читает поле сопротивления текущего персонажа: физическая броня/сопротивление.
- [UO.GetArrayLength](RU-UO-Commands-10#entry-api-uo-getarraylength) — Считает непосредственные ячейки массива для ограниченного перебора и безопасного чтения индекса.
- [UO.GetARStatus](RU-UO-Commands-10#entry-api-uo-getarstatus) — Читает флаг автоматического переподключения текущей менеджерской сессии или глобального клиента.
- [UO.GetAutoBuyDelay](RU-UO-Commands-10#entry-api-uo-getautobuydelay) — задержка автоматической покупки.
- [UO.GetAutoSellDelay](RU-UO-Commands-10#entry-api-uo-getautoselldelay) — задержка автоматической продажи.
- [UO.GetBuffBarInfo](RU-UO-Commands-10#entry-api-uo-getbuffbarinfo) — Возвращает снимок buff icons текущего персонажа.
- [UO.GetCharsListForShard](RU-UO-Commands-10#entry-api-uo-getcharslistforshard) — Возвращает известные клиенту имена персонажей текущего shard.
- [UO.GetCliloc](RU-UO-Commands-11#entry-api-uo-getcliloc) — Читает готовый текст свойств объекта из OPL. GetTooltip и GetCliloc являются синонимами.
- [UO.GetClilocByID](RU-UO-Commands-11#entry-api-uo-getclilocbyid) — Переводит шаблон cliloc из игровых файлов и подставляет переданные параметры.
- [UO.GetColdResist](RU-UO-Commands-11#entry-api-uo-getcoldresist) — Читает поле сопротивления текущего персонажа: холод.
- [UO.GetColor](RU-UO-Commands-11#entry-api-uo-getcolor) — Читает hue объекта и форматирует его как шестнадцатеричную строку.
- [UO.GetContent](RU-UO-Commands-11#entry-api-uo-getcontent) — Читает прямое содержимое контейнера или загруженные предметы на земле.
- [UO.GetContextMenu](RU-UO-Commands-11#entry-api-uo-getcontextmenu) — Читает строки пунктов текущей модели контекстного меню.
- [UO.GetDead](RU-UO-Commands-11#entry-api-uo-getdead) — Проверяет смерть персонажа.
- [UO.GetDex](RU-UO-Commands-11#entry-api-uo-getdex) — Читает текущую ловкость (Dexterity, DEX) персонажа.
- [UO.GetDexterity](RU-UO-Commands-11#entry-api-uo-getdexterity) — Читает текущую ловкость (Dexterity, DEX) персонажа.
- [UO.GetDir](RU-UO-Commands-11#entry-api-uo-getdir) — Читает направление персонажа из модели клиента.
- [UO.GetDirection](RU-UO-Commands-11#entry-api-uo-getdirection) — Читает направление персонажа из модели клиента.
- [UO.GetDistance](RU-UO-Commands-11#entry-api-uo-getdistance) — Измеряет расстояние в клетках по максимуму разностей X/Y. Это геометрическая оценка без поиска пути.
- [UO.GetEasyUO](RU-UO-Commands-11#entry-api-uo-geteasyuo) — Читает строку из пользовательского Windows registry EasyUO.
- [UO.GetEnergyResist](RU-UO-Commands-11#entry-api-uo-getenergyresist) — Читает поле сопротивления текущего персонажа: энергия.
- [UO.GetEquipment](RU-UO-Commands-11#entry-api-uo-getequipment) — Читает список экипировки на ненулевых слоях объекта.
- [UO.GetFindedList](RU-UO-Commands-11#entry-api-uo-getfindedlist) — Создаёт копию списка ID последнего обычного поиска.
- [UO.GetFireResist](RU-UO-Commands-11#entry-api-uo-getfireresist) — Читает поле сопротивления текущего персонажа: огонь.
- [UO.GetFlags](RU-UO-Commands-11#entry-api-uo-getflags) — Читает битовую маску Entity.Flags из локального известного объекта.
- [UO.GetFlying](RU-UO-Commands-11#entry-api-uo-getflying) — Проверяет, летит ли сейчас персонаж. Обычно это нужно для Gargoyle: например, перед запуском маршрута или перед запросом включения полёта.
- [UO.GetFollowers](RU-UO-Commands-11#entry-api-uo-getfollowers) — Помогает заранее решить, хватит ли персонажу места для следующего приручённого или призванного существа.
- [UO.GetFollowersMax](RU-UO-Commands-12#entry-api-uo-getfollowersmax) — Помогает заранее решить, хватит ли персонажу места для следующего приручённого или призванного существа.
- [UO.GetFoundedText](RU-UO-Commands-12#entry-api-uo-getfoundedtext) — Возвращает текст выбранной записи журнала.
- [UO.GetFoundedTextColor](RU-UO-Commands-12#entry-api-uo-getfoundedtextcolor) — Возвращает цвет выбранной записи журнала.
- [UO.GetFoundedTextID](RU-UO-Commands-12#entry-api-uo-getfoundedtextid) — Возвращает номер совпавшей альтернативы поискового шаблона.
- [UO.GetFoundedTextIndex](RU-UO-Commands-12#entry-api-uo-getfoundedtextindex) — Возвращает текущий индекс выбранной записи, если она ещё хранится в журнале.
- [UO.GetFoundedTextSerial](RU-UO-Commands-12#entry-api-uo-getfoundedtextserial) — Возвращает serial автора выбранной записи журнала.
- [UO.GetFoundedTextTimer](RU-UO-Commands-12#entry-api-uo-getfoundedtexttimer) — Возвращает миллисекундную метку времени выбранной записи журнала.
- [UO.GetFoundItems](RU-UO-Commands-12#entry-api-uo-getfounditems) — Создаёт копию списка ID последнего обычного поиска.
- [UO.GetFrozen](RU-UO-Commands-12#entry-api-uo-getfrozen) — Проверяет известный клиенту флаг паралича персонажа.
- [UO.GetGlobal](RU-API-UO-GetGlobal) — Читает текстовое значение по ключу из общего хранилища скриптов и профилей.
- [UO.GetGlobalShared](RU-API-UO-GetGlobalShared) — Читает текстовое значение по ключу из общего хранилища скриптов и профилей.
- [UO.GetGold](RU-UO-Commands-12#entry-api-uo-getgold) — Читает количество золота из статуса текущего персонажа.
- [UO.GetGraphic](RU-UO-Commands-12#entry-api-uo-getgraphic) — Читает graphic предмета или body персонажа и возвращает его в шестнадцатеричном тексте.
- [UO.GetGump](RU-API-UO-GetGump) — Читает одно поле выбранного серверного гампа. Позволяет явно задать селектор окна.
- [UO.GetGumpButtonsDescription](RU-UO-Commands-12#entry-api-uo-getgumpbuttonsdescription) — Возвращает описания обычных кнопок серверного гампа.
- [UO.GetGumpCount](RU-UO-Commands-12#entry-api-uo-getgumpcount) — Короткий вариант GetGumpsCount: число активных серверных гампов.
- [UO.GetGumpFullLines](RU-UO-Commands-12#entry-api-uo-getgumpfulllines) — Возвращает описания всех живых элементов, в том числе вложенных серверного гампа.
- [UO.GetGumpID](RU-UO-Commands-12#entry-api-uo-getgumpid) — Читает идентификатор типа окна GumpID по индексу серверного гампа.
- [UO.GetGumpInfo](RU-API-UO-GetGumpInfo) — Возвращает согласованный снимок идентификаторов и элементов одного серверного гампа.
- [UO.GetGumpsCount](RU-UO-Commands-12#entry-api-uo-getgumpscount) — Возвращает число активных серверных гампов.
- [UO.GetGumpSerial](RU-UO-Commands-12#entry-api-uo-getgumpserial) — Читает serial экземпляра/владельца окна по индексу серверного гампа.
- [UO.GetGumpShortLines](RU-UO-Commands-12#entry-api-uo-getgumpshortlines) — Возвращает описания текстовых элементов и кнопок серверного гампа.
- [UO.GetGumpTextLines](RU-UO-Commands-12#entry-api-uo-getgumptextlines) — Возвращает непустые тексты меток, HTML, полей ввода и подписей переключателей серверного гампа.
- [UO.GetHidden](RU-UO-Commands-12#entry-api-uo-gethidden) — Проверяет скрытность персонажа.
- [UO.GetHP](RU-UO-Commands-12#entry-api-uo-gethp) — Читает текущее здоровье из локальной модели.
- [UO.GetIgnoreList](RU-UO-Commands-12#entry-api-uo-getignorelist) — Показывает конкретные ID, добавленные в serial-фильтр через Ignore.
- [UO.GetInfo](RU-UO-Commands-12#entry-api-uo-getinfo) — Возвращает имя персонажа только для точного селектора character.
- [UO.GetInt](RU-UO-Commands-12#entry-api-uo-getint) — Читает текущий интеллект (Intelligence, INT) персонажа.
- [UO.GetIntelligence](RU-UO-Commands-13#entry-api-uo-getintelligence) — Читает текущий интеллект (Intelligence, INT) персонажа.
- [UO.GetJournal](RU-UO-Commands-13#entry-api-uo-getjournal) — Читает текст строки по текущему индексу и выбирает эту запись для GetFoundedText/Line*.
- [UO.GetJournalColor](RU-UO-Commands-13#entry-api-uo-getjournalcolor) — Читает поле hue строки по текущему индексу, не меняя выбранную запись.
- [UO.GetJournalSerial](RU-UO-Commands-13#entry-api-uo-getjournalserial) — Читает поле serial строки по текущему индексу, не меняя выбранную запись.
- [UO.GetLandscapeTile](RU-UO-Commands-13#entry-api-uo-getlandscapetile) — Читает землю одной клетки текущей карты.
- [UO.GetLandTileAt](RU-UO-Commands-13#entry-api-uo-getlandtileat) — Возвращает расширенную запись земли выбранной клетки.
- [UO.GetLandTileData](RU-UO-Commands-13#entry-api-uo-getlandtiledata) — Читает расширенную справочную запись земли из tiledata.
- [UO.GetLandTilesArray](RU-UO-Commands-13#entry-api-uo-getlandtilesarray) — Ищет тайлы земли по graphic/type в прямоугольнике.
- [UO.GetLandTilesArrayEx](RU-UO-Commands-13#entry-api-uo-getlandtilesarrayex) — Ищет тайлы земли по graphic/type в прямоугольнике.
- [UO.GetLastMenuItems](RU-UO-Commands-13#entry-api-uo-getlastmenuitems) — Читает пункты уже открытого старого серверного меню.
- [UO.GetLayer](RU-UO-Commands-13#entry-api-uo-getlayer) — Читает название слоя экипировки предмета.
- [UO.GetLayerCount](RU-UO-Commands-13#entry-api-uo-getlayercount) — Считает записи неземельной геометрии в одной клетке.
- [UO.GetLife](RU-UO-Commands-13#entry-api-uo-getlife) — Читает текущее здоровье из локальной модели.
- [UO.GetLocked](RU-UO-Commands-13#entry-api-uo-getlocked) — Проверяет паралич mobile.
- [UO.GetLuck](RU-UO-Commands-13#entry-api-uo-getluck) — Читает счётчик статуса своего персонажа: очки удачи.
- [UO.GetMana](RU-UO-Commands-13#entry-api-uo-getmana) — Читает текущую ману из локальной модели.
- [UO.GetMapCell](RU-UO-Commands-13#entry-api-uo-getmapcell) — Читает graphic, высоту и флаги земли в одной клетке карты.
- [UO.GetMaxHP](RU-UO-Commands-13#entry-api-uo-getmaxhp) — Читает максимальное здоровье из локальной модели.
- [UO.GetMaxLife](RU-UO-Commands-13#entry-api-uo-getmaxlife) — Читает максимальное здоровье из локальной модели.
- [UO.GetMaxMana](RU-UO-Commands-13#entry-api-uo-getmaxmana) — Читает максимальную ману из локальной модели.
- [UO.GetMaxStam](RU-UO-Commands-13#entry-api-uo-getmaxstam) — Читает максимальную выносливость из локальной модели.
- [UO.GetMaxStamina](RU-UO-Commands-13#entry-api-uo-getmaxstamina) — Читает максимальную выносливость из локальной модели.
- [UO.GetMaxWeight](RU-UO-Commands-14#entry-api-uo-getmaxweight) — Читает счётчик статуса своего персонажа: максимальный вес в stones.
- [UO.GetMenuItems](RU-UO-Commands-14#entry-api-uo-getmenuitems) — Читает пункты уже открытого старого серверного меню.
- [UO.GetMenuItemsEx](RU-UO-Commands-14#entry-api-uo-getmenuitemsex) — Читает пункты уже открытого старого серверного меню.
- [UO.GetMobile](RU-UO-Commands-14#entry-api-uo-getmobile) — Собирает компактную запись свойств по одному ID.
- [UO.GetMobiles](RU-UO-Commands-14#entry-api-uo-getmobiles) — Получает массив ID подходящих загруженных персонажей/NPC. Нужен, когда скрипту надо проверить несколько целей, выбрать свою, посчитать окружение или добавить собственное условие перед действием.
- [UO.GetMultiAllParts](RU-UO-Commands-14#entry-api-uo-getmultiallparts) — Читает записи компонент одного дома.
- [UO.GetMultiPartsAtPosition](RU-UO-Commands-14#entry-api-uo-getmultipartsatposition) — Читает компоненты домов в указанной мировой клетке.
- [UO.GetMultis](RU-UO-Commands-14#entry-api-uo-getmultis) — Список загруженных объектов, распознанных клиентом как дома/multi.
- [UO.GetName](RU-UO-Commands-14#entry-api-uo-getname) — Читает известное клиенту имя предмета или персонажа.
- [UO.GetNextStepZ](RU-UO-Commands-14#entry-api-uo-getnextstepz) — Вычисляет предполагаемую высоту следующего шага в указанном направлении.
- [UO.GetNotoriety](RU-UO-Commands-14#entry-api-uo-getnotoriety) — Читает репутацию персонажа из модели клиента.
- [UO.GetParalisa](RU-UO-Commands-14#entry-api-uo-getparalisa) — Проверяет известный клиенту флаг паралича персонажа.
- [UO.GetParalysed](RU-UO-Commands-14#entry-api-uo-getparalysed) — Проверяет известный клиенту флаг паралича персонажа.
- [UO.GetParalyzed](RU-UO-Commands-14#entry-api-uo-getparalyzed) — Проверяет известный клиенту флаг паралича персонажа.
- [UO.GetParent](RU-UO-Commands-14#entry-api-uo-getparent) — Читает непосредственного родителя предмета.
- [UO.GetPathArray](RU-UO-Commands-14#entry-api-uo-getpatharray) — Возвращает путь от текущего положения персонажа к X/Y без выполнения движения.
- [UO.GetPathArray3D](RU-UO-Commands-14#entry-api-uo-getpatharray3d) — Рассчитывает массив полного пути между двумя точками мира с контролем высоты и дополнительными фильтрами.
- [UO.GetPauseScriptOnDisconnectStatus](RU-UO-Commands-14#entry-api-uo-getpausescriptondisconnectstatus) — Читает политику паузы при потере соединения для текущего C# выполнения (владельца).
- [UO.GetPetsCurrent](RU-UO-Commands-15#entry-api-uo-getpetscurrent) — Помогает заранее решить, хватит ли персонажу места для следующего приручённого или призванного существа.
- [UO.GetPetsMax](RU-UO-Commands-15#entry-api-uo-getpetsmax) — Помогает заранее решить, хватит ли персонажу места для следующего приручённого или призванного существа.
- [UO.GetPhysicalResist](RU-UO-Commands-15#entry-api-uo-getphysicalresist) — Читает поле сопротивления текущего персонажа: физическая броня/сопротивление.
- [UO.GetPing](RU-UO-Commands-15#entry-api-uo-getping) — Читает задержку ответа игрового сервера. Без аргумента использует последнее измерение; с тайм-аутом запрашивает свежий ответ.
- [UO.GetPlayerStatusText](RU-UO-Commands-15#entry-api-uo-getplayerstatustext) — Формирует короткий текст имени и здоровья объекта.
- [UO.GetPoisoned](RU-UO-Commands-15#entry-api-uo-getpoisoned) — Проверяет отравление персонажа.
- [UO.GetPoisonResist](RU-UO-Commands-15#entry-api-uo-getpoisonresist) — Читает поле сопротивления текущего персонажа: яд.
- [UO.GetPrice](RU-UO-Commands-15#entry-api-uo-getprice) — Читает известную клиенту Item.Price для serial предмета.
- [UO.GetProfile](RU-UO-Commands-15#entry-api-uo-getprofile) — Читает публичное описание персонажа, которое сервер присылает для окна Profile. Полезно для чтения заметок или поиска текста в описании выбранного персонажа. Это не настройки профиля менеджера.
- [UO.GetQuantity](RU-UO-Commands-15#entry-api-uo-getquantity) — Читает количество единиц в одном стеке предмета.
- [UO.GetQuestArrow](RU-UO-Commands-15#entry-api-uo-getquestarrow) — Читает положение серверной стрелки задания. Позволяет скрипту узнать, куда указывает полученная от сервера стрелка; команду Track она не читает.
- [UO.GetRace](RU-UO-Commands-15#entry-api-uo-getrace) — Читает расу персонажа из модели клиента.
- [UO.GetResist](RU-UO-Commands-15#entry-api-uo-getresist) — Читает одно сопротивление своего персонажа по числовому или строковому селектору.
- [UO.GetResistCold](RU-UO-Commands-15#entry-api-uo-getresistcold) — Читает поле сопротивления текущего персонажа: холод.
- [UO.GetResistEnergy](RU-UO-Commands-15#entry-api-uo-getresistenergy) — Читает поле сопротивления текущего персонажа: энергия.
- [UO.GetResistFire](RU-UO-Commands-15#entry-api-uo-getresistfire) — Читает поле сопротивления текущего персонажа: огонь.
- [UO.GetResistPhysical](RU-UO-Commands-15#entry-api-uo-getresistphysical) — Читает поле сопротивления текущего персонажа: физическая броня/сопротивление.
- [UO.GetResistPoison](RU-UO-Commands-15#entry-api-uo-getresistpoison) — Читает поле сопротивления текущего персонажа: яд.
- [UO.GetRun](RU-UO-Commands-15#entry-api-uo-getrun) — Проверяет флаг бега в последнем известном направлении mobile.
- [UO.GetRunMountTimer](RU-UO-Commands-15#entry-api-uo-getrunmounttimer) — Показывает настроенный интервал одного шага бега верхом в миллисекундах. Полезна для проверки режима, оценки времени и сохранения настройки перед временным замедлением.
- [UO.GetRunUnMountTimer](RU-UO-Commands-15#entry-api-uo-getrununmounttimer) — Показывает настроенный интервал одного шага бега пешком в миллисекундах. Полезна для проверки режима, оценки времени и сохранения настройки перед временным замедлением.
- [UO.GetScriptName](RU-UO-Commands-16#entry-api-uo-getscriptname) — Читает отображаемое имя активного запуска.
- [UO.GetScriptPath](RU-UO-Commands-16#entry-api-uo-getscriptpath) — Читает путь исходного файла активного запуска.
- [UO.GetScriptsCount](RU-UO-Commands-16#entry-api-uo-getscriptscount) — Считает активные запуски в этом клиенте.
- [UO.GetScriptsList](RU-UO-Commands-16#entry-api-uo-getscriptslist) — Возвращает текущие числовые индексы скриптов.
- [UO.GetScriptState](RU-UO-Commands-16#entry-api-uo-getscriptstate) — Читает состояние выполнения по индексу.
- [UO.GetSerial](RU-UO-Commands-16#entry-api-uo-getserial) — Разрешает имя объекта в его serial и форматирует serial как hex-строку.
- [UO.GetSex](RU-UO-Commands-16#entry-api-uo-getsex) — Читает код пола и расы из модели клиента.
- [UO.GetShopList](RU-UO-Commands-16#entry-api-uo-getshoplist) — Читает товары последнего активного предложения NPC-продавца. Позволяет проверить тип, количество и цену перед покупкой или продажей.
- [UO.GetSkillCap](RU-UO-Commands-16#entry-api-uo-getskillcap) — Читает предел навыка, полученный от сервера.
- [UO.GetSkillCurrentValue](RU-UO-Commands-16#entry-api-uo-getskillcurrentvalue) — Читает эффективное значение навыка с модификаторами.
- [UO.GetSkillLockState](RU-UO-Commands-16#entry-api-uo-getskilllockstate) — Читает локальный режим изменения навыка.
- [UO.GetSkillValue](RU-UO-Commands-16#entry-api-uo-getskillvalue) — Читает базовое значение навыка без модификаторов.
- [UO.GetStam](RU-UO-Commands-16#entry-api-uo-getstam) — Читает текущую выносливость из локальной модели.
- [UO.GetStamina](RU-UO-Commands-16#entry-api-uo-getstamina) — Читает текущую выносливость из локальной модели.
- [UO.GetStaticArt](RU-UO-Commands-16#entry-api-uo-getstaticart) — Получает изображение одного Graphic из установленных файлов графики Ultima Online и возвращает его в памяти в формате BMP.
- [UO.GetStaticTileAt](RU-UO-Commands-16#entry-api-uo-getstatictileat) — Возвращает расширенную запись одной записи над землёй выбранной клетки.
- [UO.GetStaticTileData](RU-UO-Commands-16#entry-api-uo-getstatictiledata) — Читает расширенную справочную запись static graphic из tiledata.
- [UO.GetStaticTiles](RU-UO-Commands-16#entry-api-uo-getstatictiles) — Читает записи над землёй в одной клетке текущей карты.
- [UO.GetStaticTilesArray](RU-UO-Commands-16#entry-api-uo-getstatictilesarray) — Ищет записи Static/Multi/Item по graphic/type в прямоугольнике.
- [UO.GetStaticTilesArrayEx](RU-UO-Commands-17#entry-api-uo-getstatictilesarrayex) — Ищет записи Static/Multi/Item по graphic/type в прямоугольнике.
- [UO.GetStatLockState](RU-UO-Commands-16#entry-api-uo-getstatlockstate) — Читает локальный режим изменения характеристики.
- [UO.GetStatus](RU-UO-Commands-17#entry-api-uo-getstatus) — Отправляет серверный запрос статуса указанного mobile.
- [UO.GetStr](RU-UO-Commands-17#entry-api-uo-getstr) — Читает текущую силу (Strength, Str) персонажа.
- [UO.GetStrength](RU-UO-Commands-17#entry-api-uo-getstrength) — Читает текущую силу (Strength, Str) персонажа.
- [UO.GetSurfaceZ](RU-UO-Commands-17#entry-api-uo-getsurfacez) — Читает среднюю высоту поверхности земли в клетке.
- [UO.GetTileFlags](RU-UO-Commands-17#entry-api-uo-gettileflags) — Читает битовую маску свойств graphic из записи tiledata.
- [UO.GetTileHeight](RU-UO-Commands-17#entry-api-uo-gettileheight) — Читает высоту graphic из записи tiledata.
- [UO.GetTileLayer](RU-UO-Commands-17#entry-api-uo-gettilelayer) — Читает номер слоя экипировки из записи tiledata.
- [UO.GetTileName](RU-UO-Commands-17#entry-api-uo-gettilename) — Читает название graphic из записи tiledata.
- [UO.GetTileXYM](RU-UO-Commands-17#entry-api-uo-gettilexym) — Читает совпавшие graphic ID из цепочки объектов клетки текущей загруженной игровой карты.
- [UO.GetTitle](RU-UO-Commands-17#entry-api-uo-gettitle) — Читает известный клиенту титул персонажа: например, профессию или подпись после имени.
- [UO.GetTooltip](RU-UO-Commands-17#entry-api-uo-gettooltip) — Читает готовый текст свойств объекта из OPL. GetTooltip и GetCliloc являются синонимами.
- [UO.GetTooltipRec](RU-UO-Commands-17#entry-api-uo-gettooltiprec) — Читает структурированные свойства: cliloc ID и параметры каждой записи OPL.
- [UO.GetTradeContainer](RU-UO-Commands-17#entry-api-uo-gettradecontainer) — Возвращает числовой serial одного из двух контейнеров обмена.
- [UO.GetTradeOpponent](RU-UO-Commands-17#entry-api-uo-gettradeopponent) — Возвращает числовой serial персонажа-партнёра.
- [UO.GetTradeOpponentName](RU-UO-Commands-17#entry-api-uo-gettradeopponentname) — Возвращает имя партнёра, полученное вместе с окном обмена.
- [UO.GetType](RU-UO-Commands-17#entry-api-uo-gettype) — Читает числовой graphic предмета или body персонажа.
- [UO.GetUserCodepage](RU-UO-Commands-17#entry-api-uo-getusercodepage) — Возвращает Encoding.Default.CodePage без чтения настроек профиля.
- [UO.GetUserStatic](RU-UO-Commands-17#entry-api-uo-getuserstatic) — Читает сохранённую пользовательскую static-запись.
- [UO.GetUserStatics](RU-UO-Commands-17#entry-api-uo-getuserstatics) — Читает state.UserStatics.
- [UO.GetWalkMountTimer](RU-UO-Commands-17#entry-api-uo-getwalkmounttimer) — Показывает настроенный интервал одного шага ходьбы верхом в миллисекундах. Полезна для проверки режима, оценки времени и сохранения настройки перед временным замедлением.
- [UO.GetWalkUnmountTimer](RU-UO-Commands-17#entry-api-uo-getwalkunmounttimer) — Показывает настроенный интервал одного шага ходьбы пешком в миллисекундах. Полезна для проверки режима, оценки времени и сохранения настройки перед временным замедлением.
- [UO.GetWeaponAbilities](RU-UO-Commands-17#entry-api-uo-getweaponabilities) — Bridge читает Player.Abilities, применяет ((byte)value & 0x7F), сохраняет положительные ID в исходном порядке.
- [UO.GetWeight](RU-UO-Commands-17#entry-api-uo-getweight) — Читает счётчик статуса своего персонажа: текущий вес в stones.
- [UO.GetWord](RU-UO-Commands-18#entry-api-uo-getword) — Получает отдельное слово или поле из текста. Пригодится для разбора координат, списка приоритетов или сохранённой настройки скрипта.
- [UO.GetWordCount](RU-UO-Commands-18#entry-api-uo-getwordcount) — Считает непустые поля текста. Позволяет проверить число координат перед разбором и определить границы перебора списка.
- [UO.GetWorldCell](RU-UO-Commands-18#entry-api-uo-getworldcell) — Читает расширенные записи земли, записей над землёй и загруженных мировых предметов в выбранной области.
- [UO.GetWorldItems](RU-UO-Commands-18#entry-api-uo-getworlditems) — Возвращает массив ID предметов мира либо выбранного контейнера.
- [UO.GetWorldNum](RU-UO-Commands-18#entry-api-uo-getworldnum) — Читает номер текущей карты из модели клиента.
- [UO.GetWorldTilesArray](RU-UO-Commands-18#entry-api-uo-getworldtilesarray) — Читает расширенные записи земли, записей над землёй и загруженных мировых предметов в выбранной области.
- [UO.GetX](RU-UO-Commands-18#entry-api-uo-getx) — Читает поле X загруженного объекта или текущего персонажа.
- [UO.GetY](RU-UO-Commands-18#entry-api-uo-gety) — Читает поле Y загруженного объекта или текущего персонажа.
- [UO.GetYellowBar](RU-UO-Commands-18#entry-api-uo-getyellowbar) — Проверяет флаг жёлтой полосы здоровья mobile.
- [UO.GetZ](RU-UO-Commands-18#entry-api-uo-getz) — Читает поле Z загруженного объекта или текущего персонажа.
- [UO.GListClear](RU-UO-Commands-10#entry-api-uo-glistclear) — Очищает весь временный список перед новой серией действий.
- [UO.GListGet](RU-UO-Commands-10#entry-api-uo-glistget) — Читает значение из временного списка по имени правила или счётчика.
- [UO.GListPosName](RU-UO-Commands-10#entry-api-uo-glistposname) — Читает имя записи по её позиции для перебора правил.
- [UO.GListPosValue](RU-UO-Commands-10#entry-api-uo-glistposvalue) — Читает значение записи по позиции, например graphic из заранее заполненного списка.
- [UO.GListSet](RU-UO-Commands-10#entry-api-uo-glistset) — Записывает именованное значение во временный список: например, graphic правила лута или счётчик обработанных предметов.
- [UO.GListSize](RU-UO-Commands-10#entry-api-uo-glistsize) — Считает именованные записи временного списка, чтобы проверить пустоту или ограничить перебор.
- [UO.GlobalChatActiveChannel](RU-UO-Commands-18#entry-api-uo-globalchatactivechannel) — Читает ChatManager.CurrentChannelName.
- [UO.GlobalChatChannelsList](RU-UO-Commands-18#entry-api-uo-globalchatchannelslist) — Bridge возвращает ChatManager.Channels.Keys.OrderBy(name => name).
- [UO.GlobalChatJoinChannel](RU-UO-Commands-18#entry-api-uo-globalchatjoinchannel) — Запрашивает вход в канал глобального чата.
- [UO.GlobalChatLeaveChannel](RU-UO-Commands-18#entry-api-uo-globalchatleavechannel) — Запрашивает выход из канала глобального чата.
- [UO.GlobalChatSendMsg](RU-UO-Commands-18#entry-api-uo-globalchatsendmsg) — Отправляет сообщение в глобальный чат.
- [UO.Gold](RU-UO-Commands-18#entry-api-uo-gold) — Читает количество золота из статуса текущего персонажа.
- [UO.Grab](RU-UO-Commands-18#entry-api-uo-grab) — Переносит предмет в заданный/приёмный контейнер, либо открывает выбор предмета.
- [UO.Ground](RU-UO-Commands-18#entry-api-uo-ground) — Возвращает специальное обозначение земли для параметра контейнера поиска или места назначения переноса.
- [UO.GumpAutoCheckBox](RU-UO-Commands-18#entry-api-uo-gumpautocheckbox) — Однократно задаёт значение элемента в первом подходящем серверном гампе; если элемента ещё нет, сохраняет ожидание.
- [UO.GumpAutoRadiobutton](RU-UO-Commands-18#entry-api-uo-gumpautoradiobutton) — Однократно задаёт значение элемента в первом подходящем серверном гампе; если элемента ещё нет, сохраняет ожидание.
- [UO.GumpAutoTextEntry](RU-UO-Commands-18#entry-api-uo-gumpautotextentry) — Однократно задаёт значение элемента в первом подходящем серверном гампе; если элемента ещё нет, сохраняет ожидание.
- [UO.GumpExists](RU-UO-Commands-18#entry-api-uo-gumpexists) — Проверяет наличие серверного гампа по одному селектору или точной паре serial/GumpID.
- [UO.GumpObject](RU-UO-Commands-19#entry-api-uo-gumpobject) — Выбирает существующий серверный gump для последующих обращений.

<a name="uo-letter-h"></a>

## H

- [UO.Help](RU-UO-Commands-19#entry-api-uo-help) — Показывает локальную подсказку о C# Scripts IDE.
- [UO.HelpRequest](RU-UO-Commands-19#entry-api-uo-helprequest) — Запрашивает серверное меню помощи.
- [UO.Hex2Int](RU-UO-Commands-19#entry-api-uo-hex2int) — Преобразует числовое значение или числовой текст в int.
- [UO.Hidden](RU-UO-Commands-19#entry-api-uo-hidden) — Проверяет скрытность персонажа.
- [UO.Hide](RU-API-UO-Hide) — Hide скрывает загруженный объект локально и не использует Hiding.
- [UO.HighJournal](RU-UO-Commands-19#entry-api-uo-highjournal) — Возвращает максимальный доступный индекс журнала.
- [UO.HP](RU-UO-Commands-19#entry-api-uo-hp) — Читает текущее здоровье из локальной модели.
- [UO.HTTP_Body](RU-UO-Commands-19#entry-api-uo-http_body) — Читает текст последнего HTTP-ответа этого скрипта.
- [UO.HTTP_Get](RU-UO-Commands-19#entry-api-uo-http_get) — Загружает данные по HTTP/HTTPS. Подходит для чтения настроек со своего сервиса или получения файла; не управляет игровым подключением и не запускает загруженный код.
- [UO.HTTP_Header](RU-UO-Commands-19#entry-api-uo-http_header) — Читает заголовки последнего HTTP-ответа этого скрипта: например, Content-Type, чтобы узнать заявленный формат данных. Это не тело ответа, не заголовки запроса и не числовой код HTTP.
- [UO.HTTP_Post](RU-UO-Commands-19#entry-api-uo-http_post) — Отправляет текст своему HTTP-сервису методом POST и возвращает текст ответа.

<a name="uo-letter-i"></a>

## I

- [UO.Ignore](RU-UO-Commands-19#entry-api-uo-ignore) — Добавляет или удаляет serial в обычном списке игнорирования поиска.
- [UO.IgnoreDistanceCheck](RU-UO-Commands-19#entry-api-uo-ignoredistancecheck) — Без параметров читает; один параметр изменяет — пропуск локальной проверки расстояния.
- [UO.IgnoreOff](RU-UO-Commands-19#entry-api-uo-ignoreoff) — Убирает один serial из обычного списка игнорирования.
- [UO.IgnoreReset](RU-UO-Commands-19#entry-api-uo-ignorereset) — Очищает обычный список игнорируемых serial.
- [UO.IgnoreStaminaCheck](RU-UO-Commands-19#entry-api-uo-ignorestaminacheck) — Без параметров читает; один параметр изменяет — пропуск локального порога выносливости.
- [UO.Info](RU-API-UO-Info) — Показывает сведения о загруженном предмете или существе. Скрипту возвращает текст отчёта.
- [UO.InfoColor](RU-API-UO-InfoColor) — Показывает цвет предмета или персонажа. Чат без аргументов просит выбрать цель, а скрипт берёт последнюю цель.
- [UO.InfoFindList](RU-API-UO-InfoFindList) — Показывает сохранённые записи списка поиска и их число.
- [UO.InfoGump](RU-API-UO-InfoGump) — Показывает данные одного открытого игрового окна по ID или индексу. Без аргументов выбирает последнее.
- [UO.InfoGumps](RU-API-UO-InfoGumps) — Показывает список открытых игровых окон.
- [UO.InfoTile](RU-API-UO-InfoTile) — Показывает сведения о клетке карты. Скрипт без аргументов читает клетку под персонажем.
- [UO.Inj2EUO](RU-UO-Commands-19#entry-api-uo-inj2euo) — Кодирует 32-битное число serial буквами A..Z для EasyUO.
- [UO.InJournal](RU-UO-Commands-19#entry-api-uo-injournal) — Ищет сообщение в локальном журнале и сохраняет найденную запись с её полями.
- [UO.InJournalBetweenTimes](RU-UO-Commands-19#entry-api-uo-injournalbetweentimes) — Ищет строку между двумя метками времени выполнения и сохраняет самую новую подходящую запись.
- [UO.InParty](RU-UO-Commands-19#entry-api-uo-inparty) — Проверяет наличие текущей группы по состоянию Party клиента.
- [UO.Int](RU-UO-Commands-19#entry-api-uo-int) — Читает текущий интеллект (Intelligence, INT) персонажа.
- [UO.Int2Hex](RU-UO-Commands-19#entry-api-uo-int2hex) — Форматирует int как hexadecimal serial-строку.
- [UO.Intelligence](RU-UO-Commands-19#entry-api-uo-intelligence) — Читает текущий интеллект (Intelligence, INT) персонажа.
- [UO.InviteToParty](RU-UO-Commands-20#entry-api-uo-invitetoparty) — Запрашивает приглашение персонажа в группу.
- [UO.IsActiveSpellAbility](RU-UO-Commands-20#entry-api-uo-isactivespellability) — Проверяет, сообщил ли сервер об активном состоянии выбранной способности/заклинания.
- [UO.IsAlive](RU-UO-Commands-20#entry-api-uo-isalive) — Проверяет наличие объекта без признака смерти.
- [UO.IsContainer](RU-UO-Commands-20#entry-api-uo-iscontainer) — Проверяет флаг Container в tiledata графического типа загруженного предмета.
- [UO.IsDead](RU-UO-Commands-20#entry-api-uo-isdead) — Проверяет смерть персонажа.
- [UO.IsFemale](RU-UO-Commands-20#entry-api-uo-isfemale) — Проверяет признак женского пола mobile.
- [UO.IsFlying](RU-UO-Commands-20#entry-api-uo-isflying) — Проверяет, летит ли сейчас персонаж. Обычно это нужно для Gargoyle: например, перед запуском маршрута или перед запросом включения полёта.
- [UO.IsFrozen](RU-UO-Commands-20#entry-api-uo-isfrozen) — Проверяет известный клиенту флаг паралича персонажа.
- [UO.IsGump](RU-UO-Commands-20#entry-api-uo-isgump) — Проверяет, есть ли хотя бы один активный серверный гамп.
- [UO.IsGumpCanBeClosed](RU-UO-Commands-20#entry-api-uo-isgumpcanbeclosed) — Проверяет, разрешено ли локальное закрытие серверного гампа правой кнопкой.
- [UO.IsHidden](RU-UO-Commands-20#entry-api-uo-ishidden) — Проверяет скрытность персонажа.
- [UO.IsHouse](RU-UO-Commands-20#entry-api-uo-ishouse) — Проверяет признак multi у загруженного объекта: дома, корабля или другой многотайловой конструкции.
- [UO.IsMineTile](RU-UO-Commands-20#entry-api-uo-isminetile) — Проверяет признаки клетки по локальным данным карты.
- [UO.IsMovable](RU-UO-Commands-20#entry-api-uo-ismovable) — Проверяет локальные признаки переносимости известного предмета по правилам подбора Classic UO.
- [UO.IsMoving](RU-UO-Commands-20#entry-api-uo-ismoving) — Текущее перемещение персонажа по карте клиента.
- [UO.IsNPC](RU-UO-Commands-20#entry-api-uo-isnpc-explicit) — Проверяет, принадлежит ли указанный ID загруженному существу. Игроки тоже подходят.
- [UO.IsNpc](RU-UO-Commands-20#entry-api-uo-isnpc) — Проверяет, загружено ли существо, в том числе игрок. Без аргументов проверяет своего персонажа.
- [UO.IsObjectExists](RU-UO-Commands-20#entry-api-uo-isobjectexists) — Проверяет наличие не удалённого объекта в локальном мире клиента.
- [UO.IsOnline](RU-UO-Commands-20#entry-api-uo-isonline) — Проверяет, находится ли текущий сеанс в игровом мире и открыто ли его игровое соединение. Используйте перед действием персонажа или при ожидании входа.
- [UO.IsParalysed](RU-UO-Commands-20#entry-api-uo-isparalysed) — Проверяет известный клиенту флаг паралича персонажа.
- [UO.IsParalyzed](RU-UO-Commands-20#entry-api-uo-isparalyzed) — Проверяет известный клиенту флаг паралича персонажа.
- [UO.IsPoisoned](RU-UO-Commands-20#entry-api-uo-ispoisoned) — Проверяет отравление персонажа.
- [UO.IsRunning](RU-UO-Commands-21#entry-api-uo-isrunning) — Проверяет флаг бега в последнем известном направлении mobile.
- [UO.IsTrade](RU-UO-Commands-21#entry-api-uo-istrade) — Проверяет наличие открытого окна безопасного обмена.
- [UO.IsTreeTile](RU-UO-Commands-21#entry-api-uo-istreetile) — Проверяет признаки клетки по локальным данным карты.
- [UO.IsWaitTargetActive](RU-UO-Commands-21#entry-api-uo-iswaittargetactive) — Проверяет, остались ли подготовленные ответы в очереди target.
- [UO.IsWarMode](RU-UO-Commands-21#entry-api-uo-iswarmode) — Проверяет боевую стойку mobile.
- [UO.IsWaterTile](RU-UO-Commands-21#entry-api-uo-iswatertile) — Проверяет признаки клетки по локальным данным карты.
- [UO.IsWorldCellPassable](RU-UO-Commands-21#entry-api-uo-isworldcellpassable) — Проверяет один переход в соседнюю мировую клетку и возвращает флаг проходимости вместе с высотой.
- [UO.IsYellowHits](RU-UO-Commands-21#entry-api-uo-isyellowhits) — Проверяет флаг жёлтой полосы здоровья mobile.

<a name="uo-letter-j"></a>

## J

- [UO.Journal](RU-UO-Commands-21#entry-api-uo-journal) — Читает текст строки по текущему индексу и выбирает эту запись для GetFoundedText/Line*.
- [UO.JournalColor](RU-UO-Commands-21#entry-api-uo-journalcolor) — Читает поле hue строки по текущему индексу, не меняя выбранную запись.
- [UO.JournalSerial](RU-UO-Commands-21#entry-api-uo-journalserial) — Читает поле serial строки по текущему индексу, не меняя выбранную запись.
- [UO.JournalTimer](RU-UO-Commands-21#entry-api-uo-journaltimer) — Читает поле timestamp строки по текущему индексу, не меняя выбранную запись.

<a name="uo-letter-k"></a>

## K

- [UO.KeepGumpOpen](RU-UO-Commands-21#entry-api-uo-keepgumpopen) — удержание игрового окна открытым.
- [UO.KeyPress](RU-UO-Commands-21#entry-api-uo-keypress) — Синтезирует одно или несколько нажатий virtual-key.

<a name="uo-letter-l"></a>

## L

- [UO.LastAttack](RU-API-UO-LastAttack) — Читает serial последней цели атаки.
- [UO.LastContainer](RU-API-UO-LastContainer) — Читает serial последнего контейнера.
- [UO.LastGump](RU-UO-Commands-21#entry-api-uo-lastgump) — Читает одно поле выбранного серверного гампа. Использует выбранное этим скриптом окно или последний элемент текущего списка.
- [UO.LastJournalMessage](RU-UO-Commands-21#entry-api-uo-lastjournalmessage) — Читает текст самой новой записи локального журнала.
- [UO.LastMessage](RU-UO-Commands-21#entry-api-uo-lastmessage) — Читает текст самой новой записи локального журнала.
- [UO.LastObject](RU-API-UO-LastObject) — Читает serial последнего использованного объекта.
- [UO.LastStatus](RU-UO-Commands-21#entry-api-uo-laststatus) — Возвращает serial последнего объекта, для которого клиент принял статус.
- [UO.LastStatusX](RU-UO-Commands-21#entry-api-uo-laststatusx) — Возвращает сохранённую координату X объекта последнего принятого статуса.
- [UO.LastStatusY](RU-UO-Commands-21#entry-api-uo-laststatusy) — Возвращает сохранённую координату Y объекта последнего принятого статуса.
- [UO.LastStepQUsedDoor](RU-UO-Commands-21#entry-api-uo-laststepquseddoor) — Читает либо вручную изменяет отметку попытки открытия двери последней командой StepQ.
- [UO.LastTarget](RU-UO-Commands-21#entry-api-uo-lasttarget) — Читает serial последней сохранённой цели-объекта.
- [UO.LastTargetX](RU-UO-Commands-22#entry-api-uo-lasttargetx) — Читает координату X, сохранённую при выборе последней цели.
- [UO.LastTargetY](RU-UO-Commands-22#entry-api-uo-lasttargety) — Читает координату Y, сохранённую при выборе последней цели.
- [UO.LastTile](RU-UO-Commands-22#entry-api-uo-lasttile) — Читает сохранённую последнюю tile-цель.
- [UO.Launch](RU-UO-Commands-22#entry-api-uo-launch) — Запускает внешнюю программу или открывает документ через Windows.
- [UO.LClick](RU-UO-Commands-21#entry-api-uo-lclick) — Синтезирует одиночное нажатие мыши: левая кнопка.
- [UO.LDblClick](RU-UO-Commands-21#entry-api-uo-ldblclick) — Синтезирует двойное нажатие мыши: левая кнопка.
- [UO.Life](RU-UO-Commands-22#entry-api-uo-life) — Читает текущее здоровье из локальной модели.
- [UO.Light](RU-UO-Commands-22#entry-api-uo-light) — Локально задаёт общую освещённость клиента.
- [UO.LimitMove](RU-API-UO-LimitMove) — UO.LimitMove() возвращает максимальное расстояние до цели в клетках; UO.LimitMove(distance) меняет его и возвращает новое значение.
- [UO.LineCount](RU-UO-Commands-22#entry-api-uo-linecount) — Читает количество подходящих строк последнего поиска.
- [UO.LineID](RU-UO-Commands-22#entry-api-uo-lineid) — Возвращает числовой serial автора выбранной записи журнала.
- [UO.LineIndex](RU-UO-Commands-22#entry-api-uo-lineindex) — Возвращает текущий индекс выбранной записи, если она ещё хранится в журнале.
- [UO.LineMsgType](RU-UO-Commands-22#entry-api-uo-linemsgtype) — Возвращает тип сетевого сообщения выбранной записи журнала.
- [UO.LineName](RU-UO-Commands-22#entry-api-uo-linename) — Возвращает имя автора выбранной записи журнала.
- [UO.LineTextColor](RU-UO-Commands-22#entry-api-uo-linetextcolor) — Возвращает числовой цвет выбранной записи журнала.
- [UO.LineTextFont](RU-UO-Commands-22#entry-api-uo-linetextfont) — Возвращает шрифт выбранной записи журнала.
- [UO.LineTime](RU-UO-Commands-22#entry-api-uo-linetime) — Возвращает календарную метку времени выбранной записи журнала.
- [UO.LineType](RU-UO-Commands-22#entry-api-uo-linetype) — Возвращает категорию текста выбранной записи журнала.
- [UO.LoadHotkeys](RU-UO-Commands-22#entry-api-uo-loadhotkeys) — Загружает сохранённые макросы и горячие клавиши.
- [UO.LOSOptions](RU-UO-Commands-21#entry-api-uo-losoptions) — Читает или сохраняет локальную маску параметров LOS runtime.
- [UO.LowJournal](RU-UO-Commands-22#entry-api-uo-lowjournal) — Возвращает минимальный доступный индекс журнала.
- [UO.Luck](RU-UO-Commands-22#entry-api-uo-luck) — Читает счётчик статуса своего персонажа: очки удачи.

<a name="uo-letter-m"></a>

## M

- [UO.MakeFakeItem](RU-UO-Commands-22#entry-api-uo-makefakeitem) — Создаёт или изменяет только локальный предмет клиента.
- [UO.Mana](RU-UO-Commands-22#entry-api-uo-mana) — Читает текущую ману из локальной модели.
- [UO.MassMove](RU-UO-Commands-22#entry-api-uo-massmove) — Включает одноразовый массовый перенос предметов выбранного типа.
- [UO.MassPriceMove](RU-UO-Commands-23#entry-api-uo-masspricemove) — Включает массовый перенос предметов одного TYPE с автоматическим назначением цены в инвентаре своего вендора.
- [UO.MaxHP](RU-UO-Commands-23#entry-api-uo-maxhp) — Читает максимальное здоровье из локальной модели.
- [UO.MaxLife](RU-UO-Commands-23#entry-api-uo-maxlife) — Читает максимальное здоровье из локальной модели.
- [UO.MaxMana](RU-UO-Commands-23#entry-api-uo-maxmana) — Читает максимальную ману из локальной модели.
- [UO.MaxStam](RU-UO-Commands-23#entry-api-uo-maxstam) — Читает максимальную выносливость из локальной модели.
- [UO.MaxStamina](RU-UO-Commands-23#entry-api-uo-maxstamina) — Читает максимальную выносливость из локальной модели.
- [UO.MaxWeight](RU-UO-Commands-23#entry-api-uo-maxweight) — Читает счётчик статуса своего персонажа: максимальный вес в stones.
- [UO.MenuHookPresent](RU-UO-Commands-23#entry-api-uo-menuhookpresent) — `UO.MenuHookPresent()` удаляет истёкшие регистрации и возвращает `1`, если в клиенте есть хотя бы одно действующее правило любого владельца, иначе `0`.
- [UO.MenuPresent](RU-UO-Commands-23#entry-api-uo-menupresent) — MenuPresent прямо вызывает WaitingMenu.
- [UO.Messenger](RU-UO-Commands-23#entry-api-uo-messenger) — Создаёт объект для текстовых уведомлений и приёма сообщений Telegram, Discord или Viber.
- [UO.MFGI](RU-UO-Commands-22#entry-api-uo-mfgi) — Печатает текущий список результатов поиска.
- [UO.MobileCanBeRenamed](RU-UO-Commands-23#entry-api-uo-mobilecanberenamed) — Проверяет известный клиенту признак возможности переименовать mobile.
- [UO.Morph](RU-UO-Commands-23#entry-api-uo-morph) — Локально меняет graphic текущего персонажа.
- [UO.Mount](RU-API-UO-Mount) — Mount и Dismount отправляют протокольный запрос использования объекта без ручного двойного клика и без превращения действия в атаку в war mode.
- [UO.Move](RU-API-UO-Move) — Текущее перемещение персонажа по карте клиента.
- [UO.moveBetweenTwoCorners](RU-UO-Commands-32#entry-api-uo-movebetweentwocorners) — Разрешение диагонали при двух заблокированных боковых клетках.
- [UO.MoveBoat](RU-UO-Commands-23#entry-api-uo-moveboat) — Запрашивает направление и скорость движения лодки.
- [UO.moveCheckStamina](RU-UO-Commands-32#entry-api-uo-movecheckstamina) — минимальная выносливость движения этого выполнения.
- [UO.moveExitOnDisconnect](RU-API-UO-moveExitOnDisconnect) — Прекращение/отказ движения при отключённом соединении.
- [UO.moveHeuristicMult](RU-UO-Commands-32#entry-api-uo-moveheuristicmult) — Множитель эвристики Pathfinder в процентах.
- [UO.moveHiddenObstacleRadius](RU-API-UO-moveHiddenObstacleRadius) — Читает или задаёт радиус обхода невидимых препятствий для текущего запуска. Начальное значение 10 клеток.
- [UO.MoveItem](RU-UO-Commands-23#entry-api-uo-moveitem) — Переносит один конкретный предмет/стек по serial: захват и сброс в контейнер либо на землю.
- [UO.MoveItems](RU-UO-Commands-23#entry-api-uo-moveitems) — Перекладывает все подходящие предметы непосредственно из одного контейнера в другой либо на землю.
- [UO.MoveOff](RU-UO-Commands-23#entry-api-uo-moveoff) — Меняет флаг MoveEnabled в состоянии runtime. Это не универсальная блокировка персонажа: MoveXYZ, Step и мышь не управляются этим флагом.
- [UO.MoveOn](RU-UO-Commands-23#entry-api-uo-moveon) — Меняет флаг MoveEnabled в состоянии runtime. Это не универсальная блокировка персонажа: MoveXYZ, Step и мышь не управляются этим флагом.
- [UO.moveOpenDoor](RU-UO-Commands-32#entry-api-uo-moveopendoor) — Попытки открыть двери по ходу движения.
- [UO.MoverStop](RU-UO-Commands-23#entry-api-uo-moverstop) — Останавливает автоматический маршрут Pathfinder.
- [UO.moveThroughCorner](RU-UO-Commands-33#entry-api-uo-movethroughcorner) — Разрешение диагонали между клетками при одной заблокированной боковой клетке.
- [UO.moveThroughNPC](RU-UO-Commands-33#entry-api-uo-movethroughnpc) — Разрешение попытки прохода сквозь персонажей.
- [UO.moveTurnCost](RU-UO-Commands-33#entry-api-uo-moveturncost) — Дополнительная стоимость изменения направления при поиске пути.
- [UO.MoveXY](RU-API-UO-MoveXY) — Перемещает персонажа к X/Y с пятью обязательными параметрами и ожидает результат. После пяти обязательных аргументов можно передать до восьми дополнительных аргументов в указанном порядке.
- [UO.MoveXYZ](RU-API-UO-MoveXYZ) — Перемещает персонажа к точке мира с отдельными допусками по горизонтали и высоте.
- [UO.Moving](RU-UO-Commands-23#entry-api-uo-moving) — Текущее перемещение персонажа по карте клиента.
- [UO.Msg](RU-UO-Commands-23#entry-api-uo-msg) — Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.

<a name="uo-letter-n"></a>

## N

- [UO.Name](RU-UO-Commands-23#entry-api-uo-name) — Читает имя персонажа.
- [UO.Notoriety](RU-UO-Commands-24#entry-api-uo-notoriety) — Читает репутацию персонажа из модели клиента.
- [UO.NumGumpButton](RU-UO-Commands-24#entry-api-uo-numgumpbutton) — Активирует существующую кнопку серверного гампа по строгому индексу окна и точному ButtonID.
- [UO.NumGumpCheckBox](RU-UO-Commands-24#entry-api-uo-numgumpcheckbox) — Устанавливает состояние флажка в серверном гампе по индексу.
- [UO.NumGumpRadiobutton](RU-UO-Commands-24#entry-api-uo-numgumpradiobutton) — Устанавливает состояние радиокнопки в серверном гампе по индексу.
- [UO.NumGumpTextEntry](RU-UO-Commands-24#entry-api-uo-numgumptextentry) — Устанавливает текст поля ввода в серверном гампе по индексу.

<a name="uo-letter-o"></a>

## O

- [UO.ObjAtLayer](RU-UO-Commands-24#entry-api-uo-objatlayer) — Находит предмет на указанном слое экипировки собственного персонажа.
- [UO.ObjAtLayerEx](RU-UO-Commands-24#entry-api-uo-objatlayerex) — Читает предмет/контейнер в заданном слое у указанного загруженного персонажа.
- [UO.ObstacleLookAhead](RU-UO-Commands-24#entry-api-uo-obstaclelookahead) — Без параметров читает; один параметр изменяет — проверка маршрута вперёд.
- [UO.ObstacleScanDistance](RU-UO-Commands-24#entry-api-uo-obstaclescandistance) — Без параметров читает; один параметр изменяет — боковой бюджет обхода.
- [UO.Online](RU-UO-Commands-24#entry-api-uo-online) — Проверяет, находится ли текущий сеанс в игровом мире и открыто ли его игровое соединение. Используйте перед действием персонажа или при ожидании входа.
- [UO.OpenContainer](RU-API-UO-OpenContainer) — Запрашивает открытие контейнера.
- [UO.OpenDoor](RU-UO-Commands-24#entry-api-uo-opendoor) — Запрашивает открывание двери перед персонажем.
- [UO.OpenIDE](RU-API-UO-OpenIDE) — Bridge.OpenIDE подготавливает requested path, затем Invoke вызывает BadNewbieScriptEditorGump.Open(_world,requested). Скрипт из файла не запускается командой OpenIDE.

<a name="uo-letter-p"></a>

## P

- [UO.Paralyzed](RU-UO-Commands-24#entry-api-uo-paralyzed) — Проверяет известный клиенту флаг паралича персонажа.
- [UO.PartyAcceptInvite](RU-UO-Commands-24#entry-api-uo-partyacceptinvite) — Принимает сохранённое приглашение в группу.
- [UO.PartyCanLootMe](RU-UO-Commands-24#entry-api-uo-partycanlootme) — Меняет разрешение участникам группы снимать вещи с трупа.
- [UO.PartyDeclineInvite](RU-UO-Commands-24#entry-api-uo-partydeclineinvite) — Отклоняет сохранённое приглашение в группу.
- [UO.PartyLeave](RU-UO-Commands-24#entry-api-uo-partyleave) — Запрашивает выход текущего персонажа из группы.
- [UO.PartyMembersList](RU-UO-Commands-24#entry-api-uo-partymemberslist) — Bridge фильтрует непустые записи Party.Members и сохраняет их serial в порядке списка.
- [UO.PartyPrivateMessageTo](RU-UO-Commands-24#entry-api-uo-partyprivatemessageto) — Отправляет приватное сообщение участнику группы.
- [UO.PartySay](RU-UO-Commands-24#entry-api-uo-partysay) — Отправляет сообщение всей группе.
- [UO.PauseResumeScript](RU-API-UO-PauseResumeScript) — Переключает ручную паузу одного активного запуска. Используйте для временной остановки добычи или другой процедуры без потери её текущего выполнения.
- [UO.PauseScriptsOnDisconnect](RU-API-UO-PauseScriptsOnDisconnect) — Без параметров читает; один параметр изменяет — пауза после потери соединения.
- [UO.PetsCurrent](RU-UO-Commands-24#entry-api-uo-petscurrent) — Помогает заранее решить, хватит ли персонажу места для следующего приручённого или призванного существа.
- [UO.PetsMax](RU-UO-Commands-24#entry-api-uo-petsmax) — Помогает заранее решить, хватит ли персонажу места для следующего приручённого или призванного существа.
- [UO.PhysicalResist](RU-UO-Commands-24#entry-api-uo-physicalresist) — Читает поле сопротивления текущего персонажа: физическая броня/сопротивление.
- [UO.Picking](RU-UO-Commands-24#entry-api-uo-picking) — Проверяет, занят ли курсор клиента поднятым предметом.
- [UO.PlayWav](RU-UO-Commands-24#entry-api-uo-playwav) — Воспроизводит локальный звуковой файл.
- [UO.Poison](RU-UO-Commands-24#entry-api-uo-poison) — Использует навык Poisoning, при необходимости на заданной цели.
- [UO.Poisoned](RU-UO-Commands-25#entry-api-uo-poisoned) — Проверяет отравление персонажа.
- [UO.PoisonResist](RU-UO-Commands-25#entry-api-uo-poisonresist) — Читает поле сопротивления текущего персонажа: яд.
- [UO.PredictedDirection](RU-UO-Commands-25#entry-api-uo-predicteddirection) — Читает прогнозируемую сторону направления после уже поставленных в очередь шагов персонажа.
- [UO.PredictedX](RU-UO-Commands-25#entry-api-uo-predictedx) — Читает прогнозируемую координату X после уже поставленных в очередь шагов персонажа.
- [UO.PredictedY](RU-UO-Commands-25#entry-api-uo-predictedy) — Читает прогнозируемую координату Y после уже поставленных в очередь шагов персонажа.
- [UO.PredictedZ](RU-UO-Commands-25#entry-api-uo-predictedz) — Читает прогнозируемую высоту Z после уже поставленных в очередь шагов персонажа.
- [UO.Press](RU-UO-Commands-25#entry-api-uo-press) — Синтезирует одно или несколько нажатий virtual-key.
- [UO.Print](RU-UO-Commands-25#entry-api-uo-print) — Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.
- [UO.PrivateGetTile](RU-UO-Commands-25#entry-api-uo-privategettile) — Ищет первый graphic в заданном диапазоне в локальной клетке.
- [UO.ProfileName](RU-API-UO-ProfileName) — Читает имя текущего профиля.
- [UO.ProfileShardName](RU-API-UO-ProfileShardName) — Читает имя шарда.
- [UO.ProxyIP](RU-UO-Commands-25#entry-api-uo-proxyip) — Читает адрес прокси текущего профиля, чтобы проверить выбранный маршрут перед подключением.
- [UO.ProxyPort](RU-UO-Commands-25#entry-api-uo-proxyport) — Читает порт прокси текущего профиля для проверки пары адрес/порт.

<a name="uo-letter-q"></a>

## Q

- [UO.QuestRequest](RU-UO-Commands-25#entry-api-uo-questrequest) — Запрашивает серверное меню заданий.

<a name="uo-letter-r"></a>

## R

- [UO.Race](RU-UO-Commands-25#entry-api-uo-race) — Читает расу персонажа из модели клиента.
- [UO.Random](RU-UO-Commands-25#entry-api-uo-random) — Возвращает случайное целое число. Новая форма UO.Random(min, max) выбирает число ОТ min ДО max включительно.
- [UO.RClick](RU-UO-Commands-25#entry-api-uo-rclick) — Синтезирует одиночное нажатие мыши: правая кнопка.
- [UO.RDblClick](RU-UO-Commands-25#entry-api-uo-rdblclick) — Синтезирует двойное нажатие мыши: правая кнопка.
- [UO.ReadStaticsXY](RU-UO-Commands-25#entry-api-uo-readstaticsxy) — Читает плоские static-записи текущей карты в клетке.
- [UO.ReceiveObjectName](RU-UO-Commands-25#entry-api-uo-receiveobjectname) — Запрашивает имя объекта single-click запросом.
- [UO.RemoveEarrings](RU-UO-Commands-25#entry-api-uo-removeearrings) — Запрашивает снятие предмета со слоя Ear.
- [UO.RemoveFigure](RU-UO-Commands-25#entry-api-uo-removefigure) — Удаляет локальную фигуру карты по её ID.
- [UO.RemoveFromParty](RU-UO-Commands-25#entry-api-uo-removefromparty) — Запрашивает удаление участника группы по serial.
- [UO.RemoveHat](RU-UO-Commands-25#entry-api-uo-removehat) — Запрашивает снятие предмета со слоя Hat.
- [UO.RemoveNeckless](RU-UO-Commands-25#entry-api-uo-removeneckless) — Запрашивает снятие предмета со слоя Neck.
- [UO.RemoveRing](RU-UO-Commands-25#entry-api-uo-removering) — Запрашивает снятие предмета со слоя Ring.
- [UO.RemoveUserStatic](RU-UO-Commands-25#entry-api-uo-removeuserstatic) — Удаляет пользовательскую static-запись по ID.
- [UO.Rename](RU-UO-Commands-25#entry-api-uo-rename) — Запрашивает изменение имени персонажа/питомца.
- [UO.RenameMobile](RU-UO-Commands-26#entry-api-uo-renamemobile) — Запрашивает изменение имени персонажа/питомца.
- [UO.ReqProfile](RU-UO-Commands-26#entry-api-uo-reqprofile) — Печатает известный profile-текст персонажа.
- [UO.RequestContextMenu](RU-UO-Commands-26#entry-api-uo-requestcontextmenu) — Запрашивает контекстное меню объекта.
- [UO.RequestStats](RU-UO-Commands-26#entry-api-uo-requeststats) — Запрашивает status персонажа по serial.
- [UO.ReqVirtuesGump](RU-UO-Commands-26#entry-api-uo-reqvirtuesgump) — Запрашивает окно добродетелей персонажа.
- [UO.Resend](RU-API-UO-Resend) — Посылает запрос повторной синхронизации мира.
- [UO.ResetProfile](RU-UO-Commands-26#entry-api-uo-resetprofile) — Сбрасывает активный профиль к значениям по умолчанию.
- [UO.ResistCold](RU-UO-Commands-26#entry-api-uo-resistcold) — Читает поле сопротивления текущего персонажа: холод.
- [UO.ResistEnergy](RU-UO-Commands-26#entry-api-uo-resistenergy) — Читает поле сопротивления текущего персонажа: энергия.
- [UO.ResistFire](RU-UO-Commands-26#entry-api-uo-resistfire) — Читает поле сопротивления текущего персонажа: огонь.
- [UO.ResistPhysical](RU-UO-Commands-26#entry-api-uo-resistphysical) — Читает поле сопротивления текущего персонажа: физическая броня/сопротивление.
- [UO.ResistPoison](RU-UO-Commands-26#entry-api-uo-resistpoison) — Читает поле сопротивления текущего персонажа: яд.

<a name="uo-letter-s"></a>

## S

- [UO.Salute](RU-UO-Commands-26#entry-api-uo-salute) — Запрашивает анимацию приветствия.
- [UO.SaveConfig](RU-UO-Commands-26#entry-api-uo-saveconfig) — Сохраняет текущий профиль ClassicUO.
- [UO.SaveHotkeys](RU-UO-Commands-26#entry-api-uo-savehotkeys) — Сохраняет макросы и горячие клавиши.
- [UO.Say](RU-UO-Commands-26#entry-api-uo-say) — Отправляет обычную речь персонажа серверу: например, обращение к банкиру или команду питомцу.
- [UO.SayU](RU-UO-Commands-26#entry-api-uo-sayu) — Отправляет обычную речь персонажа серверу: например, обращение к банкиру или команду питомцу.
- [UO.ScanInt](RU-UO-Commands-26#entry-api-uo-scanint) — Находит первое подписанное double/hex-число в строке, начиная с позиции.
- [UO.SelectGump](RU-UO-Commands-26#entry-api-uo-selectgump) — Выбирает существующий серверный gump для последующих обращений.
- [UO.SelectIgnoreList](RU-UO-Commands-26#entry-api-uo-selectignorelist) — Переключает активный именованный фильтр поиска. Полезно менять набор исключений между добычей, сортировкой и выбором цели без удаления сохранённых правил. Сам поиск эта команда не выполняет.
- [UO.Self](RU-UO-Commands-26#entry-api-uo-self) — Возвращает ID текущего персонажа.
- [UO.Sell](RU-UO-Commands-26#entry-api-uo-sell) — Создаёт, обновляет или удаляет правило в списке default этого выполнения. Новое правило включено, но выключенный список автоматически не включается. Графический профиль не изменяется.
- [UO.SendGumpSelect](RU-UO-Commands-26#entry-api-uo-sendgumpselect) — Отправляет ButtonID для выбранного серверного гампа.
- [UO.SendShopReply](RU-UO-Commands-26#entry-api-uo-sendshopreply) — Отправляет выбор товаров последнему активному предложению NPC-продавца. Направление сделки определяется предложением: покупка у NPC или продажа ему.
- [UO.ServerPrint](RU-UO-Commands-26#entry-api-uo-serverprint) — Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.
- [UO.Set](RU-UO-Commands-26#entry-api-uo-set) — Меняет одну из трёх legacy-настроек.
- [UO.SetARExtParams](RU-UO-Commands-27#entry-api-uo-setarextparams) — Задаёт сервер из списка шардов и персонажа для последующего входа. Полезно, когда скрипт должен переподключиться определённым персонажем того же аккаунта.
- [UO.SetArm](RU-UO-Commands-27#entry-api-uo-setarm) — Запоминает текущие оружие и щит в именованном наборе.
- [UO.SetARStatus](RU-UO-Commands-27#entry-api-uo-setarstatus) — Включает или выключает автоматическое переподключение.
- [UO.SetAutoBuyDelay](RU-UO-Commands-27#entry-api-uo-setautobuydelay) — задержка автоматической покупки.
- [UO.SetAutoSellDelay](RU-UO-Commands-27#entry-api-uo-setautoselldelay) — задержка автоматической продажи.
- [UO.SetBadLocation](RU-UO-Commands-27#entry-api-uo-setbadlocation) — Добавляет X/Y в список запрещённых клеток для следующих маршрутов MoveXY, MoveXYZ и запросов GetPathArray/GetPathArray3D.
- [UO.SetBadObject](RU-UO-Commands-27#entry-api-uo-setbadobject) — Исключает из следующих маршрутов и запросов пути клетки вокруг загруженных предметов мира, выбранных по graphic и hue.
- [UO.SetCatchBag](RU-UO-Commands-27#entry-api-uo-setcatchbag) — Выбирает контейнер, куда `Grab` будет переносить предметы.
- [UO.SetClassMask](RU-UO-Commands-27#entry-api-uo-setclassmask) — Создаёт или заменяет собственный класс экипировки для classMask в UO.AttackNearest. Вы выбираете имя и graphic/type вещей; встроенные названия профессий не требуются.
- [UO.SetContextMenuHook](RU-UO-Commands-27#entry-api-uo-setcontextmenuhook) — Регистрирует одноразовый выбор пункта контекстного меню.
- [UO.SetDefault](RU-UO-Commands-27#entry-api-uo-setdefault) — Сохраняет именованный alias serial в состоянии runtime.
- [UO.SetDress](RU-UO-Commands-27#entry-api-uo-setdress) — Запоминает текущие надетые одежду и доспехи для последующего восстановления.
- [UO.SetDressSpeed](RU-UO-Commands-27#entry-api-uo-setdressspeed) — Задаёт паузу между запросами переодевания.
- [UO.SetEasyUO](RU-UO-Commands-27#entry-api-uo-seteasyuo) — Записывает строковое значение в Windows registry EasyUO.
- [UO.SetEvent](RU-UO-Commands-27#entry-api-uo-setevent) — Включает или выключает наблюдение за изменениями состояния персонажа и позволяет выбрать одноразовую либо повторяющуюся реакцию.
- [UO.SetEventProc](RU-UO-Commands-27#entry-api-uo-seteventproc) — Назначает процедуру, которую клиент будет запускать при изменении наблюдаемого состояния: например, при потере здоровья, изменении маны или появлении нового mobile.
- [UO.SetGlobal](RU-API-UO-SetGlobal) — Записывает текст по ключу в общее хранилище скриптов и профилей.
- [UO.SetGlobalShared](RU-API-UO-SetGlobalShared) — Записывает текст по ключу в общее хранилище скриптов и профилей.
- [UO.SetGump](RU-UO-Commands-27#entry-api-uo-setgump) — Меняет поле существующего серверного gump.
- [UO.SetJournalLine](RU-UO-Commands-27#entry-api-uo-setjournalline) — Изменяет текст строки; отдельная одноаргументная форма задаёт нижнюю границу поиска.
- [UO.SetMulPath](RU-UO-Commands-27#entry-api-uo-setmulpath) — Сохраняет строку пути mulPath в runtime.
- [UO.SetPauseScriptOnDisconnectStatus](RU-UO-Commands-27#entry-api-uo-setpausescriptondisconnectstatus) — Меняет политику паузы текущего C# владельца при потере соединения.
- [UO.SetRec](RU-UO-Commands-27#entry-api-uo-setrec) — Готовит запись следующей legacy-команды UO.
- [UO.SetReceivingContainer](RU-UO-Commands-28#entry-api-uo-setreceivingcontainer) — Задаёт контейнер приёма для будущего Grab.
- [UO.SetRunMountTimer](RU-UO-Commands-28#entry-api-uo-setrunmounttimer) — Задаёт интервал шага бега верхом. Используйте для намеренного замедления или возврата к стандартной скорости. Ускорить движение сверх стандартного темпа этой командой нельзя.
- [UO.SetRunUnmountTimer](RU-UO-Commands-28#entry-api-uo-setrununmounttimer) — Задаёт интервал шага бега пешком. Используйте для намеренного замедления или возврата к стандартной скорости. Ускорить движение сверх стандартного темпа этой командой нельзя.
- [UO.SetScriptName](RU-UO-Commands-28#entry-api-uo-setscriptname) — Меняет отображаемое имя одного активного запуска. Помогает различать выполняющиеся задачи в списке и через GetScriptName.
- [UO.SetSeason](RU-UO-Commands-28#entry-api-uo-setseason) — Локально меняет отображаемый сезон.
- [UO.SetShowZ](RU-UO-Commands-28#entry-api-uo-setshowz) — Меняет локальный флаг showZ runtime.
- [UO.SetSilentMode](RU-UO-Commands-28#entry-api-uo-setsilentmode) — Меняет локальный флаг SilentMode runtime.
- [UO.SetSkillLockState](RU-UO-Commands-28#entry-api-uo-setskilllockstate) — Запрашивает изменение режима навыка.
- [UO.SetStatLockState](RU-UO-Commands-28#entry-api-uo-setstatlockstate) — Запрашивает изменение режима характеристики.
- [UO.SetStatState](RU-UO-Commands-28#entry-api-uo-setstatstate) — Запрашивает изменение режима характеристики.
- [UO.SetWalkMountTimer](RU-UO-Commands-28#entry-api-uo-setwalkmounttimer) — Задаёт интервал шага ходьбы верхом. Используйте для намеренного замедления или возврата к стандартной скорости. Ускорить движение сверх стандартного темпа этой командой нельзя.
- [UO.SetWalkUnmountTimer](RU-UO-Commands-28#entry-api-uo-setwalkunmounttimer) — Задаёт интервал шага ходьбы пешком. Используйте для намеренного замедления или возврата к стандартной скорости. Ускорить движение сверх стандартного темпа этой командой нельзя.
- [UO.SetWarMode](RU-UO-Commands-28#entry-api-uo-setwarmode) — Запрашивает боевой или мирный режим персонажа.
- [UO.Sex](RU-UO-Commands-28#entry-api-uo-sex) — Читает код пола и расы из модели клиента.
- [UO.ShardName](RU-API-UO-ShardName) — Читает имя шарда.
- [UO.ShardPath](RU-API-UO-ShardPath) — Читает путь текущего профиля.
- [UO.Shop](RU-UO-Commands-28#entry-api-uo-shop) — Печатает локальный список торговых строк.
- [UO.ShowJournal](RU-UO-Commands-28#entry-api-uo-showjournal) — Открывает локальное окно журнала клиента.
- [UO.ShutdownWindows](RU-UO-Commands-28#entry-api-uo-shutdownwindows) — Всегда отклоняет попытку выключения Windows из скрипта.
- [UO.SingleProcedureExecution](RU-API-UO-SingleProcedureExecution) — Без параметров читает; один параметр изменяет — допуск одной процедуры.
- [UO.SingleProcedurePerFile](RU-API-UO-SingleProcedurePerFile) — Без параметров читает; один параметр изменяет — последовательные процедуры одного файла.
- [UO.SkillLockState](RU-UO-Commands-28#entry-api-uo-skilllockstate) — Запрашивает изменение режима навыка.
- [UO.SkillVal](RU-UO-Commands-28#entry-api-uo-skillval) — Читает legacy-значение навыкa или его режим/прирост.
- [UO.Snap](RU-UO-Commands-28#entry-api-uo-snap) — Сохраняет снимок графического окна клиента.
- [UO.Snoop](RU-UO-Commands-28#entry-api-uo-snoop) — Использует контейнер/объект, обычно запрашивая его открытие.
- [UO.Sound](RU-UO-Commands-28#entry-api-uo-sound) — Воспроизводит звук по ID из ресурсов клиента.
- [UO.Specmove](RU-UO-Commands-28#entry-api-uo-specmove) — Передаёт один запрос шага напрямую bridge.
- [UO.Stam](RU-UO-Commands-28#entry-api-uo-stam) — Читает текущую выносливость из локальной модели.
- [UO.Stamina](RU-UO-Commands-29#entry-api-uo-stamina) — Читает текущую выносливость из локальной модели.
- [UO.StartScript](RU-UO-Commands-29#entry-api-uo-startscript) — Запускает скрипт C# по пути и возвращает число активных запусков или код ошибки.
- [UO.StealthCnt](RU-UO-Commands-29#entry-api-uo-stealthcnt) — Читает локальный счётчик смещения персонажа в скрытности.
- [UO.Step](RU-UO-Commands-29#entry-api-uo-step) — Запрашивает одиночный шаг/поворот и, если был отправлен шаг, ждёт подтверждение сервера.
- [UO.StepQ](RU-UO-Commands-29#entry-api-uo-stepq) — Запрашивает один шаг через очередь; дополнительная форма может ждать освобождения очереди и подтверждения.
- [UO.StopAllScripts](RU-UO-Commands-29#entry-api-uo-stopallscripts) — Работает только с запусками текущего сеанса. Открытая вкладка без выполнения не является активным запуском. Остановка не удаляет исходный файл и не отключает соединение с сервером.
- [UO.StopBoat](RU-UO-Commands-29#entry-api-uo-stopboat) — Запрашивает остановку движения лодки.
- [UO.StopScript](RU-UO-Commands-29#entry-api-uo-stopscript) — Запрашивает отмену одного активного запуска, в том числе стоящего на паузе. Используйте, когда работу этого запуска нужно закончить, а не продолжить позже.
- [UO.Str](RU-API-UO-Str) — Читает текущую силу (Strength) персонажа.
- [UO.Strength](RU-UO-Commands-29#entry-api-uo-strength) — Читает текущую силу (Strength, Str) персонажа.
- [UO.SubExists](RU-UO-Commands-29#entry-api-uo-subexists) — Проверяет, зарегистрирован ли C#-делегат с указанным именем в текущем выполнении.

<a name="uo-letter-t"></a>

## T

- [UO.Target](RU-UO-Commands-29#entry-api-uo-target) — Отменяет/ставит ожидаемую цель либо отправляет явный target-пакет.
- [UO.TargetByResource](RU-UO-Commands-29#entry-api-uo-targetbyresource) — Ищет предмет по graphic, готовит заданную цель и использует найденный предмет.
- [UO.TargetID](RU-UO-Commands-29#entry-api-uo-targetid) — Читает идентификатор текущего курсора цели.
- [UO.Targeting](RU-UO-Commands-29#entry-api-uo-targeting) — Проверяет наличие активного курсора выбора цели в клиенте.
- [UO.TargetPresent](RU-API-UO-TargetPresent) — Проверяет наличие активного курсора выбора цели в клиенте.
- [UO.TargetToObject](RU-API-UO-TargetToObject) — Немедленно отвечает на уже активный серверный прицел serial объекта.
- [UO.TargetToTile](RU-API-UO-TargetToTile) — Немедленно отвечает на уже активный серверный прицел координатами тайла.
- [UO.TargetToXYZ](RU-UO-Commands-29#entry-api-uo-targettoxyz) — Немедленно отвечает на уже активный серверный прицел координатами тайла.
- [UO.Terminate](RU-UO-Commands-29#entry-api-uo-terminate) — Запрашивает остановку указанного, последнего либо всех запусков.
- [UO.TerminateAll](RU-UO-Commands-29#entry-api-uo-terminateall) — Запрашивает остановку всех текущих запусков в сеансе.
- [UO.TextClear](RU-UO-Commands-29#entry-api-uo-textclear) — Очищает буфер локального текстового окна.
- [UO.TextClose](RU-UO-Commands-29#entry-api-uo-textclose) — Закрывает локальное текстовое окно, сохраняя буфер.
- [UO.TextOpen](RU-UO-Commands-29#entry-api-uo-textopen) — Открывает локальное текстовое окно.
- [UO.TextPrint](RU-UO-Commands-29#entry-api-uo-textprint) — Добавляет строку в локальное текстовое окно и открывает его.
- [UO.TicksAnim](RU-API-UO-TicksAnim) — Читает сохранённую отметку TicksAnim.
- [UO.TicksDead](RU-UO-Commands-29#entry-api-uo-ticksdead) — Читает или впервые устанавливает отметку замеченной смерти.
- [UO.TicksSkill](RU-API-UO-TicksSkill) — Читает сохранённую отметку TicksSkill.
- [UO.TicksSpell](RU-API-UO-TicksSpell) — Читает сохранённую отметку TicksSpell.
- [UO.TicksTarget](RU-UO-Commands-29#entry-api-uo-tickstarget) — Читает отметку времени последней подготовки цели через WaitTargetObject/WaitTargetTile и их вызывающие оболочки.
- [UO.TicksUse](RU-API-UO-TicksUse) — Читает сохранённую отметку TicksUse.
- [UO.Time](RU-UO-Commands-30#entry-api-uo-time) — Читает местное время суток компьютера числом HHMMSS. Удобна для выбора разрешённого времени работы, не для измерения длительности.
- [UO.Timer](RU-UO-Commands-30#entry-api-uo-timer) — Читает время работы текущего runtime в десятых долях секунды. Подходит для собственных задержек и отметок действий.
- [UO.ToggleFly](RU-UO-Commands-30#entry-api-uo-togglefly) — Запрашивает переключение полёта собственного Gargoyle: с земли — в полёт, из полёта — на землю.
- [UO.Track](RU-UO-Commands-30#entry-api-uo-track) — Создаёт или убирает локальную стрелку к координатам. Помогает отметить место возвращения. Не запускает навык Tracking, не ищет существ и не перемещает персонажа.
- [UO.TradeCheck](RU-UO-Commands-30#entry-api-uo-tradecheck) — Читает флажки согласия; трёхпараметровая форма также изменяет собственный флажок.
- [UO.TradeContainer](RU-UO-Commands-30#entry-api-uo-tradecontainer) — Возвращает serial своего контейнера обмена как hex-строку.
- [UO.TradeCount](RU-UO-Commands-30#entry-api-uo-tradecount) — Возвращает количество открытых окон обмена.
- [UO.TradeName](RU-UO-Commands-30#entry-api-uo-tradename) — Возвращает имя партнёра из окна обмена по индексу от нуля.
- [UO.TradeOpponent](RU-UO-Commands-30#entry-api-uo-tradeopponent) — Возвращает serial контейнера партнёра как hex-строку; это не ID персонажа.

<a name="uo-letter-u"></a>

## U

- [UO.Undress](RU-UO-Commands-30#entry-api-uo-undress) — Снимает одежду и доспехи со слоёв 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Руки, волосы, бороду, рюкзак, верховое животное и банк не затрагивает.
- [UO.Unequip](RU-UO-Commands-30#entry-api-uo-unequip) — Снимает свою вещь с указанного слоя в собственный рюкзак.
- [UO.UnequipItems](RU-UO-Commands-30#entry-api-uo-unequipitems) — Снимает перечисленные собственные надетые вещи в рюкзак. ID чужой вещи не снимает вашу вещь с того же слоя.
- [UO.UnsetArm](RU-UO-Commands-30#entry-api-uo-unsetarm) — Удаляет запись именованного набора оружия, не разоружая персонажа.
- [UO.UnsetCatchBag](RU-UO-Commands-30#entry-api-uo-unsetcatchbag) — Очищает контейнер приёма для Grab.
- [UO.UnsetDress](RU-UO-Commands-30#entry-api-uo-unsetdress) — Удаляет запись именованного набора одежды, не снимая вещи.
- [UO.UnsetReceivingContainer](RU-UO-Commands-30#entry-api-uo-unsetreceivingcontainer) — Очищает сохранённый контейнер приёма.
- [UO.UOAMessage](RU-UO-Commands-30#entry-api-uo-uoamessage) — Печатает локальное сообщение в ClassicUO с hue, установленным UO.FontColor. Подходит для уведомлений скрипта о запасах, состоянии маршрута или завершении этапа.
- [UO.UOSay](RU-UO-Commands-30#entry-api-uo-uosay) — Отправляет обычную речь персонажа серверу: например, обращение к банкиру или команду питомцу.
- [UO.UOSayColor](RU-UO-Commands-30#entry-api-uo-uosaycolor) — Отправляет обычную речь персонажа серверу: например, обращение к банкиру или команду питомцу.
- [UO.UpdateFigure](RU-UO-Commands-30#entry-api-uo-updatefigure) — Заменяет описание существующей локальной фигуры карты.
- [UO.UpdateObject](RU-UO-Commands-30#entry-api-uo-updateobject) — Запрашивает обновление уже загруженного объекта.
- [UO.UseAbility](RU-UO-Commands-30#entry-api-uo-useability) — Запрашивает способность, доступную текущему оружию.
- [UO.UseFromGround](RU-UO-Commands-31#entry-api-uo-usefromground) — Ищет объект заданного graphic на земле/в мире и сразу вызывает его применение.
- [UO.UseItemOnMobile](RU-UO-Commands-31#entry-api-uo-useitemonmobile) — Готовит цель персонажа и использует предмет.
- [UO.UseObject](RU-UO-Commands-31#entry-api-uo-useobject) — Запрашивает использование объекта по serial. Bridge вызывает GameActions.DoubleClick; предмет не ищется по type.
- [UO.UseOtherPaperdollScroll](RU-UO-Commands-31#entry-api-uo-useotherpaperdollscroll) — Использует указанный serial через bridge.UseObject, обычно открывая paperdoll персонажа.
- [UO.UsePrimaryAbility](RU-UO-Commands-31#entry-api-uo-useprimaryability) — Вызывает основную способность оружия.
- [UO.UseProxy](RU-UO-Commands-31#entry-api-uo-useproxy) — Проверяет, настроено ли подключение этого сеанса через прокси.
- [UO.UseRec](RU-UO-Commands-31#entry-api-uo-userec) — Повторяет сохранённую legacy-команду UO.
- [UO.UserObject](RU-UO-Commands-31#entry-api-uo-userobject) — Разрешает serialOrName через GetObject и вызывает UseObject. Строковое имя — алиас объекта, не имя graphic/type.
- [UO.UserStaticExists](RU-UO-Commands-31#entry-api-uo-userstaticexists) — Проверяет наличие ID в пользовательских static-записях.
- [UO.UseSecondaryAbility](RU-UO-Commands-31#entry-api-uo-usesecondaryability) — Вызывает дополнительную способность оружия.
- [UO.UseSelfPaperdollScroll](RU-UO-Commands-31#entry-api-uo-useselfpaperdollscroll) — Использует текущего персонажа, обычно открывая paperdoll.
- [UO.UseSkill](RU-UO-Commands-31#entry-api-uo-useskill) — Просит сервер применить навык по названию.
- [UO.UseType](RU-UO-Commands-31#entry-api-uo-usetype) — Находит один предмет нужного graphic/type и применяет его.
- [UO.UseVirtue](RU-UO-Commands-31#entry-api-uo-usevirtue) — Запрашивает применение добродетели.
- [UO.UseWorldObject](RU-UO-Commands-31#entry-api-uo-useworldobject) — Разрешает serialOrName через GetObject и вызывает UseObject. Строковое имя — алиас объекта, не имя graphic/type.

<a name="uo-letter-v"></a>

## V

- [UO.VendorMenu](RU-UO-Commands-31#entry-api-uo-vendormenu) — Использует продавца либо регистрирует постоянный menu hook.
- [UO.Version](RU-UO-Commands-31#entry-api-uo-version) — Печатает название и версию runtime продукта.
- [UO.ViewRange](RU-UO-Commands-31#entry-api-uo-viewrange) — Без параметров читает; один параметр изменяет — запрошенная дальность видимости.

<a name="uo-letter-w"></a>

## W

- [UO.Wait](RU-API-UO-Wait) — Приостанавливает текущий скрипт на заданное число миллисекунд. Полезно между повторными проверками состояния, чтобы скрипт не крутил непрерывный цикл.
- [UO.WaitForClientTargetResponse](RU-UO-Commands-31#entry-api-uo-waitforclienttargetresponse) — Ждёт завершения локального выбора ClientRequestObjectTarget/ClientRequestTileTarget.
- [UO.WaitForTarget](RU-API-UO-WaitForTarget) — Ждёт появления активного курсора цели в пределах тайм-аута.
- [UO.WaitGump](RU-API-UO-WaitGump) — Регистрирует последовательность одноразовых ответов на кнопки. Скрипт продолжает работу сразу; отсутствие окна не вызывает 30-секундную задержку.
- [UO.WaitGumpCheck](RU-UO-Commands-31#entry-api-uo-waitgumpcheck) — Меняет до трёх полей checkbox у текущего gump.
- [UO.WaitGumpEntry](RU-UO-Commands-31#entry-api-uo-waitgumpentry) — Меняет до трёх полей textentry у текущего gump.
- [UO.Waiting](RU-UO-Commands-32#entry-api-uo-waiting) — Проверяет, остались ли подготовленные ответы в очереди target.
- [UO.WaitingForJournalText](RU-API-UO-WaitingForJournalText) — Ожидает текст с дополнительными режимами сравнения и необязательным запуском навыка/предмета.
- [UO.WaitingForMenu](RU-API-UO-WaitingForMenu) — Ограниченно ждёт нужное количество появлений server menu.
- [UO.WaitingMenu](RU-UO-Commands-32#entry-api-uo-waitingmenu) — Читает _world.ServerMenus.Snapshot().Length != 0.
- [UO.WaitJournalLine](RU-UO-Commands-31#entry-api-uo-waitjournalline) — Ожидает подходящее сообщение в локальном журнале.
- [UO.WaitJournalLineSystem](RU-UO-Commands-31#entry-api-uo-waitjournallinesystem) — Ожидает подходящее сообщение с именем автора System.
- [UO.WaitMenu](RU-UO-Commands-32#entry-api-uo-waitmenu) — Каждая пара заголовок/пункт добавляет одно одноразовое правило; формы с 2/4/6 аргументами создают соответственно 1/2/3 правила.
- [UO.WaitTarget](RU-UO-Commands-32#entry-api-uo-waittarget) — Ставит serial в очередь следующего target-запроса, либо выбирает цель по фильтрам.
- [UO.WaitTargetGround](RU-UO-Commands-32#entry-api-uo-waittargetground) — Ищет предмет по graphic/hue и ставит его в очередь следующей цели.
- [UO.WaitTargetLast](RU-UO-Commands-32#entry-api-uo-waittargetlast) — Готовит ответ на следующий серверный прицел через алиас lasttarget.
- [UO.WaitTargetObject](RU-UO-Commands-32#entry-api-uo-waittargetobject) — Готовит один или два последовательных ответа serial на серверные прицелы.
- [UO.WaitTargetObjectType](RU-UO-Commands-32#entry-api-uo-waittargetobjecttype) — Готовит две последовательные цели: заданный объект и найденный предмет на земле.
- [UO.WaitTargetSelf](RU-UO-Commands-32#entry-api-uo-waittargetself) — Готовит ответ на следующий серверный прицел через алиас self.
- [UO.WaitTargetTile](RU-UO-Commands-32#entry-api-uo-waittargettile) — Готовит координатную цель с необязательной графикой тайла.
- [UO.WaitTargetType](RU-UO-Commands-32#entry-api-uo-waittargettype) — Ищет предмет по graphic/hue и ставит его в очередь следующей цели.
- [UO.WaitTargetXYZ](RU-UO-Commands-32#entry-api-uo-waittargetxyz) — Готовит координатную цель с graphic=0 для следующего серверного прицела.
- [UO.WaitTextEntry](RU-UO-Commands-32#entry-api-uo-waittextentry) — Пытается записать текст в textentry текущего gump.
- [UO.WarMode](RU-UO-Commands-32#entry-api-uo-warmode) — Читает или запрашивает боевой режим персонажа.
- [UO.WarTargetID](RU-API-UO-WarTargetID) — Читает serial последней цели атаки.
- [UO.WearItem](RU-UO-Commands-32#entry-api-uo-wearitem) — Надевает выбранный предмет на числовой слой своего персонажа.
- [UO.Weight](RU-UO-Commands-32#entry-api-uo-weight) — Читает счётчик статуса своего персонажа: текущий вес в stones.
- [UO.WorldNum](RU-UO-Commands-32#entry-api-uo-worldnum) — Читает номер текущей карты из модели клиента.

<a name="uo-letter-x"></a>

## X

- [UO.X](RU-UO-Commands-32#entry-api-uo-x) — Читает координату X из модели клиента.

<a name="uo-letter-y"></a>

## Y

- [UO.Y](RU-UO-Commands-32#entry-api-uo-y) — Читает координату Y из модели клиента.

<a name="uo-letter-z"></a>

## Z

- [UO.Z](RU-UO-Commands-32#entry-api-uo-z) — Читает высоту Z из модели клиента.

<!-- GAMEPLAY-API -->

## Состояние выполнения и игровые настройки

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings)
