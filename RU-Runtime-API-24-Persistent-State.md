[Українська](Runtime-API-24-Persistent-State) · [Русский](RU-Runtime-API-24-Persistent-State) · [English](EN-Runtime-API-24-Persistent-State) · [Deutsch](DE-Runtime-API-24-Persistent-State) · [Français](FR-Runtime-API-24-Persistent-State) · [Italiano](IT-Runtime-API-24-Persistent-State) · [Español](ES-Runtime-API-24-Persistent-State) · [繁體中文](ZH-TW-Runtime-API-24-Persistent-State) · [日本語](JA-Runtime-API-24-Persistent-State) · [한국어](KO-Runtime-API-24-Persistent-State)

# Runtime API — Постоянное состояние

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-adddir"></a>
### [UO.AddDir](RU-UO-Topic-movement#uo-adddir)

[Движение](RU-UO-Topic-movement)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-addfigure"></a>
### [UO.AddFigure](RU-UO-Topic-client-ui#uo-addfigure)

[Client UI](RU-UO-Topic-client-ui)

Добавляет локальную фигуру на карту мира ClassicUO и возвращает её идентификатор. Фигура хранится на стороне клиента, игровой сервер не уведомляется.


<a id="api-uo-addgate"></a>
### [UO.AddGate](RU-UO-Topic-magic#uo-addgate)

[Магия](RU-UO-Topic-magic)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-alarm"></a>
### [UO.Alarm](RU-UO-Topic-sound-visual-environment#uo-alarm)

[Sound & Visual Environment](RU-UO-Topic-sound-visual-environment)

Печатает слово Alarm в локальный системный журнал ClassicUO. Используйте как заметку о наступившем условии в скрипте.

<a id="api-uo-alwaysrun"></a>
### [UO.AlwaysRun](RU-UO-Topic-movement#uo-alwaysrun)

[Движение](RU-UO-Topic-movement)

Читает или меняет настройку постоянного бега текущего профиля ClassicUO.


<a id="api-uo-apinameexists"></a>
### [UO.ApiNameExists](RU-UO-Topic-diagnostics-introspection#uo-apinameexists)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Проверяет регистрацию имени вызываемой нативной функции.


<a id="api-uo-apiparameterexists"></a>
### [UO.ApiParameterExists](RU-UO-Topic-diagnostics-introspection#uo-apiparameterexists)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Проверяет регистрацию значения runtime или именованного объекта.


<a id="api-uo-apisignatureexists"></a>
### [UO.ApiSignatureExists](RU-UO-Topic-diagnostics-introspection#uo-apisignatureexists)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Проверяет регистрацию имени с заданным числом аргументов.


<a id="api-uo-arm"></a>
### [UO.Arm](RU-UO-Topic-character#uo-arm)

[Персонаж](RU-UO-Topic-character)

Восстанавливает ранее сохранённый именованный набор оружия и щита.


<a id="api-uo-autobuy"></a>
### [UO.AutoBuy](RU-UO-Topic-shops-vendors#uo-autobuy)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Создаёт, обновляет либо удаляет правило автоматической покупки в основном списке Default текущего профиля BadNewbie. Команда настраивает будущую обработку предложения NPC-продавца; сама не произносит buy/sell, не открывает магазин и не подтверждает сделку. Полный порядок действий: [списки магазина](RU-Shop-Lists).


<a id="api-uo-autobuyex"></a>
### [UO.AutoBuyEx](RU-UO-Topic-shops-vendors#uo-autobuyex)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Создаёт, обновляет либо удаляет правило автоматической покупки в основном списке Default текущего профиля BadNewbie. Команда настраивает будущую обработку предложения NPC-продавца; сама не произносит buy/sell, не открывает магазин и не подтверждает сделку. Полный порядок действий: [списки магазина](RU-Shop-Lists).


<a id="api-uo-autosell"></a>
### [UO.AutoSell](RU-UO-Topic-shops-vendors#uo-autosell)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Создаёт, обновляет либо удаляет правило автоматической продажи в основном списке Default текущего профиля BadNewbie. Команда настраивает будущую обработку предложения NPC-продавца; сама не произносит buy/sell, не открывает магазин и не подтверждает сделку. Полный порядок действий: [списки магазина](RU-Shop-Lists).


<a id="api-uo-bandageself"></a>
### [UO.BandageSelf](RU-UO-Topic-combat#uo-bandageself)

[Бой](RU-UO-Topic-combat)

Ставит персонажа в качестве UO.Wait-target и использует на себе бинт типа `0x0E21`, выбранный из рюкзака. Операция отправляется клиентом и выполняется сервером асинхронно.


<a id="api-uo-booksetheader"></a>
### [UO.BookSetHeader](RU-UO-Topic-books#uo-booksetheader)

[Книги](RU-UO-Topic-books)

Задаёт заголовок и автора открытой редактируемой книги.


<a id="api-uo-bow"></a>
### [UO.Bow](RU-UO-Topic-speech-chat#uo-bow)

[Речь и чат](RU-UO-Topic-speech-chat)

Отправляет действие персонажа bow через GameActions.EmoteAction.


<a id="api-uo-buy"></a>
### [UO.Buy](RU-UO-Topic-shops-vendors#uo-buy)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Создаёт, обновляет либо удаляет правило автоматической покупки в основном списке Default текущего профиля BadNewbie. Команда настраивает будущую обработку предложения NPC-продавца; сама не произносит buy/sell, не открывает магазин и не подтверждает сделку. Полный порядок действий: [списки магазина](RU-Shop-Lists).


<a id="api-uo-canchangename"></a>
### [UO.CanChangeName](RU-UO-Topic-mobiles#uo-canchangename)

[Персонажи и существа](RU-UO-Topic-mobiles)

Проверяет известный клиенту признак возможности переименовать mobile.


<a id="api-uo-checklag"></a>
### [UO.CheckLag](RU-UO-Topic-client-connection#uo-checklag)

[Клиент и подключение](RU-UO-Topic-client-connection)

Проверяет, получен ли свежий ответ игрового сервера за отведённое время. Удобна перед продолжением скрипта после сетевой задержки.


