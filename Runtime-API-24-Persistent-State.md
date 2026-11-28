[Українська](Runtime-API-24-Persistent-State) · [Русский](RU-Runtime-API-24-Persistent-State) · [English](EN-Runtime-API-24-Persistent-State) · [Deutsch](DE-Runtime-API-24-Persistent-State) · [Français](FR-Runtime-API-24-Persistent-State) · [Italiano](IT-Runtime-API-24-Persistent-State) · [Español](ES-Runtime-API-24-Persistent-State) · [繁體中文](ZH-TW-Runtime-API-24-Persistent-State) · [日本語](JA-Runtime-API-24-Persistent-State) · [한국어](KO-Runtime-API-24-Persistent-State)

# Runtime API — Постійний стан

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-adddir"></a>
### [UO.AddDir](UO-Topic-movement#uo-adddir)

[Рух](UO-Topic-movement)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-addfigure"></a>
### [UO.AddFigure](UO-Topic-client-ui#uo-addfigure)

[Client UI](UO-Topic-client-ui)

Додає локальну фігуру на карту світу ClassicUO та повертає її ідентифікатор. Фігура зберігається на стороні клієнта, ігровий сервер не повідомляється.


<a id="api-uo-addgate"></a>
### [UO.AddGate](UO-Topic-magic#uo-addgate)

[Магія](UO-Topic-magic)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-alarm"></a>
### [UO.Alarm](UO-Topic-sound-visual-environment#uo-alarm)

[Sound & Visual Environment](UO-Topic-sound-visual-environment)

Друкує слово Alarm у локальний системний журнал ClassicUO. Використовуйте як замітку про умову в скрипті.

<a id="api-uo-alwaysrun"></a>
### [UO.AlwaysRun](UO-Topic-movement#uo-alwaysrun)

[Рух](UO-Topic-movement)

Читає або змінює налаштування постійного бігу поточного профілю ClassicUO.


<a id="api-uo-apinameexists"></a>
### [UO.ApiNameExists](UO-Topic-diagnostics-introspection#uo-apinameexists)

[Діагностика та самоаналіз](UO-Topic-diagnostics-introspection)

Перевіряє реєстрацію імені викликаної нативної функції.


<a id="api-uo-apiparameterexists"></a>
### [UO.ApiParameterExists](UO-Topic-diagnostics-introspection#uo-apiparameterexists)

[Діагностика та самоаналіз](UO-Topic-diagnostics-introspection)

Перевіряє реєстрацію значення runtime чи іменованого об'єкта.


<a id="api-uo-apisignatureexists"></a>
### [UO.ApiSignatureExists](UO-Topic-diagnostics-introspection#uo-apisignatureexists)

[Діагностика та самоаналіз](UO-Topic-diagnostics-introspection)

Перевіряє реєстрацію імені із заданим числом аргументів.


<a id="api-uo-arm"></a>
### [UO.Arm](UO-Topic-character#uo-arm)

[Персонаж](UO-Topic-character)

Відновлює раніше збережений іменований набір зброї та щита.


<a id="api-uo-autobuy"></a>
### [UO.AutoBuy](UO-Topic-shops-vendors#uo-autobuy)

[Магазини та продавці](UO-Topic-shops-vendors)

Створює, оновлює або видаляє правило автоматичної покупки в основному списку Default поточного профілю BadNewbie. Команда налаштовує майбутню обробку пропозиції NPC-продавця; сама не вимовляє buy/sell, не відкриває магазин та не підтверджує угоду. Повний порядок дій: [списки магазину](Shop-Lists).


<a id="api-uo-autobuyex"></a>
### [UO.AutoBuyEx](UO-Topic-shops-vendors#uo-autobuyex)

[Магазини та продавці](UO-Topic-shops-vendors)

Створює, оновлює або видаляє правило автоматичної покупки в основному списку Default поточного профілю BadNewbie. Команда налаштовує майбутню обробку пропозиції NPC-продавця; сама не вимовляє buy/sell, не відкриває магазин та не підтверджує угоду. Повний порядок дій: [списки магазину](Shop-Lists).


<a id="api-uo-autosell"></a>
### [UO.AutoSell](UO-Topic-shops-vendors#uo-autosell)

[Магазини та продавці](UO-Topic-shops-vendors)

Створює, оновлює або видаляє правило автоматичного продажу переважно списку Default поточного профілю BadNewbie. Команда налаштовує майбутню обробку пропозиції NPC-продавця; сама не вимовляє buy/sell, не відкриває магазин та не підтверджує угоду. Повний порядок дій: [списки магазину](Shop-Lists).


<a id="api-uo-bandageself"></a>
### [UO.BandageSelf](UO-Topic-combat#uo-bandageself)

[Бій](UO-Topic-combat)

Ставить персонажа як UO.Wait-target і використовує на собі бинт типу `0x0E21`, вибраний з рюкзака. Операція надсилається клієнтом і виконується сервером асинхронно.


<a id="api-uo-booksetheader"></a>
### [UO.BookSetHeader](UO-Topic-books#uo-booksetheader)

[Книги](UO-Topic-books)

Задає заголовок і автора відкритої книги, що редагується.


<a id="api-uo-bow"></a>
### [UO.Bow](UO-Topic-speech-chat#uo-bow)

[Мова та чат](UO-Topic-speech-chat)

Відправляє дію персонажа bow через GameActions.EmoteAction.


<a id="api-uo-buy"></a>
### [UO.Buy](UO-Topic-shops-vendors#uo-buy)

[Магазини та продавці](UO-Topic-shops-vendors)

Створює, оновлює або видаляє правило автоматичної покупки в основному списку Default поточного профілю BadNewbie. Команда налаштовує майбутню обробку пропозиції NPC-продавця; сама не вимовляє buy/sell, не відкриває магазин та не підтверджує угоду. Повний порядок дій: [списки магазину](Shop-Lists).


<a id="api-uo-canchangename"></a>
### [UO.CanChangeName](UO-Topic-mobiles#uo-canchangename)

[Персонажі та істоти](UO-Topic-mobiles)

Перевіряє відомий клієнту ознака можливості перейменувати mobile.


<a id="api-uo-checklag"></a>
### [UO.CheckLag](UO-Topic-client-connection#uo-checklag)

[Клієнт і підключення](UO-Topic-client-connection)

