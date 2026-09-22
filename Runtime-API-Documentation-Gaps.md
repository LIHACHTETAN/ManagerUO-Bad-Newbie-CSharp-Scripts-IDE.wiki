# Проверка полноты справочника

[Аудит API](Runtime-API-Audit) · [Все команды](Runtime-API-All-Commands) · [BASIC](Basic-Language-Manual) · [Специальные значения](Constants-and-Special-Values)

**Полная проверка содержания ещё не закончена.** Наличие карточки и совпадение сигнатур не означают, что каждый параметр и игровой сценарий уже объяснены правильно.

## Охват структурной проверки

Просмотрен весь текущий каталог опубликованных основных карточек; данные сопоставлены с реестром движка. Для каждой перегрузки проверено наличие сигнатуры, для каждого имени параметра — наличие в разделе параметров. Это проверка структуры, а не доказательство правильности значений, диапазонов, поведения и переводов.

| Объект проверки | Количество |
| --- | ---: |
| Страницы Wiki в проходе | 2131 |
| Имена вызываемых команд | 814 |
| Зарегистрированные перегрузки | 1316 |
| Встроенные значения | 191 |
| Уникальные основные карточки команд/значений | 882 |
| Карточки с обнаруженными структурными проблемами | 348 |
| Страницы BASIC: 52 темы × 10 языков | 520 |
| Отсутствующие страницы BASIC из этих 520 | 0 |
| Регистрации методов/свойств объектов, проверенные на упоминание | 34 |

Имена команд и встроенных значений частично совпадают, поэтому 814 + 191 не равны числу уникальных карточек. Все 34 регистрации членов объектов упоминаются в соответствующих руководствах; одно упоминание не подтверждает полный разбор параметров каждого метода.

## Что ещё требует работы

| Проверка | Осталось |
| --- | ---: |
| Карточки с общими фразами вместо конкретных пояснений | 277 |
| Карточки с одинаковыми примерами | 110 |
| Карточки с присваиванием результата команды Unit | 39 |
| Содержательные разделы результата в клиентском справочнике | 129 |
| Подробные комментированные примеры | 348 |
| Зафиксированная сверка с реализацией | 525 |
| Разборы внутренних функций | 627 |

Эти группы пересекаются: их нельзя складывать. Отсутствие автоматического замечания тоже не означает завершённой ручной проверки. Для остальных девяти языков пока остаются 630 неполных карточек команд на язык; переведённые названия интерфейса не заменяют перевод содержания.

## Исправления этого прохода

- Переписаны [AddFindList](API-UO-AddFindList), [ClearFindList](API-UO-ClearFindList), [DeleteFindList](API-UO-DeleteFindList), [InfoFindList](API-UO-InfoFindList) и [FindList](API-UO-FindList): имена наборов, type/hue, все семь параметров поиска, defaults, приоритет, несколько notoriety, IncludeIgnored, результат и влияние на состояние поиска. Для каждой — три разные полные программы с комментариями.
- Исправлены [FontColor](API-UO-FontColor) и [UOAMessage](API-UO-UOAMessage): FontColor влияет на локальный UOAMessage данного runtime, а не на речь персонажа. Описаны hue, Unit, отсутствие getter и возврат к заданной базовой настройке.
- В [Follow](API-UO-Follow) разделены реальные внутренние методы StartAt и Update; объединённого метода с именем «StartAt / Update» в проекте нет.
- Найдена и исправлена ошибка FindList: полностью ошибочная маска notoriety больше не превращается в поиск без фильтра. Предварительный тест воспроизвёл ошибку; после исправления прошли все 73 теста набора поиска, в том числе выполнение 42 копируемых примеров root/RU на заданном тестовом мире. Вызов переноса в учебном примере перехватывался и проверялся по аргументам; отправка на сервер не выполнялась.
- Загрузчик проверил 11 635 примеров и 46 193 прямых вызова, ошибок 0. Проверены имя и число аргументов; это не исполнение всех игровых действий. Пять тестов самого структурного аудитора и 52 проверки текущего справочника прошли.