<a id="api-uo-checklos"></a>
### [UO.CheckLOS](RU-UO-Topic-world-geometry#uo-checklos)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Проверяет локальную проходимость линии между двумя точками карты через CheckPortableLineOfSight.


<a id="api-uo-circletrans"></a>
### [UO.CircleTrans](RU-UO-Topic-client-ui#uo-circletrans)

[Client UI](RU-UO-Topic-client-ui)

Читает или меняет настройку круга прозрачности активного профиля.


<a id="api-uo-clearfigures"></a>
### [UO.ClearFigures](RU-UO-Topic-client-ui#uo-clearfigures)

[Client UI](RU-UO-Topic-client-ui)

Удаляет все пользовательские фигуры карты и их записи runtime.


<a id="api-uo-clearinfowindow"></a>
### [UO.ClearInfoWindow](RU-UO-Topic-client-ui#uo-clearinfowindow)

[Client UI](RU-UO-Topic-client-ui)

Очищает строки клиентского текстового окна.


<a id="api-uo-closeuo"></a>
### [UO.CloseUO](RU-UO-Topic-client-connection#uo-closeuo)

[Клиент и подключение](RU-UO-Topic-client-connection)

Запрашивает выход текущего приложения клиента через Client.Game.Exit.


<a id="api-uo-concolor"></a>
### [UO.ConColor](RU-UO-Topic-client-ui#uo-concolor)

[Client UI](RU-UO-Topic-client-ui)

Задаёт UO hue для последующих системных сообщений данного скриптового runtime.


<a id="api-uo-connect"></a>
### [UO.Connect](RU-UO-Topic-client-connection#uo-connect)

[Клиент и подключение](RU-UO-Topic-client-connection)

Запрашивает подключение или переподключение текущей клиентской сессии.


<a id="api-uo-consoleentryreply"></a>
### [UO.ConsoleEntryReply](RU-UO-Topic-menus-context-menus#uo-consoleentryreply)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Отвечает текстом на активный серверный prompt через MessageManager.SendServerPromptResponse.


<a id="api-uo-consoleentryunicodereply"></a>
### [UO.ConsoleEntryUnicodeReply](RU-UO-Topic-menus-context-menus#uo-consoleentryunicodereply)

[Меню и контекстные меню](RU-UO-Topic-menus-context-menus)

Отвечает текстом на активный серверный prompt через MessageManager.SendServerPromptResponse.


<a id="api-uo-convertintegertoflags"></a>
### [UO.ConvertIntegerToFlags](RU-UO-Topic-world-geometry#uo-convertintegertoflags)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Разбирает числовую маску tile flags в массив имён перечисления TileFlag.


<a id="api-uo-disarm"></a>
### [UO.Disarm](RU-UO-Topic-character#uo-disarm)

[Персонаж](RU-UO-Topic-character)

Снимает оружие и щит из рук: слои 1 и 2. Одежду не затрагивает.


<a id="api-uo-disconnect"></a>
### [UO.Disconnect](RU-UO-Topic-client-connection#uo-disconnect)

[Клиент и подключение](RU-UO-Topic-client-connection)

Отключает текущий или устанавливаемый транспорт клиента и готовит скрипты к переподключению.


<a id="api-uo-dismount"></a>
### [UO.Dismount](RU-UO-Topic-character#uo-dismount)

[Персонаж](RU-UO-Topic-character)

Слезть с коня, причём в бекпак положить "седло" - обьект связаный с лошадью, см.

<a id="api-uo-dist"></a>
### [UO.Dist](RU-UO-Topic-world-geometry#uo-dist)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Вычисляет расстояние в клетках между двумя мировыми точками: наибольшую из абсолютных разностей X и Y.


<a id="api-uo-drag"></a>
### [UO.Drag](RU-UO-Topic-items#uo-drag)

[Предметы](RU-UO-Topic-items)

Поднимает конкретный предмет на курсор; отдельная четырёхаргументная форма перетаскивает мышь в окне Windows.


<a id="api-uo-dump"></a>
### [UO.Dump](RU-UO-Topic-diagnostics-introspection#uo-dump)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Печатает диагностический снимок известного клиенту объекта.


<a id="api-uo-dye"></a>
### [UO.Dye](RU-UO-Topic-items#uo-dye)

[Предметы](RU-UO-Topic-items)

Использует переданный предмет окраски; при втором аргументе заранее ставит объектную UO.Wait-target.


<a id="api-uo-emoteaction"></a>
### [UO.EmoteAction](RU-UO-Topic-speech-chat#uo-emoteaction)

[Речь и чат](RU-UO-Topic-speech-chat)

Отправляет строковое имя действия/анимации персонажа в GameActions.EmoteAction.


<a id="api-uo-euo2id"></a>
### [UO.EUO2ID](RU-UO-Topic-conversion-compatibility#uo-euo2id)

[Преобразование и совместимость](RU-UO-Topic-conversion-compatibility)

Декодирует буквенную запись EasyUO по основанию 26 с A=0.


<a id="api-uo-euo2inj"></a>
### [UO.EUO2Inj](RU-UO-Topic-conversion-compatibility#uo-euo2inj)

[Преобразование и совместимость](RU-UO-Topic-conversion-compatibility)

Декодирует буквенную запись EasyUO по основанию 26 с A=0.


<a id="api-uo-exists"></a>
### [UO.Exists](RU-UO-Topic-items#uo-exists)

[Предметы](RU-UO-Topic-items)

Проверяет наличие не удалённого объекта в локальном мире клиента.


<a id="api-uo-extendedinfo"></a>
### [UO.ExtendedInfo](RU-UO-Topic-diagnostics-introspection#uo-extendedinfo)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Возвращает четыре поля текущей клиентской конфигурации соединения.


<a id="api-uo-fillinfowindow"></a>
### [UO.FillInfoWindow](RU-UO-Topic-client-ui#uo-fillinfowindow)

[Client UI](RU-UO-Topic-client-ui)

Добавляет одну строку в текстовое окно и показывает его.


<a id="api-uo-fillnewwindow"></a>
### [UO.FillNewWindow](RU-UO-Topic-client-ui#uo-fillnewwindow)

[Client UI](RU-UO-Topic-client-ui)

