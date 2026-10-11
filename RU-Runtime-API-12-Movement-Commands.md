[Українська](Runtime-API-12-Movement-Commands) · [Русский](RU-Runtime-API-12-Movement-Commands) · [English](EN-Runtime-API-12-Movement-Commands) · [Deutsch](DE-Runtime-API-12-Movement-Commands) · [Français](FR-Runtime-API-12-Movement-Commands) · [Italiano](IT-Runtime-API-12-Movement-Commands) · [Español](ES-Runtime-API-12-Movement-Commands) · [繁體中文](ZH-TW-Runtime-API-12-Movement-Commands) · [日本語](JA-Runtime-API-12-Movement-Commands) · [한국어](KO-Runtime-API-12-Movement-Commands)

# Runtime API — Команды движения

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-addstep"></a>
### [UO.AddStep](RU-API-UO-AddStep)

[Движение](RU-UO-Topic-movement)

Добавляет переданные значения в одноимённый список совместимости текущего runtime. Элементы сериализуются через |; это изменение локального списка, а не самостоятельное игровое действие.

<a id="api-uo-cancelmove"></a>
### [UO.CancelMove](RU-API-UO-CancelMove)

[Движение](RU-UO-Topic-movement)

Запрещает дальнейшее перемещение через менеджер скриптов. CancelMove вызывает тот же путь, что MoveOff. Для последующих команд перемещения разрешение можно восстановить MoveOn().

<a id="api-uo-fixwalk"></a>
### [UO.FixWalk](RU-API-UO-FixWalk)

[Движение](RU-UO-Topic-movement)

Устаревшая команда исправления другого нативного клиента. В ClassicUO только печатает сообщение, что такой патч не требуется. Не меняет движение, речь или контейнеры.

<a id="api-uo-getdirection"></a>
### [UO.GetDirection](RU-API-UO-GetDirection)

[Движение](RU-UO-Topic-movement)

Возвращает направление (0–7), в котором обращён мобайл с ObjID .

<a id="api-uo-getnextstepz"></a>
### [UO.GetNextStepZ](RU-API-UO-GetNextStepZ)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Вычисляет ожидаемый уровень Z для следующего шага из ( CurrX , CurrY ) в направлении ( DestX , DestY ) в мире WorldNum , начиная с CurrZ .

<a id="api-uo-getwalkmounttimer"></a>
### [UO.GetWalkMountTimer](RU-API-UO-GetWalkMountTimer)

[Движение](RU-UO-Topic-movement)

Возвращает текущую задержку ходьбы (в миллисекундах), используемую, когда персонаж верхом и идёт шагом.

<a id="api-uo-getwalkunmounttimer"></a>
### [UO.GetWalkUnmountTimer](RU-API-UO-GetWalkUnmountTimer)

[Движение](RU-UO-Topic-movement)

Возвращает текущую задержку ходьбы (в миллисекундах), используемую, когда персонаж идёт пешком.

<a id="api-uo-laststepquseddoor"></a>
### [UO.LastStepQUsedDoor](RU-API-UO-LastStepQUsedDoor)

[Движение](RU-UO-Topic-movement)

When `moveOpenDoor` is enabled, `StepQ` now probes the actual ClassicUO door in the step direction and updates this state automatically before queuing the step. If no represented door is found, the normal OpenDoor fallback is still attempted but the automatic recognized-door flag remains `0`.

<a id="api-uo-massmove"></a>
### [UO.MassMove](RU-API-UO-MassMove)

[Предметы](RU-UO-Topic-items)

Позволяет продублировать перемещение одного эталонного предмета со многими того же типа.

<a id="api-uo-masspricemove"></a>
### [UO.MassPriceMove](RU-API-UO-MassPriceMove)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Для шардов в которых цена предмета задаётся в момент когда предмет ложится в сумку вендору (например AoP, Wolfpack), можно использовать команду MassPriceMove для задания цены большому количеству одинаковых предметов.

<a id="api-uo-move"></a>
### [UO.Move](RU-API-UO-Move)