Перевіряє, чи отримана свіжа відповідь ігрового сервера за відведений час. Зручна перед продовженням скрипта після затримки мережі.


<a id="api-uo-checklos"></a>
### [UO.CheckLOS](UO-Topic-world-geometry#uo-checklos)

[Світ і геометрія](UO-Topic-world-geometry)

Перевіряє локальну прохідність лінії між двома точками карти через CheckPortableLineOfSight.


<a id="api-uo-circletrans"></a>
### [UO.CircleTrans](UO-Topic-client-ui#uo-circletrans)

[Client UI](UO-Topic-client-ui)

Читає або змінює налаштування прозорості активного профілю.


<a id="api-uo-clearfigures"></a>
### [UO.ClearFigures](UO-Topic-client-ui#uo-clearfigures)

[Client UI](UO-Topic-client-ui)

Видаляє всі користувача фігури карти та їх записи runtime.


<a id="api-uo-clearinfowindow"></a>
### [UO.ClearInfoWindow](UO-Topic-client-ui#uo-clearinfowindow)

[Client UI](UO-Topic-client-ui)

Очищає рядки клієнтського текстового вікна.


<a id="api-uo-closeuo"></a>
### [UO.CloseUO](UO-Topic-client-connection#uo-closeuo)

[Клієнт і підключення](UO-Topic-client-connection)

Запитує вихід поточної програми клієнта через Client.Game.Exit.


<a id="api-uo-concolor"></a>
### [UO.ConColor](UO-Topic-client-ui#uo-concolor)

[Client UI](UO-Topic-client-ui)

Задає UO hue для наступних системних повідомлень даного скриптового runtime.


<a id="api-uo-connect"></a>
### [UO.Connect](UO-Topic-client-connection#uo-connect)

[Клієнт і підключення](UO-Topic-client-connection)

Запитує підключення або перепідключення клієнтської сесії.


<a id="api-uo-consoleentryreply"></a>
### [UO.ConsoleEntryReply](UO-Topic-menus-context-menus#uo-consoleentryreply)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Відповідає текстом на активний серверний prompt через MessageManager.SendServerPromptResponse.


<a id="api-uo-consoleentryunicodereply"></a>
### [UO.ConsoleEntryUnicodeReply](UO-Topic-menus-context-menus#uo-consoleentryunicodereply)

[Меню та контекстні меню](UO-Topic-menus-context-menus)

Відповідає текстом на активний серверний prompt через MessageManager.SendServerPromptResponse.


<a id="api-uo-convertintegertoflags"></a>
### [UO.ConvertIntegerToFlags](UO-Topic-world-geometry#uo-convertintegertoflags)

[Світ і геометрія](UO-Topic-world-geometry)

Розбирає числову маску tile flags масив імен перерахування TileFlag.


<a id="api-uo-disarm"></a>
### [UO.Disarm](UO-Topic-character#uo-disarm)

[Персонаж](UO-Topic-character)

Знімає зброю та щит із рук: шари 1 та 2. Одяг не торкається.


<a id="api-uo-disconnect"></a>
### [UO.Disconnect](UO-Topic-client-connection#uo-disconnect)

[Клієнт і підключення](UO-Topic-client-connection)

Вимикає поточний чи встановлюваний транспорт клієнта та готує скрипти до перепідключення.


<a id="api-uo-dismount"></a>
### [UO.Dismount](UO-Topic-character#uo-dismount)

[Персонаж](UO-Topic-character)

Злізти з коня, причому в бекпак покласти "сідло" - об'єкт пов'язаний з конем, див.

<a id="api-uo-dist"></a>
### [UO.Dist](UO-Topic-world-geometry#uo-dist)

[Світ і геометрія](UO-Topic-world-geometry)

Обчислює відстань у клітинах між двома світовими точками: найбільшу з абсолютних різниць X та Y.


<a id="api-uo-drag"></a>
### [UO.Drag](UO-Topic-items#uo-drag)

[Предмети](UO-Topic-items)

Піднімає конкретний предмет курсор; окрема чотирихаргументна форма перетягує мишу у вікні Windows.


<a id="api-uo-dump"></a>
### [UO.Dump](UO-Topic-diagnostics-introspection#uo-dump)

[Діагностика та самоаналіз](UO-Topic-diagnostics-introspection)

Друкує діагностичний знімок відомого клієнта об'єкта.


<a id="api-uo-dye"></a>
### [UO.Dye](UO-Topic-items#uo-dye)

[Предмети](UO-Topic-items)

Використовує переданий предмет фарбування; при другому аргументі заздалегідь ставить об'єктну UO.Wait-target.


<a id="api-uo-emoteaction"></a>
### [UO.EmoteAction](UO-Topic-speech-chat#uo-emoteaction)

[Мова та чат](UO-Topic-speech-chat)

Відправляє рядкове ім'я дії/анімації персонажа в GameActions.EmoteAction.


<a id="api-uo-euo2id"></a>
### [UO.EUO2ID](UO-Topic-conversion-compatibility#uo-euo2id)

[Перетворення та сумісність](UO-Topic-conversion-compatibility)

Декодує літерний запис EasyUO на основі 26 з A=0.


<a id="api-uo-euo2inj"></a>
### [UO.EUO2Inj](UO-Topic-conversion-compatibility#uo-euo2inj)

[Перетворення та сумісність](UO-Topic-conversion-compatibility)

Декодує літерний запис EasyUO на основі 26 з A=0.


<a id="api-uo-exists"></a>
### [UO.Exists](UO-Topic-items#uo-exists)

[Предмети](UO-Topic-items)

Перевіряє наявність невидаленого об’єкта в локальному світі клієнта.


<a id="api-uo-extendedinfo"></a>
### [UO.ExtendedInfo](UO-Topic-diagnostics-introspection#uo-extendedinfo)

[Діагностика та самоаналіз](UO-Topic-diagnostics-introspection)

Повертає чотири поля поточної конфігурації клієнта з'єднання.


<a id="api-uo-fillinfowindow"></a>
### [UO.FillInfoWindow](UO-Topic-client-ui#uo-fillinfowindow)

[Client UI](UO-Topic-client-ui)

Додає один рядок у текстове вікно та показує його.