Очищает текстовое окно, добавляет одну строку и показывает его.


<a id="api-uo-filterspeech"></a>
### [UO.FilterSpeech](RU-UO-Topic-speech-chat#uo-filterspeech)

[Речь и чат](RU-UO-Topic-speech-chat)

Включает или выключает клиентский фильтр речи.


<a id="api-uo-filterweather"></a>
### [UO.FilterWeather](RU-UO-Topic-sound-visual-environment#uo-filterweather)

[Sound & Visual Environment](RU-UO-Topic-sound-visual-environment)

Включает или выключает клиентский фильтр погоды.


<a id="api-uo-flying"></a>
### [UO.Flying](RU-UO-Topic-character#uo-flying)

[Персонаж](RU-UO-Topic-character)

Проверяет, летит ли сейчас персонаж. Обычно это нужно для Gargoyle: например, перед запуском маршрута или перед запросом включения полёта. Без аргумента отвечает на вопрос «мой персонаж сейчас летит?». Команда только читает состояние: она не включает полёт, не приземляет и не двигает персонажа.


<a id="api-uo-fontcolor"></a>
### [UO.FontColor](RU-UO-Topic-client-ui#uo-fontcolor)

[Client UI](RU-UO-Topic-client-ui)

Устанавливает hue последующих локальных UO.UOAMessage данного скрипта. Не меняет цвет речи персонажа, обычного UO.Print, InfoFindList или тему IDE.


<a id="api-uo-forget"></a>
### [UO.Forget](RU-UO-Topic-items#uo-forget)

[Предметы](RU-UO-Topic-items)

Без сообщения удаляет сохранённое имя из runtime Objects.


<a id="api-uo-foundedparamid"></a>
### [UO.FoundedParamId](RU-UO-Topic-journal#uo-foundedparamid)

[Journal](RU-UO-Topic-journal)

Возвращает номер совпавшей альтернативы поискового шаблона.


<a id="api-uo-frozen"></a>
### [UO.Frozen](RU-UO-Topic-character#uo-frozen)

[Персонаж](RU-UO-Topic-character)

Проверяет известный клиенту флаг паралича персонажа.


<a id="api-uo-funrunning"></a>
### [UO.FunRunning](RU-UO-Topic-scripts-runtime#uo-funrunning)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Проверяет, выполняется ли зарегистрированный C#-callback с указанным именем. Результат 1 включает ручную паузу; завершённая либо отменяющаяся задача даёт 0.


<a id="api-uo-gameserveripstring"></a>
### [UO.GameServerIPString](RU-UO-Topic-client-connection#uo-gameserveripstring)

[Клиент и подключение](RU-UO-Topic-client-connection)

Читает настроенный адрес сервера из глобальных настроек клиента.


<a id="api-uo-getaltname"></a>
### [UO.GetAltName](RU-UO-Topic-items#uo-getaltname)

[Предметы](RU-UO-Topic-items)

Читает известный клиенту титул персонажа: например, профессию или подпись после имени.


<a id="api-uo-getautobuydelay"></a>
### [UO.GetAutoBuyDelay](RU-UO-Topic-shops-vendors#uo-getautobuydelay)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Читает текущую задержку автоматической покупки из профиля клиента.


<a id="api-uo-getautoselldelay"></a>
### [UO.GetAutoSellDelay](RU-UO-Topic-shops-vendors#uo-getautoselldelay)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Читает текущую задержку автоматической продажи из профиля клиента.


<a id="api-uo-getbuffbarinfo"></a>
### [UO.GetBuffBarInfo](RU-UO-Topic-buffs-effects#uo-getbuffbarinfo)

[Баффы и эффекты](RU-UO-Topic-buffs-effects)

Возвращает снимок buff icons текущего персонажа.


<a id="api-uo-getcliloc"></a>
### [UO.GetCliloc](RU-UO-Topic-localization#uo-getcliloc)

[Локализация](RU-UO-Topic-localization)

Читает готовый текст свойств объекта из OPL. GetTooltip и GetCliloc являются синонимами.


<a id="api-uo-getclilocbyid"></a>
### [UO.GetClilocByID](RU-UO-Topic-localization#uo-getclilocbyid)

[Локализация](RU-UO-Topic-localization)

Переводит шаблон cliloc из игровых файлов и подставляет переданные параметры.


<a id="api-uo-getcolor"></a>
### [UO.GetColor](RU-UO-Topic-items#uo-getcolor)

[Предметы](RU-UO-Topic-items)

Читает hue объекта и форматирует его как шестнадцатеричную строку.


<a id="api-uo-getcontent"></a>
### [UO.GetContent](RU-UO-Topic-containers#uo-getcontent)

[Контейнеры](RU-UO-Topic-containers)

Читает прямое содержимое контейнера или загруженные предметы на земле.


<a id="api-uo-getdex"></a>
### [UO.GetDex](RU-UO-Topic-character#uo-getdex)

[Персонаж](RU-UO-Topic-character)

Читает текущую ловкость (Dexterity, DEX) персонажа.


<a id="api-uo-getdir"></a>
### [UO.GetDir](RU-UO-Topic-movement#uo-getdir)

[Движение](RU-UO-Topic-movement)

Читает направление персонажа из модели клиента.


<a id="api-uo-geteasyuo"></a>
### [UO.GetEasyUO](RU-UO-Topic-profiles-configuration#uo-geteasyuo)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Читает строку из пользовательского Windows registry EasyUO.


<a id="api-uo-getflags"></a>
### [UO.GetFlags](RU-UO-Topic-items#uo-getflags)

[Предметы](RU-UO-Topic-items)

Читает битовую маску Entity.Flags из локального известного объекта.


<a id="api-uo-getflying"></a>
### [UO.GetFlying](RU-UO-Topic-character-Part-2#uo-getflying)

[Персонаж](RU-UO-Topic-character)

Проверяет, летит ли сейчас персонаж. Обычно это нужно для Gargoyle: например, перед запуском маршрута или перед запросом включения полёта. Без аргумента отвечает на вопрос «мой персонаж сейчас летит?». Команда только читает состояние: она не включает полёт, не приземляет и не двигает персонажа.


