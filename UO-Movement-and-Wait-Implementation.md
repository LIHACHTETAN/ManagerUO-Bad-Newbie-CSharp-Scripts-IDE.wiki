# Як працюють команди руху й очікування

## Вибір команди

| Команда | Коли застосовувати | Що повертає |
|---|---|---|
| [UO.Follow](UO-Topic-movement#uo-follow) | Слідувати за персонажем за ID або запустити фоновий рух до точки. | `1`, якщо запит прийнято, або `0`, якщо його відхилено. Перевіряйте результат підходу окремо. |
| [UO.FollowState](API-UO-FollowState) | Прочитати стан маршруту, створеного цим запуском скрипту. | `0` — активного маршруту немає, `1` — маршрут активний, `2` — триває обхід невидимої перешкоди. |
| [UO.MoveXY](UO-Topic-movement#uo-movexy) | Рухатися до точки X/Y з указаним допуском і дочекатися результату. | `1` після підходу з указаними допусками, `0` за іншого завершення. |
| [UO.MoveXYZ](UO-Topic-movement#uo-movexyz) | Рухатися до конкретної точки з окремими допусками для X/Y та Z і дочекатися результату. | `1` після підходу з указаними допусками, `0` за іншого завершення. |
| [UO.WaitForTarget](API-UO-WaitForTarget) | Дочекатися появи активного курсора цілі. | `1`, якщо курсор активний під час перевірки, або `0` після завершення часу очікування. |
| [UO.WaitingForMenu](API-UO-WaitingForMenu) | Дочекатися меню, за потреби з потрібною назвою чи іншими умовами. | `1`, якщо умову виконано, або `0` після завершення часу очікування. |
| [UO.WaitMenu](UO-Topic-menus-context-menus#uo-waitmenu) | Заздалегідь зареєструвати відповідь для конкретного меню. | Виклик завершується після реєстрації. Відповідь буде застосована, коли надійде відповідне меню. |

## Follow і FollowState

1. `ClassicUOInjectionApiBridge.Follow` передає ID в `NativeFollowController.Start`. Для координат `FollowPoint` викликає `StartAt`. Контролер перевіряє тип цілі, X/Y/Z, межі поточної карти та [UO.LimitMove](API-UO-LimitMove). Для рухомої цілі також перевіряє доступність персонажа в поточному світі.
2. `NativeFollowController.Movement.WalkTo` викликає `Pathfinder.WalkFollowTo`, а той — `Pathfinder.WalkTo`. Рушій застосовує рухові параметри поточного скрипту та його правила `SetBadLocation` і `SetBadObject`. Для цілі за ID [UO.FollowAccuracyZ](API-UO-FollowAccuracyZ) задає допуск висоти наступного виклику. Для точки з числовим Z потрібна саме задана висота.
3. `NativeFollowController.GetState` звіряє запуск скрипту, власника, карту й покоління маршруту. Стан `1` також охоплює планування, очікування продовження та відновлення маршруту після перепідключення. Після `0` перевірте X/Y/Z, якщо потрібно відрізнити підхід від зупинки. `UO.Follow(0)` зупиняє слідування.

Для маршруту до персонажа або точки X/Y/Z, який уже має кроки й ще не досяг цілі, клієнт відстежує час готовності до відправлення кроку. Якщо протягом 2 секунд такої готовності жоден крок не потрапить до вихідної черги, клієнт перебудує маршрут від поточної позиції до тієї самої цілі. Відлік іде, коли темп руху дозволяє крок і немає паузи, повторної синхронізації, пошуку шляху, непідтверджених запитів руху чи анімації кроку. Відмову сервера прийняти крок обробляє окремий механізм. Під час перебудови маршруту після 2 секунд готовності без додавання кроку до вихідної черги стан залишається `1`. Стан `2` означає обхід невидимої перешкоди.

У спільному SessionHost Rev3 різні чари отримують порції роботи через `SharedPathSearchBudget`. Коли порція зайнята, `Pathfinder` зберігає вже отримані результати пошуку й продовжує в наступному циклі світу. Для обходу невидимих перешкод скриптовий рух використовує [UO.moveHiddenObstacleRadius](API-UO-moveHiddenObstacleRadius).

## MoveXY і MoveXYZ

1. `InjectionApiUO.CompactMoveXYZ` перевіряє 6–10 аргументів, перетворює X/Y/Z і налаштування руху. Перші шість аргументів — `x`, `y`, `z`, `accuracyXY`, `accuracyZ`, `running`. Додаткові аргументи після них — `timeout`, `maxSteps`, `avoidMobiles`, `openDoors`. `InjectionApiUO.CompactMoveXY` отримує ціль X/Y, а для Z бере поточну висоту персонажа. Для кожної команди діють її власні параметри допуску та зупинки.
2. `MoveToCanonical` перевіряє допустиму відстань та умови руху і передає запит у `ClassicUOInjectionApiBridge.MoveTo`. Міст запускає `Pathfinder.WalkTo`. Поки скрипт чекає результату, потік світу продовжує приймати пакети й виконувати кроки.
3. `MoveToCanonical` перевіряє координати й потрібні допуски. Скрипт отримує `1`, якщо персонаж дістався заданої зони, або `0` за іншого завершення. `MoveTo` — внутрішнє ім’я методу, який викликають обидві публічні команди.

Для маршруту до вказаної точки, який уже має кроки й ще не досяг цілі, клієнт відстежує час готовності до відправлення кроку. Якщо протягом 2 секунд такої готовності жоден крок не потрапить до вихідної черги, клієнт перебудує маршрут від поточної позиції до тієї самої цілі. Відлік іде, коли темп руху дозволяє крок і немає паузи, повторної синхронізації, пошуку шляху, непідтверджених запитів руху чи анімації кроку. Клієнт зараховує підтвердження й відмови від сервера лише після отримання відповідних відповідей. Заданий `timeout`, ліміт `maxSteps` або ручна зупинка можуть завершити команду раніше. У `UO.MoveXY` її також можуть завершити `stepCallback`, що повертає `0`, або ввімкнений `stopOnStuck`.

## Очікування цілі або меню

- `UO.WaitForTarget` викликає `ClassicUOInjectionApiBridge.WaitUntilTargeting`. `WaitForTargetState` перевіряє курсор і чекає сигналу `TargetManager.ObserveTargetReady`. Час очікування обмежується переданим значенням, а зупинка скрипту перериває очікування. Активний локальний курсор клієнта також може задовольнити перевірку.
- `UO.WaitingForMenu` у штатному клієнті отримує стан і сигнал зміни через `IApiMenuWait.ObserveMenu`. Сигнал дає `SessionMenus.ObserveChanges`, після чого перевіряються назва та інші задані умови. Встановлена межа часу очікування зберігається. Зупинка скрипту перериває очікування.
- `UO.WaitMenu` реєструє автоматичну відповідь. Менеджер скриптів застосовує її, коли відповідне меню стає доступним. Щоб дочекатися самого меню перед наступною командою скрипту, викликайте `UO.WaitingForMenu`.

## Довідка іншими мовами

| Мова | Follow | FollowState | MoveXY | MoveXYZ | Очікування цілі | Очікування меню |
|---|---|---|---|---|---|---|
| Українська | [Follow](UO-Topic-movement#uo-follow) | [FollowState](API-UO-FollowState) | [MoveXY](API-UO-MoveXY) | [MoveXYZ](API-UO-MoveXYZ) | [WaitForTarget](API-UO-WaitForTarget) | [WaitingForMenu](API-UO-WaitingForMenu) |
| Русский | [Follow](RU-UO-Topic-movement#uo-follow) | [FollowState](RU-API-UO-FollowState) | [MoveXY](RU-API-UO-MoveXY) | [MoveXYZ](RU-API-UO-MoveXYZ) | [WaitForTarget](RU-API-UO-WaitForTarget) | [WaitingForMenu](RU-API-UO-WaitingForMenu) |
| English | [Follow](EN-UO-Topic-movement#uo-follow) | [FollowState](EN-API-UO-FollowState) | [MoveXY](EN-API-UO-MoveXY) | [MoveXYZ](EN-API-UO-MoveXYZ) | [WaitForTarget](EN-API-UO-WaitForTarget) | [WaitingForMenu](EN-API-UO-WaitingForMenu) |
| Deutsch | [Follow](DE-UO-Topic-movement#uo-follow) | [FollowState](DE-API-UO-FollowState) | [MoveXY](DE-API-UO-MoveXY) | [MoveXYZ](DE-API-UO-MoveXYZ) | [WaitForTarget](DE-API-UO-WaitForTarget) | [WaitingForMenu](DE-API-UO-WaitingForMenu) |
| Français | [Follow](FR-UO-Topic-movement#uo-follow) | [FollowState](FR-API-UO-FollowState) | [MoveXY](FR-API-UO-MoveXY) | [MoveXYZ](FR-API-UO-MoveXYZ) | [WaitForTarget](FR-API-UO-WaitForTarget) | [WaitingForMenu](FR-API-UO-WaitingForMenu) |
| Italiano | [Follow](IT-UO-Topic-movement#uo-follow) | [FollowState](IT-API-UO-FollowState) | [MoveXY](IT-API-UO-MoveXY) | [MoveXYZ](IT-API-UO-MoveXYZ) | [WaitForTarget](IT-API-UO-WaitForTarget) | [WaitingForMenu](IT-API-UO-WaitingForMenu) |
| Español | [Follow](ES-UO-Topic-movement#uo-follow) | [FollowState](ES-API-UO-FollowState) | [MoveXY](ES-API-UO-MoveXY) | [MoveXYZ](ES-API-UO-MoveXYZ) | [WaitForTarget](ES-API-UO-WaitForTarget) | [WaitingForMenu](ES-API-UO-WaitingForMenu) |
| 繁體中文 | [Follow](ZH-TW-UO-Topic-movement#uo-follow) | [FollowState](ZH-TW-API-UO-FollowState) | [MoveXY](ZH-TW-API-UO-MoveXY) | [MoveXYZ](ZH-TW-API-UO-MoveXYZ) | [WaitForTarget](ZH-TW-API-UO-WaitForTarget) | [WaitingForMenu](ZH-TW-API-UO-WaitingForMenu) |
| 日本語 | [Follow](JA-UO-Topic-movement#uo-follow) | [FollowState](JA-API-UO-FollowState) | [MoveXY](JA-API-UO-MoveXY) | [MoveXYZ](JA-API-UO-MoveXYZ) | [WaitForTarget](JA-API-UO-WaitForTarget) | [WaitingForMenu](JA-API-UO-WaitingForMenu) |
| 한국어 | [Follow](KO-UO-Topic-movement#uo-follow) | [FollowState](KO-API-UO-FollowState) | [MoveXY](KO-API-UO-MoveXY) | [MoveXYZ](KO-API-UO-MoveXYZ) | [WaitForTarget](KO-API-UO-WaitForTarget) | [WaitingForMenu](KO-API-UO-WaitingForMenu) |