<a id="api-uo-fillnewwindow"></a>
### [UO.FillNewWindow](UO-Topic-client-ui#uo-fillnewwindow)

[Client UI](UO-Topic-client-ui)

Очищає текстове вікно, додає один рядок та показує його.


<a id="api-uo-filterspeech"></a>
### [UO.FilterSpeech](UO-Topic-speech-chat#uo-filterspeech)

[Мова та чат](UO-Topic-speech-chat)

Вмикає або вимикає клієнтський мовний фільтр.


<a id="api-uo-filterweather"></a>
### [UO.FilterWeather](UO-Topic-sound-visual-environment#uo-filterweather)

[Sound & Visual Environment](UO-Topic-sound-visual-environment)

Вмикає або вимикає клієнтський погодний фільтр.


<a id="api-uo-flying"></a>
### [UO.Flying](UO-Topic-character#uo-flying)

[Персонаж](UO-Topic-character)

Перевіряє, чи персонаж зараз летить. Зазвичай це потрібно для Gargoyle: наприклад, перед запуском маршруту або запитом увімкнення польоту. Без аргументу відповідає на запитання «мій персонаж зараз летить?». Команда лише читає стан: вона не вмикає політ, не приземляє й не переміщує персонажа.


<a id="api-uo-fontcolor"></a>
### [UO.FontColor](UO-Topic-client-ui#uo-fontcolor)

[Client UI](UO-Topic-client-ui)

Встановлює hue наступних локальних UO.UOAMessage цього скрипту. Не змінює колір мови персонажа, звичайного «UO.Print», «InfoFindList» або тему «IDE».


<a id="api-uo-forget"></a>
### [UO.Forget](UO-Topic-items#uo-forget)

[Предмети](UO-Topic-items)

Без повідомлення видаляє збережене ім'я Runtime Objects.


<a id="api-uo-foundedparamid"></a>
### [UO.FoundedParamId](UO-Topic-journal#uo-foundedparamid)

[Journal](UO-Topic-journal)

Повертає номер альтернативи пошукового шаблону.


<a id="api-uo-frozen"></a>
### [UO.Frozen](UO-Topic-character#uo-frozen)

[Персонаж](UO-Topic-character)

Перевіряє відомий клієнт прапор паралічу персонажа.


<a id="api-uo-funrunning"></a>
### [UO.FunRunning](UO-Topic-scripts-runtime#uo-funrunning)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Перевіряє, чи виконується зареєстрований C#-callback із зазначеним ім'ям. Результат 1 включає ручну паузу; завершена чи скасовується завдання дає 0.


<a id="api-uo-gameserveripstring"></a>
### [UO.GameServerIPString](UO-Topic-client-connection#uo-gameserveripstring)

[Клієнт і підключення](UO-Topic-client-connection)

Читає настроєну адресу сервера із глобальних налаштувань клієнта.


<a id="api-uo-getaltname"></a>
### [UO.GetAltName](UO-Topic-items#uo-getaltname)

[Предмети](UO-Topic-items)

Читає відомий клієнту титул персонажа: наприклад, професію чи підпис після імені.


<a id="api-uo-getautobuydelay"></a>
### [UO.GetAutoBuyDelay](UO-Topic-shops-vendors#uo-getautobuydelay)

[Магазини та продавці](UO-Topic-shops-vendors)

Читає поточну затримку автоматичного придбання з профілю клієнта.


<a id="api-uo-getautoselldelay"></a>
### [UO.GetAutoSellDelay](UO-Topic-shops-vendors#uo-getautoselldelay)

[Магазини та продавці](UO-Topic-shops-vendors)

Читає поточну затримку автоматичного продажу із профілю клієнта.


<a id="api-uo-getbuffbarinfo"></a>
### [UO.GetBuffBarInfo](UO-Topic-buffs-effects#uo-getbuffbarinfo)

[Посилення та ефекти](UO-Topic-buffs-effects)

Повертає знімок buff icons поточного персонажа.


<a id="api-uo-getcliloc"></a>
### [UO.GetCliloc](UO-Topic-localization#uo-getcliloc)

[Локалізація](UO-Topic-localization)

Читає готовий текст властивостей об'єкта з OPL. GetTooltip та GetCliloc є синонімами.


<a id="api-uo-getclilocbyid"></a>
### [UO.GetClilocByID](UO-Topic-localization#uo-getclilocbyid)

[Локалізація](UO-Topic-localization)

Перекладає шаблон cliloc з ігрових файлів та підставляє передані параметри.


<a id="api-uo-getcolor"></a>
### [UO.GetColor](UO-Topic-items#uo-getcolor)

[Предмети](UO-Topic-items)

Читає hue об'єкта і форматує його як шістнадцятковий рядок.


<a id="api-uo-getcontent"></a>
### [UO.GetContent](UO-Topic-containers#uo-getcontent)

[Контейнери](UO-Topic-containers)

Читає прямий вміст контейнера або завантажених предметів на землі.


<a id="api-uo-getdex"></a>
### [UO.GetDex](UO-Topic-character#uo-getdex)

[Персонаж](UO-Topic-character)

Читає спритність (Dexterity, DEX) персонажа.


<a id="api-uo-getdir"></a>
### [UO.GetDir](UO-Topic-movement#uo-getdir)

[Рух](UO-Topic-movement)

Читає напрямок персонажа з моделі клієнта.


<a id="api-uo-geteasyuo"></a>
### [UO.GetEasyUO](UO-Topic-profiles-configuration#uo-geteasyuo)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Читає рядок з користувача Windows registry EasyUO.


<a id="api-uo-getflags"></a>
### [UO.GetFlags](UO-Topic-items#uo-getflags)

[Предмети](UO-Topic-items)

Читає бітову маску Entity.Flags з відомого локального об'єкта.


<a id="api-uo-getflying"></a>
### [UO.GetFlying](UO-Topic-character-Part-2#uo-getflying)

[Персонаж](UO-Topic-character)

Перевіряє, чи персонаж зараз летить. Зазвичай це потрібно для Gargoyle: наприклад, перед запуском маршруту або запитом увімкнення польоту. Без аргументу відповідає на запитання «мій персонаж зараз летить?». Команда лише читає стан: вона не вмикає політ, не приземляє й не переміщує персонажа.


<a id="api-uo-getfrozen"></a>
### [UO.GetFrozen](UO-Topic-character-Part-2#uo-getfrozen)