<a id="api-uo-getfrozen"></a>
### [UO.GetFrozen](RU-UO-Topic-character-Part-2#uo-getfrozen)

[Персонаж](RU-UO-Topic-character)

Проверяет известный клиенту флаг паралича персонажа.


<a id="api-uo-getgraphic"></a>
### [UO.GetGraphic](RU-UO-Topic-items#uo-getgraphic)

[Предметы](RU-UO-Topic-items)

Читает graphic предмета или body персонажа и возвращает его в шестнадцатеричном тексте.


<a id="api-uo-getinfo"></a>
### [UO.GetInfo](RU-UO-Topic-diagnostics-introspection#uo-getinfo)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Возвращает имя персонажа только для точного селектора character.


<a id="api-uo-getint"></a>
### [UO.GetInt](RU-UO-Topic-character-Part-2#uo-getint)

[Персонаж](RU-UO-Topic-character)

Читает текущий интеллект (Intelligence, INT) персонажа.


<a id="api-uo-getlocked"></a>
### [UO.GetLocked](RU-UO-Topic-items#uo-getlocked)

[Предметы](RU-UO-Topic-items)

Проверяет паралич mobile.


<a id="api-uo-getmapcell"></a>
### [UO.GetMapCell](RU-UO-Topic-world-geometry#uo-getmapcell)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Читает graphic, высоту и флаги земли в одной клетке карты.


<a id="api-uo-getmobile"></a>
### [UO.GetMobile](RU-UO-Topic-mobiles#uo-getmobile)

[Персонажи и существа](RU-UO-Topic-mobiles)

Собирает компактную запись свойств по одному ID.


<a id="api-uo-getmobiles"></a>
### [UO.GetMobiles](RU-UO-Topic-mobiles#uo-getmobiles)

[Персонажи и существа](RU-UO-Topic-mobiles)

Получает массив ID подходящих загруженных персонажей/NPC. Нужен, когда скрипту надо проверить несколько целей, выбрать свою, посчитать окружение или добавить собственное условие перед действием.


<a id="api-uo-getname"></a>
### [UO.GetName](RU-UO-Topic-items#uo-getname)

[Предметы](RU-UO-Topic-items)

Читает известное клиенту имя предмета или персонажа.


<a id="api-uo-getparalisa"></a>
### [UO.GetParalisa](RU-UO-Topic-character-Part-2#uo-getparalisa)

[Персонаж](RU-UO-Topic-character)

Проверяет известный клиенту флаг паралича персонажа.


<a id="api-uo-getparalysed"></a>
### [UO.GetParalysed](RU-UO-Topic-character-Part-2#uo-getparalysed)

[Персонаж](RU-UO-Topic-character)

Проверяет известный клиенту флаг паралича персонажа.


<a id="api-uo-getparalyzed"></a>
### [UO.GetParalyzed](RU-UO-Topic-character-Part-2#uo-getparalyzed)

[Персонаж](RU-UO-Topic-character)

Проверяет известный клиенту флаг паралича персонажа.


<a id="api-uo-getparent"></a>
### [UO.GetParent](RU-UO-Topic-containers#uo-getparent)

[Контейнеры](RU-UO-Topic-containers)

Читает непосредственного родителя предмета.


<a id="api-uo-getprice"></a>
### [UO.GetPrice](RU-UO-Topic-shops-vendors#uo-getprice)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Читает известную клиенту Item.Price для serial предмета.


<a id="api-uo-getquantity"></a>
### [UO.GetQuantity](RU-UO-Topic-items#uo-getquantity)

[Предметы](RU-UO-Topic-items)

Читает количество единиц в одном стеке предмета.


<a id="api-uo-getquestarrow"></a>
### [UO.GetQuestArrow](RU-UO-Topic-quests-virtues#uo-getquestarrow)

[Квесты и добродетели](RU-UO-Topic-quests-virtues)

Читает положение серверной стрелки задания. Позволяет скрипту узнать, куда указывает полученная от сервера стрелка; команду Track она не читает.


<a id="api-uo-getresist"></a>
### [UO.GetResist](RU-UO-Topic-character-Part-2#uo-getresist)

[Персонаж](RU-UO-Topic-character)

Читает одно сопротивление своего персонажа по числовому или строковому селектору.


<a id="api-uo-getrun"></a>
### [UO.GetRun](RU-UO-Topic-movement#uo-getrun)

[Движение](RU-UO-Topic-movement)

Проверяет флаг бега в последнем известном направлении mobile.


<a id="api-uo-getstatlockstate"></a>
### [UO.GetStatLockState](RU-UO-Topic-character-Part-3#uo-getstatlockstate)

[Персонаж](RU-UO-Topic-character)

Читает локальный режим изменения характеристики.


<a id="api-uo-getstr"></a>
### [UO.GetStr](RU-UO-Topic-character-Part-3#uo-getstr)

[Персонаж](RU-UO-Topic-character)

Читает текущую силу (Strength, Str) персонажа.


<a id="api-uo-getsurfacez"></a>
### [UO.GetSurfaceZ](RU-UO-Topic-world-geometry#uo-getsurfacez)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Читает среднюю высоту поверхности земли в клетке.


<a id="api-uo-gettitle"></a>
### [UO.GetTitle](RU-UO-Topic-character-Part-3#uo-gettitle)

[Персонаж](RU-UO-Topic-character)

Читает известный клиенту титул персонажа: например, профессию или подпись после имени.


<a id="api-uo-gettooltip"></a>
### [UO.GetTooltip](RU-UO-Topic-items#uo-gettooltip)

[Предметы](RU-UO-Topic-items)

Читает готовый текст свойств объекта из OPL. GetTooltip и GetCliloc являются синонимами.


<a id="api-uo-gettooltiprec"></a>
### [UO.GetTooltipRec](RU-UO-Topic-items#uo-gettooltiprec)

[Предметы](RU-UO-Topic-items)

Читает структурированные свойства: cliloc ID и параметры каждой записи OPL.


<a id="api-uo-getusercodepage"></a>
### [UO.GetUserCodepage](RU-UO-Topic-localization#uo-getusercodepage)

[Локализация](RU-UO-Topic-localization)

