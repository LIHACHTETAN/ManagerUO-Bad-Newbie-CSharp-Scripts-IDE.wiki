[Українська](Runtime-API-24-Persistent-State) · [Русский](RU-Runtime-API-24-Persistent-State) · [English](EN-Runtime-API-24-Persistent-State) · [Deutsch](DE-Runtime-API-24-Persistent-State) · [Français](FR-Runtime-API-24-Persistent-State) · [Italiano](IT-Runtime-API-24-Persistent-State) · [Español](ES-Runtime-API-24-Persistent-State) · [繁體中文](ZH-TW-Runtime-API-24-Persistent-State) · [日本語](JA-Runtime-API-24-Persistent-State) · [한국어](KO-Runtime-API-24-Persistent-State)

# Runtime API — Постоянное состояние

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-adddir"></a>
### [UO.AddDir](RU-UO-Topic-movement#uo-adddir)

[Движение](RU-UO-Topic-movement)

Добавляет переданные значения в одноимённый список совместимости текущего runtime. Элементы сериализуются через |; это изменение локального списка, а не самостоятельное игровое действие.

<a id="api-uo-addfigure"></a>
### [UO.AddFigure](RU-UO-Topic-client-ui#uo-addfigure)

[Client UI](RU-UO-Topic-client-ui)

Creates a persistent client-side overlay entry used by the actual ClassicUO `WorldMapGump`. The map renders line, ellipse, rectangle, direction-arrow and text figure kinds. World-coordinate figures follow the current map transform/zoom; screen-coordinate figures are relative to the map gump. The returned ID is used by `UpdateFigure` and `RemoveFigure`.

<a id="api-uo-addgate"></a>
### [UO.AddGate](RU-UO-Topic-magic#uo-addgate)

[Магия](RU-UO-Topic-magic)

Команда служит для добавления заряда гейта в стандартный рунбук Object.

<a id="api-uo-alarm"></a>
### [UO.Alarm](RU-UO-Topic-sound-visual-environment#uo-alarm)

[Sound & Visual Environment](RU-UO-Topic-sound-visual-environment)

Печатает слово Alarm в локальный системный журнал ClassicUO. Используйте как заметку о наступившем условии в скрипте.

<a id="api-uo-alwaysrun"></a>
### [UO.AlwaysRun](RU-UO-Topic-movement#uo-alwaysrun)

[Движение](RU-UO-Topic-movement)

Изменяет состояние галочки в опциях клиента Always Run (если клиент поддерживает эту опцию).

<a id="api-uo-apinameexists"></a>
### [UO.ApiNameExists](RU-UO-Topic-diagnostics-introspection#uo-apinameexists)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Возвращает 1, если указанное имя вызываемой команды зарегистрировано в runtime, иначе 0. Для проверки числа аргументов используйте ApiSignatureExists, для значений без вызова — ApiParameterExists.

<a id="api-uo-apiparameterexists"></a>
### [UO.ApiParameterExists](RU-UO-Topic-diagnostics-introspection#uo-apiparameterexists)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Проверяет зарегистрированное runtime-значение или именованный объект. Возвращает 1 или 0. Пустое имя даёт 0; проверяются варианты с UO. и без префикса.

<a id="api-uo-apisignatureexists"></a>
### [UO.ApiSignatureExists](RU-UO-Topic-diagnostics-introspection#uo-apisignatureexists)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Возвращает 1, если существует регистрация указанного имени с заданным числом аргументов. Это проверка имени и арности, а не подтверждение типов значений или доступности игрового объекта.

<a id="api-uo-arm"></a>
### [UO.Arm](RU-UO-Topic-character#uo-arm)

[Персонаж](RU-UO-Topic-character)

Снимает всё оружие, потом вооружается набором my_name, запомненым предварительно командой SetArm.

<a id="api-uo-autobuy"></a>
### [UO.AutoBuy](RU-UO-Topic-shops-vendors#uo-autobuy)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Устанавливает автоматический хук для покупки у вендоров.

<a id="api-uo-autobuyex"></a>
### [UO.AutoBuyEx](RU-UO-Topic-shops-vendors#uo-autobuyex)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Расширенная версия AutoBuy с дополнительной фильтрацией по цене и имени предмета.

<a id="api-uo-autosell"></a>
### [UO.AutoSell](RU-UO-Topic-shops-vendors#uo-autosell)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Устанавливает автоматический хук для продажи вендорам.

<a id="api-uo-bandageself"></a>
### [UO.BandageSelf](RU-UO-Topic-combat#uo-bandageself)

[Бой](RU-UO-Topic-combat)

Пытается использовать бинты на текущем персонаже.

<a id="api-uo-booksetheader"></a>
### [UO.BookSetHeader](RU-UO-Topic-books#uo-booksetheader)

[Книги](RU-UO-Topic-books)

Finds the currently open `ModernBookGump`, verifies that it is editable, updates the visible title/author controls and sends `Send_BookHeaderChanged` (or the old-protocol header packet when required by the client version).

<a id="api-uo-bow"></a>
### [UO.Bow](RU-UO-Topic-speech-chat#uo-bow)

[Речь и чат](RU-UO-Topic-speech-chat)

Выполняет жест «поклон» — персонаж кланяется.

<a id="api-uo-boxhack"></a>
### [UO.BoxHack](RU-UO-Topic-conversion-compatibility#uo-boxhack)

[Преобразование и совместимость](RU-UO-Topic-conversion-compatibility)

Устаревшая команда исправления другого нативного клиента. В ClassicUO только печатает сообщение, что такой патч не требуется. Не меняет движение, речь или контейнеры.

<a id="api-uo-buy"></a>
### [UO.Buy](RU-UO-Topic-shops-vendors#uo-buy)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

К имени вендора name дописывает ключевое слово покупки из файла injection.ini (обычно это buy) и произносит эту фразу, после чего покупает в меню покупки, которое покажет вендор, вещи согласно списку list.

<a id="api-uo-canchangename"></a>
### [UO.CanChangeName](RU-UO-Topic-mobiles#uo-canchangename)

[Персонажи и существа](RU-UO-Topic-mobiles)

Возвращает указатель на возможность изменения имени указанного персонажа.

<a id="api-uo-checklag"></a>
### [UO.CheckLag](RU-UO-Topic-client-connection#uo-checklag)