[Персонаж](UO-Topic-character)

Перевіряє відомий клієнт прапор паралічу персонажа.


<a id="api-uo-getgraphic"></a>
### [UO.GetGraphic](UO-Topic-items#uo-getgraphic)

[Предмети](UO-Topic-items)

Читає graphic предмет або body персонаж і повертає його в шістнадцятковому тексті.


<a id="api-uo-getinfo"></a>
### [UO.GetInfo](UO-Topic-diagnostics-introspection#uo-getinfo)

[Діагностика та самоаналіз](UO-Topic-diagnostics-introspection)

Повертає ім'я персонажа лише для точного селектора character.


<a id="api-uo-getint"></a>
### [UO.GetInt](UO-Topic-character-Part-2#uo-getint)

[Персонаж](UO-Topic-character)

Читає поточний інтелект (Intelligence, INT) персонажа.


<a id="api-uo-getlocked"></a>
### [UO.GetLocked](UO-Topic-items#uo-getlocked)

[Предмети](UO-Topic-items)

Перевіряє параліч mobile.


<a id="api-uo-getmapcell"></a>
### [UO.GetMapCell](UO-Topic-world-geometry#uo-getmapcell)

[Світ і геометрія](UO-Topic-world-geometry)

Читає graphic, висоту та прапори землі в одній клітці карти.


<a id="api-uo-getmobile"></a>
### [UO.GetMobile](UO-Topic-mobiles#uo-getmobile)

[Персонажі та істоти](UO-Topic-mobiles)

Збирає компактний запис властивостей по одному ID.


<a id="api-uo-getmobiles"></a>
### [UO.GetMobiles](UO-Topic-mobiles#uo-getmobiles)

[Персонажі та істоти](UO-Topic-mobiles)

Отримує масив ID відповідних завантажених персонажів/NPC. Потрібний, коли скрипту треба перевірити кілька цілей, вибрати свою, порахувати оточення чи додати власну умову перед дією.


<a id="api-uo-getname"></a>
### [UO.GetName](UO-Topic-items#uo-getname)

[Предмети](UO-Topic-items)

Читає відоме клієнту ім'я предмета чи персонажа.


<a id="api-uo-getparalisa"></a>
### [UO.GetParalisa](UO-Topic-character-Part-2#uo-getparalisa)

[Персонаж](UO-Topic-character)

Перевіряє відомий клієнт прапор паралічу персонажа.


<a id="api-uo-getparalysed"></a>
### [UO.GetParalysed](UO-Topic-character-Part-2#uo-getparalysed)

[Персонаж](UO-Topic-character)

Перевіряє відомий клієнт прапор паралічу персонажа.


<a id="api-uo-getparalyzed"></a>
### [UO.GetParalyzed](UO-Topic-character-Part-2#uo-getparalyzed)

[Персонаж](UO-Topic-character)

Перевіряє відомий клієнт прапор паралічу персонажа.


<a id="api-uo-getparent"></a>
### [UO.GetParent](UO-Topic-containers#uo-getparent)

[Контейнери](UO-Topic-containers)

Читає безпосереднього батька предмета.


<a id="api-uo-getprice"></a>
### [UO.GetPrice](UO-Topic-shops-vendors#uo-getprice)

[Магазини та продавці](UO-Topic-shops-vendors)

Читає відому клієнту Item.Price для serial предмета.


<a id="api-uo-getquantity"></a>
### [UO.GetQuantity](UO-Topic-items#uo-getquantity)

[Предмети](UO-Topic-items)

Читає кількість одиниць у одному стеку предмета.


<a id="api-uo-getquestarrow"></a>
### [UO.GetQuestArrow](UO-Topic-quests-virtues#uo-getquestarrow)

[Завдання та чесноти](UO-Topic-quests-virtues)

Читає положення серверної стрілки завдання. Дозволяє скрипту дізнатися, куди вказує стрілка, отримана від сервера; команду Track вона не читає.


<a id="api-uo-getresist"></a>
### [UO.GetResist](UO-Topic-character-Part-2#uo-getresist)

[Персонаж](UO-Topic-character)

Читає один опір свого персонажа за числовим або рядковим селектором.


<a id="api-uo-getrun"></a>
### [UO.GetRun](UO-Topic-movement#uo-getrun)

[Рух](UO-Topic-movement)

Перевіряє прапор бігу у останньому відомому напрямку mobile.


<a id="api-uo-getstatlockstate"></a>
### [UO.GetStatLockState](UO-Topic-character-Part-3#uo-getstatlockstate)

[Персонаж](UO-Topic-character)

Читає локальний режим зміни характеристики.


<a id="api-uo-getstr"></a>
### [UO.GetStr](UO-Topic-character-Part-3#uo-getstr)

[Персонаж](UO-Topic-character)

Читає поточну силу (Strength, Convert. ToString) персонажа.


<a id="api-uo-getsurfacez"></a>
### [UO.GetSurfaceZ](UO-Topic-world-geometry#uo-getsurfacez)

[Світ і геометрія](UO-Topic-world-geometry)

Читає середню висоту поверхні землі у клітці.


<a id="api-uo-gettitle"></a>
### [UO.GetTitle](UO-Topic-character-Part-3#uo-gettitle)

[Персонаж](UO-Topic-character)

Читає відомий клієнту титул персонажа: наприклад, професію чи підпис після імені.


<a id="api-uo-gettooltip"></a>
### [UO.GetTooltip](UO-Topic-items#uo-gettooltip)

[Предмети](UO-Topic-items)

Читає готовий текст властивостей об'єкта з OPL. GetTooltip та GetCliloc є синонімами.


<a id="api-uo-gettooltiprec"></a>
### [UO.GetTooltipRec](UO-Topic-items#uo-gettooltiprec)

[Предмети](UO-Topic-items)

Читає структуровані властивості: cliloc ID та параметри кожного запису OPL.


<a id="api-uo-getusercodepage"></a>
### [UO.GetUserCodepage](UO-Topic-localization#uo-getusercodepage)

[Локалізація](UO-Topic-localization)

Повертає Encoding.Default.CodePage без читання налаштувань профілю.


<a id="api-uo-getword"></a>
### [UO.GetWord](UO-Topic-files-json-data#uo-getword)

