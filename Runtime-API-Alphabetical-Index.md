[Українська](Runtime-API-Alphabetical-Index) · [Русский](RU-Runtime-API-Alphabetical-Index) · [English](EN-Runtime-API-Alphabetical-Index) · [Deutsch](DE-Runtime-API-Alphabetical-Index) · [Français](FR-Runtime-API-Alphabetical-Index) · [Italiano](IT-Runtime-API-Alphabetical-Index) · [Español](ES-Runtime-API-Alphabetical-Index) · [繁體中文](ZH-TW-Runtime-API-Alphabetical-Index) · [日本語](JA-Runtime-API-Alphabetical-Index) · [한국어](KO-Runtime-API-Alphabetical-Index)

# Ігровий API UO: алфавітний покажчик

[Події ігрового клієнта](CSharp-Events#uo-client-events)



[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Усі зареєстровані C#-імена представлені окремими картками. Реєстр імені в C# значущий; сигнатура та допустимі значення наведені у картці.

[Коли використовувати команди UO](API-When-to-Use)

<!-- UO-ALPHABET-NAV -->
<!-- UO-PURPOSE-SUMMARIES -->

[A](#uo-letter-a) · [B](#uo-letter-b) · [C](#uo-letter-c) · [D](#uo-letter-d) · [E](#uo-letter-e) · [F](#uo-letter-f) · [G](#uo-letter-g) · [H](#uo-letter-h) · [I](#uo-letter-i) · [J](#uo-letter-j) · [K](#uo-letter-k) · [L](#uo-letter-l) · [M](#uo-letter-m) · [N](#uo-letter-n) · [O](#uo-letter-o) · [P](#uo-letter-p) · [Q](#uo-letter-q) · [R](#uo-letter-r) · [S](#uo-letter-s) · [T](#uo-letter-t) · [U](#uo-letter-u) · [V](#uo-letter-v) · [W](#uo-letter-w) · [X](#uo-letter-x) · [Y](#uo-letter-y) · [Z](#uo-letter-z)

<a name="uo-letter-a"></a>

## A

- [UO.ActivateHandle](UO-Topic-client-ui#uo-activatehandle) — Надсилає Windows/SDL запит підняти вікно поточного клієнта на передній план.
- [UO.AddChatUserIgnore](UO-Topic-speech-chat#uo-addchatuserignore) — Додає ім'я відправника до локального списку фільтрації повідомлень журналу. Фільтр діє у цьому клієнті і не надсилає запит на сервер.
- [UO.AddDir](UO-Topic-movement#uo-adddir) — Значення додається до списку `AddDir` поточного стану runtime. Сам виклик не передає пакет руху, не рухає персонажа та не має документованого публічного getter для читання цього списку.
- [UO.AddFigure](UO-Topic-client-ui#uo-addfigure) — Додає локальну фігуру на карту світу ClassicUO та повертає її ідентифікатор. Фігура зберігається на стороні клієнта, ігровий сервер не повідомляється.
- [UO.AddFindList](UO-Topic-search#uo-addfindlist) — Додає правило type/hue до іменованого набору для UO.FindList. Набір дозволяє повторно шукати кілька видів предметів або тіл mobiles і задавати пріоритет типів порядку додавання.
- [UO.AddGate](UO-Topic-magic#uo-addgate) — Значення додається до списку `AddGate` поточного стану runtime. У ClassicUO цей compatibility-list не викликає ігрову дію і немає документованого публічного getter для читання.
- [UO.AddGumpIgnoreByID](UO-Topic-gumps#uo-addgumpignorebyid) — Додає числовий ID gump у локальний список винятків, що використовується `UO.GetGumpInfo`.
- [UO.AddGumpIgnoreBySerial](UO-Topic-gumps#uo-addgumpignorebyserial) — Додає serial gump до локального списку винятків, що використовується `UO.GetGumpInfo`.
- [UO.AddIgnoreList](UO-Topic-search#uo-addignorelist) — Готує іменований набір речей, які треба пропускати під час пошуку: наприклад, не підбирати золото або не вибирати речі певного кольору.
- [UO.AddJournalIgnore](UO-Topic-journal#uo-addjournalignore) — Додає локальний фільтр для записів ігрового журналу ClassicUO.
- [UO.AddObject](UO-Topic-items#uo-addobject) — Зберігає названий serial об'єкта для подальшого використання скриптами. Двоххаргументна форма ставить об'єкт відразу; одноаргументна запускає вибір об'єкта курсором.
- [UO.AddRecall](UO-Topic-magic#uo-addrecall) — Значення додається до списку `AddRecall` поточного стану runtime. У ClassicUO цей compatibility-list сам не відправляє ігрові команди і не має документованого публічного getter для читання.
- [UO.AddStep](UO-Topic-movement#uo-addstep) — Кожен виклик додає рядкове представлення аргументу до списку `AddStep` поточного стану runtime. Ця legacy-запис не відправляє команду руху і не має публічного getter у поточній реалізації.
- [UO.AddToJournal](UO-Topic-journal#uo-addtojournal) — Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.
- [UO.AddToSystemJournal](UO-Topic-journal#uo-addtosystemjournal) — Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.
- [UO.AddToSystemJournalEx](UO-Topic-journal#uo-addtosystemjournalex) — Виводить локальний рядок у ігрове вікно та журнал із наближеним відображенням заданого оформлення. Корисно для помітних діагностичних повідомлень скрипта.
- [UO.AddType](UO-Topic-items#uo-addtype) — Зберігає зрозуміле ім'я для графічного типу предмета або mobile тіла.
- [UO.AddUserStatic](UO-Topic-world-geometry#uo-adduserstatic) — Додає запис користувача статика в локальний стан скриптів.
- [UO.Alarm](UO-Topic-sound-visual-environment#uo-alarm) — Друкує слово Alarm у локальний системний журнал ClassicUO. Використовуйте як замітку про умову в скрипті.
- [UO.Alive](UO-Topic-character#uo-alive) — Перевіряє наявність об'єкта без ознак смерті.
- [UO.AllPrice](UO-Topic-shops-vendors#uo-allprice) — Умикає автоматичне введення ціни після розміщення предмета в інвентарі власного торговця.
- [UO.AlwaysRun](UO-Topic-movement#uo-alwaysrun) — постійний біг цього виконання.
- [UO.ApiNameExists](UO-Topic-diagnostics-introspection#uo-apinameexists) — Перевіряє реєстрацію імені викликаної нативної функції.
- [UO.ApiParameterExists](UO-Topic-diagnostics-introspection#uo-apiparameterexists) — Перевіряє реєстрацію значення runtime чи іменованого об'єкта.
- [UO.ApiSignatureExists](UO-Topic-diagnostics-introspection#uo-apisignatureexists) — Перевіряє реєстрацію імені із заданим числом аргументів.
- [UO.Arm](UO-Topic-character#uo-arm) — Відновлює раніше збережений іменований набір зброї та щита.
- [UO.Armor](UO-Topic-character#uo-armor) — Читає поле опору поточного персонажа: фізична броня/опір.
- [UO.Attack](UO-Topic-combat#uo-attack) — Надсилає запит атаки на конкретний serial. Підходить, коли ціль вже обрана користувачем або знайдена іншою командою; самостійного пошуку по одягу/дистанції тут немає.
- [UO.AttackNearest](UO-Topic-combat#uo-attacknearest) — Вибирає одну потрібну бойову мету і передає її обробникові атаки.
- [UO.AutoBuy](UO-Topic-shops-vendors#uo-autobuy) — Створює, оновлює або видаляє правило в списку default цього виконання. Нове правило ввімкнене, але вимкнений список не вмикається автоматично. Налаштування графічного профілю не змінюються.
- [UO.AutoBuyDelay](UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) — Без параметрів читає; один параметр змінює — затримка автоматичної купівлі.
- [UO.AutoBuyEnabled](UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) — Без параметрів читає; один параметр змінює — автоматична купівля.
- [UO.AutoBuyEx](UO-Topic-shops-vendors#uo-autobuyex) — Створює, оновлює або видаляє правило в списку default цього виконання. Нове правило ввімкнене, але вимкнений список не вмикається автоматично. Налаштування графічного профілю не змінюються.
- [UO.AutoBuyLists](UO-Topic-gameplay-settings-Part-2#uo-autobuylists) — Без параметрів читає; один параметр змінює — списки правил купівлі.
- [UO.AutoBuyRules](UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) — Без параметрів читає; один параметр змінює — правила купівлі.
- [UO.AutoCloseDoorDelayMs](UO-Topic-gameplay-settings#uo-autoclosedoordelayms) — Без параметрів читає; один параметр змінює — затримка закриття дверей.
- [UO.AutoCloseDoors](UO-Topic-gameplay-settings#uo-autoclosedoors) — Без параметрів читає; один параметр змінює — закриття дверей позаду.
- [UO.AutoloadFile](UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) — Без параметрів читає; один параметр змінює — вибір стартового файлу.
- [UO.AutoLootBagSerial](UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) — Без параметрів читає; один параметр змінює — сумка для здобичі.
- [UO.AutoLootDelay](UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) — Без параметрів читає; один параметр змінює — затримка збирання здобичі.
- [UO.AutoLootEnabled](UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) — Без параметрів читає; один параметр змінює — автоматичне збирання здобичі.
- [UO.AutoLootFromGround](UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) — Без параметрів читає; один параметр змінює — збирання з землі.
- [UO.AutoLootLists](UO-Topic-gameplay-settings-Part-2#uo-autolootlists) — Без параметрів читає; один параметр змінює — списки правил здобичі.
- [UO.AutoLootRange](UO-Topic-gameplay-settings-Part-2#uo-autolootrange) — Без параметрів читає; один параметр змінює — радіус збирання здобичі.
- [UO.AutoLootRules](UO-Topic-gameplay-settings-Part-2#uo-autolootrules) — Без параметрів читає; один параметр змінює — правила здобичі.
- [UO.AutoMenu](UO-Topic-menus-context-menus#uo-automenu) — На кожному оновленні клієнт шукає відкрите меню з підрядком `prompt` у заголовку та пункт із підрядком `choice`, без урахування регістру.
- [UO.AutoNavigateAroundObstacles](UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) — Без параметрів читає; один параметр змінює — обхід перешкод у командах Step.
- [UO.AutoSell](UO-Topic-shops-vendors#uo-autosell) — Створює, оновлює або видаляє правило в списку default цього виконання. Нове правило ввімкнене, але вимкнений список не вмикається автоматично. Налаштування графічного профілю не змінюються.
- [UO.AutoSellDelay](UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) — Без параметрів читає; один параметр змінює — затримка автоматичного продажу.
- [UO.AutoSellEnabled](UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) — Без параметрів читає; один параметр змінює — автоматичний продаж.
- [UO.AutoSellLists](UO-Topic-gameplay-settings-Part-2#uo-autoselllists) — Без параметрів читає; один параметр змінює — списки правил продажу.
- [UO.AutoSellRules](UO-Topic-gameplay-settings-Part-2#uo-autosellrules) — Без параметрів читає; один параметр змінює — правила продажу.

<a name="uo-letter-b"></a>

## B

- [UO.Backpack](UO-Topic-containers#uo-backpack) — Повертає ID одягненого рюкзака поточного персонажа.
- [UO.BandageSelf](UO-Topic-combat#uo-bandageself) — Ставить персонажа як UO.Wait-target і використовує на собі бинт типу `0x0E21`, вибраний з рюкзака. Операція надсилається клієнтом і виконується сервером асинхронно.
- [UO.BookClearText](UO-Topic-books#uo-bookcleartext) — Видаляє текст усіх сторінок відкритої книги, що редагується, зберігаючи заголовок і автора.
- [UO.BookGetPageText](UO-Topic-books#uo-bookgetpagetext) — Читає текст однієї сторінки останньої відкритої книги.
- [UO.BookSetHeader](UO-Topic-books#uo-booksetheader) — Задає заголовок і автора відкритої книги, що редагується.
- [UO.BookSetPageText](UO-Topic-books#uo-booksetpagetext) — Замінює текст однієї сторінки відкритої книги, що редагується.
- [UO.BookSetText](UO-Topic-books#uo-booksettext) — Записує текст з першої сторінки відкритої книги, що редагується.
- [UO.Bow](UO-Topic-speech-chat#uo-bow) — Відправляє дію персонажа bow через GameActions.EmoteAction.
- [UO.Buy](UO-Topic-shops-vendors#uo-buy) — Створює, оновлює або видаляє правило в списку default цього виконання. Нове правило ввімкнене, але вимкнений список не вмикається автоматично. Налаштування графічного профілю не змінюються.

<a name="uo-letter-c"></a>

## C

- [UO.CalcDir](UO-Topic-movement#uo-calcdir) — Обчислює напрямок від однієї світової точки до іншої. Персонаж у своїй не пересувається.
- [UO.CallSub](UO-Topic-scripts-runtime#uo-callsub) — Запускає C#-делегат, заздалегідь зареєстрований у поточному виконанні через RegisterRoutine(name, handler).
- [UO.CancelAllMenuHooks](UO-Topic-menus-context-menus#uo-cancelallmenuhooks) — Видаляє всі зареєстровані автоматичні hooks старих серверних меню клієнта.
- [UO.CancelGump](UO-Topic-gumps#uo-cancelgump) — Закриває вибраний серверний gump через сумісний резолвер CloseSimpleGump.
- [UO.CancelMenu](UO-Topic-menus-context-menus#uo-cancelmenu) — Видаляє всі зареєстровані автоматичні hooks старих серверних меню клієнта.
- [UO.CancelMove](UO-Topic-movement#uo-cancelmove) — Відключає дозвіл подальшого руху скриптом через MoveOff.
- [UO.CancelTarget](UO-Topic-targeting#uo-canceltarget) — Скасує активний курсор та очищає підготовлені відповіді на приціл.
- [UO.CancelTrade](UO-Topic-trade#uo-canceltrade) — Скасує обраний обмін і закриває вікно.
- [UO.CancelWaitTarget](UO-Topic-targeting#uo-cancelwaittarget) — Очищає підготовлені відповіді приціл.
- [UO.CanChangeName](UO-Topic-mobiles#uo-canchangename) — Перевіряє відомий клієнту ознака можливості перейменувати mobile.
- [UO.Cast](UO-Topic-magic#uo-cast) — Запитує застосування заклинання за назвою.
- [UO.CastAbility](UO-Topic-magic#uo-castability) — Перемикає вибрану здатність поточної зброї через UseAbility: повторний виклик вже вибраної здатності знімає вибір.
- [UO.CastToObject](UO-Topic-magic#uo-casttoobject) — Ставить очікувану об'єктну мету і відправляє заклинання на ім'я або числове ID.
- [UO.ChangeJournalLength](UO-Topic-journal#uo-changejournallength) — Змінює межу історії журналів клієнта, що зберігається.
- [UO.ChangeProfile](UO-Topic-profiles-configuration#uo-changeprofile) — Змінює вибраний профіль наступного підключення самостійного клієнта, коли сесія вимкнена.
- [UO.CharacterTitle](UO-Topic-character#uo-charactertitle) — Читає титул персонажа.
- [UO.CharName](UO-Topic-character#uo-charname) — Читає ім'я персонажа.
- [UO.CharPrint](UO-Topic-client-ui#uo-charprint) — Створює видимий лише вам напис над завантаженим об’єктом: наприклад, позначку вибраної цілі або попередження над власним персонажем.
- [UO.CharTitle](UO-Topic-character#uo-chartitle) — Читає титул персонажа.
- [UO.CheckLag](UO-Topic-client-connection#uo-checklag) — Перевіряє, чи отримана свіжа відповідь ігрового сервера за відведений час. Зручна перед продовженням скрипта після затримки мережі.
- [UO.CheckLOS](UO-Topic-world-geometry#uo-checklos) — Перевіряє локальну прохідність лінії між двома точками карти через CheckPortableLineOfSight.
- [UO.CircleTrans](UO-Topic-client-ui#uo-circletrans) — Читає або змінює налаштування прозорості активного профілю.
- [UO.ClearBadLocationList](UO-Topic-search#uo-clearbadlocationlist) — Видаляє всі пари, збережені SetBadLocation.
- [UO.ClearBadObjectList](UO-Topic-search#uo-clearbadobjectlist) — Видаляє всі правила type/hue/radius, додані SetBadObject у поточному runtime.
- [UO.ClearChatUserIgnore](UO-Topic-speech-chat#uo-clearchatuserignore) — Видаляє всі реєстронезалежні фільтри імен відправників JournalManager.
- [UO.ClearClassMask](UO-Topic-combat#uo-clearclassmask) — Видаляє одне правило екіпіровки або всі правила поточного скриптового runtime. Корисно перед переналаштуванням наборів або вимкненням тимчасового пріоритету.
- [UO.ClearContextMenu](UO-Topic-menus-context-menus#uo-clearcontextmenu) — Видаляє поточну локальну модель контекстного меню.
- [UO.ClearFigures](UO-Topic-client-ui#uo-clearfigures) — Видаляє всі користувача фігури карти та їх записи runtime.
- [UO.ClearFindList](UO-Topic-search#uo-clearfindlist) — Видаляє визначення одного найменованого набору пошуку або всіх наборів AddFindList поточного runtime. Використовується перед повторним налаштуванням фільтрів, щоб правила не накопичувалися.
- [UO.ClearGumpsIgnore](UO-Topic-gumps#uo-cleargumpsignore) — Очищає обидва набори ігнорованих gump ID і gump serial runtime.
- [UO.ClearIgnoreList](UO-Topic-search#uo-clearignorelist) — Скидає винятки пошуку. З ім'ям лише один набір type/hue. Без аргументів — усі іменовані набори та всі serial, додані через Ignore. Корисно розпочати нове сортування із чистими правилами.
- [UO.ClearInfoWindow](UO-Topic-client-ui#uo-clearinfowindow) — Очищає рядки клієнтського текстового вікна.
- [UO.ClearJournal](UO-Topic-journal#uo-clearjournal) — Видаляє рядки із загального локального журналу.
- [UO.ClearJournalIgnore](UO-Topic-journal#uo-clearjournalignore) — Видаляє всі текстові фільтри JournalManager.
- [UO.ClearShopList](UO-Topic-shops-vendors#uo-clearshoplist) — Очищає правила купівлі й продажу цього власника та вимикає обидві автоматизації. Визначення списків і правила здобичі не очищаються. Команда не скасовує запит, уже надісланий серверу.
- [UO.ClearSystemJournal](UO-Topic-journal#uo-clearsystemjournal) — Видаляє рядки з іменем автора System.
- [UO.ClearUserStatics](UO-Topic-world-geometry#uo-clearuserstatics) — Видаляє всі власні static записи runtime і локальні статичні об'єкти менеджера.
- [UO.Click](UO-Topic-mouse-keyboard#uo-click) — Відправляє одиночне клацання по об'єкту через GameActions.SingleClick.
- [UO.ClickOnObject](UO-Topic-items#uo-clickonobject) — Відправляє одиночне клацання по об'єкту через GameActions.SingleClick.
- [UO.ClientHide](UO-Topic-client-ui#uo-clienthide) — Приховує по serial завантажений предмет або інший персонаж тільки у відображенні ClassicUO, включаючи контейнери, paperdoll і одягнені речі.
- [UO.ClientInfo](UO-Topic-diagnostics-introspection#uo-clientinfo) — Читає коротку інформацію про запущеного клієнта.
- [UO.ClientMarkChar](UO-Topic-client-ui#uo-clientmarkchar) — Оновлює клієнтські позначки LastTarget та/або LastAttack.
- [UO.ClientPath](UO-Topic-profiles-configuration#uo-clientpath) — Повертає каталог установки/виконуваних файлів клієнта.
- [UO.ClientPrint](UO-Topic-client-ui#uo-clientprint) — Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.
- [UO.ClientPrintEx](UO-Topic-client-ui#uo-clientprintex) — Створює видимий лише вам напис над завантаженим об’єктом: наприклад, позначку вибраної цілі або попередження над власним персонажем.
- [UO.ClientProfilePath](UO-Topic-profiles-configuration#uo-clientprofilepath) — Повертає поточний каталог профілю клієнта.
- [UO.ClientRequestObjectTarget](UO-Topic-targeting#uo-clientrequestobjecttarget) — Відкриває локальний приціл для вибору предмета або персонажа.
- [UO.ClientRequestTileTarget](UO-Topic-targeting#uo-clientrequesttiletarget) — Відкриває локальний приціл для вибору точки/тайла або об'єкта вручну.
- [UO.ClientTargetResponse](UO-Topic-targeting#uo-clienttargetresponse) — Копіює результат останнього локального ClientRequest* масив.
- [UO.ClientTargetResponsePresent](UO-Topic-targeting#uo-clienttargetresponsepresent) — Перевіряє, чи отримано відповідь на останній локальний запит вибору.
- [UO.CloseClientGump](UO-Topic-gumps#uo-closeclientgump) — Видаляє локальні серверні gump, чий ServerSerial збігається з переданим ID.
- [UO.CloseClientUIWindow](UO-Topic-client-ui#uo-closeclientuiwindow) — Закриває локальне вікно клієнта цього виду для конкретного об'єкта.
- [UO.CloseHandle](UO-Topic-client-ui#uo-closehandle) — Запитує вихід поточної програми клієнта через Client.Game.Exit.
- [UO.CloseMenu](UO-Topic-menus-context-menus#uo-closemenu) — Скасує всі активні старі серверні меню через CancelForBadNewbie.
- [UO.CloseSimpleGump](UO-Topic-client-ui#uo-closesimplegump) — Локально закриває дозволений до закриття серверний гамп за суворим індексом.
- [UO.CloseUO](UO-Topic-client-connection#uo-closeuo) — Запитує вихід поточної програми клієнта через Client.Game.Exit.
- [UO.ColdResist](UO-Topic-character#uo-coldresist) — Читає поле опору поточного персонажа: мороз.
- [UO.ColorPrint](UO-Topic-client-ui#uo-colorprint) — Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.
- [UO.CommandPrefix](UO-Topic-gameplay-settings-Part-3#uo-commandprefix) — Без параметрів читає; один параметр змінює — префікс команд чату.
- [UO.ConColor](UO-Topic-client-ui#uo-concolor) — Задає UO hue для наступних системних повідомлень даного скриптового runtime.
- [UO.ConfirmTrade](UO-Topic-trade#uo-confirmtrade) — Встановлює власний прапорець згоди у вибраному обміні.
- [UO.Connect](UO-Topic-client-connection#uo-connect) — Запитує підключення або перепідключення клієнтської сесії.
- [UO.Connected](UO-Topic-client-connection#uo-connected) — Перевіряє, чи поточний сеанс знаходиться в ігровому світі і чи відкрито його ігрове з'єднання. Використовуйте перед дією персонажа або під час очікування входу.
- [UO.ConnectedTime](UO-Topic-client-connection#uo-connectedtime) — Повертає календарну позначку останнього успішного входу персонажа у світ. Допомагає зрозуміти, чи змінилося підключення за час очікування або паузи, перш ніж продовжувати колишнє завдання.
- [UO.ConsoleEntryReply](UO-Topic-menus-context-menus#uo-consoleentryreply) — Відповідає текстом на активний серверний prompt через MessageManager.SendServerPromptResponse.
- [UO.ConsoleEntryUnicodeReply](UO-Topic-menus-context-menus#uo-consoleentryunicodereply) — Відповідає текстом на активний серверний prompt через MessageManager.SendServerPromptResponse.
- [UO.ConsolePrint](UO-Topic-client-ui#uo-consoleprint) — Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.
- [UO.ContainerOf](UO-Topic-containers#uo-containerof) — Читає безпосереднього батька предмета.
- [UO.ContainerOff](UO-Topic-containers#uo-containeroff) — Скидає призначений одержуючий контейнер runtime.
- [UO.ConvertIntegerToFlags](UO-Topic-world-geometry#uo-convertintegertoflags) — Розбирає числову маску tile flags масив імен перерахування TileFlag.
- [UO.Count](UO-Topic-search#uo-count) — Виконує пошук та підсумовує одиниці знайдених предметів.
- [UO.CountEx](UO-Topic-search#uo-countex) — Повертає кількість одиниць предметів безпосередньо в контейнері; вкладені сумки не обходить.
- [UO.CountGround](UO-Topic-search#uo-countground) — Виконує пошук та підсумовує одиниці знайдених предметів.

<a name="uo-letter-d"></a>

## D

- [UO.Date](UO-Topic-scripts-runtime#uo-date) — Читає місцеву календарну дату комп'ютера числом YYMMDD. Зручний для назви денної серії дій або виявлення зміни дати.
- [UO.Dead](UO-Topic-character#uo-dead) — Перевіряє смерть персонажа.
- [UO.DeleteFindList](UO-Topic-search#uo-deletefindlist) — Видаляє всі визначення, що збігаються із зазначеним префіксом list, list/type або list/type/color. Дозволяє усунути один вид предметів або конкретний hue, зберігши інші правила набору.
- [UO.DeleteIgnoreList](UO-Topic-search#uo-deleteignorelist) — Видаляє весь іменований фільтр чи вибрані правила усередині нього. Використовуйте, коли певний type або hue знову потрібно допускати до пошуку, зберігши решту винятків.
- [UO.DeleteJournal](UO-Topic-journal#uo-deletejournal) — Видаляє рядки із загального локального журналу.
- [UO.DeleteObject](UO-Topic-items#uo-deleteobject) — Видаляє збережене ім'я об'єкта з таблиці runtime.
- [UO.Dex](UO-Topic-character#uo-dex) — Читає спритність (Dexterity, DEX) персонажа.
- [UO.Dexterity](UO-Topic-character#uo-dexterity) — Читає спритність (Dexterity, DEX) персонажа.
- [UO.Dir](UO-Topic-movement#uo-dir) — Читає напрямок персонажа з моделі клієнта.
- [UO.Direction](UO-Topic-movement#uo-direction) — Читає напрямок персонажа з моделі клієнта.
- [UO.Disarm](UO-Topic-character#uo-disarm) — Знімає зброю та щит із рук: шари 1 та 2. Одяг не торкається.
- [UO.Disconnect](UO-Topic-client-connection#uo-disconnect) — Вимикає поточний чи встановлюваний транспорт клієнта та готує скрипти до перепідключення.
- [UO.DisconnectedTime](UO-Topic-client-connection#uo-disconnectedtime) — Повертає календарну позначку останньої втрати ігрового підключення. Потрібна для діагностики обриву та оцінки тривалості завершеного підключення, а не для визначення кількості спроб входу.
- [UO.Dismount](UO-Topic-character#uo-dismount) — Mount і Dismount надсилають протокольний запит використання об’єкта без ручного подвійного кліку та без політики атаки у war mode.
- [UO.Dist](UO-Topic-world-geometry#uo-dist) — Обчислює відстань у клітинах між двома світовими точками: найбільшу з абсолютних різниць X та Y.
- [UO.Drag](UO-Topic-items#uo-drag) — Піднімає конкретний предмет курсор; окрема чотирихаргументна форма перетягує мишу у вікні Windows.
- [UO.DragItem](UO-Topic-items#uo-dragitem) — Піднімає конкретну річ та запам'ятовує її для DropItem цього runtime.
- [UO.Dress](UO-Topic-character#uo-dress) — Відновлює раніше збережений іменований набір одягу.
- [UO.DressSavedSet](UO-Topic-character#uo-dresssavedset) — Відновлює набір одягу, збережений дзвінком UO.SetDress() без імені.
- [UO.DressSpeed](UO-Topic-character#uo-dressspeed) — Читає або задає паузу між операціями вдягання/роздягання у поточному runtime. Допомагає не надсилати серію дій надто швидко для правил сервера.
- [UO.Drop](UO-Topic-items#uo-drop) — Виконує повне перенесення зазначеного предмета за умовчанням на землю під персонажем.
- [UO.DropCheckCoord](UO-Topic-items#uo-dropcheckcoord) — Читає або змінює перевірку дальності координат під час скидання предметів на землю.
- [UO.DropDelay](UO-Topic-items#uo-dropdelay) — Читає або змінює затримку GrabDelay runtime, яку використовують переноси предметів.
- [UO.DropHere](UO-Topic-items#uo-drophere) — Переносить весь вказаний предмет/стек на землю у поточну точку персонажа.
- [UO.DropItem](UO-Topic-items#uo-dropitem) — Скидає предмет, раніше успішно взятий Drag/DragItem у тому же runtime.
- [UO.Dump](UO-Topic-diagnostics-introspection#uo-dump) — Друкує діагностичний знімок відомого клієнта об'єкта.
- [UO.Dye](UO-Topic-items#uo-dye) — Використовує переданий предмет фарбування; при другому аргументі заздалегідь ставить об'єктну UO.Wait-target.

<a name="uo-letter-e"></a>

## E

- [UO.EasyObject](UO-Topic-items#uo-easyobject) — Зберігає ім'я об'єкта без інтерактивного запиту target.
- [UO.EmoteAction](UO-Topic-speech-chat#uo-emoteaction) — Відправляє рядкове ім'я дії/анімації персонажа в GameActions.EmoteAction.
- [UO.EmptyContainer](UO-Topic-items#uo-emptycontainer) — Переносить весь прямий вміст скрині, сумки або трупа у заданий контейнер.
- [UO.EnergyResist](UO-Topic-character#uo-energyresist) — Читає поле опору нинішнього персонажа: енергія.
- [UO.Equip](UO-Topic-character#uo-equip) — Вдягає обраний предмет на вказаний шар свого персонажа.
- [UO.EquipDressSet](UO-Topic-character#uo-equipdressset) — Альтернативне ім'я DressSavedSet: відновлює той самий безіменний набір одягу.
- [UO.EquipItems](UO-Topic-character#uo-equipitems) — Одягає один предмет або масив предметів. Шар кожної речі визначається за її wearable-даними, тому річ можна надіти з рюкзака.
- [UO.EquipLastWeapon](UO-Topic-character#uo-equiplastweapon) — Запитує повторне екіпірування останніх збережених предметів правої та лівої руки.
- [UO.EquipT](UO-Topic-character#uo-equipt) — Знаходить у рюкзаку предмет за графічним типом і просить одягнути його на заданий шар.
- [UO.Equipt](UO-Topic-character#uo-equipt-integer) — Запитує одягання предмета за числовим шаром та графічним типом. Повертає, чи клієнт прийняв запит.
- [UO.EUO2ID](UO-Topic-conversion-compatibility#uo-euo2id) — Декодує літерний запис EasyUO на основі 26 з A=0.
- [UO.EUO2Inj](UO-Topic-conversion-compatibility#uo-euo2inj) — Декодує літерний запис EasyUO на основі 26 з A=0.
- [UO.EUO2Type](UO-Topic-conversion-compatibility#uo-euo2type) — Декодує літерний запис EasyUO на основі 26 з A=0.
- [UO.Exec](UO-Topic-scripts-runtime#uo-exec) — Виконує текстову ігрову команду або запускає зареєстрований C#-делегат або завантажений C#-файл.
- [UO.Exists](UO-Topic-items#uo-exists) — Перевіряє наявність невидаленого об’єкта в локальному світі клієнта.
- [UO.ExtChangeProfile](UO-Topic-profiles-configuration#uo-extchangeprofile) — Змінює вибраний профіль наступного підключення самостійного клієнта, коли сесія вимкнена.
- [UO.ExtendedInfo](UO-Topic-diagnostics-introspection#uo-extendedinfo) — Повертає чотири поля поточної конфігурації клієнта з'єднання.

<a name="uo-letter-f"></a>

## F

- [UO.FillInfoWindow](UO-Topic-client-ui#uo-fillinfowindow) — Додає один рядок у текстове вікно та показує його.
- [UO.FillNewWindow](UO-Topic-client-ui#uo-fillnewwindow) — Замінює вміст клієнтського текстового вікна переданим текстом і показує вікно.
- [UO.FilterSpeech](UO-Topic-speech-chat#uo-filterspeech) — Вмикає або вимикає клієнтський мовний фільтр.
- [UO.FilterWeather](UO-Topic-sound-visual-environment#uo-filterweather) — Вмикає або вимикає клієнтський погодний фільтр.
- [UO.FindAnyType](UO-Topic-search#uo-findanytype) — Знаходить найближчого завантаженого mobile з одним із заданих graphic тіла.
- [UO.FindAtCoord](UO-Topic-search#uo-findatcoord) — Шукає завантажені об'єкти світу на одній точній клітинці X/Y поточної картки.
- [UO.FindByNotoriety](UO-Topic-search#uo-findbynotoriety) — Знаходить найближчого іншого персонажа/NPC з одним із зазначених статусів notoriety.
- [UO.FindCount](UO-Topic-search#uo-findcount) — Читає кількість одиниць у зазначеній стопці, якщо передано ID. Форма без аргументів зберігає окреме значення: кількість об'єктів останнього пошуку.
- [UO.FindDistance](UO-Topic-search#uo-finddistance) — Читає або змінює за замовчуванням горизонтальний радіус пошуку.
- [UO.FindFullQuantity](UO-Topic-search#uo-findfullquantity) — Читає загальну кількість одиниць у знімку останнього пошуку.
- [UO.FindItem](UO-Topic-search#uo-finditem) — Читає serial першого результату останнього звичайного пошуку.
- [UO.FindList](UO-Topic-search#uo-findlist) — Шукає завантажені предмети або mobiles за декількома type/hue. Повертає перший serial рядком та зберігає весь упорядкований результат для FindItem, FindCount та GetFoundItems.
- [UO.FindMan](UO-Topic-search-Part-2#uo-findman) — Знаходить один serial по notoriety, відстані, висоті, тілу та hue. Застосовується попереднього вибору мети без автоматичної атаки.
- [UO.FindMobile](UO-Topic-search-Part-2#uo-findmobile) — Знаходить одного найближчого завантаженого персонажа/істота за спільними рядковими фільтрами. Самого гравця виключає.
- [UO.FindNotoriety](UO-Topic-search-Part-2#uo-findnotoriety) — Шукає іншого mobile по одному body/type та дозволеної notoriety.
- [UO.FindQuantity](UO-Topic-search-Part-2#uo-findquantity) — Читає поточну кількість у першому результаті пошуку.
- [UO.FindType](UO-Topic-search-Part-2#uo-findtype) — Шукає серед уже завантажених клієнтом предметів та персонажів.
- [UO.FindTypeEx](UO-Topic-search-Part-2#uo-findtypeex) — Шукає одну графіку і колір у контейнері або землі і повертає один знайдений ID.
- [UO.FindTypesArrayEx](UO-Topic-search-Part-2#uo-findtypesarrayex) — За один обхід шукає різні графіки, кольори та контейнери та повертає один знайдений ID. Повний список читається через GetFoundItems.
- [UO.FindVertical](UO-Topic-search-Part-2#uo-findvertical) — Читає або змінює допустиму різницю висоти під час пошуку за промовчанням.
- [UO.FireResist](UO-Topic-character#uo-fireresist) — Читає поле опору нинішнього персонажа: вогонь.
- [UO.Flying](UO-Topic-character#uo-flying) — Перевіряє, чи персонаж зараз летить. Зазвичай це потрібно для Gargoyle: наприклад, перед запуском маршруту або запитом увімкнення польоту.
- [UO.Follow](UO-Topic-movement#uo-follow) — Включає фонове слідування за завантаженим персонажем/NPC або рух до точки X, Y, Z. Під час руху клієнт перевіряє передані умови зупинки; скрипт продовжує виконання одразу після виклику.
- [UO.FollowAccuracyZ](API-UO-FollowAccuracyZ) — Читає або задає максимальну різницю висоти Z для `Follow` за ID персонажа чи моба.
- [UO.Followers](UO-Topic-mobiles#uo-followers) — Допомагає заздалегідь вирішити, чи вистачить персонажу місця для наступної прирученої чи покликаної істоти.
- [UO.FollowersMax](UO-Topic-mobiles#uo-followersmax) — Допомагає заздалегідь вирішити, чи вистачить персонажу місця для наступної прирученої чи покликаної істоти.
- [UO.FollowState](API-UO-FollowState) — Читає стан `UO.Follow` поточного запуску скрипту. Виклик лише повертає стан маршруту.
- [UO.FontColor](UO-Topic-client-ui#uo-fontcolor) — Встановлює hue наступних локальних UO.UOAMessage цього скрипту. Не змінює колір мови персонажа, звичайного «UO.Print», «InfoFindList» або тему «IDE».
- [UO.Forget](UO-Topic-items#uo-forget) — Без повідомлення видаляє збережене ім'я Runtime Objects.
- [UO.FoundedParamId](UO-Topic-journal#uo-foundedparamid) — Повертає номер альтернативи пошукового шаблону.
- [UO.Frozen](UO-Topic-character#uo-frozen) — Перевіряє відомий клієнт прапор паралічу персонажа.
- [UO.FunRunning](UO-Topic-scripts-runtime#uo-funrunning) — Перевіряє, чи виконується зареєстрований C#-callback із зазначеним ім'ям. Результат 1 включає ручну паузу; завершена чи скасовується завдання дає 0.

<a name="uo-letter-g"></a>

## G

- [UO.GameServerIPString](UO-Topic-client-connection#uo-gameserveripstring) — Читає настроєну адресу сервера із глобальних налаштувань клієнта.
- [UO.GetAbilityID](UO-Topic-combat#uo-getabilityid) — Дозволяє ім'я здатності зброї або числовий рядок у ID каталогу клієнта.
- [UO.GetAbilityName](UO-Topic-combat#uo-getabilityname) — Повертає ім'я здатності зброї за її ID каталогу.
- [UO.GetActiveAbility](UO-Topic-combat#uo-getactiveability) — Читає ім'я активованої бойової здатності свого персонажа.
- [UO.GetAlive](UO-Topic-character#uo-getalive) — Перевіряє наявність об'єкта без ознак смерті.
- [UO.GetAltName](UO-Topic-items#uo-getaltname) — Читає відомий клієнту титул персонажа: наприклад, професію чи підпис після імені.
- [UO.GetArmor](UO-Topic-character#uo-getarmor) — Читає поле опору поточного персонажа: фізична броня/опір.
- [UO.GetArrayLength](UO-Topic-files-json-data#uo-getarraylength) — Вважає безпосередні осередки масиву для обмеженого перебору та безпечного читання індексу.
- [UO.GetARStatus](UO-Topic-character#uo-getarstatus) — Читає прапор автоматичного перепідключення поточної сесії менеджера або глобального клієнта.
- [UO.GetAutoBuyDelay](UO-Topic-shops-vendors#uo-getautobuydelay) — затримка автоматичної купівлі.
- [UO.GetAutoSellDelay](UO-Topic-shops-vendors#uo-getautoselldelay) — затримка автоматичного продажу.
- [UO.GetBuffBarInfo](UO-Topic-buffs-effects#uo-getbuffbarinfo) — Повертає знімок buff icons поточного персонажа.
- [UO.GetCharsListForShard](UO-Topic-client-connection#uo-getcharslistforshard) — Повертає відомі клієнту імена персонажів поточного shard.
- [UO.GetCliloc](UO-Topic-localization#uo-getcliloc) — Читає готовий текст властивостей об'єкта з OPL. GetTooltip та GetCliloc є синонімами.
- [UO.GetClilocByID](UO-Topic-localization#uo-getclilocbyid) — Перекладає шаблон cliloc з ігрових файлів та підставляє передані параметри.
- [UO.GetColdResist](UO-Topic-character#uo-getcoldresist) — Читає поле опору поточного персонажа: мороз.
- [UO.GetColor](UO-Topic-items#uo-getcolor) — Читає hue об'єкта і форматує його як шістнадцятковий рядок.
- [UO.GetContent](UO-Topic-containers#uo-getcontent) — Читає прямий вміст контейнера або завантажених предметів на землі.
- [UO.GetContextMenu](UO-Topic-menus-context-menus#uo-getcontextmenu) — Читає рядки пунктів поточної моделі контекстного меню.
- [UO.GetDead](UO-Topic-character#uo-getdead) — Перевіряє смерть персонажа.
- [UO.GetDex](UO-Topic-character#uo-getdex) — Читає спритність (Dexterity, DEX) персонажа.
- [UO.GetDexterity](UO-Topic-character#uo-getdexterity) — Читає спритність (Dexterity, DEX) персонажа.
- [UO.GetDir](UO-Topic-movement#uo-getdir) — Читає напрямок персонажа з моделі клієнта.
- [UO.GetDirection](UO-Topic-movement#uo-getdirection) — Читає напрямок персонажа з моделі клієнта.
- [UO.GetDistance](UO-Topic-world-geometry#uo-getdistance) — Вимірює відстань у клітинах по максимуму різниць X/Y. Це геометрична оцінка без пошуку шляху.
- [UO.GetEasyUO](UO-Topic-profiles-configuration#uo-geteasyuo) — Читає рядок з користувача Windows registry EasyUO.
- [UO.GetEnergyResist](UO-Topic-character#uo-getenergyresist) — Читає поле опору нинішнього персонажа: енергія.
- [UO.GetEquipment](UO-Topic-character-Part-2#uo-getequipment) — Читає список екіпірування на ненульових шарах об'єкта.
- [UO.GetFindedList](UO-Topic-search-Part-2#uo-getfindedlist) — Створює копію списку ID останнього звичайного пошуку.
- [UO.GetFireResist](UO-Topic-character-Part-2#uo-getfireresist) — Читає поле опору нинішнього персонажа: вогонь.
- [UO.GetFlags](UO-Topic-items#uo-getflags) — Читає бітову маску Entity.Flags з відомого локального об'єкта.
- [UO.GetFlying](UO-Topic-character-Part-2#uo-getflying) — Перевіряє, чи персонаж зараз летить. Зазвичай це потрібно для Gargoyle: наприклад, перед запуском маршруту або запитом увімкнення польоту.
- [UO.GetFollowers](UO-Topic-mobiles#uo-getfollowers) — Допомагає заздалегідь вирішити, чи вистачить персонажу місця для наступної прирученої чи покликаної істоти.
- [UO.GetFollowersMax](UO-Topic-mobiles#uo-getfollowersmax) — Допомагає заздалегідь вирішити, чи вистачить персонажу місця для наступної прирученої чи покликаної істоти.
- [UO.GetFoundedText](UO-Topic-journal#uo-getfoundedtext) — Повертає текст вибраного запису журналу.
- [UO.GetFoundedTextColor](UO-Topic-journal#uo-getfoundedtextcolor) — Повертає колір вибраного запису журналу.
- [UO.GetFoundedTextID](UO-Topic-journal#uo-getfoundedtextid) — Повертає номер альтернативи пошукового шаблону.
- [UO.GetFoundedTextIndex](UO-Topic-journal#uo-getfoundedtextindex) — Повертає поточний індекс вибраного запису, якщо він зберігається в журналі.
- [UO.GetFoundedTextSerial](UO-Topic-journal#uo-getfoundedtextserial) — Повертає serial автора вибраного запису журналу.
- [UO.GetFoundedTextTimer](UO-Topic-journal#uo-getfoundedtexttimer) — Повертає мілісекундну позначку часу вибраного запису журналу.
- [UO.GetFoundItems](UO-Topic-search-Part-2#uo-getfounditems) — Створює копію списку ID останнього звичайного пошуку.
- [UO.GetFrozen](UO-Topic-character-Part-2#uo-getfrozen) — Перевіряє відомий клієнт прапор паралічу персонажа.
- [UO.GetGlobal](UO-Topic-profiles-configuration#uo-getglobal) — Читає за ключем текстове значення, спільне для скриптів і профілів.
- [UO.GetGlobalShared](API-UO-GetGlobalShared) — Читає за ключем текстове значення, спільне для скриптів і профілів.
- [UO.GetGold](UO-Topic-character-Part-2#uo-getgold) — Читає кількість золота із статусу поточного персонажа.
- [UO.GetGraphic](UO-Topic-items#uo-getgraphic) — Читає graphic предмет або body персонаж і повертає його в шістнадцятковому тексті.
- [UO.GetGump](UO-Topic-gumps#uo-getgump) — Читає поле вибраного серверного гампа. Дозволяє явно задати селектор вікна.
- [UO.GetGumpButtonsDescription](UO-Topic-gumps#uo-getgumpbuttonsdescription) — Повертає опис звичайних кнопок серверного гампа.
- [UO.GetGumpCount](UO-Topic-gumps#uo-getgumpcount) — Короткий варіант GetGumpsCount: кількість активних серверних гампів.
- [UO.GetGumpFullLines](UO-Topic-gumps#uo-getgumpfulllines) — Повертає опис усіх живих елементів, у тому числі вкладених серверного гампа.
- [UO.GetGumpID](UO-Topic-gumps#uo-getgumpid) — Читає ідентифікатор типу вікна GumpID індексу серверного гампа.
- [UO.GetGumpInfo](UO-Topic-gumps#uo-getgumpinfo) — Повертає узгоджений знімок ідентифікаторів та елементів одного серверного гампа.
- [UO.GetGumpsCount](UO-Topic-gumps#uo-getgumpscount) — Повертає кількість активних серверних гампів.
- [UO.GetGumpSerial](UO-Topic-gumps#uo-getgumpserial) — Читає serial екземпляра/власника вікна за індексом серверного гампа.
- [UO.GetGumpShortLines](UO-Topic-gumps#uo-getgumpshortlines) — Повертає описи текстових елементів та кнопок серверного гампа.
- [UO.GetGumpTextLines](UO-Topic-gumps#uo-getgumptextlines) — Повертає непусті тексти міток, HTML, полів введення та підписів перемикачів серверного гампа.
- [UO.GetHidden](UO-Topic-character-Part-2#uo-gethidden) — Перевіряє скритність персонажа.
- [UO.GetHP](UO-Topic-character-Part-2#uo-gethp) — Читає здоров'я з локальної моделі.
- [UO.GetIgnoreList](UO-Topic-search-Part-2#uo-getignorelist) — Показує конкретні ID, додані у serial-фільтр через Ignore.
- [UO.GetInfo](UO-Topic-diagnostics-introspection#uo-getinfo) — Повертає ім'я персонажа лише для точного селектора character.
- [UO.GetInt](UO-Topic-character-Part-2#uo-getint) — Читає поточний інтелект (Intelligence, INT) персонажа.
- [UO.GetIntelligence](UO-Topic-character-Part-2#uo-getintelligence) — Читає поточний інтелект (Intelligence, INT) персонажа.
- [UO.GetJournal](UO-Topic-journal#uo-getjournal) — Читає текст рядка за поточним індексом та вибирає цей запис для GetFoundedText/Line*.
- [UO.GetJournalColor](UO-Topic-journal#uo-getjournalcolor) — Читає поле hue рядка за поточним індексом, не змінюючи вибраний запис.
- [UO.GetJournalSerial](UO-Topic-journal#uo-getjournalserial) — Читає поле serial рядка за поточним індексом, не змінюючи вибраний запис.
- [UO.GetLandscapeTile](UO-Topic-world-geometry#uo-getlandscapetile) — Читає землю однієї клітки поточної картки.
- [UO.GetLandTileAt](UO-Topic-world-geometry#uo-getlandtileat) — Повертає розширений запис землі обраної клітини.
- [UO.GetLandTileData](UO-Topic-world-geometry#uo-getlandtiledata) — Читає розширений довідковий запис землі з tiledata.
- [UO.GetLandTilesArray](UO-Topic-world-geometry#uo-getlandtilesarray) — Шукає тайли землі по graphic/type у прямокутнику.
- [UO.GetLandTilesArrayEx](UO-Topic-world-geometry#uo-getlandtilesarrayex) — Шукає тайли землі по graphic/type у прямокутнику.
- [UO.GetLastMenuItems](UO-Topic-menus-context-menus#uo-getlastmenuitems) — Читає пункти відкритого старого серверного меню.
- [UO.GetLayer](UO-Topic-items#uo-getlayer) — Читає назву шару спорядження, на якому знаходиться предмет.
- [UO.GetLayerCount](UO-Topic-world-geometry#uo-getlayercount) — Вважає записи неземельної геометрії лише у клітині.
- [UO.GetLife](UO-Topic-character-Part-2#uo-getlife) — Читає здоров'я з локальної моделі.
- [UO.GetLocked](UO-Topic-items#uo-getlocked) — Перевіряє параліч mobile.
- [UO.GetLuck](UO-Topic-character-Part-2#uo-getluck) — Читає лічильник статусу свого персонажа: окуляри удачі.
- [UO.GetMana](UO-Topic-character-Part-2#uo-getmana) — Читає ману з локальної моделі.
- [UO.GetMapCell](UO-Topic-world-geometry#uo-getmapcell) — Читає graphic, висоту та прапори землі в одній клітці карти.
- [UO.GetMaxHP](UO-Topic-character-Part-2#uo-getmaxhp) — Читає максимальне здоров'я із локальної моделі.
- [UO.GetMaxLife](UO-Topic-character-Part-2#uo-getmaxlife) — Читає максимальне здоров'я із локальної моделі.
- [UO.GetMaxMana](UO-Topic-character-Part-2#uo-getmaxmana) — Читає максимальну ману із локальної моделі.
- [UO.GetMaxStam](UO-Topic-character-Part-2#uo-getmaxstam) — Читає максимальну витривалість із локальної моделі.
- [UO.GetMaxStamina](UO-Topic-character-Part-2#uo-getmaxstamina) — Читає максимальну витривалість із локальної моделі.
- [UO.GetMaxWeight](UO-Topic-character-Part-2#uo-getmaxweight) — Читає лічильник статусу свого персонажа: максимальна вага у stones.
- [UO.GetMenuItems](UO-Topic-menus-context-menus#uo-getmenuitems) — Читає пункти відкритого старого серверного меню.
- [UO.GetMenuItemsEx](UO-Topic-menus-context-menus#uo-getmenuitemsex) — Читає пункти відкритого старого серверного меню.
- [UO.GetMobile](UO-Topic-mobiles#uo-getmobile) — Збирає компактний запис властивостей по одному ID.
- [UO.GetMobiles](UO-Topic-mobiles#uo-getmobiles) — Отримує масив ID відповідних завантажених персонажів/NPC. Потрібний, коли скрипту треба перевірити кілька цілей, вибрати свою, порахувати оточення чи додати власну умову перед дією.
- [UO.GetMultiAllParts](UO-Topic-multis-houses#uo-getmultiallparts) — Читає запис компонент одного будинку.
- [UO.GetMultiPartsAtPosition](UO-Topic-multis-houses#uo-getmultipartsatposition) — Читає компоненти будинків у зазначеній світовій клітині.
- [UO.GetMultis](UO-Topic-multis-houses#uo-getmultis) — Список завантажених об'єктів, розпізнаних клієнтом як дома/multi.
- [UO.GetName](UO-Topic-items#uo-getname) — Читає відоме клієнту ім'я предмета чи персонажа.
- [UO.GetNextStepZ](UO-Topic-world-geometry#uo-getnextstepz) — Обчислює передбачувану висоту наступного кроку у вказаному напрямку.
- [UO.GetNotoriety](UO-Topic-mobiles#uo-getnotoriety) — Читає репутацію персонажа з моделі клієнта.
- [UO.GetParalisa](UO-Topic-character-Part-2#uo-getparalisa) — Перевіряє відомий клієнт прапор паралічу персонажа.
- [UO.GetParalysed](UO-Topic-character-Part-2#uo-getparalysed) — Перевіряє відомий клієнт прапор паралічу персонажа.
- [UO.GetParalyzed](UO-Topic-character-Part-2#uo-getparalyzed) — Перевіряє відомий клієнт прапор паралічу персонажа.
- [UO.GetParent](UO-Topic-containers#uo-getparent) — Читає безпосереднього батька предмета.
- [UO.GetPathArray](UO-Topic-movement#uo-getpatharray) — Повертає шлях від поточного положення персонажа X/Y без виконання руху.
- [UO.GetPathArray3D](UO-Topic-movement#uo-getpatharray3d) — Розраховує масив повного шляху між двома точками світу з контролем висоти та додатковими фільтрами.
- [UO.GetPauseScriptOnDisconnectStatus](UO-Topic-scripts-runtime#uo-getpausescriptondisconnectstatus) — Читає політику паузи при втраті з'єднання для поточного C# виконання (власника).
- [UO.GetPetsCurrent](UO-Topic-mobiles#uo-getpetscurrent) — Допомагає заздалегідь вирішити, чи вистачить персонажу місця для наступної прирученої чи покликаної істоти.
- [UO.GetPetsMax](UO-Topic-mobiles#uo-getpetsmax) — Допомагає заздалегідь вирішити, чи вистачить персонажу місця для наступної прирученої чи покликаної істоти.
- [UO.GetPhysicalResist](UO-Topic-character-Part-2#uo-getphysicalresist) — Читає поле опору поточного персонажа: фізична броня/опір.
- [UO.GetPing](UO-Topic-client-connection#uo-getping) — Читає затримку відповіді сервера. Без аргументу використовує останній вимір; з тайм-аутом запитує свіжу відповідь.
- [UO.GetPlayerStatusText](UO-Topic-character-Part-2#uo-getplayerstatustext) — Формує короткий текст імені та здоров'я об'єкта.
- [UO.GetPoisoned](UO-Topic-character-Part-2#uo-getpoisoned) — Перевіряє отруєння персонажа.
- [UO.GetPoisonResist](UO-Topic-character-Part-2#uo-getpoisonresist) — Читає поле опору поточного персонажа: отрута.
- [UO.GetPrice](UO-Topic-shops-vendors#uo-getprice) — Читає відому клієнту Item.Price для serial предмета.
- [UO.GetProfile](UO-Topic-profiles-configuration#uo-getprofile) — Читає публічний опис персонажа, який сервер надсилає вікна Profile. Корисно для читання нотаток або пошуку тексту в описі вибраного персонажа. Це не налаштування профілю менеджера.
- [UO.GetQuantity](UO-Topic-items#uo-getquantity) — Читає кількість одиниць у одному стеку предмета.
- [UO.GetQuestArrow](UO-Topic-quests-virtues#uo-getquestarrow) — Читає положення серверної стрілки завдання. Дозволяє скрипту дізнатися, куди вказує стрілка, отримана від сервера; команду Track вона не читає.
- [UO.GetRace](UO-Topic-character-Part-2#uo-getrace) — Читає расу персонажа із моделі клієнта.
- [UO.GetResist](UO-Topic-character-Part-2#uo-getresist) — Читає один опір свого персонажа за числовим або рядковим селектором.
- [UO.GetResistCold](UO-Topic-character-Part-2#uo-getresistcold) — Читає поле опору поточного персонажа: мороз.
- [UO.GetResistEnergy](UO-Topic-character-Part-2#uo-getresistenergy) — Читає поле опору нинішнього персонажа: енергія.
- [UO.GetResistFire](UO-Topic-character-Part-2#uo-getresistfire) — Читає поле опору нинішнього персонажа: вогонь.
- [UO.GetResistPhysical](UO-Topic-character-Part-2#uo-getresistphysical) — Читає поле опору поточного персонажа: фізична броня/опір.
- [UO.GetResistPoison](UO-Topic-character-Part-2#uo-getresistpoison) — Читає поле опору поточного персонажа: отрута.
- [UO.GetRun](UO-Topic-movement#uo-getrun) — Перевіряє прапор бігу у останньому відомому напрямку mobile.
- [UO.GetRunMountTimer](UO-Topic-movement#uo-getrunmounttimer) — Показує налаштований інтервал одного кроку бігу верхи в мілісекундах. Корисна для перевірки режиму, оцінки часу та збереження налаштувань перед тимчасовим уповільненням.
- [UO.GetRunUnMountTimer](UO-Topic-movement#uo-getrununmounttimer) — Показує налаштований інтервал одного кроку бігу пішки у мілісекундах. Корисна для перевірки режиму, оцінки часу та збереження налаштувань перед тимчасовим уповільненням.
- [UO.GetScriptName](UO-Topic-scripts-runtime#uo-getscriptname) — Читає відображене ім'я активного запуску.
- [UO.GetScriptPath](UO-Topic-scripts-runtime#uo-getscriptpath) — Читає шлях вихідного файлу активного запуску.
- [UO.GetScriptsCount](UO-Topic-scripts-runtime#uo-getscriptscount) — Вважає активні запуски у цьому клієнті.
- [UO.GetScriptsList](UO-Topic-scripts-runtime#uo-getscriptslist) — Повертає поточні числові індекси скриптів.
- [UO.GetScriptState](UO-Topic-scripts-runtime#uo-getscriptstate) — Читає стан виконання за індексом.
- [UO.GetSerial](UO-Topic-items#uo-getserial) — Дозволяє ім'я об'єкта в його serial і форматує serial як hex-рядок.
- [UO.GetSex](UO-Topic-character-Part-3#uo-getsex) — Читає код статі та раси з моделі клієнта.
- [UO.GetShopList](UO-Topic-shops-vendors#uo-getshoplist) — Читає товари останньої активної пропозиції NPC-продавця. Дозволяє перевірити тип, кількість та ціну перед купівлею або продажем.
- [UO.GetSkillCap](UO-Topic-skills#uo-getskillcap) — Читає межу навички, отриману від сервера.
- [UO.GetSkillCurrentValue](UO-Topic-skills#uo-getskillcurrentvalue) — Читає ефективне значення навички з модифікаторами.
- [UO.GetSkillLockState](UO-Topic-skills#uo-getskilllockstate) — Читає локальний режим зміни навички.
- [UO.GetSkillValue](UO-Topic-skills#uo-getskillvalue) — Читає базове значення навички без модифікаторів.
- [UO.GetStam](UO-Topic-character-Part-3#uo-getstam) — Читає поточну витривалість із локальної моделі.
- [UO.GetStamina](UO-Topic-character-Part-3#uo-getstamina) — Читає поточну витривалість із локальної моделі.
- [UO.GetStaticArt](UO-Topic-world-geometry#uo-getstaticart) — Отримує зображення одного Graphic із встановлених файлів графіки Ultima Online та повертає його у пам'яті у форматі BMP.
- [UO.GetStaticTileAt](UO-Topic-world-geometry#uo-getstatictileat) — Повертає розширений запис одного запису над землею вибраної клітини.
- [UO.GetStaticTileData](UO-Topic-world-geometry#uo-getstatictiledata) — Читає розширений довідковий запис static graphic з tiledata.
- [UO.GetStaticTiles](UO-Topic-world-geometry#uo-getstatictiles) — Читає записи над землею в одній клітці карти.
- [UO.GetStaticTilesArray](UO-Topic-world-geometry#uo-getstatictilesarray) — Шукає запис Static/Multi/Item по graphic/type у прямокутнику.
- [UO.GetStaticTilesArrayEx](UO-Topic-world-geometry#uo-getstatictilesarrayex) — Шукає запис Static/Multi/Item по graphic/type у прямокутнику.
- [UO.GetStatLockState](UO-Topic-character-Part-3#uo-getstatlockstate) — Читає локальний режим зміни характеристики.
- [UO.GetStatus](UO-Topic-character-Part-3#uo-getstatus) — Надсилає серверний запит статусу вказаного mobile.
- [UO.GetStr](UO-Topic-character-Part-3#uo-getstr) — Читає поточну силу (Strength, Convert. ToString) персонажа.
- [UO.GetStrength](UO-Topic-character-Part-3#uo-getstrength) — Читає поточну силу (Strength, Convert. ToString) персонажа.
- [UO.GetSurfaceZ](UO-Topic-world-geometry#uo-getsurfacez) — Читає середню висоту поверхні землі у клітці.
- [UO.GetTileFlags](UO-Topic-world-geometry#uo-gettileflags) — Читає бітову маску властивостей graphic із запису tiledata.
- [UO.GetTileHeight](UO-Topic-world-geometry#uo-gettileheight) — Читає висоту graphic із запису tiledata.
- [UO.GetTileLayer](UO-Topic-world-geometry#uo-gettilelayer) — Читає номер шару екіпірування з запису tiledata.
- [UO.GetTileName](UO-Topic-world-geometry#uo-gettilename) — Читає назву graphic із запису tiledata.
- [UO.GetTileXYM](UO-Topic-world-geometry#uo-gettilexym) — Читає graphic ID з ланцюжка об'єктів клітини поточної завантаженої ігрової карти.
- [UO.GetTitle](UO-Topic-character-Part-3#uo-gettitle) — Читає відомий клієнту титул персонажа: наприклад, професію чи підпис після імені.
- [UO.GetTooltip](UO-Topic-items#uo-gettooltip) — Читає готовий текст властивостей об'єкта з OPL. GetTooltip та GetCliloc є синонімами.
- [UO.GetTooltipRec](UO-Topic-items#uo-gettooltiprec) — Читає структуровані властивості: cliloc ID та параметри кожного запису OPL.
- [UO.GetTradeContainer](UO-Topic-trade#uo-gettradecontainer) — Повертає числовий serial одного з двох контейнерів обміну.
- [UO.GetTradeOpponent](UO-Topic-trade#uo-gettradeopponent) — Повертає числовий serial персонажа-партнера.
- [UO.GetTradeOpponentName](UO-Topic-trade#uo-gettradeopponentname) — Повертає ім'я партнера, отримане разом із вікном обміну.
- [UO.GetType](UO-Topic-items#uo-gettype) — Читає числові graphic предмет або body персонажа.
- [UO.GetUserCodepage](UO-Topic-localization#uo-getusercodepage) — Повертає Encoding.Default.CodePage без читання налаштувань профілю.
- [UO.GetUserStatic](UO-Topic-world-geometry#uo-getuserstatic) — Читає збережений користувача static-запис.
- [UO.GetUserStatics](UO-Topic-world-geometry#uo-getuserstatics) — Читає state. UserStatics.
- [UO.GetWalkMountTimer](UO-Topic-movement#uo-getwalkmounttimer) — Показує налаштований інтервал одного кроку ходьби верхи в мілісекундах. Корисна для перевірки режиму, оцінки часу та збереження налаштувань перед тимчасовим уповільненням.
- [UO.GetWalkUnmountTimer](UO-Topic-movement#uo-getwalkunmounttimer) — Показує налаштований інтервал одного кроку ходьби пішки у мілісекундах. Корисна для перевірки режиму, оцінки часу та збереження налаштувань перед тимчасовим уповільненням.
- [UO.GetWeaponAbilities](UO-Topic-combat#uo-getweaponabilities) — Bridge читає Player.Abilities, застосовує ((byte) value & 0x7F), зберігає позитивні ID у вихідному порядку.
- [UO.GetWeight](UO-Topic-character-Part-3#uo-getweight) — Читає лічильник статусу свого персонажа: поточна вага у stones.
- [UO.GetWord](UO-Topic-files-json-data#uo-getword) — Отримує окреме слово або поле з тексту. Стане в нагоді для розбирання координат, списку пріоритетів або збереженої настройки скрипта.
- [UO.GetWordCount](UO-Topic-files-json-data#uo-getwordcount) — Вважає непустими поля тексту. Дозволяє перевірити кількість координат перед розбором та визначити межі перебору списку.
- [UO.GetWorldCell](UO-Topic-world-geometry#uo-getworldcell) — Читає розширені записи землі, записів над землею та завантажених світових предметів у вибраній галузі.
- [UO.GetWorldItems](UO-Topic-search-Part-2#uo-getworlditems) — Повертає масив ID предметів світу чи обраного контейнера.
- [UO.GetWorldNum](UO-Topic-world-geometry#uo-getworldnum) — Читає номер поточної картки із моделі клієнта.
- [UO.GetWorldTilesArray](UO-Topic-world-geometry#uo-getworldtilesarray) — Читає розширені записи землі, записів над землею та завантажених світових предметів у вибраній галузі.
- [UO.GetX](UO-Topic-world-geometry#uo-getx) — Читає поле X завантаженого об'єкта чи поточного персонажа.
- [UO.GetY](UO-Topic-world-geometry#uo-gety) — Читає поле Y завантаженого об'єкта чи поточного персонажа.
- [UO.GetYellowBar](UO-Topic-character-Part-3#uo-getyellowbar) — Перевіряє прапор жовтої смуги mobile здоров'я.
- [UO.GetZ](UO-Topic-world-geometry-Part-2#uo-getz) — Читає поле Z завантаженого об'єкта чи поточного персонажа.
- [UO.GListClear](UO-Topic-profiles-configuration#uo-glistclear) — Очищає весь тимчасовий перелік перед новою серією дій.
- [UO.GListGet](UO-Topic-profiles-configuration#uo-glistget) — Читає значення з тимчасового списку на ім'я правила або лічильника.
- [UO.GListPosName](UO-Topic-profiles-configuration#uo-glistposname) — Читає ім'я запису за її позицією для перебору правил.
- [UO.GListPosValue](UO-Topic-profiles-configuration#uo-glistposvalue) — Читає значення запису за позицією, наприклад graphic із заздалегідь заповненого списку.
- [UO.GListSet](UO-Topic-profiles-configuration#uo-glistset) — Записує іменоване значення у тимчасовий список: наприклад, graphic правила лута чи лічильник оброблених предметів.
- [UO.GListSize](UO-Topic-profiles-configuration#uo-glistsize) — Вважає іменовані записи тимчасового списку, щоб перевірити порожнечу або обмежити перебір.
- [UO.GlobalChatActiveChannel](UO-Topic-speech-chat#uo-globalchatactivechannel) — Читає ChatManager.CurrentChannelName.
- [UO.GlobalChatChannelsList](UO-Topic-speech-chat#uo-globalchatchannelslist) — Bridge повертає ChatManager.Channels.Keys.OrderBy(name => name).
- [UO.GlobalChatJoinChannel](UO-Topic-speech-chat#uo-globalchatjoinchannel) — Запитує вхід до каналу глобального чату.
- [UO.GlobalChatLeaveChannel](UO-Topic-speech-chat#uo-globalchatleavechannel) — Запитує вихід із каналу глобального чату.
- [UO.GlobalChatSendMsg](UO-Topic-speech-chat#uo-globalchatsendmsg) — Надсилає повідомлення до глобального чату.
- [UO.Gold](UO-Topic-character-Part-3#uo-gold) — Читає кількість золота із статусу поточного персонажа.
- [UO.Grab](UO-Topic-items#uo-grab) — Переносить предмет у заданий/приймальний контейнер або відкриває вибір предмета.
- [UO.Ground](UO-Topic-containers#uo-ground) — Повертає спеціальне позначення землі для параметра контейнера пошуку або призначення перенесення.
- [UO.GumpAutoCheckBox](UO-Topic-gumps#uo-gumpautocheckbox) — Одноразово задає значення елемента у першому відповідному серверному гампі; якщо елемент ще немає, зберігає очікування.
- [UO.GumpAutoRadiobutton](UO-Topic-gumps#uo-gumpautoradiobutton) — Одноразово задає значення елемента у першому відповідному серверному гампі; якщо елемент ще немає, зберігає очікування.
- [UO.GumpAutoTextEntry](UO-Topic-gumps#uo-gumpautotextentry) — Одноразово задає значення елемента у першому відповідному серверному гампі; якщо елемент ще немає, зберігає очікування.
- [UO.GumpExists](UO-Topic-gumps#uo-gumpexists) — Перевіряє наявність серверного гампа по одному селектору або точній парі serial/GumpID.
- [UO.GumpObject](UO-Topic-gumps#uo-gumpobject) — Вибір існуючого серверного gump для подальших звернень.

<a name="uo-letter-h"></a>

## H

- [UO.Help](UO-Topic-diagnostics-introspection#uo-help) — Показує локальну підказку щодо C# Scripts IDE.
- [UO.HelpRequest](UO-Topic-client-ui#uo-helprequest) — Запитує серверне меню допомоги.
- [UO.Hex2Int](UO-Topic-conversion-compatibility#uo-hex2int) — Перетворює числове значення або числовий текст на int.
- [UO.Hidden](UO-Topic-character-Part-3#uo-hidden) — Перевіряє скритність персонажа.
- [UO.Hide](UO-Topic-client-ui#uo-hide) — Hide приховує завантажений об’єкт локально і не застосовує Hiding.
- [UO.HighJournal](UO-Topic-journal#uo-highjournal) — Повертає максимальний доступний індекс журналу.
- [UO.HP](UO-Topic-character-Part-3#uo-hp) — Читає здоров'я з локальної моделі.
- [UO.HTTP_Body](UO-Topic-http#uo-http_body) — Читає текст останнього HTTP-відповіді цього скрипта.
- [UO.HTTP_Get](UO-Topic-http#uo-http_get) — Завантажує дані по HTTP/HTTPS. Підходить для читання налаштувань зі свого сервісу чи отримання файлу; не керує ігровим підключенням та не запускає завантажений код.
- [UO.HTTP_Header](UO-Topic-http#uo-http_header) — Читає заголовки останнього HTTP-відповіді цього скрипту: наприклад Content-Type, щоб дізнатися заявлений формат даних. Це не тіло відповіді, не заголовки запиту та не числовий код HTTP.
- [UO.HTTP_Post](UO-Topic-http#uo-http_post) — Відправляє текст своєму HTTP-сервісу методом POST та повертає текст відповіді.

<a name="uo-letter-i"></a>

## I

- [UO.Ignore](UO-Topic-search-Part-2#uo-ignore) — Додає або видаляє serial у звичайному списку ігнорування пошуку.
- [UO.IgnoreDistanceCheck](UO-Topic-gameplay-settings#uo-ignoredistancecheck) — Без параметрів читає; один параметр змінює — пропуск локальної перевірки відстані.
- [UO.IgnoreOff](UO-Topic-search-Part-2#uo-ignoreoff) — Забирає один serial зі звичайного списку ігнорування.
- [UO.IgnoreReset](UO-Topic-search-Part-2#uo-ignorereset) — Очищає звичайний список ігнорованих serial.
- [UO.IgnoreStaminaCheck](UO-Topic-gameplay-settings#uo-ignorestaminacheck) — Без параметрів читає; один параметр змінює — пропуск локального порога витривалості.
- [UO.Info](UO-Topic-diagnostics-introspection#uo-info) — Показує дані відомого клієнту предмета чи істоти. У скрипті повертає текст звіту.
- [UO.InfoColor](UO-Topic-diagnostics-introspection#uo-infocolor) — Показує колір предмета або персонажа. Чат без аргументів просить вибрати ціль, а скрипт бере останню ціль.
- [UO.InfoFindList](UO-Topic-search-Part-2#uo-infofindlist) — Показує збережені записи пошукового списку та їхню кількість.
- [UO.InfoGump](UO-Topic-diagnostics-introspection#uo-infogump) — Показує дані одного відкритого ігрового вікна за ID чи індексом. Без аргументів вибирає останнє.
- [UO.InfoGumps](UO-Topic-diagnostics-introspection#uo-infogumps) — Показує список відкритих ігрових вікон.
- [UO.InfoTile](UO-Topic-diagnostics-introspection#uo-infotile) — Показує дані клітини мапи. У скрипті без аргументів читає клітину під персонажем.
- [UO.Inj2EUO](UO-Topic-conversion-compatibility#uo-inj2euo) — Кодує 32-бітне число serial літерами A..Z для EasyUO.
- [UO.InJournal](UO-Topic-journal#uo-injournal) — Шукає повідомлення у локальному журналі та зберігає знайдений запис із її полями.
- [UO.InJournalBetweenTimes](UO-Topic-journal#uo-injournalbetweentimes) — Шукає рядок між двома мітками часу виконання та зберігає найновіший відповідний запис.
- [UO.InParty](UO-Topic-party#uo-inparty) — Перевіряє наявність поточної групи за станом клієнта.
- [UO.Int](UO-Topic-character-Part-3#uo-int) — Читає поточний інтелект (Intelligence, INT) персонажа.
- [UO.Int2Hex](UO-Topic-conversion-compatibility#uo-int2hex) — Форматує int як hexadecimal serial-рядок.
- [UO.Intelligence](UO-Topic-character-Part-3#uo-intelligence) — Читає поточний інтелект (Intelligence, INT) персонажа.
- [UO.InviteToParty](UO-Topic-party#uo-invitetoparty) — Запрошує запрошення персонажа до групи.
- [UO.IsActiveSpellAbility](UO-Topic-magic#uo-isactivespellability) — Перевіряє, чи сервер про активний стан обраної здатності/заклинання. Корисна перед повторною активацією здатності, що підтримується. Сама нічого не включає, не кастує та не вибирає мету.
- [UO.IsAlive](UO-Topic-character-Part-3#uo-isalive) — Перевіряє наявність об'єкта без ознак смерті.
- [UO.IsContainer](UO-Topic-containers#uo-iscontainer) — Перевіряє прапор Container в tiledata графічного типу завантаженого предмета.
- [UO.IsDead](UO-Topic-character-Part-3#uo-isdead) — Перевіряє смерть персонажа.
- [UO.IsFemale](UO-Topic-character-Part-3#uo-isfemale) — Перевіряє ознаку жіночої статі mobile.
- [UO.IsFlying](UO-Topic-character-Part-3#uo-isflying) — Перевіряє, чи персонаж зараз летить. Зазвичай це потрібно для Gargoyle: наприклад, перед запуском маршруту або запитом увімкнення польоту.
- [UO.IsFrozen](UO-Topic-character-Part-3#uo-isfrozen) — Перевіряє відомий клієнт прапор паралічу персонажа.
- [UO.IsGump](UO-Topic-gumps#uo-isgump) — Перевіряє, чи є хоча б один активний серверний гамп.
- [UO.IsGumpCanBeClosed](UO-Topic-gumps#uo-isgumpcanbeclosed) — Перевіряє, чи локальне закриття серверного гампу дозволено правою кнопкою.
- [UO.IsHidden](UO-Topic-character-Part-3#uo-ishidden) — Перевіряє скритність персонажа.
- [UO.IsHouse](UO-Topic-multis-houses#uo-ishouse) — Перевіряє ознаку multi у завантаженого об'єкта: будинку, корабля або іншої багатотайлової конструкції.
- [UO.IsMineTile](UO-Topic-world-geometry-Part-2#uo-isminetile) — Перевіряє ознаки клітини за локальними даними картки.
- [UO.IsMovable](UO-Topic-items#uo-ismovable) — Перевіряє локальні ознаки переносимості відомого предмета за правилами підбору Classic UO.
- [UO.IsMoving](UO-Topic-movement#uo-ismoving) — Поточне переміщення персонажа клієнтською картою.
- [UO.IsNPC](UO-Topic-mobiles#uo-isnpc-explicit) — Перевіряє, чи вказаний ID належить завантаженій істоті. Гравці також дають позитивний результат.
- [UO.IsNpc](UO-Topic-mobiles#uo-isnpc) — Перевіряє, чи завантажено істоту, включно з гравцем. Без аргументів перевіряє свого персонажа.
- [UO.IsObjectExists](UO-Topic-items#uo-isobjectexists) — Перевіряє наявність невидаленого об’єкта в локальному світі клієнта.
- [UO.IsOnline](UO-Topic-client-connection#uo-isonline) — Перевіряє, чи поточний сеанс знаходиться в ігровому світі і чи відкрито його ігрове з'єднання. Використовуйте перед дією персонажа або під час очікування входу.
- [UO.IsParalysed](UO-Topic-character-Part-3#uo-isparalysed) — Перевіряє відомий клієнт прапор паралічу персонажа.
- [UO.IsParalyzed](UO-Topic-character-Part-3#uo-isparalyzed) — Перевіряє відомий клієнт прапор паралічу персонажа.
- [UO.IsPoisoned](UO-Topic-character-Part-3#uo-ispoisoned) — Перевіряє отруєння персонажа.
- [UO.IsRunning](UO-Topic-movement#uo-isrunning) — Перевіряє прапор бігу у останньому відомому напрямку mobile.
- [UO.IsTrade](UO-Topic-trade#uo-istrade) — Перевіряє наявність відкритого вікна безпечного обміну.
- [UO.IsTreeTile](UO-Topic-world-geometry-Part-2#uo-istreetile) — Перевіряє ознаки клітини за локальними даними картки.
- [UO.IsWaitTargetActive](UO-Topic-targeting#uo-iswaittargetactive) — Перевіряє, чи залишилися підготовлені відповіді у черзі target.
- [UO.IsWarMode](UO-Topic-combat#uo-iswarmode) — Перевіряє бойову стійку mobile.
- [UO.IsWaterTile](UO-Topic-world-geometry-Part-2#uo-iswatertile) — Перевіряє ознаки клітини за локальними даними картки.
- [UO.IsWorldCellPassable](UO-Topic-world-geometry-Part-2#uo-isworldcellpassable) — Перевіряє один перехід у сусідню світову клітину та повертає прапор прохідності разом із висотою.
- [UO.IsYellowHits](UO-Topic-character-Part-3#uo-isyellowhits) — Перевіряє прапор жовтої смуги mobile здоров'я.

<a name="uo-letter-j"></a>

## J

- [UO.Journal](UO-Topic-journal#uo-journal) — Читає текст рядка за поточним індексом та вибирає цей запис для GetFoundedText/Line*.
- [UO.JournalColor](UO-Topic-journal#uo-journalcolor) — Читає поле hue рядка за поточним індексом, не змінюючи вибраний запис.
- [UO.JournalSerial](UO-Topic-journal#uo-journalserial) — Читає поле serial рядка за поточним індексом, не змінюючи вибраний запис.
- [UO.JournalTimer](UO-Topic-journal#uo-journaltimer) — Читає поле timestamp рядка за поточним індексом, не змінюючи вибраний запис.

<a name="uo-letter-k"></a>

## K

- [UO.KeepGumpOpen](UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) — утримання ігрового вікна відкритим.
- [UO.KeyPress](UO-Topic-mouse-keyboard#uo-keypress) — Синтезує одне чи кілька натискань virtual-key.

<a name="uo-letter-l"></a>

## L

- [UO.LastAttack](UO-Topic-combat#uo-lastattack) — Читає serial останньої мети атаки.
- [UO.LastContainer](UO-Topic-containers#uo-lastcontainer) — Читає serial останній контейнер.
- [UO.LastGump](UO-Topic-gumps#uo-lastgump) — Читає поле вибраного серверного гампа. Використовує вікно, яке вибрано цим скриптом, або останній елемент поточного списку.
- [UO.LastJournalMessage](UO-Topic-journal#uo-lastjournalmessage) — Читає текст нового запису локального журналу.
- [UO.LastMessage](UO-Topic-journal#uo-lastmessage) — Читає текст нового запису локального журналу.
- [UO.LastObject](UO-Topic-items#uo-lastobject) — Читає serial останнього використаного об'єкта.
- [UO.LastStatus](UO-Topic-character-Part-3#uo-laststatus) — Повертає serial останнього об'єкта, для якого клієнт набув статусу.
- [UO.LastStatusX](UO-Topic-character-Part-3#uo-laststatusx) — Повертає збережену координату X об'єкта останнього прийнятого статусу.
- [UO.LastStatusY](UO-Topic-character-Part-3#uo-laststatusy) — Повертає збережену координату Y об'єкта останнього прийнятого статусу.
- [UO.LastStepQUsedDoor](UO-Topic-movement#uo-laststepquseddoor) — Читає або вручну змінює позначку спроби відкриття дверей останньою командою StepQ.
- [UO.LastTarget](UO-Topic-targeting#uo-lasttarget) — Читає serial останньої збереженої мети-об'єкта.
- [UO.LastTargetX](UO-Topic-targeting#uo-lasttargetx) — Читає координату X, збережену під час виборів останньої мети.
- [UO.LastTargetY](UO-Topic-targeting#uo-lasttargety) — Читає координату Y, збережену під час виборів останньої мети.
- [UO.LastTile](UO-Topic-targeting#uo-lasttile) — Читає збережену останню tile-мету.
- [UO.Launch](UO-Topic-scripts-runtime#uo-launch) — Запускає зовнішню програму або відкриває документ через Windows.
- [UO.LClick](UO-Topic-mouse-keyboard#uo-lclick) — Синтезує поодиноке натискання миші: ліва кнопка.
- [UO.LDblClick](UO-Topic-mouse-keyboard#uo-ldblclick) — Синтезує подвійне натискання миші: ліва кнопка.
- [UO.Life](UO-Topic-character-Part-3#uo-life) — Читає здоров'я з локальної моделі.
- [UO.Light](UO-Topic-sound-visual-environment#uo-light) — Локально задає загальну освітленість клієнта.
- [UO.LimitMove](API-UO-LimitMove) — UO.LimitMove() повертає максимальну відстань до цілі у клітинах; UO.LimitMove(distance) змінює її та повертає нове значення.
- [UO.LineCount](UO-Topic-journal#uo-linecount) — Читає кількість відповідних рядків останнього пошуку.
- [UO.LineID](UO-Topic-journal#uo-lineid) — Повертає числовий serial автора вибраного запису журналу.
- [UO.LineIndex](UO-Topic-journal#uo-lineindex) — Повертає поточний індекс вибраного запису, якщо він зберігається в журналі.
- [UO.LineMsgType](UO-Topic-journal#uo-linemsgtype) — Повертає тип мережного повідомлення вибраного запису журналу.
- [UO.LineName](UO-Topic-journal#uo-linename) — Повертає ім'я автора вибраного запису журналу.
- [UO.LineTextColor](UO-Topic-journal#uo-linetextcolor) — Повертає числовий колір вибраного запису журналу.
- [UO.LineTextFont](UO-Topic-journal#uo-linetextfont) — Повертає шрифт вибраного запису журналу.
- [UO.LineTime](UO-Topic-journal#uo-linetime) — Повертає календарну позначку часу вибраного запису журналу.
- [UO.LineType](UO-Topic-journal#uo-linetype) — Повертає категорію тексту вибраного запису журналу.
- [UO.LoadHotkeys](UO-Topic-profiles-configuration#uo-loadhotkeys) — Завантажує збережені макроси та гарячі клавіші.
- [UO.LOSOptions](UO-Topic-world-geometry-Part-2#uo-losoptions) — Читає або зберігає локальну маску параметрів LOS runtime.
- [UO.LowJournal](UO-Topic-journal#uo-lowjournal) — Повертає доступний мінімальний індекс журналу.
- [UO.Luck](UO-Topic-character-Part-3#uo-luck) — Читає лічильник статусу свого персонажа: окуляри удачі.

<a name="uo-letter-m"></a>

## M

- [UO.MakeFakeItem](UO-Topic-items#uo-makefakeitem) — Створює чи змінює лише локальний предмет клієнта.
- [UO.Mana](UO-Topic-character-Part-3#uo-mana) — Читає ману з локальної моделі.
- [UO.MassMove](UO-Topic-items#uo-massmove) — Включає одноразове масове перенесення предметів обраного типу.
- [UO.MassPriceMove](UO-Topic-shops-vendors#uo-masspricemove) — Включає масове перенесення предметів одного TYPE з автоматичним призначенням ціни в інвентарі свого вендора.
- [UO.MaxHP](UO-Topic-character-Part-3#uo-maxhp) — Читає максимальне здоров'я із локальної моделі.
- [UO.MaxLife](UO-Topic-character-Part-3#uo-maxlife) — Читає максимальне здоров'я із локальної моделі.
- [UO.MaxMana](UO-Topic-character-Part-3#uo-maxmana) — Читає максимальну ману із локальної моделі.
- [UO.MaxStam](UO-Topic-character-Part-3#uo-maxstam) — Читає максимальну витривалість із локальної моделі.
- [UO.MaxStamina](UO-Topic-character-Part-4#uo-maxstamina) — Читає максимальну витривалість із локальної моделі.
- [UO.MaxWeight](UO-Topic-character-Part-4#uo-maxweight) — Читає лічильник статусу свого персонажа: максимальна вага у stones.
- [UO.MenuHookPresent](UO-Topic-menus-context-menus#uo-menuhookpresent) — `UO.MenuHookPresent()` видаляє прострочені реєстрації та повертає `1`, якщо в клієнті є хоча б одне чинне правило будь-якого власника, інакше `0`.
- [UO.MenuPresent](UO-Topic-menus-context-menus#uo-menupresent) — MenuPresent прямо викликає WaitingMenu.
- [UO.Messenger](UO-Topic-http#uo-messenger) — Створює об'єкт для текстових повідомлень та отримання повідомлень Telegram, Discord або Viber.
- [UO.MFGI](UO-Topic-search-Part-2#uo-mfgi) — Друкує поточний список результатів пошуку.
- [UO.MobileCanBeRenamed](UO-Topic-mobiles#uo-mobilecanberenamed) — Перевіряє відомий клієнту ознака можливості перейменувати mobile.
- [UO.Morph](UO-Topic-client-ui#uo-morph) — Локально змінює graphic поточного персонажа.
- [UO.Mount](UO-Topic-character-Part-4#uo-mount) — Mount і Dismount надсилають протокольний запит використання об’єкта без ручного подвійного кліку та без політики атаки у war mode.
- [UO.Move](UO-Topic-movement#uo-move) — Поточне переміщення персонажа клієнтською картою.
- [UO.moveBetweenTwoCorners](UO-Topic-movement-Part-2#uo-movebetweentwocorners) — Роздільна здатність діагоналі при двох заблокованих бічних клітинах.
- [UO.MoveBoat](UO-Topic-boats#uo-moveboat) — Запитує напрямок та швидкість руху човна.
- [UO.moveCheckStamina](UO-Topic-movement-Part-2#uo-movecheckstamina) — мінімальна витривалість для руху цього виконання.
- [UO.moveExitOnDisconnect](UO-Topic-movement-Part-2#uo-moveexitondisconnect) — Припинення/відмова при відключеному з'єднанні.
- [UO.moveHeuristicMult](UO-Topic-movement-Part-2#uo-moveheuristicmult) — Чисельник евристики Pathfinder у відсотках.
- [UO.moveHiddenObstacleRadius](API-UO-moveHiddenObstacleRadius) — Читає або задає радіус обходу невидимих перешкод для поточного запуску. Початкове значення 10 клітин.
- [UO.MoveItem](UO-Topic-items-Part-2#uo-moveitem) — Переносить один конкретний предмет/стек по serial: захоплення і скидання у контейнер чи землю.
- [UO.MoveItems](UO-Topic-items-Part-2#uo-moveitems) — Перекладає всі відповідні предмети безпосередньо з одного контейнера в інший або землю.
- [UO.MoveOff](UO-Topic-movement#uo-moveoff) — Змінює прапор MoveEnabled у стані runtime. Це не універсальне блокування персонажа: MoveXYZ, Step і миша не керуються цим прапором.
- [UO.MoveOn](UO-Topic-movement#uo-moveon) — Змінює прапор MoveEnabled у стані runtime. Це не універсальне блокування персонажа: MoveXYZ, Step і миша не керуються цим прапором.
- [UO.moveOpenDoor](UO-Topic-movement-Part-2#uo-moveopendoor) — Спроби відкрити двері під час руху.
- [UO.MoverStop](UO-Topic-movement#uo-moverstop) — Зупиняє автоматичний маршрут Pathfinder.
- [UO.moveThroughCorner](UO-Topic-movement-Part-2#uo-movethroughcorner) — Роздільна здатність діагоналі між клітинами при одній заблокованій бічній клітині.
- [UO.moveThroughNPC](UO-Topic-movement-Part-2#uo-movethroughnpc) — Дозвіл спроби проходу крізь персонажів.
- [UO.moveTurnCost](UO-Topic-movement-Part-2#uo-moveturncost) — Додаткова вартість зміни напрямку під час пошуку шляху.
- [UO.MoveXY](UO-Topic-movement#uo-movexy) — Переміщає персонажа до X/Y з п'ятьма обов'язковими параметрами та очікує на результат. Після п’яти обов’язкових аргументів можна передати до восьми додаткових аргументів у вказаному порядку.
- [UO.MoveXYZ](UO-Topic-movement#uo-movexyz) — Переміщає персонажа до точки світу з окремими допусками по горизонталі та висоті.
- [UO.Moving](UO-Topic-movement#uo-moving) — Поточне переміщення персонажа клієнтською картою.
- [UO.Msg](UO-Topic-speech-chat#uo-msg) — Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.

<a name="uo-letter-n"></a>

## N

- [UO.Name](UO-Topic-items-Part-2#uo-name) — Читає ім'я персонажа.
- [UO.Notoriety](UO-Topic-mobiles#uo-notoriety) — Читає репутацію персонажа з моделі клієнта.
- [UO.NumGumpButton](UO-Topic-gumps#uo-numgumpbutton) — Активує існуючу кнопку серверного гампа по строгому індексу вікна та точному ButtonID.
- [UO.NumGumpCheckBox](UO-Topic-gumps#uo-numgumpcheckbox) — Встановлює стан прапорця у серверному гампі за індексом.
- [UO.NumGumpRadiobutton](UO-Topic-gumps#uo-numgumpradiobutton) — Встановлює стан радіокнопки у серверному гампі за індексом.
- [UO.NumGumpTextEntry](UO-Topic-gumps#uo-numgumptextentry) — Встановлює текст поля введення в гампі сервера за індексом.

<a name="uo-letter-o"></a>

## O

- [UO.ObjAtLayer](UO-Topic-character-Part-4#uo-objatlayer) — Знаходить предмет на вказаному прошарку екіпірування власного персонажа.
- [UO.ObjAtLayerEx](UO-Topic-character-Part-4#uo-objatlayerex) — Читає предмет/контейнер у заданому шарі зазначеного завантаженого персонажа.
- [UO.ObstacleLookAhead](UO-Topic-gameplay-settings#uo-obstaclelookahead) — Без параметрів читає; один параметр змінює — перевірка маршруту наперед.
- [UO.ObstacleScanDistance](UO-Topic-gameplay-settings#uo-obstaclescandistance) — Без параметрів читає; один параметр змінює — бічний бюджет обходу.
- [UO.Online](UO-Topic-client-connection#uo-online) — Перевіряє, чи поточний сеанс знаходиться в ігровому світі і чи відкрито його ігрове з'єднання. Використовуйте перед дією персонажа або під час очікування входу.
- [UO.OpenContainer](UO-Topic-containers#uo-opencontainer) — Запитує відкриття контейнера.
- [UO.OpenDoor](UO-Topic-movement-Part-2#uo-opendoor) — Запитує відчинення дверей перед персонажем.
- [UO.OpenIDE](UO-Topic-client-ui#uo-openide) — Bridge.OpenIDE готує requested path, потім Invoke викликає BadNewbieScriptEditorGump.Open(_world,requested). Скрипт із файлу не запускається командою OpenIDE.

<a name="uo-letter-p"></a>

## P

- [UO.Paralyzed](UO-Topic-character-Part-4#uo-paralyzed) — Перевіряє відомий клієнт прапор паралічу персонажа.
- [UO.PartyAcceptInvite](UO-Topic-party#uo-partyacceptinvite) — Приймає збережене запрошення до групи.
- [UO.PartyCanLootMe](UO-Topic-party#uo-partycanlootme) — Змінює дозвіл учасникам групи знімати речі з трупа.
- [UO.PartyDeclineInvite](UO-Topic-party#uo-partydeclineinvite) — Відхиляє збережене запрошення до групи.
- [UO.PartyLeave](UO-Topic-party#uo-partyleave) — Запитує вихід поточного персонажа із групи.
- [UO.PartyMembersList](UO-Topic-party#uo-partymemberslist) — Bridge фільтрує непусті записи Party.Members і зберігає їх serial у порядку списку.
- [UO.PartyPrivateMessageTo](UO-Topic-party#uo-partyprivatemessageto) — Надсилає приватне повідомлення учаснику групи.
- [UO.PartySay](UO-Topic-party#uo-partysay) — Надсилає повідомлення всій групі.
- [UO.PauseResumeScript](UO-Topic-scripts-runtime#uo-pauseresumescript) — Перемикає ручну паузу активного запуску. Використовуйте для тимчасової зупинки видобутку чи іншої процедури без втрати поточного виконання.
- [UO.PauseScriptsOnDisconnect](UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) — Без параметрів читає; один параметр змінює — пауза після втрати з’єднання.
- [UO.PetsCurrent](UO-Topic-mobiles#uo-petscurrent) — Допомагає заздалегідь вирішити, чи вистачить персонажу місця для наступної прирученої чи покликаної істоти.
- [UO.PetsMax](UO-Topic-mobiles#uo-petsmax) — Допомагає заздалегідь вирішити, чи вистачить персонажу місця для наступної прирученої чи покликаної істоти.
- [UO.PhysicalResist](UO-Topic-character-Part-4#uo-physicalresist) — Читає поле опору поточного персонажа: фізична броня/опір.
- [UO.Picking](UO-Topic-items-Part-2#uo-picking) — Перевіряє, чи курсор клієнта зайнятий піднятим предметом.
- [UO.PlayWav](UO-Topic-sound-visual-environment#uo-playwav) — Відтворює локальний звуковий файл.
- [UO.Poison](UO-Topic-character-Part-4#uo-poison) — Використовує досвід Poisoning, при необхідності на заданій меті.
- [UO.Poisoned](UO-Topic-character-Part-4#uo-poisoned) — Перевіряє отруєння персонажа.
- [UO.PoisonResist](UO-Topic-character-Part-4#uo-poisonresist) — Читає поле опору поточного персонажа: отрута.
- [UO.PredictedDirection](UO-Topic-movement-Part-2#uo-predicteddirection) — Читає прогнозовану сторону напряму після вже поставлених у чергу кроків персонажа.
- [UO.PredictedX](UO-Topic-movement-Part-2#uo-predictedx) — Читає прогнозовану координату X після вже поставлених у чергу кроків персонажа.
- [UO.PredictedY](UO-Topic-movement-Part-2#uo-predictedy) — Читає прогнозовану координату Y після вже поставлених у чергу кроків персонажа.
- [UO.PredictedZ](UO-Topic-movement-Part-2#uo-predictedz) — Читає прогнозовану висоту Z після поставлених у чергу кроків персонажа.
- [UO.Press](UO-Topic-mouse-keyboard#uo-press) — Синтезує одне чи кілька натискань virtual-key.
- [UO.Print](UO-Topic-client-ui#uo-print) — Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.
- [UO.PrivateGetTile](UO-Topic-world-geometry-Part-2#uo-privategettile) — Шукає перший graphic у заданому діапазоні у локальній клітині.
- [UO.ProfileName](UO-Topic-profiles-configuration#uo-profilename) — Читає ім'я поточного профілю.
- [UO.ProfileShardName](UO-Topic-profiles-configuration#uo-profileshardname) — Читає ім'я шарда.
- [UO.ProxyIP](UO-Topic-proxy#uo-proxyip) — Читає адресу проксі поточного профілю, щоб перевірити вибраний маршрут перед підключенням.
- [UO.ProxyPort](UO-Topic-proxy#uo-proxyport) — Читає порт проксі поточного профілю, щоб перевірити пару адрес/порт.

<a name="uo-letter-q"></a>

## Q

- [UO.QuestRequest](UO-Topic-quests-virtues#uo-questrequest) — Запитує серверне меню завдань.

<a name="uo-letter-r"></a>

## R

- [UO.Race](UO-Topic-character-Part-4#uo-race) — Читає расу персонажа із моделі клієнта.
- [UO.Random](UO-Topic-files-json-data#uo-random) — Повертає випадкове ціле число. Нова форма UO.Random(min, max) вибирає число ВІД min ДО max включно.
- [UO.RClick](UO-Topic-mouse-keyboard#uo-rclick) — Синтезує одиночний натиск миші: права кнопка.
- [UO.RDblClick](UO-Topic-mouse-keyboard#uo-rdblclick) — Синтезує подвійне натискання миші: права кнопка.
- [UO.ReadStaticsXY](UO-Topic-world-geometry-Part-2#uo-readstaticsxy) — Читає плоскі static запис поточної карти в клітці.
- [UO.ReceiveObjectName](UO-Topic-items-Part-2#uo-receiveobjectname) — Запитує ім'я single-click запитом.
- [UO.RemoveEarrings](UO-Topic-character-Part-4#uo-removeearrings) — Вимагає зняття предмета із шару Ear.
- [UO.RemoveFigure](UO-Topic-client-ui#uo-removefigure) — Видаляє локальну фігуру карти за її ID.
- [UO.RemoveFromParty](UO-Topic-party#uo-removefromparty) — Запитує видалення учасника групи по serial.
- [UO.RemoveHat](UO-Topic-character-Part-4#uo-removehat) — Запитує зняття предмета із шару Hat.
- [UO.RemoveNeckless](UO-Topic-character-Part-4#uo-removeneckless) — Вимагає зняття предмета з шару Neck.
- [UO.RemoveRing](UO-Topic-character-Part-4#uo-removering) — Запитує зняття предмета із шару Ring.
- [UO.RemoveUserStatic](UO-Topic-world-geometry-Part-2#uo-removeuserstatic) — Видаляє користувача static-запис по ID.
- [UO.Rename](UO-Topic-mobiles#uo-rename) — Запитує зміну імені персонажа/вихованця.
- [UO.RenameMobile](UO-Topic-mobiles#uo-renamemobile) — Запитує зміну імені персонажа/вихованця.
- [UO.ReqProfile](UO-Topic-profiles-configuration#uo-reqprofile) — Друкує відомий profile-текст персонажа.
- [UO.RequestContextMenu](UO-Topic-menus-context-menus#uo-requestcontextmenu) — Вимагає контекстне меню об'єкта.
- [UO.RequestStats](UO-Topic-character-Part-4#uo-requeststats) — Запитує status персонажа по serial.
- [UO.ReqVirtuesGump](UO-Topic-quests-virtues#uo-reqvirtuesgump) — Запрошує вікно чеснот персонажа.
- [UO.Resend](UO-Topic-client-connection#uo-resend) — Надсилає запит повторної синхронізації світу.
- [UO.ResetProfile](UO-Topic-profiles-configuration#uo-resetprofile) — Скидає активний профіль до значень за промовчанням.
- [UO.ResistCold](UO-Topic-character-Part-4#uo-resistcold) — Читає поле опору поточного персонажа: мороз.
- [UO.ResistEnergy](UO-Topic-character-Part-4#uo-resistenergy) — Читає поле опору нинішнього персонажа: енергія.
- [UO.ResistFire](UO-Topic-character-Part-4#uo-resistfire) — Читає поле опору нинішнього персонажа: вогонь.
- [UO.ResistPhysical](UO-Topic-character-Part-4#uo-resistphysical) — Читає поле опору поточного персонажа: фізична броня/опір.
- [UO.ResistPoison](UO-Topic-character-Part-4#uo-resistpoison) — Читає поле опору поточного персонажа: отрута.

<a name="uo-letter-s"></a>

## S

- [UO.Salute](UO-Topic-speech-chat#uo-salute) — Запитує анімацію привітання.
- [UO.SaveConfig](UO-Topic-profiles-configuration#uo-saveconfig) — Зберігає поточний профіль ClassicUO.
- [UO.SaveHotkeys](UO-Topic-profiles-configuration#uo-savehotkeys) — Зберігає макроси та гарячі клавіші.
- [UO.Say](UO-Topic-speech-chat#uo-say) — Відправляє звичайну промову персонажа серверу: наприклад, звернення до банкіра або команду вихованцю.
- [UO.SayU](UO-Topic-speech-chat#uo-sayu) — Відправляє звичайну промову персонажа серверу: наприклад, звернення до банкіра або команду вихованцю.
- [UO.ScanInt](UO-Topic-conversion-compatibility#uo-scanint) — Знаходить перше підписане double/hex-число у рядку, починаючи з позиції.
- [UO.SelectGump](UO-Topic-gumps#uo-selectgump) — Вибір існуючого серверного gump для подальших звернень.
- [UO.SelectIgnoreList](UO-Topic-search-Part-2#uo-selectignorelist) — Перемикає активний іменований пошуковий фільтр. Корисно змінювати набір винятків між видобутком, сортуванням та вибором мети без видалення збережених правил. Сам пошук ця команда не виконує.
- [UO.Self](UO-Topic-character-Part-4#uo-self) — Повертає ID поточного персонажа.
- [UO.Sell](UO-Topic-shops-vendors#uo-sell) — Створює, оновлює або видаляє правило в списку default цього виконання. Нове правило ввімкнене, але вимкнений список не вмикається автоматично. Налаштування графічного профілю не змінюються.
- [UO.SendGumpSelect](UO-Topic-gumps#uo-sendgumpselect) — Надсилає ButtonID для вибраного серверного гампа.
- [UO.SendShopReply](UO-Topic-shops-vendors#uo-sendshopreply) — Відправляє вибір товарів останній активній пропозиції NPC-продавця. Напрямок угоди визначається пропозицією: купівля у NPC або продаж йому.
- [UO.ServerPrint](UO-Topic-client-ui#uo-serverprint) — Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.
- [UO.Set](UO-Topic-profiles-configuration#uo-set) — Змінює одну з трьох legacy-налаштувань.
- [UO.SetARExtParams](UO-Topic-character-Part-4#uo-setarextparams) — Задає сервер зі списку шардів та персонажа для наступного входу. Корисно, коли скрипт повинен перепідключити певним персонажем того ж облікового запису.
- [UO.SetArm](UO-Topic-character-Part-4#uo-setarm) — Запам'ятовує поточну зброю та щит у іменованому наборі.
- [UO.SetARStatus](UO-Topic-character-Part-4#uo-setarstatus) — Вмикає або вимикає автоматичне перепідключення.
- [UO.SetAutoBuyDelay](UO-Topic-shops-vendors#uo-setautobuydelay) — затримка автоматичної купівлі.
- [UO.SetAutoSellDelay](UO-Topic-shops-vendors#uo-setautoselldelay) — затримка автоматичного продажу.
- [UO.SetBadLocation](UO-Topic-search-Part-2#uo-setbadlocation) — Додає X/Y до списку заборонених клітин для наступних маршрутів MoveXY, MoveXYZ та запитів GetPathArray/GetPathArray3D.
- [UO.SetBadObject](UO-Topic-search-Part-2#uo-setbadobject) — Виключає з наступних маршрутів та запитів шляху клітини навколо завантажених предметів світу, вибраних graphic та hue.
- [UO.SetCatchBag](UO-Topic-containers#uo-setcatchbag) — Вибирає контейнер, куди `Grab` переноситиме предмети.
- [UO.SetClassMask](UO-Topic-combat#uo-setclassmask) — Створює або замінює власний клас екіпірування для classMask в UO.AttackNearest. Ви вибираєте ім'я та graphic/type речей; вбудовані назви професій не потрібні.
- [UO.SetContextMenuHook](UO-Topic-menus-context-menus#uo-setcontextmenuhook) — Реєструє одноразовий вибір контекстного меню.
- [UO.SetDefault](UO-Topic-profiles-configuration#uo-setdefault) — Зберігає іменований або serial в стані runtime.
- [UO.SetDress](UO-Topic-character-Part-4#uo-setdress) — Запам'ятовує поточні одягнені одяг та зброю для подальшого відновлення.
- [UO.SetDressSpeed](UO-Topic-character-Part-4#uo-setdressspeed) — Задає паузу між запитами перевдягання.
- [UO.SetEasyUO](UO-Topic-profiles-configuration#uo-seteasyuo) — Записує рядкове значення у Windows registry EasyUO.
- [UO.SetEvent](UO-Topic-scripts-runtime#uo-setevent) — Включає або вимикає спостереження за змінами стану персонажа і дозволяє вибрати одноразову або реакцію, що повторюється.
- [UO.SetEventProc](UO-Topic-scripts-runtime#uo-seteventproc) — Призначає процедуру, яку клієнт запускатиме при зміні стану, що спостерігається: наприклад, при втраті здоров'я, зміні мани або появі нового mobile.
- [UO.SetGlobal](UO-Topic-profiles-configuration#uo-setglobal) — Записує текстове значення за ключем у спільне сховище скриптів і профілів.
- [UO.SetGlobalShared](API-UO-SetGlobalShared) — Записує текстове значення за ключем у спільне сховище скриптів і профілів.
- [UO.SetGump](UO-Topic-gumps#uo-setgump) — Змінює поле серверного gump.
- [UO.SetJournalLine](UO-Topic-journal#uo-setjournalline) — Змінює текст рядка; окрема одноаргументна форма задає нижню межу пошуку.
- [UO.SetMulPath](UO-Topic-profiles-configuration#uo-setmulpath) — Зберігає рядок шляху mulPath у runtime.
- [UO.SetPauseScriptOnDisconnectStatus](UO-Topic-scripts-runtime#uo-setpausescriptondisconnectstatus) — Змінює політику паузи поточного C# власника при втраті з'єднання.
- [UO.SetRec](UO-Topic-record-playback#uo-setrec) — Готує запис наступної legacy-команди UO.
- [UO.SetReceivingContainer](UO-Topic-containers#uo-setreceivingcontainer) — Задає контейнер для майбутнього Grab.
- [UO.SetRunMountTimer](UO-Topic-movement-Part-2#uo-setrunmounttimer) — Задає інтервал кроку бігу верхи. Використовуйте для сповільнення або повернення до стандартної швидкості. Прискорити рух понад стандартний темп цієї команди не можна.
- [UO.SetRunUnmountTimer](UO-Topic-movement-Part-2#uo-setrununmounttimer) — Задає інтервал кроку бігу пішки. Використовуйте для сповільнення або повернення до стандартної швидкості. Прискорити рух понад стандартний темп цієї команди не можна.
- [UO.SetScriptName](UO-Topic-scripts-runtime#uo-setscriptname) — Змінює ім'я одного активного запуску. Допомагає розрізняти завдання в списку і через GetScriptName.
- [UO.SetSeason](UO-Topic-sound-visual-environment#uo-setseason) — Локально змінює сезон, що відображається.
- [UO.SetShowZ](UO-Topic-client-ui#uo-setshowz) — Змінює локальний прапор showZ runtime.
- [UO.SetSilentMode](UO-Topic-client-ui#uo-setsilentmode) — Змінює локальний прапор SilentMode runtime.
- [UO.SetSkillLockState](UO-Topic-skills#uo-setskilllockstate) — Запитує зміну режиму навички.
- [UO.SetStatLockState](UO-Topic-character-Part-4#uo-setstatlockstate) — Запитує зміну режиму характеристики.
- [UO.SetStatState](UO-Topic-character-Part-4#uo-setstatstate) — Запитує зміну режиму характеристики.
- [UO.SetWalkMountTimer](UO-Topic-movement-Part-2#uo-setwalkmounttimer) — Задає інтервал кроку ходьби верхи. Використовуйте для сповільнення або повернення до стандартної швидкості. Прискорити рух понад стандартний темп цієї команди не можна.
- [UO.SetWalkUnmountTimer](UO-Topic-movement-Part-2#uo-setwalkunmounttimer) — Задає інтервал кроку пішки. Використовуйте для сповільнення або повернення до стандартної швидкості. Прискорити рух понад стандартний темп цієї команди не можна.
- [UO.SetWarMode](UO-Topic-combat#uo-setwarmode) — Запитує бойовий чи мирний режим персонажа.
- [UO.Sex](UO-Topic-character-Part-4#uo-sex) — Читає код статі та раси з моделі клієнта.
- [UO.ShardName](UO-Topic-client-connection#uo-shardname) — Читає ім'я шарда.
- [UO.ShardPath](UO-Topic-client-connection#uo-shardpath) — Читає шлях поточного профілю.
- [UO.Shop](UO-Topic-shops-vendors#uo-shop) — Друкує локальний перелік торгових рядків.
- [UO.ShowJournal](UO-Topic-client-ui#uo-showjournal) — Відкриває локальне вікно журналу клієнта.
- [UO.ShutdownWindows](UO-Topic-conversion-compatibility#uo-shutdownwindows) — Завжди відхиляє спробу вимкнення Windows зі скрипту.
- [UO.SingleProcedureExecution](UO-Topic-gameplay-settings#uo-singleprocedureexecution) — Без параметрів читає; один параметр змінює — допуск однієї процедури.
- [UO.SingleProcedurePerFile](UO-Topic-gameplay-settings#uo-singleprocedureperfile) — Без параметрів читає; один параметр змінює — послідовні процедури одного файлу.
- [UO.SkillLockState](UO-Topic-skills#uo-skilllockstate) — Запитує зміну режиму навички.
- [UO.SkillVal](UO-Topic-skills#uo-skillval) — Читає legacy-значення навички або його режим/приріст.
- [UO.Snap](UO-Topic-client-ui#uo-snap) — Зберігає фотографію графічного вікна клієнта.
- [UO.Snoop](UO-Topic-skills#uo-snoop) — Використовує контейнер/об'єкт, зазвичай запитуючи його відкриття.
- [UO.Sound](UO-Topic-sound-visual-environment#uo-sound) — Відтворює звук по ID із ресурсів клієнта.
- [UO.Specmove](UO-Topic-combat#uo-specmove) — Передає один крок кроку безпосередньо bridge.
- [UO.Stam](UO-Topic-character-Part-4#uo-stam) — Читає поточну витривалість із локальної моделі.
- [UO.Stamina](UO-Topic-character-Part-4#uo-stamina) — Читає поточну витривалість із локальної моделі.
- [UO.StartScript](UO-Topic-scripts-runtime#uo-startscript) — Запускає сценарій C# за шляхом і повертає кількість активних запусків або код помилки.
- [UO.StealthCnt](UO-Topic-skills#uo-stealthcnt) — Читає локальний лічильник зміщення персонажа у скритності.
- [UO.Step](UO-Topic-movement-Part-2#uo-step) — Запитує одиночний крок/поворот і, якщо був відправлений крок, чекає на підтвердження сервера.
- [UO.StepQ](UO-Topic-movement-Part-2#uo-stepq) — Запитує один крок через чергу; додаткова форма може чекати на звільнення черги та підтвердження.
- [UO.StopAllScripts](UO-Topic-scripts-runtime#uo-stopallscripts) — Працює лише із запусками поточного сеансу. Відкрита вкладка без виконання не є активним запуском. Зупинка не видаляє вихідний файл і не вимикає з'єднання з сервером.
- [UO.StopBoat](UO-Topic-boats#uo-stopboat) — Запитує зупинку руху човна.
- [UO.StopScript](UO-Topic-scripts-runtime#uo-stopscript) — Запитує скасування одного активного запуску, у тому числі на паузі. Використовуйте, коли роботу цього запуску потрібно закінчити, а не продовжити пізніше.
- [UO.Str](UO-Topic-character-Part-4#uo-str) — Читає поточну силу (Strength) персонажа.
- [UO.Strength](UO-Topic-character-Part-4#uo-strength) — Читає поточну силу (Strength, Convert. ToString) персонажа.
- [UO.SubExists](UO-Topic-scripts-runtime#uo-subexists) — Перевіряє, чи зареєстрований C#-делегат із зазначеним ім'ям у поточному виконанні.

<a name="uo-letter-t"></a>

## T

- [UO.Target](UO-Topic-targeting#uo-target) — Скасовує/ставить очікувану мету або відправляє явний target-пакет.
- [UO.TargetByResource](UO-Topic-targeting#uo-targetbyresource) — Шукає предмет по graphic, готує задану мету та використовує знайдений предмет.
- [UO.TargetID](UO-Topic-targeting#uo-targetid) — Читає ідентифікатор поточного курсору цілі.
- [UO.Targeting](UO-Topic-targeting#uo-targeting) — Перевіряє наявність активного курсора вибору мети клієнта.
- [UO.TargetPresent](UO-Topic-targeting#uo-targetpresent) — Перевіряє наявність активного курсора вибору мети клієнта.
- [UO.TargetToObject](UO-Topic-targeting#uo-targettoobject) — Негайно відповідає вже активний серверний приціл serial об'єкта.
- [UO.TargetToTile](UO-Topic-targeting#uo-targettotile) — Негайно відповідає вже активний серверний приціл координатами тайла.
- [UO.TargetToXYZ](UO-Topic-targeting#uo-targettoxyz) — Негайно відповідає вже активний серверний приціл координатами тайла.
- [UO.Terminate](UO-Topic-scripts-runtime#uo-terminate) — Запитує завершення указаного, останнього запущеного або всіх запусків.
- [UO.TerminateAll](UO-Topic-scripts-runtime#uo-terminateall) — Запитує завершення всіх поточних запусків у сеансі.
- [UO.TextClear](UO-Topic-client-ui#uo-textclear) — Очищає буфер локального вікна.
- [UO.TextClose](UO-Topic-client-ui#uo-textclose) — Закриває локальне вікно тексту, зберігаючи буфер.
- [UO.TextOpen](UO-Topic-client-ui#uo-textopen) — Відкриває локальне вікно тексту.
- [UO.TextPrint](UO-Topic-client-ui#uo-textprint) — Додає рядок до локального текстового вікна та відкриває його.
- [UO.TicksAnim](UO-Topic-sound-visual-environment#uo-ticksanim) — Читає збережену позначку TicksAnim.
- [UO.TicksDead](UO-Topic-character-Part-4#uo-ticksdead) — Читає чи вперше встановлює позначку поміченої смерті.
- [UO.TicksSkill](UO-Topic-skills#uo-ticksskill) — Читає збережену позначку TicksSkill.
- [UO.TicksSpell](UO-Topic-magic#uo-ticksspell) — Читає збережену позначку TicksSpell.
- [UO.TicksTarget](UO-Topic-targeting#uo-tickstarget) — Читає позначку часу останньої підготовки мети через WaitTargetObject/WaitTargetTile та їх оболонки, що викликають.
- [UO.TicksUse](UO-Topic-items-Part-2#uo-ticksuse) — Читає збережену позначку TicksUse.
- [UO.Time](UO-Topic-scripts-runtime#uo-time) — Читає місцеву добу комп'ютера числом HHMMSS. Зручна для вибору дозволеного часу, не для вимірювання тривалості.
- [UO.Timer](UO-Topic-scripts-runtime#uo-timer) — Читає час роботи поточного runtime в десятих частках секунди. Підходить для власних затримок та позначок дій.
- [UO.ToggleFly](UO-Topic-character-Part-4#uo-togglefly) — Запитує перемикання польоту свого Gargoyle: із землі — у політ, із польоту — на землю.
- [UO.Track](UO-Topic-skills#uo-track) — Створює або видаляє локальну стрілку до координат. Допомагає відзначити місце повернення. Не запускає досвід Tracking, не шукає істот і не переміщає персонажа.
- [UO.TradeCheck](UO-Topic-trade#uo-tradecheck) — Читає прапорці згоди; Трипараметрова форма також змінює власний прапорець.
- [UO.TradeContainer](UO-Topic-trade#uo-tradecontainer) — Повертає serial свого контейнера обміну як hex-рядок.
- [UO.TradeCount](UO-Topic-trade#uo-tradecount) — Повертає кількість відкритих вікон обміну.
- [UO.TradeName](UO-Topic-trade#uo-tradename) — Повертає ім'я партнера із вікна обміну за індексом від нуля.
- [UO.TradeOpponent](UO-Topic-trade#uo-tradeopponent) — Повертає serial контейнер партнера як hex-рядок; це не ID персонажа.

<a name="uo-letter-u"></a>

## U

- [UO.Undress](UO-Topic-character-Part-5#uo-undress) — Знімає одяг та обладунки з шарів 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Руки, волосся, бороду, рюкзак, верхова тварина та банк не торкається.
- [UO.Unequip](UO-Topic-character-Part-5#uo-unequip) — Знімає свою річ із вказаного шару у власний рюкзак.
- [UO.UnequipItems](UO-Topic-character-Part-5#uo-unequipitems) — Знімає перелічені власні одягнені речі у рюкзак. ID чужої речі не знімає вашу річ з того ж шару.
- [UO.UnsetArm](UO-Topic-character-Part-5#uo-unsetarm) — Видаляє запис іменованого набору зброї, не роззброюючи персонажа.
- [UO.UnsetCatchBag](UO-Topic-containers#uo-unsetcatchbag) — Очищує контейнер для прийому Grab.
- [UO.UnsetDress](UO-Topic-character-Part-5#uo-unsetdress) — Видаляє запис іменованого набору одягу, не знімаючи речі.
- [UO.UnsetReceivingContainer](UO-Topic-containers#uo-unsetreceivingcontainer) — Очищає збережений контейнер прийому.
- [UO.UOAMessage](UO-Topic-speech-chat#uo-uoamessage) — Друкує локальне повідомлення ClassicUO з ​​hue, встановленим UO.FontColor. Підходить для повідомлень скрипту про запаси, стан маршруту або завершення етапу.
- [UO.UOSay](UO-Topic-speech-chat#uo-uosay) — Відправляє звичайну промову персонажа серверу: наприклад, звернення до банкіра або команду вихованцю.
- [UO.UOSayColor](UO-Topic-speech-chat#uo-uosaycolor) — Відправляє звичайну промову персонажа серверу: наприклад, звернення до банкіра або команду вихованцю.
- [UO.UpdateFigure](UO-Topic-client-ui#uo-updatefigure) — Замінює опис наявної локальної фігури картки.
- [UO.UpdateObject](UO-Topic-items-Part-2#uo-updateobject) — Вимагає оновлення вже завантаженого об'єкта.
- [UO.UseAbility](UO-Topic-combat#uo-useability) — Запитує здатність, доступну поточній зброї.
- [UO.UseFromGround](UO-Topic-items-Part-2#uo-usefromground) — Шукає об'єкт заданого graphic на землі/у світі та відразу викликає його застосування.
- [UO.UseItemOnMobile](UO-Topic-items-Part-2#uo-useitemonmobile) — Готує мету персонажа та використовує предмет.
- [UO.UseObject](UO-Topic-items-Part-2#uo-useobject) — Запитує використання об'єкта по serial. Bridge викликає GameActions.DoubleClick; предмет не шукається за type.
- [UO.UseOtherPaperdollScroll](UO-Topic-character-Part-5#uo-useotherpaperdollscroll) — Використовує вказаний serial через bridge.UseObject, зазвичай відкриваючи paperdoll персонажа.
- [UO.UsePrimaryAbility](UO-Topic-combat#uo-useprimaryability) — Викликає основну здатність зброї.
- [UO.UseProxy](UO-Topic-proxy#uo-useproxy) — Перевіряє, чи підключено цей сеанс через проксі.
- [UO.UseRec](UO-Topic-record-playback#uo-userec) — Повторює збережену legacy-команду UO.
- [UO.UserObject](UO-Topic-items-Part-2#uo-userobject) — Дозволяє serialOrName через GetObject і викликає UseObject. Рядкове ім'я - аліас об'єкта, не ім'я graphic/type.
- [UO.UserStaticExists](UO-Topic-world-geometry-Part-2#uo-userstaticexists) — Перевіряє наявність ID у користувацьких static-записах.
- [UO.UseSecondaryAbility](UO-Topic-combat#uo-usesecondaryability) — Викликає додаткову здатність до зброї.
- [UO.UseSelfPaperdollScroll](UO-Topic-character-Part-5#uo-useselfpaperdollscroll) — Використовує поточний персонаж, зазвичай відкриваючи paperdoll.
- [UO.UseSkill](UO-Topic-skills#uo-useskill) — Просить сервер застосувати навичку за назвою.
- [UO.UseType](UO-Topic-items-Part-2#uo-usetype) — Знаходить один предмет потрібного graphic/type та застосовує його.
- [UO.UseVirtue](UO-Topic-quests-virtues#uo-usevirtue) — Запитує застосування чесноти.
- [UO.UseWorldObject](UO-Topic-items-Part-2#uo-useworldobject) — Дозволяє serialOrName через GetObject і викликає UseObject. Рядкове ім'я - аліас об'єкта, не ім'я graphic/type.

<a name="uo-letter-v"></a>

## V

- [UO.VendorMenu](UO-Topic-shops-vendors#uo-vendormenu) — Використовує продавця або реєструє постійне menu hook.
- [UO.Version](UO-Topic-diagnostics-introspection#uo-version) — Друкує назву та версію runtime продукту.
- [UO.ViewRange](UO-Topic-gameplay-settings#uo-viewrange) — Без параметрів читає; один параметр змінює — запитана дальність видимості.

<a name="uo-letter-w"></a>

## W

- [UO.Wait](UO-Topic-scripts-runtime#uo-wait) — Зупиняє поточний скрипт на задану кількість мілісекунд. Корисно між повторними перевірками стану, щоб скрипт не крутив безперервний цикл.
- [UO.WaitForClientTargetResponse](UO-Topic-targeting#uo-waitforclienttargetresponse) — Чекає на завершення локального вибору ClientRequestObjectTarget/ClientRequestTileTarget.
- [UO.WaitForTarget](UO-Topic-targeting#uo-waitfortarget) — Чекає на появу активного курсора мети в межах тайм-ауту.
- [UO.WaitGump](UO-Topic-gumps#uo-waitgump) — Реєструє послідовність одноразових відповідей кнопки. Скрипт продовжує роботу одразу; відсутність вікна не викликає 30-секундну затримку.
- [UO.WaitGumpCheck](UO-Topic-gumps#uo-waitgumpcheck) — Змінює до трьох полів checkbox у поточного gump.
- [UO.WaitGumpEntry](UO-Topic-gumps#uo-waitgumpentry) — Змінює до трьох полів текстовогоцентру у поточного gump.
- [UO.Waiting](UO-Topic-scripts-runtime#uo-waiting) — Перевіряє, чи залишилися підготовлені відповіді у черзі target.
- [UO.WaitingForJournalText](UO-Topic-journal-Part-2#uo-waitingforjournaltext) — Очікує текст із додатковими режимами порівняння та необов'язковим запуском навички/предмету.
- [UO.WaitingForMenu](UO-Topic-menus-context-menus#uo-waitingformenu) — Обмежено чекає необхідну кількість появи server menu.
- [UO.WaitingMenu](UO-Topic-menus-context-menus#uo-waitingmenu) — Читає _world.ServerMenus.Snapshot().Length != 0.
- [UO.WaitJournalLine](UO-Topic-journal-Part-2#uo-waitjournalline) — Очікує відповідне повідомлення у локальному журналі.
- [UO.WaitJournalLineSystem](UO-Topic-journal-Part-2#uo-waitjournallinesystem) — Очікує відповідне повідомлення з ім'ям автора System.
- [UO.WaitMenu](UO-Topic-menus-context-menus#uo-waitmenu) — Кожна пара заголовок/пункт додає одне одноразове правило; форми з 2/4/6 аргументами створюють відповідно 1/2/3 правила.
- [UO.WaitTarget](UO-Topic-targeting#uo-waittarget) — Ставить serial у чергу наступного target-запиту, або вибирає мету по фільтрам.
- [UO.WaitTargetGround](UO-Topic-targeting#uo-waittargetground) — Шукає річ graphic/hue та ставить його у чергу наступної мети.
- [UO.WaitTargetLast](UO-Topic-targeting#uo-waittargetlast) — Готує відповідь на наступний серверний приціл через аліас lasttarget.
- [UO.WaitTargetObject](UO-Topic-targeting#uo-waittargetobject) — Готує одну чи дві послідовні відповіді serial на серверні приціли.
- [UO.WaitTargetObjectType](UO-Topic-targeting#uo-waittargetobjecttype) — Готує дві послідовні цілі: заданий об'єкт та знайдений предмет землі.
- [UO.WaitTargetSelf](UO-Topic-targeting#uo-waittargetself) — Готує відповідь на наступний серверний приціл через аліас self.
- [UO.WaitTargetTile](UO-Topic-targeting#uo-waittargettile) — Готує координатну ціль із необов'язковою графікою тайлу.
- [UO.WaitTargetType](UO-Topic-targeting#uo-waittargettype) — Шукає річ graphic/hue та ставить його у чергу наступної мети.
- [UO.WaitTargetXYZ](UO-Topic-targeting#uo-waittargetxyz) — Готує координатну мету з graphic = 0 для наступного серверного прицілу.
- [UO.WaitTextEntry](UO-Topic-menus-context-menus#uo-waittextentry) — Намагається записати текст у textentry поточного gump.
- [UO.WarMode](UO-Topic-combat#uo-warmode) — Читає чи запитує бойовий режим персонажа.
- [UO.WarTargetID](UO-Topic-combat#uo-wartargetid) — Читає serial останньої мети атаки.
- [UO.WearItem](UO-Topic-character-Part-5#uo-wearitem) — Вдягає обраний предмет на числовий шар свого персонажа.
- [UO.Weight](UO-Topic-character-Part-5#uo-weight) — Читає лічильник статусу свого персонажа: поточна вага у stones.
- [UO.WorldNum](UO-Topic-world-geometry-Part-2#uo-worldnum) — Читає номер поточної картки із моделі клієнта.

<a name="uo-letter-x"></a>

## X

- [UO.X](UO-Topic-world-geometry-Part-2#uo-x) — Читає координату X із моделі клієнта.

<a name="uo-letter-y"></a>

## Y

- [UO.Y](UO-Topic-world-geometry-Part-2#uo-y) — Читає координату Y із моделі клієнта.

<a name="uo-letter-z"></a>

## Z

- [UO.Z](UO-Topic-world-geometry-Part-2#uo-z) — Читає висоту Z із моделі клієнта.

<!-- GAMEPLAY-API -->

## Стан виконання та ігрові налаштування

[Стан виконання та ігрові налаштування](Script-Gameplay-Settings)
