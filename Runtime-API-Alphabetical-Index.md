[Українська](Runtime-API-Alphabetical-Index) · [Русский](RU-Runtime-API-Alphabetical-Index) · [English](EN-Runtime-API-Alphabetical-Index) · [Deutsch](DE-Runtime-API-Alphabetical-Index) · [Français](FR-Runtime-API-Alphabetical-Index) · [Italiano](IT-Runtime-API-Alphabetical-Index) · [Español](ES-Runtime-API-Alphabetical-Index) · [繁體中文](ZH-TW-Runtime-API-Alphabetical-Index) · [日本語](JA-Runtime-API-Alphabetical-Index) · [한국어](KO-Runtime-API-Alphabetical-Index)

# Ігровий API UO: алфавітний покажчик

[Події ігрового клієнта](CSharp-Events#uo-client-events)



[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Усі зареєстровані C#-імена представлені окремими картками. Реєстр імені в C# значущий; сигнатура та допустимі значення наведені у картці.

[Коли використовувати команди UO](API-When-to-Use)

<!-- UO-ALPHABET-NAV -->
<!-- UO-PURPOSE-SUMMARIES -->

[A](Runtime-API-Alphabetical-Index#uo-letter-a) · [B](Runtime-API-Alphabetical-Index#uo-letter-b) · [C](Runtime-API-Alphabetical-Index#uo-letter-c) · [D](Runtime-API-Alphabetical-Index#uo-letter-d) · [E](Runtime-API-Alphabetical-Index#uo-letter-e) · [F](Runtime-API-Alphabetical-Index#uo-letter-f) · [G](Runtime-API-Alphabetical-Index#uo-letter-g) · [H](Runtime-API-Alphabetical-Index#uo-letter-h) · [I](Runtime-API-Alphabetical-Index#uo-letter-i) · [J](Runtime-API-Alphabetical-Index#uo-letter-j) · [K](Runtime-API-Alphabetical-Index#uo-letter-k) · [L](Runtime-API-Alphabetical-Index#uo-letter-l) · [M](Runtime-API-Alphabetical-Index#uo-letter-m) · [N](Runtime-API-Alphabetical-Index#uo-letter-n) · [O](Runtime-API-Alphabetical-Index#uo-letter-o) · [P](Runtime-API-Alphabetical-Index#uo-letter-p) · [Q](Runtime-API-Alphabetical-Index#uo-letter-q) · [R](Runtime-API-Alphabetical-Index#uo-letter-r) · [S](Runtime-API-Alphabetical-Index#uo-letter-s) · [T](Runtime-API-Alphabetical-Index#uo-letter-t) · [U](Runtime-API-Alphabetical-Index#uo-letter-u) · [V](Runtime-API-Alphabetical-Index#uo-letter-v) · [W](Runtime-API-Alphabetical-Index#uo-letter-w) · [X](Runtime-API-Alphabetical-Index#uo-letter-x) · [Y](Runtime-API-Alphabetical-Index#uo-letter-y) · [Z](Runtime-API-Alphabetical-Index#uo-letter-z)

<a name="uo-letter-a"></a>

## A

- [UO.ActivateHandle](UO-Commands-01#entry-api-uo-activatehandle) — Надсилає Windows/SDL запит підняти вікно поточного клієнта на передній план.
- [UO.AddChatUserIgnore](UO-Commands-01#entry-api-uo-addchatuserignore) — Додає ім'я відправника до локального списку фільтрації повідомлень журналу. Фільтр діє у цьому клієнті і не надсилає запит на сервер.
- [UO.AddDir](UO-Commands-01#entry-api-uo-adddir) — Значення додається до списку `AddDir` поточного стану runtime. Сам виклик не передає пакет руху, не рухає персонажа та не має документованого публічного getter для читання цього списку.
- [UO.AddFigure](UO-Commands-01#entry-api-uo-addfigure) — Додає локальну фігуру на карту світу ClassicUO та повертає її ідентифікатор. Фігура зберігається на стороні клієнта, ігровий сервер не повідомляється.
- [UO.AddFindList](UO-Commands-01#entry-api-uo-addfindlist) — Додає правило type/hue до іменованого набору для UO.FindList. Набір дозволяє повторно шукати кілька видів предметів або тіл mobiles і задавати пріоритет типів порядку додавання.
- [UO.AddGate](UO-Commands-01#entry-api-uo-addgate) — Значення додається до списку `AddGate` поточного стану runtime. У ClassicUO цей compatibility-list не викликає ігрову дію і немає документованого публічного getter для читання.
- [UO.AddGumpIgnoreByID](UO-Commands-01#entry-api-uo-addgumpignorebyid) — Додає числовий ID gump у локальний список винятків, що використовується `UO.GetGumpInfo`.
- [UO.AddGumpIgnoreBySerial](UO-Commands-01#entry-api-uo-addgumpignorebyserial) — Додає serial gump до локального списку винятків, що використовується `UO.GetGumpInfo`.
- [UO.AddIgnoreList](UO-Commands-01#entry-api-uo-addignorelist) — Готує іменований набір речей, які треба пропускати під час пошуку: наприклад, не підбирати золото або не вибирати речі певного кольору.
- [UO.AddJournalIgnore](UO-Commands-01#entry-api-uo-addjournalignore) — Додає локальний фільтр для записів ігрового журналу ClassicUO.
- [UO.AddObject](UO-Commands-01#entry-api-uo-addobject) — Зберігає названий serial об'єкта для подальшого використання скриптами. Двоххаргументна форма ставить об'єкт відразу; одноаргументна запускає вибір об'єкта курсором.
- [UO.AddRecall](UO-Commands-01#entry-api-uo-addrecall) — Значення додається до списку `AddRecall` поточного стану runtime. У ClassicUO цей compatibility-list сам не відправляє ігрові команди і не має документованого публічного getter для читання.
- [UO.AddStep](UO-Commands-01#entry-api-uo-addstep) — Кожен виклик додає рядкове представлення аргументу до списку `AddStep` поточного стану runtime. Ця legacy-запис не відправляє команду руху і не має публічного getter у поточній реалізації.
- [UO.AddToJournal](UO-Commands-01#entry-api-uo-addtojournal) — Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.
- [UO.AddToSystemJournal](UO-Commands-01#entry-api-uo-addtosystemjournal) — Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.
- [UO.AddToSystemJournalEx](UO-Commands-01#entry-api-uo-addtosystemjournalex) — Виводить локальний рядок у ігрове вікно та журнал із наближеним відображенням заданого оформлення. Корисно для помітних діагностичних повідомлень скрипта.
- [UO.AddType](UO-Commands-01#entry-api-uo-addtype) — Зберігає зрозуміле ім'я для графічного типу предмета або mobile тіла.
- [UO.AddUserStatic](UO-Commands-01#entry-api-uo-adduserstatic) — Додає запис користувача статика в локальний стан скриптів.
- [UO.Alarm](UO-Commands-01#entry-api-uo-alarm) — Друкує слово Alarm у локальний системний журнал ClassicUO. Використовуйте як замітку про умову в скрипті.
- [UO.Alive](UO-Commands-01#entry-api-uo-alive) — Перевіряє наявність об'єкта без ознак смерті.
- [UO.AllPrice](UO-Commands-01#entry-api-uo-allprice) — Умикає автоматичне введення ціни після розміщення предмета в інвентарі власного торговця.
- [UO.AlwaysRun](UO-Commands-01#entry-api-uo-alwaysrun) — постійний біг цього виконання.
- [UO.ApiNameExists](UO-Commands-01#entry-api-uo-apinameexists) — Перевіряє реєстрацію імені викликаної нативної функції.
- [UO.ApiParameterExists](UO-Commands-01#entry-api-uo-apiparameterexists) — Перевіряє реєстрацію значення runtime чи іменованого об'єкта.
- [UO.ApiSignatureExists](UO-Commands-01#entry-api-uo-apisignatureexists) — Перевіряє реєстрацію імені із заданим числом аргументів.
- [UO.Arm](UO-Commands-02#entry-api-uo-arm) — Відновлює раніше збережений іменований набір зброї та щита.
- [UO.Armor](UO-Commands-02#entry-api-uo-armor) — Читає поле опору поточного персонажа: фізична броня/опір.
- [UO.Attack](UO-Commands-02#entry-api-uo-attack) — Надсилає запит атаки на конкретний serial. Підходить, коли ціль вже обрана користувачем або знайдена іншою командою; самостійного пошуку по одягу/дистанції тут немає.
- [UO.AttackNearest](UO-Commands-02#entry-api-uo-attacknearest) — Вибирає одну потрібну бойову мету і передає її обробникові атаки.
- [UO.AutoBuy](UO-Commands-02#entry-api-uo-autobuy) — Створює, оновлює або видаляє правило в списку default цього виконання. Нове правило ввімкнене, але вимкнений список не вмикається автоматично. Налаштування графічного профілю не змінюються.
- [UO.AutoBuyDelay](UO-Commands-02#entry-api-uo-autobuydelay) — Без параметрів читає; один параметр змінює — затримка автоматичної купівлі.
- [UO.AutoBuyEnabled](UO-Commands-02#entry-api-uo-autobuyenabled) — Без параметрів читає; один параметр змінює — автоматична купівля.
- [UO.AutoBuyEx](UO-Commands-02#entry-api-uo-autobuyex) — Створює, оновлює або видаляє правило в списку default цього виконання. Нове правило ввімкнене, але вимкнений список не вмикається автоматично. Налаштування графічного профілю не змінюються.
- [UO.AutoBuyLists](UO-Commands-02#entry-api-uo-autobuylists) — Без параметрів читає; один параметр змінює — списки правил купівлі.
- [UO.AutoBuyRules](UO-Commands-02#entry-api-uo-autobuyrules) — Без параметрів читає; один параметр змінює — правила купівлі.
- [UO.AutoCloseDoorDelayMs](UO-Commands-02#entry-api-uo-autoclosedoordelayms) — Без параметрів читає; один параметр змінює — затримка закриття дверей.
- [UO.AutoCloseDoors](UO-Commands-02#entry-api-uo-autoclosedoors) — Без параметрів читає; один параметр змінює — закриття дверей позаду.
- [UO.AutoloadFile](UO-Commands-02#entry-api-uo-autoloadfile) — Без параметрів читає; один параметр змінює — вибір стартового файлу.
- [UO.AutoLootBagSerial](UO-Commands-02#entry-api-uo-autolootbagserial) — Без параметрів читає; один параметр змінює — сумка для здобичі.
- [UO.AutoLootDelay](UO-Commands-02#entry-api-uo-autolootdelay) — Без параметрів читає; один параметр змінює — затримка збирання здобичі.
- [UO.AutoLootEnabled](UO-Commands-02#entry-api-uo-autolootenabled) — Без параметрів читає; один параметр змінює — автоматичне збирання здобичі.
- [UO.AutoLootFromGround](UO-Commands-02#entry-api-uo-autolootfromground) — Без параметрів читає; один параметр змінює — збирання з землі.
- [UO.AutoLootLists](UO-Commands-02#entry-api-uo-autolootlists) — Без параметрів читає; один параметр змінює — списки правил здобичі.
- [UO.AutoLootRange](UO-Commands-02#entry-api-uo-autolootrange) — Без параметрів читає; один параметр змінює — радіус збирання здобичі.
- [UO.AutoLootRules](UO-Commands-02#entry-api-uo-autolootrules) — Без параметрів читає; один параметр змінює — правила здобичі.
- [UO.AutoMenu](UO-Commands-02#entry-api-uo-automenu) — На кожному оновленні клієнт шукає відкрите меню з підрядком `prompt` у заголовку та пункт із підрядком `choice`, без урахування регістру.
- [UO.AutoNavigateAroundObstacles](UO-Commands-02#entry-api-uo-autonavigatearoundobstacles) — Без параметрів читає; один параметр змінює — обхід перешкод у командах Step.
- [UO.AutoSell](UO-Commands-02#entry-api-uo-autosell) — Створює, оновлює або видаляє правило в списку default цього виконання. Нове правило ввімкнене, але вимкнений список не вмикається автоматично. Налаштування графічного профілю не змінюються.
- [UO.AutoSellDelay](UO-Commands-02#entry-api-uo-autoselldelay) — Без параметрів читає; один параметр змінює — затримка автоматичного продажу.
- [UO.AutoSellEnabled](UO-Commands-02#entry-api-uo-autosellenabled) — Без параметрів читає; один параметр змінює — автоматичний продаж.
- [UO.AutoSellLists](UO-Commands-02#entry-api-uo-autoselllists) — Без параметрів читає; один параметр змінює — списки правил продажу.
- [UO.AutoSellRules](UO-Commands-02#entry-api-uo-autosellrules) — Без параметрів читає; один параметр змінює — правила продажу.

<a name="uo-letter-b"></a>

## B

- [UO.Backpack](UO-Commands-03#entry-api-uo-backpack) — Повертає ID одягненого рюкзака поточного персонажа.
- [UO.BandageSelf](UO-Commands-03#entry-api-uo-bandageself) — Ставить персонажа як UO.Wait-target і використовує на собі бинт типу `0x0E21`, вибраний з рюкзака. Операція надсилається клієнтом і виконується сервером асинхронно.
- [UO.BookClearText](UO-Commands-03#entry-api-uo-bookcleartext) — Видаляє текст усіх сторінок відкритої книги, що редагується, зберігаючи заголовок і автора.
- [UO.BookGetPageText](UO-Commands-03#entry-api-uo-bookgetpagetext) — Читає текст однієї сторінки останньої відкритої книги.
- [UO.BookSetHeader](UO-Commands-03#entry-api-uo-booksetheader) — Задає заголовок і автора відкритої книги, що редагується.
- [UO.BookSetPageText](UO-Commands-03#entry-api-uo-booksetpagetext) — Замінює текст однієї сторінки відкритої книги, що редагується.
- [UO.BookSetText](UO-Commands-03#entry-api-uo-booksettext) — Записує текст з першої сторінки відкритої книги, що редагується.
- [UO.Bow](UO-Commands-03#entry-api-uo-bow) — Відправляє дію персонажа bow через GameActions.EmoteAction.
- [UO.Buy](UO-Commands-03#entry-api-uo-buy) — Створює, оновлює або видаляє правило в списку default цього виконання. Нове правило ввімкнене, але вимкнений список не вмикається автоматично. Налаштування графічного профілю не змінюються.

<a name="uo-letter-c"></a>

## C

- [UO.CalcDir](UO-Commands-03#entry-api-uo-calcdir) — Обчислює напрямок від однієї світової точки до іншої. Персонаж у своїй не пересувається.
- [UO.CallSub](UO-Commands-03#entry-api-uo-callsub) — Запускає C#-делегат, заздалегідь зареєстрований у поточному виконанні через RegisterRoutine(name, handler).
- [UO.CancelAllMenuHooks](UO-Commands-03#entry-api-uo-cancelallmenuhooks) — Видаляє всі зареєстровані автоматичні hooks старих серверних меню клієнта.
- [UO.CancelGump](API-UO-CancelGump) — Закриває вибраний серверний gump через сумісний резолвер CloseSimpleGump.
- [UO.CancelMenu](API-UO-CancelMenu) — Видаляє всі зареєстровані автоматичні hooks старих серверних меню клієнта.
- [UO.CancelMove](UO-Commands-03#entry-api-uo-cancelmove) — Відключає дозвіл подальшого руху скриптом через MoveOff.
- [UO.CancelTarget](API-UO-CancelTarget) — Скасує активний курсор та очищає підготовлені відповіді на приціл.
- [UO.CancelTrade](UO-Commands-03#entry-api-uo-canceltrade) — Скасує обраний обмін і закриває вікно.
- [UO.CancelWaitTarget](UO-Commands-03#entry-api-uo-cancelwaittarget) — Очищає підготовлені відповіді приціл.
- [UO.CanChangeName](UO-Commands-03#entry-api-uo-canchangename) — Перевіряє відомий клієнту ознака можливості перейменувати mobile.
- [UO.Cast](UO-Commands-03#entry-api-uo-cast) — Запитує застосування заклинання за назвою.
- [UO.CastAbility](UO-Commands-03#entry-api-uo-castability) — Перемикає вибрану здатність поточної зброї через UseAbility: повторний виклик вже вибраної здатності знімає вибір.
- [UO.CastToObject](UO-Commands-03#entry-api-uo-casttoobject) — Ставить очікувану об'єктну мету і відправляє заклинання на ім'я або числове ID.
- [UO.ChangeJournalLength](UO-Commands-03#entry-api-uo-changejournallength) — Змінює межу історії журналів клієнта, що зберігається.
- [UO.ChangeProfile](UO-Commands-03#entry-api-uo-changeprofile) — Змінює вибраний профіль наступного підключення самостійного клієнта, коли сесія вимкнена.
- [UO.CharacterTitle](UO-Commands-03#entry-api-uo-charactertitle) — Читає титул персонажа.
- [UO.CharName](UO-Commands-03#entry-api-uo-charname) — Читає ім'я персонажа.
- [UO.CharPrint](UO-Commands-03#entry-api-uo-charprint) — Створює видимий лише вам напис над завантаженим об’єктом: наприклад, позначку вибраної цілі або попередження над власним персонажем.
- [UO.CharTitle](UO-Commands-03#entry-api-uo-chartitle) — Читає титул персонажа.
- [UO.CheckLag](UO-Commands-04#entry-api-uo-checklag) — Перевіряє, чи отримана свіжа відповідь ігрового сервера за відведений час. Зручна перед продовженням скрипта після затримки мережі.
- [UO.CheckLOS](UO-Commands-04#entry-api-uo-checklos) — Перевіряє локальну прохідність лінії між двома точками карти через CheckPortableLineOfSight.
- [UO.CircleTrans](UO-Commands-04#entry-api-uo-circletrans) — Читає або змінює налаштування прозорості активного профілю.
- [UO.ClearBadLocationList](UO-Commands-04#entry-api-uo-clearbadlocationlist) — Видаляє всі пари, збережені SetBadLocation.
- [UO.ClearBadObjectList](UO-Commands-04#entry-api-uo-clearbadobjectlist) — Видаляє всі правила type/hue/radius, додані SetBadObject у поточному runtime.
- [UO.ClearChatUserIgnore](UO-Commands-04#entry-api-uo-clearchatuserignore) — Видаляє всі реєстронезалежні фільтри імен відправників JournalManager.
- [UO.ClearClassMask](UO-Commands-04#entry-api-uo-clearclassmask) — Видаляє одне правило екіпіровки або всі правила поточного скриптового runtime. Корисно перед переналаштуванням наборів або вимкненням тимчасового пріоритету.
- [UO.ClearContextMenu](UO-Commands-04#entry-api-uo-clearcontextmenu) — Видаляє поточну локальну модель контекстного меню.
- [UO.ClearFigures](UO-Commands-04#entry-api-uo-clearfigures) — Видаляє всі користувача фігури карти та їх записи runtime.
- [UO.ClearFindList](UO-Commands-04#entry-api-uo-clearfindlist) — Видаляє визначення одного найменованого набору пошуку або всіх наборів AddFindList поточного runtime. Використовується перед повторним налаштуванням фільтрів, щоб правила не накопичувалися.
- [UO.ClearGumpsIgnore](UO-Commands-04#entry-api-uo-cleargumpsignore) — Очищає обидва набори ігнорованих gump ID і gump serial runtime.
- [UO.ClearIgnoreList](UO-Commands-04#entry-api-uo-clearignorelist) — Скидає винятки пошуку. З ім'ям лише один набір type/hue. Без аргументів — усі іменовані набори та всі serial, додані через Ignore. Корисно розпочати нове сортування із чистими правилами.
- [UO.ClearInfoWindow](UO-Commands-04#entry-api-uo-clearinfowindow) — Очищає рядки клієнтського текстового вікна.
- [UO.ClearJournal](UO-Commands-04#entry-api-uo-clearjournal) — Видаляє рядки із загального локального журналу.
- [UO.ClearJournalIgnore](UO-Commands-04#entry-api-uo-clearjournalignore) — Видаляє всі текстові фільтри JournalManager.
- [UO.ClearShopList](UO-Commands-04#entry-api-uo-clearshoplist) — Очищає правила купівлі й продажу цього власника та вимикає обидві автоматизації. Визначення списків і правила здобичі не очищаються. Команда не скасовує запит, уже надісланий серверу.
- [UO.ClearSystemJournal](UO-Commands-04#entry-api-uo-clearsystemjournal) — Видаляє рядки з іменем автора System.
- [UO.ClearUserStatics](UO-Commands-04#entry-api-uo-clearuserstatics) — Видаляє всі власні static записи runtime і локальні статичні об'єкти менеджера.
- [UO.Click](UO-Commands-04#entry-api-uo-click) — Відправляє одиночне клацання по об'єкту через GameActions.SingleClick.
- [UO.ClickOnObject](UO-Commands-04#entry-api-uo-clickonobject) — Відправляє одиночне клацання по об'єкту через GameActions.SingleClick.
- [UO.ClientHide](UO-Commands-04#entry-api-uo-clienthide) — Приховує по serial завантажений предмет або інший персонаж тільки у відображенні ClassicUO, включаючи контейнери, paperdoll і одягнені речі.
- [UO.ClientInfo](UO-Commands-04#entry-api-uo-clientinfo) — Читає коротку інформацію про запущеного клієнта.
- [UO.ClientMarkChar](UO-Commands-04#entry-api-uo-clientmarkchar) — Оновлює клієнтські позначки LastTarget та/або LastAttack.
- [UO.ClientPath](UO-Commands-04#entry-api-uo-clientpath) — Повертає каталог установки/виконуваних файлів клієнта.
- [UO.ClientPrint](UO-Commands-04#entry-api-uo-clientprint) — Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.
- [UO.ClientPrintEx](UO-Commands-04#entry-api-uo-clientprintex) — Створює видимий лише вам напис над завантаженим об’єктом: наприклад, позначку вибраної цілі або попередження над власним персонажем.
- [UO.ClientProfilePath](UO-Commands-04#entry-api-uo-clientprofilepath) — Повертає поточний каталог профілю клієнта.
- [UO.ClientRequestObjectTarget](UO-Commands-04#entry-api-uo-clientrequestobjecttarget) — Відкриває локальний приціл для вибору предмета або персонажа.
- [UO.ClientRequestTileTarget](UO-Commands-05#entry-api-uo-clientrequesttiletarget) — Відкриває локальний приціл для вибору точки/тайла або об'єкта вручну.
- [UO.ClientTargetResponse](UO-Commands-05#entry-api-uo-clienttargetresponse) — Копіює результат останнього локального ClientRequest* масив.
- [UO.ClientTargetResponsePresent](UO-Commands-05#entry-api-uo-clienttargetresponsepresent) — Перевіряє, чи отримано відповідь на останній локальний запит вибору.
- [UO.CloseClientGump](UO-Commands-05#entry-api-uo-closeclientgump) — Видаляє локальні серверні gump, чий ServerSerial збігається з переданим ID.
- [UO.CloseClientUIWindow](UO-Commands-05#entry-api-uo-closeclientuiwindow) — Закриває локальне вікно клієнта цього виду для конкретного об'єкта.
- [UO.CloseHandle](UO-Commands-05#entry-api-uo-closehandle) — Запитує вихід поточної програми клієнта через Client.Game.Exit.
- [UO.CloseMenu](UO-Commands-05#entry-api-uo-closemenu) — Скасує всі активні старі серверні меню через CancelForBadNewbie.
- [UO.CloseSimpleGump](UO-Commands-05#entry-api-uo-closesimplegump) — Локально закриває дозволений до закриття серверний гамп за суворим індексом.
- [UO.CloseUO](UO-Commands-05#entry-api-uo-closeuo) — Запитує вихід поточної програми клієнта через Client.Game.Exit.
- [UO.ColdResist](UO-Commands-05#entry-api-uo-coldresist) — Читає поле опору поточного персонажа: мороз.
- [UO.ColorPrint](UO-Commands-05#entry-api-uo-colorprint) — Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.
- [UO.CommandPrefix](UO-Commands-05#entry-api-uo-commandprefix) — Без параметрів читає; один параметр змінює — префікс команд чату.
- [UO.ConColor](UO-Commands-05#entry-api-uo-concolor) — Задає UO hue для наступних системних повідомлень даного скриптового runtime.
- [UO.ConfirmTrade](UO-Commands-05#entry-api-uo-confirmtrade) — Встановлює власний прапорець згоди у вибраному обміні.
- [UO.Connect](API-UO-Connect) — Запитує підключення або перепідключення клієнтської сесії.
- [UO.Connected](API-UO-Connected) — Перевіряє, чи поточний сеанс знаходиться в ігровому світі і чи відкрито його ігрове з'єднання. Використовуйте перед дією персонажа або під час очікування входу.
- [UO.ConnectedTime](UO-Commands-05#entry-api-uo-connectedtime) — Повертає календарну позначку останнього успішного входу персонажа у світ. Допомагає зрозуміти, чи змінилося підключення за час очікування або паузи, перш ніж продовжувати колишнє завдання.
- [UO.ConsoleEntryReply](UO-Commands-05#entry-api-uo-consoleentryreply) — Відповідає текстом на активний серверний prompt через MessageManager.SendServerPromptResponse.
- [UO.ConsoleEntryUnicodeReply](UO-Commands-05#entry-api-uo-consoleentryunicodereply) — Відповідає текстом на активний серверний prompt через MessageManager.SendServerPromptResponse.
- [UO.ConsolePrint](UO-Commands-05#entry-api-uo-consoleprint) — Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.
- [UO.ContainerOf](UO-Commands-05#entry-api-uo-containerof) — Читає безпосереднього батька предмета.
- [UO.ContainerOff](UO-Commands-05#entry-api-uo-containeroff) — Скидає призначений одержуючий контейнер runtime.
- [UO.ConvertIntegerToFlags](UO-Commands-05#entry-api-uo-convertintegertoflags) — Розбирає числову маску tile flags масив імен перерахування TileFlag.
- [UO.Count](UO-Commands-05#entry-api-uo-count) — Виконує пошук та підсумовує одиниці знайдених предметів.
- [UO.CountEx](API-UO-CountEx) — Повертає кількість одиниць предметів безпосередньо в контейнері; вкладені сумки не обходить.
- [UO.CountGround](UO-Commands-05#entry-api-uo-countground) — Виконує пошук та підсумовує одиниці знайдених предметів.

<a name="uo-letter-d"></a>

## D

- [UO.Date](UO-Commands-05#entry-api-uo-date) — Читає місцеву календарну дату комп'ютера числом YYMMDD. Зручний для назви денної серії дій або виявлення зміни дати.
- [UO.Dead](UO-Commands-05#entry-api-uo-dead) — Перевіряє смерть персонажа.
- [UO.DeleteFindList](UO-Commands-05#entry-api-uo-deletefindlist) — Видаляє всі визначення, що збігаються із зазначеним префіксом list, list/type або list/type/color. Дозволяє усунути один вид предметів або конкретний hue, зберігши інші правила набору.
- [UO.DeleteIgnoreList](UO-Commands-06#entry-api-uo-deleteignorelist) — Видаляє весь іменований фільтр чи вибрані правила усередині нього. Використовуйте, коли певний type або hue знову потрібно допускати до пошуку, зберігши решту винятків.
- [UO.DeleteJournal](UO-Commands-06#entry-api-uo-deletejournal) — Видаляє рядки із загального локального журналу.
- [UO.DeleteObject](UO-Commands-06#entry-api-uo-deleteobject) — Видаляє збережене ім'я об'єкта з таблиці runtime.
- [UO.Dex](UO-Commands-06#entry-api-uo-dex) — Читає спритність (Dexterity, DEX) персонажа.
- [UO.Dexterity](UO-Commands-06#entry-api-uo-dexterity) — Читає спритність (Dexterity, DEX) персонажа.
- [UO.Dir](UO-Commands-06#entry-api-uo-dir) — Читає напрямок персонажа з моделі клієнта.
- [UO.Direction](UO-Commands-06#entry-api-uo-direction) — Читає напрямок персонажа з моделі клієнта.
- [UO.Disarm](UO-Commands-06#entry-api-uo-disarm) — Знімає зброю та щит із рук: шари 1 та 2. Одяг не торкається.
- [UO.Disconnect](API-UO-Disconnect) — Вимикає поточний чи встановлюваний транспорт клієнта та готує скрипти до перепідключення.
- [UO.DisconnectedTime](API-UO-DisconnectedTime) — Повертає календарну позначку останньої втрати ігрового підключення. Потрібна для діагностики обриву та оцінки тривалості завершеного підключення, а не для визначення кількості спроб входу.
- [UO.Dismount](API-UO-Dismount) — Mount і Dismount надсилають протокольний запит використання об’єкта без ручного подвійного кліку та без політики атаки у war mode.
- [UO.Dist](UO-Commands-06#entry-api-uo-dist) — Обчислює відстань у клітинах між двома світовими точками: найбільшу з абсолютних різниць X та Y.
- [UO.Drag](UO-Commands-06#entry-api-uo-drag) — Піднімає конкретний предмет курсор; окрема чотирихаргументна форма перетягує мишу у вікні Windows.
- [UO.DragItem](UO-Commands-06#entry-api-uo-dragitem) — Піднімає конкретну річ та запам'ятовує її для DropItem цього runtime.
- [UO.Dress](UO-Commands-06#entry-api-uo-dress) — Відновлює раніше збережений іменований набір одягу.
- [UO.DressSavedSet](UO-Commands-06#entry-api-uo-dresssavedset) — Відновлює набір одягу, збережений дзвінком UO.SetDress() без імені.
- [UO.DressSpeed](UO-Commands-06#entry-api-uo-dressspeed) — Читає або задає паузу між операціями вдягання/роздягання у поточному runtime. Допомагає не надсилати серію дій надто швидко для правил сервера.
- [UO.Drop](UO-Commands-06#entry-api-uo-drop) — Виконує повне перенесення зазначеного предмета за умовчанням на землю під персонажем.
- [UO.DropCheckCoord](UO-Commands-06#entry-api-uo-dropcheckcoord) — Читає або змінює перевірку дальності координат під час скидання предметів на землю.
- [UO.DropDelay](UO-Commands-06#entry-api-uo-dropdelay) — Читає або змінює затримку GrabDelay runtime, яку використовують переноси предметів.
- [UO.DropHere](UO-Commands-06#entry-api-uo-drophere) — Переносить весь вказаний предмет/стек на землю у поточну точку персонажа.
- [UO.DropItem](UO-Commands-06#entry-api-uo-dropitem) — Скидає предмет, раніше успішно взятий Drag/DragItem у тому же runtime.
- [UO.Dump](UO-Commands-06#entry-api-uo-dump) — Друкує діагностичний знімок відомого клієнта об'єкта.
- [UO.Dye](UO-Commands-06#entry-api-uo-dye) — Використовує переданий предмет фарбування; при другому аргументі заздалегідь ставить об'єктну UO.Wait-target.

<a name="uo-letter-e"></a>

## E

- [UO.EasyObject](UO-Commands-07#entry-api-uo-easyobject) — Зберігає ім'я об'єкта без інтерактивного запиту target.
- [UO.EmoteAction](UO-Commands-07#entry-api-uo-emoteaction) — Відправляє рядкове ім'я дії/анімації персонажа в GameActions.EmoteAction.
- [UO.EmptyContainer](UO-Commands-07#entry-api-uo-emptycontainer) — Переносить весь прямий вміст скрині, сумки або трупа у заданий контейнер.
- [UO.EnergyResist](UO-Commands-07#entry-api-uo-energyresist) — Читає поле опору нинішнього персонажа: енергія.
- [UO.Equip](UO-Commands-07#entry-api-uo-equip) — Вдягає обраний предмет на вказаний шар свого персонажа.
- [UO.EquipDressSet](UO-Commands-07#entry-api-uo-equipdressset) — Альтернативне ім'я DressSavedSet: відновлює той самий безіменний набір одягу.
- [UO.EquipItems](UO-Commands-07#entry-api-uo-equipitems) — Одягає один предмет або масив предметів. Шар кожної речі визначається за її wearable-даними, тому річ можна надіти з рюкзака.
- [UO.EquipLastWeapon](UO-Commands-07#entry-api-uo-equiplastweapon) — Запитує повторне екіпірування останніх збережених предметів правої та лівої руки.
- [UO.EquipT](UO-Commands-07#entry-api-uo-equipt) — Знаходить у рюкзаку предмет за графічним типом і просить одягнути його на заданий шар.
- [UO.Equipt](UO-Commands-07#entry-api-uo-equipt-integer) — Запитує одягання предмета за числовим шаром та графічним типом. Повертає, чи клієнт прийняв запит.
- [UO.EUO2ID](UO-Commands-06#entry-api-uo-euo2id) — Декодує літерний запис EasyUO на основі 26 з A=0.
- [UO.EUO2Inj](UO-Commands-06#entry-api-uo-euo2inj) — Декодує літерний запис EasyUO на основі 26 з A=0.
- [UO.EUO2Type](UO-Commands-07#entry-api-uo-euo2type) — Декодує літерний запис EasyUO на основі 26 з A=0.
- [UO.Exec](UO-Commands-07#entry-api-uo-exec) — Виконує текстову ігрову команду або запускає зареєстрований C#-делегат або завантажений C#-файл.
- [UO.Exists](UO-Commands-07#entry-api-uo-exists) — Перевіряє наявність невидаленого об’єкта в локальному світі клієнта.
- [UO.ExtChangeProfile](UO-Commands-07#entry-api-uo-extchangeprofile) — Змінює вибраний профіль наступного підключення самостійного клієнта, коли сесія вимкнена.
- [UO.ExtendedInfo](UO-Commands-07#entry-api-uo-extendedinfo) — Повертає чотири поля поточної конфігурації клієнта з'єднання.

<a name="uo-letter-f"></a>

## F

- [UO.FillInfoWindow](UO-Commands-07#entry-api-uo-fillinfowindow) — Додає один рядок у текстове вікно та показує його.
- [UO.FillNewWindow](UO-Commands-07#entry-api-uo-fillnewwindow) — Замінює вміст клієнтського текстового вікна переданим текстом і показує вікно.
- [UO.FilterSpeech](UO-Commands-07#entry-api-uo-filterspeech) — Вмикає або вимикає клієнтський мовний фільтр.
- [UO.FilterWeather](UO-Commands-07#entry-api-uo-filterweather) — Вмикає або вимикає клієнтський погодний фільтр.
- [UO.FindAnyType](UO-Commands-08#entry-api-uo-findanytype) — Знаходить найближчого завантаженого mobile з одним із заданих graphic тіла.
- [UO.FindAtCoord](UO-Commands-08#entry-api-uo-findatcoord) — Шукає завантажені об'єкти світу на одній точній клітинці X/Y поточної картки.
- [UO.FindByNotoriety](UO-Commands-08#entry-api-uo-findbynotoriety) — Знаходить найближчого іншого персонажа/NPC з одним із зазначених статусів notoriety.
- [UO.FindCount](UO-Commands-08#entry-api-uo-findcount) — Читає кількість одиниць у зазначеній стопці, якщо передано ID. Форма без аргументів зберігає окреме значення: кількість об'єктів останнього пошуку.
- [UO.FindDistance](UO-Commands-08#entry-api-uo-finddistance) — Читає або змінює за замовчуванням горизонтальний радіус пошуку.
- [UO.FindFullQuantity](UO-Commands-08#entry-api-uo-findfullquantity) — Читає загальну кількість одиниць у знімку останнього пошуку.
- [UO.FindItem](UO-Commands-09#entry-api-uo-finditem) — Читає serial першого результату останнього звичайного пошуку.
- [UO.FindList](UO-Commands-09#entry-api-uo-findlist) — Шукає завантажені предмети або mobiles за декількома type/hue. Повертає перший serial рядком та зберігає весь упорядкований результат для FindItem, FindCount та GetFoundItems.
- [UO.FindMan](UO-Commands-09#entry-api-uo-findman) — Знаходить один serial по notoriety, відстані, висоті, тілу та hue. Застосовується попереднього вибору мети без автоматичної атаки.
- [UO.FindMobile](UO-Commands-09#entry-api-uo-findmobile) — Знаходить одного найближчого завантаженого персонажа/істота за спільними рядковими фільтрами. Самого гравця виключає.
- [UO.FindNotoriety](UO-Commands-09#entry-api-uo-findnotoriety) — Шукає іншого mobile по одному body/type та дозволеної notoriety.
- [UO.FindQuantity](UO-Commands-09#entry-api-uo-findquantity) — Читає поточну кількість у першому результаті пошуку.
- [UO.FindType](UO-Commands-09#entry-api-uo-findtype) — Шукає серед уже завантажених клієнтом предметів та персонажів.
- [UO.FindTypeEx](UO-Commands-09#entry-api-uo-findtypeex) — Шукає одну графіку і колір у контейнері або землі і повертає один знайдений ID.
- [UO.FindTypesArrayEx](UO-Commands-09#entry-api-uo-findtypesarrayex) — За один обхід шукає різні графіки, кольори та контейнери та повертає один знайдений ID. Повний список читається через GetFoundItems.
- [UO.FindVertical](UO-Commands-09#entry-api-uo-findvertical) — Читає або змінює допустиму різницю висоти під час пошуку за промовчанням.
- [UO.FireResist](UO-Commands-09#entry-api-uo-fireresist) — Читає поле опору нинішнього персонажа: вогонь.
- [UO.Flying](UO-Commands-09#entry-api-uo-flying) — Перевіряє, чи персонаж зараз летить. Зазвичай це потрібно для Gargoyle: наприклад, перед запуском маршруту або запитом увімкнення польоту.
- [UO.Follow](API-UO-Follow) — Включає фонове слідування за завантаженим персонажем/NPC або рух до точки X, Y, Z. Під час руху клієнт перевіряє передані умови зупинки; скрипт продовжує виконання одразу після виклику.
- [UO.FollowAccuracyZ](API-UO-FollowAccuracyZ) — Читає або задає максимальну різницю висоти Z для `Follow` за ID персонажа чи моба.
- [UO.Followers](UO-Commands-09#entry-api-uo-followers) — Допомагає заздалегідь вирішити, чи вистачить персонажу місця для наступної прирученої чи покликаної істоти.
- [UO.FollowersMax](UO-Commands-10#entry-api-uo-followersmax) — Допомагає заздалегідь вирішити, чи вистачить персонажу місця для наступної прирученої чи покликаної істоти.
- [UO.FollowState](API-UO-FollowState) — Читає стан `UO.Follow` поточного запуску скрипту. Виклик лише повертає стан маршруту.
- [UO.FontColor](UO-Commands-10#entry-api-uo-fontcolor) — Встановлює hue наступних локальних UO.UOAMessage цього скрипту. Не змінює колір мови персонажа, звичайного «UO.Print», «InfoFindList» або тему «IDE».
- [UO.Forget](UO-Commands-10#entry-api-uo-forget) — Без повідомлення видаляє збережене ім'я Runtime Objects.
- [UO.FoundedParamId](UO-Commands-10#entry-api-uo-foundedparamid) — Повертає номер альтернативи пошукового шаблону.
- [UO.Frozen](UO-Commands-10#entry-api-uo-frozen) — Перевіряє відомий клієнт прапор паралічу персонажа.
- [UO.FunRunning](UO-Commands-10#entry-api-uo-funrunning) — Перевіряє, чи виконується зареєстрований C#-callback із зазначеним ім'ям. Результат 1 включає ручну паузу; завершена чи скасовується завдання дає 0.

<a name="uo-letter-g"></a>

## G

- [UO.GameServerIPString](UO-Commands-10#entry-api-uo-gameserveripstring) — Читає настроєну адресу сервера із глобальних налаштувань клієнта.
- [UO.GetAbilityID](UO-Commands-10#entry-api-uo-getabilityid) — Дозволяє ім'я здатності зброї або числовий рядок у ID каталогу клієнта.
- [UO.GetAbilityName](UO-Commands-10#entry-api-uo-getabilityname) — Повертає ім'я здатності зброї за її ID каталогу.
- [UO.GetActiveAbility](UO-Commands-10#entry-api-uo-getactiveability) — Читає ім'я активованої бойової здатності свого персонажа.
- [UO.GetAlive](UO-Commands-10#entry-api-uo-getalive) — Перевіряє наявність об'єкта без ознак смерті.
- [UO.GetAltName](UO-Commands-10#entry-api-uo-getaltname) — Читає відомий клієнту титул персонажа: наприклад, професію чи підпис після імені.
- [UO.GetArmor](UO-Commands-10#entry-api-uo-getarmor) — Читає поле опору поточного персонажа: фізична броня/опір.
- [UO.GetArrayLength](UO-Commands-10#entry-api-uo-getarraylength) — Вважає безпосередні осередки масиву для обмеженого перебору та безпечного читання індексу.
- [UO.GetARStatus](UO-Commands-10#entry-api-uo-getarstatus) — Читає прапор автоматичного перепідключення поточної сесії менеджера або глобального клієнта.
- [UO.GetAutoBuyDelay](UO-Commands-10#entry-api-uo-getautobuydelay) — затримка автоматичної купівлі.
- [UO.GetAutoSellDelay](UO-Commands-10#entry-api-uo-getautoselldelay) — затримка автоматичного продажу.
- [UO.GetBuffBarInfo](UO-Commands-10#entry-api-uo-getbuffbarinfo) — Повертає знімок buff icons поточного персонажа.
- [UO.GetCharsListForShard](UO-Commands-10#entry-api-uo-getcharslistforshard) — Повертає відомі клієнту імена персонажів поточного shard.
- [UO.GetCliloc](UO-Commands-10#entry-api-uo-getcliloc) — Читає готовий текст властивостей об'єкта з OPL. GetTooltip та GetCliloc є синонімами.
- [UO.GetClilocByID](UO-Commands-10#entry-api-uo-getclilocbyid) — Перекладає шаблон cliloc з ігрових файлів та підставляє передані параметри.
- [UO.GetColdResist](UO-Commands-11#entry-api-uo-getcoldresist) — Читає поле опору поточного персонажа: мороз.
- [UO.GetColor](UO-Commands-11#entry-api-uo-getcolor) — Читає hue об'єкта і форматує його як шістнадцятковий рядок.
- [UO.GetContent](UO-Commands-11#entry-api-uo-getcontent) — Читає прямий вміст контейнера або завантажених предметів на землі.
- [UO.GetContextMenu](UO-Commands-11#entry-api-uo-getcontextmenu) — Читає рядки пунктів поточної моделі контекстного меню.
- [UO.GetDead](UO-Commands-11#entry-api-uo-getdead) — Перевіряє смерть персонажа.
- [UO.GetDex](UO-Commands-11#entry-api-uo-getdex) — Читає спритність (Dexterity, DEX) персонажа.
- [UO.GetDexterity](UO-Commands-11#entry-api-uo-getdexterity) — Читає спритність (Dexterity, DEX) персонажа.
- [UO.GetDir](UO-Commands-11#entry-api-uo-getdir) — Читає напрямок персонажа з моделі клієнта.
- [UO.GetDirection](UO-Commands-11#entry-api-uo-getdirection) — Читає напрямок персонажа з моделі клієнта.
- [UO.GetDistance](UO-Commands-11#entry-api-uo-getdistance) — Вимірює відстань у клітинах по максимуму різниць X/Y. Це геометрична оцінка без пошуку шляху.
- [UO.GetEasyUO](UO-Commands-11#entry-api-uo-geteasyuo) — Читає рядок з користувача Windows registry EasyUO.
- [UO.GetEnergyResist](UO-Commands-11#entry-api-uo-getenergyresist) — Читає поле опору нинішнього персонажа: енергія.
- [UO.GetEquipment](UO-Commands-11#entry-api-uo-getequipment) — Читає список екіпірування на ненульових шарах об'єкта.
- [UO.GetFindedList](UO-Commands-11#entry-api-uo-getfindedlist) — Створює копію списку ID останнього звичайного пошуку.
- [UO.GetFireResist](UO-Commands-11#entry-api-uo-getfireresist) — Читає поле опору нинішнього персонажа: вогонь.
- [UO.GetFlags](UO-Commands-11#entry-api-uo-getflags) — Читає бітову маску Entity.Flags з відомого локального об'єкта.
- [UO.GetFlying](UO-Commands-11#entry-api-uo-getflying) — Перевіряє, чи персонаж зараз летить. Зазвичай це потрібно для Gargoyle: наприклад, перед запуском маршруту або запитом увімкнення польоту.
- [UO.GetFollowers](UO-Commands-11#entry-api-uo-getfollowers) — Допомагає заздалегідь вирішити, чи вистачить персонажу місця для наступної прирученої чи покликаної істоти.
- [UO.GetFollowersMax](UO-Commands-11#entry-api-uo-getfollowersmax) — Допомагає заздалегідь вирішити, чи вистачить персонажу місця для наступної прирученої чи покликаної істоти.
- [UO.GetFoundedText](UO-Commands-11#entry-api-uo-getfoundedtext) — Повертає текст вибраного запису журналу.
- [UO.GetFoundedTextColor](UO-Commands-12#entry-api-uo-getfoundedtextcolor) — Повертає колір вибраного запису журналу.
- [UO.GetFoundedTextID](UO-Commands-12#entry-api-uo-getfoundedtextid) — Повертає номер альтернативи пошукового шаблону.
- [UO.GetFoundedTextIndex](UO-Commands-12#entry-api-uo-getfoundedtextindex) — Повертає поточний індекс вибраного запису, якщо він зберігається в журналі.
- [UO.GetFoundedTextSerial](UO-Commands-12#entry-api-uo-getfoundedtextserial) — Повертає serial автора вибраного запису журналу.
- [UO.GetFoundedTextTimer](UO-Commands-12#entry-api-uo-getfoundedtexttimer) — Повертає мілісекундну позначку часу вибраного запису журналу.
- [UO.GetFoundItems](UO-Commands-11#entry-api-uo-getfounditems) — Створює копію списку ID останнього звичайного пошуку.
- [UO.GetFrozen](UO-Commands-12#entry-api-uo-getfrozen) — Перевіряє відомий клієнт прапор паралічу персонажа.
- [UO.GetGlobal](API-UO-GetGlobal) — Читає за ключем текстове значення, спільне для скриптів і профілів.
- [UO.GetGlobalShared](API-UO-GetGlobalShared) — Читає за ключем текстове значення, спільне для скриптів і профілів.
- [UO.GetGold](UO-Commands-12#entry-api-uo-getgold) — Читає кількість золота із статусу поточного персонажа.
- [UO.GetGraphic](UO-Commands-12#entry-api-uo-getgraphic) — Читає graphic предмет або body персонаж і повертає його в шістнадцятковому тексті.
- [UO.GetGump](API-UO-GetGump) — Читає поле вибраного серверного гампа. Дозволяє явно задати селектор вікна.
- [UO.GetGumpButtonsDescription](UO-Commands-12#entry-api-uo-getgumpbuttonsdescription) — Повертає опис звичайних кнопок серверного гампа.
- [UO.GetGumpCount](UO-Commands-12#entry-api-uo-getgumpcount) — Короткий варіант GetGumpsCount: кількість активних серверних гампів.
- [UO.GetGumpFullLines](UO-Commands-12#entry-api-uo-getgumpfulllines) — Повертає опис усіх живих елементів, у тому числі вкладених серверного гампа.
- [UO.GetGumpID](UO-Commands-12#entry-api-uo-getgumpid) — Читає ідентифікатор типу вікна GumpID індексу серверного гампа.
- [UO.GetGumpInfo](API-UO-GetGumpInfo) — Повертає узгоджений знімок ідентифікаторів та елементів одного серверного гампа.
- [UO.GetGumpsCount](UO-Commands-12#entry-api-uo-getgumpscount) — Повертає кількість активних серверних гампів.
- [UO.GetGumpSerial](UO-Commands-12#entry-api-uo-getgumpserial) — Читає serial екземпляра/власника вікна за індексом серверного гампа.
- [UO.GetGumpShortLines](UO-Commands-12#entry-api-uo-getgumpshortlines) — Повертає описи текстових елементів та кнопок серверного гампа.
- [UO.GetGumpTextLines](UO-Commands-12#entry-api-uo-getgumptextlines) — Повертає непусті тексти міток, HTML, полів введення та підписів перемикачів серверного гампа.
- [UO.GetHidden](UO-Commands-12#entry-api-uo-gethidden) — Перевіряє скритність персонажа.
- [UO.GetHP](UO-Commands-12#entry-api-uo-gethp) — Читає здоров'я з локальної моделі.
- [UO.GetIgnoreList](UO-Commands-12#entry-api-uo-getignorelist) — Показує конкретні ID, додані у serial-фільтр через Ignore.
- [UO.GetInfo](UO-Commands-12#entry-api-uo-getinfo) — Повертає ім'я персонажа лише для точного селектора character.
- [UO.GetInt](UO-Commands-12#entry-api-uo-getint) — Читає поточний інтелект (Intelligence, INT) персонажа.
- [UO.GetIntelligence](UO-Commands-12#entry-api-uo-getintelligence) — Читає поточний інтелект (Intelligence, INT) персонажа.
- [UO.GetJournal](UO-Commands-12#entry-api-uo-getjournal) — Читає текст рядка за поточним індексом та вибирає цей запис для GetFoundedText/Line*.
- [UO.GetJournalColor](UO-Commands-12#entry-api-uo-getjournalcolor) — Читає поле hue рядка за поточним індексом, не змінюючи вибраний запис.
- [UO.GetJournalSerial](UO-Commands-12#entry-api-uo-getjournalserial) — Читає поле serial рядка за поточним індексом, не змінюючи вибраний запис.
- [UO.GetLandscapeTile](UO-Commands-13#entry-api-uo-getlandscapetile) — Читає землю однієї клітки поточної картки.
- [UO.GetLandTileAt](UO-Commands-13#entry-api-uo-getlandtileat) — Повертає розширений запис землі обраної клітини.
- [UO.GetLandTileData](UO-Commands-13#entry-api-uo-getlandtiledata) — Читає розширений довідковий запис землі з tiledata.
- [UO.GetLandTilesArray](UO-Commands-13#entry-api-uo-getlandtilesarray) — Шукає тайли землі по graphic/type у прямокутнику.
- [UO.GetLandTilesArrayEx](UO-Commands-13#entry-api-uo-getlandtilesarrayex) — Шукає тайли землі по graphic/type у прямокутнику.
- [UO.GetLastMenuItems](UO-Commands-13#entry-api-uo-getlastmenuitems) — Читає пункти відкритого старого серверного меню.
- [UO.GetLayer](UO-Commands-13#entry-api-uo-getlayer) — Читає назву шару спорядження, на якому знаходиться предмет.
- [UO.GetLayerCount](UO-Commands-13#entry-api-uo-getlayercount) — Вважає записи неземельної геометрії лише у клітині.
- [UO.GetLife](UO-Commands-13#entry-api-uo-getlife) — Читає здоров'я з локальної моделі.
- [UO.GetLocked](UO-Commands-13#entry-api-uo-getlocked) — Перевіряє параліч mobile.
- [UO.GetLuck](UO-Commands-13#entry-api-uo-getluck) — Читає лічильник статусу свого персонажа: окуляри удачі.
- [UO.GetMana](UO-Commands-13#entry-api-uo-getmana) — Читає ману з локальної моделі.
- [UO.GetMapCell](UO-Commands-13#entry-api-uo-getmapcell) — Читає graphic, висоту та прапори землі в одній клітці карти.
- [UO.GetMaxHP](UO-Commands-13#entry-api-uo-getmaxhp) — Читає максимальне здоров'я із локальної моделі.
- [UO.GetMaxLife](UO-Commands-13#entry-api-uo-getmaxlife) — Читає максимальне здоров'я із локальної моделі.
- [UO.GetMaxMana](UO-Commands-13#entry-api-uo-getmaxmana) — Читає максимальну ману із локальної моделі.
- [UO.GetMaxStam](UO-Commands-13#entry-api-uo-getmaxstam) — Читає максимальну витривалість із локальної моделі.
- [UO.GetMaxStamina](UO-Commands-13#entry-api-uo-getmaxstamina) — Читає максимальну витривалість із локальної моделі.
- [UO.GetMaxWeight](UO-Commands-13#entry-api-uo-getmaxweight) — Читає лічильник статусу свого персонажа: максимальна вага у stones.
- [UO.GetMenuItems](UO-Commands-13#entry-api-uo-getmenuitems) — Читає пункти відкритого старого серверного меню.
- [UO.GetMenuItemsEx](UO-Commands-13#entry-api-uo-getmenuitemsex) — Читає пункти відкритого старого серверного меню.
- [UO.GetMobile](UO-Commands-13#entry-api-uo-getmobile) — Збирає компактний запис властивостей по одному ID.
- [UO.GetMobiles](UO-Commands-14#entry-api-uo-getmobiles) — Отримує масив ID відповідних завантажених персонажів/NPC. Потрібний, коли скрипту треба перевірити кілька цілей, вибрати свою, порахувати оточення чи додати власну умову перед дією.
- [UO.GetMultiAllParts](UO-Commands-14#entry-api-uo-getmultiallparts) — Читає запис компонент одного будинку.
- [UO.GetMultiPartsAtPosition](UO-Commands-14#entry-api-uo-getmultipartsatposition) — Читає компоненти будинків у зазначеній світовій клітині.
- [UO.GetMultis](UO-Commands-14#entry-api-uo-getmultis) — Список завантажених об'єктів, розпізнаних клієнтом як дома/multi.
- [UO.GetName](UO-Commands-14#entry-api-uo-getname) — Читає відоме клієнту ім'я предмета чи персонажа.
- [UO.GetNextStepZ](UO-Commands-14#entry-api-uo-getnextstepz) — Обчислює передбачувану висоту наступного кроку у вказаному напрямку.
- [UO.GetNotoriety](UO-Commands-14#entry-api-uo-getnotoriety) — Читає репутацію персонажа з моделі клієнта.
- [UO.GetParalisa](UO-Commands-14#entry-api-uo-getparalisa) — Перевіряє відомий клієнт прапор паралічу персонажа.
- [UO.GetParalysed](UO-Commands-14#entry-api-uo-getparalysed) — Перевіряє відомий клієнт прапор паралічу персонажа.
- [UO.GetParalyzed](UO-Commands-14#entry-api-uo-getparalyzed) — Перевіряє відомий клієнт прапор паралічу персонажа.
- [UO.GetParent](UO-Commands-14#entry-api-uo-getparent) — Читає безпосереднього батька предмета.
- [UO.GetPathArray](UO-Commands-14#entry-api-uo-getpatharray) — Повертає шлях від поточного положення персонажа X/Y без виконання руху.
- [UO.GetPathArray3D](UO-Commands-14#entry-api-uo-getpatharray3d) — Розраховує масив повного шляху між двома точками світу з контролем висоти та додатковими фільтрами.
- [UO.GetPauseScriptOnDisconnectStatus](UO-Commands-14#entry-api-uo-getpausescriptondisconnectstatus) — Читає політику паузи при втраті з'єднання для поточного C# виконання (власника).
- [UO.GetPetsCurrent](UO-Commands-14#entry-api-uo-getpetscurrent) — Допомагає заздалегідь вирішити, чи вистачить персонажу місця для наступної прирученої чи покликаної істоти.
- [UO.GetPetsMax](UO-Commands-14#entry-api-uo-getpetsmax) — Допомагає заздалегідь вирішити, чи вистачить персонажу місця для наступної прирученої чи покликаної істоти.
- [UO.GetPhysicalResist](UO-Commands-14#entry-api-uo-getphysicalresist) — Читає поле опору поточного персонажа: фізична броня/опір.
- [UO.GetPing](UO-Commands-15#entry-api-uo-getping) — Читає затримку відповіді сервера. Без аргументу використовує останній вимір; з тайм-аутом запитує свіжу відповідь.
- [UO.GetPlayerStatusText](UO-Commands-15#entry-api-uo-getplayerstatustext) — Формує короткий текст імені та здоров'я об'єкта.
- [UO.GetPoisoned](UO-Commands-15#entry-api-uo-getpoisoned) — Перевіряє отруєння персонажа.
- [UO.GetPoisonResist](UO-Commands-15#entry-api-uo-getpoisonresist) — Читає поле опору поточного персонажа: отрута.
- [UO.GetPrice](UO-Commands-15#entry-api-uo-getprice) — Читає відому клієнту Item.Price для serial предмета.
- [UO.GetProfile](UO-Commands-15#entry-api-uo-getprofile) — Читає публічний опис персонажа, який сервер надсилає вікна Profile. Корисно для читання нотаток або пошуку тексту в описі вибраного персонажа. Це не налаштування профілю менеджера.
- [UO.GetQuantity](UO-Commands-15#entry-api-uo-getquantity) — Читає кількість одиниць у одному стеку предмета.
- [UO.GetQuestArrow](UO-Commands-15#entry-api-uo-getquestarrow) — Читає положення серверної стрілки завдання. Дозволяє скрипту дізнатися, куди вказує стрілка, отримана від сервера; команду Track вона не читає.
- [UO.GetRace](UO-Commands-15#entry-api-uo-getrace) — Читає расу персонажа із моделі клієнта.
- [UO.GetResist](UO-Commands-15#entry-api-uo-getresist) — Читає один опір свого персонажа за числовим або рядковим селектором.
- [UO.GetResistCold](UO-Commands-15#entry-api-uo-getresistcold) — Читає поле опору поточного персонажа: мороз.
- [UO.GetResistEnergy](UO-Commands-15#entry-api-uo-getresistenergy) — Читає поле опору нинішнього персонажа: енергія.
- [UO.GetResistFire](UO-Commands-15#entry-api-uo-getresistfire) — Читає поле опору нинішнього персонажа: вогонь.
- [UO.GetResistPhysical](UO-Commands-15#entry-api-uo-getresistphysical) — Читає поле опору поточного персонажа: фізична броня/опір.
- [UO.GetResistPoison](UO-Commands-15#entry-api-uo-getresistpoison) — Читає поле опору поточного персонажа: отрута.
- [UO.GetRun](UO-Commands-15#entry-api-uo-getrun) — Перевіряє прапор бігу у останньому відомому напрямку mobile.
- [UO.GetRunMountTimer](UO-Commands-15#entry-api-uo-getrunmounttimer) — Показує налаштований інтервал одного кроку бігу верхи в мілісекундах. Корисна для перевірки режиму, оцінки часу та збереження налаштувань перед тимчасовим уповільненням.
- [UO.GetRunUnMountTimer](UO-Commands-15#entry-api-uo-getrununmounttimer) — Показує налаштований інтервал одного кроку бігу пішки у мілісекундах. Корисна для перевірки режиму, оцінки часу та збереження налаштувань перед тимчасовим уповільненням.
- [UO.GetScriptName](UO-Commands-15#entry-api-uo-getscriptname) — Читає відображене ім'я активного запуску.
- [UO.GetScriptPath](UO-Commands-15#entry-api-uo-getscriptpath) — Читає шлях вихідного файлу активного запуску.
- [UO.GetScriptsCount](UO-Commands-16#entry-api-uo-getscriptscount) — Вважає активні запуски у цьому клієнті.
- [UO.GetScriptsList](UO-Commands-16#entry-api-uo-getscriptslist) — Повертає поточні числові індекси скриптів.
- [UO.GetScriptState](UO-Commands-15#entry-api-uo-getscriptstate) — Читає стан виконання за індексом.
- [UO.GetSerial](UO-Commands-16#entry-api-uo-getserial) — Дозволяє ім'я об'єкта в його serial і форматує serial як hex-рядок.
- [UO.GetSex](UO-Commands-16#entry-api-uo-getsex) — Читає код статі та раси з моделі клієнта.
- [UO.GetShopList](UO-Commands-16#entry-api-uo-getshoplist) — Читає товари останньої активної пропозиції NPC-продавця. Дозволяє перевірити тип, кількість та ціну перед купівлею або продажем.
- [UO.GetSkillCap](UO-Commands-16#entry-api-uo-getskillcap) — Читає межу навички, отриману від сервера.
- [UO.GetSkillCurrentValue](UO-Commands-16#entry-api-uo-getskillcurrentvalue) — Читає ефективне значення навички з модифікаторами.
- [UO.GetSkillLockState](UO-Commands-16#entry-api-uo-getskilllockstate) — Читає локальний режим зміни навички.
- [UO.GetSkillValue](UO-Commands-16#entry-api-uo-getskillvalue) — Читає базове значення навички без модифікаторів.
- [UO.GetStam](UO-Commands-16#entry-api-uo-getstam) — Читає поточну витривалість із локальної моделі.
- [UO.GetStamina](UO-Commands-16#entry-api-uo-getstamina) — Читає поточну витривалість із локальної моделі.
- [UO.GetStaticArt](UO-Commands-16#entry-api-uo-getstaticart) — Отримує зображення одного Graphic із встановлених файлів графіки Ultima Online та повертає його у пам'яті у форматі BMP.
- [UO.GetStaticTileAt](UO-Commands-16#entry-api-uo-getstatictileat) — Повертає розширений запис одного запису над землею вибраної клітини.
- [UO.GetStaticTileData](UO-Commands-16#entry-api-uo-getstatictiledata) — Читає розширений довідковий запис static graphic з tiledata.
- [UO.GetStaticTiles](UO-Commands-16#entry-api-uo-getstatictiles) — Читає записи над землею в одній клітці карти.
- [UO.GetStaticTilesArray](UO-Commands-16#entry-api-uo-getstatictilesarray) — Шукає запис Static/Multi/Item по graphic/type у прямокутнику.
- [UO.GetStaticTilesArrayEx](UO-Commands-16#entry-api-uo-getstatictilesarrayex) — Шукає запис Static/Multi/Item по graphic/type у прямокутнику.
- [UO.GetStatLockState](UO-Commands-16#entry-api-uo-getstatlockstate) — Читає локальний режим зміни характеристики.
- [UO.GetStatus](UO-Commands-16#entry-api-uo-getstatus) — Надсилає серверний запит статусу вказаного mobile.
- [UO.GetStr](UO-Commands-16#entry-api-uo-getstr) — Читає поточну силу (Strength, Convert. ToString) персонажа.
- [UO.GetStrength](UO-Commands-16#entry-api-uo-getstrength) — Читає поточну силу (Strength, Convert. ToString) персонажа.
- [UO.GetSurfaceZ](UO-Commands-17#entry-api-uo-getsurfacez) — Читає середню висоту поверхні землі у клітці.
- [UO.GetTileFlags](UO-Commands-17#entry-api-uo-gettileflags) — Читає бітову маску властивостей graphic із запису tiledata.
- [UO.GetTileHeight](UO-Commands-17#entry-api-uo-gettileheight) — Читає висоту graphic із запису tiledata.
- [UO.GetTileLayer](UO-Commands-17#entry-api-uo-gettilelayer) — Читає номер шару екіпірування з запису tiledata.
- [UO.GetTileName](UO-Commands-17#entry-api-uo-gettilename) — Читає назву graphic із запису tiledata.
- [UO.GetTileXYM](UO-Commands-17#entry-api-uo-gettilexym) — Читає graphic ID з ланцюжка об'єктів клітини поточної завантаженої ігрової карти.
- [UO.GetTitle](UO-Commands-17#entry-api-uo-gettitle) — Читає відомий клієнту титул персонажа: наприклад, професію чи підпис після імені.
- [UO.GetTooltip](UO-Commands-17#entry-api-uo-gettooltip) — Читає готовий текст властивостей об'єкта з OPL. GetTooltip та GetCliloc є синонімами.
- [UO.GetTooltipRec](UO-Commands-17#entry-api-uo-gettooltiprec) — Читає структуровані властивості: cliloc ID та параметри кожного запису OPL.
- [UO.GetTradeContainer](UO-Commands-17#entry-api-uo-gettradecontainer) — Повертає числовий serial одного з двох контейнерів обміну.
- [UO.GetTradeOpponent](UO-Commands-17#entry-api-uo-gettradeopponent) — Повертає числовий serial персонажа-партнера.
- [UO.GetTradeOpponentName](UO-Commands-17#entry-api-uo-gettradeopponentname) — Повертає ім'я партнера, отримане разом із вікном обміну.
- [UO.GetType](UO-Commands-17#entry-api-uo-gettype) — Читає числові graphic предмет або body персонажа.
- [UO.GetUserCodepage](UO-Commands-17#entry-api-uo-getusercodepage) — Повертає Encoding.Default.CodePage без читання налаштувань профілю.
- [UO.GetUserStatic](UO-Commands-17#entry-api-uo-getuserstatic) — Читає збережений користувача static-запис.
- [UO.GetUserStatics](UO-Commands-17#entry-api-uo-getuserstatics) — Читає state. UserStatics.
- [UO.GetWalkMountTimer](UO-Commands-17#entry-api-uo-getwalkmounttimer) — Показує налаштований інтервал одного кроку ходьби верхи в мілісекундах. Корисна для перевірки режиму, оцінки часу та збереження налаштувань перед тимчасовим уповільненням.
- [UO.GetWalkUnmountTimer](UO-Commands-17#entry-api-uo-getwalkunmounttimer) — Показує налаштований інтервал одного кроку ходьби пішки у мілісекундах. Корисна для перевірки режиму, оцінки часу та збереження налаштувань перед тимчасовим уповільненням.
- [UO.GetWeaponAbilities](UO-Commands-17#entry-api-uo-getweaponabilities) — Bridge читає Player.Abilities, застосовує ((byte) value & 0x7F), зберігає позитивні ID у вихідному порядку.
- [UO.GetWeight](UO-Commands-17#entry-api-uo-getweight) — Читає лічильник статусу свого персонажа: поточна вага у stones.
- [UO.GetWord](UO-Commands-17#entry-api-uo-getword) — Отримує окреме слово або поле з тексту. Стане в нагоді для розбирання координат, списку пріоритетів або збереженої настройки скрипта.
- [UO.GetWordCount](UO-Commands-17#entry-api-uo-getwordcount) — Вважає непустими поля тексту. Дозволяє перевірити кількість координат перед розбором та визначити межі перебору списку.
- [UO.GetWorldCell](UO-Commands-17#entry-api-uo-getworldcell) — Читає розширені записи землі, записів над землею та завантажених світових предметів у вибраній галузі.
- [UO.GetWorldItems](UO-Commands-18#entry-api-uo-getworlditems) — Повертає масив ID предметів світу чи обраного контейнера.
- [UO.GetWorldNum](UO-Commands-18#entry-api-uo-getworldnum) — Читає номер поточної картки із моделі клієнта.
- [UO.GetWorldTilesArray](UO-Commands-18#entry-api-uo-getworldtilesarray) — Читає розширені записи землі, записів над землею та завантажених світових предметів у вибраній галузі.
- [UO.GetX](UO-Commands-18#entry-api-uo-getx) — Читає поле X завантаженого об'єкта чи поточного персонажа.
- [UO.GetY](UO-Commands-18#entry-api-uo-gety) — Читає поле Y завантаженого об'єкта чи поточного персонажа.
- [UO.GetYellowBar](UO-Commands-18#entry-api-uo-getyellowbar) — Перевіряє прапор жовтої смуги mobile здоров'я.
- [UO.GetZ](UO-Commands-18#entry-api-uo-getz) — Читає поле Z завантаженого об'єкта чи поточного персонажа.
- [UO.GListClear](UO-Commands-10#entry-api-uo-glistclear) — Очищає весь тимчасовий перелік перед новою серією дій.
- [UO.GListGet](UO-Commands-10#entry-api-uo-glistget) — Читає значення з тимчасового списку на ім'я правила або лічильника.
- [UO.GListPosName](UO-Commands-10#entry-api-uo-glistposname) — Читає ім'я запису за її позицією для перебору правил.
- [UO.GListPosValue](UO-Commands-10#entry-api-uo-glistposvalue) — Читає значення запису за позицією, наприклад graphic із заздалегідь заповненого списку.
- [UO.GListSet](UO-Commands-10#entry-api-uo-glistset) — Записує іменоване значення у тимчасовий список: наприклад, graphic правила лута чи лічильник оброблених предметів.
- [UO.GListSize](UO-Commands-10#entry-api-uo-glistsize) — Вважає іменовані записи тимчасового списку, щоб перевірити порожнечу або обмежити перебір.
- [UO.GlobalChatActiveChannel](UO-Commands-18#entry-api-uo-globalchatactivechannel) — Читає ChatManager.CurrentChannelName.
- [UO.GlobalChatChannelsList](UO-Commands-18#entry-api-uo-globalchatchannelslist) — Bridge повертає ChatManager.Channels.Keys.OrderBy(name => name).
- [UO.GlobalChatJoinChannel](UO-Commands-18#entry-api-uo-globalchatjoinchannel) — Запитує вхід до каналу глобального чату.
- [UO.GlobalChatLeaveChannel](UO-Commands-18#entry-api-uo-globalchatleavechannel) — Запитує вихід із каналу глобального чату.
- [UO.GlobalChatSendMsg](UO-Commands-18#entry-api-uo-globalchatsendmsg) — Надсилає повідомлення до глобального чату.
- [UO.Gold](UO-Commands-18#entry-api-uo-gold) — Читає кількість золота із статусу поточного персонажа.
- [UO.Grab](UO-Commands-18#entry-api-uo-grab) — Переносить предмет у заданий/приймальний контейнер або відкриває вибір предмета.
- [UO.Ground](UO-Commands-18#entry-api-uo-ground) — Повертає спеціальне позначення землі для параметра контейнера пошуку або призначення перенесення.
- [UO.GumpAutoCheckBox](UO-Commands-18#entry-api-uo-gumpautocheckbox) — Одноразово задає значення елемента у першому відповідному серверному гампі; якщо елемент ще немає, зберігає очікування.
- [UO.GumpAutoRadiobutton](UO-Commands-18#entry-api-uo-gumpautoradiobutton) — Одноразово задає значення елемента у першому відповідному серверному гампі; якщо елемент ще немає, зберігає очікування.
- [UO.GumpAutoTextEntry](UO-Commands-18#entry-api-uo-gumpautotextentry) — Одноразово задає значення елемента у першому відповідному серверному гампі; якщо елемент ще немає, зберігає очікування.
- [UO.GumpExists](UO-Commands-18#entry-api-uo-gumpexists) — Перевіряє наявність серверного гампа по одному селектору або точній парі serial/GumpID.
- [UO.GumpObject](UO-Commands-18#entry-api-uo-gumpobject) — Вибір існуючого серверного gump для подальших звернень.

<a name="uo-letter-h"></a>

## H

- [UO.Help](UO-Commands-19#entry-api-uo-help) — Показує локальну підказку щодо C# Scripts IDE.
- [UO.HelpRequest](UO-Commands-19#entry-api-uo-helprequest) — Запитує серверне меню допомоги.
- [UO.Hex2Int](UO-Commands-19#entry-api-uo-hex2int) — Перетворює числове значення або числовий текст на int.
- [UO.Hidden](UO-Commands-19#entry-api-uo-hidden) — Перевіряє скритність персонажа.
- [UO.Hide](API-UO-Hide) — Hide приховує завантажений об’єкт локально і не застосовує Hiding.
- [UO.HighJournal](UO-Commands-19#entry-api-uo-highjournal) — Повертає максимальний доступний індекс журналу.
- [UO.HP](UO-Commands-18#entry-api-uo-hp) — Читає здоров'я з локальної моделі.
- [UO.HTTP_Body](UO-Commands-18#entry-api-uo-http_body) — Читає текст останнього HTTP-відповіді цього скрипта.
- [UO.HTTP_Get](UO-Commands-19#entry-api-uo-http_get) — Завантажує дані по HTTP/HTTPS. Підходить для читання налаштувань зі свого сервісу чи отримання файлу; не керує ігровим підключенням та не запускає завантажений код.
- [UO.HTTP_Header](UO-Commands-19#entry-api-uo-http_header) — Читає заголовки останнього HTTP-відповіді цього скрипту: наприклад Content-Type, щоб дізнатися заявлений формат даних. Це не тіло відповіді, не заголовки запиту та не числовий код HTTP.
- [UO.HTTP_Post](UO-Commands-19#entry-api-uo-http_post) — Відправляє текст своєму HTTP-сервісу методом POST та повертає текст відповіді.

<a name="uo-letter-i"></a>

## I

- [UO.Ignore](UO-Commands-19#entry-api-uo-ignore) — Додає або видаляє serial у звичайному списку ігнорування пошуку.
- [UO.IgnoreDistanceCheck](UO-Commands-19#entry-api-uo-ignoredistancecheck) — Без параметрів читає; один параметр змінює — пропуск локальної перевірки відстані.
- [UO.IgnoreOff](UO-Commands-19#entry-api-uo-ignoreoff) — Забирає один serial зі звичайного списку ігнорування.
- [UO.IgnoreReset](UO-Commands-19#entry-api-uo-ignorereset) — Очищає звичайний список ігнорованих serial.
- [UO.IgnoreStaminaCheck](UO-Commands-19#entry-api-uo-ignorestaminacheck) — Без параметрів читає; один параметр змінює — пропуск локального порога витривалості.
- [UO.Info](API-UO-Info) — Показує дані відомого клієнту предмета чи істоти. У скрипті повертає текст звіту.
- [UO.InfoColor](API-UO-InfoColor) — Показує колір предмета або персонажа. Чат без аргументів просить вибрати ціль, а скрипт бере останню ціль.
- [UO.InfoFindList](API-UO-InfoFindList) — Показує збережені записи пошукового списку та їхню кількість.
- [UO.InfoGump](API-UO-InfoGump) — Показує дані одного відкритого ігрового вікна за ID чи індексом. Без аргументів вибирає останнє.
- [UO.InfoGumps](API-UO-InfoGumps) — Показує список відкритих ігрових вікон.
- [UO.InfoTile](API-UO-InfoTile) — Показує дані клітини мапи. У скрипті без аргументів читає клітину під персонажем.
- [UO.Inj2EUO](UO-Commands-19#entry-api-uo-inj2euo) — Кодує 32-бітне число serial літерами A..Z для EasyUO.
- [UO.InJournal](UO-Commands-19#entry-api-uo-injournal) — Шукає повідомлення у локальному журналі та зберігає знайдений запис із її полями.
- [UO.InJournalBetweenTimes](UO-Commands-19#entry-api-uo-injournalbetweentimes) — Шукає рядок між двома мітками часу виконання та зберігає найновіший відповідний запис.
- [UO.InParty](UO-Commands-19#entry-api-uo-inparty) — Перевіряє наявність поточної групи за станом клієнта.
- [UO.Int](UO-Commands-19#entry-api-uo-int) — Читає поточний інтелект (Intelligence, INT) персонажа.
- [UO.Int2Hex](UO-Commands-19#entry-api-uo-int2hex) — Форматує int як hexadecimal serial-рядок.
- [UO.Intelligence](UO-Commands-19#entry-api-uo-intelligence) — Читає поточний інтелект (Intelligence, INT) персонажа.
- [UO.InviteToParty](UO-Commands-19#entry-api-uo-invitetoparty) — Запрошує запрошення персонажа до групи.
- [UO.IsActiveSpellAbility](UO-Commands-19#entry-api-uo-isactivespellability) — Перевіряє, чи сервер про активний стан обраної здатності/заклинання. Корисна перед повторною активацією здатності, що підтримується. Сама нічого не включає, не кастує та не вибирає мету.
- [UO.IsAlive](UO-Commands-19#entry-api-uo-isalive) — Перевіряє наявність об'єкта без ознак смерті.
- [UO.IsContainer](UO-Commands-20#entry-api-uo-iscontainer) — Перевіряє прапор Container в tiledata графічного типу завантаженого предмета.
- [UO.IsDead](UO-Commands-20#entry-api-uo-isdead) — Перевіряє смерть персонажа.
- [UO.IsFemale](UO-Commands-20#entry-api-uo-isfemale) — Перевіряє ознаку жіночої статі mobile.
- [UO.IsFlying](UO-Commands-20#entry-api-uo-isflying) — Перевіряє, чи персонаж зараз летить. Зазвичай це потрібно для Gargoyle: наприклад, перед запуском маршруту або запитом увімкнення польоту.
- [UO.IsFrozen](UO-Commands-20#entry-api-uo-isfrozen) — Перевіряє відомий клієнт прапор паралічу персонажа.
- [UO.IsGump](UO-Commands-20#entry-api-uo-isgump) — Перевіряє, чи є хоча б один активний серверний гамп.
- [UO.IsGumpCanBeClosed](UO-Commands-20#entry-api-uo-isgumpcanbeclosed) — Перевіряє, чи локальне закриття серверного гампу дозволено правою кнопкою.
- [UO.IsHidden](UO-Commands-20#entry-api-uo-ishidden) — Перевіряє скритність персонажа.
- [UO.IsHouse](UO-Commands-20#entry-api-uo-ishouse) — Перевіряє ознаку multi у завантаженого об'єкта: будинку, корабля або іншої багатотайлової конструкції.
- [UO.IsMineTile](UO-Commands-20#entry-api-uo-isminetile) — Перевіряє ознаки клітини за локальними даними картки.
- [UO.IsMovable](UO-Commands-20#entry-api-uo-ismovable) — Перевіряє локальні ознаки переносимості відомого предмета за правилами підбору Classic UO.
- [UO.IsMoving](UO-Commands-20#entry-api-uo-ismoving) — Поточне переміщення персонажа клієнтською картою.
- [UO.IsNPC](UO-Commands-20#entry-api-uo-isnpc-explicit) — Перевіряє, чи вказаний ID належить завантаженій істоті. Гравці також дають позитивний результат.
- [UO.IsNpc](UO-Commands-20#entry-api-uo-isnpc) — Перевіряє, чи завантажено істоту, включно з гравцем. Без аргументів перевіряє свого персонажа.
- [UO.IsObjectExists](UO-Commands-20#entry-api-uo-isobjectexists) — Перевіряє наявність невидаленого об’єкта в локальному світі клієнта.
- [UO.IsOnline](UO-Commands-20#entry-api-uo-isonline) — Перевіряє, чи поточний сеанс знаходиться в ігровому світі і чи відкрито його ігрове з'єднання. Використовуйте перед дією персонажа або під час очікування входу.
- [UO.IsParalysed](UO-Commands-20#entry-api-uo-isparalysed) — Перевіряє відомий клієнт прапор паралічу персонажа.
- [UO.IsParalyzed](UO-Commands-20#entry-api-uo-isparalyzed) — Перевіряє відомий клієнт прапор паралічу персонажа.
- [UO.IsPoisoned](UO-Commands-20#entry-api-uo-ispoisoned) — Перевіряє отруєння персонажа.
- [UO.IsRunning](UO-Commands-20#entry-api-uo-isrunning) — Перевіряє прапор бігу у останньому відомому напрямку mobile.
- [UO.IsTrade](UO-Commands-20#entry-api-uo-istrade) — Перевіряє наявність відкритого вікна безпечного обміну.
- [UO.IsTreeTile](UO-Commands-20#entry-api-uo-istreetile) — Перевіряє ознаки клітини за локальними даними картки.
- [UO.IsWaitTargetActive](UO-Commands-20#entry-api-uo-iswaittargetactive) — Перевіряє, чи залишилися підготовлені відповіді у черзі target.
- [UO.IsWarMode](UO-Commands-21#entry-api-uo-iswarmode) — Перевіряє бойову стійку mobile.
- [UO.IsWaterTile](UO-Commands-21#entry-api-uo-iswatertile) — Перевіряє ознаки клітини за локальними даними картки.
- [UO.IsWorldCellPassable](UO-Commands-21#entry-api-uo-isworldcellpassable) — Перевіряє один перехід у сусідню світову клітину та повертає прапор прохідності разом із висотою.
- [UO.IsYellowHits](UO-Commands-21#entry-api-uo-isyellowhits) — Перевіряє прапор жовтої смуги mobile здоров'я.

<a name="uo-letter-j"></a>

## J

- [UO.Journal](UO-Commands-21#entry-api-uo-journal) — Читає текст рядка за поточним індексом та вибирає цей запис для GetFoundedText/Line*.
- [UO.JournalColor](UO-Commands-21#entry-api-uo-journalcolor) — Читає поле hue рядка за поточним індексом, не змінюючи вибраний запис.
- [UO.JournalSerial](UO-Commands-21#entry-api-uo-journalserial) — Читає поле serial рядка за поточним індексом, не змінюючи вибраний запис.
- [UO.JournalTimer](UO-Commands-21#entry-api-uo-journaltimer) — Читає поле timestamp рядка за поточним індексом, не змінюючи вибраний запис.

<a name="uo-letter-k"></a>

## K

- [UO.KeepGumpOpen](UO-Commands-21#entry-api-uo-keepgumpopen) — утримання ігрового вікна відкритим.
- [UO.KeyPress](UO-Commands-21#entry-api-uo-keypress) — Синтезує одне чи кілька натискань virtual-key.

<a name="uo-letter-l"></a>

## L

- [UO.LastAttack](API-UO-LastAttack) — Читає serial останньої мети атаки.
- [UO.LastContainer](API-UO-LastContainer) — Читає serial останній контейнер.
- [UO.LastGump](UO-Commands-21#entry-api-uo-lastgump) — Читає поле вибраного серверного гампа. Використовує вікно, яке вибрано цим скриптом, або останній елемент поточного списку.
- [UO.LastJournalMessage](UO-Commands-21#entry-api-uo-lastjournalmessage) — Читає текст нового запису локального журналу.
- [UO.LastMessage](UO-Commands-21#entry-api-uo-lastmessage) — Читає текст нового запису локального журналу.
- [UO.LastObject](API-UO-LastObject) — Читає serial останнього використаного об'єкта.
- [UO.LastStatus](UO-Commands-21#entry-api-uo-laststatus) — Повертає serial останнього об'єкта, для якого клієнт набув статусу.
- [UO.LastStatusX](UO-Commands-21#entry-api-uo-laststatusx) — Повертає збережену координату X об'єкта останнього прийнятого статусу.
- [UO.LastStatusY](UO-Commands-21#entry-api-uo-laststatusy) — Повертає збережену координату Y об'єкта останнього прийнятого статусу.
- [UO.LastStepQUsedDoor](UO-Commands-21#entry-api-uo-laststepquseddoor) — Читає або вручну змінює позначку спроби відкриття дверей останньою командою StepQ.
- [UO.LastTarget](UO-Commands-21#entry-api-uo-lasttarget) — Читає serial останньої збереженої мети-об'єкта.
- [UO.LastTargetX](UO-Commands-21#entry-api-uo-lasttargetx) — Читає координату X, збережену під час виборів останньої мети.
- [UO.LastTargetY](UO-Commands-21#entry-api-uo-lasttargety) — Читає координату Y, збережену під час виборів останньої мети.
- [UO.LastTile](UO-Commands-21#entry-api-uo-lasttile) — Читає збережену останню tile-мету.
- [UO.Launch](UO-Commands-22#entry-api-uo-launch) — Запускає зовнішню програму або відкриває документ через Windows.
- [UO.LClick](UO-Commands-21#entry-api-uo-lclick) — Синтезує поодиноке натискання миші: ліва кнопка.
- [UO.LDblClick](UO-Commands-21#entry-api-uo-ldblclick) — Синтезує подвійне натискання миші: ліва кнопка.
- [UO.Life](UO-Commands-22#entry-api-uo-life) — Читає здоров'я з локальної моделі.
- [UO.Light](UO-Commands-22#entry-api-uo-light) — Локально задає загальну освітленість клієнта.
- [UO.LimitMove](API-UO-LimitMove) — UO.LimitMove() повертає максимальну відстань до цілі у клітинах; UO.LimitMove(distance) змінює її та повертає нове значення.
- [UO.LineCount](UO-Commands-22#entry-api-uo-linecount) — Читає кількість відповідних рядків останнього пошуку.
- [UO.LineID](UO-Commands-22#entry-api-uo-lineid) — Повертає числовий serial автора вибраного запису журналу.
- [UO.LineIndex](UO-Commands-22#entry-api-uo-lineindex) — Повертає поточний індекс вибраного запису, якщо він зберігається в журналі.
- [UO.LineMsgType](UO-Commands-22#entry-api-uo-linemsgtype) — Повертає тип мережного повідомлення вибраного запису журналу.
- [UO.LineName](UO-Commands-22#entry-api-uo-linename) — Повертає ім'я автора вибраного запису журналу.
- [UO.LineTextColor](UO-Commands-22#entry-api-uo-linetextcolor) — Повертає числовий колір вибраного запису журналу.
- [UO.LineTextFont](UO-Commands-22#entry-api-uo-linetextfont) — Повертає шрифт вибраного запису журналу.
- [UO.LineTime](UO-Commands-22#entry-api-uo-linetime) — Повертає календарну позначку часу вибраного запису журналу.
- [UO.LineType](UO-Commands-22#entry-api-uo-linetype) — Повертає категорію тексту вибраного запису журналу.
- [UO.LoadHotkeys](UO-Commands-22#entry-api-uo-loadhotkeys) — Завантажує збережені макроси та гарячі клавіші.
- [UO.LOSOptions](UO-Commands-21#entry-api-uo-losoptions) — Читає або зберігає локальну маску параметрів LOS runtime.
- [UO.LowJournal](UO-Commands-22#entry-api-uo-lowjournal) — Повертає доступний мінімальний індекс журналу.
- [UO.Luck](UO-Commands-22#entry-api-uo-luck) — Читає лічильник статусу свого персонажа: окуляри удачі.

<a name="uo-letter-m"></a>

## M

- [UO.MakeFakeItem](UO-Commands-22#entry-api-uo-makefakeitem) — Створює чи змінює лише локальний предмет клієнта.
- [UO.Mana](UO-Commands-22#entry-api-uo-mana) — Читає ману з локальної моделі.
- [UO.MassMove](UO-Commands-22#entry-api-uo-massmove) — Включає одноразове масове перенесення предметів обраного типу.
- [UO.MassPriceMove](UO-Commands-22#entry-api-uo-masspricemove) — Включає масове перенесення предметів одного TYPE з автоматичним призначенням ціни в інвентарі свого вендора.
- [UO.MaxHP](UO-Commands-23#entry-api-uo-maxhp) — Читає максимальне здоров'я із локальної моделі.
- [UO.MaxLife](UO-Commands-23#entry-api-uo-maxlife) — Читає максимальне здоров'я із локальної моделі.
- [UO.MaxMana](UO-Commands-23#entry-api-uo-maxmana) — Читає максимальну ману із локальної моделі.
- [UO.MaxStam](UO-Commands-23#entry-api-uo-maxstam) — Читає максимальну витривалість із локальної моделі.
- [UO.MaxStamina](UO-Commands-23#entry-api-uo-maxstamina) — Читає максимальну витривалість із локальної моделі.
- [UO.MaxWeight](UO-Commands-23#entry-api-uo-maxweight) — Читає лічильник статусу свого персонажа: максимальна вага у stones.
- [UO.MenuHookPresent](UO-Commands-23#entry-api-uo-menuhookpresent) — `UO.MenuHookPresent()` видаляє прострочені реєстрації та повертає `1`, якщо в клієнті є хоча б одне чинне правило будь-якого власника, інакше `0`.
- [UO.MenuPresent](UO-Commands-23#entry-api-uo-menupresent) — MenuPresent прямо викликає WaitingMenu.
- [UO.Messenger](UO-Commands-23#entry-api-uo-messenger) — Створює об'єкт для текстових повідомлень та отримання повідомлень Telegram, Discord або Viber.
- [UO.MFGI](UO-Commands-22#entry-api-uo-mfgi) — Друкує поточний список результатів пошуку.
- [UO.MobileCanBeRenamed](UO-Commands-23#entry-api-uo-mobilecanberenamed) — Перевіряє відомий клієнту ознака можливості перейменувати mobile.
- [UO.Morph](UO-Commands-23#entry-api-uo-morph) — Локально змінює graphic поточного персонажа.
- [UO.Mount](API-UO-Mount) — Mount і Dismount надсилають протокольний запит використання об’єкта без ручного подвійного кліку та без політики атаки у war mode.
- [UO.Move](API-UO-Move) — Поточне переміщення персонажа клієнтською картою.
- [UO.moveBetweenTwoCorners](UO-Commands-32#entry-api-uo-movebetweentwocorners) — Роздільна здатність діагоналі при двох заблокованих бічних клітинах.
- [UO.MoveBoat](UO-Commands-23#entry-api-uo-moveboat) — Запитує напрямок та швидкість руху човна.
- [UO.moveCheckStamina](UO-Commands-32#entry-api-uo-movecheckstamina) — мінімальна витривалість для руху цього виконання.
- [UO.moveExitOnDisconnect](API-UO-moveExitOnDisconnect) — Припинення/відмова при відключеному з'єднанні.
- [UO.moveHeuristicMult](UO-Commands-32#entry-api-uo-moveheuristicmult) — Чисельник евристики Pathfinder у відсотках.
- [UO.moveHiddenObstacleRadius](API-UO-moveHiddenObstacleRadius) — Читає або задає радіус обходу невидимих перешкод для поточного запуску. Початкове значення 10 клітин.
- [UO.MoveItem](UO-Commands-23#entry-api-uo-moveitem) — Переносить один конкретний предмет/стек по serial: захоплення і скидання у контейнер чи землю.
- [UO.MoveItems](UO-Commands-23#entry-api-uo-moveitems) — Перекладає всі відповідні предмети безпосередньо з одного контейнера в інший або землю.
- [UO.MoveOff](UO-Commands-23#entry-api-uo-moveoff) — Змінює прапор MoveEnabled у стані runtime. Це не універсальне блокування персонажа: MoveXYZ, Step і миша не керуються цим прапором.
- [UO.MoveOn](UO-Commands-23#entry-api-uo-moveon) — Змінює прапор MoveEnabled у стані runtime. Це не універсальне блокування персонажа: MoveXYZ, Step і миша не керуються цим прапором.
- [UO.moveOpenDoor](UO-Commands-32#entry-api-uo-moveopendoor) — Спроби відкрити двері під час руху.
- [UO.MoverStop](UO-Commands-23#entry-api-uo-moverstop) — Зупиняє автоматичний маршрут Pathfinder.
- [UO.moveThroughCorner](UO-Commands-32#entry-api-uo-movethroughcorner) — Роздільна здатність діагоналі між клітинами при одній заблокованій бічній клітині.
- [UO.moveThroughNPC](UO-Commands-32#entry-api-uo-movethroughnpc) — Дозвіл спроби проходу крізь персонажів.
- [UO.moveTurnCost](UO-Commands-32#entry-api-uo-moveturncost) — Додаткова вартість зміни напрямку під час пошуку шляху.
- [UO.MoveXY](API-UO-MoveXY) — Переміщає персонажа до X/Y з п'ятьма обов'язковими параметрами та очікує на результат. Після п’яти обов’язкових аргументів можна передати до восьми додаткових аргументів у вказаному порядку.
- [UO.MoveXYZ](API-UO-MoveXYZ) — Переміщає персонажа до точки світу з окремими допусками по горизонталі та висоті.
- [UO.Moving](UO-Commands-23#entry-api-uo-moving) — Поточне переміщення персонажа клієнтською картою.
- [UO.Msg](UO-Commands-23#entry-api-uo-msg) — Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.

<a name="uo-letter-n"></a>

## N

- [UO.Name](UO-Commands-23#entry-api-uo-name) — Читає ім'я персонажа.
- [UO.Notoriety](UO-Commands-23#entry-api-uo-notoriety) — Читає репутацію персонажа з моделі клієнта.
- [UO.NumGumpButton](UO-Commands-23#entry-api-uo-numgumpbutton) — Активує існуючу кнопку серверного гампа по строгому індексу вікна та точному ButtonID.
- [UO.NumGumpCheckBox](UO-Commands-23#entry-api-uo-numgumpcheckbox) — Встановлює стан прапорця у серверному гампі за індексом.
- [UO.NumGumpRadiobutton](UO-Commands-24#entry-api-uo-numgumpradiobutton) — Встановлює стан радіокнопки у серверному гампі за індексом.
- [UO.NumGumpTextEntry](UO-Commands-24#entry-api-uo-numgumptextentry) — Встановлює текст поля введення в гампі сервера за індексом.

<a name="uo-letter-o"></a>

## O

- [UO.ObjAtLayer](UO-Commands-24#entry-api-uo-objatlayer) — Знаходить предмет на вказаному прошарку екіпірування власного персонажа.
- [UO.ObjAtLayerEx](UO-Commands-24#entry-api-uo-objatlayerex) — Читає предмет/контейнер у заданому шарі зазначеного завантаженого персонажа.
- [UO.ObstacleLookAhead](UO-Commands-24#entry-api-uo-obstaclelookahead) — Без параметрів читає; один параметр змінює — перевірка маршруту наперед.
- [UO.ObstacleScanDistance](UO-Commands-24#entry-api-uo-obstaclescandistance) — Без параметрів читає; один параметр змінює — бічний бюджет обходу.
- [UO.Online](UO-Commands-24#entry-api-uo-online) — Перевіряє, чи поточний сеанс знаходиться в ігровому світі і чи відкрито його ігрове з'єднання. Використовуйте перед дією персонажа або під час очікування входу.
- [UO.OpenContainer](API-UO-OpenContainer) — Запитує відкриття контейнера.
- [UO.OpenDoor](UO-Commands-24#entry-api-uo-opendoor) — Запитує відчинення дверей перед персонажем.
- [UO.OpenIDE](API-UO-OpenIDE) — Bridge.OpenIDE готує requested path, потім Invoke викликає BadNewbieScriptEditorGump.Open(_world,requested). Скрипт із файлу не запускається командою OpenIDE.

<a name="uo-letter-p"></a>

## P

- [UO.Paralyzed](UO-Commands-24#entry-api-uo-paralyzed) — Перевіряє відомий клієнт прапор паралічу персонажа.
- [UO.PartyAcceptInvite](UO-Commands-24#entry-api-uo-partyacceptinvite) — Приймає збережене запрошення до групи.
- [UO.PartyCanLootMe](UO-Commands-24#entry-api-uo-partycanlootme) — Змінює дозвіл учасникам групи знімати речі з трупа.
- [UO.PartyDeclineInvite](UO-Commands-24#entry-api-uo-partydeclineinvite) — Відхиляє збережене запрошення до групи.
- [UO.PartyLeave](UO-Commands-24#entry-api-uo-partyleave) — Запитує вихід поточного персонажа із групи.
- [UO.PartyMembersList](UO-Commands-24#entry-api-uo-partymemberslist) — Bridge фільтрує непусті записи Party.Members і зберігає їх serial у порядку списку.
- [UO.PartyPrivateMessageTo](UO-Commands-24#entry-api-uo-partyprivatemessageto) — Надсилає приватне повідомлення учаснику групи.
- [UO.PartySay](UO-Commands-24#entry-api-uo-partysay) — Надсилає повідомлення всій групі.
- [UO.PauseResumeScript](API-UO-PauseResumeScript) — Перемикає ручну паузу активного запуску. Використовуйте для тимчасової зупинки видобутку чи іншої процедури без втрати поточного виконання.
- [UO.PauseScriptsOnDisconnect](API-UO-PauseScriptsOnDisconnect) — Без параметрів читає; один параметр змінює — пауза після втрати з’єднання.
- [UO.PetsCurrent](UO-Commands-24#entry-api-uo-petscurrent) — Допомагає заздалегідь вирішити, чи вистачить персонажу місця для наступної прирученої чи покликаної істоти.
- [UO.PetsMax](UO-Commands-24#entry-api-uo-petsmax) — Допомагає заздалегідь вирішити, чи вистачить персонажу місця для наступної прирученої чи покликаної істоти.
- [UO.PhysicalResist](UO-Commands-24#entry-api-uo-physicalresist) — Читає поле опору поточного персонажа: фізична броня/опір.
- [UO.Picking](UO-Commands-24#entry-api-uo-picking) — Перевіряє, чи курсор клієнта зайнятий піднятим предметом.
- [UO.PlayWav](UO-Commands-24#entry-api-uo-playwav) — Відтворює локальний звуковий файл.
- [UO.Poison](UO-Commands-24#entry-api-uo-poison) — Використовує досвід Poisoning, при необхідності на заданій меті.
- [UO.Poisoned](UO-Commands-24#entry-api-uo-poisoned) — Перевіряє отруєння персонажа.
- [UO.PoisonResist](UO-Commands-24#entry-api-uo-poisonresist) — Читає поле опору поточного персонажа: отрута.
- [UO.PredictedDirection](UO-Commands-24#entry-api-uo-predicteddirection) — Читає прогнозовану сторону напряму після вже поставлених у чергу кроків персонажа.
- [UO.PredictedX](UO-Commands-25#entry-api-uo-predictedx) — Читає прогнозовану координату X після вже поставлених у чергу кроків персонажа.
- [UO.PredictedY](UO-Commands-25#entry-api-uo-predictedy) — Читає прогнозовану координату Y після вже поставлених у чергу кроків персонажа.
- [UO.PredictedZ](UO-Commands-25#entry-api-uo-predictedz) — Читає прогнозовану висоту Z після поставлених у чергу кроків персонажа.
- [UO.Press](UO-Commands-25#entry-api-uo-press) — Синтезує одне чи кілька натискань virtual-key.
- [UO.Print](UO-Commands-25#entry-api-uo-print) — Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.
- [UO.PrivateGetTile](UO-Commands-25#entry-api-uo-privategettile) — Шукає перший graphic у заданому діапазоні у локальній клітині.
- [UO.ProfileName](API-UO-ProfileName) — Читає ім'я поточного профілю.
- [UO.ProfileShardName](API-UO-ProfileShardName) — Читає ім'я шарда.
- [UO.ProxyIP](UO-Commands-25#entry-api-uo-proxyip) — Читає адресу проксі поточного профілю, щоб перевірити вибраний маршрут перед підключенням.
- [UO.ProxyPort](UO-Commands-25#entry-api-uo-proxyport) — Читає порт проксі поточного профілю, щоб перевірити пару адрес/порт.

<a name="uo-letter-q"></a>

## Q

- [UO.QuestRequest](UO-Commands-25#entry-api-uo-questrequest) — Запитує серверне меню завдань.

<a name="uo-letter-r"></a>

## R

- [UO.Race](UO-Commands-25#entry-api-uo-race) — Читає расу персонажа із моделі клієнта.
- [UO.Random](UO-Commands-25#entry-api-uo-random) — Повертає випадкове ціле число. Нова форма UO.Random(min, max) вибирає число ВІД min ДО max включно.
- [UO.RClick](UO-Commands-25#entry-api-uo-rclick) — Синтезує одиночний натиск миші: права кнопка.
- [UO.RDblClick](UO-Commands-25#entry-api-uo-rdblclick) — Синтезує подвійне натискання миші: права кнопка.
- [UO.ReadStaticsXY](UO-Commands-25#entry-api-uo-readstaticsxy) — Читає плоскі static запис поточної карти в клітці.
- [UO.ReceiveObjectName](UO-Commands-25#entry-api-uo-receiveobjectname) — Запитує ім'я single-click запитом.
- [UO.RemoveEarrings](UO-Commands-25#entry-api-uo-removeearrings) — Вимагає зняття предмета із шару Ear.
- [UO.RemoveFigure](UO-Commands-25#entry-api-uo-removefigure) — Видаляє локальну фігуру карти за її ID.
- [UO.RemoveFromParty](UO-Commands-25#entry-api-uo-removefromparty) — Запитує видалення учасника групи по serial.
- [UO.RemoveHat](UO-Commands-25#entry-api-uo-removehat) — Запитує зняття предмета із шару Hat.
- [UO.RemoveNeckless](UO-Commands-25#entry-api-uo-removeneckless) — Вимагає зняття предмета з шару Neck.
- [UO.RemoveRing](UO-Commands-25#entry-api-uo-removering) — Запитує зняття предмета із шару Ring.
- [UO.RemoveUserStatic](UO-Commands-25#entry-api-uo-removeuserstatic) — Видаляє користувача static-запис по ID.
- [UO.Rename](UO-Commands-25#entry-api-uo-rename) — Запитує зміну імені персонажа/вихованця.
- [UO.RenameMobile](UO-Commands-25#entry-api-uo-renamemobile) — Запитує зміну імені персонажа/вихованця.
- [UO.ReqProfile](UO-Commands-25#entry-api-uo-reqprofile) — Друкує відомий profile-текст персонажа.
- [UO.RequestContextMenu](UO-Commands-25#entry-api-uo-requestcontextmenu) — Вимагає контекстне меню об'єкта.
- [UO.RequestStats](UO-Commands-26#entry-api-uo-requeststats) — Запитує status персонажа по serial.
- [UO.ReqVirtuesGump](UO-Commands-25#entry-api-uo-reqvirtuesgump) — Запрошує вікно чеснот персонажа.
- [UO.Resend](API-UO-Resend) — Надсилає запит повторної синхронізації світу.
- [UO.ResetProfile](UO-Commands-26#entry-api-uo-resetprofile) — Скидає активний профіль до значень за промовчанням.
- [UO.ResistCold](UO-Commands-26#entry-api-uo-resistcold) — Читає поле опору поточного персонажа: мороз.
- [UO.ResistEnergy](UO-Commands-26#entry-api-uo-resistenergy) — Читає поле опору нинішнього персонажа: енергія.
- [UO.ResistFire](UO-Commands-26#entry-api-uo-resistfire) — Читає поле опору нинішнього персонажа: вогонь.
- [UO.ResistPhysical](UO-Commands-26#entry-api-uo-resistphysical) — Читає поле опору поточного персонажа: фізична броня/опір.
- [UO.ResistPoison](UO-Commands-26#entry-api-uo-resistpoison) — Читає поле опору поточного персонажа: отрута.

<a name="uo-letter-s"></a>

## S

- [UO.Salute](UO-Commands-26#entry-api-uo-salute) — Запитує анімацію привітання.
- [UO.SaveConfig](UO-Commands-26#entry-api-uo-saveconfig) — Зберігає поточний профіль ClassicUO.
- [UO.SaveHotkeys](UO-Commands-26#entry-api-uo-savehotkeys) — Зберігає макроси та гарячі клавіші.
- [UO.Say](UO-Commands-26#entry-api-uo-say) — Відправляє звичайну промову персонажа серверу: наприклад, звернення до банкіра або команду вихованцю.
- [UO.SayU](UO-Commands-26#entry-api-uo-sayu) — Відправляє звичайну промову персонажа серверу: наприклад, звернення до банкіра або команду вихованцю.
- [UO.ScanInt](UO-Commands-26#entry-api-uo-scanint) — Знаходить перше підписане double/hex-число у рядку, починаючи з позиції.
- [UO.SelectGump](UO-Commands-26#entry-api-uo-selectgump) — Вибір існуючого серверного gump для подальших звернень.
- [UO.SelectIgnoreList](UO-Commands-26#entry-api-uo-selectignorelist) — Перемикає активний іменований пошуковий фільтр. Корисно змінювати набір винятків між видобутком, сортуванням та вибором мети без видалення збережених правил. Сам пошук ця команда не виконує.
- [UO.Self](UO-Commands-26#entry-api-uo-self) — Повертає ID поточного персонажа.
- [UO.Sell](UO-Commands-26#entry-api-uo-sell) — Створює, оновлює або видаляє правило в списку default цього виконання. Нове правило ввімкнене, але вимкнений список не вмикається автоматично. Налаштування графічного профілю не змінюються.
- [UO.SendGumpSelect](UO-Commands-26#entry-api-uo-sendgumpselect) — Надсилає ButtonID для вибраного серверного гампа.
- [UO.SendShopReply](UO-Commands-26#entry-api-uo-sendshopreply) — Відправляє вибір товарів останній активній пропозиції NPC-продавця. Напрямок угоди визначається пропозицією: купівля у NPC або продаж йому.
- [UO.ServerPrint](UO-Commands-26#entry-api-uo-serverprint) — Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.
- [UO.Set](UO-Commands-26#entry-api-uo-set) — Змінює одну з трьох legacy-налаштувань.
- [UO.SetARExtParams](UO-Commands-26#entry-api-uo-setarextparams) — Задає сервер зі списку шардів та персонажа для наступного входу. Корисно, коли скрипт повинен перепідключити певним персонажем того ж облікового запису.
- [UO.SetArm](UO-Commands-26#entry-api-uo-setarm) — Запам'ятовує поточну зброю та щит у іменованому наборі.
- [UO.SetARStatus](UO-Commands-26#entry-api-uo-setarstatus) — Вмикає або вимикає автоматичне перепідключення.
- [UO.SetAutoBuyDelay](UO-Commands-27#entry-api-uo-setautobuydelay) — затримка автоматичної купівлі.
- [UO.SetAutoSellDelay](UO-Commands-27#entry-api-uo-setautoselldelay) — затримка автоматичного продажу.
- [UO.SetBadLocation](UO-Commands-27#entry-api-uo-setbadlocation) — Додає X/Y до списку заборонених клітин для наступних маршрутів MoveXY, MoveXYZ та запитів GetPathArray/GetPathArray3D.
- [UO.SetBadObject](UO-Commands-27#entry-api-uo-setbadobject) — Виключає з наступних маршрутів та запитів шляху клітини навколо завантажених предметів світу, вибраних graphic та hue.
- [UO.SetCatchBag](UO-Commands-27#entry-api-uo-setcatchbag) — Вибирає контейнер, куди `Grab` переноситиме предмети.
- [UO.SetClassMask](UO-Commands-27#entry-api-uo-setclassmask) — Створює або замінює власний клас екіпірування для classMask в UO.AttackNearest. Ви вибираєте ім'я та graphic/type речей; вбудовані назви професій не потрібні.
- [UO.SetContextMenuHook](UO-Commands-27#entry-api-uo-setcontextmenuhook) — Реєструє одноразовий вибір контекстного меню.
- [UO.SetDefault](UO-Commands-27#entry-api-uo-setdefault) — Зберігає іменований або serial в стані runtime.
- [UO.SetDress](UO-Commands-27#entry-api-uo-setdress) — Запам'ятовує поточні одягнені одяг та зброю для подальшого відновлення.
- [UO.SetDressSpeed](UO-Commands-27#entry-api-uo-setdressspeed) — Задає паузу між запитами перевдягання.
- [UO.SetEasyUO](UO-Commands-27#entry-api-uo-seteasyuo) — Записує рядкове значення у Windows registry EasyUO.
- [UO.SetEvent](UO-Commands-27#entry-api-uo-setevent) — Включає або вимикає спостереження за змінами стану персонажа і дозволяє вибрати одноразову або реакцію, що повторюється.
- [UO.SetEventProc](UO-Commands-27#entry-api-uo-seteventproc) — Призначає процедуру, яку клієнт запускатиме при зміні стану, що спостерігається: наприклад, при втраті здоров'я, зміні мани або появі нового mobile.
- [UO.SetGlobal](API-UO-SetGlobal) — Записує текстове значення за ключем у спільне сховище скриптів і профілів.
- [UO.SetGlobalShared](API-UO-SetGlobalShared) — Записує текстове значення за ключем у спільне сховище скриптів і профілів.
- [UO.SetGump](UO-Commands-27#entry-api-uo-setgump) — Змінює поле серверного gump.
- [UO.SetJournalLine](UO-Commands-27#entry-api-uo-setjournalline) — Змінює текст рядка; окрема одноаргументна форма задає нижню межу пошуку.
- [UO.SetMulPath](UO-Commands-27#entry-api-uo-setmulpath) — Зберігає рядок шляху mulPath у runtime.
- [UO.SetPauseScriptOnDisconnectStatus](UO-Commands-27#entry-api-uo-setpausescriptondisconnectstatus) — Змінює політику паузи поточного C# власника при втраті з'єднання.
- [UO.SetRec](UO-Commands-27#entry-api-uo-setrec) — Готує запис наступної legacy-команди UO.
- [UO.SetReceivingContainer](UO-Commands-27#entry-api-uo-setreceivingcontainer) — Задає контейнер для майбутнього Grab.
- [UO.SetRunMountTimer](UO-Commands-27#entry-api-uo-setrunmounttimer) — Задає інтервал кроку бігу верхи. Використовуйте для сповільнення або повернення до стандартної швидкості. Прискорити рух понад стандартний темп цієї команди не можна.
- [UO.SetRunUnmountTimer](UO-Commands-27#entry-api-uo-setrununmounttimer) — Задає інтервал кроку бігу пішки. Використовуйте для сповільнення або повернення до стандартної швидкості. Прискорити рух понад стандартний темп цієї команди не можна.
- [UO.SetScriptName](UO-Commands-28#entry-api-uo-setscriptname) — Змінює ім'я одного активного запуску. Допомагає розрізняти завдання в списку і через GetScriptName.
- [UO.SetSeason](UO-Commands-28#entry-api-uo-setseason) — Локально змінює сезон, що відображається.
- [UO.SetShowZ](UO-Commands-28#entry-api-uo-setshowz) — Змінює локальний прапор showZ runtime.
- [UO.SetSilentMode](UO-Commands-28#entry-api-uo-setsilentmode) — Змінює локальний прапор SilentMode runtime.
- [UO.SetSkillLockState](UO-Commands-28#entry-api-uo-setskilllockstate) — Запитує зміну режиму навички.
- [UO.SetStatLockState](UO-Commands-28#entry-api-uo-setstatlockstate) — Запитує зміну режиму характеристики.
- [UO.SetStatState](UO-Commands-28#entry-api-uo-setstatstate) — Запитує зміну режиму характеристики.
- [UO.SetWalkMountTimer](UO-Commands-28#entry-api-uo-setwalkmounttimer) — Задає інтервал кроку ходьби верхи. Використовуйте для сповільнення або повернення до стандартної швидкості. Прискорити рух понад стандартний темп цієї команди не можна.
- [UO.SetWalkUnmountTimer](UO-Commands-28#entry-api-uo-setwalkunmounttimer) — Задає інтервал кроку пішки. Використовуйте для сповільнення або повернення до стандартної швидкості. Прискорити рух понад стандартний темп цієї команди не можна.
- [UO.SetWarMode](UO-Commands-28#entry-api-uo-setwarmode) — Запитує бойовий чи мирний режим персонажа.
- [UO.Sex](UO-Commands-28#entry-api-uo-sex) — Читає код статі та раси з моделі клієнта.
- [UO.ShardName](API-UO-ShardName) — Читає ім'я шарда.
- [UO.ShardPath](API-UO-ShardPath) — Читає шлях поточного профілю.
- [UO.Shop](UO-Commands-28#entry-api-uo-shop) — Друкує локальний перелік торгових рядків.
- [UO.ShowJournal](UO-Commands-28#entry-api-uo-showjournal) — Відкриває локальне вікно журналу клієнта.
- [UO.ShutdownWindows](UO-Commands-28#entry-api-uo-shutdownwindows) — Завжди відхиляє спробу вимкнення Windows зі скрипту.
- [UO.SingleProcedureExecution](API-UO-SingleProcedureExecution) — Без параметрів читає; один параметр змінює — допуск однієї процедури.
- [UO.SingleProcedurePerFile](API-UO-SingleProcedurePerFile) — Без параметрів читає; один параметр змінює — послідовні процедури одного файлу.
- [UO.SkillLockState](UO-Commands-28#entry-api-uo-skilllockstate) — Запитує зміну режиму навички.
- [UO.SkillVal](UO-Commands-28#entry-api-uo-skillval) — Читає legacy-значення навички або його режим/приріст.
- [UO.Snap](UO-Commands-28#entry-api-uo-snap) — Зберігає фотографію графічного вікна клієнта.
- [UO.Snoop](UO-Commands-28#entry-api-uo-snoop) — Використовує контейнер/об'єкт, зазвичай запитуючи його відкриття.
- [UO.Sound](UO-Commands-28#entry-api-uo-sound) — Відтворює звук по ID із ресурсів клієнта.
- [UO.Specmove](UO-Commands-28#entry-api-uo-specmove) — Передає один крок кроку безпосередньо bridge.
- [UO.Stam](UO-Commands-28#entry-api-uo-stam) — Читає поточну витривалість із локальної моделі.
- [UO.Stamina](UO-Commands-28#entry-api-uo-stamina) — Читає поточну витривалість із локальної моделі.
- [UO.StartScript](UO-Commands-28#entry-api-uo-startscript) — Запускає сценарій C# за шляхом і повертає кількість активних запусків або код помилки.
- [UO.StealthCnt](UO-Commands-28#entry-api-uo-stealthcnt) — Читає локальний лічильник зміщення персонажа у скритності.
- [UO.Step](UO-Commands-28#entry-api-uo-step) — Запитує одиночний крок/поворот і, якщо був відправлений крок, чекає на підтвердження сервера.
- [UO.StepQ](UO-Commands-29#entry-api-uo-stepq) — Запитує один крок через чергу; додаткова форма може чекати на звільнення черги та підтвердження.
- [UO.StopAllScripts](UO-Commands-29#entry-api-uo-stopallscripts) — Працює лише із запусками поточного сеансу. Відкрита вкладка без виконання не є активним запуском. Зупинка не видаляє вихідний файл і не вимикає з'єднання з сервером.
- [UO.StopBoat](UO-Commands-29#entry-api-uo-stopboat) — Запитує зупинку руху човна.
- [UO.StopScript](UO-Commands-29#entry-api-uo-stopscript) — Запитує скасування одного активного запуску, у тому числі на паузі. Використовуйте, коли роботу цього запуску потрібно закінчити, а не продовжити пізніше.
- [UO.Str](API-UO-Str) — Читає поточну силу (Strength) персонажа.
- [UO.Strength](UO-Commands-29#entry-api-uo-strength) — Читає поточну силу (Strength, Convert. ToString) персонажа.
- [UO.SubExists](UO-Commands-29#entry-api-uo-subexists) — Перевіряє, чи зареєстрований C#-делегат із зазначеним ім'ям у поточному виконанні.

<a name="uo-letter-t"></a>

## T

- [UO.Target](UO-Commands-29#entry-api-uo-target) — Скасовує/ставить очікувану мету або відправляє явний target-пакет.
- [UO.TargetByResource](UO-Commands-29#entry-api-uo-targetbyresource) — Шукає предмет по graphic, готує задану мету та використовує знайдений предмет.
- [UO.TargetID](UO-Commands-29#entry-api-uo-targetid) — Читає ідентифікатор поточного курсору цілі.
- [UO.Targeting](UO-Commands-29#entry-api-uo-targeting) — Перевіряє наявність активного курсора вибору мети клієнта.
- [UO.TargetPresent](API-UO-TargetPresent) — Перевіряє наявність активного курсора вибору мети клієнта.
- [UO.TargetToObject](API-UO-TargetToObject) — Негайно відповідає вже активний серверний приціл serial об'єкта.
- [UO.TargetToTile](API-UO-TargetToTile) — Негайно відповідає вже активний серверний приціл координатами тайла.
- [UO.TargetToXYZ](UO-Commands-29#entry-api-uo-targettoxyz) — Негайно відповідає вже активний серверний приціл координатами тайла.
- [UO.Terminate](UO-Commands-29#entry-api-uo-terminate) — Запитує завершення указаного, останнього запущеного або всіх запусків.
- [UO.TerminateAll](UO-Commands-29#entry-api-uo-terminateall) — Запитує завершення всіх поточних запусків у сеансі.
- [UO.TextClear](UO-Commands-29#entry-api-uo-textclear) — Очищає буфер локального вікна.
- [UO.TextClose](UO-Commands-29#entry-api-uo-textclose) — Закриває локальне вікно тексту, зберігаючи буфер.
- [UO.TextOpen](UO-Commands-29#entry-api-uo-textopen) — Відкриває локальне вікно тексту.
- [UO.TextPrint](UO-Commands-29#entry-api-uo-textprint) — Додає рядок до локального текстового вікна та відкриває його.
- [UO.TicksAnim](API-UO-TicksAnim) — Читає збережену позначку TicksAnim.
- [UO.TicksDead](UO-Commands-29#entry-api-uo-ticksdead) — Читає чи вперше встановлює позначку поміченої смерті.
- [UO.TicksSkill](API-UO-TicksSkill) — Читає збережену позначку TicksSkill.
- [UO.TicksSpell](API-UO-TicksSpell) — Читає збережену позначку TicksSpell.
- [UO.TicksTarget](UO-Commands-29#entry-api-uo-tickstarget) — Читає позначку часу останньої підготовки мети через WaitTargetObject/WaitTargetTile та їх оболонки, що викликають.
- [UO.TicksUse](API-UO-TicksUse) — Читає збережену позначку TicksUse.
- [UO.Time](UO-Commands-29#entry-api-uo-time) — Читає місцеву добу комп'ютера числом HHMMSS. Зручна для вибору дозволеного часу, не для вимірювання тривалості.
- [UO.Timer](UO-Commands-29#entry-api-uo-timer) — Читає час роботи поточного runtime в десятих частках секунди. Підходить для власних затримок та позначок дій.
- [UO.ToggleFly](UO-Commands-29#entry-api-uo-togglefly) — Запитує перемикання польоту свого Gargoyle: із землі — у політ, із польоту — на землю.
- [UO.Track](UO-Commands-29#entry-api-uo-track) — Створює або видаляє локальну стрілку до координат. Допомагає відзначити місце повернення. Не запускає досвід Tracking, не шукає істот і не переміщає персонажа.
- [UO.TradeCheck](UO-Commands-30#entry-api-uo-tradecheck) — Читає прапорці згоди; Трипараметрова форма також змінює власний прапорець.
- [UO.TradeContainer](UO-Commands-30#entry-api-uo-tradecontainer) — Повертає serial свого контейнера обміну як hex-рядок.
- [UO.TradeCount](UO-Commands-30#entry-api-uo-tradecount) — Повертає кількість відкритих вікон обміну.
- [UO.TradeName](UO-Commands-30#entry-api-uo-tradename) — Повертає ім'я партнера із вікна обміну за індексом від нуля.
- [UO.TradeOpponent](UO-Commands-30#entry-api-uo-tradeopponent) — Повертає serial контейнер партнера як hex-рядок; це не ID персонажа.

<a name="uo-letter-u"></a>

## U

- [UO.Undress](UO-Commands-30#entry-api-uo-undress) — Знімає одяг та обладунки з шарів 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Руки, волосся, бороду, рюкзак, верхова тварина та банк не торкається.
- [UO.Unequip](UO-Commands-30#entry-api-uo-unequip) — Знімає свою річ із вказаного шару у власний рюкзак.
- [UO.UnequipItems](UO-Commands-30#entry-api-uo-unequipitems) — Знімає перелічені власні одягнені речі у рюкзак. ID чужої речі не знімає вашу річ з того ж шару.
- [UO.UnsetArm](UO-Commands-30#entry-api-uo-unsetarm) — Видаляє запис іменованого набору зброї, не роззброюючи персонажа.
- [UO.UnsetCatchBag](UO-Commands-30#entry-api-uo-unsetcatchbag) — Очищує контейнер для прийому Grab.
- [UO.UnsetDress](UO-Commands-30#entry-api-uo-unsetdress) — Видаляє запис іменованого набору одягу, не знімаючи речі.
- [UO.UnsetReceivingContainer](UO-Commands-30#entry-api-uo-unsetreceivingcontainer) — Очищає збережений контейнер прийому.
- [UO.UOAMessage](UO-Commands-30#entry-api-uo-uoamessage) — Друкує локальне повідомлення ClassicUO з ​​hue, встановленим UO.FontColor. Підходить для повідомлень скрипту про запаси, стан маршруту або завершення етапу.
- [UO.UOSay](UO-Commands-30#entry-api-uo-uosay) — Відправляє звичайну промову персонажа серверу: наприклад, звернення до банкіра або команду вихованцю.
- [UO.UOSayColor](UO-Commands-30#entry-api-uo-uosaycolor) — Відправляє звичайну промову персонажа серверу: наприклад, звернення до банкіра або команду вихованцю.
- [UO.UpdateFigure](UO-Commands-30#entry-api-uo-updatefigure) — Замінює опис наявної локальної фігури картки.
- [UO.UpdateObject](UO-Commands-30#entry-api-uo-updateobject) — Вимагає оновлення вже завантаженого об'єкта.
- [UO.UseAbility](UO-Commands-30#entry-api-uo-useability) — Запитує здатність, доступну поточній зброї.
- [UO.UseFromGround](UO-Commands-30#entry-api-uo-usefromground) — Шукає об'єкт заданого graphic на землі/у світі та відразу викликає його застосування.
- [UO.UseItemOnMobile](UO-Commands-30#entry-api-uo-useitemonmobile) — Готує мету персонажа та використовує предмет.
- [UO.UseObject](UO-Commands-30#entry-api-uo-useobject) — Запитує використання об'єкта по serial. Bridge викликає GameActions.DoubleClick; предмет не шукається за type.
- [UO.UseOtherPaperdollScroll](UO-Commands-30#entry-api-uo-useotherpaperdollscroll) — Використовує вказаний serial через bridge.UseObject, зазвичай відкриваючи paperdoll персонажа.
- [UO.UsePrimaryAbility](UO-Commands-30#entry-api-uo-useprimaryability) — Викликає основну здатність зброї.
- [UO.UseProxy](UO-Commands-30#entry-api-uo-useproxy) — Перевіряє, чи підключено цей сеанс через проксі.
- [UO.UseRec](UO-Commands-31#entry-api-uo-userec) — Повторює збережену legacy-команду UO.
- [UO.UserObject](UO-Commands-31#entry-api-uo-userobject) — Дозволяє serialOrName через GetObject і викликає UseObject. Рядкове ім'я - аліас об'єкта, не ім'я graphic/type.
- [UO.UserStaticExists](UO-Commands-31#entry-api-uo-userstaticexists) — Перевіряє наявність ID у користувацьких static-записах.
- [UO.UseSecondaryAbility](UO-Commands-31#entry-api-uo-usesecondaryability) — Викликає додаткову здатність до зброї.
- [UO.UseSelfPaperdollScroll](UO-Commands-31#entry-api-uo-useselfpaperdollscroll) — Використовує поточний персонаж, зазвичай відкриваючи paperdoll.
- [UO.UseSkill](UO-Commands-31#entry-api-uo-useskill) — Просить сервер застосувати навичку за назвою.
- [UO.UseType](UO-Commands-31#entry-api-uo-usetype) — Знаходить один предмет потрібного graphic/type та застосовує його.
- [UO.UseVirtue](UO-Commands-31#entry-api-uo-usevirtue) — Запитує застосування чесноти.
- [UO.UseWorldObject](UO-Commands-31#entry-api-uo-useworldobject) — Дозволяє serialOrName через GetObject і викликає UseObject. Рядкове ім'я - аліас об'єкта, не ім'я graphic/type.

<a name="uo-letter-v"></a>

## V

- [UO.VendorMenu](UO-Commands-31#entry-api-uo-vendormenu) — Використовує продавця або реєструє постійне menu hook.
- [UO.Version](UO-Commands-31#entry-api-uo-version) — Друкує назву та версію runtime продукту.
- [UO.ViewRange](UO-Commands-31#entry-api-uo-viewrange) — Без параметрів читає; один параметр змінює — запитана дальність видимості.

<a name="uo-letter-w"></a>

## W

- [UO.Wait](API-UO-Wait) — Зупиняє поточний скрипт на задану кількість мілісекунд. Корисно між повторними перевірками стану, щоб скрипт не крутив безперервний цикл.
- [UO.WaitForClientTargetResponse](UO-Commands-31#entry-api-uo-waitforclienttargetresponse) — Чекає на завершення локального вибору ClientRequestObjectTarget/ClientRequestTileTarget.
- [UO.WaitForTarget](API-UO-WaitForTarget) — Чекає на появу активного курсора мети в межах тайм-ауту.
- [UO.WaitGump](API-UO-WaitGump) — Реєструє послідовність одноразових відповідей кнопки. Скрипт продовжує роботу одразу; відсутність вікна не викликає 30-секундну затримку.
- [UO.WaitGumpCheck](UO-Commands-31#entry-api-uo-waitgumpcheck) — Змінює до трьох полів checkbox у поточного gump.
- [UO.WaitGumpEntry](UO-Commands-31#entry-api-uo-waitgumpentry) — Змінює до трьох полів текстовогоцентру у поточного gump.
- [UO.Waiting](UO-Commands-32#entry-api-uo-waiting) — Перевіряє, чи залишилися підготовлені відповіді у черзі target.
- [UO.WaitingForJournalText](API-UO-WaitingForJournalText) — Очікує текст із додатковими режимами порівняння та необов'язковим запуском навички/предмету.
- [UO.WaitingForMenu](API-UO-WaitingForMenu) — Обмежено чекає необхідну кількість появи server menu.
- [UO.WaitingMenu](UO-Commands-32#entry-api-uo-waitingmenu) — Читає _world.ServerMenus.Snapshot().Length != 0.
- [UO.WaitJournalLine](UO-Commands-31#entry-api-uo-waitjournalline) — Очікує відповідне повідомлення у локальному журналі.
- [UO.WaitJournalLineSystem](UO-Commands-31#entry-api-uo-waitjournallinesystem) — Очікує відповідне повідомлення з ім'ям автора System.
- [UO.WaitMenu](UO-Commands-31#entry-api-uo-waitmenu) — Кожна пара заголовок/пункт додає одне одноразове правило; форми з 2/4/6 аргументами створюють відповідно 1/2/3 правила.
- [UO.WaitTarget](UO-Commands-31#entry-api-uo-waittarget) — Ставить serial у чергу наступного target-запиту, або вибирає мету по фільтрам.
- [UO.WaitTargetGround](UO-Commands-31#entry-api-uo-waittargetground) — Шукає річ graphic/hue та ставить його у чергу наступної мети.
- [UO.WaitTargetLast](UO-Commands-31#entry-api-uo-waittargetlast) — Готує відповідь на наступний серверний приціл через аліас lasttarget.
- [UO.WaitTargetObject](UO-Commands-32#entry-api-uo-waittargetobject) — Готує одну чи дві послідовні відповіді serial на серверні приціли.
- [UO.WaitTargetObjectType](UO-Commands-32#entry-api-uo-waittargetobjecttype) — Готує дві послідовні цілі: заданий об'єкт та знайдений предмет землі.
- [UO.WaitTargetSelf](UO-Commands-32#entry-api-uo-waittargetself) — Готує відповідь на наступний серверний приціл через аліас self.
- [UO.WaitTargetTile](UO-Commands-32#entry-api-uo-waittargettile) — Готує координатну ціль із необов'язковою графікою тайлу.
- [UO.WaitTargetType](UO-Commands-32#entry-api-uo-waittargettype) — Шукає річ graphic/hue та ставить його у чергу наступної мети.
- [UO.WaitTargetXYZ](UO-Commands-32#entry-api-uo-waittargetxyz) — Готує координатну мету з graphic = 0 для наступного серверного прицілу.
- [UO.WaitTextEntry](UO-Commands-32#entry-api-uo-waittextentry) — Намагається записати текст у textentry поточного gump.
- [UO.WarMode](UO-Commands-32#entry-api-uo-warmode) — Читає чи запитує бойовий режим персонажа.
- [UO.WarTargetID](API-UO-WarTargetID) — Читає serial останньої мети атаки.
- [UO.WearItem](UO-Commands-32#entry-api-uo-wearitem) — Вдягає обраний предмет на числовий шар свого персонажа.
- [UO.Weight](UO-Commands-32#entry-api-uo-weight) — Читає лічильник статусу свого персонажа: поточна вага у stones.
- [UO.WorldNum](UO-Commands-32#entry-api-uo-worldnum) — Читає номер поточної картки із моделі клієнта.

<a name="uo-letter-x"></a>

## X

- [UO.X](UO-Commands-32#entry-api-uo-x) — Читає координату X із моделі клієнта.

<a name="uo-letter-y"></a>

## Y

- [UO.Y](UO-Commands-32#entry-api-uo-y) — Читає координату Y із моделі клієнта.

<a name="uo-letter-z"></a>

## Z

- [UO.Z](UO-Commands-32#entry-api-uo-z) — Читає висоту Z із моделі клієнта.

<!-- GAMEPLAY-API -->

## Стан виконання та ігрові налаштування

[Стан виконання та ігрові налаштування](Script-Gameplay-Settings)