Возвращает Encoding.Default.CodePage без чтения настроек профиля.


<a id="api-uo-getword"></a>
### [UO.GetWord](RU-UO-Topic-files-json-data#uo-getword)

[Файлы / JSON / Данные](RU-UO-Topic-files-json-data)

Получает отдельное слово или поле из текста. Пригодится для разбора координат, списка приоритетов или сохранённой настройки скрипта.


<a id="api-uo-ground"></a>
### [UO.Ground](RU-UO-Topic-containers#uo-ground)

[Контейнеры](RU-UO-Topic-containers)

Возвращает специальное обозначение земли для параметра контейнера поиска или места назначения переноса.


<a id="api-uo-help"></a>
### [UO.Help](RU-UO-Topic-diagnostics-introspection#uo-help)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-helprequest"></a>
### [UO.HelpRequest](RU-UO-Topic-client-ui#uo-helprequest)

[Client UI](RU-UO-Topic-client-ui)

Запрашивает серверное меню помощи.


<a id="api-uo-hex2int"></a>
### [UO.Hex2Int](RU-UO-Topic-conversion-compatibility#uo-hex2int)

[Преобразование и совместимость](RU-UO-Topic-conversion-compatibility)

Преобразует числовое значение или числовой текст в int.


<a id="api-uo-http-body"></a>
### [UO.HTTP_Body](RU-UO-Topic-http#uo-http_body)

[HTTP](RU-UO-Topic-http)

Читает текст последнего HTTP-ответа этого скрипта. Например, после HTTP_Get можно разобрать JSON с настройками или сравнить ответ своего сервиса с ожидаемой строкой. Само чтение не обращается в сеть.


<a id="api-uo-http-get"></a>
### [UO.HTTP_Get](RU-UO-Topic-http#uo-http_get)

[HTTP](RU-UO-Topic-http)

Загружает данные по HTTP/HTTPS. Подходит для чтения настроек со своего сервиса или получения файла; не управляет игровым подключением и не запускает загруженный код.


<a id="api-uo-http-header"></a>
### [UO.HTTP_Header](RU-UO-Topic-http#uo-http_header)

[HTTP](RU-UO-Topic-http)

Читает заголовки последнего HTTP-ответа этого скрипта: например, Content-Type, чтобы узнать заявленный формат данных. Это не тело ответа, не заголовки запроса и не числовой код HTTP.


<a id="api-uo-http-post"></a>
### [UO.HTTP_Post](RU-UO-Topic-http#uo-http_post)

[HTTP](RU-UO-Topic-http)

Отправляет текст своему HTTP-сервису методом POST и возвращает текст ответа. Например, скрипт может передать отчёт об остановке маршрута. Это не готовая команда Telegram/Discord: их протокол, авторизация и формат запроса требуют отдельной поддержки.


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

Кодирует 32-битное число serial буквами A..Z для EasyUO.


<a id="api-uo-inparty"></a>
### [UO.InParty](RU-UO-Topic-party#uo-inparty)

[Группа](RU-UO-Topic-party)

Проверяет наличие текущей группы по состоянию Party клиента.


<a id="api-uo-int"></a>
### [UO.Int](RU-UO-Topic-character-Part-3#uo-int)

[Персонаж](RU-UO-Topic-character)

Читает текущий интеллект (Intelligence, INT) персонажа.


<a id="api-uo-int2hex"></a>
### [UO.Int2Hex](RU-UO-Topic-conversion-compatibility#uo-int2hex)

[Преобразование и совместимость](RU-UO-Topic-conversion-compatibility)

Форматирует int как hexadecimal serial-строку.


<a id="api-uo-invitetoparty"></a>
### [UO.InviteToParty](RU-UO-Topic-party#uo-invitetoparty)

[Группа](RU-UO-Topic-party)

Запрашивает приглашение персонажа в группу.


<a id="api-uo-isfemale"></a>
### [UO.IsFemale](RU-UO-Topic-character-Part-3#uo-isfemale)

[Персонаж](RU-UO-Topic-character)

Проверяет признак женского пола mobile.


<a id="api-uo-isflying"></a>
### [UO.IsFlying](RU-UO-Topic-character-Part-3#uo-isflying)

[Персонаж](RU-UO-Topic-character)

Проверяет, летит ли сейчас персонаж. Обычно это нужно для Gargoyle: например, перед запуском маршрута или перед запросом включения полёта. Без аргумента отвечает на вопрос «мой персонаж сейчас летит?». Команда только читает состояние: она не включает полёт, не приземляет и не двигает персонажа.


<a id="api-uo-isfrozen"></a>
### [UO.IsFrozen](RU-UO-Topic-character-Part-3#uo-isfrozen)

[Персонаж](RU-UO-Topic-character)

Проверяет известный клиенту флаг паралича персонажа.


<a id="api-uo-ishouse"></a>
### [UO.IsHouse](RU-UO-Topic-multis-houses#uo-ishouse)

[Мульти и дома](RU-UO-Topic-multis-houses)

Проверяет признак multi у загруженного объекта: дома, корабля или другой многотайловой конструкции.


<a id="api-uo-ismovable"></a>
### [UO.IsMovable](RU-UO-Topic-items#uo-ismovable)

[Предметы](RU-UO-Topic-items)

Проверяет локальные признаки переносимости известного предмета по правилам подбора Classic UO.


<a id="api-uo-isparalysed"></a>
### [UO.IsParalysed](RU-UO-Topic-character-Part-3#uo-isparalysed)

[Персонаж](RU-UO-Topic-character)

Проверяет известный клиенту флаг паралича персонажа.


<a id="api-uo-isparalyzed"></a>
### [UO.IsParalyzed](RU-UO-Topic-character-Part-3#uo-isparalyzed)

[Персонаж](RU-UO-Topic-character)

Проверяет известный клиенту флаг паралича персонажа.


<a id="api-uo-isrunning"></a>
### [UO.IsRunning](RU-UO-Topic-movement#uo-isrunning)

[Движение](RU-UO-Topic-movement)

Проверяет флаг бега в последнем известном направлении mobile.


<a id="api-uo-isyellowhits"></a>
### [UO.IsYellowHits](RU-UO-Topic-character-Part-3#uo-isyellowhits)

