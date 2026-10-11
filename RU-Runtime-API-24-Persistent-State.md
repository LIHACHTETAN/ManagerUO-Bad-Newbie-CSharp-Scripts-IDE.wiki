[Українська](Runtime-API-24-Persistent-State) · [Русский](RU-Runtime-API-24-Persistent-State) · [English](EN-Runtime-API-24-Persistent-State) · [Deutsch](DE-Runtime-API-24-Persistent-State) · [Français](FR-Runtime-API-24-Persistent-State) · [Italiano](IT-Runtime-API-24-Persistent-State) · [Español](ES-Runtime-API-24-Persistent-State) · [繁體中文](ZH-TW-Runtime-API-24-Persistent-State) · [日本語](JA-Runtime-API-24-Persistent-State) · [한국어](KO-Runtime-API-24-Persistent-State)

# Runtime API — Постоянное состояние

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-adddir"></a>
### [UO.AddDir](RU-API-UO-AddDir)

[Движение](RU-UO-Topic-movement)

Добавляет переданные значения в одноимённый список совместимости текущего runtime. Элементы сериализуются через |; это изменение локального списка, а не самостоятельное игровое действие.

<a id="api-uo-addfigure"></a>
### [UO.AddFigure](RU-API-UO-AddFigure)

[Client UI](RU-UO-Topic-client-ui)

Creates a persistent client-side overlay entry used by the actual ClassicUO `WorldMapGump`. The map renders line, ellipse, rectangle, direction-arrow and text figure kinds. World-coordinate figures follow the current map transform/zoom; screen-coordinate figures are relative to the map gump. The returned ID is used by `UpdateFigure` and `RemoveFigure`.

<a id="api-uo-addgate"></a>
### [UO.AddGate](RU-API-UO-AddGate)

[Магия](RU-UO-Topic-magic)

Команда служит для добавления заряда гейта в стандартный рунбук Object.

<a id="api-uo-alarm"></a>
### [UO.Alarm](RU-API-UO-Alarm)

[Sound & Visual Environment](RU-UO-Topic-sound-visual-environment)

Печатает слово Alarm в локальный системный журнал ClassicUO. Используйте как заметку о наступившем условии в скрипте.

<a id="api-uo-alwaysrun"></a>
### [UO.AlwaysRun](RU-API-UO-AlwaysRun)

[Движение](RU-UO-Topic-movement)

Изменяет состояние галочки в опциях клиента Always Run (если клиент поддерживает эту опцию).

<a id="api-uo-apinameexists"></a>
### [UO.ApiNameExists](RU-API-UO-ApiNameExists)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Возвращает 1, если указанное имя вызываемой команды зарегистрировано в runtime, иначе 0. Для проверки числа аргументов используйте ApiSignatureExists, для значений без вызова — ApiParameterExists.

<a id="api-uo-apiparameterexists"></a>
### [UO.ApiParameterExists](RU-API-UO-ApiParameterExists)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Проверяет зарегистрированное runtime-значение или именованный объект. Возвращает 1 или 0. Пустое имя даёт 0; проверяются варианты с UO. и без префикса.

<a id="api-uo-apisignatureexists"></a>
### [UO.ApiSignatureExists](RU-API-UO-ApiSignatureExists)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Возвращает 1, если существует регистрация указанного имени с заданным числом аргументов. Это проверка имени и арности, а не подтверждение типов значений или доступности игрового объекта.

<a id="api-uo-arm"></a>
### [UO.Arm](RU-API-UO-Arm)

[Персонаж](RU-UO-Topic-character)

Снимает всё оружие, потом вооружается набором my_name, запомненым предварительно командой SetArm.

<a id="api-uo-autobuy"></a>
### [UO.AutoBuy](RU-API-UO-AutoBuy)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Устанавливает автоматический хук для покупки у вендоров.

<a id="api-uo-autobuyex"></a>
### [UO.AutoBuyEx](RU-API-UO-AutoBuyEx)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Расширенная версия AutoBuy с дополнительной фильтрацией по цене и имени предмета.

<a id="api-uo-autosell"></a>
### [UO.AutoSell](RU-API-UO-AutoSell)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Устанавливает автоматический хук для продажи вендорам.

<a id="api-uo-bandageself"></a>
### [UO.BandageSelf](RU-API-UO-BandageSelf)

[Бой](RU-UO-Topic-combat)

Пытается использовать бинты на текущем персонаже.

<a id="api-uo-booksetheader"></a>
### [UO.BookSetHeader](RU-API-UO-BookSetHeader)

[Книги](RU-UO-Topic-books)

Finds the currently open `ModernBookGump`, verifies that it is editable, updates the visible title/author controls and sends `Send_BookHeaderChanged` (or the old-protocol header packet when required by the client version).

<a id="api-uo-bow"></a>
### [UO.Bow](RU-API-UO-Bow)

[Речь и чат](RU-UO-Topic-speech-chat)

Выполняет жест «поклон» — персонаж кланяется.

<a id="api-uo-boxhack"></a>
### [UO.BoxHack](RU-API-UO-BoxHack)

[Преобразование и совместимость](RU-UO-Topic-conversion-compatibility)

Устаревшая команда исправления другого нативного клиента. В ClassicUO только печатает сообщение, что такой патч не требуется. Не меняет движение, речь или контейнеры.

<a id="api-uo-buy"></a>
### [UO.Buy](RU-API-UO-Buy)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

К имени вендора name дописывает ключевое слово покупки из файла injection.ini (обычно это buy) и произносит эту фразу, после чего покупает в меню покупки, которое покажет вендор, вещи согласно списку list.

<a id="api-uo-canchangename"></a>
### [UO.CanChangeName](RU-API-UO-CanChangeName)

[Персонажи и существа](RU-UO-Topic-mobiles)

