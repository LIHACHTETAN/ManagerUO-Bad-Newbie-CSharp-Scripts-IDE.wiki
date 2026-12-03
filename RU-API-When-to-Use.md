# Когда использовать команды UO

[Коли використовувати команди UO](API-When-to-Use) · [When to use UO commands](EN-API-When-to-Use) · [Когда использовать команды UO](RU-API-When-to-Use) · [Wann UO-Befehle sinnvoll sind](DE-API-When-to-Use) · [Quand utiliser les commandes UO](FR-API-When-to-Use) · [Quando usare i comandi UO](IT-API-When-to-Use) · [Cuándo usar los comandos UO](ES-API-When-to-Use) · [何時使用 UO 命令](ZH-TW-API-When-to-Use) · [UO コマンドの使いどころ](JA-API-When-to-Use) · [UO 명령을 쓰는 경우](KO-API-When-to-Use)

[A–Z](RU-Runtime-API-Alphabetical-Index)

## Персонаж и предметы

| Команда | Ситуация |
| --- | --- |
| [UO.GetHP](RU-UO-Topic-character-Part-2#uo-gethp) · [UO.GetMaxHP](RU-UO-Topic-character-Part-2#uo-getmaxhp) | Перед лечением или отступлением сравните текущее и максимальное здоровье со своим порогом. |
| [UO.FindType](RU-UO-Topic-search-Part-2#uo-findtype) · [UO.GetFoundItems](RU-UO-Topic-search-Part-2#uo-getfounditems) | Ищите известный тип предмета через FindType. Если нужны все совпадения, сразу после поиска прочитайте GetFoundItems. |
| [UO.GetWorldItems](RU-UO-Topic-search-Part-2#uo-getworlditems) | Вызовите GetWorldItems один раз, чтобы получить отфильтрованный список загруженных предметов, и работайте с результатом. |

## Движение и цели

| Команда | Ситуация |
| --- | --- |
| [UO.MoveXY](RU-UO-Topic-movement#uo-movexy) · [UO.MoveXYZ](RU-UO-Topic-movement#uo-movexyz) | Для точки X/Y используйте MoveXY. Если важен этаж или высота, используйте MoveXYZ. |
| [UO.GetPathArray3D](RU-UO-Topic-movement#uo-getpatharray3d) | Рассчитайте путь без движения, чтобы сравнить число шагов или проверить достижимость точки. |
| [UO.Follow](RU-UO-Topic-movement#uo-follow) · [UO.FollowState](RU-API-UO-FollowState) · [UO.MoverStop](RU-UO-Topic-movement#uo-moverstop) | Follow запускает движение параллельно с другим кодом. FollowState показывает состояние, MoverStop останавливает движение. Прибытие проверяйте отдельно. |
| [UO.moveHiddenObstacleRadius](RU-API-UO-moveHiddenObstacleRadius) | Перед движением задайте радиус, если для обхода отклонённого сервером шага нужно больше места. Обычные стены и двери обрабатывает поиск пути. |
| [UO.WaitTargetObject](RU-UO-Topic-targeting#uo-waittargetobject) · [UO.CancelTarget](RU-UO-Topic-targeting#uo-canceltarget) | Подготовьте известный объект для следующего действия через WaitTargetObject. Уберите оставшийся после завершения или отмены курсор через CancelTarget. |

## Сообщения, окна и сеансы

| Команда | Ситуация |
| --- | --- |
| [UO.Print](RU-UO-Topic-client-ui#uo-print) · [UO.CharPrint](RU-UO-Topic-client-ui#uo-charprint) · [UO.UOSay](RU-UO-Topic-speech-chat#uo-uosay) | Для статуса скрипта используйте `Print`. Строка появится внизу игрового окна и в журнале. Для надписи над видимым объектом используйте `CharPrint`. `UOSay` отправляет реплику на игровой сервер. |
| [UO.WaitJournalLine](RU-UO-Topic-journal-Part-2#uo-waitjournalline) · [UO.WaitJournalLineSystem](RU-UO-Topic-journal-Part-2#uo-waitjournallinesystem) | Если действие должно вызвать строку в журнале, зафиксируйте время перед действием и используйте `WaitJournalLine`. Для поиска среди системных строк выберите `WaitJournalLineSystem`. Положительный тайм-аут в миллисекундах ограничивает ожидание, 0 означает ждать без ограничения. |
| [UO.Info](RU-UO-Topic-diagnostics-introspection#uo-info) · [UO.InfoColor](RU-UO-Topic-diagnostics-introspection#uo-infocolor) · [UO.InfoTile](RU-UO-Topic-diagnostics-introspection#uo-infotile) | Для данных предмета или существа используйте `Info`, для оттенка — `InfoColor`, для клетки карты — `InfoTile`. Вызов без аргументов в графическом клиенте открывает выбор цели. В скрипте передайте известный серийный номер или координаты и используйте возвращённый текст. |
| [UO.WaitForTarget](RU-UO-Topic-targeting#uo-waitfortarget) · [UO.CancelTarget](RU-UO-Topic-targeting#uo-canceltarget) · [UO.CancelWaitTarget](RU-UO-Topic-targeting#uo-cancelwaittarget) | После действия, которое запрашивает курсор цели, дождитесь его через `WaitForTarget` с лимитом в миллисекундах и проверьте результат перед выбором. Если курсор остался, `CancelTarget` закроет его и очистит очередь. `CancelWaitTarget` очищает только очередь. |
| [UO.WaitMenu](RU-UO-Topic-menus-context-menus#uo-waitmenu) · [UO.CancelMenu](RU-UO-Topic-menus-context-menus#uo-cancelmenu) | Для выбора пункта в старом меню до его открытия зарегистрируйте заголовок меню и текст пункта через `WaitMenu`. Это настройка автоматического ответа. Когда ожидание уже не нужно, снимите его через `CancelMenu`. |
| [UO.GetGumpsCount](RU-UO-Topic-gumps#uo-getgumpscount) · [UO.GetGumpInfo](RU-UO-Topic-gumps#uo-getgumpinfo) · [UO.NumGumpButton](RU-UO-Topic-gumps#uo-numgumpbutton) | Когда откроется гамп, получите число окон через `GetGumpsCount` и найдите нужное по данным `GetGumpInfo`. Передайте его текущий индекс и ID кнопки в `NumGumpButton`. Если открытые окна изменились, найдите индекс заново. |
| [UO.Connect](RU-UO-Topic-client-connection#uo-connect) · [UO.Connected](RU-UO-Topic-client-connection#uo-connected) · [UO.Disconnect](RU-UO-Topic-client-connection#uo-disconnect) | Для ручного входа вызовите `Connect`. Проверяйте `Connected` перед действиями в мире, потому что вход происходит после запроса. `Disconnect` разрывает игровое соединение, а включённый автоповтор может подключить его снова. |
| [UO.SetARStatus](RU-UO-Topic-character-Part-4#uo-setarstatus) · [UO.SetPauseScriptOnDisconnectStatus](RU-UO-Topic-scripts-runtime#uo-setpausescriptondisconnectstatus) | Для автоматической попытки восстановить связь используйте `SetARStatus(1)`. Если на время разрыва скрипты должны встать на паузу, отдельно установите `SetPauseScriptOnDisconnectStatus(1)`. Пауза и переподключение управляются отдельными настройками. |
| [UO.StartScript](RU-UO-Topic-scripts-runtime#uo-startscript) · [UO.GetScriptsList](RU-UO-Topic-scripts-runtime#uo-getscriptslist) · [UO.GetScriptState](RU-UO-Topic-scripts-runtime#uo-getscriptstate) | Для запуска сохранённого файла по пути используйте `StartScript`. Значение `0xFFFF` означает неудачный запуск. При успехе возвращается число скриптов, поэтому актуальные индексы для `GetScriptState` получайте через `GetScriptsList`. |
| [UO.SetGlobalShared](RU-API-UO-SetGlobalShared) · [UO.GetGlobalShared](RU-API-UO-GetGlobalShared) | Для обмена коротким состоянием между профилями с общим хранилищем запишите значение через `SetGlobalShared` и прочитайте через `GetGlobalShared`. Отсутствующий ключ возвращает `N/A`. Записывайте при изменении значения, чтобы избежать повторной записи файла. |