[Персонаж](RU-UO-Topic-character)

Проверяет флаг жёлтой полосы здоровья mobile.


<a id="api-uo-keypress"></a>
### [UO.KeyPress](RU-UO-Topic-mouse-keyboard#uo-keypress)

[Мышь и клавиатура](RU-UO-Topic-mouse-keyboard)

Синтезирует одно или несколько нажатий virtual-key.


<a id="api-uo-launch"></a>
### [UO.Launch](RU-UO-Topic-scripts-runtime#uo-launch)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-light"></a>
### [UO.Light](RU-UO-Topic-sound-visual-environment#uo-light)

[Sound & Visual Environment](RU-UO-Topic-sound-visual-environment)

Локально задаёт общую освещённость клиента.


<a id="api-uo-lineid"></a>
### [UO.LineID](RU-UO-Topic-journal#uo-lineid)

[Journal](RU-UO-Topic-journal)

Возвращает числовой serial автора выбранной записи журнала.


<a id="api-uo-lineindex"></a>
### [UO.LineIndex](RU-UO-Topic-journal#uo-lineindex)

[Journal](RU-UO-Topic-journal)

Возвращает текущий индекс выбранной записи, если она ещё хранится в журнале.


<a id="api-uo-linename"></a>
### [UO.LineName](RU-UO-Topic-journal#uo-linename)

[Journal](RU-UO-Topic-journal)

Возвращает имя автора выбранной записи журнала.


<a id="api-uo-losoptions"></a>
### [UO.LOSOptions](RU-UO-Topic-world-geometry-Part-2#uo-losoptions)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Читает или сохраняет локальную маску параметров LOS runtime.


<a id="api-uo-mfgi"></a>
### [UO.MFGI](RU-UO-Topic-search-Part-2#uo-mfgi)

[Поиск](RU-UO-Topic-search)

Печатает текущий список результатов поиска.


<a id="api-uo-mobilecanberenamed"></a>
### [UO.MobileCanBeRenamed](RU-UO-Topic-mobiles#uo-mobilecanberenamed)

[Персонажи и существа](RU-UO-Topic-mobiles)

Проверяет известный клиенту признак возможности переименовать mobile.


<a id="api-uo-morph"></a>
### [UO.Morph](RU-UO-Topic-client-ui#uo-morph)

[Client UI](RU-UO-Topic-client-ui)

Локально меняет graphic текущего персонажа.


<a id="api-uo-msg"></a>
### [UO.Msg](RU-UO-Topic-speech-chat#uo-msg)

[Речь и чат](RU-UO-Topic-speech-chat)

Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.


<a id="api-uo-opendoor"></a>
### [UO.OpenDoor](RU-UO-Topic-movement-Part-2#uo-opendoor)

[Движение](RU-UO-Topic-movement)

Запрашивает открывание двери перед персонажем.


<a id="api-uo-paralyzed"></a>
### [UO.Paralyzed](RU-UO-Topic-character-Part-4#uo-paralyzed)

[Персонаж](RU-UO-Topic-character)

Проверяет известный клиенту флаг паралича персонажа.


<a id="api-uo-partyacceptinvite"></a>
### [UO.PartyAcceptInvite](RU-UO-Topic-party#uo-partyacceptinvite)

[Группа](RU-UO-Topic-party)

Принимает сохранённое приглашение в группу.


<a id="api-uo-partycanlootme"></a>
### [UO.PartyCanLootMe](RU-UO-Topic-party#uo-partycanlootme)

[Группа](RU-UO-Topic-party)

Меняет разрешение участникам группы снимать вещи с трупа.


<a id="api-uo-partydeclineinvite"></a>
### [UO.PartyDeclineInvite](RU-UO-Topic-party#uo-partydeclineinvite)

[Группа](RU-UO-Topic-party)

Отклоняет сохранённое приглашение в группу.


<a id="api-uo-partyleave"></a>
### [UO.PartyLeave](RU-UO-Topic-party#uo-partyleave)

[Группа](RU-UO-Topic-party)

Запрашивает выход текущего персонажа из группы.


<a id="api-uo-picking"></a>
### [UO.Picking](RU-UO-Topic-items-Part-2#uo-picking)

[Предметы](RU-UO-Topic-items)

Проверяет, занят ли курсор клиента поднятым предметом.


<a id="api-uo-playwav"></a>
### [UO.PlayWav](RU-UO-Topic-sound-visual-environment#uo-playwav)

[Sound & Visual Environment](RU-UO-Topic-sound-visual-environment)

Воспроизводит локальный звуковой файл.


<a id="api-uo-predictedx"></a>
### [UO.PredictedX](RU-UO-Topic-movement-Part-2#uo-predictedx)

[Движение](RU-UO-Topic-movement)

Читает прогнозируемую координату X после уже поставленных в очередь шагов персонажа.


<a id="api-uo-predictedy"></a>
### [UO.PredictedY](RU-UO-Topic-movement-Part-2#uo-predictedy)

[Движение](RU-UO-Topic-movement)

Читает прогнозируемую координату Y после уже поставленных в очередь шагов персонажа.


<a id="api-uo-predictedz"></a>
### [UO.PredictedZ](RU-UO-Topic-movement-Part-2#uo-predictedz)

[Движение](RU-UO-Topic-movement)

Читает прогнозируемую высоту Z после уже поставленных в очередь шагов персонажа.


<a id="api-uo-press"></a>
### [UO.Press](RU-UO-Topic-mouse-keyboard#uo-press)

[Мышь и клавиатура](RU-UO-Topic-mouse-keyboard)

Синтезирует одно или несколько нажатий virtual-key.


<a id="api-uo-proxyip"></a>
### [UO.ProxyIP](RU-UO-Topic-proxy#uo-proxyip)

[Прокси](RU-UO-Topic-proxy)

Читает адрес прокси текущего профиля, чтобы проверить выбранный маршрут перед подключением.


<a id="api-uo-proxyport"></a>
### [UO.ProxyPort](RU-UO-Topic-proxy#uo-proxyport)

[Прокси](RU-UO-Topic-proxy)

Читает порт прокси текущего профиля для проверки пары адрес/порт.


