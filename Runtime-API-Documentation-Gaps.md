# Проверка полноты справочника

[Аудит API](Runtime-API-Audit) · [Все команды](Runtime-API-All-Commands) · [BASIC](Basic-Language-Manual) · [Каталоги](Reference-Catalogs)

**Полная смысловая проверка ещё не закончена.** Наличие карточки и совпадение сигнатур не доказывают правильность всех параметров, игровых сценариев и переводов.

## Охват

| Проверка | Количество |
| --- | ---: |
| Страницы Wiki | 2312 |
| Имена вызываемых команд | 812 |
| Зарегистрированные перегрузки | 1298 |
| Встроенные значения | 191 |
| Уникальные основные карточки команд/значений | 880 |
| Карточки со структурными замечаниями | 322 |
| Страницы BASIC: 52 темы × 10 языков | 520 |
| Отсутствующие страницы BASIC | 0 |
| Регистрации членов объектов, проверенные на упоминание | 34 |

Проверены наличие карточек, сигнатур и имён параметров, явного результата, шаблонные пояснения, повторяющиеся примеры и присваивание Unit. Упоминание метода не доказывает полноту его описания. Имена команд и значений частично совпадают.

## Оставшаяся работа

| Проверка | Осталось |
| --- | ---: |
| Карточки с шаблонными пояснениями | 253 |
| Карточки с одинаковыми примерами | 108 |
| Карточки с присваиванием Unit | 30 |
| Содержательные разделы результата | 119 |
| Подробные комментированные примеры | 322 |
| Зафиксированная сверка с реализацией | 499 |
| Разборы внутренних функций | 603 |

Группы пересекаются и не складываются. Отсутствие автоматического замечания не подтверждает окончательную ручную проверку. Переводы содержания ещё не завершены; запасной язык не считается готовым переводом.

## Исправления текущего прохода

- Новые именованные типы AddType теперь используются поиском и действиями, сохраняются в профиле и корректно отменяют выбор. Добавлены полные карточки AddType и GetStaticArt с тремя разобранными сценариями; библиотека содержит 34 проверенные команды. Набор тестов с примерами BMP и именованными типами прошёл 95 проверок; движок — 1166 без пропусков. Новая полная проверка клиента выполнила 2894 теста и выявила три устаревших тестовых вызова AddType. После исправления входных параметров и имитации выбора все три проверки прошли повторно. Это не объявляется единым новым полным проходом без ошибок.
- В локальный Manual добавлены 12 разделов Wiki, 36 тем UO и 181 связанная справочная страница. Переходы проверены без сети, все 744 UO-команды распределены по темам; регистр алиасов не меняет раздел. Служебные названия разделов/тем переведены на десять языков. Содержание карточек всё ещё имеет неполные переводы. В реальном окне исправлено перекрытие пунктов заголовком при прокрутке; 18 сценариев навигации/панелей и отдельная проверка гампов прошли. Это проверка текущих исходных ресурсов с переносимым тестовым хостом, не финальной поставки.
- Новая IDE открывает и сохраняет текст с произвольными расширениями, включая .csk/.inc/.include/.txt, собственное расширение, текстовый .doc и имя без расширения. Для документа с другим определённым языком требуется явный выбор Basic. В настоящем окне проверены восемь файлов и Save As с сохранением расширения; двоичные документы не объявляются скриптами. Шестнадцать наборов проверок интерфейса и 135 целевых проверок проекта прошли; наборы пересекаются.