[Клиент и подключение](RU-UO-Topic-client-connection)

Sends a tokenized 0x73 ping packet and waits for the matching server echo up to timeoutMS. It does not substitute IsOnline() for a network round trip.

<a id="api-uo-checklos"></a>
### [UO.CheckLOS](RU-UO-Topic-world-geometry#uo-checklos)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Положительный результат требует достижения конечной точки. Превышение лимита обхода и недопустимые координаты не считаются успехом.

<a id="api-uo-circletrans"></a>
### [UO.CircleTrans](RU-UO-Topic-client-ui#uo-circletrans)

[Client UI](RU-UO-Topic-client-ui)

Изменяет состояние галочки в опциях клиента Transparency Circle.

<a id="api-uo-clearfigures"></a>
### [UO.ClearFigures](RU-UO-Topic-client-ui#uo-clearfigures)

[Client UI](RU-UO-Topic-client-ui)

Clears every client-side map figure created through the C# `AddFigure` API. Normal World Map marker files/user markers are not affected.

<a id="api-uo-clearinfowindow"></a>
### [UO.ClearInfoWindow](RU-UO-Topic-client-ui#uo-clearinfowindow)

[Client UI](RU-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-closeuo"></a>
### [UO.CloseUO](RU-UO-Topic-client-connection#uo-closeuo)

[Клиент и подключение](RU-UO-Topic-client-connection)

Закрыть окно клиента Ultima Online.

<a id="api-uo-concolor"></a>
### [UO.ConColor](RU-UO-Topic-client-ui#uo-concolor)

[Client UI](RU-UO-Topic-client-ui)

Меняет цвет текста, который пишет Injection в консоли.

<a id="api-uo-connect"></a>
### [UO.Connect](RU-UO-Topic-client-connection#uo-connect)

[Клиент и подключение](RU-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-consoleentryreply"></a>
### [UO.ConsoleEntryReply](RU-UO-Topic-menus-context-menus#uo-consoleentryreply)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-consoleentryunicodereply"></a>
### [UO.ConsoleEntryUnicodeReply](RU-UO-Topic-menus-context-menus#uo-consoleentryunicodereply)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-convertintegertoflags"></a>
### [UO.ConvertIntegerToFlags](RU-UO-Topic-world-geometry#uo-convertintegertoflags)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-disarm"></a>
### [UO.Disarm](RU-UO-Topic-character#uo-disarm)

[Персонаж](RU-UO-Topic-character)

Снимает предметы из обеих рук (правой и левой) в рюкзак персонажа.

<a id="api-uo-disconnect"></a>
### [UO.Disconnect](RU-UO-Topic-client-connection#uo-disconnect)

[Клиент и подключение](RU-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-dismount"></a>
### [UO.Dismount](RU-UO-Topic-character#uo-dismount)

[Персонаж](RU-UO-Topic-character)

Слезть с коня, причём в бекпак положить "седло" - обьект связаный с лошадью, см.

<a id="api-uo-dist"></a>
### [UO.Dist](RU-UO-Topic-world-geometry#uo-dist)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Возвращает расстояние в тайлах между двумя точками ( X1 , Y1 ) и ( X2 , Y2 ).

<a id="api-uo-drag"></a>
### [UO.Drag](RU-UO-Topic-items#uo-drag)

[Предметы](RU-UO-Topic-items)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dump"></a>
### [UO.Dump](RU-UO-Topic-diagnostics-introspection#uo-dump)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Записывает все вещи известные в мире в лог-файл, с указанием основных параметров.

<a id="api-uo-dye"></a>
### [UO.Dye](RU-UO-Topic-items#uo-dye)

[Предметы](RU-UO-Topic-items)

Старая команда поддерживаемая для совместимости.

<a id="api-uo-emoteaction"></a>
### [UO.EmoteAction](RU-UO-Topic-speech-chat#uo-emoteaction)

[Речь и чат](RU-UO-Topic-speech-chat)

Передаёт строковое имя анимации/действия в GameActions.EmoteAction. Это действие персонажа, а не печать обычного текста в журнал.

<a id="api-uo-euo2id"></a>
### [UO.EUO2ID](RU-UO-Topic-conversion-compatibility#uo-euo2id)

[Преобразование и совместимость](RU-UO-Topic-conversion-compatibility)

Декодирует буквенную запись EasyUO в числовой идентификатор. Обе команды используют DecodeEasyUoId; результат — int, а не hex-строка.

<a id="api-uo-euo2inj"></a>
### [UO.EUO2Inj](RU-UO-Topic-conversion-compatibility#uo-euo2inj)

[Преобразование и совместимость](RU-UO-Topic-conversion-compatibility)

Преобразует буквенную запись serial EasyUO (основание 26, A=0) в hex-строку Injection. Буквы нечувствительны к регистру; небуквенные символы пропускаются. Обратная функция — Inj2EUO.

<a id="api-uo-exists"></a>
### [UO.Exists](RU-UO-Topic-items#uo-exists)

[Предметы](RU-UO-Topic-items)

Проверяет, присутствует ли serial в загруженном мире клиента: 1 — объект найден, 0 — нет. Строковая перегрузка сначала разрешает имя объекта. Отсутствие в клиентском мире не доказывает удаление на сервере.

<a id="api-uo-extendedinfo"></a>
### [UO.ExtendedInfo](RU-UO-Topic-diagnostics-introspection#uo-extendedinfo)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Возвращает расширенную информацию о персонаже в виде записи TExtendedInfo .

<a id="api-uo-fillinfowindow"></a>
### [UO.FillInfoWindow](RU-UO-Topic-client-ui#uo-fillinfowindow)

[Client UI](RU-UO-Topic-client-ui)

Writes to the Info Window through the client text-information route. It does not merely emit a normal in-game/system chat message.

<a id="api-uo-fillnewwindow"></a>
### [UO.FillNewWindow](RU-UO-Topic-client-ui#uo-fillnewwindow)

[Client UI](RU-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-filterspeech"></a>
### [UO.FilterSpeech](RU-UO-Topic-speech-chat#uo-filterspeech)

[Речь и чат](RU-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-filterweather"></a>
### [UO.FilterWeather](RU-UO-Topic-sound-visual-environment#uo-filterweather)

[Sound & Visual Environment](RU-UO-Topic-sound-visual-environment)

Включает/выключает разрешение на изменение погоды.

<a id="api-uo-fixtalk"></a>
### [UO.FixTalk](RU-UO-Topic-speech-chat#uo-fixtalk)

[Речь и чат](RU-UO-Topic-speech-chat)

Устаревшая команда исправления другого нативного клиента. В ClassicUO только печатает сообщение, что такой патч не требуется. Не меняет движение, речь или контейнеры.

<a id="api-uo-flying"></a>
### [UO.Flying](RU-UO-Topic-character#uo-flying)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-fontcolor"></a>
### [UO.FontColor](RU-UO-Topic-client-ui#uo-fontcolor)

[Client UI](RU-UO-Topic-client-ui)

Устанавливает цвет речи вашего персонажа.

<a id="api-uo-forget"></a>
### [UO.Forget](RU-UO-Topic-items#uo-forget)

[Предметы](RU-UO-Topic-items)

Удаляет обьект из памяти Injection.

<a id="api-uo-foundedparamid"></a>
### [UO.FoundedParamId](RU-UO-Topic-journal#uo-foundedparamid)

[Journal](RU-UO-Topic-journal)

Compatibility alias for the pattern-selection state used by journal searches. For `'first|second|third'`, matching `second` sets `FoundedParamId()` to `1`. It no longer exposes the internal ClassicUO journal text/message type.

<a id="api-uo-frozen"></a>
### [UO.Frozen](RU-UO-Topic-character#uo-frozen)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-funrunning"></a>
### [UO.FunRunning](RU-UO-Topic-scripts-runtime#uo-funrunning)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Возвращает 1, если процедура найдена менеджером C# и сейчас выполняется, иначе 0. Аргумент — имя процедуры.

<a id="api-uo-gameserveripstring"></a>
### [UO.GameServerIPString](RU-UO-Topic-client-connection#uo-gameserveripstring)

[Клиент и подключение](RU-UO-Topic-client-connection)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getaltname"></a>
### [UO.GetAltName](RU-UO-Topic-items#uo-getaltname)

[Предметы](RU-UO-Topic-items)

Возвращает «альтернативное имя» объекта с ObjID .

<a id="api-uo-getautobuydelay"></a>
### [UO.GetAutoBuyDelay](RU-UO-Topic-shops-vendors#uo-getautobuydelay)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Возвращает задержку (в миллисекундах), применяемую после каждой операции авто-покупки через AutoBuy или AutoBuyEx .

<a id="api-uo-getautoselldelay"></a>
### [UO.GetAutoSellDelay](RU-UO-Topic-shops-vendors#uo-getautoselldelay)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Возвращает задержку (в миллисекундах), применяемую после каждой операции авто-продажи через AutoSell .

<a id="api-uo-getbuffbarinfo"></a>
### [UO.GetBuffBarInfo](RU-UO-Topic-buffs-effects#uo-getbuffbarinfo)

[Баффы и эффекты](RU-UO-Topic-buffs-effects)

Возвращает список активных баффов и дебаффов персонажа.

<a id="api-uo-getcliloc"></a>
### [UO.GetCliloc](RU-UO-Topic-localization#uo-getcliloc)

[Локализация](RU-UO-Topic-localization)

Возвращает текст тултипа объекта с ObjID в виде готовой строки.

<a id="api-uo-getclilocbyid"></a>
### [UO.GetClilocByID](RU-UO-Topic-localization#uo-getclilocbyid)

[Локализация](RU-UO-Topic-localization)

Возвращает локализованную cliloc-строку по указанному ClilocID .

<a id="api-uo-getcolor"></a>
### [UO.GetColor](RU-UO-Topic-items#uo-getcolor)

[Предметы](RU-UO-Topic-items)

Возвращает цвет (hue) объекта с ObjID .

<a id="api-uo-getcontent"></a>
### [UO.GetContent](RU-UO-Topic-containers#uo-getcontent)

[Контейнеры](RU-UO-Topic-containers)

Возвращает содержимое контейнера с ID в виде массива записей TContentItemData .

<a id="api-uo-getdex"></a>
### [UO.GetDex](RU-UO-Topic-character#uo-getdex)

[Персонаж](RU-UO-Topic-character)

Reads Dexterity from `PlayerMobile`. `UO.GetDex()` is equivalent to reading the active player's value. `UO.GetDex(self)` reads the same value.

<a id="api-uo-getdir"></a>
### [UO.GetDir](RU-UO-Topic-movement#uo-getdir)

[Движение](RU-UO-Topic-movement)

Возвращает параметр обьекта (по умолчанию - персонажа игрока) - направление, от 0 до 7

<a id="api-uo-geteasyuo"></a>
### [UO.GetEasyUO](RU-UO-Topic-profiles-configuration#uo-geteasyuo)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Возвращает значение глобальной переменной EasyUO по её индексу num .

<a id="api-uo-getflags"></a>
### [UO.GetFlags](RU-UO-Topic-items#uo-getflags)

[Предметы](RU-UO-Topic-items)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getflying"></a>
### [UO.GetFlying](RU-UO-Topic-character-Part-2#uo-getflying)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getfrozen"></a>
### [UO.GetFrozen](RU-UO-Topic-character-Part-2#uo-getfrozen)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getgraphic"></a>
### [UO.GetGraphic](RU-UO-Topic-items#uo-getgraphic)

[Предметы](RU-UO-Topic-items)

Возвращает параметр обьекта (по умолчанию - персонажа игрока) - тип обьекта

<a id="api-uo-getinfo"></a>
### [UO.GetInfo](RU-UO-Topic-diagnostics-introspection#uo-getinfo)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

В текущей реализации принимает точную строку "character" и возвращает имя своего персонажа. Для любого другого значения возвращает строку "UNKNOWN". Это не команда окна Info и не универсальный запрос произвольного свойства.

<a id="api-uo-getint"></a>
### [UO.GetInt](RU-UO-Topic-character-Part-2#uo-getint)

[Персонаж](RU-UO-Topic-character)

Reads Intelligence from `PlayerMobile`. `UO.GetInt()` is equivalent to reading the active player's value. `UO.GetInt(self)` reads the same value.

<a id="api-uo-getlocked"></a>
### [UO.GetLocked](RU-UO-Topic-items#uo-getlocked)

[Предметы](RU-UO-Topic-items)

Читает флаг паралича загруженного персонажа: 1 — IsParalyzed установлен, иначе 0. Не проверяет замок сундука или двери.

<a id="api-uo-getmapcell"></a>
### [UO.GetMapCell](RU-UO-Topic-world-geometry#uo-getmapcell)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-getmobile"></a>
### [UO.GetMobile](RU-UO-Topic-mobiles#uo-getmobile)

[Персонажи и существа](RU-UO-Topic-mobiles)

Возвращает детальные данные о мобайле с ID в виде записи TMobileData .

<a id="api-uo-getmobiles"></a>
### [UO.GetMobiles](RU-UO-Topic-mobiles#uo-getmobiles)

[Персонажи и существа](RU-UO-Topic-mobiles)

Перечисляет только загруженные World.Mobiles; обычные объекты Item исключаются. Дополнительные фильтры и ближайший порядок применяются общим ядром поиска.

<a id="api-uo-getname"></a>
### [UO.GetName](RU-UO-Topic-items#uo-getname)

[Предметы](RU-UO-Topic-items)

Возвращает имя объекта с ObjID .

<a id="api-uo-getparalisa"></a>
### [UO.GetParalisa](RU-UO-Topic-character-Part-2#uo-getparalisa)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getparalysed"></a>
### [UO.GetParalysed](RU-UO-Topic-character-Part-2#uo-getparalysed)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getparalyzed"></a>
### [UO.GetParalyzed](RU-UO-Topic-character-Part-2#uo-getparalyzed)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getparent"></a>
### [UO.GetParent](RU-UO-Topic-containers#uo-getparent)

[Контейнеры](RU-UO-Topic-containers)

Возвращает ID родительского контейнера объекта с ObjID .

<a id="api-uo-getprice"></a>
### [UO.GetPrice](RU-UO-Topic-shops-vendors#uo-getprice)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Возвращает цену объекта с ObjID .

<a id="api-uo-getquantity"></a>
### [UO.GetQuantity](RU-UO-Topic-items#uo-getquantity)

[Предметы](RU-UO-Topic-items)

Возвращает размер стека (количество) объекта с ObjID .

<a id="api-uo-getquestarrow"></a>
### [UO.GetQuestArrow](RU-UO-Topic-quests-virtues#uo-getquestarrow)

[Квесты и добродетели](RU-UO-Topic-quests-virtues)

Returns the quest-arrow state directly as [exists, x, y]. This is the C# adaptation of the historical Pascal var/out point.

<a id="api-uo-getresist"></a>
### [UO.GetResist](RU-UO-Topic-character-Part-2#uo-getresist)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getrun"></a>
### [UO.GetRun](RU-UO-Topic-movement#uo-getrun)

[Движение](RU-UO-Topic-movement)

Возвращает параметр обьекта (по умолчанию - персонажа игрока) - бежит ли он.

<a id="api-uo-getstatlockstate"></a>
### [UO.GetStatLockState](RU-UO-Topic-character-Part-3#uo-getstatlockstate)

[Персонаж](RU-UO-Topic-character)

Возвращает состояние блокировки указанной характеристики.

<a id="api-uo-getstr"></a>
### [UO.GetStr](RU-UO-Topic-character-Part-3#uo-getstr)

[Персонаж](RU-UO-Topic-character)

Reads Strength from `PlayerMobile`. `UO.GetStr()` is equivalent to reading the active player's value. `UO.GetStr(self)` reads the same value.

<a id="api-uo-getsurfacez"></a>
### [UO.GetSurfaceZ](RU-UO-Topic-world-geometry#uo-getsurfacez)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Возвращает среднюю высоту поверхности (Z) ландшафтных тайлов в указанной точке карты.

<a id="api-uo-gettitle"></a>
### [UO.GetTitle](RU-UO-Topic-character-Part-3#uo-gettitle)

[Персонаж](RU-UO-Topic-character)

Возвращает титул (суффикс) объекта или мобила с указанным ObjID .

<a id="api-uo-gettooltip"></a>
### [UO.GetTooltip](RU-UO-Topic-items#uo-gettooltip)

[Предметы](RU-UO-Topic-items)

Reads the current Object Property List. If the OPL is not cached yet, C# requests it from the shard and waits up to approximately **200 ms**, polling without blocking the ClassicUO UI thread. If data arrives, the object name and property text are combined into one string.

<a id="api-uo-gettooltiprec"></a>
### [UO.GetTooltipRec](RU-UO-Topic-items#uo-gettooltiprec)

[Предметы](RU-UO-Topic-items)

If structured OPL data is not cached, requests it and waits up to approximately **120 ms** without blocking the UI thread.

<a id="api-uo-getusercodepage"></a>
### [UO.GetUserCodepage](RU-UO-Topic-localization#uo-getusercodepage)

[Локализация](RU-UO-Topic-localization)

Возвращает CodePage кодировки Encoding.Default текущего .NET runtime. Это не переключатель языка клиента и не обещание Windows ANSI-кодировки; современный .NET обычно возвращает UTF-8 (65001).

<a id="api-uo-getword"></a>
### [UO.GetWord](RU-UO-Topic-files-json-data#uo-getword)

[Файлы / JSON / Данные](RU-UO-Topic-files-json-data)

Разбивает строку на слова и возвращает слово с индексом ОТ НУЛЯ. Без delimiter используются пробельные символы, пустые части удаляются. Недоступный индекс возвращает пустую строку.

<a id="api-uo-ground"></a>
### [UO.Ground](RU-UO-Topic-containers#uo-ground)

[Контейнеры](RU-UO-Topic-containers)

Возвращает специальное значение, обозначающее землю как цель или место назначения в методах работы с предметами и поиска.

<a id="api-uo-help"></a>
### [UO.Help](RU-UO-Topic-diagnostics-introspection#uo-help)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Печатает подсказку об использовании UO.* и пути к Manual в настройках C#. Это краткая подсказка, а не загрузка справки из интернета.

<a id="api-uo-helprequest"></a>
### [UO.HelpRequest](RU-UO-Topic-client-ui#uo-helprequest)

[Client UI](RU-UO-Topic-client-ui)

Отправляет серверу запрос на показ окна помощи (аналогично нажатию кнопки «Help» в игровом клиенте).

<a id="api-uo-hex2int"></a>
### [UO.Hex2Int](RU-UO-Topic-conversion-compatibility#uo-hex2int)

[Преобразование и совместимость](RU-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-http-body"></a>
### [UO.HTTP_Body](RU-UO-Topic-http#uo-http_body)

[HTTP](RU-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-http-get"></a>
### [UO.HTTP_Get](RU-UO-Topic-http#uo-http_get)

[HTTP](RU-UO-Topic-http)

Performs an HTTP GET. The one-argument form returns/uses the registered text semantics; the LStream overload writes raw response bytes to a supported C# MemoryStream/File target.

<a id="api-uo-http-header"></a>
### [UO.HTTP_Header](RU-UO-Topic-http#uo-http_header)

[HTTP](RU-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-http-post"></a>
### [UO.HTTP_Post](RU-UO-Topic-http#uo-http_post)

[HTTP](RU-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-info"></a>
### [UO.Info](RU-UO-Topic-diagnostics-introspection#uo-info)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Без аргумента включает локальный прицел для выбора загруженного предмета или персонажа. После выбора открывает окно C# Object Information и выводит информацию в журнал. Форма Info(serial) сразу выводит текст об указанном объекте в журнал и не открывает инспектор. Если интерактивный выбор недоступен, форма без аргумента использует lasttarget. Для земли и статических тайлов служит InfoTile.

<a id="api-uo-infocolor"></a>
### [UO.InfoColor](RU-UO-Topic-diagnostics-introspection#uo-infocolor)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Выводит цвет объекта в журнал в шестнадцатеричном виде 0xHHHH. Без аргумента используется lasttarget; возвращаемого значения нет.

<a id="api-uo-inj2euo"></a>
### [UO.Inj2EUO](RU-UO-Topic-conversion-compatibility#uo-inj2euo)

[Преобразование и совместимость](RU-UO-Topic-conversion-compatibility)

Преобразует 32-битный serial в буквенную запись с основанием 26 (A=0). Serial=0 даёт "A". Обратная функция — EUO2Inj.

<a id="api-uo-inparty"></a>
### [UO.InParty](RU-UO-Topic-party#uo-inparty)

[Группа](RU-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-int"></a>
### [UO.Int](RU-UO-Topic-character-Part-3#uo-int)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-int2hex"></a>
### [UO.Int2Hex](RU-UO-Topic-conversion-compatibility#uo-int2hex)

[Преобразование и совместимость](RU-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-invitetoparty"></a>
### [UO.InviteToParty](RU-UO-Topic-party#uo-invitetoparty)

[Группа](RU-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-isfemale"></a>
### [UO.IsFemale](RU-UO-Topic-character-Part-3#uo-isfemale)

[Персонаж](RU-UO-Topic-character)

true, если для выбранного персонажа или существа установлен флаг женского пола; иначе false.

<a id="api-uo-isflying"></a>
### [UO.IsFlying](RU-UO-Topic-character-Part-3#uo-isflying)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-isfrozen"></a>
### [UO.IsFrozen](RU-UO-Topic-character-Part-3#uo-isfrozen)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-ishouse"></a>
### [UO.IsHouse](RU-UO-Topic-multis-houses#uo-ishouse)

[Мульти и дома](RU-UO-Topic-multis-houses)

Возвращает true , если указанный объект является мульти-объектом (дом, корабль или другая многотайловая структура), иначе false .

<a id="api-uo-ismovable"></a>
### [UO.IsMovable](RU-UO-Topic-items#uo-ismovable)

[Предметы](RU-UO-Topic-items)

Возвращает true , если указанный объект является перемещаемым, иначе false .

<a id="api-uo-isparalysed"></a>
### [UO.IsParalysed](RU-UO-Topic-character-Part-3#uo-isparalysed)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-isparalyzed"></a>
### [UO.IsParalyzed](RU-UO-Topic-character-Part-3#uo-isparalyzed)

[Персонаж](RU-UO-Topic-character)

true, если выбранный персонаж или существо парализовано (заморожено); иначе false.

<a id="api-uo-isrunning"></a>
### [UO.IsRunning](RU-UO-Topic-movement#uo-isrunning)

[Движение](RU-UO-Topic-movement)

true, если выбранный персонаж или существо сейчас бежит; иначе false.

<a id="api-uo-isyellowhits"></a>
### [UO.IsYellowHits](RU-UO-Topic-character-Part-3#uo-isyellowhits)

[Персонаж](RU-UO-Topic-character)

Возвращает true , если у указанного мобайла жёлтая полоса здоровья (указывает на неуязвимость или особый статус), иначе false .

<a id="api-uo-keypress"></a>
### [UO.KeyPress](RU-UO-Topic-mouse-keyboard#uo-keypress)

[Мышь и клавиатура](RU-UO-Topic-mouse-keyboard)

Эмулирует нажатие клавиши по Windows virtual-key коду. Необязательные count и delay задают число повторений и задержку после каждого нажатия: по умолчанию 1 и 105 мс. Press является алиасом KeyPress. Ввод получает активное окно ОС; команда сама не активирует клиент.

<a id="api-uo-launch"></a>
### [UO.Launch](RU-UO-Topic-scripts-runtime#uo-launch)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Запускает внешнюю программу filename с параметрами parameter

<a id="api-uo-light"></a>
### [UO.Light](RU-UO-Topic-sound-visual-environment#uo-light)

[Sound & Visual Environment](RU-UO-Topic-sound-visual-environment)

Изменяет освещение в игре.

<a id="api-uo-lineid"></a>
### [UO.LineID](RU-UO-Topic-journal#uo-lineid)

[Journal](RU-UO-Topic-journal)

Возвращает серийный номер (ID) говорящего из последней найденной записи журнала.

<a id="api-uo-lineindex"></a>
### [UO.LineIndex](RU-UO-Topic-journal#uo-lineindex)

[Journal](RU-UO-Topic-journal)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-linename"></a>
### [UO.LineName](RU-UO-Topic-journal#uo-linename)

[Journal](RU-UO-Topic-journal)

Возвращает имя говорящего из последней найденной записи журнала.

<a id="api-uo-losoptions"></a>
### [UO.LOSOptions](RU-UO-Topic-world-geometry-Part-2#uo-losoptions)

[Мир и геометрия](RU-UO-Topic-world-geometry)

`LOSOptions` is no longer a state-only setting. `UO.CheckLOS(...)` consumes the current value on every check. The C# implementation evaluates the currently loaded ClassicUO map, land, static, multi and world-item tile data. Walls and impassable tiles block LOS; RunUO mode also respects `NoShoot`; POL can opt into `NoShoot` and window-through behavior with the flags above.

<a id="api-uo-mfgi"></a>
### [UO.MFGI](RU-UO-Topic-search-Part-2#uo-mfgi)

[Поиск](RU-UO-Topic-search)

Выводит текущий список найденных serial через | в формате 0xXXXXXXXX. Не запускает новый поиск.

<a id="api-uo-mobilecanberenamed"></a>
### [UO.MobileCanBeRenamed](RU-UO-Topic-mobiles#uo-mobilecanberenamed)

[Персонажи и существа](RU-UO-Topic-mobiles)

Возвращает true , если указанный мобайл может быть переименован (например, пет или фолловер), иначе false .

<a id="api-uo-morph"></a>
### [UO.Morph](RU-UO-Topic-client-ui#uo-morph)

[Client UI](RU-UO-Topic-client-ui)

Меняет тело вашего персонажа на указаный тип.

<a id="api-uo-msg"></a>
### [UO.Msg](RU-UO-Topic-speech-chat#uo-msg)

[Речь и чат](RU-UO-Topic-speech-chat)

Выводит текст на сервер.

<a id="api-uo-opendoor"></a>
### [UO.OpenDoor](RU-UO-Topic-movement-Part-2#uo-opendoor)

[Движение](RU-UO-Topic-movement)

Отправляет серверу запрос на открытие двери перед персонажем.

<a id="api-uo-paralyzed"></a>
### [UO.Paralyzed](RU-UO-Topic-character-Part-4#uo-paralyzed)

[Персонаж](RU-UO-Topic-character)

Возвращает true , если собственный персонаж в данный момент парализован (заморожен), иначе false .

<a id="api-uo-partyacceptinvite"></a>
### [UO.PartyAcceptInvite](RU-UO-Topic-party#uo-partyacceptinvite)

[Группа](RU-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partycanlootme"></a>
### [UO.PartyCanLootMe](RU-UO-Topic-party#uo-partycanlootme)

[Группа](RU-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partydeclineinvite"></a>
### [UO.PartyDeclineInvite](RU-UO-Topic-party#uo-partydeclineinvite)

[Группа](RU-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partyleave"></a>
### [UO.PartyLeave](RU-UO-Topic-party#uo-partyleave)

[Группа](RU-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-picking"></a>
### [UO.Picking](RU-UO-Topic-items-Part-2#uo-picking)

[Предметы](RU-UO-Topic-items)

Возвращает 1, если курсор клиента удерживает поднятый предмет, иначе 0. Это состояние операции переноса, не состояние target.

<a id="api-uo-playwav"></a>
### [UO.PlayWav](RU-UO-Topic-sound-visual-environment#uo-playwav)

[Sound & Visual Environment](RU-UO-Topic-sound-visual-environment)

Воспроизводит WAV-файл асинхронно.

<a id="api-uo-predictedx"></a>
### [UO.PredictedX](RU-UO-Topic-movement-Part-2#uo-predictedx)

[Движение](RU-UO-Topic-movement)

Возвращает предсказанную координату X персонажа на основе текущей траектории движения.

<a id="api-uo-predictedy"></a>
### [UO.PredictedY](RU-UO-Topic-movement-Part-2#uo-predictedy)

[Движение](RU-UO-Topic-movement)

Возвращает предсказанную координату Y персонажа на основе текущей траектории движения.

<a id="api-uo-predictedz"></a>
### [UO.PredictedZ](RU-UO-Topic-movement-Part-2#uo-predictedz)

[Движение](RU-UO-Topic-movement)

Возвращает предсказанную координату Z (высоту) персонажа на основе текущей траектории движения.

<a id="api-uo-press"></a>
### [UO.Press](RU-UO-Topic-mouse-keyboard#uo-press)

[Мышь и клавиатура](RU-UO-Topic-mouse-keyboard)

Эмулирует нажатие клавиши по Windows virtual-key коду. Необязательные count и delay задают число повторений и задержку после каждого нажатия: по умолчанию 1 и 105 мс. Press является алиасом KeyPress. Ввод получает активное окно ОС; команда сама не активирует клиент.

<a id="api-uo-proxyip"></a>
### [UO.ProxyIP](RU-UO-Topic-proxy#uo-proxyip)

[Прокси](RU-UO-Topic-proxy)

Reports proxy state only. It deliberately does **not** return the game-server IP as a fake proxy address.

<a id="api-uo-proxyport"></a>
### [UO.ProxyPort](RU-UO-Topic-proxy#uo-proxyport)

[Прокси](RU-UO-Topic-proxy)

Reports proxy state only and does not mirror the game-server port.

<a id="api-uo-questrequest"></a>
### [UO.QuestRequest](RU-UO-Topic-quests-virtues#uo-questrequest)

[Квесты и добродетели](RU-UO-Topic-quests-virtues)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-random"></a>
### [UO.Random](RU-UO-Topic-files-json-data#uo-random)

[Файлы / JSON / Данные](RU-UO-Topic-files-json-data)

Возвращает случайное целое число в диапазоне 0..maxnumber

<a id="api-uo-rename"></a>
### [UO.Rename](RU-UO-Topic-mobiles#uo-rename)

[Персонажи и существа](RU-UO-Topic-mobiles)

Посылает запрос переименования персонажа mobile в newName. Сервер решает, разрешено ли переименование. Команда ничего не возвращает.

<a id="api-uo-renamemobile"></a>
### [UO.RenameMobile](RU-UO-Topic-mobiles#uo-renamemobile)

[Персонажи и существа](RU-UO-Topic-mobiles)

Отправляет серверу запрос на переименование указанного мобайла.

<a id="api-uo-requeststats"></a>
### [UO.RequestStats](RU-UO-Topic-character-Part-4#uo-requeststats)

[Персонаж](RU-UO-Topic-character)

Отправляет серверу пакет запроса статуса для указанного мобайла.

<a id="api-uo-resend"></a>
### [UO.Resend](RU-UO-Topic-client-connection#uo-resend)

[Клиент и подключение](RU-UO-Topic-client-connection)

Обновляет как минимум точные координаты персонажа, а на многих шардах так же окружающие предметы.

<a id="api-uo-salute"></a>
### [UO.Salute](RU-UO-Topic-speech-chat#uo-salute)

[Речь и чат](RU-UO-Topic-speech-chat)

Выполняет анимацию салюта (эмоцию) персонажем.

<a id="api-uo-scanint"></a>
### [UO.ScanInt](RU-UO-Topic-conversion-compatibility#uo-scanint)

[Преобразование и совместимость](RU-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-set"></a>
### [UO.Set](RU-UO-Topic-profiles-configuration#uo-set)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

В этой реализации изменяет только три именованные настройки: finddistance (расстояние поиска), grabdelay (задержка переноса в мс), equipfordress (режим экипировки при Dress). Имена сравниваются без учёта регистра. Числовая и строковая перегрузки используют один путь; строка поддерживает 0x/0X, неверное число превращается в 0. Неизвестное имя не меняет настройки и не вызывает ошибку. Это не универсальный setter всех 310 runtime-значений.

<a id="api-uo-setarextparams"></a>
### [UO.SetARExtParams](RU-UO-Topic-character-Part-4#uo-setarextparams)

[Персонаж](RU-UO-Topic-character)

The values are no longer stored as inert runtime-only strings. C# passes them into the actual ClassicUO reconnect selection pipeline:

<a id="api-uo-setarm"></a>
### [UO.SetArm](RU-UO-Topic-character-Part-4#uo-setarm)

[Персонаж](RU-UO-Topic-character)

Запоминает одетое на персонаже вооружение под именем набора Name.

<a id="api-uo-setautobuydelay"></a>
### [UO.SetAutoBuyDelay](RU-UO-Topic-shops-vendors#uo-setautobuydelay)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Устанавливает задержку (в миллисекундах) между автоматическими покупками, запускаемыми AutoBuy / AutoBuyEx .

<a id="api-uo-setautoselldelay"></a>
### [UO.SetAutoSellDelay](RU-UO-Topic-shops-vendors#uo-setautoselldelay)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Устанавливает задержку (в миллисекундах) между автоматическими продажами, запускаемыми AutoSell .

<a id="api-uo-setbadlocation"></a>
### [UO.SetBadLocation](RU-UO-Topic-search-Part-2#uo-setbadlocation)

[Поиск](RU-UO-Topic-search)

Помечает тайл карты как непроходимый для системы поиска пути.

<a id="api-uo-setcatchbag"></a>
### [UO.SetCatchBag](RU-UO-Topic-containers#uo-setcatchbag)

[Контейнеры](RU-UO-Topic-containers)

Назначает контейнер в качестве «catch bag» — все предметы, получаемые персонажем (добыча, обмен и т.д.), автоматически перемещаются в этот контейнер.

<a id="api-uo-setdefault"></a>
### [UO.SetDefault](RU-UO-Topic-profiles-configuration#uo-setdefault)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Команда служит для установки руны по умолчанию в стандартном рунбуке.

<a id="api-uo-seteasyuo"></a>
### [UO.SetEasyUO](RU-UO-Topic-profiles-configuration#uo-seteasyuo)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Записывает значение в общий реестр EasyUO (только Windows).

<a id="api-uo-setevent"></a>
### [UO.SetEvent](RU-UO-Topic-scripts-runtime#uo-setevent)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Registers or removes a legacy C# event handler. Registration captures the current state and does **not** execute the handler immediately. Supported live events are `SeeNewPlayer`, `Death`, `ChangeHitPoints`, `ChangeMana`, and `ChangeStamina`; they are evaluated while the script yields through `UO.Wait`. `repeat=false/0` is one-shot and is automatically disabled after the first matching transition; `repeat=true/1` remains armed. For historical compatibility, a non-numeric third argument such as `'exec OnChange'` is treated as the handler name and enables repeating mode.

<a id="api-uo-seteventproc"></a>
### [UO.SetEventProc](RU-UO-Topic-scripts-runtime#uo-seteventproc)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Registers a repeating handler through the same live-state event engine as `UO.SetEvent`. `Procname=''` unregisters the event. Registration does not execute the handler immediately; the handler is evaluated on subsequent `UO.Wait` yields when the documented event transition occurs.

<a id="api-uo-setrec"></a>
### [UO.SetRec](RU-UO-Topic-record-playback#uo-setrec)

[Запись/Воспроизведение](RU-UO-Topic-record-playback)

`UO.SetRec()` is the one-shot recorder. It clears the previous recording, arms capture, then lets the next compatible legacy `UO.*` command execute normally while storing the command name together with its typed arguments. The recorder disarms immediately after that one capture; `UO.UseRec()` replays the saved action.

<a id="api-uo-setseason"></a>
### [UO.SetSeason](RU-UO-Topic-sound-visual-environment#uo-setseason)

[Sound & Visual Environment](RU-UO-Topic-sound-visual-environment)

Устанавливает сезон согласно season_num: 0 - по умолчанию (текущий) 1 - spring (весна) 2 - summer (лето) 3 - fall (осень) 4 - winter (зима) 5 - desolation (засуха)

<a id="api-uo-setshowz"></a>
### [UO.SetShowZ](RU-UO-Topic-client-ui#uo-setshowz)

[Client UI](RU-UO-Topic-client-ui)

Сохраняет локальный флаг showZ (0/1). В  этот флаг не подключён к отрисовке: команда сама не включает отображение высоты. Не следует описывать её как действующий переключатель UI.

<a id="api-uo-setsilentmode"></a>
### [UO.SetSilentMode](RU-UO-Topic-client-ui#uo-setsilentmode)

[Client UI](RU-UO-Topic-client-ui)

Controls automatic diagnostic output to the Info Window. When silent mode is disabled (`false`), Gump description/query helpers may both return their data and mirror the lines into the Info Window. When silent mode is enabled (`true`), those helpers return data without automatic Info Window output.

<a id="api-uo-setstatlockstate"></a>
### [UO.SetStatLockState](RU-UO-Topic-character-Part-4#uo-setstatlockstate)

[Персонаж](RU-UO-Topic-character)

Отправляет серверу запрос на изменение состояния блокировки характеристики персонажа.

<a id="api-uo-setstatstate"></a>
### [UO.SetStatState](RU-UO-Topic-character-Part-4#uo-setstatstate)

[Персонаж](RU-UO-Topic-character)

Алиас для SetStatLockState .

<a id="api-uo-shardname"></a>
### [UO.ShardName](RU-UO-Topic-client-connection#uo-shardname)

[Клиент и подключение](RU-UO-Topic-client-connection)

Возвращает имя шарда, к которому персонаж сейчас подключён (или был подключён последним).

<a id="api-uo-shutdownwindows"></a>
### [UO.ShutdownWindows](RU-UO-Topic-conversion-compatibility#uo-shutdownwindows)

[Преобразование и совместимость](RU-UO-Topic-conversion-compatibility)

Зарегистрированное совместимое имя, выполнение которого в ClassicUO явно запрещено: выбрасывает NativeSubrutineException. Windows не выключается. Не используйте как рабочую команду завершения системы.

<a id="api-uo-snap"></a>
### [UO.Snap](RU-UO-Topic-client-ui#uo-snap)

[Client UI](RU-UO-Topic-client-ui)

Сохраняет снимок клиента через TakeScreenshot. Без аргументов выбираются стандартное имя, quality=100 и includeUi=1. quality ограничивается 1–100; includeUi определяет включение интерфейса. Возвращает результат клиентской операции сохранения.

<a id="api-uo-snoop"></a>
### [UO.Snoop](RU-UO-Topic-skills#uo-snoop)

[Навыки](RU-UO-Topic-skills)

Открывает пустой контейнер, аналогичный Object, или показаному прицелом если параметры не указаны.

<a id="api-uo-sound"></a>
### [UO.Sound](RU-UO-Topic-sound-visual-environment#uo-sound)

[Sound & Visual Environment](RU-UO-Topic-sound-visual-environment)

Проигрывает игровой звук согласно номеру sndnumber.

<a id="api-uo-stealthcnt"></a>
### [UO.StealthCnt](RU-UO-Topic-skills#uo-stealthcnt)

[Навыки](RU-UO-Topic-skills)

Возвращает количество шагов, которые сделал персонаж в скрытном (Stealth) режиме.

<a id="api-uo-stealthinfo"></a>
### [UO.ClientInfo](RU-UO-Topic-diagnostics-introspection#uo-clientinfo)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Returns information about the actual product version and embedded ClassicUO / BadNewbie / C# IDE runtime as `[productName, productVersion, clientPath]`. The version is sourced from the current C# IDE product version instead of the old hard-coded compatibility value `1.0`.

<a id="api-uo-Convert.ToString"></a>
### UO.Str

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksanim"></a>
### [UO.TicksAnim](RU-UO-Topic-sound-visual-environment#uo-ticksanim)

[Sound & Visual Environment](RU-UO-Topic-sound-visual-environment)

Возвращает сохранённую метку Timer в десятых долях секунды. В этой реализации она обновляется, в частности, при успешной проверке Move(). Это не отдельный счётчик кадров анимации.

<a id="api-uo-ticksuse"></a>
### [UO.TicksUse](RU-UO-Topic-items-Part-2#uo-ticksuse)

[Предметы](RU-UO-Topic-items)

Возвращает сохранённую метку UO.Timer для применения объекта. Единица — десятая доля секунды.

<a id="api-uo-togglefly"></a>
### [UO.ToggleFly](RU-UO-Topic-character-Part-4#uo-togglefly)

[Персонаж](RU-UO-Topic-character)

Переключает режим полёта для персонажа-Гаргульи.

<a id="api-uo-unsetarm"></a>
### [UO.UnsetArm](RU-UO-Topic-character-Part-5#uo-unsetarm)

[Персонаж](RU-UO-Topic-character)

Убирает из памяти запомненый набор вооружения Name.

<a id="api-uo-unsetcatchbag"></a>
### [UO.UnsetCatchBag](RU-UO-Topic-containers#uo-unsetcatchbag)

[Контейнеры](RU-UO-Topic-containers)

Сбрасывает текущий «catch bag».

<a id="api-uo-usefromground"></a>
### [UO.UseFromGround](RU-UO-Topic-items-Part-2#uo-usefromground)

[Предметы](RU-UO-Topic-items)

Ищет объект указанного типа и цвета на земле, затем использует (double-click) его.

<a id="api-uo-useotherpaperdollscroll"></a>
### [UO.UseOtherPaperdollScroll](RU-UO-Topic-character-Part-5#uo-useotherpaperdollscroll)

[Персонаж](RU-UO-Topic-character)

Открывает скролл статуса персонажа (Character Status, из окна папердолла) для указанного мобайла.

<a id="api-uo-useproxy"></a>
### [UO.UseProxy](RU-UO-Topic-proxy#uo-useproxy)

[Прокси](RU-UO-Topic-proxy)

Compatibility query for proxy mode. The current ClassicUO/C# embedded runtime does not expose a separate proxy transport, so this returns `0` rather than pretending the normal game connection is a proxy.

<a id="api-uo-userec"></a>
### [UO.UseRec](RU-UO-Topic-record-playback#uo-userec)

[Запись/Воспроизведение](RU-UO-Topic-record-playback)

Replays the command and typed arguments stored by the `UO.SetRec()` recorder through the same legacy compatibility dispatcher. Replay does not consume the recording, so the same action can be executed repeatedly. If no valid recording exists, `UO.UseRec()` performs no action and reports the missing recording in a connected client.

<a id="api-uo-useselfpaperdollscroll"></a>
### [UO.UseSelfPaperdollScroll](RU-UO-Topic-character-Part-5#uo-useselfpaperdollscroll)

[Персонаж](RU-UO-Topic-character)

Открывает скролл статуса персонажа (Character Status, из окна папердолла) для текущего персонажа.

<a id="api-uo-usevirtue"></a>
### [UO.UseVirtue](RU-UO-Topic-quests-virtues#uo-usevirtue)

[Квесты и добродетели](RU-UO-Topic-quests-virtues)

Активирует указанную добродетель.

<a id="api-uo-version"></a>
### [UO.Version](RU-UO-Topic-diagnostics-introspection#uo-version)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Prints the real C# product version from the active ClassicUO / BadNewbie / C# IDE client. The value is sourced from the live product-version bridge and is not a hard-coded compatibility placeholder.