<a id="api-uo-questrequest"></a>
### [UO.QuestRequest](RU-UO-Topic-quests-virtues#uo-questrequest)

[Квесты и добродетели](RU-UO-Topic-quests-virtues)

Запрашивает серверное меню заданий.


<a id="api-uo-random"></a>
### [UO.Random](RU-UO-Topic-files-json-data#uo-random)

[Файлы / JSON / Данные](RU-UO-Topic-files-json-data)

Возвращает случайное целое число. Новая форма UO.Random(min, max) выбирает число ОТ min ДО max включительно. Прежняя форма UO.Random(max) сохранена: она выбирает от 0 до max−1. Результат можно сохранить в переменную и использовать как задержку, координату, индекс или условие.


<a id="api-uo-rename"></a>
### [UO.Rename](RU-UO-Topic-mobiles#uo-rename)

[Персонажи и существа](RU-UO-Topic-mobiles)

Запрашивает изменение имени персонажа/питомца.


<a id="api-uo-renamemobile"></a>
### [UO.RenameMobile](RU-UO-Topic-mobiles#uo-renamemobile)

[Персонажи и существа](RU-UO-Topic-mobiles)

Запрашивает изменение имени персонажа/питомца.


<a id="api-uo-requeststats"></a>
### [UO.RequestStats](RU-UO-Topic-character-Part-4#uo-requeststats)

[Персонаж](RU-UO-Topic-character)

Запрашивает status персонажа по serial.


<a id="api-uo-resend"></a>
### [UO.Resend](RU-UO-Topic-client-connection#uo-resend)

[Клиент и подключение](RU-UO-Topic-client-connection)

Посылает запрос повторной синхронизации мира.


<a id="api-uo-salute"></a>
### [UO.Salute](RU-UO-Topic-speech-chat#uo-salute)

[Речь и чат](RU-UO-Topic-speech-chat)

Запрашивает анимацию приветствия.


<a id="api-uo-scanint"></a>
### [UO.ScanInt](RU-UO-Topic-conversion-compatibility#uo-scanint)

[Преобразование и совместимость](RU-UO-Topic-conversion-compatibility)

Находит первое подписанное double/hex-число в строке, начиная с позиции.


<a id="api-uo-set"></a>
### [UO.Set](RU-UO-Topic-profiles-configuration#uo-set)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Меняет одну из трёх legacy-настроек.


<a id="api-uo-setarextparams"></a>
### [UO.SetARExtParams](RU-UO-Topic-character-Part-4#uo-setarextparams)

[Персонаж](RU-UO-Topic-character)

Задаёт сервер из списка шардов и персонажа для последующего входа. Полезно, когда скрипт должен переподключиться определённым персонажем того же аккаунта.


<a id="api-uo-setarm"></a>
### [UO.SetArm](RU-UO-Topic-character-Part-4#uo-setarm)

[Персонаж](RU-UO-Topic-character)

Запоминает текущие оружие и щит в именованном наборе.


<a id="api-uo-setautobuydelay"></a>
### [UO.SetAutoBuyDelay](RU-UO-Topic-shops-vendors#uo-setautobuydelay)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Устанавливает задержку автоматической покупки и сохраняет текущий профиль.


<a id="api-uo-setautoselldelay"></a>
### [UO.SetAutoSellDelay](RU-UO-Topic-shops-vendors#uo-setautoselldelay)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Устанавливает задержку автоматической продажи и сохраняет текущий профиль.


<a id="api-uo-setbadlocation"></a>
### [UO.SetBadLocation](RU-UO-Topic-search-Part-2#uo-setbadlocation)

[Поиск](RU-UO-Topic-search)

Добавляет X/Y в список запрещённых клеток для следующих маршрутов MoveXY, MoveXYZ и запросов GetPathArray/GetPathArray3D.


<a id="api-uo-setcatchbag"></a>
### [UO.SetCatchBag](RU-UO-Topic-containers#uo-setcatchbag)

[Контейнеры](RU-UO-Topic-containers)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-setdefault"></a>
### [UO.SetDefault](RU-UO-Topic-profiles-configuration#uo-setdefault)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Сохраняет именованный alias serial в состоянии runtime.


<a id="api-uo-seteasyuo"></a>
### [UO.SetEasyUO](RU-UO-Topic-profiles-configuration#uo-seteasyuo)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Записывает строковое значение в Windows registry EasyUO.


<a id="api-uo-setevent"></a>
### [UO.SetEvent](RU-UO-Topic-scripts-runtime#uo-setevent)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Включает или выключает наблюдение за изменениями состояния персонажа и позволяет выбрать одноразовую либо повторяющуюся реакцию. Например, можно один раз отменить оставшийся target после смерти или получать предупреждения о низкой выносливости. Обработчик задаётся отдельно от условия; основной скрипт должен продолжать выполнять UO.Wait.


<a id="api-uo-seteventproc"></a>
### [UO.SetEventProc](RU-UO-Topic-scripts-runtime#uo-seteventproc)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Назначает процедуру, которую клиент будет запускать при изменении наблюдаемого состояния: например, при потере здоровья, изменении маны или появлении нового mobile. Позволяет отделить реакцию от основного цикла. Регистрация сама ничего не запускает: Основной скрипт должен оставаться активным; C#-контрольные точки, WaitAsync и UO.Wait обрабатывают события.


<a id="api-uo-setrec"></a>
### [UO.SetRec](RU-UO-Topic-record-playback#uo-setrec)

[Запись/Воспроизведение](RU-UO-Topic-record-playback)

Готовит запись следующей legacy-команды UO.


<a id="api-uo-setseason"></a>
### [UO.SetSeason](RU-UO-Topic-sound-visual-environment#uo-setseason)

[Sound & Visual Environment](RU-UO-Topic-sound-visual-environment)

Локально меняет отображаемый сезон.


<a id="api-uo-setshowz"></a>
### [UO.SetShowZ](RU-UO-Topic-client-ui#uo-setshowz)

[Client UI](RU-UO-Topic-client-ui)

Меняет локальный флаг showZ runtime.


<a id="api-uo-setsilentmode"></a>
### [UO.SetSilentMode](RU-UO-Topic-client-ui#uo-setsilentmode)