- Предыдущий полный прогон исходников клиента: 2814 тестов, 0 ошибок, 0 пропусков; язык и подсказки: 132 теста; предыдущий синхронизированный Classic: 104 целевых проверки. После расширения примеров событий прошли 65 целевых тестов Full и 73 теста Classic, включая ограничения варианта. Движок повторно прошёл все 1166 тестов уже со свежесобранной DLL. Отдельно прошли 14 наборов проверок интерфейса IDE, а затем проверки извлечения архивов и жизненного цикла отделённых окон. Эти наборы пересекаются; их числа не складываются.
- Восстановлена возможность нативной сборки. Свежие Full и Classic собраны из исходников; проверены загрузка библиотек, запуск двух экземпляров и корректный выход. Оба готовых клиента прошли первый вход в GameScene через локальный тестовый сервер с реальными игровыми файлами: одно login-подключение и одно game-подключение, без повтора, окно остаётся отзывчивым. Отдельный NativeAOT-процесс проверил 93 формы DLL-вызовов, Unicode, именованные аргументы, Windows.bas и примеры Class/Async. Это тестовые сборки; окончательная комплектация и игровой сервер не подтверждены.
- В IDE со свежесобранным переносимым хостом и поставляемыми ресурсами повторно прошли все 17 сценариев отдельных панелей справочника: каждый раздел закрепляется, разворачивается, отделяется и возвращается, поиск и выбор сохраняются после повторного открытия. Использован изолированный клиентский тестовый мир; это отдельная проверка интерфейса, не игра на шарде.
- Два самостоятельных проекта повторно собраны поставляемым BUILD_TEST_WINDOWS.cmd из чистой распаковки проверочного ZIP. Проверены 10891 исходный файл, целостность архива и неизменность исходников после сборки. Оба полученных клиента прошли локальный вход в GameScene. В этом проходе использован -SkipTests: управляемые тесты уже выполнены в рабочем проекте и повторно в распакованной папке не запускались. Это проверка состава и воспроизводимости сборки, не готовый финальный архив.
- [Followers](API-UO-Followers), [FollowersMax](API-UO-FollowersMax) и шесть алиасов объясняют занятые и доступные control slots, а не количество животных. Добавлены сценарии с разной стоимостью существ, проверкой свободных слотов перед Animal Taming и ограничениями косвенного подтверждения результата. Все десять языковых вариантов этих восьми карточек проверяются на выполнении примеров.
- Исправлены именованные списки исключений: [AddIgnoreList](API-UO-AddIgnoreList) использует переданное имя, [SelectIgnoreList](API-UO-SelectIgnoreList) включает правила type/hue в поддерживающих их поисках, [DeleteIgnoreList](API-UO-DeleteIgnoreList) и [ClearIgnoreList](API-UO-ClearIgnoreList) удаляют нужные правила. Проверены новые загруженные вещи, цвет, явные serial-исключения, сохранение и перенос старых настроек. Фильтр не скрывает предмет и не запрещает прямое действие по ID.
- В примере [Attack](API-UO-Attack) исправлено сравнение числового ID с hex-строкой: LastTarget возвращает числовое значение для сравнения с GetMobiles. Проверены разрешённые notoriety 5/6 и отказ для дружественной, мёртвой, невидимой, далёкой цели, предмета и отсутствующей цели.
- [SetEventProc](API-UO-SetEventProc) теперь содержит полные обработчики и очистку подписок, объясняет пять событий, необходимость UO.Wait, замену подписки и ограничения отдельного запуска процедур. SeeNewPlayer включает также NPC. Реальное выполнение примеров, изменение состояния, тела обработчиков, отсутствие процедуры и отключение проверены; серверные события и асинхронный запуск в игре остаются отдельной проверкой.
- [SetEvent](API-UO-SetEvent) теперь объясняет все три формы вызова: отключение, повторяющийся обработчик и одноразовую реакцию. Три полных сценария показывают отмену активной цели после смерти, предупреждение об усталости и замену обработчика маны. Проверены отсутствие немедленного запуска, повторение, одноразовое событие с отсутствующим обработчиком и снятие подписки в FINALLY. Числовой третий аргумент не задаёт имя процедуры; Unit не является подтверждением выполнения.
- Исправлены игровые сценарии [EquipT](API-UO-EquipT), [CloseClientUIWindow](API-UO-CloseClientUIWindow), [UseType](API-UO-UseType), [UseFromGround](API-UO-UseFromGround), [MoveItems](API-UO-MoveItems), [Buy](API-UO-Buy), [Sell](API-UO-Sell), [AutoBuy](API-UO-AutoBuy), [AutoBuyEx](API-UO-AutoBuyEx), [AutoSell](API-UO-AutoSell): назначение, все параметры, результат, ограничения и по три самостоятельных сценария. Убраны неверные body предметов, присваивание Unit и путаница между настройкой торговли и сделкой. Отдельная библиотека скриптов и запасной каталог IDE также обновлены.
- [Human](API-human) явно перечисляет мужские и женские тела, живые и призрачные формы трёх рас. Примеры поиска различают body, item graphic и serial; таблица не определяет принадлежность игроку.
- Исправлена ошибка UseType на этажах: для содержимого сумки проверяется мировая высота владельца/внешнего контейнера, а не внутренняя Z вещи. Проверяются вложенные сумки, положительная/отрицательная высота, ограничение maxZ, циклические данные и повторное использование общей высоты для множества стопок.
- В [каталоге заклинаний](Spell-Catalog) разделены 163 действия с фазой каста, семь пассивных Mastery и 12 подготовок боевого приёма. Распознавание слов каста проверено на совпадение коротких и длинных заклинаний. Ручной таймер — оценка, не изменение времени на сервере и не таймер длительности эффекта.
- Исправлены 49 ошибок самостоятельных блоков в языковых вводных страницах и руководствах объектов/общего использования. Отдельный проход фактических файлов Wiki проверил 6324 блоков vb/basic/injection и 22611 прямых вызовов: ошибок 0. Блоки других языков, динамические методы/обработчики и игровые эффекты этим проходом не исполнены. Уменьшение общего числа блоков после правки означает удаление повторяющихся шаблонов, а не потерю команд.
- [UseSkill](API-UO-UseSkill) и [Cast](API-UO-Cast) принимают ровно одно название. Формы с дополнительными параметрами удалены из runtime, подсказок и справочника. Цель задаётся отдельной командой. Hiding не получает чужую цель; Anatomy показана с отдельным WaitTargetObject.
- Удалены две отдельные команды перемещения. Сами заклинания Recall и Gate Travel доступны через [Cast](API-UO-Cast), с отдельно подготовленной целью.
- [Flying](API-UO-Flying) читает состояние, [ToggleFly](API-UO-ToggleFly) отправляет запрос переключения. Подробные примеры и проверки разделены.
- Исправлены массивы масок компактного поиска. Повтор ожидающего [MassMove](API-UO-MassMove) отключает режим до первого переноса.
- Добавлены [182 записи восьми школ магии](Spell-Catalog), [словарь навыков](Skill-Catalog) и [порядок работы со списками магазина](Shop-Lists). Переходы между каталогами и командами доступны и в клиентском Manual.
- Предыдущий проход сигнатур завершился 91 целевой проверкой клиента, 1166 тестами движка, 132 тестами языковых подсказок и 54 проверками индекса/предпросмотра API. Это исторические результаты до удаления команд, а не повторная проверка всех игровых эффектов; Declare использовал ранее собранную проверочную DLL.
- После удаления команд прошли 17 целевых тестов (отказ старых вызовов, сохранение Cast и примеров), 54 проверки индекса/предпросмотра и 132 теста языковых подсказок. Дополнительно прошли 52 проверки справочника и 163 проверки исходных контрактов.
- Загрузчик проверил 11730 примеров и 47895 прямых вызовов, ошибок 0. Проверка имён, числа аргументов и синтаксиса не заменяет игровое выполнение всех примеров.