[Файли / JSON / Дані](UO-Topic-files-json-data)

Отримує окреме слово або поле з тексту. Стане в нагоді для розбирання координат, списку пріоритетів або збереженої настройки скрипта.


<a id="api-uo-ground"></a>
### [UO.Ground](UO-Topic-containers#uo-ground)

[Контейнери](UO-Topic-containers)

Повертає спеціальне позначення землі для параметра контейнера пошуку або призначення перенесення.


<a id="api-uo-help"></a>
### [UO.Help](UO-Topic-diagnostics-introspection#uo-help)

[Діагностика та самоаналіз](UO-Topic-diagnostics-introspection)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-helprequest"></a>
### [UO.HelpRequest](UO-Topic-client-ui#uo-helprequest)

[Client UI](UO-Topic-client-ui)

Запитує серверне меню допомоги.


<a id="api-uo-hex2int"></a>
### [UO.Hex2Int](UO-Topic-conversion-compatibility#uo-hex2int)

[Перетворення та сумісність](UO-Topic-conversion-compatibility)

Перетворює числове значення або числовий текст на int.


<a id="api-uo-http-body"></a>
### [UO.HTTP_Body](UO-Topic-http#uo-http_body)

[HTTP](UO-Topic-http)

Читає текст останнього HTTP-відповіді цього скрипта. Наприклад, після HTTP_Get можна розібрати JSON з налаштуваннями або порівняти відповідь свого сервісу з очікуваним рядком. Саме читання не звертається до мережі.


<a id="api-uo-http-get"></a>
### [UO.HTTP_Get](UO-Topic-http#uo-http_get)

[HTTP](UO-Topic-http)

Завантажує дані по HTTP/HTTPS. Підходить для читання налаштувань зі свого сервісу чи отримання файлу; не керує ігровим підключенням та не запускає завантажений код.


<a id="api-uo-http-header"></a>
### [UO.HTTP_Header](UO-Topic-http#uo-http_header)

[HTTP](UO-Topic-http)

Читає заголовки останнього HTTP-відповіді цього скрипту: наприклад Content-Type, щоб дізнатися заявлений формат даних. Це не тіло відповіді, не заголовки запиту та не числовий код HTTP.


<a id="api-uo-http-post"></a>
### [UO.HTTP_Post](UO-Topic-http#uo-http_post)

[HTTP](UO-Topic-http)

Відправляє текст своєму HTTP-сервісу методом POST та повертає текст відповіді. Наприклад, скрипт може передати звіт про зупинку маршруту. Це не готова команда Telegram/Discord: їх протокол, авторизація та формат запиту потребують окремої підтримки.


<a id="api-uo-info"></a>
### [UO.Info](UO-Topic-diagnostics-introspection#uo-info)

[Діагностика та самоаналіз](UO-Topic-diagnostics-introspection)

Без аргументу включає локальний приціл для вибору завантаженого предмета чи персонажа. Після вибору відкриває вікно C# Object Information та виводить інформацію до журналу. Форма Info(serial) відразу виводить текст про вказаний об'єкт у журнал і не відкриває інспектор. Якщо інтерактивний вибір недоступний, форма без аргументу використовує lasttarget. Для землі та статичних тайлів служить InfoTile.

<a id="api-uo-infocolor"></a>
### [UO.InfoColor](UO-Topic-diagnostics-introspection#uo-infocolor)

[Діагностика та самоаналіз](UO-Topic-diagnostics-introspection)

Виводить колір об'єкта в журнал у шістнадцятковому вигляді 0xHHHH. Без аргументу використовується lasttarget; возвращаемого значения нет.

<a id="api-uo-inj2euo"></a>
### [UO.Inj2EUO](UO-Topic-conversion-compatibility#uo-inj2euo)

[Перетворення та сумісність](UO-Topic-conversion-compatibility)

Кодує 32-бітне число serial літерами A..Z для EasyUO.


<a id="api-uo-inparty"></a>
### [UO.InParty](UO-Topic-party#uo-inparty)

[Група](UO-Topic-party)

Перевіряє наявність поточної групи за станом клієнта.


<a id="api-uo-int"></a>
### [UO.Int](UO-Topic-character-Part-3#uo-int)

[Персонаж](UO-Topic-character)

Читає поточний інтелект (Intelligence, INT) персонажа.


<a id="api-uo-int2hex"></a>
### [UO.Int2Hex](UO-Topic-conversion-compatibility#uo-int2hex)

[Перетворення та сумісність](UO-Topic-conversion-compatibility)

Форматує int як hexadecimal serial-рядок.


<a id="api-uo-invitetoparty"></a>
### [UO.InviteToParty](UO-Topic-party#uo-invitetoparty)

[Група](UO-Topic-party)

Запрошує запрошення персонажа до групи.


<a id="api-uo-isfemale"></a>
### [UO.IsFemale](UO-Topic-character-Part-3#uo-isfemale)

[Персонаж](UO-Topic-character)

Перевіряє ознаку жіночої статі mobile.


<a id="api-uo-isflying"></a>
### [UO.IsFlying](UO-Topic-character-Part-3#uo-isflying)

[Персонаж](UO-Topic-character)

Перевіряє, чи персонаж зараз летить. Зазвичай це потрібно для Gargoyle: наприклад, перед запуском маршруту або запитом увімкнення польоту. Без аргументу відповідає на запитання «мій персонаж зараз летить?». Команда лише читає стан: вона не вмикає політ, не приземляє й не переміщує персонажа.


<a id="api-uo-isfrozen"></a>
### [UO.IsFrozen](UO-Topic-character-Part-3#uo-isfrozen)

[Персонаж](UO-Topic-character)

Перевіряє відомий клієнт прапор паралічу персонажа.


<a id="api-uo-ishouse"></a>
### [UO.IsHouse](UO-Topic-multis-houses#uo-ishouse)

[Мульти та будинки](UO-Topic-multis-houses)

Перевіряє ознаку multi у завантаженого об'єкта: будинку, корабля або іншої багатотайлової конструкції.


<a id="api-uo-ismovable"></a>
### [UO.IsMovable](UO-Topic-items#uo-ismovable)

[Предмети](UO-Topic-items)

Перевіряє локальні ознаки переносимості відомого предмета за правилами підбору Classic UO.


