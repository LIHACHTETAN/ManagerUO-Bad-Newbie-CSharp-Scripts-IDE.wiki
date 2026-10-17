[Українська](Runtime-API-12-Movement-Commands) · [Русский](RU-Runtime-API-12-Movement-Commands) · [English](EN-Runtime-API-12-Movement-Commands) · [Deutsch](DE-Runtime-API-12-Movement-Commands) · [Français](FR-Runtime-API-12-Movement-Commands) · [Italiano](IT-Runtime-API-12-Movement-Commands) · [Español](ES-Runtime-API-12-Movement-Commands) · [繁體中文](ZH-TW-Runtime-API-12-Movement-Commands) · [日本語](JA-Runtime-API-12-Movement-Commands) · [한국어](KO-Runtime-API-12-Movement-Commands)

# Runtime API — Команды движения

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-addstep"></a>
### [UO.AddStep](RU-UO-Topic-movement#uo-addstep)

[Движение](RU-UO-Topic-movement)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-cancelmove"></a>
### [UO.CancelMove](RU-UO-Topic-movement#uo-cancelmove)

[Движение](RU-UO-Topic-movement)

Отключает разрешение дальнейшего движения скриптом через MoveOff.


<a id="api-uo-fixwalk"></a>
### [UO.FixWalk](RU-UO-Topic-movement#uo-fixwalk)

[Движение](RU-UO-Topic-movement)

Печатает уведомление, что устаревший патч нативного клиента FixWalk не требуется ClassicUO.


<a id="api-uo-getdirection"></a>
### [UO.GetDirection](RU-UO-Topic-movement#uo-getdirection)

[Движение](RU-UO-Topic-movement)

Читает направление персонажа из модели клиента.


<a id="api-uo-getnextstepz"></a>
### [UO.GetNextStepZ](RU-UO-Topic-world-geometry#uo-getnextstepz)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Вычисляет предполагаемую высоту следующего шага в указанном направлении.


<a id="api-uo-getwalkmounttimer"></a>
### [UO.GetWalkMountTimer](RU-UO-Topic-movement#uo-getwalkmounttimer)

[Движение](RU-UO-Topic-movement)

Показывает настроенный интервал одного шага ходьбы верхом в миллисекундах. Полезна для проверки режима, оценки времени и сохранения настройки перед временным замедлением.


<a id="api-uo-getwalkunmounttimer"></a>
### [UO.GetWalkUnmountTimer](RU-UO-Topic-movement#uo-getwalkunmounttimer)

[Движение](RU-UO-Topic-movement)

Показывает настроенный интервал одного шага ходьбы пешком в миллисекундах. Полезна для проверки режима, оценки времени и сохранения настройки перед временным замедлением.


<a id="api-uo-laststepquseddoor"></a>
### [UO.LastStepQUsedDoor](RU-UO-Topic-movement#uo-laststepquseddoor)

[Движение](RU-UO-Topic-movement)

Читает либо вручную изменяет отметку попытки открытия двери последней командой StepQ.


<a id="api-uo-massmove"></a>
### [UO.MassMove](RU-UO-Topic-items#uo-massmove)

[Предметы](RU-UO-Topic-items)

Включает одноразовый массовый перенос предметов выбранного типа. После Activate MassMove перетащите один подходящий предмет мышью: из него определяется исходный контейнер. Остальные предметы этого типа из того же источника следуют автоматически. Третий параметр — TYPE/Graphic, не ID предмета. Все формы включают ожидание первого ручного переноса; явное назначение задаёт, куда он пойдёт.


<a id="api-uo-masspricemove"></a>
### [UO.MassPriceMove](RU-UO-Topic-shops-vendors#uo-masspricemove)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Включает массовый перенос предметов одного TYPE с автоматическим назначением цены в инвентаре своего вендора. Источник определяется первым ручным переносом. Каждый стек переносится целиком и считается одним item; после его запроса цены клиент отвечает и только затем продолжает очередь.


<a id="api-uo-move"></a>
### [UO.Move](RU-UO-Topic-movement#uo-move)

[Движение](RU-UO-Topic-movement)

Читает, есть ли автоматический маршрут или ещё не завершённые шаги персонажа.


<a id="api-uo-movebetweentwocorners"></a>
### [UO.moveBetweenTwoCorners](RU-UO-Topic-movement-Part-2#uo-movebetweentwocorners)

[Движение](RU-UO-Topic-movement)

Разрешение диагонали при двух заблокированных боковых клетках.


<a id="api-uo-moveboat"></a>
### [UO.MoveBoat](RU-UO-Topic-boats#uo-moveboat)

[Лодки](RU-UO-Topic-boats)

Запрашивает направление и скорость движения лодки.


<a id="api-uo-moveexitondisconnect"></a>
### [UO.moveExitOnDisconnect](RU-UO-Topic-movement-Part-2#uo-moveexitondisconnect)

[Движение](RU-UO-Topic-movement)

Прекращение/отказ движения при отключённом соединении.


<a id="api-uo-moveheuristicmult"></a>
### [UO.moveHeuristicMult](RU-UO-Topic-movement-Part-2#uo-moveheuristicmult)

[Движение](RU-UO-Topic-movement)

Множитель эвристики Pathfinder в процентах.


<a id="api-uo-moveitem"></a>
### [UO.MoveItem](RU-UO-Topic-items-Part-2#uo-moveitem)

[Предметы](RU-UO-Topic-items)

Переносит один конкретный предмет/стек по serial: захват и сброс в контейнер либо на землю.


