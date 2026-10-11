[Українська](Runtime-API-24-Persistent-State) · [Русский](RU-Runtime-API-24-Persistent-State) · [English](EN-Runtime-API-24-Persistent-State) · [Deutsch](DE-Runtime-API-24-Persistent-State) · [Français](FR-Runtime-API-24-Persistent-State) · [Italiano](IT-Runtime-API-24-Persistent-State) · [Español](ES-Runtime-API-24-Persistent-State) · [繁體中文](ZH-TW-Runtime-API-24-Persistent-State) · [日本語](JA-Runtime-API-24-Persistent-State) · [한국어](KO-Runtime-API-24-Persistent-State)

# Runtime API — Постійний стан

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-adddir"></a>
### [UO.AddDir](API-UO-AddDir)

[Рух](UO-Topic-movement)

Додає надіслані значення до однойменного списку сумісності поточного runtime. Елементи серіалізуються через |; це зміна локального списку, а чи не самостійне ігрове действие.

<a id="api-uo-addfigure"></a>
### [UO.AddFigure](API-UO-AddFigure)

[Client UI](UO-Topic-client-ui)

Creates a persistent client-side overlay entry used by the actual ClassicUO `WorldMapGump`. The map renders line, ellipse, rectangle, direction-arrow and text figure kinds. World-coordinate figures follow the current map transform/zoom; screen-coordinate figures are relative to the map gump. The returned ID is used by `UpdateFigure` and `RemoveFigure`.

<a id="api-uo-addgate"></a>
### [UO.AddGate](API-UO-AddGate)

[Магія](UO-Topic-magic)

Команда служить для додавання заряду гейту до стандартного рунбука Object.

<a id="api-uo-alarm"></a>
### [UO.Alarm](API-UO-Alarm)

[Sound & Visual Environment](UO-Topic-sound-visual-environment)

Друкує слово Alarm у локальний системний журнал ClassicUO. Використовуйте як замітку про умову в скрипті.

<a id="api-uo-alwaysrun"></a>
### [UO.AlwaysRun](API-UO-AlwaysRun)

[Рух](UO-Topic-movement)

Змінює стан галочки в настройках клієнта Always Run (якщо клієнт підтримує цю опцію).

<a id="api-uo-apinameexists"></a>
### [UO.ApiNameExists](API-UO-ApiNameExists)

[Діагностика та самоаналіз](UO-Topic-diagnostics-introspection)

Повертає 1, якщо вказане ім'я команди, що викликається, зареєстроване в runtime, інакше 0. Для перевірки кількості аргументів використовуйте ApiSignatureExists, для значень без дзвінка — ApiParameterExists.

<a id="api-uo-apiparameterexists"></a>
### [UO.ApiParameterExists](API-UO-ApiParameterExists)

[Діагностика та самоаналіз](UO-Topic-diagnostics-introspection)

Перевіряє зареєстроване runtime-значення чи іменований об'єкт. Повертає 1 або 0. Порожнє ім'я дає 0; перевіряються варіанти з UO. та без префікса.

<a id="api-uo-apisignatureexists"></a>
### [UO.ApiSignatureExists](API-UO-ApiSignatureExists)

[Діагностика та самоаналіз](UO-Topic-diagnostics-introspection)

Повертає 1, якщо існує реєстрація вказаного імені із заданим числом аргументів. Це перевірка імені та арності, а не підтвердження типів значень чи доступності ігрового об'єкта.

<a id="api-uo-arm"></a>
### [UO.Arm](API-UO-Arm)

[Персонаж](UO-Topic-character)

Знімає всю зброю, потім озброюється набором my_name, заздалегідь запам'ятованим командою SetArm.

<a id="api-uo-autobuy"></a>
### [UO.AutoBuy](API-UO-AutoBuy)

[Магазини та продавці](UO-Topic-shops-vendors)

Встановлює автоматичний хук для покупки у вендорів.

<a id="api-uo-autobuyex"></a>
### [UO.AutoBuyEx](API-UO-AutoBuyEx)

[Магазини та продавці](UO-Topic-shops-vendors)

Розширена версія AutoBuy з додатковою фільтрацією за ціною та ім'ям предмета.

<a id="api-uo-autosell"></a>
### [UO.AutoSell](API-UO-AutoSell)

[Магазини та продавці](UO-Topic-shops-vendors)

Встановлює автоматичний хук для продажу вендорів.

<a id="api-uo-bandageself"></a>
### [UO.BandageSelf](API-UO-BandageSelf)

[Бій](UO-Topic-combat)

Намагається використати бинти на поточному персонажі.

<a id="api-uo-booksetheader"></a>
### [UO.BookSetHeader](API-UO-BookSetHeader)

[Книги](UO-Topic-books)

Finds the currently open `ModernBookGump`, verifies that it is editable, updates the visible title/author controls and sends `Send_BookHeaderChanged` (or the old-protocol header packet when required by the client version).

<a id="api-uo-bow"></a>
### [UO.Bow](API-UO-Bow)

[Мова та чат](UO-Topic-speech-chat)

Виконує жест «уклін» – персонаж кланяється.

<a id="api-uo-boxhack"></a>
### [UO.BoxHack](API-UO-BoxHack)

[Перетворення та сумісність](UO-Topic-conversion-compatibility)

Застаріла команда виправлення іншого клієнта. У ClassicUO тільки друкує повідомлення, що такий патч не потрібний. Не змінює рух, мовлення чи контейнери.

<a id="api-uo-buy"></a>
### [UO.Buy](API-UO-Buy)

[Магазини та продавці](UO-Topic-shops-vendors)

До імені вендора name дописує ключове слово покупки з файлу injection.ini (зазвичай це buy) і вимовляє цю фразу, після чого купує в меню покупки, яке покаже вендор, речі згідно зі списком List.

<a id="api-uo-canchangename"></a>
### [UO.CanChangeName](API-UO-CanChangeName)

[Персонажі та істоти](UO-Topic-mobiles)

Повертає покажчик можливість зміни імені зазначеного персонажа.

