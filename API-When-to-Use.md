# Коли використовувати команди UO

[Коли використовувати команди UO](API-When-to-Use) · [When to use UO commands](EN-API-When-to-Use) · [Когда использовать команды UO](RU-API-When-to-Use) · [Wann UO-Befehle sinnvoll sind](DE-API-When-to-Use) · [Quand utiliser les commandes UO](FR-API-When-to-Use) · [Quando usare i comandi UO](IT-API-When-to-Use) · [Cuándo usar los comandos UO](ES-API-When-to-Use) · [何時使用 UO 命令](ZH-TW-API-When-to-Use) · [UO コマンドの使いどころ](JA-API-When-to-Use) · [UO 명령을 쓰는 경우](KO-API-When-to-Use)

[A–Z](Runtime-API-Alphabetical-Index)

## Персонаж і предмети

| Команда | Ситуація |
| --- | --- |
| [UO.GetHP](UO-Topic-character-Part-2#uo-gethp) · [UO.GetMaxHP](UO-Topic-character-Part-2#uo-getmaxhp) | Для лікування або відступу порівняйте поточне й максимальне здоров’я зі своїм порогом. |
| [UO.FindType](UO-Topic-search-Part-2#uo-findtype) · [UO.GetFoundItems](UO-Topic-search-Part-2#uo-getfounditems) | Щоб знайти відомий тип предмета, викличте FindType. Якщо потрібні всі збіги цього пошуку, одразу прочитайте GetFoundItems. |
| [UO.GetWorldItems](UO-Topic-search-Part-2#uo-getworlditems) | Щоб отримати список уже завантажених предметів із фільтрами, викличте GetWorldItems один раз і працюйте з результатом. |

## Рух і цілі

| Команда | Ситуація |
| --- | --- |
| [UO.MoveXY](UO-Topic-movement#uo-movexy) · [UO.MoveXYZ](UO-Topic-movement#uo-movexyz) | Виберіть MoveXY для точки X/Y. Якщо важливі висота або поверх, використайте MoveXYZ. |
| [UO.GetPathArray3D](UO-Topic-movement#uo-getpatharray3d) | Щоб порівняти маршрути за кількістю кроків або перевірити досяжність, розрахуйте шлях без переміщення. |
| [UO.Follow](UO-Topic-movement#uo-follow) · [UO.FollowState](API-UO-FollowState) · [UO.MoverStop](UO-Topic-movement#uo-moverstop) | Follow запускає рух, поки працює інший код. FollowState читає стан, MoverStop зупиняє рух. Досягнення координати перевіряйте окремо. |
| [UO.moveHiddenObstacleRadius](API-UO-moveHiddenObstacleRadius) | Перед рухом задайте радіус, якщо обхід відхиленого сервером кроку потребує більше місця. Звичайні стіни й двері обробляє пошук шляху. |
| [UO.WaitTargetObject](UO-Topic-targeting#uo-waittargetobject) · [UO.CancelTarget](UO-Topic-targeting#uo-canceltarget) | Підготуйте відомий об’єкт для наступної дії через WaitTargetObject. Залишений курсор після завершення або скасування дії прибирає CancelTarget. |

## Повідомлення, вікна й сеанси

| Команда | Ситуація |
| --- | --- |
| [UO.Print](UO-Topic-client-ui#uo-print) · [UO.CharPrint](UO-Topic-client-ui#uo-charprint) · [UO.UOSay](UO-Topic-speech-chat#uo-uosay) | Для статусу скрипту використовуйте `Print`. Рядок з’явиться внизу ігрового вікна й у журналі. Для напису над видимим об’єктом використовуйте `CharPrint`. `UOSay` надсилає репліку на ігровий сервер. |
| [UO.WaitJournalLine](UO-Topic-journal-Part-2#uo-waitjournalline) · [UO.WaitJournalLineSystem](UO-Topic-journal-Part-2#uo-waitjournallinesystem) | Якщо дія має викликати рядок у журналі, зафіксуйте час перед дією та використайте `WaitJournalLine`. Для пошуку серед системних рядків виберіть `WaitJournalLineSystem`. Додатний тайм-аут у мілісекундах обмежує очікування, 0 означає чекати без ліміту. |
| [UO.Info](UO-Topic-diagnostics-introspection#uo-info) · [UO.InfoColor](UO-Topic-diagnostics-introspection#uo-infocolor) · [UO.InfoTile](UO-Topic-diagnostics-introspection#uo-infotile) | Для даних предмета чи істоти використовуйте `Info`, для відтінку — `InfoColor`, для клітинки мапи — `InfoTile`. Виклик без аргументів у графічному клієнті відкриває вибір цілі. У скрипті передайте відомий серійний номер або координати й використайте повернений текст. |
| [UO.WaitForTarget](UO-Topic-targeting#uo-waitfortarget) · [UO.CancelTarget](UO-Topic-targeting#uo-canceltarget) · [UO.CancelWaitTarget](UO-Topic-targeting#uo-cancelwaittarget) | Після дії, яка відкриває курсор цілі, дочекайтеся його з `WaitForTarget` і задайте ліміт у мілісекундах. Перевірте результат перед вибором. Якщо курсор залишився після операції, `CancelTarget` закриє його й очистить чергу, а `CancelWaitTarget` очистить лише чергу. |
| [UO.WaitMenu](UO-Topic-menus-context-menus#uo-waitmenu) · [UO.CancelMenu](UO-Topic-menus-context-menus#uo-cancelmenu) | Щоб вибрати варіант у старому меню, перед відкриттям зареєструйте заголовок меню й текст варіанта через `WaitMenu`. Це підготовка автоматичної відповіді. Коли очікування більше не потрібне, зніміть його через `CancelMenu`. |
| [UO.GetGumpsCount](UO-Topic-gumps#uo-getgumpscount) · [UO.GetGumpInfo](UO-Topic-gumps#uo-getgumpinfo) · [UO.NumGumpButton](UO-Topic-gumps#uo-numgumpbutton) | Коли відкривається гамп, отримайте кількість вікон через `GetGumpsCount` і знайдіть потрібне за даними `GetGumpInfo`. Передайте його поточний індекс і ID кнопки в `NumGumpButton`. Після зміни вікон знайдіть індекс заново. |
| [UO.Connect](UO-Topic-client-connection#uo-connect) · [UO.Connected](UO-Topic-client-connection#uo-connected) · [UO.Disconnect](UO-Topic-client-connection#uo-disconnect) | Для ручного входу викличте `Connect`. Перевірте `Connected` перед діями у світі, бо вхід відбувається після запиту. `Disconnect` розриває ігровий зв’язок, а за ввімкненого автопідключення механізм може підключитися повторно. |
| [UO.SetARStatus](UO-Topic-character-Part-4#uo-setarstatus) · [UO.SetPauseScriptOnDisconnectStatus](UO-Topic-scripts-runtime#uo-setpausescriptondisconnectstatus) | Для автоматичної спроби відновити зв’язок використовуйте `SetARStatus(1)`. Якщо на час розриву скрипти мають стати на паузу, окремо встановіть `SetPauseScriptOnDisconnectStatus(1)`. Пауза й повторне підключення керуються окремими налаштуваннями. |
| [UO.StartScript](UO-Topic-scripts-runtime#uo-startscript) · [UO.GetScriptsList](UO-Topic-scripts-runtime#uo-getscriptslist) · [UO.GetScriptState](UO-Topic-scripts-runtime#uo-getscriptstate) | Для запуску збереженого файлу за шляхом використовуйте `StartScript`. Значення `0xFFFF` означає невдалий запуск. У разі успіху повертається кількість скриптів, тому актуальні індекси для `GetScriptState` беріть через `GetScriptsList`. |
| [UO.SetGlobalShared](API-UO-SetGlobalShared) · [UO.GetGlobalShared](API-UO-GetGlobalShared) | Для обміну коротким станом між профілями зі спільним сховищем запишіть значення через `SetGlobalShared` і прочитайте його через `GetGlobalShared`. Відсутній ключ повертає `N/A`. Записуйте значення при зміні, щоб уникнути повторного запису файлу. |