<a id="api-uo-moveitems"></a>
### [UO.MoveItems](RU-UO-Topic-items-Part-2#uo-moveitems)

[Предметы](RU-UO-Topic-items)

Перекладывает все подходящие предметы непосредственно из одного контейнера в другой либо на землю. Предметы выбираются по graphic и hue; каждая стопка переносится целиком. Это перенос вещей, а не ходьба персонажа и не интерактивное включение MassMove.


<a id="api-uo-moveoff"></a>
### [UO.MoveOff](RU-UO-Topic-movement#uo-moveoff)

[Движение](RU-UO-Topic-movement)

Запрещает совместимые клавишные шаги PMove.


<a id="api-uo-moveon"></a>
### [UO.MoveOn](RU-UO-Topic-movement#uo-moveon)

[Движение](RU-UO-Topic-movement)

Разрешает совместимые клавишные шаги PMove.


<a id="api-uo-moverstop"></a>
### [UO.MoverStop](RU-UO-Topic-movement#uo-moverstop)

[Движение](RU-UO-Topic-movement)

Останавливает автоматический маршрут Pathfinder.


<a id="api-uo-moveturncost"></a>
### [UO.moveTurnCost](RU-UO-Topic-movement-Part-2#uo-moveturncost)

[Движение](RU-UO-Topic-movement)

Дополнительная стоимость изменения направления при поиске пути.


<a id="api-uo-movexy"></a>
### [UO.MoveXY](RU-UO-Topic-movement#uo-movexy)

[Движение](RU-UO-Topic-movement)

Перемещает персонажа к X/Y с пятью обязательными параметрами и ожидает результат.


<a id="api-uo-movexyz"></a>
### [UO.MoveXYZ](RU-UO-Topic-movement#uo-movexyz)

[Движение](RU-UO-Topic-movement)

Перемещает персонажа к точке мира с отдельными допусками по горизонтали и высоте.


<a id="api-uo-pmove"></a>
### [UO.PMove](RU-UO-Topic-movement-Part-2#uo-pmove)

[Движение](RU-UO-Topic-movement)

Совместимая команда движения к X/Y через отдельные клавишные шаги с пределом 30 секунд.


<a id="api-uo-predicteddirection"></a>
### [UO.PredictedDirection](RU-UO-Topic-movement-Part-2#uo-predicteddirection)

[Движение](RU-UO-Topic-movement)

Читает прогнозируемую сторону направления после уже поставленных в очередь шагов персонажа.


<a id="api-uo-removeearrings"></a>
### [UO.RemoveEarrings](RU-UO-Topic-character-Part-4#uo-removeearrings)

[Персонаж](RU-UO-Topic-character)

Запрашивает снятие предмета со слоя Ear.


<a id="api-uo-removefigure"></a>
### [UO.RemoveFigure](RU-UO-Topic-client-ui#uo-removefigure)

[Client UI](RU-UO-Topic-client-ui)

Удаляет локальную фигуру карты по её ID.


<a id="api-uo-removefromparty"></a>
### [UO.RemoveFromParty](RU-UO-Topic-party#uo-removefromparty)

[Группа](RU-UO-Topic-party)

Запрашивает удаление участника группы по serial.


<a id="api-uo-removehat"></a>
### [UO.RemoveHat](RU-UO-Topic-character-Part-4#uo-removehat)

[Персонаж](RU-UO-Topic-character)

Запрашивает снятие предмета со слоя Hat.


<a id="api-uo-removeneckless"></a>
### [UO.RemoveNeckless](RU-UO-Topic-character-Part-4#uo-removeneckless)

[Персонаж](RU-UO-Topic-character)

Запрашивает снятие предмета со слоя Neck.


<a id="api-uo-removering"></a>
### [UO.RemoveRing](RU-UO-Topic-character-Part-4#uo-removering)

[Персонаж](RU-UO-Topic-character)

Запрашивает снятие предмета со слоя Ring.


<a id="api-uo-removeuserstatic"></a>
### [UO.RemoveUserStatic](RU-UO-Topic-world-geometry-Part-2#uo-removeuserstatic)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Удаляет пользовательскую static-запись по ID.


<a id="api-uo-specmove"></a>
### [UO.Specmove](RU-UO-Topic-combat#uo-specmove)

[Бой](RU-UO-Topic-combat)

Передаёт один запрос шага напрямую bridge.


<a id="api-uo-step"></a>
### [UO.Step](RU-UO-Topic-movement-Part-2#uo-step)

[Движение](RU-UO-Topic-movement)

Запрашивает одиночный шаг/поворот и, если был отправлен шаг, ждёт подтверждение сервера.


<a id="api-uo-stepq"></a>
### [UO.StepQ](RU-UO-Topic-movement-Part-2#uo-stepq)

[Движение](RU-UO-Topic-movement)

Запрашивает один шаг через очередь; дополнительная форма может ждать освобождения очереди и подтверждения.


<a id="api-uo-stopboat"></a>
### [UO.StopBoat](RU-UO-Topic-boats#uo-stopboat)

[Лодки](RU-UO-Topic-boats)

Запрашивает остановку движения лодки.

[UO.LimitMove](RU-API-UO-LimitMove) — Предел дальности движения. Дальность задаёт UO.LimitMove: по умолчанию 2000, 0 — без предела. Скрытых границ 4096 шагов/узлов и 10000 узлов нет. Работа разбита на порции с возможностью Stop. GetPathArray учитывает числовой порог moveThroughNPC и настройку moveOpenDoor.