<a id="api-uo-isparalysed"></a>
### [UO.IsParalysed](UO-Topic-character-Part-3#uo-isparalysed)

[Персонаж](UO-Topic-character)

Перевіряє відомий клієнт прапор паралічу персонажа.


<a id="api-uo-isparalyzed"></a>
### [UO.IsParalyzed](UO-Topic-character-Part-3#uo-isparalyzed)

[Персонаж](UO-Topic-character)

Перевіряє відомий клієнт прапор паралічу персонажа.


<a id="api-uo-isrunning"></a>
### [UO.IsRunning](UO-Topic-movement#uo-isrunning)

[Рух](UO-Topic-movement)

Перевіряє прапор бігу у останньому відомому напрямку mobile.


<a id="api-uo-isyellowhits"></a>
### [UO.IsYellowHits](UO-Topic-character-Part-3#uo-isyellowhits)

[Персонаж](UO-Topic-character)

Перевіряє прапор жовтої смуги mobile здоров'я.


<a id="api-uo-keypress"></a>
### [UO.KeyPress](UO-Topic-mouse-keyboard#uo-keypress)

[Миша та клавіатура](UO-Topic-mouse-keyboard)

Синтезує одне чи кілька натискань virtual-key.


<a id="api-uo-launch"></a>
### [UO.Launch](UO-Topic-scripts-runtime#uo-launch)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-light"></a>
### [UO.Light](UO-Topic-sound-visual-environment#uo-light)

[Sound & Visual Environment](UO-Topic-sound-visual-environment)

Локально задає загальну освітленість клієнта.


<a id="api-uo-lineid"></a>
### [UO.LineID](UO-Topic-journal#uo-lineid)

[Journal](UO-Topic-journal)

Повертає числовий serial автора вибраного запису журналу.


<a id="api-uo-lineindex"></a>
### [UO.LineIndex](UO-Topic-journal#uo-lineindex)

[Journal](UO-Topic-journal)

Повертає поточний індекс вибраного запису, якщо він зберігається в журналі.


<a id="api-uo-linename"></a>
### [UO.LineName](UO-Topic-journal#uo-linename)

[Journal](UO-Topic-journal)

Повертає ім'я автора вибраного запису журналу.


<a id="api-uo-losoptions"></a>
### [UO.LOSOptions](UO-Topic-world-geometry-Part-2#uo-losoptions)

[Світ і геометрія](UO-Topic-world-geometry)

Читає або зберігає локальну маску параметрів LOS runtime.


<a id="api-uo-mfgi"></a>
### [UO.MFGI](UO-Topic-search-Part-2#uo-mfgi)

[Пошук](UO-Topic-search)

Друкує поточний список результатів пошуку.


<a id="api-uo-mobilecanberenamed"></a>
### [UO.MobileCanBeRenamed](UO-Topic-mobiles#uo-mobilecanberenamed)

[Персонажі та істоти](UO-Topic-mobiles)

Перевіряє відомий клієнту ознака можливості перейменувати mobile.


<a id="api-uo-morph"></a>
### [UO.Morph](UO-Topic-client-ui#uo-morph)

[Client UI](UO-Topic-client-ui)

Локально змінює graphic поточного персонажа.


<a id="api-uo-msg"></a>
### [UO.Msg](UO-Topic-speech-chat#uo-msg)

[Мова та чат](UO-Topic-speech-chat)

Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.


<a id="api-uo-opendoor"></a>
### [UO.OpenDoor](UO-Topic-movement-Part-2#uo-opendoor)

[Рух](UO-Topic-movement)

Запитує відчинення дверей перед персонажем.


<a id="api-uo-paralyzed"></a>
### [UO.Paralyzed](UO-Topic-character-Part-4#uo-paralyzed)

[Персонаж](UO-Topic-character)

Перевіряє відомий клієнт прапор паралічу персонажа.


<a id="api-uo-partyacceptinvite"></a>
### [UO.PartyAcceptInvite](UO-Topic-party#uo-partyacceptinvite)

[Група](UO-Topic-party)

Приймає збережене запрошення до групи.


<a id="api-uo-partycanlootme"></a>
### [UO.PartyCanLootMe](UO-Topic-party#uo-partycanlootme)

[Група](UO-Topic-party)

Змінює дозвіл учасникам групи знімати речі з трупа.


<a id="api-uo-partydeclineinvite"></a>
### [UO.PartyDeclineInvite](UO-Topic-party#uo-partydeclineinvite)

[Група](UO-Topic-party)

Відхиляє збережене запрошення до групи.


<a id="api-uo-partyleave"></a>
### [UO.PartyLeave](UO-Topic-party#uo-partyleave)

[Група](UO-Topic-party)

Запитує вихід поточного персонажа із групи.


<a id="api-uo-picking"></a>
### [UO.Picking](UO-Topic-items-Part-2#uo-picking)

[Предмети](UO-Topic-items)

Перевіряє, чи курсор клієнта зайнятий піднятим предметом.


<a id="api-uo-playwav"></a>
### [UO.PlayWav](UO-Topic-sound-visual-environment#uo-playwav)

[Sound & Visual Environment](UO-Topic-sound-visual-environment)

Відтворює локальний звуковий файл.


<a id="api-uo-predictedx"></a>
### [UO.PredictedX](UO-Topic-movement-Part-2#uo-predictedx)

[Рух](UO-Topic-movement)

Читає прогнозовану координату X після вже поставлених у чергу кроків персонажа.


<a id="api-uo-predictedy"></a>
### [UO.PredictedY](UO-Topic-movement-Part-2#uo-predictedy)

[Рух](UO-Topic-movement)

Читає прогнозовану координату Y після вже поставлених у чергу кроків персонажа.


<a id="api-uo-predictedz"></a>
### [UO.PredictedZ](UO-Topic-movement-Part-2#uo-predictedz)

[Рух](UO-Topic-movement)

Читає прогнозовану висоту Z після поставлених у чергу кроків персонажа.


<a id="api-uo-press"></a>
### [UO.Press](UO-Topic-mouse-keyboard#uo-press)

[Миша та клавіатура](UO-Topic-mouse-keyboard)

Синтезує одне чи кілька натискань virtual-key.


<a id="api-uo-proxyip"></a>
### [UO.ProxyIP](UO-Topic-proxy#uo-proxyip)