[Движение](RU-UO-Topic-movement)

Возвращает текущее состояние движения через IsMoving: 1 — персонаж движется, 0 — не движется. Не принимает координаты и не запускает поиск маршрута. При ненулевом результате обновляет TicksAnim. Для перемещения к точке используйте MoveXY, NewMoveXY или MoveXYZ.

<a id="api-uo-movebetweentwocorners"></a>
### [UO.moveBetweenTwoCorners](RU-API-UO-moveBetweenTwoCorners)

[Движение](RU-UO-Topic-movement)

The getter returns the current flag; the setter stores true/false. The Pathfinder applies it separately from moveThroughCorner when both orthogonal side cells of a diagonal are blocked.

<a id="api-uo-moveboat"></a>
### [UO.MoveBoat](RU-API-UO-MoveBoat)

[Лодки](RU-UO-Topic-boats)

Управляет лодкой, которой правит персонаж, через пакетное HS-управление (тот же механизм, что и управление мышью в официальном клиенте; пакет 0xBF, субкоманда 0x33).

<a id="api-uo-moveexitondisconnect"></a>
### [UO.moveExitOnDisconnect](RU-API-UO-moveExitOnDisconnect)

[Движение](RU-UO-Topic-movement)

The getter returns the current bool state; the setter normalizes to 0/1. When true, the wrapper and Pathfinder abort on disconnect. When false, out-of-game processing pauses without clearing the route, allowing later continuation after reconnection if the surrounding caller remains active.

<a id="api-uo-moveheuristicmult"></a>
### [UO.moveHeuristicMult](RU-API-UO-moveHeuristicMult)

[Движение](RU-UO-Topic-movement)

The getter returns the configured non-negative weight; the setter clamps negative input to 0. MoveTo applies max(1,value). Optimized=true uses that weight in the A* remaining-distance cost; Optimized=false forces an effective value of 1 for that request.

<a id="api-uo-moveitem"></a>
### [UO.MoveItem](RU-API-UO-MoveItem)

[Предметы](RU-UO-Topic-items)

Перемещает предмет в указанный контейнер или на землю.

<a id="api-uo-moveitems"></a>
### [UO.MoveItems](RU-API-UO-MoveItems)

[Предметы](RU-UO-Topic-items)

Перемещает все предметы с указанным типом и цветом из контейнера-источника в контейнер-получатель.

<a id="api-uo-moveoff"></a>
### [UO.MoveOff](RU-API-UO-MoveOff)

[Движение](RU-UO-Topic-movement)

Запрещает дальнейшее перемещение через менеджер скриптов. CancelMove вызывает тот же путь, что MoveOff. Для последующих команд перемещения разрешение можно восстановить MoveOn().

<a id="api-uo-moveon"></a>
### [UO.MoveOn](RU-API-UO-MoveOn)

[Движение](RU-UO-Topic-movement)

Разрешает перемещение через клиентский менеджер скриптов. Не задаёт маршрут и не отправляет персонажа в точку.

<a id="api-uo-moverstop"></a>
### [UO.MoverStop](RU-API-UO-MoverStop)

[Движение](RU-UO-Topic-movement)

Останавливает текущий клиентский поиск пути/движение через StopMoving. Не задаёт новую цель.

<a id="api-uo-moveturncost"></a>
### [UO.moveTurnCost](RU-API-UO-moveTurnCost)

[Движение](RU-UO-Topic-movement)

The getter returns the stored non-negative cost; the setter clamps negative input to 0. Scripted A* adds this cost whenever a candidate route changes direction after the first step, preferring straighter routes as the value grows.

<a id="api-uo-movexy"></a>
### [UO.MoveXY](RU-API-UO-MoveXY)

[Движение](RU-UO-Topic-movement)

Перемещает персонажа к Xdst,Ydst с текущей высотой и допуском Accuracy. Возвращает 1 только при достижении конечного допуска, иначе 0. Optimized включает проверку четырёх следующих клеток маршрута; без него проверяется ближайшая. Используется заранее рассчитанный A* с перепланированием при изменении препятствий. Accuracy ограничивается 0–20 клетками, Running преобразуется к логическому значению. Это отдельный механизм от ползунков ручного обхода мышью.