Изменённые карточки сформированы из тех же источников, что API Manual проекта и папок клиента. Сборка полного релиза и живые серверные сценарии этим проходом не сертифицированы.

## Конкретные карточки с замечаниями

Ниже перечислены все структурные находки, а не выборка. При исправлении нужно читать реализацию и проверять примеры; механическое добавление заголовка не закрывает смысловой пробел.

| Карточка | Что проверить и исправить |
| --- | --- |
| [message](API-message) | Шаблонное пояснение |
| [messagebox](API-messagebox) | Шаблонное пояснение |
| [sleep](API-sleep) | Шаблонное пояснение |
| [UO.ActivateHandle](API-UO-ActivateHandle) | Шаблонное пояснение |
| [UO.AddChatUserIgnore](API-UO-AddChatUserIgnore) | Шаблонное пояснение |
| [UO.AddDir](API-UO-AddDir) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.AddFigure](API-UO-AddFigure) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.AddGate](API-UO-AddGate) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.AddGumpIgnoreByID](API-UO-AddGumpIgnoreByID) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.AddGumpIgnoreBySerial](API-UO-AddGumpIgnoreBySerial) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.AddIgnoreList](API-UO-AddIgnoreList) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.AddJournalIgnore](API-UO-AddJournalIgnore) | Шаблонное пояснение |
| [UO.AddObject](API-UO-AddObject) | Шаблонное пояснение |
| [UO.AddRecall](API-UO-AddRecall) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.AddStep](API-UO-AddStep) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.AddToJournal](API-UO-AddToJournal) | Шаблонное пояснение |
| [UO.AddToSystemJournal](API-UO-AddToSystemJournal) | Шаблонное пояснение |
| [UO.AddToSystemJournalEx](API-UO-AddToSystemJournalEx) | Шаблонное пояснение |
| [UO.AddType](API-UO-AddType) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.AddUserStatic](API-UO-AddUserStatic) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.AlwaysRun](API-UO-AlwaysRun) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.Arm](API-UO-Arm) | Шаблонное пояснение |
| [UO.AutoBuy](API-UO-AutoBuy) | Шаблонное пояснение |
| [UO.AutoBuyEx](API-UO-AutoBuyEx) | Шаблонное пояснение |
| [UO.AutoMenu](API-UO-AutoMenu) | Шаблонное пояснение |
| [UO.AutoSell](API-UO-AutoSell) | Шаблонное пояснение |
| [UO.BandageSelf](API-UO-BandageSelf) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.BookClearText](API-UO-BookClearText) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.BookGetPageText](API-UO-BookGetPageText) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.BookSetHeader](API-UO-BookSetHeader) | Шаблонное пояснение |
| [UO.BookSetPageText](API-UO-BookSetPageText) | Шаблонное пояснение |
| [UO.BookSetText](API-UO-BookSetText) | Шаблонное пояснение |
| [UO.Bow](API-UO-Bow) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.BoxHack](API-UO-BoxHack) | Шаблонное пояснение |
| [UO.Buy](API-UO-Buy) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.CallSub](API-UO-CallSub) | Шаблонное пояснение |
| [UO.CancelAllMenuHooks](API-UO-CancelAllMenuHooks) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.CancelGump](API-UO-CancelGump) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.CancelMenu](API-UO-CancelMenu) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.CancelMove](API-UO-CancelMove) | Шаблонное пояснение |
| [UO.Cast](API-UO-Cast) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.CastAbility](API-UO-CastAbility) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.CastToObject](API-UO-CastToObject) | Нет явного раздела результата |
| [UO.ChangeJournalLength](API-UO-ChangeJournalLength) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.ChangeProfile](API-UO-ChangeProfile) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.CharPrint](API-UO-CharPrint) | Шаблонное пояснение |
| [UO.CheckLag](API-UO-CheckLag) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.CheckLOS](API-UO-CheckLOS) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.CircleTrans](API-UO-CircleTrans) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.ClearChatUserIgnore](API-UO-ClearChatUserIgnore) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.ClearContextMenu](API-UO-ClearContextMenu) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.ClearFigures](API-UO-ClearFigures) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.ClearGumpsIgnore](API-UO-ClearGumpsIgnore) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.ClearIgnoreList](API-UO-ClearIgnoreList) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.ClearInfoWindow](API-UO-ClearInfoWindow) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.ClearJournalIgnore](API-UO-ClearJournalIgnore) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.ClearShopList](API-UO-ClearShopList) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.ClearUserStatics](API-UO-ClearUserStatics) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.Click](API-UO-Click) | Шаблонное пояснение |
| [UO.ClickOnObject](API-UO-ClickOnObject) | Шаблонное пояснение |
| [UO.ClientMarkChar](API-UO-ClientMarkChar) | Шаблонное пояснение |
| [UO.ClientPrint](API-UO-ClientPrint) | Шаблонное пояснение |
| [UO.ClientPrintEx](API-UO-ClientPrintEx) | Шаблонное пояснение |
| [UO.CloseClientGump](API-UO-CloseClientGump) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.CloseClientUIWindow](API-UO-CloseClientUIWindow) | Шаблонное пояснение |
| [UO.CloseHandle](API-UO-CloseHandle) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.CloseMenu](API-UO-CloseMenu) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.CloseUO](API-UO-CloseUO) | Шаблонное пояснение; Повторяющийся код примеров; Пример присваивает Unit |
| [UO.ColorPrint](API-UO-ColorPrint) | Шаблонное пояснение |
| [UO.ConColor](API-UO-ConColor) | Шаблонное пояснение |
| [UO.Connect](API-UO-Connect) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.ConnectedTime](API-UO-ConnectedTime) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.ConsoleEntryReply](API-UO-ConsoleEntryReply) | Шаблонное пояснение |
| [UO.ConsoleEntryUnicodeReply](API-UO-ConsoleEntryUnicodeReply) | Шаблонное пояснение |
| [UO.ConsolePrint](API-UO-ConsolePrint) | Шаблонное пояснение |
| [UO.ContainerOff](API-UO-ContainerOff) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.ConvertIntegerToFlags](API-UO-ConvertIntegerToFlags) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.Date](API-UO-Date) | Нет явного раздела результата |
| [UO.DeleteIgnoreList](API-UO-DeleteIgnoreList) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.DeleteObject](API-UO-DeleteObject) | Шаблонное пояснение |
| [UO.Disarm](API-UO-Disarm) | Нет явного раздела результата |
| [UO.Disconnect](API-UO-Disconnect) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.DisconnectedTime](API-UO-DisconnectedTime) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.Dress](API-UO-Dress) | Шаблонное пояснение |
| [UO.DressSavedSet](API-UO-DressSavedSet) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.DressSpeed](API-UO-DressSpeed) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.DropCheckCoord](API-UO-DropCheckCoord) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.DropDelay](API-UO-DropDelay) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.Dump](API-UO-Dump) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.Dye](API-UO-Dye) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.EasyObject](API-UO-EasyObject) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.EmoteAction](API-UO-EmoteAction) | Шаблонное пояснение |
| [UO.Equip](API-UO-Equip) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.EquipDressSet](API-UO-EquipDressSet) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.EquipItems](API-UO-EquipItems) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.EquipLastWeapon](API-UO-EquipLastWeapon) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.EquipT](API-UO-EquipT) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.EUO2ID](API-UO-EUO2ID) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.EUO2Inj](API-UO-EUO2Inj) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.EUO2Type](API-UO-EUO2Type) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.Exec](API-UO-Exec) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.ExtChangeProfile](API-UO-ExtChangeProfile) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.ExtendedInfo](API-UO-ExtendedInfo) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.FillInfoWindow](API-UO-FillInfoWindow) | Шаблонное пояснение |
| [UO.FillNewWindow](API-UO-FillNewWindow) | Шаблонное пояснение |
| [UO.FilterSpeech](API-UO-FilterSpeech) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.FilterWeather](API-UO-FilterWeather) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.FindAnyType](API-UO-FindAnyType) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.FindByNotoriety](API-UO-FindByNotoriety) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.FindNotoriety](API-UO-FindNotoriety) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.FixTalk](API-UO-FixTalk) | Шаблонное пояснение |
| [UO.FixWalk](API-UO-FixWalk) | Шаблонное пояснение |
| [UO.Forget](API-UO-Forget) | Шаблонное пояснение; Повторяющийся код примеров; Пример присваивает Unit |
| [UO.FunRunning](API-UO-FunRunning) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.GameServerIPString](API-UO-GameServerIPString) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.Gate](API-UO-Gate) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.GetAbilityID](API-UO-GetAbilityID) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.GetAbilityName](API-UO-GetAbilityName) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.GetARStatus](API-UO-GetARStatus) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.GetBuffBarInfo](API-UO-GetBuffBarInfo) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.GetCharsListForShard](API-UO-GetCharsListForShard) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.GetContextMenu](API-UO-GetContextMenu) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.GetEasyUO](API-UO-GetEasyUO) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.GetFlags](API-UO-GetFlags) | Нет явного раздела результата |
| [UO.GetGlobal](API-UO-GetGlobal) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.GetInfo](API-UO-GetInfo) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.GetLastMenuItems](API-UO-GetLastMenuItems) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.GetMenuItems](API-UO-GetMenuItems) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.GetMenuItemsEx](API-UO-GetMenuItemsEx) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.GetPauseScriptOnDisconnectStatus](API-UO-GetPauseScriptOnDisconnectStatus) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.GetPing](API-UO-GetPing) | Нет явного раздела результата |
| [UO.GetPrice](API-UO-GetPrice) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.GetProfile](API-UO-GetProfile) | Нет явного раздела результата |
| [UO.GetQuestArrow](API-UO-GetQuestArrow) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.GetRunMountTimer](API-UO-GetRunMountTimer) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.GetRunUnMountTimer](API-UO-GetRunUnMountTimer) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.GetShopList](API-UO-GetShopList) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.GetStaticArt](API-UO-GetStaticArt) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.GetStatus](API-UO-GetStatus) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.GetTileXYM](API-UO-GetTileXYM) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.GetUserCodepage](API-UO-GetUserCodepage) | Нет явного раздела результата |
| [UO.GetUserStatic](API-UO-GetUserStatic) | Нет явного раздела результата |
| [UO.GetUserStatics](API-UO-GetUserStatics) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.GetWalkMountTimer](API-UO-GetWalkMountTimer) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.GetWalkUnmountTimer](API-UO-GetWalkUnmountTimer) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.GetWeaponAbilities](API-UO-GetWeaponAbilities) | Нет явного раздела результата |
| [UO.GListClear](API-UO-GListClear) | Шаблонное пояснение |
| [UO.GListGet](API-UO-GListGet) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.GListPosName](API-UO-GListPosName) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.GListPosValue](API-UO-GListPosValue) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.GListSet](API-UO-GListSet) | Шаблонное пояснение |
| [UO.GListSize](API-UO-GListSize) | Нет явного раздела результата |
| [UO.GlobalChatActiveChannel](API-UO-GlobalChatActiveChannel) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.GlobalChatChannelsList](API-UO-GlobalChatChannelsList) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.GlobalChatJoinChannel](API-UO-GlobalChatJoinChannel) | Шаблонное пояснение |
| [UO.GlobalChatLeaveChannel](API-UO-GlobalChatLeaveChannel) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.GlobalChatSendMsg](API-UO-GlobalChatSendMsg) | Шаблонное пояснение |
| [UO.Grab](API-UO-Grab) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.GumpObject](API-UO-GumpObject) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.Help](API-UO-Help) | Шаблонное пояснение |
| [UO.HelpRequest](API-UO-HelpRequest) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.Hex2Int](API-UO-Hex2Int) | Нет явного раздела результата |
| [UO.HTTP_Body](API-UO-HTTP_Body) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.HTTP_Get](API-UO-HTTP_Get) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.HTTP_Header](API-UO-HTTP_Header) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.HTTP_Post](API-UO-HTTP_Post) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.Ignore](API-UO-Ignore) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.IgnoreOff](API-UO-IgnoreOff) | Шаблонное пояснение |
| [UO.IgnoreReset](API-UO-IgnoreReset) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.InfoColor](API-UO-InfoColor) | Шаблонное пояснение |
| [UO.Inj2EUO](API-UO-Inj2EUO) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.Int2Hex](API-UO-Int2Hex) | Нет явного раздела результата |
| [UO.InviteToParty](API-UO-InviteToParty) | Шаблонное пояснение |
| [UO.IsActiveSpellAbility](API-UO-IsActiveSpellAbility) | Нет явного раздела результата |
| [UO.IsMineTile](API-UO-IsMineTile) | Нет явного раздела результата |
| [UO.IsTreeTile](API-UO-IsTreeTile) | Нет явного раздела результата |
| [UO.IsWaterTile](API-UO-IsWaterTile) | Нет явного раздела результата |
| [UO.KeyPress](API-UO-KeyPress) | Шаблонное пояснение |
| [UO.LastAttack](API-UO-LastAttack) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.LastContainer](API-UO-LastContainer) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.LastObject](API-UO-LastObject) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.LastTile](API-UO-LastTile) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.Launch](API-UO-Launch) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.LClick](API-UO-LClick) | Шаблонное пояснение |
| [UO.LDblClick](API-UO-LDblClick) | Шаблонное пояснение |
| [UO.Light](API-UO-Light) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.LoadHotkeys](API-UO-LoadHotkeys) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.LOSOptions](API-UO-LOSOptions) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.MakeFakeItem](API-UO-MakeFakeItem) | Шаблонное пояснение |
| [UO.MenuHookPresent](API-UO-MenuHookPresent) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.MenuPresent](API-UO-MenuPresent) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.MFGI](API-UO-MFGI) | Шаблонное пояснение |
| [UO.Morph](API-UO-Morph) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.MoveBoat](API-UO-MoveBoat) | Шаблонное пояснение |
| [UO.MoveItems](API-UO-MoveItems) | Нет явного раздела результата |
| [UO.Msg](API-UO-Msg) | Шаблонное пояснение |
| [UO.OpenContainer](API-UO-OpenContainer) | Шаблонное пояснение |
| [UO.OpenDoor](API-UO-OpenDoor) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.OpenIDE](API-UO-OpenIDE) | Шаблонное пояснение |
| [UO.PartyAcceptInvite](API-UO-PartyAcceptInvite) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.PartyCanLootMe](API-UO-PartyCanLootMe) | Шаблонное пояснение |
| [UO.PartyDeclineInvite](API-UO-PartyDeclineInvite) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.PartyLeave](API-UO-PartyLeave) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.PartyMembersList](API-UO-PartyMembersList) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.PartyPrivateMessageTo](API-UO-PartyPrivateMessageTo) | Шаблонное пояснение |
| [UO.PartySay](API-UO-PartySay) | Шаблонное пояснение |
| [UO.PauseResumeScript](API-UO-PauseResumeScript) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.PlayWav](API-UO-PlayWav) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.Poison](API-UO-Poison) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.Press](API-UO-Press) | Шаблонное пояснение |
| [UO.Print](API-UO-Print) | Шаблонное пояснение |
| [UO.PrivateGetTile](API-UO-PrivateGetTile) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.ProfileName](API-UO-ProfileName) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.ProfileShardName](API-UO-ProfileShardName) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.ProxyIP](API-UO-ProxyIP) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.ProxyPort](API-UO-ProxyPort) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.QuestRequest](API-UO-QuestRequest) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.RClick](API-UO-RClick) | Шаблонное пояснение |
| [UO.RDblClick](API-UO-RDblClick) | Шаблонное пояснение |
| [UO.ReadStaticsXY](API-UO-ReadStaticsXY) | Нет явного раздела результата |
| [UO.Recall](API-UO-Recall) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.ReceiveObjectName](API-UO-ReceiveObjectName) | Шаблонное пояснение |
| [UO.RemoveEarrings](API-UO-RemoveEarrings) | Шаблонное пояснение; Повторяющийся код примеров; Пример присваивает Unit |
| [UO.RemoveFigure](API-UO-RemoveFigure) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.RemoveFromParty](API-UO-RemoveFromParty) | Шаблонное пояснение |
| [UO.RemoveHat](API-UO-RemoveHat) | Шаблонное пояснение |
| [UO.RemoveNeckless](API-UO-RemoveNeckless) | Шаблонное пояснение; Повторяющийся код примеров; Пример присваивает Unit |
| [UO.RemoveRing](API-UO-RemoveRing) | Шаблонное пояснение |
| [UO.RemoveUserStatic](API-UO-RemoveUserStatic) | Нет явного раздела результата |
| [UO.Rename](API-UO-Rename) | Шаблонное пояснение |
| [UO.RenameMobile](API-UO-RenameMobile) | Шаблонное пояснение |
| [UO.ReqProfile](API-UO-ReqProfile) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.RequestContextMenu](API-UO-RequestContextMenu) | Шаблонное пояснение |
| [UO.RequestStats](API-UO-RequestStats) | Шаблонное пояснение |
| [UO.ReqVirtuesGump](API-UO-ReqVirtuesGump) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.Resend](API-UO-Resend) | Шаблонное пояснение; Повторяющийся код примеров; Пример присваивает Unit |
| [UO.ResetProfile](API-UO-ResetProfile) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.Salute](API-UO-Salute) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.SaveConfig](API-UO-SaveConfig) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.SaveHotkeys](API-UO-SaveHotkeys) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.Say](API-UO-Say) | Шаблонное пояснение |
| [UO.SayU](API-UO-SayU) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.ScanInt](API-UO-ScanInt) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.SelectGump](API-UO-SelectGump) | Шаблонное пояснение |
| [UO.SelectIgnoreList](API-UO-SelectIgnoreList) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.Sell](API-UO-Sell) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.SendShopReply](API-UO-SendShopReply) | Шаблонное пояснение |
| [UO.ServerPrint](API-UO-ServerPrint) | Шаблонное пояснение |
| [UO.Set](API-UO-Set) | Шаблонное пояснение |
| [UO.SetARExtParams](API-UO-SetARExtParams) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.SetArm](API-UO-SetArm) | Шаблонное пояснение |
| [UO.SetARStatus](API-UO-SetARStatus) | Шаблонное пояснение |
| [UO.SetContextMenuHook](API-UO-SetContextMenuHook) | Шаблонное пояснение |
| [UO.SetDefault](API-UO-SetDefault) | Шаблонное пояснение; Повторяющийся код примеров; Пример присваивает Unit |
| [UO.SetDress](API-UO-SetDress) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.SetDressSpeed](API-UO-SetDressSpeed) | Шаблонное пояснение |
| [UO.SetEasyUO](API-UO-SetEasyUO) | Шаблонное пояснение |
| [UO.SetEvent](API-UO-SetEvent) | Шаблонное пояснение |
| [UO.SetEventProc](API-UO-SetEventProc) | Шаблонное пояснение |
| [UO.SetGlobal](API-UO-SetGlobal) | Шаблонное пояснение |
| [UO.SetGump](API-UO-SetGump) | Шаблонное пояснение |
| [UO.SetMulPath](API-UO-SetMulPath) | Шаблонное пояснение |
| [UO.SetPauseScriptOnDisconnectStatus](API-UO-SetPauseScriptOnDisconnectStatus) | Шаблонное пояснение |
| [UO.SetRec](API-UO-SetRec) | Шаблонное пояснение |
| [UO.SetReceivingContainer](API-UO-SetReceivingContainer) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.SetRunMountTimer](API-UO-SetRunMountTimer) | Шаблонное пояснение |
| [UO.SetRunUnmountTimer](API-UO-SetRunUnmountTimer) | Шаблонное пояснение |
| [UO.SetScriptName](API-UO-SetScriptName) | Шаблонное пояснение |
| [UO.SetSeason](API-UO-SetSeason) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.SetShowZ](API-UO-SetShowZ) | Шаблонное пояснение |
| [UO.SetSilentMode](API-UO-SetSilentMode) | Шаблонное пояснение |
| [UO.SetWalkMountTimer](API-UO-SetWalkMountTimer) | Шаблонное пояснение |
| [UO.SetWalkUnmountTimer](API-UO-SetWalkUnmountTimer) | Шаблонное пояснение |
| [UO.SetWarMode](API-UO-SetWarMode) | Шаблонное пояснение |
| [UO.ShardName](API-UO-ShardName) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.ShardPath](API-UO-ShardPath) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.Shop](API-UO-Shop) | Шаблонное пояснение; Повторяющийся код примеров; Пример присваивает Unit |
| [UO.ShowJournal](API-UO-ShowJournal) | Шаблонное пояснение; Повторяющийся код примеров; Пример присваивает Unit |
| [UO.ShutdownWindows](API-UO-ShutdownWindows) | Шаблонное пояснение |
| [UO.SkillVal](API-UO-SkillVal) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.Snap](API-UO-Snap) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.Snoop](API-UO-Snoop) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.Sound](API-UO-Sound) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.Specmove](API-UO-Specmove) | Шаблонное пояснение |
| [UO.StealthCnt](API-UO-StealthCnt) | Нет явного раздела результата |
| [UO.StopAllScripts](API-UO-StopAllScripts) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.StopBoat](API-UO-StopBoat) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.StopScript](API-UO-StopScript) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.SubExists](API-UO-SubExists) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.Target](API-UO-Target) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.TargetByResource](API-UO-TargetByResource) | Шаблонное пояснение |
| [UO.TextClear](API-UO-TextClear) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.TextClose](API-UO-TextClose) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.TextOpen](API-UO-TextOpen) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.TextPrint](API-UO-TextPrint) | Шаблонное пояснение |
| [UO.TicksAnim](API-UO-TicksAnim) | Нет явного раздела результата |
| [UO.TicksDead](API-UO-TicksDead) | Нет явного раздела результата |
| [UO.TicksSkill](API-UO-TicksSkill) | Нет явного раздела результата |
| [UO.TicksSpell](API-UO-TicksSpell) | Нет явного раздела результата |
| [UO.TicksUse](API-UO-TicksUse) | Нет явного раздела результата |
| [UO.Time](API-UO-Time) | Нет явного раздела результата |
| [UO.Timer](API-UO-Timer) | Нет явного раздела результата |
| [UO.ToggleFly](API-UO-ToggleFly) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.Track](API-UO-Track) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.Undress](API-UO-Undress) | Нет явного раздела результата |
| [UO.Unequip](API-UO-Unequip) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.UnequipItems](API-UO-UnequipItems) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.UnsetArm](API-UO-UnsetArm) | Шаблонное пояснение |
| [UO.UnsetCatchBag](API-UO-UnsetCatchBag) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.UnsetDress](API-UO-UnsetDress) | Шаблонное пояснение |
| [UO.UnsetReceivingContainer](API-UO-UnsetReceivingContainer) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.UOSay](API-UO-UOSay) | Шаблонное пояснение |
| [UO.UOSayColor](API-UO-UOSayColor) | Шаблонное пояснение |
| [UO.UpdateFigure](API-UO-UpdateFigure) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.UpdateObject](API-UO-UpdateObject) | Шаблонное пояснение |
| [UO.UseAbility](API-UO-UseAbility) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.UseFromGround](API-UO-UseFromGround) | Нет явного раздела результата |
| [UO.UseItemOnMobile](API-UO-UseItemOnMobile) | Шаблонное пояснение |
| [UO.UseObject](API-UO-UseObject) | Шаблонное пояснение |
| [UO.UseOtherPaperdollScroll](API-UO-UseOtherPaperdollScroll) | Шаблонное пояснение |
| [UO.UsePrimaryAbility](API-UO-UsePrimaryAbility) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.UseProxy](API-UO-UseProxy) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.UseRec](API-UO-UseRec) | Шаблонное пояснение |
| [UO.UserObject](API-UO-UserObject) | Шаблонное пояснение |
| [UO.UserStaticExists](API-UO-UserStaticExists) | Нет явного раздела результата |
| [UO.UseSecondaryAbility](API-UO-UseSecondaryAbility) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.UseSelfPaperdollScroll](API-UO-UseSelfPaperdollScroll) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.UseSkill](API-UO-UseSkill) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.UseType](API-UO-UseType) | Нет явного раздела результата; Шаблонное пояснение; Повторяющийся код примеров |
| [UO.UseVirtue](API-UO-UseVirtue) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.UseWorldObject](API-UO-UseWorldObject) | Шаблонное пояснение |
| [UO.VendorMenu](API-UO-VendorMenu) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.Version](API-UO-Version) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.Wait](API-UO-Wait) | Шаблонное пояснение; Повторяющийся код примеров |
| [UO.WaitGumpCheck](API-UO-WaitGumpCheck) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.WaitGumpEntry](API-UO-WaitGumpEntry) | Шаблонное пояснение; Пример присваивает Unit |
| [UO.WaitingForMenu](API-UO-WaitingForMenu) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.WaitingMenu](API-UO-WaitingMenu) | Нет явного раздела результата |
| [UO.WaitMenu](API-UO-WaitMenu) | Шаблонное пояснение |
| [UO.WaitTarget](API-UO-WaitTarget) | Шаблонное пояснение |
| [UO.WaitTargetGround](API-UO-WaitTargetGround) | Шаблонное пояснение |
| [UO.WaitTargetObjectType](API-UO-WaitTargetObjectType) | Шаблонное пояснение |
| [UO.WaitTargetType](API-UO-WaitTargetType) | Шаблонное пояснение |
| [UO.WaitTextEntry](API-UO-WaitTextEntry) | Шаблонное пояснение |
| [UO.WarMode](API-UO-WarMode) | Нет явного раздела результата; Шаблонное пояснение |
| [UO.WarTargetID](API-UO-WarTargetID) | Нет явного раздела результата; Повторяющийся код примеров |
| [UO.WearItem](API-UO-WearItem) | Нет явного раздела результата; Шаблонное пояснение |
| [wait](API-wait) | Шаблонное пояснение |

## Данные проверки

[Все карточки, перегрузки, имена параметров и замечания](https://raw.githubusercontent.com/wiki/LIHACHTETAN/ClassicUO-BadNewbie-BasicIDE/wiki-data/wiki-completeness.json) · [Раздельные проверки примеров, результатов, внутренних функций, переводов и реализации](https://raw.githubusercontent.com/wiki/LIHACHTETAN/ClassicUO-BadNewbie-BasicIDE/wiki-data/api-completeness-review.json)

Оформление всей Wiki будет пересмотрено после исправления содержания: единая навигация и карточки, полные пояснения процедур/функций, параметров, результатов и разнообразных примеров. Этот отчёт не означает завершения ни всех исправлений, ни общего оформления.