Возвращает указатель на возможность изменения имени указанного персонажа.

<a id="api-uo-checklag"></a>
### [UO.CheckLag](RU-API-UO-CheckLag)

[Клиент и подключение](RU-UO-Topic-client-connection)

Sends a tokenized 0x73 ping packet and waits for the matching server echo up to timeoutMS. It does not substitute IsOnline() for a network round trip.

<a id="api-uo-checklos"></a>
### [UO.CheckLOS](RU-API-UO-CheckLOS)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Положительный результат требует достижения конечной точки. Превышение лимита обхода и недопустимые координаты не считаются успехом.

<a id="api-uo-circletrans"></a>
### [UO.CircleTrans](RU-API-UO-CircleTrans)

[Client UI](RU-UO-Topic-client-ui)

Изменяет состояние галочки в опциях клиента Transparency Circle.

<a id="api-uo-clearfigures"></a>
### [UO.ClearFigures](RU-API-UO-ClearFigures)

[Client UI](RU-UO-Topic-client-ui)

Clears every client-side map figure created through the C# `AddFigure` API. Normal World Map marker files/user markers are not affected.

<a id="api-uo-clearinfowindow"></a>
### [UO.ClearInfoWindow](RU-API-UO-ClearInfoWindow)

[Client UI](RU-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-closeuo"></a>
### [UO.CloseUO](RU-API-UO-CloseUO)

[Клиент и подключение](RU-UO-Topic-client-connection)

Закрыть окно клиента Ultima Online.

<a id="api-uo-concolor"></a>
### [UO.ConColor](RU-API-UO-ConColor)

[Client UI](RU-UO-Topic-client-ui)

Меняет цвет текста, который пишет Injection в консоли.

<a id="api-uo-connect"></a>
### [UO.Connect](RU-API-UO-Connect)

[Клиент и подключение](RU-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-consoleentryreply"></a>
### [UO.ConsoleEntryReply](RU-API-UO-ConsoleEntryReply)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-consoleentryunicodereply"></a>
### [UO.ConsoleEntryUnicodeReply](RU-API-UO-ConsoleEntryUnicodeReply)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-convertintegertoflags"></a>
### [UO.ConvertIntegerToFlags](RU-API-UO-ConvertIntegerToFlags)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-disarm"></a>
### [UO.Disarm](RU-API-UO-Disarm)

[Персонаж](RU-UO-Topic-character)

Снимает предметы из обеих рук (правой и левой) в рюкзак персонажа.

<a id="api-uo-disconnect"></a>
### [UO.Disconnect](RU-API-UO-Disconnect)

[Клиент и подключение](RU-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-dismount"></a>
### [UO.Dismount](RU-API-UO-Dismount)

[Персонаж](RU-UO-Topic-character)

Слезть с коня, причём в бекпак положить "седло" - обьект связаный с лошадью, см.

<a id="api-uo-dist"></a>
### [UO.Dist](RU-API-UO-Dist)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Возвращает расстояние в тайлах между двумя точками ( X1 , Y1 ) и ( X2 , Y2 ).

<a id="api-uo-drag"></a>
### [UO.Drag](RU-API-UO-Drag)

[Предметы](RU-UO-Topic-items)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dump"></a>
### [UO.Dump](RU-API-UO-Dump)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Записывает все вещи известные в мире в лог-файл, с указанием основных параметров.

<a id="api-uo-dye"></a>
### [UO.Dye](RU-API-UO-Dye)

[Предметы](RU-UO-Topic-items)

Старая команда поддерживаемая для совместимости.

<a id="api-uo-emoteaction"></a>
### [UO.EmoteAction](RU-API-UO-EmoteAction)

[Речь и чат](RU-UO-Topic-speech-chat)

Передаёт строковое имя анимации/действия в GameActions.EmoteAction. Это действие персонажа, а не печать обычного текста в журнал.

<a id="api-uo-euo2id"></a>
### [UO.EUO2ID](RU-API-UO-EUO2ID)

[Преобразование и совместимость](RU-UO-Topic-conversion-compatibility)

Декодирует буквенную запись EasyUO в числовой идентификатор. Обе команды используют DecodeEasyUoId; результат — int, а не hex-строка.

<a id="api-uo-euo2inj"></a>
### [UO.EUO2Inj](RU-API-UO-EUO2Inj)

[Преобразование и совместимость](RU-UO-Topic-conversion-compatibility)

Преобразует буквенную запись serial EasyUO (основание 26, A=0) в hex-строку Injection. Буквы нечувствительны к регистру; небуквенные символы пропускаются. Обратная функция — Inj2EUO.

<a id="api-uo-exists"></a>
### [UO.Exists](RU-API-UO-Exists)

[Предметы](RU-UO-Topic-items)

Проверяет, присутствует ли serial в загруженном мире клиента: 1 — объект найден, 0 — нет. Строковая перегрузка сначала разрешает имя объекта. Отсутствие в клиентском мире не доказывает удаление на сервере.

<a id="api-uo-extendedinfo"></a>
### [UO.ExtendedInfo](RU-API-UO-ExtendedInfo)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Возвращает расширенную информацию о персонаже в виде записи TExtendedInfo .

<a id="api-uo-fillinfowindow"></a>
### [UO.FillInfoWindow](RU-API-UO-FillInfoWindow)

[Client UI](RU-UO-Topic-client-ui)

Writes to the Info Window through the client text-information route. It does not merely emit a normal in-game/system chat message.

<a id="api-uo-fillnewwindow"></a>
### [UO.FillNewWindow](RU-API-UO-FillNewWindow)

[Client UI](RU-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-filterspeech"></a>
### [UO.FilterSpeech](RU-API-UO-FilterSpeech)

[Речь и чат](RU-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-filterweather"></a>
### [UO.FilterWeather](RU-API-UO-FilterWeather)

[Sound & Visual Environment](RU-UO-Topic-sound-visual-environment)

Включает/выключает разрешение на изменение погоды.

<a id="api-uo-fixtalk"></a>
### [UO.FixTalk](RU-API-UO-FixTalk)

[Речь и чат](RU-UO-Topic-speech-chat)

Устаревшая команда исправления другого нативного клиента. В ClassicUO только печатает сообщение, что такой патч не требуется. Не меняет движение, речь или контейнеры.

<a id="api-uo-flying"></a>
### [UO.Flying](RU-API-UO-Flying)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-fontcolor"></a>
### [UO.FontColor](RU-API-UO-FontColor)

[Client UI](RU-UO-Topic-client-ui)

Устанавливает цвет речи вашего персонажа.

<a id="api-uo-forget"></a>
### [UO.Forget](RU-API-UO-Forget)

[Предметы](RU-UO-Topic-items)

Удаляет обьект из памяти Injection.

<a id="api-uo-foundedparamid"></a>
### [UO.FoundedParamId](RU-API-UO-FoundedParamId)

[Journal](RU-UO-Topic-journal)

Compatibility alias for the pattern-selection state used by journal searches. For `'first|second|third'`, matching `second` sets `FoundedParamId()` to `1`. It no longer exposes the internal ClassicUO journal text/message type.

<a id="api-uo-frozen"></a>
### [UO.Frozen](RU-API-UO-Frozen)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-funrunning"></a>
### [UO.FunRunning](RU-API-UO-FunRunning)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Возвращает 1, если процедура найдена менеджером C# и сейчас выполняется, иначе 0. Аргумент — имя процедуры.

<a id="api-uo-gameserveripstring"></a>
### [UO.GameServerIPString](RU-API-UO-GameServerIPString)

[Клиент и подключение](RU-UO-Topic-client-connection)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getaltname"></a>
### [UO.GetAltName](RU-API-UO-GetAltName)

[Предметы](RU-UO-Topic-items)

Возвращает «альтернативное имя» объекта с ObjID .

<a id="api-uo-getautobuydelay"></a>
### [UO.GetAutoBuyDelay](RU-API-UO-GetAutoBuyDelay)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Возвращает задержку (в миллисекундах), применяемую после каждой операции авто-покупки через AutoBuy или AutoBuyEx .

<a id="api-uo-getautoselldelay"></a>
### [UO.GetAutoSellDelay](RU-API-UO-GetAutoSellDelay)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Возвращает задержку (в миллисекундах), применяемую после каждой операции авто-продажи через AutoSell .

<a id="api-uo-getbuffbarinfo"></a>
### [UO.GetBuffBarInfo](RU-API-UO-GetBuffBarInfo)

[Баффы и эффекты](RU-UO-Topic-buffs-effects)

Возвращает список активных баффов и дебаффов персонажа.

<a id="api-uo-getcliloc"></a>
### [UO.GetCliloc](RU-API-UO-GetCliloc)

[Локализация](RU-UO-Topic-localization)

Возвращает текст тултипа объекта с ObjID в виде готовой строки.

<a id="api-uo-getclilocbyid"></a>
### [UO.GetClilocByID](RU-API-UO-GetClilocByID)

[Локализация](RU-UO-Topic-localization)

Возвращает локализованную cliloc-строку по указанному ClilocID .

<a id="api-uo-getcolor"></a>
### [UO.GetColor](RU-API-UO-GetColor)

[Предметы](RU-UO-Topic-items)

Возвращает цвет (hue) объекта с ObjID .

<a id="api-uo-getcontent"></a>
### [UO.GetContent](RU-API-UO-GetContent)

[Контейнеры](RU-UO-Topic-containers)

Возвращает содержимое контейнера с ID в виде массива записей TContentItemData .

<a id="api-uo-getdex"></a>
### [UO.GetDex](RU-API-UO-GetDex)

[Персонаж](RU-UO-Topic-character)

Reads Dexterity from `PlayerMobile`. `UO.GetDex()` is equivalent to reading the active player's value. `UO.GetDex(self)` reads the same value.

<a id="api-uo-getdir"></a>
### [UO.GetDir](RU-API-UO-GetDir)

[Движение](RU-UO-Topic-movement)

Возвращает параметр обьекта (по умолчанию - персонажа игрока) - направление, от 0 до 7

<a id="api-uo-geteasyuo"></a>
### [UO.GetEasyUO](RU-API-UO-GetEasyUO)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Возвращает значение глобальной переменной EasyUO по её индексу num .

<a id="api-uo-getflags"></a>
### [UO.GetFlags](RU-API-UO-GetFlags)

[Предметы](RU-UO-Topic-items)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getflying"></a>
### [UO.GetFlying](RU-API-UO-GetFlying)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getfrozen"></a>
### [UO.GetFrozen](RU-API-UO-GetFrozen)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getgraphic"></a>
### [UO.GetGraphic](RU-API-UO-GetGraphic)

[Предметы](RU-UO-Topic-items)

Возвращает параметр обьекта (по умолчанию - персонажа игрока) - тип обьекта

<a id="api-uo-getinfo"></a>
### [UO.GetInfo](RU-API-UO-GetInfo)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

В текущей реализации принимает точную строку "character" и возвращает имя своего персонажа. Для любого другого значения возвращает строку "UNKNOWN". Это не команда окна Info и не универсальный запрос произвольного свойства.

<a id="api-uo-getint"></a>
### [UO.GetInt](RU-API-UO-GetInt)

[Персонаж](RU-UO-Topic-character)

Reads Intelligence from `PlayerMobile`. `UO.GetInt()` is equivalent to reading the active player's value. `UO.GetInt(self)` reads the same value.

<a id="api-uo-getlocked"></a>
### [UO.GetLocked](RU-API-UO-GetLocked)

[Предметы](RU-UO-Topic-items)

Читает флаг паралича загруженного персонажа: 1 — IsParalyzed установлен, иначе 0. Не проверяет замок сундука или двери.

<a id="api-uo-getmapcell"></a>
### [UO.GetMapCell](RU-API-UO-GetMapCell)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-getmobile"></a>
### [UO.GetMobile](RU-API-UO-GetMobile)

[Персонажи и существа](RU-UO-Topic-mobiles)

Возвращает детальные данные о мобайле с ID в виде записи TMobileData .

<a id="api-uo-getmobiles"></a>
### [UO.GetMobiles](RU-API-UO-GetMobiles)

[Персонажи и существа](RU-UO-Topic-mobiles)

Перечисляет только загруженные World.Mobiles; обычные объекты Item исключаются. Дополнительные фильтры и ближайший порядок применяются общим ядром поиска.

<a id="api-uo-getname"></a>
### [UO.GetName](RU-API-UO-GetName)

[Предметы](RU-UO-Topic-items)

Возвращает имя объекта с ObjID .

<a id="api-uo-getparalisa"></a>
### [UO.GetParalisa](RU-API-UO-GetParalisa)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getparalysed"></a>
### [UO.GetParalysed](RU-API-UO-GetParalysed)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getparalyzed"></a>
### [UO.GetParalyzed](RU-API-UO-GetParalyzed)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getparent"></a>
### [UO.GetParent](RU-API-UO-GetParent)

[Контейнеры](RU-UO-Topic-containers)

Возвращает ID родительского контейнера объекта с ObjID .

<a id="api-uo-getprice"></a>
### [UO.GetPrice](RU-API-UO-GetPrice)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Возвращает цену объекта с ObjID .

<a id="api-uo-getquantity"></a>
### [UO.GetQuantity](RU-API-UO-GetQuantity)

[Предметы](RU-UO-Topic-items)

Возвращает размер стека (количество) объекта с ObjID .

<a id="api-uo-getquestarrow"></a>
### [UO.GetQuestArrow](RU-API-UO-GetQuestArrow)

[Квесты и добродетели](RU-UO-Topic-quests-virtues)

Returns the quest-arrow state directly as [exists, x, y]. This is the C# adaptation of the historical Pascal var/out point.

<a id="api-uo-getresist"></a>
### [UO.GetResist](RU-API-UO-GetResist)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getrun"></a>
### [UO.GetRun](RU-API-UO-GetRun)

[Движение](RU-UO-Topic-movement)

Возвращает параметр обьекта (по умолчанию - персонажа игрока) - бежит ли он.

<a id="api-uo-getstatlockstate"></a>
### [UO.GetStatLockState](RU-API-UO-GetStatLockState)

[Персонаж](RU-UO-Topic-character)

Возвращает состояние блокировки указанной характеристики.

<a id="api-uo-getstr"></a>
### [UO.GetStr](RU-API-UO-GetStr)

[Персонаж](RU-UO-Topic-character)

Reads Strength from `PlayerMobile`. `UO.GetStr()` is equivalent to reading the active player's value. `UO.GetStr(self)` reads the same value.

<a id="api-uo-getsurfacez"></a>
### [UO.GetSurfaceZ](RU-API-UO-GetSurfaceZ)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Возвращает среднюю высоту поверхности (Z) ландшафтных тайлов в указанной точке карты.

<a id="api-uo-gettitle"></a>
### [UO.GetTitle](RU-API-UO-GetTitle)

[Персонаж](RU-UO-Topic-character)

Возвращает титул (суффикс) объекта или мобила с указанным ObjID .

<a id="api-uo-gettooltip"></a>
### [UO.GetTooltip](RU-API-UO-GetTooltip)

[Предметы](RU-UO-Topic-items)

Reads the current Object Property List. If the OPL is not cached yet, C# requests it from the shard and waits up to approximately **200 ms**, polling without blocking the ClassicUO UI thread. If data arrives, the object name and property text are combined into one string.

<a id="api-uo-gettooltiprec"></a>
### [UO.GetTooltipRec](RU-API-UO-GetTooltipRec)

[Предметы](RU-UO-Topic-items)

If structured OPL data is not cached, requests it and waits up to approximately **120 ms** without blocking the UI thread.

<a id="api-uo-getusercodepage"></a>
### [UO.GetUserCodepage](RU-API-UO-GetUserCodepage)

[Локализация](RU-UO-Topic-localization)

Возвращает CodePage кодировки Encoding.Default текущего .NET runtime. Это не переключатель языка клиента и не обещание Windows ANSI-кодировки; современный .NET обычно возвращает UTF-8 (65001).

<a id="api-uo-getword"></a>
### [UO.GetWord](RU-API-UO-GetWord)

[Файлы / JSON / Данные](RU-UO-Topic-files-json-data)

Разбивает строку на слова и возвращает слово с индексом ОТ НУЛЯ. Без delimiter используются пробельные символы, пустые части удаляются. Недоступный индекс возвращает пустую строку.

<a id="api-uo-ground"></a>
### [UO.Ground](RU-API-UO-Ground)

[Контейнеры](RU-UO-Topic-containers)

Возвращает специальное значение, обозначающее землю как цель или место назначения в методах работы с предметами и поиска.

<a id="api-uo-help"></a>
### [UO.Help](RU-API-UO-Help)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Печатает подсказку об использовании UO.* и пути к Manual в настройках C#. Это краткая подсказка, а не загрузка справки из интернета.

<a id="api-uo-helprequest"></a>
### [UO.HelpRequest](RU-API-UO-HelpRequest)

[Client UI](RU-UO-Topic-client-ui)

Отправляет серверу запрос на показ окна помощи (аналогично нажатию кнопки «Help» в игровом клиенте).

<a id="api-uo-hex2int"></a>
### [UO.Hex2Int](RU-API-UO-Hex2Int)

[Преобразование и совместимость](RU-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-http-body"></a>
### [UO.HTTP_Body](RU-API-UO-HTTP_Body)

[HTTP](RU-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-http-get"></a>
### [UO.HTTP_Get](RU-API-UO-HTTP_Get)

[HTTP](RU-UO-Topic-http)

Performs an HTTP GET. The one-argument form returns/uses the registered text semantics; the LStream overload writes raw response bytes to a supported C# MemoryStream/File target.

<a id="api-uo-http-header"></a>
### [UO.HTTP_Header](RU-API-UO-HTTP_Header)

[HTTP](RU-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-http-post"></a>
### [UO.HTTP_Post](RU-API-UO-HTTP_Post)

[HTTP](RU-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-info"></a>
### [UO.Info](RU-API-UO-Info)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Без аргумента включает локальный прицел для выбора загруженного предмета или персонажа. После выбора открывает окно C# Object Information и выводит информацию в журнал. Форма Info(serial) сразу выводит текст об указанном объекте в журнал и не открывает инспектор. Если интерактивный выбор недоступен, форма без аргумента использует lasttarget. Для земли и статических тайлов служит InfoTile.

<a id="api-uo-infocolor"></a>
### [UO.InfoColor](RU-API-UO-InfoColor)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Выводит цвет объекта в журнал в шестнадцатеричном виде 0xHHHH. Без аргумента используется lasttarget; возвращаемого значения нет.

<a id="api-uo-inj2euo"></a>
### [UO.Inj2EUO](RU-API-UO-Inj2EUO)

[Преобразование и совместимость](RU-UO-Topic-conversion-compatibility)

Преобразует 32-битный serial в буквенную запись с основанием 26 (A=0). Serial=0 даёт "A". Обратная функция — EUO2Inj.

<a id="api-uo-inparty"></a>
### [UO.InParty](RU-API-UO-InParty)

[Группа](RU-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-int"></a>
### [UO.Int](RU-API-UO-Int)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-int2hex"></a>
### [UO.Int2Hex](RU-API-UO-Int2Hex)

[Преобразование и совместимость](RU-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-invitetoparty"></a>
### [UO.InviteToParty](RU-API-UO-InviteToParty)

[Группа](RU-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-isfemale"></a>
### [UO.IsFemale](RU-API-UO-IsFemale)

[Персонаж](RU-UO-Topic-character)

true, если для выбранного персонажа или существа установлен флаг женского пола; иначе false.

<a id="api-uo-isflying"></a>
### [UO.IsFlying](RU-API-UO-IsFlying)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-isfrozen"></a>
### [UO.IsFrozen](RU-API-UO-IsFrozen)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-ishouse"></a>
### [UO.IsHouse](RU-API-UO-IsHouse)

[Мульти и дома](RU-UO-Topic-multis-houses)

Возвращает true , если указанный объект является мульти-объектом (дом, корабль или другая многотайловая структура), иначе false .

<a id="api-uo-ismovable"></a>
### [UO.IsMovable](RU-API-UO-IsMovable)

[Предметы](RU-UO-Topic-items)

Возвращает true , если указанный объект является перемещаемым, иначе false .

<a id="api-uo-isparalysed"></a>
### [UO.IsParalysed](RU-API-UO-IsParalysed)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-isparalyzed"></a>
### [UO.IsParalyzed](RU-API-UO-IsParalyzed)

[Персонаж](RU-UO-Topic-character)

true, если выбранный персонаж или существо парализовано (заморожено); иначе false.

<a id="api-uo-isrunning"></a>
### [UO.IsRunning](RU-API-UO-IsRunning)

[Движение](RU-UO-Topic-movement)

true, если выбранный персонаж или существо сейчас бежит; иначе false.

<a id="api-uo-isyellowhits"></a>
### [UO.IsYellowHits](RU-API-UO-IsYellowHits)

[Персонаж](RU-UO-Topic-character)

Возвращает true , если у указанного мобайла жёлтая полоса здоровья (указывает на неуязвимость или особый статус), иначе false .

<a id="api-uo-keypress"></a>
### [UO.KeyPress](RU-API-UO-KeyPress)

[Мышь и клавиатура](RU-UO-Topic-mouse-keyboard)

Эмулирует нажатие клавиши по Windows virtual-key коду. Необязательные count и delay задают число повторений и задержку после каждого нажатия: по умолчанию 1 и 105 мс. Press является алиасом KeyPress. Ввод получает активное окно ОС; команда сама не активирует клиент.

<a id="api-uo-launch"></a>
### [UO.Launch](RU-API-UO-Launch)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Запускает внешнюю программу filename с параметрами parameter

<a id="api-uo-light"></a>
### [UO.Light](RU-API-UO-Light)

[Sound & Visual Environment](RU-UO-Topic-sound-visual-environment)

Изменяет освещение в игре.

<a id="api-uo-lineid"></a>
### [UO.LineID](RU-API-UO-LineID)

[Journal](RU-UO-Topic-journal)

Возвращает серийный номер (ID) говорящего из последней найденной записи журнала.

<a id="api-uo-lineindex"></a>
### [UO.LineIndex](RU-API-UO-LineIndex)

[Journal](RU-UO-Topic-journal)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-linename"></a>
### [UO.LineName](RU-API-UO-LineName)

[Journal](RU-UO-Topic-journal)

Возвращает имя говорящего из последней найденной записи журнала.

<a id="api-uo-losoptions"></a>
### [UO.LOSOptions](RU-API-UO-LOSOptions)

[Мир и геометрия](RU-UO-Topic-world-geometry)

`LOSOptions` is no longer a state-only setting. `UO.CheckLOS(...)` consumes the current value on every check. The C# implementation evaluates the currently loaded ClassicUO map, land, static, multi and world-item tile data. Walls and impassable tiles block LOS; RunUO mode also respects `NoShoot`; POL can opt into `NoShoot` and window-through behavior with the flags above.

<a id="api-uo-mfgi"></a>
### [UO.MFGI](RU-API-UO-MFGI)

[Поиск](RU-UO-Topic-search)

Выводит текущий список найденных serial через | в формате 0xXXXXXXXX. Не запускает новый поиск.

<a id="api-uo-mobilecanberenamed"></a>
### [UO.MobileCanBeRenamed](RU-API-UO-MobileCanBeRenamed)

[Персонажи и существа](RU-UO-Topic-mobiles)

Возвращает true , если указанный мобайл может быть переименован (например, пет или фолловер), иначе false .

<a id="api-uo-morph"></a>
### [UO.Morph](RU-API-UO-Morph)

[Client UI](RU-UO-Topic-client-ui)

Меняет тело вашего персонажа на указаный тип.

<a id="api-uo-msg"></a>
### [UO.Msg](RU-API-UO-Msg)

[Речь и чат](RU-UO-Topic-speech-chat)

Выводит текст на сервер.

<a id="api-uo-opendoor"></a>
### [UO.OpenDoor](RU-API-UO-OpenDoor)

[Движение](RU-UO-Topic-movement)

Отправляет серверу запрос на открытие двери перед персонажем.

<a id="api-uo-paralyzed"></a>
### [UO.Paralyzed](RU-API-UO-Paralyzed)

[Персонаж](RU-UO-Topic-character)

Возвращает true , если собственный персонаж в данный момент парализован (заморожен), иначе false .

<a id="api-uo-partyacceptinvite"></a>
### [UO.PartyAcceptInvite](RU-API-UO-PartyAcceptInvite)

[Группа](RU-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partycanlootme"></a>
### [UO.PartyCanLootMe](RU-API-UO-PartyCanLootMe)

[Группа](RU-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partydeclineinvite"></a>
### [UO.PartyDeclineInvite](RU-API-UO-PartyDeclineInvite)

[Группа](RU-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partyleave"></a>
### [UO.PartyLeave](RU-API-UO-PartyLeave)

[Группа](RU-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-picking"></a>
### [UO.Picking](RU-API-UO-Picking)

[Предметы](RU-UO-Topic-items)

Возвращает 1, если курсор клиента удерживает поднятый предмет, иначе 0. Это состояние операции переноса, не состояние target.

<a id="api-uo-playwav"></a>
### [UO.PlayWav](RU-API-UO-PlayWav)

[Sound & Visual Environment](RU-UO-Topic-sound-visual-environment)

Воспроизводит WAV-файл асинхронно.

<a id="api-uo-predictedx"></a>
### [UO.PredictedX](RU-API-UO-PredictedX)

[Движение](RU-UO-Topic-movement)

Возвращает предсказанную координату X персонажа на основе текущей траектории движения.

<a id="api-uo-predictedy"></a>
### [UO.PredictedY](RU-API-UO-PredictedY)

[Движение](RU-UO-Topic-movement)

Возвращает предсказанную координату Y персонажа на основе текущей траектории движения.

<a id="api-uo-predictedz"></a>
### [UO.PredictedZ](RU-API-UO-PredictedZ)

[Движение](RU-UO-Topic-movement)

Возвращает предсказанную координату Z (высоту) персонажа на основе текущей траектории движения.

<a id="api-uo-press"></a>
### [UO.Press](RU-API-UO-Press)

[Мышь и клавиатура](RU-UO-Topic-mouse-keyboard)

Эмулирует нажатие клавиши по Windows virtual-key коду. Необязательные count и delay задают число повторений и задержку после каждого нажатия: по умолчанию 1 и 105 мс. Press является алиасом KeyPress. Ввод получает активное окно ОС; команда сама не активирует клиент.

<a id="api-uo-proxyip"></a>
### [UO.ProxyIP](RU-API-UO-ProxyIP)

[Прокси](RU-UO-Topic-proxy)

Reports proxy state only. It deliberately does **not** return the game-server IP as a fake proxy address.

<a id="api-uo-proxyport"></a>
### [UO.ProxyPort](RU-API-UO-ProxyPort)

[Прокси](RU-UO-Topic-proxy)

Reports proxy state only and does not mirror the game-server port.

<a id="api-uo-questrequest"></a>
### [UO.QuestRequest](RU-API-UO-QuestRequest)

[Квесты и добродетели](RU-UO-Topic-quests-virtues)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-random"></a>
### [UO.Random](RU-API-UO-Random)

[Файлы / JSON / Данные](RU-UO-Topic-files-json-data)

Возвращает случайное целое число в диапазоне 0..maxnumber

<a id="api-uo-rename"></a>
### [UO.Rename](RU-API-UO-Rename)

[Персонажи и существа](RU-UO-Topic-mobiles)

Посылает запрос переименования персонажа mobile в newName. Сервер решает, разрешено ли переименование. Команда ничего не возвращает.

<a id="api-uo-renamemobile"></a>
### [UO.RenameMobile](RU-API-UO-RenameMobile)

[Персонажи и существа](RU-UO-Topic-mobiles)

Отправляет серверу запрос на переименование указанного мобайла.

<a id="api-uo-requeststats"></a>
### [UO.RequestStats](RU-API-UO-RequestStats)

[Персонаж](RU-UO-Topic-character)

Отправляет серверу пакет запроса статуса для указанного мобайла.

<a id="api-uo-resend"></a>
### [UO.Resend](RU-API-UO-Resend)

[Клиент и подключение](RU-UO-Topic-client-connection)

Обновляет как минимум точные координаты персонажа, а на многих шардах так же окружающие предметы.

<a id="api-uo-salute"></a>
### [UO.Salute](RU-API-UO-Salute)

[Речь и чат](RU-UO-Topic-speech-chat)

Выполняет анимацию салюта (эмоцию) персонажем.

<a id="api-uo-scanint"></a>
### [UO.ScanInt](RU-API-UO-ScanInt)

[Преобразование и совместимость](RU-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-set"></a>
### [UO.Set](RU-API-UO-Set)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

В этой реализации изменяет только три именованные настройки: finddistance (расстояние поиска), grabdelay (задержка переноса в мс), equipfordress (режим экипировки при Dress). Имена сравниваются без учёта регистра. Числовая и строковая перегрузки используют один путь; строка поддерживает 0x/0X, неверное число превращается в 0. Неизвестное имя не меняет настройки и не вызывает ошибку. Это не универсальный setter всех 310 runtime-значений.

<a id="api-uo-setarextparams"></a>
### [UO.SetARExtParams](RU-API-UO-SetARExtParams)

[Персонаж](RU-UO-Topic-character)

The values are no longer stored as inert runtime-only strings. C# passes them into the actual ClassicUO reconnect selection pipeline:

<a id="api-uo-setarm"></a>
### [UO.SetArm](RU-API-UO-SetArm)

[Персонаж](RU-UO-Topic-character)

Запоминает одетое на персонаже вооружение под именем набора Name.

<a id="api-uo-setautobuydelay"></a>
### [UO.SetAutoBuyDelay](RU-API-UO-SetAutoBuyDelay)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Устанавливает задержку (в миллисекундах) между автоматическими покупками, запускаемыми AutoBuy / AutoBuyEx .

<a id="api-uo-setautoselldelay"></a>
### [UO.SetAutoSellDelay](RU-API-UO-SetAutoSellDelay)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Устанавливает задержку (в миллисекундах) между автоматическими продажами, запускаемыми AutoSell .

<a id="api-uo-setbadlocation"></a>
### [UO.SetBadLocation](RU-API-UO-SetBadLocation)

[Поиск](RU-UO-Topic-search)

Помечает тайл карты как непроходимый для системы поиска пути.

<a id="api-uo-setcatchbag"></a>
### [UO.SetCatchBag](RU-API-UO-SetCatchBag)

[Контейнеры](RU-UO-Topic-containers)

Назначает контейнер в качестве «catch bag» — все предметы, получаемые персонажем (добыча, обмен и т.д.), автоматически перемещаются в этот контейнер.

<a id="api-uo-setdefault"></a>
### [UO.SetDefault](RU-API-UO-SetDefault)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Команда служит для установки руны по умолчанию в стандартном рунбуке.

<a id="api-uo-seteasyuo"></a>
### [UO.SetEasyUO](RU-API-UO-SetEasyUO)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Записывает значение в общий реестр EasyUO (только Windows).

<a id="api-uo-setevent"></a>
### [UO.SetEvent](RU-API-UO-SetEvent)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Registers or removes a legacy C# event handler. Registration captures the current state and does **not** execute the handler immediately. Supported live events are `SeeNewPlayer`, `Death`, `ChangeHitPoints`, `ChangeMana`, and `ChangeStamina`; they are evaluated while the script yields through `UO.Wait`. `repeat=false/0` is one-shot and is automatically disabled after the first matching transition; `repeat=true/1` remains armed. For historical compatibility, a non-numeric third argument such as `'exec OnChange'` is treated as the handler name and enables repeating mode.

<a id="api-uo-seteventproc"></a>
### [UO.SetEventProc](RU-API-UO-SetEventProc)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Registers a repeating handler through the same live-state event engine as `UO.SetEvent`. `Procname=''` unregisters the event. Registration does not execute the handler immediately; the handler is evaluated on subsequent `UO.Wait` yields when the documented event transition occurs.

<a id="api-uo-setrec"></a>
### [UO.SetRec](RU-API-UO-SetRec)

[Запись/Воспроизведение](RU-UO-Topic-record-playback)

`UO.SetRec()` is the one-shot recorder. It clears the previous recording, arms capture, then lets the next compatible legacy `UO.*` command execute normally while storing the command name together with its typed arguments. The recorder disarms immediately after that one capture; `UO.UseRec()` replays the saved action.

<a id="api-uo-setseason"></a>
### [UO.SetSeason](RU-API-UO-SetSeason)

[Sound & Visual Environment](RU-UO-Topic-sound-visual-environment)

Устанавливает сезон согласно season_num: 0 - по умолчанию (текущий) 1 - spring (весна) 2 - summer (лето) 3 - fall (осень) 4 - winter (зима) 5 - desolation (засуха)

<a id="api-uo-setshowz"></a>
### [UO.SetShowZ](RU-API-UO-SetShowZ)

[Client UI](RU-UO-Topic-client-ui)

Сохраняет локальный флаг showZ (0/1). В  этот флаг не подключён к отрисовке: команда сама не включает отображение высоты. Не следует описывать её как действующий переключатель UI.

<a id="api-uo-setsilentmode"></a>
### [UO.SetSilentMode](RU-API-UO-SetSilentMode)

[Client UI](RU-UO-Topic-client-ui)

Controls automatic diagnostic output to the Info Window. When silent mode is disabled (`false`), Gump description/query helpers may both return their data and mirror the lines into the Info Window. When silent mode is enabled (`true`), those helpers return data without automatic Info Window output.

<a id="api-uo-setstatlockstate"></a>
### [UO.SetStatLockState](RU-API-UO-SetStatLockState)

[Персонаж](RU-UO-Topic-character)

Отправляет серверу запрос на изменение состояния блокировки характеристики персонажа.

<a id="api-uo-setstatstate"></a>
### [UO.SetStatState](RU-API-UO-SetStatState)

[Персонаж](RU-UO-Topic-character)

Алиас для SetStatLockState .

<a id="api-uo-shardname"></a>
### [UO.ShardName](RU-API-UO-ShardName)

[Клиент и подключение](RU-UO-Topic-client-connection)

Возвращает имя шарда, к которому персонаж сейчас подключён (или был подключён последним).

<a id="api-uo-shutdownwindows"></a>
### [UO.ShutdownWindows](RU-API-UO-ShutdownWindows)

[Преобразование и совместимость](RU-UO-Topic-conversion-compatibility)

Зарегистрированное совместимое имя, выполнение которого в ClassicUO явно запрещено: выбрасывает NativeSubrutineException. Windows не выключается. Не используйте как рабочую команду завершения системы.

<a id="api-uo-snap"></a>
### [UO.Snap](RU-API-UO-Snap)

[Client UI](RU-UO-Topic-client-ui)

Сохраняет снимок клиента через TakeScreenshot. Без аргументов выбираются стандартное имя, quality=100 и includeUi=1. quality ограничивается 1–100; includeUi определяет включение интерфейса. Возвращает результат клиентской операции сохранения.

<a id="api-uo-snoop"></a>
### [UO.Snoop](RU-API-UO-Snoop)

[Навыки](RU-UO-Topic-skills)

Открывает пустой контейнер, аналогичный Object, или показаному прицелом если параметры не указаны.

<a id="api-uo-sound"></a>
### [UO.Sound](RU-API-UO-Sound)

[Sound & Visual Environment](RU-UO-Topic-sound-visual-environment)

Проигрывает игровой звук согласно номеру sndnumber.

<a id="api-uo-stealthcnt"></a>
### [UO.StealthCnt](RU-API-UO-StealthCnt)

[Навыки](RU-UO-Topic-skills)

Возвращает количество шагов, которые сделал персонаж в скрытном (Stealth) режиме.

<a id="api-uo-stealthinfo"></a>
### [UO.ClientInfo](RU-API-UO-ClientInfo)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Returns information about the actual product version and embedded ClassicUO / BadNewbie / C# IDE runtime as `[productName, productVersion, clientPath]`. The version is sourced from the current C# IDE product version instead of the old hard-coded compatibility value `1.0`.

<a id="api-uo-Convert.ToString"></a>
### UO.Str

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksanim"></a>
### [UO.TicksAnim](RU-API-UO-TicksAnim)

[Sound & Visual Environment](RU-UO-Topic-sound-visual-environment)

Возвращает сохранённую метку Timer в десятых долях секунды. В этой реализации она обновляется, в частности, при успешной проверке Move(). Это не отдельный счётчик кадров анимации.

<a id="api-uo-ticksuse"></a>
### [UO.TicksUse](RU-API-UO-TicksUse)

[Предметы](RU-UO-Topic-items)

Возвращает сохранённую метку UO.Timer для применения объекта. Единица — десятая доля секунды.

<a id="api-uo-togglefly"></a>
### [UO.ToggleFly](RU-API-UO-ToggleFly)

[Персонаж](RU-UO-Topic-character)

Переключает режим полёта для персонажа-Гаргульи.

<a id="api-uo-unsetarm"></a>
### [UO.UnsetArm](RU-API-UO-UnsetArm)

[Персонаж](RU-UO-Topic-character)

Убирает из памяти запомненый набор вооружения Name.

<a id="api-uo-unsetcatchbag"></a>
### [UO.UnsetCatchBag](RU-API-UO-UnsetCatchBag)

[Контейнеры](RU-UO-Topic-containers)

Сбрасывает текущий «catch bag».

<a id="api-uo-usefromground"></a>
### [UO.UseFromGround](RU-API-UO-UseFromGround)

[Предметы](RU-UO-Topic-items)

Ищет объект указанного типа и цвета на земле, затем использует (double-click) его.

<a id="api-uo-useotherpaperdollscroll"></a>
### [UO.UseOtherPaperdollScroll](RU-API-UO-UseOtherPaperdollScroll)

[Персонаж](RU-UO-Topic-character)

Открывает скролл статуса персонажа (Character Status, из окна папердолла) для указанного мобайла.

<a id="api-uo-useproxy"></a>
### [UO.UseProxy](RU-API-UO-UseProxy)

[Прокси](RU-UO-Topic-proxy)

Compatibility query for proxy mode. The current ClassicUO/C# embedded runtime does not expose a separate proxy transport, so this returns `0` rather than pretending the normal game connection is a proxy.

<a id="api-uo-userec"></a>
### [UO.UseRec](RU-API-UO-UseRec)

[Запись/Воспроизведение](RU-UO-Topic-record-playback)

Replays the command and typed arguments stored by the `UO.SetRec()` recorder through the same legacy compatibility dispatcher. Replay does not consume the recording, so the same action can be executed repeatedly. If no valid recording exists, `UO.UseRec()` performs no action and reports the missing recording in a connected client.

<a id="api-uo-useselfpaperdollscroll"></a>
### [UO.UseSelfPaperdollScroll](RU-API-UO-UseSelfPaperdollScroll)

[Персонаж](RU-UO-Topic-character)

Открывает скролл статуса персонажа (Character Status, из окна папердолла) для текущего персонажа.

<a id="api-uo-usevirtue"></a>
### [UO.UseVirtue](RU-API-UO-UseVirtue)

[Квесты и добродетели](RU-UO-Topic-quests-virtues)

Активирует указанную добродетель.

<a id="api-uo-version"></a>
### [UO.Version](RU-API-UO-Version)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Prints the real C# product version from the active ClassicUO / BadNewbie / C# IDE client. The value is sourced from the live product-version bridge and is not a hard-coded compatibility placeholder.