[Проксі](UO-Topic-proxy)

Читає адресу проксі поточного профілю, щоб перевірити вибраний маршрут перед підключенням.


<a id="api-uo-proxyport"></a>
### [UO.ProxyPort](UO-Topic-proxy#uo-proxyport)

[Проксі](UO-Topic-proxy)

Читає порт проксі поточного профілю, щоб перевірити пару адрес/порт.


<a id="api-uo-questrequest"></a>
### [UO.QuestRequest](UO-Topic-quests-virtues#uo-questrequest)

[Завдання та чесноти](UO-Topic-quests-virtues)

Запитує серверне меню завдань.


<a id="api-uo-random"></a>
### [UO.Random](UO-Topic-files-json-data#uo-random)

[Файли / JSON / Дані](UO-Topic-files-json-data)

Повертає випадкове ціле число. Нова форма UO.Random(min, max) вибирає число ВІД min ДО max включно. Колишня форма UO.Random(max) збережена: вона вибирає від 0 до max−1. Результат можна зберегти в змінну та використовувати як затримку, координату, індекс чи умову.


<a id="api-uo-rename"></a>
### [UO.Rename](UO-Topic-mobiles#uo-rename)

[Персонажі та істоти](UO-Topic-mobiles)

Запитує зміну імені персонажа/вихованця.


<a id="api-uo-renamemobile"></a>
### [UO.RenameMobile](UO-Topic-mobiles#uo-renamemobile)

[Персонажі та істоти](UO-Topic-mobiles)

Запитує зміну імені персонажа/вихованця.


<a id="api-uo-requeststats"></a>
### [UO.RequestStats](UO-Topic-character-Part-4#uo-requeststats)

[Персонаж](UO-Topic-character)

Запитує status персонажа по serial.


<a id="api-uo-resend"></a>
### [UO.Resend](UO-Topic-client-connection#uo-resend)

[Клієнт і підключення](UO-Topic-client-connection)

Надсилає запит повторної синхронізації світу.


<a id="api-uo-salute"></a>
### [UO.Salute](UO-Topic-speech-chat#uo-salute)

[Мова та чат](UO-Topic-speech-chat)

Запитує анімацію привітання.


<a id="api-uo-scanint"></a>
### [UO.ScanInt](UO-Topic-conversion-compatibility#uo-scanint)

[Перетворення та сумісність](UO-Topic-conversion-compatibility)

Знаходить перше підписане double/hex-число у рядку, починаючи з позиції.


<a id="api-uo-set"></a>
### [UO.Set](UO-Topic-profiles-configuration#uo-set)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Змінює одну з трьох legacy-налаштувань.


<a id="api-uo-setarextparams"></a>
### [UO.SetARExtParams](UO-Topic-character-Part-4#uo-setarextparams)

[Персонаж](UO-Topic-character)

Задає сервер зі списку шардів та персонажа для наступного входу. Корисно, коли скрипт повинен перепідключити певним персонажем того ж облікового запису.


<a id="api-uo-setarm"></a>
### [UO.SetArm](UO-Topic-character-Part-4#uo-setarm)

[Персонаж](UO-Topic-character)

Запам'ятовує поточну зброю та щит у іменованому наборі.


<a id="api-uo-setautobuydelay"></a>
### [UO.SetAutoBuyDelay](UO-Topic-shops-vendors#uo-setautobuydelay)

[Магазини та продавці](UO-Topic-shops-vendors)

Встановлює затримку автоматичного придбання та зберігає поточний профіль.


<a id="api-uo-setautoselldelay"></a>
### [UO.SetAutoSellDelay](UO-Topic-shops-vendors#uo-setautoselldelay)

[Магазини та продавці](UO-Topic-shops-vendors)

Встановлює затримку автоматичного продажу та зберігає поточний профіль.


<a id="api-uo-setbadlocation"></a>
### [UO.SetBadLocation](UO-Topic-search-Part-2#uo-setbadlocation)

[Пошук](UO-Topic-search)

Додає X/Y до списку заборонених клітин для наступних маршрутів MoveXY, MoveXYZ та запитів GetPathArray/GetPathArray3D.


<a id="api-uo-setcatchbag"></a>
### [UO.SetCatchBag](UO-Topic-containers#uo-setcatchbag)

[Контейнери](UO-Topic-containers)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-setdefault"></a>
### [UO.SetDefault](UO-Topic-profiles-configuration#uo-setdefault)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Зберігає іменований або serial в стані runtime.


<a id="api-uo-seteasyuo"></a>
### [UO.SetEasyUO](UO-Topic-profiles-configuration#uo-seteasyuo)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Записує рядкове значення у Windows registry EasyUO.


<a id="api-uo-setevent"></a>
### [UO.SetEvent](UO-Topic-scripts-runtime#uo-setevent)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Включає або вимикає спостереження за змінами стану персонажа і дозволяє вибрати одноразову або реакцію, що повторюється. Наприклад, можна один раз скасувати target, що залишився, після смерті або отримувати попередження про низьку витривалість. Оброблювач задається окремо від умови; основний скрипт повинен продовжувати виконувати UO.Wait.


<a id="api-uo-seteventproc"></a>
### [UO.SetEventProc](UO-Topic-scripts-runtime#uo-seteventproc)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Призначає процедуру, яку клієнт запускатиме при зміні стану, що спостерігається: наприклад, при втраті здоров'я, зміні мани або появі нового mobile. Дозволяє відокремити реакцію від основного циклу. Реєстрація сама нічого не запускає: Основний скрипт має залишатися активним; C#-контрольні точки, WaitAsync та UO.Wait обробляють події.


<a id="api-uo-setrec"></a>
### [UO.SetRec](UO-Topic-record-playback#uo-setrec)

[Запис / Відтворення](UO-Topic-record-playback)

Готує запис наступної legacy-команди UO.


<a id="api-uo-setseason"></a>
### [UO.SetSeason](UO-Topic-sound-visual-environment#uo-setseason)

[Sound & Visual Environment](UO-Topic-sound-visual-environment)

Локально змінює сезон, що відображається.


<a id="api-uo-setshowz"></a>
### [UO.SetShowZ](UO-Topic-client-ui#uo-setshowz)

[Client UI](UO-Topic-client-ui)