<a id="api-uo-checklag"></a>
### [UO.CheckLag](API-UO-CheckLag)

[Клієнт і підключення](UO-Topic-client-connection)

Sends a tokenized 0x73 ping packet and waits for the matching server echo up to timeoutMS. It does not substitute IsOnline() for a network round trip.

<a id="api-uo-checklos"></a>
### [UO.CheckLOS](API-UO-CheckLOS)

[Світ і геометрія](UO-Topic-world-geometry)

Позитивний результат вимагає досягнення кінцевої точки. Перевищення ліміту обходу та неприпустимі координати не вважаються успіхом.

<a id="api-uo-circletrans"></a>
### [UO.CircleTrans](API-UO-CircleTrans)

[Client UI](UO-Topic-client-ui)

Змінює стан галочки в настройках клієнта Transparency Circle.

<a id="api-uo-clearfigures"></a>
### [UO.ClearFigures](API-UO-ClearFigures)

[Client UI](UO-Topic-client-ui)

Clears every client-side map figure created through the C# `AddFigure` API. Normal World Map marker files/user markers are not affected.

<a id="api-uo-clearinfowindow"></a>
### [UO.ClearInfoWindow](API-UO-ClearInfoWindow)

[Client UI](UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-closeuo"></a>
### [UO.CloseUO](API-UO-CloseUO)

[Клієнт і підключення](UO-Topic-client-connection)

Закрити вікно клієнта Ultima Online.

<a id="api-uo-concolor"></a>
### [UO.ConColor](API-UO-ConColor)

[Client UI](UO-Topic-client-ui)

Змінює колір тексту, який пише Injection у консолі.

<a id="api-uo-connect"></a>
### [UO.Connect](API-UO-Connect)

[Клієнт і підключення](UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-consoleentryreply"></a>
### [UO.ConsoleEntryReply](API-UO-ConsoleEntryReply)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-consoleentryunicodereply"></a>
### [UO.ConsoleEntryUnicodeReply](API-UO-ConsoleEntryUnicodeReply)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-convertintegertoflags"></a>
### [UO.ConvertIntegerToFlags](API-UO-ConvertIntegerToFlags)

[Світ і геометрія](UO-Topic-world-geometry)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-disarm"></a>
### [UO.Disarm](API-UO-Disarm)

[Персонаж](UO-Topic-character)

Знімає предмети з обох рук (правої та лівої) у рюкзак персонажа.

<a id="api-uo-disconnect"></a>
### [UO.Disconnect](API-UO-Disconnect)

[Клієнт і підключення](UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-dismount"></a>
### [UO.Dismount](API-UO-Dismount)

[Персонаж](UO-Topic-character)

Злізти з коня, причому в бекпак покласти "сідло" - об'єкт пов'язаний з конем, див.

<a id="api-uo-dist"></a>
### [UO.Dist](API-UO-Dist)

[Світ і геометрія](UO-Topic-world-geometry)

Повертає відстань у тайлах між двома точками ( X1 , Y1 ) та ( X2 , Y2 ).

<a id="api-uo-drag"></a>
### [UO.Drag](API-UO-Drag)

[Предмети](UO-Topic-items)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dump"></a>
### [UO.Dump](API-UO-Dump)

[Діагностика та самоаналіз](UO-Topic-diagnostics-introspection)

Записує всі речі, відомі у світі в лог-файл, із зазначенням основних параметрів.

<a id="api-uo-dye"></a>
### [UO.Dye](API-UO-Dye)

[Предмети](UO-Topic-items)

Стара команда підтримується для сумісності.

<a id="api-uo-emoteaction"></a>
### [UO.EmoteAction](API-UO-EmoteAction)

[Мова та чат](UO-Topic-speech-chat)

Передає рядкове ім'я анімації/дії в GameActions.EmoteAction. Це дія персонажа, а не друк звичайного тексту до журналу.

<a id="api-uo-euo2id"></a>
### [UO.EUO2ID](API-UO-EUO2ID)

[Перетворення та сумісність](UO-Topic-conversion-compatibility)

Декодує літерний запис EasyUO у числовий ідентифікатор. Обидві команди використовують DecodeEasyUoId; результат - int, а не hex-рядок.

<a id="api-uo-euo2inj"></a>
### [UO.EUO2Inj](API-UO-EUO2Inj)

[Перетворення та сумісність](UO-Topic-conversion-compatibility)

Перетворює літерний запис serial EasyUO (основа 26, A=0) в hex-рядок Injection. Літери нечутливі до регістру; небуквенні символи пропускаються. Зворотна функція - Inj2EUO.

<a id="api-uo-exists"></a>
### [UO.Exists](API-UO-Exists)

[Предмети](UO-Topic-items)

Перевіряє, чи є serial у завантаженому світі клієнта: 1 — об'єкт знайдений, 0 — ні. Рядкове навантаження спочатку дозволяє ім'я об'єкта. Відсутність клієнтського світу не доводить видалення на сервері.

<a id="api-uo-extendedinfo"></a>
### [UO.ExtendedInfo](API-UO-ExtendedInfo)

[Діагностика та самоаналіз](UO-Topic-diagnostics-introspection)

Повертає розширену інформацію про персонажа у вигляді запису TExtendedInfo.

<a id="api-uo-fillinfowindow"></a>
### [UO.FillInfoWindow](API-UO-FillInfoWindow)

[Client UI](UO-Topic-client-ui)

Writes to the Info Window through the client text-information route. It does not merely emit a normal in-game/system chat message.

<a id="api-uo-fillnewwindow"></a>
### [UO.FillNewWindow](API-UO-FillNewWindow)

[Client UI](UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-filterspeech"></a>
### [UO.FilterSpeech](API-UO-FilterSpeech)

[Мова та чат](UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-filterweather"></a>
### [UO.FilterWeather](API-UO-FilterWeather)

[Sound & Visual Environment](UO-Topic-sound-visual-environment)

Вмикає/вимикає дозвіл на зміну погоди.

<a id="api-uo-fixtalk"></a>
### [UO.FixTalk](API-UO-FixTalk)

[Мова та чат](UO-Topic-speech-chat)

Застаріла команда виправлення іншого клієнта. У ClassicUO тільки друкує повідомлення, що такий патч не потрібний. Не змінює рух, мовлення чи контейнери.

<a id="api-uo-flying"></a>
### [UO.Flying](API-UO-Flying)

[Персонаж](UO-Topic-character)

Читає зареєстроване значення поточного стану персонажа/клієнта чи runtime. Тип вказаний у сигнатурі; для запису використовуйте відповідний Set-метод, якщо він зареєстрований.

<a id="api-uo-fontcolor"></a>
### [UO.FontColor](API-UO-FontColor)

[Client UI](UO-Topic-client-ui)

Встановлює колір мови вашого персонажа.

<a id="api-uo-forget"></a>
### [UO.Forget](API-UO-Forget)

[Предмети](UO-Topic-items)

Видаляє об'єкт із пам'яті Injection.

<a id="api-uo-foundedparamid"></a>
### [UO.FoundedParamId](API-UO-FoundedParamId)

[Journal](UO-Topic-journal)

Compatibility alias for the pattern-selection state used by journal searches. For `'first|second|third'`, matching `second` sets `FoundedParamId()` to `1`. It no longer exposes the internal ClassicUO journal text/message type.

<a id="api-uo-frozen"></a>
### [UO.Frozen](API-UO-Frozen)

[Персонаж](UO-Topic-character)

Читає зареєстроване значення поточного стану персонажа/клієнта чи runtime. Тип вказаний у сигнатурі; для запису використовуйте відповідний Set-метод, якщо він зареєстрований.

<a id="api-uo-funrunning"></a>
### [UO.FunRunning](API-UO-FunRunning)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Повертає 1, якщо процедура знайдена менеджером C# і зараз виконується, інакше 0. Аргумент – ім'я процедури.

<a id="api-uo-gameserveripstring"></a>
### [UO.GameServerIPString](API-UO-GameServerIPString)

[Клієнт і підключення](UO-Topic-client-connection)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getaltname"></a>
### [UO.GetAltName](API-UO-GetAltName)

[Предмети](UO-Topic-items)

Повертає "альтернативне ім'я" об'єкта з ObjID.

<a id="api-uo-getautobuydelay"></a>
### [UO.GetAutoBuyDelay](API-UO-GetAutoBuyDelay)

[Магазини та продавці](UO-Topic-shops-vendors)

Повертає затримку (у мілісекундах), що застосовується після кожної операції авто-купівлі через AutoBuy або AutoBuyEx .

<a id="api-uo-getautoselldelay"></a>
### [UO.GetAutoSellDelay](API-UO-GetAutoSellDelay)

[Магазини та продавці](UO-Topic-shops-vendors)

Повертає затримку (у мілісекундах), що застосовується після кожної операції авто-продажу через AutoSell .

<a id="api-uo-getbuffbarinfo"></a>
### [UO.GetBuffBarInfo](API-UO-GetBuffBarInfo)

[Посилення та ефекти](UO-Topic-buffs-effects)

Повертає список активних баффів та дебаффів персонажа.

<a id="api-uo-getcliloc"></a>
### [UO.GetCliloc](API-UO-GetCliloc)

[Локалізація](UO-Topic-localization)

Повертає текст тултипа об'єкта з ObjID у вигляді готового рядка.

<a id="api-uo-getclilocbyid"></a>
### [UO.GetClilocByID](API-UO-GetClilocByID)

[Локалізація](UO-Topic-localization)

Повертає локалізований cliloc-рядок за вказаним ClilocID .

<a id="api-uo-getcolor"></a>
### [UO.GetColor](API-UO-GetColor)

[Предмети](UO-Topic-items)

Повертає колір (hue) об'єкта з ObjID.

<a id="api-uo-getcontent"></a>
### [UO.GetContent](API-UO-GetContent)

[Контейнери](UO-Topic-containers)

Повертає вміст контейнера з ID у вигляді масиву записів TContentItemData .

<a id="api-uo-getdex"></a>
### [UO.GetDex](API-UO-GetDex)

[Персонаж](UO-Topic-character)

Reads Dexterity from `PlayerMobile`. `UO.GetDex()` is equivalent to reading the active player's value. `UO.GetDex(self)` reads the same value.

<a id="api-uo-getdir"></a>
### [UO.GetDir](API-UO-GetDir)

[Рух](UO-Topic-movement)

Повертає параметр об'єкта (за замовчуванням - персонажа гравця) - напрямок, від 0 до 7

<a id="api-uo-geteasyuo"></a>
### [UO.GetEasyUO](API-UO-GetEasyUO)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Повертає значення глобальної змінної EasyUO за її індексом num.

<a id="api-uo-getflags"></a>
### [UO.GetFlags](API-UO-GetFlags)

[Предмети](UO-Topic-items)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getflying"></a>
### [UO.GetFlying](API-UO-GetFlying)

[Персонаж](UO-Topic-character)

Читає зареєстроване значення поточного стану персонажа/клієнта чи runtime. Тип вказаний у сигнатурі; для запису використовуйте відповідний Set-метод, якщо він зареєстрований.

<a id="api-uo-getfrozen"></a>
### [UO.GetFrozen](API-UO-GetFrozen)

[Персонаж](UO-Topic-character)

Читає зареєстроване значення поточного стану персонажа/клієнта чи runtime. Тип вказаний у сигнатурі; для запису використовуйте відповідний Set-метод, якщо він зареєстрований.

<a id="api-uo-getgraphic"></a>
### [UO.GetGraphic](API-UO-GetGraphic)

[Предмети](UO-Topic-items)

Повертає параметр об'єкта (за замовчуванням – персонажа гравця) – тип об'єкта

<a id="api-uo-getinfo"></a>
### [UO.GetInfo](API-UO-GetInfo)

[Діагностика та самоаналіз](UO-Topic-diagnostics-introspection)

У поточній реалізації приймає точний рядок "character" та повертає ім'я свого персонажа. Для будь-якого іншого значення повертає рядок "UNKNOWN". Це не команда вікна Info та не універсальний запит довільної властивості.

<a id="api-uo-getint"></a>
### [UO.GetInt](API-UO-GetInt)

[Персонаж](UO-Topic-character)

Reads Intelligence from `PlayerMobile`. `UO.GetInt()` is equivalent to reading the active player's value. `UO.GetInt(self)` reads the same value.

<a id="api-uo-getlocked"></a>
### [UO.GetLocked](API-UO-GetLocked)

[Предмети](UO-Topic-items)

Читає прапор паралічу завантаженого персонажа: 1 — IsParalyzed встановлений, інакше 0. Не перевіряє замок скрині чи дверей.

<a id="api-uo-getmapcell"></a>
### [UO.GetMapCell](API-UO-GetMapCell)

[Світ і геометрія](UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-getmobile"></a>
### [UO.GetMobile](API-UO-GetMobile)

[Персонажі та істоти](UO-Topic-mobiles)

Повертає детальні дані про мобайл з ID у вигляді запису TMobileData.

<a id="api-uo-getmobiles"></a>
### [UO.GetMobiles](API-UO-GetMobiles)

[Персонажі та істоти](UO-Topic-mobiles)

Перераховує лише завантажені World.Mobiles; звичайні предметні об’єкти виключаються. Додаткові фільтри та найближче впорядкування застосовуються спільним ядром пошуку.

<a id="api-uo-getname"></a>
### [UO.GetName](API-UO-GetName)

[Предмети](UO-Topic-items)

Повертає ім'я об'єкта з ObjID.

<a id="api-uo-getparalisa"></a>
### [UO.GetParalisa](API-UO-GetParalisa)

[Персонаж](UO-Topic-character)

Читає зареєстроване значення поточного стану персонажа/клієнта чи runtime. Тип вказаний у сигнатурі; для запису використовуйте відповідний Set-метод, якщо він зареєстрований.

<a id="api-uo-getparalysed"></a>
### [UO.GetParalysed](API-UO-GetParalysed)

[Персонаж](UO-Topic-character)

Читає зареєстроване значення поточного стану персонажа/клієнта чи runtime. Тип вказаний у сигнатурі; для запису використовуйте відповідний Set-метод, якщо він зареєстрований.

<a id="api-uo-getparalyzed"></a>
### [UO.GetParalyzed](API-UO-GetParalyzed)

[Персонаж](UO-Topic-character)

Читає зареєстроване значення поточного стану персонажа/клієнта чи runtime. Тип вказаний у сигнатурі; для запису використовуйте відповідний Set-метод, якщо він зареєстрований.

<a id="api-uo-getparent"></a>
### [UO.GetParent](API-UO-GetParent)

[Контейнери](UO-Topic-containers)

Повертає ID батьківського контейнера об'єкта з ObjID.

<a id="api-uo-getprice"></a>
### [UO.GetPrice](API-UO-GetPrice)

[Магазини та продавці](UO-Topic-shops-vendors)

Повертає ціну об'єкта з ObjID.

<a id="api-uo-getquantity"></a>
### [UO.GetQuantity](API-UO-GetQuantity)

[Предмети](UO-Topic-items)

Повертає розмір стека (кількість) об'єкта з ObjID.

<a id="api-uo-getquestarrow"></a>
### [UO.GetQuestArrow](API-UO-GetQuestArrow)

[Завдання та чесноти](UO-Topic-quests-virtues)

Returns the quest-arrow state directly as [exists, x, y]. This is the C# adaptation of the historical Pascal var/out point.

<a id="api-uo-getresist"></a>
### [UO.GetResist](API-UO-GetResist)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getrun"></a>
### [UO.GetRun](API-UO-GetRun)

[Рух](UO-Topic-movement)

Повертає параметр об'єкта (за замовчуванням – персонажа гравця) – чи біжить він.

<a id="api-uo-getstatlockstate"></a>
### [UO.GetStatLockState](API-UO-GetStatLockState)

[Персонаж](UO-Topic-character)

Повертає стан блокування вказаної характеристики.

<a id="api-uo-getstr"></a>
### [UO.GetStr](API-UO-GetStr)

[Персонаж](UO-Topic-character)

Reads Strength from `PlayerMobile`. `UO.GetStr()` is equivalent to reading the active player's value. `UO.GetStr(self)` reads the same value.

<a id="api-uo-getsurfacez"></a>
### [UO.GetSurfaceZ](API-UO-GetSurfaceZ)

[Світ і геометрія](UO-Topic-world-geometry)

Повертає середню висоту поверхні (Z) ландшафтних тайлів у вказаній точці карти.

<a id="api-uo-gettitle"></a>
### [UO.GetTitle](API-UO-GetTitle)

[Персонаж](UO-Topic-character)

Повертає титул (суфікс) об'єкта чи мобіла із зазначеним ObjID .

<a id="api-uo-gettooltip"></a>
### [UO.GetTooltip](API-UO-GetTooltip)

[Предмети](UO-Topic-items)

Reads the current Object Property List. If the OPL is not cached yet, C# requests it from the shard and waits up to approximately **200 ms**, polling without blocking the ClassicUO UI thread. If data arrives, the object name and property text are combined into one string.

<a id="api-uo-gettooltiprec"></a>
### [UO.GetTooltipRec](API-UO-GetTooltipRec)

[Предмети](UO-Topic-items)

If structured OPL data is not cached, requests it and waits up to approximately **120 ms** without blocking the UI thread.

<a id="api-uo-getusercodepage"></a>
### [UO.GetUserCodepage](API-UO-GetUserCodepage)

[Локалізація](UO-Topic-localization)

Повертає CodePage кодування Encoding.Default поточного .NET runtime. Це не перемикач мови клієнта та не обіцянка Windows ANSI-кодування; сучасний .NET зазвичай повертає UTF-8 (65001).

<a id="api-uo-getword"></a>
### [UO.GetWord](API-UO-GetWord)

[Файли / JSON / Дані](UO-Topic-files-json-data)

Розбиває рядок на слова та повертає слово з індексом ВІД НУЛЯ. Без delimiter використовуються символи пробілів, порожні частини видаляються. Недоступний індекс повертає пустий рядок.

<a id="api-uo-ground"></a>
### [UO.Ground](API-UO-Ground)

[Контейнери](UO-Topic-containers)

Повертає спеціальне значення, що означає землю як ціль чи місце призначення у методах роботи з предметами та пошуку.

<a id="api-uo-help"></a>
### [UO.Help](API-UO-Help)

[Діагностика та самоаналіз](UO-Topic-diagnostics-introspection)

Друкує підказку про використання UO.* та шляхи до Manual у налаштуваннях C#. Це коротка підказка, а не завантаження довідки з Інтернету.

<a id="api-uo-helprequest"></a>
### [UO.HelpRequest](API-UO-HelpRequest)

[Client UI](UO-Topic-client-ui)

Надсилає серверу запит на показ вікна допомоги (аналогічно натисканню кнопки Help в ігровому клієнті).

<a id="api-uo-hex2int"></a>
### [UO.Hex2Int](API-UO-Hex2Int)

[Перетворення та сумісність](UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-http-body"></a>
### [UO.HTTP_Body](API-UO-HTTP_Body)

[HTTP](UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-http-get"></a>
### [UO.HTTP_Get](API-UO-HTTP_Get)

[HTTP](UO-Topic-http)

Performs an HTTP GET. The one-argument form returns/uses the registered text semantics; the LStream overload writes raw response bytes to a supported C# MemoryStream/File target.

<a id="api-uo-http-header"></a>
### [UO.HTTP_Header](API-UO-HTTP_Header)

[HTTP](UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-http-post"></a>
### [UO.HTTP_Post](API-UO-HTTP_Post)

[HTTP](UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-info"></a>
### [UO.Info](API-UO-Info)

[Діагностика та самоаналіз](UO-Topic-diagnostics-introspection)

Без аргументу включає локальний приціл для вибору завантаженого предмета чи персонажа. Після вибору відкриває вікно C# Object Information та виводить інформацію до журналу. Форма Info(serial) відразу виводить текст про вказаний об'єкт у журнал і не відкриває інспектор. Якщо інтерактивний вибір недоступний, форма без аргументу використовує lasttarget. Для землі та статичних тайлів служить InfoTile.

<a id="api-uo-infocolor"></a>
### [UO.InfoColor](API-UO-InfoColor)

[Діагностика та самоаналіз](UO-Topic-diagnostics-introspection)

Виводить колір об'єкта в журнал у шістнадцятковому вигляді 0xHHHH. Без аргументу використовується lasttarget; возвращаемого значения нет.

<a id="api-uo-inj2euo"></a>
### [UO.Inj2EUO](API-UO-Inj2EUO)

[Перетворення та сумісність](UO-Topic-conversion-compatibility)

Перетворює 32-бітний serial у буквений запис з основою 26 (A=0). Serial=0 дає "A". Зворотна функція - EUO2Inj.

<a id="api-uo-inparty"></a>
### [UO.InParty](API-UO-InParty)

[Група](UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-int"></a>
### [UO.Int](API-UO-Int)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-int2hex"></a>
### [UO.Int2Hex](API-UO-Int2Hex)

[Перетворення та сумісність](UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-invitetoparty"></a>
### [UO.InviteToParty](API-UO-InviteToParty)

[Група](UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-isfemale"></a>
### [UO.IsFemale](API-UO-IsFemale)

[Персонаж](UO-Topic-character)

true, якщо для обраного персонажа або істоти встановлено прапор жіночої статі; інакше false.

<a id="api-uo-isflying"></a>
### [UO.IsFlying](API-UO-IsFlying)

[Персонаж](UO-Topic-character)

Читає зареєстроване значення поточного стану персонажа/клієнта чи runtime. Тип вказаний у сигнатурі; для запису використовуйте відповідний Set-метод, якщо він зареєстрований.

<a id="api-uo-isfrozen"></a>
### [UO.IsFrozen](API-UO-IsFrozen)

[Персонаж](UO-Topic-character)

Читає зареєстроване значення поточного стану персонажа/клієнта чи runtime. Тип вказаний у сигнатурі; для запису використовуйте відповідний Set-метод, якщо він зареєстрований.

<a id="api-uo-ishouse"></a>
### [UO.IsHouse](API-UO-IsHouse)

[Мульти та будинки](UO-Topic-multis-houses)

Повертає true , якщо вказаний об'єкт є мульти-об'єктом (будинок, корабель або інша багатотайлова структура), інакше false .

<a id="api-uo-ismovable"></a>
### [UO.IsMovable](API-UO-IsMovable)

[Предмети](UO-Topic-items)

Повертає true , якщо вказаний об'єкт переміщується, інакше false .

<a id="api-uo-isparalysed"></a>
### [UO.IsParalysed](API-UO-IsParalysed)

[Персонаж](UO-Topic-character)

Читає зареєстроване значення поточного стану персонажа/клієнта чи runtime. Тип вказаний у сигнатурі; для запису використовуйте відповідний Set-метод, якщо він зареєстрований.

<a id="api-uo-isparalyzed"></a>
### [UO.IsParalyzed](API-UO-IsParalyzed)

[Персонаж](UO-Topic-character)

true, якщо обраний персонаж або істота паралізована (заморожена); інакше false.

<a id="api-uo-isrunning"></a>
### [UO.IsRunning](API-UO-IsRunning)

[Рух](UO-Topic-movement)

true, якщо обраний персонаж чи істота зараз біжить; інакше false.

<a id="api-uo-isyellowhits"></a>
### [UO.IsYellowHits](API-UO-IsYellowHits)

[Персонаж](UO-Topic-character)

Повертає true , якщо в зазначеного мобайла жовта смуга здоров'я (вказує на невразливість або особливий статус), інакше false .

<a id="api-uo-keypress"></a>
### [UO.KeyPress](API-UO-KeyPress)

[Миша та клавіатура](UO-Topic-mouse-keyboard)

Емулює натискання клавіші за допомогою коду віртуальної клавіші Windows. Додаткові підрахунок і затримка визначають кількість повторень і затримку після кожного натискання: за замовчуванням 1 і 105 мс. Press — це псевдонім KeyPress. Введення отримує активне вікно ОС; Сама команда не активує клієнта.

<a id="api-uo-launch"></a>
### [UO.Launch](API-UO-Launch)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Запускає зовнішню програму filename з параметрами parameter

<a id="api-uo-light"></a>
### [UO.Light](API-UO-Light)

[Sound & Visual Environment](UO-Topic-sound-visual-environment)

Змінює освітлення у грі.

<a id="api-uo-lineid"></a>
### [UO.LineID](API-UO-LineID)

[Journal](UO-Topic-journal)

Повертає серійний номер (ID) того, хто говорить з останнього знайденого запису журналу.

<a id="api-uo-lineindex"></a>
### [UO.LineIndex](API-UO-LineIndex)

[Journal](UO-Topic-journal)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-linename"></a>
### [UO.LineName](API-UO-LineName)

[Journal](UO-Topic-journal)

Повертає ім'я того, хто говорить з останнього знайденого запису журналу.

<a id="api-uo-losoptions"></a>
### [UO.LOSOptions](API-UO-LOSOptions)

[Світ і геометрія](UO-Topic-world-geometry)

`LOSOptions` is no longer a state-only setting. `UO.CheckLOS(...)` consumes the current value on every check. The C# implementation evaluates the currently loaded ClassicUO map, land, static, multi and world-item tile data. Walls and impassable tiles block LOS; RunUO mode also respects `NoShoot`; POL can opt into `NoShoot` and window-through behavior with the flags above.

<a id="api-uo-mfgi"></a>
### [UO.MFGI](API-UO-MFGI)

[Пошук](UO-Topic-search)

Виводить поточний список знайдених serial через | у форматі 0xXXXXXXXX. Не запускає новий пошук.

<a id="api-uo-mobilecanberenamed"></a>
### [UO.MobileCanBeRenamed](API-UO-MobileCanBeRenamed)

[Персонажі та істоти](UO-Topic-mobiles)

Повертає true , якщо вказаний мобайл може бути перейменований (наприклад, пет або фоловер), інакше false .

<a id="api-uo-morph"></a>
### [UO.Morph](API-UO-Morph)

[Client UI](UO-Topic-client-ui)

Змінює тіло вашого персонажа на вказаний тип.

<a id="api-uo-msg"></a>
### [UO.Msg](API-UO-Msg)

[Мова та чат](UO-Topic-speech-chat)

Виводить текст на сервер.

<a id="api-uo-opendoor"></a>
### [UO.OpenDoor](API-UO-OpenDoor)

[Рух](UO-Topic-movement)

Надсилає серверу запит на відкриття дверей перед персонажем.

<a id="api-uo-paralyzed"></a>
### [UO.Paralyzed](API-UO-Paralyzed)

[Персонаж](UO-Topic-character)

Повертає true, якщо власний персонаж в даний момент паралізований (заморожений), інакше false.

<a id="api-uo-partyacceptinvite"></a>
### [UO.PartyAcceptInvite](API-UO-PartyAcceptInvite)

[Група](UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partycanlootme"></a>
### [UO.PartyCanLootMe](API-UO-PartyCanLootMe)

[Група](UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partydeclineinvite"></a>
### [UO.PartyDeclineInvite](API-UO-PartyDeclineInvite)

[Група](UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partyleave"></a>
### [UO.PartyLeave](API-UO-PartyLeave)

[Група](UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-picking"></a>
### [UO.Picking](API-UO-Picking)

[Предмети](UO-Topic-items)

Повертає 1, якщо курсор клієнта утримує піднятий предмет, інакше 0. Це стан операції перенесення, не стан target.

<a id="api-uo-playwav"></a>
### [UO.PlayWav](API-UO-PlayWav)

[Sound & Visual Environment](UO-Topic-sound-visual-environment)

Відтворює WAV-файл асинхронно.

<a id="api-uo-predictedx"></a>
### [UO.PredictedX](API-UO-PredictedX)

[Рух](UO-Topic-movement)

Повертає прогнозовану координату X персонажа на основі поточної траєкторії руху.

<a id="api-uo-predictedy"></a>
### [UO.PredictedY](API-UO-PredictedY)

[Рух](UO-Topic-movement)

Повертає прогнозовану координату Y персонажа на основі поточної траєкторії руху.

<a id="api-uo-predictedz"></a>
### [UO.PredictedZ](API-UO-PredictedZ)

[Рух](UO-Topic-movement)

Повертає передбачену координату Z (висота) персонажа на основі поточної траєкторії руху.

<a id="api-uo-press"></a>
### [UO.Press](API-UO-Press)

[Миша та клавіатура](UO-Topic-mouse-keyboard)

Емулює натискання клавіші за допомогою коду віртуальної клавіші Windows. Додаткові підрахунок і затримка визначають кількість повторень і затримку після кожного натискання: за замовчуванням 1 і 105 мс. Press — це псевдонім KeyPress. Введення отримує активне вікно ОС; Сама команда не активує клієнта.

<a id="api-uo-proxyip"></a>
### [UO.ProxyIP](API-UO-ProxyIP)

[Проксі](UO-Topic-proxy)

Reports proxy state only. It deliberately does **not** return the game-server IP as a fake proxy address.

<a id="api-uo-proxyport"></a>
### [UO.ProxyPort](API-UO-ProxyPort)

[Проксі](UO-Topic-proxy)

Reports proxy state only and does not mirror the game-server port.

<a id="api-uo-questrequest"></a>
### [UO.QuestRequest](API-UO-QuestRequest)

[Завдання та чесноти](UO-Topic-quests-virtues)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-random"></a>
### [UO.Random](API-UO-Random)

[Файли / JSON / Дані](UO-Topic-files-json-data)

Повертає випадкове ціле число в діапазоні 0..maxnumber

<a id="api-uo-rename"></a>
### [UO.Rename](API-UO-Rename)

[Персонажі та істоти](UO-Topic-mobiles)

Надсилає запит перейменування персонажа mobile на newName. Сервер решает, разрешено ли переименование. Команда ничего не возвращает.

<a id="api-uo-renamemobile"></a>
### [UO.RenameMobile](API-UO-RenameMobile)

[Персонажі та істоти](UO-Topic-mobiles)

Надсилає серверу запит на перейменування вказаного мобайла.

<a id="api-uo-requeststats"></a>
### [UO.RequestStats](API-UO-RequestStats)

[Персонаж](UO-Topic-character)

Надсилає серверу пакет запиту статусу для цього мобайла.

<a id="api-uo-resend"></a>
### [UO.Resend](API-UO-Resend)

[Клієнт і підключення](UO-Topic-client-connection)

Оновлює як мінімум точні координати персонажа, а на багатьох шардах так само навколишні предмети.

<a id="api-uo-salute"></a>
### [UO.Salute](API-UO-Salute)

[Мова та чат](UO-Topic-speech-chat)

Виконує анімацію салюту (емоцію) персонажем.

<a id="api-uo-scanint"></a>
### [UO.ScanInt](API-UO-ScanInt)

[Перетворення та сумісність](UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-set"></a>
### [UO.Set](API-UO-Set)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

У цій реалізації змінює лише три іменовані настройки: finddistance (відстань пошуку), grabdelay (затримка перенесення в мс), equipfordress (режим екіпірування при Dress). Імена порівнюються без урахування регістру. Числове та рядкове навантаження використовують один шлях; рядок підтримує 0x/0X, неправильне число перетворюється на 0. Невідоме ім'я не змінює налаштування та не викликає помилки. Це не універсальний setter всіх 310 runtime значень.

<a id="api-uo-setarextparams"></a>
### [UO.SetARExtParams](API-UO-SetARExtParams)

[Персонаж](UO-Topic-character)

The values are no longer stored as inert runtime-only strings. C# passes them into the actual ClassicUO reconnect selection pipeline:

<a id="api-uo-setarm"></a>
### [UO.SetArm](API-UO-SetArm)

[Персонаж](UO-Topic-character)

Запам'ятовує одягнене на персонажі озброєння під назвою набору Name.

<a id="api-uo-setautobuydelay"></a>
### [UO.SetAutoBuyDelay](API-UO-SetAutoBuyDelay)

[Магазини та продавці](UO-Topic-shops-vendors)

Встановлює затримку (у мілісекундах) між автоматичними покупками, що запускаються AutoBuy / AutoBuyEx .

<a id="api-uo-setautoselldelay"></a>
### [UO.SetAutoSellDelay](API-UO-SetAutoSellDelay)

[Магазини та продавці](UO-Topic-shops-vendors)

Встановлює затримку (у мілісекундах) між автоматичними продажами, що запускаються AutoSell .

<a id="api-uo-setbadlocation"></a>
### [UO.SetBadLocation](API-UO-SetBadLocation)

[Пошук](UO-Topic-search)

Позначає тайл карти як непрохідний системи пошуку шляху.

<a id="api-uo-setcatchbag"></a>
### [UO.SetCatchBag](API-UO-SetCatchBag)

[Контейнери](UO-Topic-containers)

Призначає контейнер як «catch bag» — всі предмети, одержувані персонажем (видобуток, обмін тощо), автоматично переміщуються у контейнер.

<a id="api-uo-setdefault"></a>
### [UO.SetDefault](API-UO-SetDefault)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Команда використовується для встановлення руни за замовчуванням у стандартному рунбуку.

<a id="api-uo-seteasyuo"></a>
### [UO.SetEasyUO](API-UO-SetEasyUO)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Записує значення до загального реєстру EasyUO (лише Windows).

<a id="api-uo-setevent"></a>
### [UO.SetEvent](API-UO-SetEvent)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Registers or removes a legacy C# event handler. Registration captures the current state and does **not** execute the handler immediately. Supported live events are `SeeNewPlayer`, `Death`, `ChangeHitPoints`, `ChangeMana`, and `ChangeStamina`; they are evaluated while the script yields through `UO.Wait`. `repeat=false/0` is one-shot and is automatically disabled after the first matching transition; `repeat=true/1` remains armed. For historical compatibility, a non-numeric third argument such as `'exec OnChange'` is treated as the handler name and enables repeating mode.

<a id="api-uo-seteventproc"></a>
### [UO.SetEventProc](API-UO-SetEventProc)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Registers a repeating handler through the same live-state event engine as `UO.SetEvent`. `Procname=''` unregisters the event. Registration does not execute the handler immediately; the handler is evaluated on subsequent `UO.Wait` yields when the documented event transition occurs.

<a id="api-uo-setrec"></a>
### [UO.SetRec](API-UO-SetRec)

[Запис / Відтворення](UO-Topic-record-playback)

`UO.SetRec()` is the one-shot recorder. It clears the previous recording, arms capture, then lets the next compatible legacy `UO.*` command execute normally while storing the command name together with its typed arguments. The recorder disarms immediately after that one capture; `UO.UseRec()` replays the saved action.

<a id="api-uo-setseason"></a>
### [UO.SetSeason](API-UO-SetSeason)

[Sound & Visual Environment](UO-Topic-sound-visual-environment)

Встановлює сезон згідно season_num: 0 - за замовчуванням (поточний) 1 - весна 2 - літо 3 - fall (осінь) 4 - зима 5 - desolation (посуха)

<a id="api-uo-setshowz"></a>
### [UO.SetShowZ](API-UO-SetShowZ)

[Client UI](UO-Topic-client-ui)

Зберігає локальний прапор showZ (0/1). У цей прапор не підключено до малювання: команда сама не включає відображення висоти. Не слід описувати її як діючий перемикач UI.

<a id="api-uo-setsilentmode"></a>
### [UO.SetSilentMode](API-UO-SetSilentMode)

[Client UI](UO-Topic-client-ui)

Controls automatic diagnostic output to the Info Window. When silent mode is disabled (`false`), Gump description/query helpers may both return their data and mirror the lines into the Info Window. When silent mode is enabled (`true`), those helpers return data without automatic Info Window output.

<a id="api-uo-setstatlockstate"></a>
### [UO.SetStatLockState](API-UO-SetStatLockState)

[Персонаж](UO-Topic-character)

Надсилає серверу запит на зміну стану блокування характеристики персонажа.

<a id="api-uo-setstatstate"></a>
### [UO.SetStatState](API-UO-SetStatState)

[Персонаж](UO-Topic-character)

Аліас для SetStatLockState .

<a id="api-uo-shardname"></a>
### [UO.ShardName](API-UO-ShardName)

[Клієнт і підключення](UO-Topic-client-connection)

Повертає ім'я шарда, якого персонаж зараз підключений (чи був підключений останнім).

<a id="api-uo-shutdownwindows"></a>
### [UO.ShutdownWindows](API-UO-ShutdownWindows)

[Перетворення та сумісність](UO-Topic-conversion-compatibility)

Зареєстроване сумісне ім'я, виконання якого в ClassicUO заборонено: викидає NativeSubrutineException. Windows не вимикається. Не використовуйте як робочу команду завершення системи.

<a id="api-uo-snap"></a>
### [UO.Snap](API-UO-Snap)

[Client UI](UO-Topic-client-ui)

Зберігає знімок клієнта через TakeScreenshot. Без аргументів вибираються стандартне ім'я, quality = 100 і includeUi = 1. quality обмежується 1–100; includeUi визначає включення інтерфейсу. Повертає результат клієнтської операції збереження.

<a id="api-uo-snoop"></a>
### [UO.Snoop](API-UO-Snoop)

[Навички](UO-Topic-skills)

Відкриває порожній контейнер, аналогічний Object, або показаному прицілом, якщо параметри не вказані.

<a id="api-uo-sound"></a>
### [UO.Sound](API-UO-Sound)

[Sound & Visual Environment](UO-Topic-sound-visual-environment)

Програє ігровий звук згідно з номером sndnumber.

<a id="api-uo-stealthcnt"></a>
### [UO.StealthCnt](API-UO-StealthCnt)

[Навички](UO-Topic-skills)

Повертає кількість кроків, які зробив персонаж у потайному (Stealth) режимі.

<a id="api-uo-stealthinfo"></a>
### [UO.ClientInfo](API-UO-ClientInfo)

[Діагностика та самоаналіз](UO-Topic-diagnostics-introspection)

Returns information about the actual product version and embedded ClassicUO / BadNewbie / C# IDE runtime as `[productName, productVersion, clientPath]`. The version is sourced from the current C# IDE product version instead of the old hard-coded compatibility value `1.0`.

<a id="api-uo-Convert.ToString"></a>
### UO.Str

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksanim"></a>
### [UO.TicksAnim](API-UO-TicksAnim)

[Sound & Visual Environment](UO-Topic-sound-visual-environment)

Повертає збережену мітку Timer у десятих частках секунди. У цій реалізації вона оновлюється, зокрема, за умови успішної перевірки Move(). Це не окремий лічильник кадрів анімації.

<a id="api-uo-ticksuse"></a>
### [UO.TicksUse](API-UO-TicksUse)

[Предмети](UO-Topic-items)

Повертає збережену позначку UO.Timer для застосування об'єкта. Одиниця – десята частка секунди.

<a id="api-uo-togglefly"></a>
### [UO.ToggleFly](API-UO-ToggleFly)

[Персонаж](UO-Topic-character)

Перемикає режим польоту для персонажа Гаргульї.

<a id="api-uo-unsetarm"></a>
### [UO.UnsetArm](API-UO-UnsetArm)

[Персонаж](UO-Topic-character)

Забирає з пам'яті запам'ятований набір озброєння Name.

<a id="api-uo-unsetcatchbag"></a>
### [UO.UnsetCatchBag](API-UO-UnsetCatchBag)

[Контейнери](UO-Topic-containers)

Скидає поточний "catch bag".

<a id="api-uo-usefromground"></a>
### [UO.UseFromGround](API-UO-UseFromGround)

[Предмети](UO-Topic-items)

Шукає об'єкт зазначеного типу та кольору на землі, потім використовує (double-click) його.

<a id="api-uo-useotherpaperdollscroll"></a>
### [UO.UseOtherPaperdollScroll](API-UO-UseOtherPaperdollScroll)

[Персонаж](UO-Topic-character)

Відкриває скролл статусу персонажа (Character Status, з вікна паперового дола) для вказаного мобайла.

<a id="api-uo-useproxy"></a>
### [UO.UseProxy](API-UO-UseProxy)

[Проксі](UO-Topic-proxy)

Compatibility query for proxy mode. The current ClassicUO/C# embedded runtime does not expose a separate proxy transport, so this returns `0` rather than pretending the normal game connection is a proxy.

<a id="api-uo-userec"></a>
### [UO.UseRec](API-UO-UseRec)

[Запис / Відтворення](UO-Topic-record-playback)

Replays the command and typed arguments stored by the `UO.SetRec()` recorder through the same legacy compatibility dispatcher. Replay does not consume the recording, so the same action can be executed repeatedly. If no valid recording exists, `UO.UseRec()` performs no action and reports the missing recording in a connected client.

<a id="api-uo-useselfpaperdollscroll"></a>
### [UO.UseSelfPaperdollScroll](API-UO-UseSelfPaperdollScroll)

[Персонаж](UO-Topic-character)

Відкриває скролл статусу персонажа (Character Status, вікно папердолла) для поточного персонажа.

<a id="api-uo-usevirtue"></a>
### [UO.UseVirtue](API-UO-UseVirtue)

[Завдання та чесноти](UO-Topic-quests-virtues)

Активує вказану чесноту.

<a id="api-uo-version"></a>
### [UO.Version](API-UO-Version)

[Діагностика та самоаналіз](UO-Topic-diagnostics-introspection)

Prints the real C# product version from the active ClassicUO / BadNewbie / C# IDE client. The value is sourced from the live product-version bridge and is not a hard-coded compatibility placeholder.