До последнего изменения сигнатур раздельно прошли 78 тестов поиска и 690 сценариев команд. Предыдущий общий запуск был прерван после длительного выполнения и не считается успешным полным запуском.

## Все структурные замечания

При исправлении нужно читать реализацию и исполнять осмысленные примеры. Добавление заголовка само по себе не закрывает проблему.

| Карточка | Что проверить |
| --- | --- |
| [message](API-message) | Шаблонное пояснение |
| [messagebox](API-messagebox) | Шаблонное пояснение |
| [sleep](API-sleep) | Шаблонное пояснение |
| [UO.ActivateHandle](API-UO-ActivateHandle) | Шаблонное пояснение |
| [UO.AddChatUserIgnore](API-UO-AddChatUserIgnore) | Шаблонное пояснение |
| [UO.AddDir](API-UO-AddDir) | Шаблонное пояснение; Присваивание Unit |
| [UO.AddFigure](API-UO-AddFigure) | Нет объяснения результата; Шаблонное пояснение |
| [UO.AddGate](API-UO-AddGate) | Шаблонное пояснение; Присваивание Unit |
| [UO.AddGumpIgnoreByID](API-UO-AddGumpIgnoreByID) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.AddGumpIgnoreBySerial](API-UO-AddGumpIgnoreBySerial) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.AddJournalIgnore](API-UO-AddJournalIgnore) | Шаблонное пояснение |
| [UO.AddObject](API-UO-AddObject) | Шаблонное пояснение |
| [UO.AddRecall](API-UO-AddRecall) | Шаблонное пояснение; Присваивание Unit |
| [UO.AddStep](API-UO-AddStep) | Шаблонное пояснение; Присваивание Unit |
| [UO.AddToJournal](API-UO-AddToJournal) | Шаблонное пояснение |
| [UO.AddToSystemJournal](API-UO-AddToSystemJournal) | Шаблонное пояснение |
| [UO.AddToSystemJournalEx](API-UO-AddToSystemJournalEx) | Шаблонное пояснение |
| [UO.AddUserStatic](API-UO-AddUserStatic) | Нет объяснения результата; Шаблонное пояснение |
| [UO.AlwaysRun](API-UO-AlwaysRun) | Нет объяснения результата; Шаблонное пояснение |
| [UO.Arm](API-UO-Arm) | Шаблонное пояснение |
| [UO.AutoMenu](API-UO-AutoMenu) | Шаблонное пояснение |
| [UO.BandageSelf](API-UO-BandageSelf) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.BookClearText](API-UO-BookClearText) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.BookGetPageText](API-UO-BookGetPageText) | Нет объяснения результата; Шаблонное пояснение |
| [UO.BookSetHeader](API-UO-BookSetHeader) | Шаблонное пояснение |
| [UO.BookSetPageText](API-UO-BookSetPageText) | Шаблонное пояснение |
| [UO.BookSetText](API-UO-BookSetText) | Шаблонное пояснение |
| [UO.Bow](API-UO-Bow) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.BoxHack](API-UO-BoxHack) | Шаблонное пояснение |
| [UO.CallSub](API-UO-CallSub) | Шаблонное пояснение |
| [UO.CancelAllMenuHooks](API-UO-CancelAllMenuHooks) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.CancelGump](API-UO-CancelGump) | Шаблонное пояснение; Присваивание Unit |
| [UO.CancelMenu](API-UO-CancelMenu) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.CancelMove](API-UO-CancelMove) | Шаблонное пояснение |
| [UO.CastAbility](API-UO-CastAbility) | Нет объяснения результата; Шаблонное пояснение |
| [UO.CastToObject](API-UO-CastToObject) | Нет объяснения результата |
| [UO.ChangeJournalLength](API-UO-ChangeJournalLength) | Шаблонное пояснение; Присваивание Unit |
| [UO.ChangeProfile](API-UO-ChangeProfile) | Нет объяснения результата; Шаблонное пояснение |
| [UO.CharPrint](API-UO-CharPrint) | Шаблонное пояснение |
| [UO.CheckLag](API-UO-CheckLag) | Нет объяснения результата; Шаблонное пояснение |
| [UO.CheckLOS](API-UO-CheckLOS) | Нет объяснения результата; Шаблонное пояснение |
| [UO.CircleTrans](API-UO-CircleTrans) | Нет объяснения результата; Шаблонное пояснение |
| [UO.ClearChatUserIgnore](API-UO-ClearChatUserIgnore) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.ClearContextMenu](API-UO-ClearContextMenu) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.ClearFigures](API-UO-ClearFigures) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.ClearGumpsIgnore](API-UO-ClearGumpsIgnore) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.ClearInfoWindow](API-UO-ClearInfoWindow) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.ClearJournalIgnore](API-UO-ClearJournalIgnore) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.ClearShopList](API-UO-ClearShopList) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.ClearUserStatics](API-UO-ClearUserStatics) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.Click](API-UO-Click) | Шаблонное пояснение |
| [UO.ClickOnObject](API-UO-ClickOnObject) | Шаблонное пояснение |
| [UO.ClientMarkChar](API-UO-ClientMarkChar) | Шаблонное пояснение |
| [UO.ClientPrint](API-UO-ClientPrint) | Шаблонное пояснение |
| [UO.ClientPrintEx](API-UO-ClientPrintEx) | Шаблонное пояснение |
| [UO.CloseClientGump](API-UO-CloseClientGump) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.CloseHandle](API-UO-CloseHandle) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.CloseMenu](API-UO-CloseMenu) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.CloseUO](API-UO-CloseUO) | Шаблонное пояснение; Повторяющиеся примеры; Присваивание Unit |
| [UO.ColorPrint](API-UO-ColorPrint) | Шаблонное пояснение |
| [UO.ConColor](API-UO-ConColor) | Шаблонное пояснение |
| [UO.Connect](API-UO-Connect) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.ConnectedTime](API-UO-ConnectedTime) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.ConsoleEntryReply](API-UO-ConsoleEntryReply) | Шаблонное пояснение |
| [UO.ConsoleEntryUnicodeReply](API-UO-ConsoleEntryUnicodeReply) | Шаблонное пояснение |
| [UO.ConsolePrint](API-UO-ConsolePrint) | Шаблонное пояснение |
| [UO.ContainerOff](API-UO-ContainerOff) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.ConvertIntegerToFlags](API-UO-ConvertIntegerToFlags) | Нет объяснения результата; Шаблонное пояснение |
| [UO.Date](API-UO-Date) | Нет объяснения результата |
| [UO.DeleteObject](API-UO-DeleteObject) | Шаблонное пояснение |
| [UO.Disarm](API-UO-Disarm) | Нет объяснения результата |
| [UO.Disconnect](API-UO-Disconnect) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.DisconnectedTime](API-UO-DisconnectedTime) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.Dress](API-UO-Dress) | Шаблонное пояснение |
| [UO.DressSavedSet](API-UO-DressSavedSet) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.DressSpeed](API-UO-DressSpeed) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.DropCheckCoord](API-UO-DropCheckCoord) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.DropDelay](API-UO-DropDelay) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.Dump](API-UO-Dump) | Шаблонное пояснение; Присваивание Unit |
| [UO.Dye](API-UO-Dye) | Шаблонное пояснение; Присваивание Unit |
| [UO.EasyObject](API-UO-EasyObject) | Шаблонное пояснение; Присваивание Unit |
| [UO.EmoteAction](API-UO-EmoteAction) | Шаблонное пояснение |
| [UO.Equip](API-UO-Equip) | Нет объяснения результата; Шаблонное пояснение |
| [UO.EquipDressSet](API-UO-EquipDressSet) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.EquipItems](API-UO-EquipItems) | Нет объяснения результата; Шаблонное пояснение |
| [UO.EquipLastWeapon](API-UO-EquipLastWeapon) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.EUO2ID](API-UO-EUO2ID) | Нет объяснения результата; Шаблонное пояснение |
| [UO.EUO2Inj](API-UO-EUO2Inj) | Нет объяснения результата; Шаблонное пояснение |
| [UO.EUO2Type](API-UO-EUO2Type) | Нет объяснения результата; Шаблонное пояснение |
| [UO.Exec](API-UO-Exec) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.ExtChangeProfile](API-UO-ExtChangeProfile) | Нет объяснения результата; Шаблонное пояснение |
| [UO.ExtendedInfo](API-UO-ExtendedInfo) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.FillInfoWindow](API-UO-FillInfoWindow) | Шаблонное пояснение |
| [UO.FillNewWindow](API-UO-FillNewWindow) | Шаблонное пояснение |
| [UO.FilterSpeech](API-UO-FilterSpeech) | Шаблонное пояснение; Присваивание Unit |
| [UO.FilterWeather](API-UO-FilterWeather) | Шаблонное пояснение; Присваивание Unit |
| [UO.FixTalk](API-UO-FixTalk) | Шаблонное пояснение |
| [UO.FixWalk](API-UO-FixWalk) | Шаблонное пояснение |
| [UO.Forget](API-UO-Forget) | Шаблонное пояснение; Повторяющиеся примеры; Присваивание Unit |
| [UO.FunRunning](API-UO-FunRunning) | Нет объяснения результата; Шаблонное пояснение |
| [UO.GameServerIPString](API-UO-GameServerIPString) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.GetAbilityID](API-UO-GetAbilityID) | Нет объяснения результата; Шаблонное пояснение |
| [UO.GetAbilityName](API-UO-GetAbilityName) | Нет объяснения результата; Шаблонное пояснение |
| [UO.GetARStatus](API-UO-GetARStatus) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.GetBuffBarInfo](API-UO-GetBuffBarInfo) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.GetCharsListForShard](API-UO-GetCharsListForShard) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.GetContextMenu](API-UO-GetContextMenu) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.GetEasyUO](API-UO-GetEasyUO) | Нет объяснения результата; Шаблонное пояснение |
| [UO.GetFlags](API-UO-GetFlags) | Нет объяснения результата |
| [UO.GetGlobal](API-UO-GetGlobal) | Нет объяснения результата; Шаблонное пояснение |
| [UO.GetInfo](API-UO-GetInfo) | Нет объяснения результата; Шаблонное пояснение |
| [UO.GetLastMenuItems](API-UO-GetLastMenuItems) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.GetMenuItems](API-UO-GetMenuItems) | Нет объяснения результата; Шаблонное пояснение |
| [UO.GetMenuItemsEx](API-UO-GetMenuItemsEx) | Нет объяснения результата; Шаблонное пояснение |
| [UO.GetPauseScriptOnDisconnectStatus](API-UO-GetPauseScriptOnDisconnectStatus) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.GetPing](API-UO-GetPing) | Нет объяснения результата |
| [UO.GetPrice](API-UO-GetPrice) | Нет объяснения результата; Шаблонное пояснение |
| [UO.GetProfile](API-UO-GetProfile) | Нет объяснения результата |
| [UO.GetQuestArrow](API-UO-GetQuestArrow) | Нет объяснения результата; Шаблонное пояснение |
| [UO.GetRunMountTimer](API-UO-GetRunMountTimer) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.GetRunUnMountTimer](API-UO-GetRunUnMountTimer) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.GetShopList](API-UO-GetShopList) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.GetStatus](API-UO-GetStatus) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.GetTileXYM](API-UO-GetTileXYM) | Нет объяснения результата; Шаблонное пояснение |
| [UO.GetUserCodepage](API-UO-GetUserCodepage) | Нет объяснения результата |
| [UO.GetUserStatic](API-UO-GetUserStatic) | Нет объяснения результата |
| [UO.GetUserStatics](API-UO-GetUserStatics) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.GetWalkMountTimer](API-UO-GetWalkMountTimer) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.GetWalkUnmountTimer](API-UO-GetWalkUnmountTimer) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.GetWeaponAbilities](API-UO-GetWeaponAbilities) | Нет объяснения результата |
| [UO.GListClear](API-UO-GListClear) | Шаблонное пояснение |
| [UO.GListGet](API-UO-GListGet) | Нет объяснения результата; Шаблонное пояснение |
| [UO.GListPosName](API-UO-GListPosName) | Нет объяснения результата; Шаблонное пояснение |
| [UO.GListPosValue](API-UO-GListPosValue) | Нет объяснения результата; Шаблонное пояснение |
| [UO.GListSet](API-UO-GListSet) | Шаблонное пояснение |
| [UO.GListSize](API-UO-GListSize) | Нет объяснения результата |
| [UO.GlobalChatActiveChannel](API-UO-GlobalChatActiveChannel) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.GlobalChatChannelsList](API-UO-GlobalChatChannelsList) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.GlobalChatJoinChannel](API-UO-GlobalChatJoinChannel) | Шаблонное пояснение |
| [UO.GlobalChatLeaveChannel](API-UO-GlobalChatLeaveChannel) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.GlobalChatSendMsg](API-UO-GlobalChatSendMsg) | Шаблонное пояснение |
| [UO.Grab](API-UO-Grab) | Нет объяснения результата; Шаблонное пояснение |
| [UO.GumpObject](API-UO-GumpObject) | Шаблонное пояснение; Присваивание Unit |
| [UO.Help](API-UO-Help) | Шаблонное пояснение |
| [UO.HelpRequest](API-UO-HelpRequest) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.Hex2Int](API-UO-Hex2Int) | Нет объяснения результата |
| [UO.HTTP_Body](API-UO-HTTP_Body) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.HTTP_Get](API-UO-HTTP_Get) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.HTTP_Header](API-UO-HTTP_Header) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.HTTP_Post](API-UO-HTTP_Post) | Нет объяснения результата; Шаблонное пояснение |
| [UO.Ignore](API-UO-Ignore) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.IgnoreOff](API-UO-IgnoreOff) | Шаблонное пояснение |
| [UO.IgnoreReset](API-UO-IgnoreReset) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.InfoColor](API-UO-InfoColor) | Шаблонное пояснение |
| [UO.Inj2EUO](API-UO-Inj2EUO) | Нет объяснения результата; Шаблонное пояснение |
| [UO.Int2Hex](API-UO-Int2Hex) | Нет объяснения результата |
| [UO.InviteToParty](API-UO-InviteToParty) | Шаблонное пояснение |
| [UO.IsActiveSpellAbility](API-UO-IsActiveSpellAbility) | Нет объяснения результата |
| [UO.IsMineTile](API-UO-IsMineTile) | Нет объяснения результата |
| [UO.IsTreeTile](API-UO-IsTreeTile) | Нет объяснения результата |
| [UO.IsWaterTile](API-UO-IsWaterTile) | Нет объяснения результата |
| [UO.KeyPress](API-UO-KeyPress) | Шаблонное пояснение |
| [UO.LastAttack](API-UO-LastAttack) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.LastContainer](API-UO-LastContainer) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.LastObject](API-UO-LastObject) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.LastTile](API-UO-LastTile) | Нет объяснения результата; Шаблонное пояснение |
| [UO.Launch](API-UO-Launch) | Нет объяснения результата; Шаблонное пояснение |
| [UO.LClick](API-UO-LClick) | Шаблонное пояснение |
| [UO.LDblClick](API-UO-LDblClick) | Шаблонное пояснение |
| [UO.Light](API-UO-Light) | Шаблонное пояснение; Присваивание Unit |
| [UO.LoadHotkeys](API-UO-LoadHotkeys) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.LOSOptions](API-UO-LOSOptions) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.MakeFakeItem](API-UO-MakeFakeItem) | Шаблонное пояснение |
| [UO.MenuHookPresent](API-UO-MenuHookPresent) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.MenuPresent](API-UO-MenuPresent) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.MFGI](API-UO-MFGI) | Шаблонное пояснение |
| [UO.Morph](API-UO-Morph) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.MoveBoat](API-UO-MoveBoat) | Шаблонное пояснение |
| [UO.Msg](API-UO-Msg) | Шаблонное пояснение |
| [UO.OpenContainer](API-UO-OpenContainer) | Шаблонное пояснение |
| [UO.OpenDoor](API-UO-OpenDoor) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.OpenIDE](API-UO-OpenIDE) | Шаблонное пояснение |
| [UO.PartyAcceptInvite](API-UO-PartyAcceptInvite) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.PartyCanLootMe](API-UO-PartyCanLootMe) | Шаблонное пояснение |
| [UO.PartyDeclineInvite](API-UO-PartyDeclineInvite) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.PartyLeave](API-UO-PartyLeave) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.PartyMembersList](API-UO-PartyMembersList) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.PartyPrivateMessageTo](API-UO-PartyPrivateMessageTo) | Шаблонное пояснение |
| [UO.PartySay](API-UO-PartySay) | Шаблонное пояснение |
| [UO.PauseResumeScript](API-UO-PauseResumeScript) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.PlayWav](API-UO-PlayWav) | Нет объяснения результата; Шаблонное пояснение |
| [UO.Poison](API-UO-Poison) | Шаблонное пояснение; Присваивание Unit |
| [UO.Press](API-UO-Press) | Шаблонное пояснение |
| [UO.Print](API-UO-Print) | Шаблонное пояснение |
| [UO.PrivateGetTile](API-UO-PrivateGetTile) | Нет объяснения результата; Шаблонное пояснение |
| [UO.ProfileName](API-UO-ProfileName) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.ProfileShardName](API-UO-ProfileShardName) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.ProxyIP](API-UO-ProxyIP) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.ProxyPort](API-UO-ProxyPort) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.QuestRequest](API-UO-QuestRequest) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.RClick](API-UO-RClick) | Шаблонное пояснение |
| [UO.RDblClick](API-UO-RDblClick) | Шаблонное пояснение |
| [UO.ReadStaticsXY](API-UO-ReadStaticsXY) | Нет объяснения результата |
| [UO.ReceiveObjectName](API-UO-ReceiveObjectName) | Шаблонное пояснение |
| [UO.RemoveEarrings](API-UO-RemoveEarrings) | Шаблонное пояснение; Повторяющиеся примеры; Присваивание Unit |
| [UO.RemoveFigure](API-UO-RemoveFigure) | Нет объяснения результата; Шаблонное пояснение |
| [UO.RemoveFromParty](API-UO-RemoveFromParty) | Шаблонное пояснение |
| [UO.RemoveHat](API-UO-RemoveHat) | Шаблонное пояснение |
| [UO.RemoveNeckless](API-UO-RemoveNeckless) | Шаблонное пояснение; Повторяющиеся примеры; Присваивание Unit |
| [UO.RemoveRing](API-UO-RemoveRing) | Шаблонное пояснение |
| [UO.RemoveUserStatic](API-UO-RemoveUserStatic) | Нет объяснения результата |
| [UO.Rename](API-UO-Rename) | Шаблонное пояснение |
| [UO.RenameMobile](API-UO-RenameMobile) | Шаблонное пояснение |
| [UO.ReqProfile](API-UO-ReqProfile) | Шаблонное пояснение; Присваивание Unit |
| [UO.RequestContextMenu](API-UO-RequestContextMenu) | Шаблонное пояснение |
| [UO.RequestStats](API-UO-RequestStats) | Шаблонное пояснение |
| [UO.ReqVirtuesGump](API-UO-ReqVirtuesGump) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.Resend](API-UO-Resend) | Шаблонное пояснение; Повторяющиеся примеры; Присваивание Unit |
| [UO.ResetProfile](API-UO-ResetProfile) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.Salute](API-UO-Salute) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.SaveConfig](API-UO-SaveConfig) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.SaveHotkeys](API-UO-SaveHotkeys) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.Say](API-UO-Say) | Шаблонное пояснение |
| [UO.SayU](API-UO-SayU) | Шаблонное пояснение; Присваивание Unit |
| [UO.ScanInt](API-UO-ScanInt) | Нет объяснения результата; Шаблонное пояснение |
| [UO.SelectGump](API-UO-SelectGump) | Шаблонное пояснение |
| [UO.SendShopReply](API-UO-SendShopReply) | Шаблонное пояснение |
| [UO.ServerPrint](API-UO-ServerPrint) | Шаблонное пояснение |
| [UO.Set](API-UO-Set) | Шаблонное пояснение |
| [UO.SetARExtParams](API-UO-SetARExtParams) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.SetArm](API-UO-SetArm) | Шаблонное пояснение |
| [UO.SetARStatus](API-UO-SetARStatus) | Шаблонное пояснение |
| [UO.SetContextMenuHook](API-UO-SetContextMenuHook) | Шаблонное пояснение |
| [UO.SetDefault](API-UO-SetDefault) | Шаблонное пояснение; Повторяющиеся примеры; Присваивание Unit |
| [UO.SetDress](API-UO-SetDress) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.SetDressSpeed](API-UO-SetDressSpeed) | Шаблонное пояснение |
| [UO.SetEasyUO](API-UO-SetEasyUO) | Шаблонное пояснение |
| [UO.SetGlobal](API-UO-SetGlobal) | Шаблонное пояснение |
| [UO.SetGump](API-UO-SetGump) | Шаблонное пояснение |
| [UO.SetMulPath](API-UO-SetMulPath) | Шаблонное пояснение |
| [UO.SetPauseScriptOnDisconnectStatus](API-UO-SetPauseScriptOnDisconnectStatus) | Шаблонное пояснение |
| [UO.SetRec](API-UO-SetRec) | Шаблонное пояснение |
| [UO.SetReceivingContainer](API-UO-SetReceivingContainer) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.SetRunMountTimer](API-UO-SetRunMountTimer) | Шаблонное пояснение |
| [UO.SetRunUnmountTimer](API-UO-SetRunUnmountTimer) | Шаблонное пояснение |
| [UO.SetScriptName](API-UO-SetScriptName) | Шаблонное пояснение |
| [UO.SetSeason](API-UO-SetSeason) | Шаблонное пояснение; Присваивание Unit |
| [UO.SetShowZ](API-UO-SetShowZ) | Шаблонное пояснение |
| [UO.SetSilentMode](API-UO-SetSilentMode) | Шаблонное пояснение |
| [UO.SetWalkMountTimer](API-UO-SetWalkMountTimer) | Шаблонное пояснение |
| [UO.SetWalkUnmountTimer](API-UO-SetWalkUnmountTimer) | Шаблонное пояснение |
| [UO.SetWarMode](API-UO-SetWarMode) | Шаблонное пояснение |
| [UO.ShardName](API-UO-ShardName) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.ShardPath](API-UO-ShardPath) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.Shop](API-UO-Shop) | Шаблонное пояснение; Повторяющиеся примеры; Присваивание Unit |
| [UO.ShowJournal](API-UO-ShowJournal) | Шаблонное пояснение; Повторяющиеся примеры; Присваивание Unit |
| [UO.ShutdownWindows](API-UO-ShutdownWindows) | Шаблонное пояснение |
| [UO.SkillVal](API-UO-SkillVal) | Нет объяснения результата; Шаблонное пояснение |
| [UO.Snap](API-UO-Snap) | Нет объяснения результата; Шаблонное пояснение |
| [UO.Snoop](API-UO-Snoop) | Шаблонное пояснение; Присваивание Unit |
| [UO.Sound](API-UO-Sound) | Шаблонное пояснение; Присваивание Unit |
| [UO.Specmove](API-UO-Specmove) | Шаблонное пояснение |
| [UO.StealthCnt](API-UO-StealthCnt) | Нет объяснения результата |
| [UO.StopAllScripts](API-UO-StopAllScripts) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.StopBoat](API-UO-StopBoat) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.StopScript](API-UO-StopScript) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.SubExists](API-UO-SubExists) | Нет объяснения результата; Шаблонное пояснение |
| [UO.Target](API-UO-Target) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.TargetByResource](API-UO-TargetByResource) | Шаблонное пояснение |
| [UO.TextClear](API-UO-TextClear) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.TextClose](API-UO-TextClose) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.TextOpen](API-UO-TextOpen) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.TextPrint](API-UO-TextPrint) | Шаблонное пояснение |
| [UO.TicksAnim](API-UO-TicksAnim) | Нет объяснения результата |
| [UO.TicksDead](API-UO-TicksDead) | Нет объяснения результата |
| [UO.TicksSkill](API-UO-TicksSkill) | Нет объяснения результата |
| [UO.TicksSpell](API-UO-TicksSpell) | Нет объяснения результата |
| [UO.TicksUse](API-UO-TicksUse) | Нет объяснения результата |
| [UO.Time](API-UO-Time) | Нет объяснения результата |
| [UO.Timer](API-UO-Timer) | Нет объяснения результата |
| [UO.Track](API-UO-Track) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.Undress](API-UO-Undress) | Нет объяснения результата |
| [UO.Unequip](API-UO-Unequip) | Нет объяснения результата; Шаблонное пояснение |
| [UO.UnequipItems](API-UO-UnequipItems) | Нет объяснения результата; Шаблонное пояснение |
| [UO.UnsetArm](API-UO-UnsetArm) | Шаблонное пояснение |
| [UO.UnsetCatchBag](API-UO-UnsetCatchBag) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.UnsetDress](API-UO-UnsetDress) | Шаблонное пояснение |
| [UO.UnsetReceivingContainer](API-UO-UnsetReceivingContainer) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.UOSay](API-UO-UOSay) | Шаблонное пояснение |
| [UO.UOSayColor](API-UO-UOSayColor) | Шаблонное пояснение |
| [UO.UpdateFigure](API-UO-UpdateFigure) | Нет объяснения результата; Шаблонное пояснение |
| [UO.UpdateObject](API-UO-UpdateObject) | Шаблонное пояснение |
| [UO.UseAbility](API-UO-UseAbility) | Нет объяснения результата; Шаблонное пояснение |
| [UO.UseItemOnMobile](API-UO-UseItemOnMobile) | Шаблонное пояснение |
| [UO.UseObject](API-UO-UseObject) | Шаблонное пояснение |
| [UO.UseOtherPaperdollScroll](API-UO-UseOtherPaperdollScroll) | Шаблонное пояснение |
| [UO.UsePrimaryAbility](API-UO-UsePrimaryAbility) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.UseProxy](API-UO-UseProxy) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.UseRec](API-UO-UseRec) | Шаблонное пояснение |
| [UO.UserObject](API-UO-UserObject) | Шаблонное пояснение |
| [UO.UserStaticExists](API-UO-UserStaticExists) | Нет объяснения результата |
| [UO.UseSecondaryAbility](API-UO-UseSecondaryAbility) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.UseSelfPaperdollScroll](API-UO-UseSelfPaperdollScroll) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.UseVirtue](API-UO-UseVirtue) | Нет объяснения результата; Шаблонное пояснение |
| [UO.UseWorldObject](API-UO-UseWorldObject) | Шаблонное пояснение |
| [UO.VendorMenu](API-UO-VendorMenu) | Шаблонное пояснение; Присваивание Unit |
| [UO.Version](API-UO-Version) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.Wait](API-UO-Wait) | Шаблонное пояснение; Повторяющиеся примеры |
| [UO.WaitGumpCheck](API-UO-WaitGumpCheck) | Шаблонное пояснение; Присваивание Unit |
| [UO.WaitGumpEntry](API-UO-WaitGumpEntry) | Шаблонное пояснение; Присваивание Unit |
| [UO.WaitingForMenu](API-UO-WaitingForMenu) | Нет объяснения результата; Шаблонное пояснение |
| [UO.WaitingMenu](API-UO-WaitingMenu) | Нет объяснения результата |
| [UO.WaitMenu](API-UO-WaitMenu) | Шаблонное пояснение |
| [UO.WaitTarget](API-UO-WaitTarget) | Шаблонное пояснение |
| [UO.WaitTargetGround](API-UO-WaitTargetGround) | Шаблонное пояснение |
| [UO.WaitTargetObjectType](API-UO-WaitTargetObjectType) | Шаблонное пояснение |
| [UO.WaitTargetType](API-UO-WaitTargetType) | Шаблонное пояснение |
| [UO.WaitTextEntry](API-UO-WaitTextEntry) | Шаблонное пояснение |
| [UO.WarMode](API-UO-WarMode) | Нет объяснения результата; Шаблонное пояснение |
| [UO.WarTargetID](API-UO-WarTargetID) | Нет объяснения результата; Повторяющиеся примеры |
| [UO.WearItem](API-UO-WearItem) | Нет объяснения результата; Шаблонное пояснение |
| [wait](API-wait) | Шаблонное пояснение |

[Машинные данные проверки](https://raw.githubusercontent.com/wiki/LIHACHTETAN/ClassicUO-BadNewbie-BasicIDE/wiki-data/wiki-completeness.json). Окончательное оформление всей Wiki, переводы, серверные проверки и финальная сборка ещё не завершены.