Змінює локальний прапор showZ runtime.


<a id="api-uo-setsilentmode"></a>
### [UO.SetSilentMode](UO-Topic-client-ui#uo-setsilentmode)

[Client UI](UO-Topic-client-ui)

Змінює локальний прапор SilentMode runtime.


<a id="api-uo-setstatlockstate"></a>
### [UO.SetStatLockState](UO-Topic-character-Part-4#uo-setstatlockstate)

[Персонаж](UO-Topic-character)

Запитує зміну режиму характеристики.


<a id="api-uo-setstatstate"></a>
### [UO.SetStatState](UO-Topic-character-Part-4#uo-setstatstate)

[Персонаж](UO-Topic-character)

Запитує зміну режиму характеристики.


<a id="api-uo-shardname"></a>
### [UO.ShardName](UO-Topic-client-connection#uo-shardname)

[Клієнт і підключення](UO-Topic-client-connection)

Читає ім'я шарда.


<a id="api-uo-shutdownwindows"></a>
### [UO.ShutdownWindows](UO-Topic-conversion-compatibility#uo-shutdownwindows)

[Перетворення та сумісність](UO-Topic-conversion-compatibility)

Завжди відхиляє спробу вимкнення Windows зі скрипту.


<a id="api-uo-snap"></a>
### [UO.Snap](UO-Topic-client-ui#uo-snap)

[Client UI](UO-Topic-client-ui)

Зберігає фотографію графічного вікна клієнта.


<a id="api-uo-snoop"></a>
### [UO.Snoop](UO-Topic-skills#uo-snoop)

[Навички](UO-Topic-skills)

Використовує контейнер/об'єкт, зазвичай запитуючи його відкриття.


<a id="api-uo-sound"></a>
### [UO.Sound](UO-Topic-sound-visual-environment#uo-sound)

[Sound & Visual Environment](UO-Topic-sound-visual-environment)

Відтворює звук по ID із ресурсів клієнта.


<a id="api-uo-stealthcnt"></a>
### [UO.StealthCnt](UO-Topic-skills#uo-stealthcnt)

[Навички](UO-Topic-skills)

Читає локальний лічильник зміщення персонажа у скритності.


<a id="api-uo-stealthinfo"></a>
### [UO.ClientInfo](UO-Topic-diagnostics-introspection#uo-clientinfo)

[Діагностика та самоаналіз](UO-Topic-diagnostics-introspection)

Читає коротку інформацію про запущеного клієнта.


<a id="api-uo-Convert.ToString"></a>
### UO.Str

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksanim"></a>
### [UO.TicksAnim](UO-Topic-sound-visual-environment#uo-ticksanim)

[Sound & Visual Environment](UO-Topic-sound-visual-environment)

Читає збережену позначку TicksAnim.


<a id="api-uo-ticksuse"></a>
### [UO.TicksUse](UO-Topic-items-Part-2#uo-ticksuse)

[Предмети](UO-Topic-items)

Читає збережену позначку TicksUse.


<a id="api-uo-togglefly"></a>
### [UO.ToggleFly](UO-Topic-character-Part-4#uo-togglefly)

[Персонаж](UO-Topic-character)

Запитує перемикання польоту свого Gargoyle: із землі — у політ, із польоту — на землю. Це дія, а UO.Flying() тільки перевіряє стан. Команда стане в нагоді перед маршрутом, що вимагає певного режиму.


<a id="api-uo-unsetarm"></a>
### [UO.UnsetArm](UO-Topic-character-Part-5#uo-unsetarm)

[Персонаж](UO-Topic-character)

Видаляє запис іменованого набору зброї, не роззброюючи персонажа.


<a id="api-uo-unsetcatchbag"></a>
### [UO.UnsetCatchBag](UO-Topic-containers#uo-unsetcatchbag)

[Контейнери](UO-Topic-containers)

Очищує контейнер для прийому Grab.


<a id="api-uo-usefromground"></a>
### [UO.UseFromGround](UO-Topic-items-Part-2#uo-usefromground)

[Предмети](UO-Topic-items)

Шукає об'єкт заданого graphic на землі/у світі та відразу викликає його застосування. Зазвичай використовується для предметів, що лежать поруч, наприклад для відкриття рюкзака. Важлива особливість цього runtime: пошук заснований на FindType та може знайти також mobile з таким body; це не суворо item-only вибірка. Для предметів із явним радіусом та вибором найближчого використовуйте UseType(..., ground, ...).


<a id="api-uo-useotherpaperdollscroll"></a>
### [UO.UseOtherPaperdollScroll](UO-Topic-character-Part-5#uo-useotherpaperdollscroll)

[Персонаж](UO-Topic-character)

Використовує вказаний serial через bridge.UseObject, зазвичай відкриваючи paperdoll персонажа.


<a id="api-uo-useproxy"></a>
### [UO.UseProxy](UO-Topic-proxy#uo-useproxy)

[Проксі](UO-Topic-proxy)

Перевіряє, чи підключено цей сеанс через проксі.


<a id="api-uo-userec"></a>
### [UO.UseRec](UO-Topic-record-playback#uo-userec)

[Запис / Відтворення](UO-Topic-record-playback)

Повторює збережену legacy-команду UO.


<a id="api-uo-useselfpaperdollscroll"></a>
### [UO.UseSelfPaperdollScroll](UO-Topic-character-Part-5#uo-useselfpaperdollscroll)

[Персонаж](UO-Topic-character)

Використовує поточний персонаж, зазвичай відкриваючи paperdoll.


<a id="api-uo-usevirtue"></a>
### [UO.UseVirtue](UO-Topic-quests-virtues#uo-usevirtue)

[Завдання та чесноти](UO-Topic-quests-virtues)

Запитує застосування чесноти.


<a id="api-uo-version"></a>
### [UO.Version](UO-Topic-diagnostics-introspection#uo-version)

[Діагностика та самоаналіз](UO-Topic-diagnostics-introspection)

Друкує назву та версію runtime продукту.
<!-- EXECUTION-OWNERSHIP -->

## Стан виконання та ігрові налаштування

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

Галочка C# IDE у GUI керує редактором, а не виконанням рушія. Явний дозвіл модуля сесії в Manager є окремим керуванням.

[Стан виконання та ігрові налаштування](Script-Gameplay-Settings)