<a id="api-uo-movexyz"></a>
### [UO.MoveXYZ](RU-API-UO-MoveXYZ)

[Движение](RU-UO-Topic-movement)

Перемещает к трёхмерной точке x,y,z. accuracyXY — допуск по горизонтали (0–20), accuracyZ — по высоте (0–255), running — режим бега. Возвращает 1 только при достижении обоих допусков. В расширенных формах timeout задаётся в мс, maxSteps ограничивает число шагов; 0 означает отсутствие дополнительного ограничения. Опущенные avoidMobiles/openDoors наследуются из runtime.

<a id="api-uo-pmove"></a>
### [UO.PMove](RU-API-UO-PMove)

[Движение](RU-UO-Topic-movement)

Устаревший последовательный ход к x,y: выбирает направление, делает шаг и ждёт 75 мс, повторяя до достижения точки или 30 секунд. Не использует полноценный A*. Трёхаргументная форма принимает z, но текущая реализация его не использует. Для учёта высоты и препятствий используйте MoveXYZ.

<a id="api-uo-predicteddirection"></a>
### [UO.PredictedDirection](RU-API-UO-PredictedDirection)

[Движение](RU-UO-Topic-movement)

Возвращает предсказанное направление персонажа на основе текущей траектории движения.

<a id="api-uo-removeearrings"></a>
### [UO.RemoveEarrings](RU-API-UO-RemoveEarrings)

[Персонаж](RU-UO-Topic-character)

Снять серёжки

<a id="api-uo-removefigure"></a>
### [UO.RemoveFigure](RU-API-UO-RemoveFigure)

[Client UI](RU-UO-Topic-client-ui)

Removes the corresponding client-side overlay from `WorldMapGump` and from C# runtime figure state.

<a id="api-uo-removefromparty"></a>
### [UO.RemoveFromParty](RU-API-UO-RemoveFromParty)

[Группа](RU-UO-Topic-party)

Отправляет запрос на исключение указанного мобайла из группы (пати).

<a id="api-uo-removehat"></a>
### [UO.RemoveHat](RU-API-UO-RemoveHat)

[Персонаж](RU-UO-Topic-character)

Снимает предмет со слоя Hat через Unequip. Результат зависит от доступности предмета и серверного разрешения операции.

<a id="api-uo-removeneckless"></a>
### [UO.RemoveNeckless](RU-API-UO-RemoveNeckless)

[Персонаж](RU-UO-Topic-character)

Снять ожерелье

<a id="api-uo-removering"></a>
### [UO.RemoveRing](RU-API-UO-RemoveRing)

[Персонаж](RU-UO-Topic-character)

Снимает предмет со слоя Ring через Unequip.

<a id="api-uo-removeuserstatic"></a>
### [UO.RemoveUserStatic](RU-API-UO-RemoveUserStatic)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Удаляет пользовательский статический объект по его идентификатору из локальных данных карты.

<a id="api-uo-specmove"></a>
### [UO.Specmove](RU-API-UO-Specmove)

[Бой](RU-UO-Topic-combat)

Посылает один шаг: direction нормализуется через AND 7, необязательный running включает бег. Это не построение маршрута к координатам.

<a id="api-uo-step"></a>
### [UO.Step](RU-API-UO-Step)

[Движение](RU-UO-Topic-movement)

Queues the movement request and waits for the ACK/DENY associated with that exact sequence, returning the runtime movement result code.

<a id="api-uo-stepq"></a>
### [UO.StepQ](RU-API-UO-StepQ)

[Движение](RU-UO-Topic-movement)

Queues one movement request through PlayerMobile.Walker and returns the real walk sequence/request identifier without waiting for acknowledgement.

<a id="api-uo-stopboat"></a>
### [UO.StopBoat](RU-API-UO-StopBoat)

[Лодки](RU-UO-Topic-boats)

Останавливает лодку, которой правит персонаж.