[Client UI](RU-UO-Topic-client-ui)

Меняет локальный флаг SilentMode runtime.


<a id="api-uo-setstatlockstate"></a>
### [UO.SetStatLockState](RU-UO-Topic-character-Part-4#uo-setstatlockstate)

[Персонаж](RU-UO-Topic-character)

Запрашивает изменение режима характеристики.


<a id="api-uo-setstatstate"></a>
### [UO.SetStatState](RU-UO-Topic-character-Part-4#uo-setstatstate)

[Персонаж](RU-UO-Topic-character)

Запрашивает изменение режима характеристики.


<a id="api-uo-shardname"></a>
### [UO.ShardName](RU-UO-Topic-client-connection#uo-shardname)

[Клиент и подключение](RU-UO-Topic-client-connection)

Читает имя шарда.


<a id="api-uo-shutdownwindows"></a>
### [UO.ShutdownWindows](RU-UO-Topic-conversion-compatibility#uo-shutdownwindows)

[Преобразование и совместимость](RU-UO-Topic-conversion-compatibility)

Всегда отклоняет попытку выключения Windows из скрипта.


<a id="api-uo-snap"></a>
### [UO.Snap](RU-UO-Topic-client-ui#uo-snap)

[Client UI](RU-UO-Topic-client-ui)

Сохраняет снимок графического окна клиента.


<a id="api-uo-snoop"></a>
### [UO.Snoop](RU-UO-Topic-skills#uo-snoop)

[Навыки](RU-UO-Topic-skills)

Использует контейнер/объект, обычно запрашивая его открытие.


<a id="api-uo-sound"></a>
### [UO.Sound](RU-UO-Topic-sound-visual-environment#uo-sound)

[Sound & Visual Environment](RU-UO-Topic-sound-visual-environment)

Воспроизводит звук по ID из ресурсов клиента.


<a id="api-uo-stealthcnt"></a>
### [UO.StealthCnt](RU-UO-Topic-skills#uo-stealthcnt)

[Навыки](RU-UO-Topic-skills)

Читает локальный счётчик смещения персонажа в скрытности.


<a id="api-uo-stealthinfo"></a>
### [UO.ClientInfo](RU-UO-Topic-diagnostics-introspection#uo-clientinfo)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Читает краткие сведения о запущенном клиенте.


<a id="api-uo-Convert.ToString"></a>
### UO.Str

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksanim"></a>
### [UO.TicksAnim](RU-UO-Topic-sound-visual-environment#uo-ticksanim)

[Sound & Visual Environment](RU-UO-Topic-sound-visual-environment)

Читает сохранённую отметку TicksAnim.


<a id="api-uo-ticksuse"></a>
### [UO.TicksUse](RU-UO-Topic-items-Part-2#uo-ticksuse)

[Предметы](RU-UO-Topic-items)

Читает сохранённую отметку TicksUse.


<a id="api-uo-togglefly"></a>
### [UO.ToggleFly](RU-UO-Topic-character-Part-4#uo-togglefly)

[Персонаж](RU-UO-Topic-character)

Запрашивает переключение полёта собственного Gargoyle: с земли — в полёт, из полёта — на землю. Это действие, а UO.Flying() только проверяет состояние. Команда пригодится перед маршрутом, требующим определённого режима.


<a id="api-uo-unsetarm"></a>
### [UO.UnsetArm](RU-UO-Topic-character-Part-5#uo-unsetarm)

[Персонаж](RU-UO-Topic-character)

Удаляет запись именованного набора оружия, не разоружая персонажа.


<a id="api-uo-unsetcatchbag"></a>
### [UO.UnsetCatchBag](RU-UO-Topic-containers#uo-unsetcatchbag)

[Контейнеры](RU-UO-Topic-containers)

Очищает контейнер приёма для Grab.


<a id="api-uo-usefromground"></a>
### [UO.UseFromGround](RU-UO-Topic-items-Part-2#uo-usefromground)

[Предметы](RU-UO-Topic-items)

Ищет объект заданного graphic на земле/в мире и сразу вызывает его применение. Обычно используется для лежащих рядом предметов, например для открытия рюкзака. Важная особенность этого runtime: поиск основан на FindType и может найти также mobile с таким body; это не строго item-only выборка. Для предметов с явным радиусом и выбором ближайшего используйте UseType(..., ground, ...).


<a id="api-uo-useotherpaperdollscroll"></a>
### [UO.UseOtherPaperdollScroll](RU-UO-Topic-character-Part-5#uo-useotherpaperdollscroll)

[Персонаж](RU-UO-Topic-character)

Использует указанный serial через bridge.UseObject, обычно открывая paperdoll персонажа.


<a id="api-uo-useproxy"></a>
### [UO.UseProxy](RU-UO-Topic-proxy#uo-useproxy)

[Прокси](RU-UO-Topic-proxy)

Проверяет, настроено ли подключение этого сеанса через прокси.


<a id="api-uo-userec"></a>
### [UO.UseRec](RU-UO-Topic-record-playback#uo-userec)

[Запись/Воспроизведение](RU-UO-Topic-record-playback)

Повторяет сохранённую legacy-команду UO.


<a id="api-uo-useselfpaperdollscroll"></a>
### [UO.UseSelfPaperdollScroll](RU-UO-Topic-character-Part-5#uo-useselfpaperdollscroll)

[Персонаж](RU-UO-Topic-character)

Использует текущего персонажа, обычно открывая paperdoll.


<a id="api-uo-usevirtue"></a>
### [UO.UseVirtue](RU-UO-Topic-quests-virtues#uo-usevirtue)

[Квесты и добродетели](RU-UO-Topic-quests-virtues)

Запрашивает применение добродетели.


<a id="api-uo-version"></a>
### [UO.Version](RU-UO-Topic-diagnostics-introspection#uo-version)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Печатает название и версию runtime продукта.
<!-- EXECUTION-OWNERSHIP -->

## Состояние выполнения и игровые настройки

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Галочка C# IDE в GUI управляет редактором, а не выполнением движка. Явное разрешение модуля сессии в Manager — отдельное управление.

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings)
