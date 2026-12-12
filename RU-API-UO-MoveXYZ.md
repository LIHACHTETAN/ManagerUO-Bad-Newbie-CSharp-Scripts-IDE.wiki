# UO.MoveXYZ

[Код и назначение внутренних функций](RU-Runtime-Movement-Internals#script-move)

[Українська](UO-Topic-movement#uo-movexyz) · [Русский](RU-UO-Topic-movement#uo-movexyz) · [English](EN-UO-Topic-movement#uo-movexyz) · [Deutsch](DE-UO-Topic-movement#uo-movexyz) · [Français](FR-UO-Topic-movement#uo-movexyz) · [Italiano](IT-UO-Topic-movement#uo-movexyz) · [Español](ES-UO-Topic-movement#uo-movexyz) · [繁體中文](ZH-TW-UO-Topic-movement#uo-movexyz) · [日本語](JA-UO-Topic-movement#uo-movexyz) · [한국어](KO-UO-Topic-movement#uo-movexyz)

<a name="uo-movexyz-c-сигнатуры"></a>
## C#-сигнатуры

```csharp
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps, object? avoidMobiles);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps, object? avoidMobiles, object? openDoors);
```

Перемещает персонажа к точке мира с отдельными допусками по горизонтали и высоте.

<a name="uo-movexyz-параметры"></a>
## Параметры

- `x` — Обязательный int: мировая координата X назначения, 0..65535, на текущей карте. Не координата гампа.
- `y` — Обязательный int: мировая координата Y назначения, 0..65535, на текущей карте.
- `z` — Обязательный int: целевая мировая высота -128..127. Это высота поверхности, а не номер этажа.
- `accuracyXY` — Обязательный int. Допуск по X и Y в клетках: оба отклонения должны укладываться в него. Значение ограничивается диапазоном 0..20; 0 требует точных X/Y.
- `accuracyZ` — Обязательный int. Допуск высоты: abs(фактическая Z - требуемая Z), ограничивается 0..255. Ноль требует точной высоты; 255 практически отключает ограничение Z.
- `running` — Обязательный логический флаг. true/1 — запрос бега, false/0 — шаг. Серверные задержки движения сохраняются; это не множитель скорости.
- `timeout` — Необязательный предел ожидания в миллисекундах; отсутствующий аргумент, 0 и отрицательное значение означают отсутствие этого дополнительного предела. Отсчёт начинается после принятия маршрута к исполнению; это не жёсткий предел длительности всего вызова вместе с подготовкой маршрута.
- `maxSteps` — Необязательный предел замеченных изменений позиции, не сетевых пакетов. 0/отрицательное/отсутствие — без этого лимита. Между опросами может пройти несколько шагов, поэтому это не точный счётчик клеток.
- `avoidMobiles` — Необязательный флаг: true запрещает проход сквозь учитываемых персонажей; false разрешает попытку. Без аргумента используется moveThroughNPC. Сервер всё равно может запретить проход.
- `openDoors` — Необязательный флаг открывания дверей по пути. Без аргумента используется moveOpenDoor; true не предоставляет доступ к запертым дверям.

<a name="uo-movexyz-возвращает"></a>
## Возвращает

int 1 — в конце проверки персонаж находится в заданном допуске X/Y/Z, в том числе когда уже был там до вызова. int 0 — недопустимые координаты, отказ запуска, недостигнутая точка или сработавшее условие остановки. Это не число шагов и не serial; при аварийной отмене процедура прерывается вместо обычного возврата 0.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-movexyz-поведение"></a>
## Поведение

- Как работает, шаг 1: проверяет координаты, настроенные условия соединения и выносливости. Если персонаж уже находится в пределах accuracyXY и accuracyZ, сразу возвращает 1 без нового маршрута.
- Шаг 2: строит маршрут на текущей карте с учётом высоты поверхности, препятствий и выбранных условий прохода. Режим Optimized здесь включён внутри команды; передавать такой параметр в MoveXYZ не нужно.
- Шаг 3: запускает ходьбу или бег по маршруту и ждёт результат в текущей процедуре. Строка после вызова выполняется после его завершения; интерфейс клиента продолжает работать.
- Шаг 4: при отказе шага или новом препятствии клиент может пересчитать маршрут от текущего положения. Попытки ограничены. При тайм-ауте или достижении лимита наблюдаемых перемещений за пределами цели движение останавливается с 0.
- Шаг 5: после окончания движения сравнивает фактические X/Y/Z клиента с целью. Требуются одновременно abs(X-x)<=accuracyXY, abs(Y-y)<=accuracyXY и abs(Z-z)<=accuracyZ. Например, для цели 1279/540/20 с допусками 1 и 2 подходят X=1278..1280, Y=539..541, Z=18..22.
- Минимальная форма содержит шесть аргументов: UO.MoveXYZ(1279,540,20,1,2,true). Дополнительные аргументы добавляются справа в порядке timeout, maxSteps, avoidMobiles, openDoors. Чтобы указать openDoors, нужно передать и предыдущие позиции; пустые места между запятыми не поддерживаются.
- Маршрут принадлежит запустившей его процедуре: её аварийная остановка отменяет оставшийся автоматический путь. Если другой запуск или пользователь уже заменил маршрут, отмена прежнего владельца новый маршрут не трогает. Уже отправленные шаги не отзываются.
- SetBadLocation и SetBadObject применяются как снимок запретов текущего runtime при запуске маршрута. Они сохраняются при его внутреннем перерасчёте. Изменение или очистка списков влияет на следующий маршрут, а не переписывает уже выполняющийся.
- Дальность задаёт UO.LimitMove: по умолчанию 2000, 0 — без предела. Скрытых границ 4096 шагов/узлов и 10000 узлов нет. Работа разбита на порции с возможностью Stop. GetPathArray учитывает числовой порог moveThroughNPC и настройку moveOpenDoor.
- timeout отсчитывается после принятия запроса и включает последующие порции поиска и пересчёта. Итоговый 1/0 проверяет фактические координаты, а не только готовность пути.
- Результат учитывает локальную позицию клиента; последующая серверная коррекция всё ещё возможна. Запуск конкурирующих команд движения из разных процедур меняет общий маршрут персонажа.
- Настройки moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost и moveBetweenTwoCorners влияют на исполнение. Явные avoidMobiles/openDoors заменяют соответствующие значения для этого вызова.
- Результат 0 не сообщает точную причину. Проверяйте координаты, соединение, выносливость и журнал; не повторяйте движение бесконечно без UO.Wait и лимита попыток.
- Основной bridge фиксирует номер запроса, экземпляры игрока/Pathfinder/карты и индекс карты. Новый запрос, смена контекста или окончательный отказ дают 0; проверка повторяется после чтения координат. Timeout и maxSteps останавливают только сохранённый запрос, не новый чужой маршрут. Временный Blocked при ещё активном восстановлении не теряет владение: ожидание продолжается. Для внешнего legacy-bridge без IApiMovementOwnershipBridge сохранён прежний совместимый механизм.
- Если маршрут к указанной точке уже содержит шаги и цель ещё не достигнута, клиент отслеживает время готовности отправить шаг. Если за 2 секунды такой готовности ни один шаг не попадёт в исходящую очередь, клиент перестроит маршрут от текущей позиции к той же цели. Время отсчитывается, когда темп движения позволяет выполнить шаг и нет паузы, повторной синхронизации, поиска пути, неподтверждённых запросов движения или анимации шага. Подтверждение или отклонение шага определяется только по фактическому ответу сервера. Заданный `timeout`, лимит `maxSteps` или ручная остановка могут завершить команду раньше.
- Общий Pathfinder хранит до 8 временных запретов направленного перехода X/Y/Z на 2000 мс, только по отклонённому перемещению соответствующего активного запроса. Поворот, неизвестный sequence, ресинхронизация и старый/чужой запрос не создают такой запрет. Новый внешний запрос и потеря контекста карты/игрока очищают их. Поиск по загруженной геометрии пытается обойти переход; это не знание всех серверных препятствий. Без изменения X/Y/Z игрока разрешены до 8 внутренних перерасчётов с паузой не меньше 40 мс. Нет полного пути или исчерпан этот бюджет — маршрут заканчивается. Координатная задача затем завершается после обработки отправленных шагов; mobile-Follow может повторить попытку по своей задержке.

<a name="uo-movexyz-самостоятельные-c-скрипты"></a>
## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-movexyz-простой-пример"></a>
### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, false);
UO.Print("MoveXYZ: " + Convert.ToString(result));
```

<a name="uo-movexyz-1-соседняя-клетка-на-той-же-высоте--прямой-скрипт"></a>
### 1. Соседняя клетка на той же высоте — прямой скрипт

**Параметры и ход выполнения:**

- x/y/z — целевая точка. accuracyXY=0 и accuracyZ=0 требуют точной позиции.
- running=false — ходьба. Если соседняя поверхность имеет другую высоту, результат может быть 0.

```csharp
var ok = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, false);
UO.Print(Convert.ToString(ok));
```

<a name="uo-movexyz-2-подойти-к-точке-на-нужной-высоте-и-проверить-результат--функция-сценария"></a>
### 2. Подойти к точке на нужной высоте и проверить результат — функция сценария

**Параметры и ход выполнения:**

- Подготовка: персонаж должен быть в игре, а точка должна существовать на текущей карте. 1279/540/20 — учебные координаты: замените их своей доступной точкой, включая реальную высоту поверхности.
- 1. destinationX=1279 — первый аргумент, мировая координата X цели.
- 2. destinationY=540 — второй аргумент, мировая координата Y цели.
- 3. destinationZ=20 — третий аргумент, высота. Команда должна найти проход или лестницу; значение 20 само по себе не переносит на этаж.
- 4. accuracyXY=1 разрешает закончить в пределах одной клетки по каждой горизонтальной координате. Диагонально соседняя клетка тоже подходит.
- 5. accuracyZ=2 разрешает высоту от 18 до 22 включительно. Совпадение X/Y на другом этаже недостаточно для успеха.
- 6. running=true запрашивает бег. Для ходьбы замените true на false.
- 7. timeout=8000 ограничивает ожидание после старта маршрута восемью секундами. По истечении этого времени, пока движение ещё идёт, команда останавливает его и возвращает 0.
- 8. maxSteps=100 ограничивает число замеченных изменений позиции. Это не точное число пройденных клеток: между опросами может выполниться несколько шагов.
- 9. avoidMobiles=true запрещает проход сквозь учитываемых персонажей при расчёте маршрута.
- 10. openDoors=true разрешает попытки открывать двери по пути. Запертую дверь или ограничения сервера этот флаг не обходит.
- reached получает int 1 или 0 после завершения вызова. if reached == 1 выполняет ветку успеха; else обрабатывает недостижение цели без бесконечного повторения команды.
- Последняя строка выводит текущие X/Y/Z для проверки. При аварийной остановке процедуры дальнейшие строки, включая этот вывод, не выполняются.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var destinationX = 1279;
    var destinationY = 540;
    var destinationZ = 20;
    var accuracyXY = 1;
    var accuracyZ = 2;
    dynamic running = true;
    var timeout = 8000;
    var maxSteps = 100;
    dynamic avoidMobiles = true;
    dynamic openDoors = true;
    var reached = UO.MoveXYZ(destinationX, destinationY, destinationZ, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors);
    if (Truth(reached == 1))
    {
        UO.Print("Destination reached");
    }
    else
    {
        UO.Print("Destination not reached; check the path and limits");
    }

    UO.Print("Position: " + Convert.ToString(UO.GetX()) + "," + Convert.ToString(UO.GetY()) + "," + Convert.ToString(UO.GetZ()));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-movexyz-3-бег-с-лимитами-и-запретом-открывать-двери--класс-сценария"></a>
### 3. Бег с лимитами и запретом открывать двери — класс сценария

**Параметры и ход выполнения:**

- x/y/z=1445/1690/0; accuracyXY=1, accuracyZ=3; running=true.
- timeout=5000, maxSteps=60 наблюдаемых перемещений, avoidMobiles=true и openDoors=false.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var ok = UO.MoveXYZ(1445, 1690, 0, 1, 3, true, 5000, 60, true, false);
        UO.Print("Result: " + Convert.ToString(ok));
        return null;
    }
}
```

<a name="uo-movexyz-4-готовая-функция-с-комментариями-внутри-скрипта--прямой-скрипт"></a>
### 4. Готовая функция с комментариями внутри скрипта — прямой скрипт

**Параметры и ход выполнения:**

- Строки с # — комментарии C#: они сохраняются при копировании и не выполняются. Пример содержит обе необходимые части: функцию GoToPoint и запускаемую процедуру Main.
- Все шесть параметров GoToPoint передаются в MoveXYZ без изменения. Четыре дополнительных параметра заданы внутри функции: 8000 мс, 100 наблюдаемых изменений позиции, обход персонажей и открывание дверей.
- Для цели 1279/540/20 с допусками 1/2 подходят X=1278..1280, Y=539..541, Z=18..22. Точка на другой высоте за пределами 18..22 не считается достигнутой.
- Это обёртка над настоящей командой, а не вторая реализация поиска пути на скрипте. Она не вызывает лишний GetPathArray и не запускает бесконечные повторные попытки. При недостижении вызывающая процедура получает 0 и сама выбирает дальнейшее действие.

<a name="uo-movexyz-стандартная-скорость-движения"></a>
## Стандартная скорость движения

Минимальный интервал шага: пешком — ходьба 400 мс, бег 200 мс; верхом — ходьба 200 мс, бег 100 мс.

Это стандартные пределы клиента, а не автоматически определённые настройки вашего шарда. Серверные режимы скорости и полёт учитываются отдельно. Таймеры скрипта могут замедлить движение, но не уменьшить эти пределы.

Шаги, маршруты, Follow, управление мышью/клавишами и карта используют общую очередь персонажа. Замена маршрута, поворот или коррекция позиции сервером не отменяют оставшуюся паузу после запроса шага. После задержки нет ускоренной серии для компенсации пропущенных кадров. Ожидание подтверждения, препятствия и плохая связь могут замедлить движение.

```csharp
var reached = GoToPoint(1279, 540, 20, 1, 2, true);
if (Truth(Truth(reached) == true))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

dynamic GoToPoint(dynamic x, dynamic y, dynamic z, dynamic accuracyXY, dynamic accuracyZ, dynamic running)
{
    var timeout = 8000;
    var maxSteps = 100;
    dynamic avoidMobiles = true;
    dynamic openDoors = true;
    var reached = UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors);
    return reached;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-movexyz-реализация-команды"></a>
## Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running--uomovexyzanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any)`

**Параметры:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](Runtime-Helpers-B.md#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](RU-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout--uomovexyzanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any)`

**Параметры:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](Runtime-Helpers-B.md#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](RU-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps--uomovexyzanyanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any)`

**Параметры:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](Runtime-Helpers-B.md#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](RU-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps-avoidmobiles--uomovexyzanyanyanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Параметры:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any), `avoidMobiles` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](Runtime-Helpers-B.md#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](RU-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps-avoidmobiles-opendoors--uomovexyzanyanyanyanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Параметры:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any), `avoidMobiles` (Any), `openDoors` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](Runtime-Helpers-B.md#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](RU-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moverstop"></a>
