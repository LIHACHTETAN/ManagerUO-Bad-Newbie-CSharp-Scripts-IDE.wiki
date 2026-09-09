# UO.NewMoveXY

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Поиск маршрута](Runtime-API-25-Pathfinding)

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->

Перемещает персонажа к X/Y, ожидает окончание и проверяет достижение цели; поддерживает дополнительные ограничения и callback.

## Точный синтаксис

```text
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any, avoidMobiles:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any, avoidMobiles:Any, openDoors:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any, avoidMobiles:Any, openDoors:Any, stopOnStuck:Any) -> Integer
```

Выберите одну из зарегистрированных форм. Параметры передаются позиционно. Any означает значение BASIC с преобразованием внутри команды; Unit — отсутствие возвращаемого значения.

## Параметры

- `Xdst / x` — Мировая координата X назначения, 0..65535. Это не serial и не позиция внутри гампа.
- `Ydst / y` — Мировая координата Y назначения, 0..65535.
- `Optimized` — TRUE — обычный режим поиска и проверки пути вперёд; FALSE — уменьшенная эвристика и проверка ближайшего шага. FALSE не отключает обход препятствий.
- `Accuracy` — Допуск по X и Y в клетках: оба отклонения должны укладываться в него. Значение ограничивается диапазоном 0..20; 0 требует точных X/Y.
- `Running` — TRUE/1 — запрос бега, FALSE/0 — шаг. Серверные задержки движения сохраняются; это не множитель скорости.
- `StepCallback` — Необязательное имя SUB/функции строкой. Получает фактические x,y,z после замеченного изменения позиции. 0 или пустая строка отключают вызов. Unit или ненулевой числовой результат продолжают движение; 0 останавливает. Другое ненулевое число вместо имени является ошибкой.
- `timeout` — Необязательный предел ожидания в миллисекундах; отсутствующий аргумент, 0 и отрицательное значение означают отсутствие этого дополнительного предела.
- `maxSteps` — Необязательный предел замеченных изменений позиции, не сетевых пакетов. 0/отрицательное/отсутствие — без этого лимита. Между опросами может пройти несколько шагов, поэтому это не точный счётчик клеток.
- `maxDistance` — Необязательный предел исходного расстояния max(abs(dx),abs(dy)) до цели. 0/отсутствие отключают его. Это не разрешённое отклонение при обходе и не длина найденного пути.
- `AccuracyZ` — Допуск высоты: abs(фактическая Z - требуемая Z), ограничивается 0..255. Ноль требует точной высоты; 255 практически отключает ограничение Z. Для NewMoveXY целевой Z равен Z персонажа при вызове; по умолчанию допуск 255.
- `avoidMobiles` — Необязательный флаг: TRUE запрещает проход сквозь учитываемых персонажей; FALSE разрешает попытку. Без аргумента используется moveThroughNPC. Сервер всё равно может запретить проход.
- `openDoors` — Необязательный флаг открывания дверей по пути. Без аргумента используется moveOpenDoor; TRUE не предоставляет доступ к запертым дверям.
- `stopOnStuck` — TRUE завершает движение с 0, если в цикле наблюдения примерно 1000 мс не менялись X/Y/Z. По умолчанию FALSE.

## Возвращает

Integer 1 — в конце проверки персонаж находится в заданном допуске X/Y/Z, в том числе когда уже был там до вызова. Integer 0 — недопустимые координаты, отказ запуска, недостигнутая точка или сработавшее условие остановки. Это не число шагов и не serial; при аварийной отмене процедура прерывается вместо обычного возврата 0.

## Поведение

- Полный маршрут A* строится до первого шага. При Optimized=TRUE проверяются следующие 4 клетки пути; при FALSE — ближайший шаг. Это проверка уже рассчитанного пути, а не дальность всего маршрута и не ползунки обхода при движении мышью.
- Отказ сервера DenyWalk или новое препятствие запрашивает перерасчёт от текущей позиции после завершения очереди шагов. Число повторов и частота перерасчёта ограничены; отсутствие пути может завершить движение с 0.
- Маршрут принадлежит запустившей его процедуре: её аварийная остановка отменяет оставшийся автоматический путь. Если другой запуск или пользователь уже заменил маршрут, отмена прежнего владельца новый маршрут не трогает. Уже отправленные шаги не отзываются.
- SetBadLocation и SetBadObject применяются как снимок запретов текущего runtime при запуске маршрута. Они сохраняются при его внутреннем перерасчёте. Изменение или очистка списков влияет на следующий маршрут, а не переписывает уже выполняющийся.
- Вызов ждёт завершения движения на потоке скрипта. Рендеринг и обработка сети продолжаются. При возврате проверяются координаты персонажа, а не только факт запуска маршрута.
- Результат учитывает локальную позицию клиента; последующая серверная коррекция всё ещё возможна. Запуск конкурирующих команд движения из разных процедур меняет общий маршрут персонажа.
- Настройки moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost и moveBetweenTwoCorners влияют на исполнение. Явные avoidMobiles/openDoors заменяют соответствующие значения для этого вызова.
- Результат 0 не сообщает точную причину. Проверяйте координаты, соединение, выносливость и журнал; не повторяйте движение бесконечно без WAIT и лимита попыток.

## Примеры

### Пример 1. Дойти до соседней точки и проверить результат

```vb
SUB Main()
    VAR x = UO.GetX() + 3
    VAR y = UO.GetY()
    VAR ok = UO.NewMoveXY(x, y, TRUE, 0, FALSE)
    IF ok THEN
        UO.Print('Destination reached')
    ELSE
        UO.Print('Destination not reached')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- x/y — мировая цель; Optimized=TRUE, Accuracy=0 требуют точных X/Y, Running=FALSE задаёт ходьбу.
- ok — Integer 1 или 0, а не количество пройденных клеток. Цель должна быть доступна на текущей карте.

### Пример 2. Бег с пределом времени и расстояния

```vb
SUB Main()
    VAR ok = UO.NewMoveXY(1445, 1690, TRUE, 1, TRUE, 0, 5000, 100, 30, 255, TRUE, TRUE, TRUE)
    UO.Print('Move result: ' + STR(ok))
END SUB
```

**Разбор параметров и выполнения:**

- 1445/1690 — пример цели; Accuracy=1 разрешает остановку рядом. Running=TRUE. StepCallback=0 отключает callback.
- timeout=5000 мс; maxSteps=100 наблюдаемых перемещений; maxDistance=30 проверяется от исходной точки.
- AccuracyZ=255 не требует этажа; avoidMobiles=TRUE, openDoors=TRUE, stopOnStuck=TRUE включают эти условия.

### Пример 3. Проверять выносливость в callback

```vb
SUB AfterStep(x, y, z)
    UO.Print('Position: ' + STR(x) + ',' + STR(y) + ',' + STR(z))
    RETURN UO.Stamina > 10
END SUB

SUB Main()
    VAR ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), TRUE, 0, FALSE, 'AfterStep', 5000)
    UO.Print('Move result: ' + STR(ok))
END SUB
```

**Разбор параметров и выполнения:**

- StepCallback="AfterStep" получает три координаты. RETURN 0 при Stamina<=10 прекращает движение; ненулевое значение продолжает.
- timeout=5000 мс ограничивает ожидание. Callback вызывается после замеченного изменения, а не гарантированно на каждый сетевой шаг; не выполняйте в нём долгое ожидание или новый маршрут.
