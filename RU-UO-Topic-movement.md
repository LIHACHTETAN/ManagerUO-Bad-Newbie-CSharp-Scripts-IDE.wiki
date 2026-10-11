[Українська](UO-Topic-movement) · [Русский](RU-UO-Topic-movement) · [English](EN-UO-Topic-movement) · [Deutsch](DE-UO-Topic-movement) · [Français](FR-UO-Topic-movement) · [Italiano](IT-UO-Topic-movement) · [Español](ES-UO-Topic-movement) · [繁體中文](ZH-TW-UO-Topic-movement) · [日本語](JA-UO-Topic-movement) · [한국어](KO-UO-Topic-movement)

# Движение

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Движение персонажа, построение пути, двери, препятствия и задержки шагов. Команды переноса вещей находятся в Items → Moving Items.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| Follow | [UO.Follow](RU-UO-Topic-movement#uo-follow) — фоновое следование, дистанция и остановка. |
| Move | [UO.Move](RU-UO-Topic-movement#uo-move) |
| MoveXY | [UO.MoveXY](RU-UO-Topic-movement#uo-movexy) |
| MoveXYZ | [UO.MoveXYZ](RU-UO-Topic-movement#uo-movexyz) |
| NewMoveXY | [UO.NewMoveXY](RU-UO-Topic-movement#uo-newmovexy) |
| Step | [UO.Step](RU-UO-Topic-movement-Part-2#uo-step) |
| StepQ | [UO.StepQ](RU-UO-Topic-movement-Part-2#uo-stepq) |
| PMove | [UO.PMove](RU-UO-Topic-movement#uo-pmove) |
| Direction | [UO.Direction](RU-UO-Topic-movement#uo-direction) |
| CalcDir | [UO.CalcDir](RU-UO-Topic-movement#uo-calcdir) |
| AlwaysRun | [UO.AlwaysRun](RU-UO-Topic-movement#uo-alwaysrun) |
| Поиск пути | [UO.GetPathArray](RU-UO-Topic-movement#uo-getpatharray) · [UO.GetPathArray3D](RU-UO-Topic-movement#uo-getpatharray3d) · [UO.NewMoveXY](RU-UO-Topic-movement#uo-newmovexy) |
| GetPathArray | [UO.GetPathArray](RU-UO-Topic-movement#uo-getpatharray) |
| GetPathArray3D | [UO.GetPathArray3D](RU-UO-Topic-movement#uo-getpatharray3d) |
| ClientPath | [UO.ClientPath](RU-UO-Topic-profiles-configuration#uo-clientpath) — путь к папке клиента, не игровой маршрут; см. Profiles & Configuration. |
| Doors | [UO.OpenDoor](RU-UO-Topic-movement#uo-opendoor) · [UO.LastStepQUsedDoor](RU-UO-Topic-movement#uo-laststepquseddoor) · [UO.moveOpenDoor](RU-UO-Topic-movement-Part-2#uo-moveopendoor) |
| Obstacles | [UO.IsWorldCellPassable](RU-UO-Topic-world-geometry#uo-isworldcellpassable) · [UO.SetBadLocation](RU-UO-Topic-search-Part-2#uo-setbadlocation) · [UO.moveThroughNPC](RU-UO-Topic-movement-Part-2#uo-movethroughnpc) · [UO.moveThroughCorner](RU-UO-Topic-movement-Part-2#uo-movethroughcorner) |
| Настройки движения | [UO.moveCheckStamina](RU-UO-Topic-movement-Part-2#uo-movecheckstamina) · [UO.moveExitOnDisconnect](RU-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [UO.moveHeuristicMult](RU-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [UO.moveTurnCost](RU-UO-Topic-movement-Part-2#uo-moveturncost) · [UO.moveBetweenTwoCorners](RU-UO-Topic-movement-Part-2#uo-movebetweentwocorners) |
| Predicted X / Y / Z | [UO.PredictedX](RU-UO-Topic-movement#uo-predictedx) · [UO.PredictedY](RU-UO-Topic-movement#uo-predictedy) · [UO.PredictedZ](RU-UO-Topic-movement#uo-predictedz) |
| Таймеры движения | [UO.GetRunMountTimer](RU-UO-Topic-movement#uo-getrunmounttimer) · [UO.GetRunUnMountTimer](RU-UO-Topic-movement#uo-getrununmounttimer) · [UO.GetWalkMountTimer](RU-UO-Topic-movement#uo-getwalkmounttimer) · [UO.GetWalkUnmountTimer](RU-UO-Topic-movement#uo-getwalkunmounttimer) · [UO.SetRunMountTimer](RU-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [UO.SetRunUnmountTimer](RU-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [UO.SetWalkMountTimer](RU-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [UO.SetWalkUnmountTimer](RU-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) |

<a id="все-команды-темы"></a>
## Все команды темы

### Движение

[UO.Move](RU-UO-Topic-movement#uo-move) · [UO.MoveXY](RU-UO-Topic-movement#uo-movexy) · [UO.MoveXYZ](RU-UO-Topic-movement#uo-movexyz) · [UO.NewMoveXY](RU-UO-Topic-movement#uo-newmovexy) · [UO.Step](RU-UO-Topic-movement-Part-2#uo-step) · [UO.StepQ](RU-UO-Topic-movement-Part-2#uo-stepq) · [UO.PMove](RU-UO-Topic-movement#uo-pmove) · [UO.MoveOn](RU-UO-Topic-movement#uo-moveon) · [UO.MoveOff](RU-UO-Topic-movement#uo-moveoff) · [UO.MoverStop](RU-UO-Topic-movement#uo-moverstop) · [UO.CancelMove](RU-UO-Topic-movement#uo-cancelmove) · [UO.Moving](RU-UO-Topic-movement#uo-moving) · [UO.IsMoving](RU-UO-Topic-movement#uo-ismoving) · [UO.GetRun](RU-UO-Topic-movement#uo-getrun) · [UO.IsRunning](RU-UO-Topic-movement#uo-isrunning) · [UO.AlwaysRun](RU-UO-Topic-movement#uo-alwaysrun) · [UO.FixWalk](RU-UO-Topic-movement#uo-fixwalk)

### Direction

[UO.Dir](RU-UO-Topic-movement#uo-dir) · [UO.Direction](RU-UO-Topic-movement#uo-direction) · [UO.GetDir](RU-UO-Topic-movement#uo-getdir) · [UO.GetDirection](RU-UO-Topic-movement#uo-getdirection) · [UO.CalcDir](RU-UO-Topic-movement#uo-calcdir) · [UO.PredictedDirection](RU-UO-Topic-movement#uo-predicteddirection)

### Поиск пути

[UO.GetPathArray](RU-UO-Topic-movement#uo-getpatharray) · [UO.GetPathArray3D](RU-UO-Topic-movement#uo-getpatharray3d) · [UO.AddStep](RU-UO-Topic-movement#uo-addstep) · [UO.AddDir](RU-UO-Topic-movement#uo-adddir)

### Двери

[UO.OpenDoor](RU-UO-Topic-movement#uo-opendoor) · [UO.LastStepQUsedDoor](RU-UO-Topic-movement#uo-laststepquseddoor)

### Настройки движения

[UO.moveBetweenTwoCorners](RU-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [UO.moveCheckStamina](RU-UO-Topic-movement-Part-2#uo-movecheckstamina) · [UO.moveExitOnDisconnect](RU-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [UO.moveHeuristicMult](RU-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [UO.moveOpenDoor](RU-UO-Topic-movement-Part-2#uo-moveopendoor) · [UO.moveThroughCorner](RU-UO-Topic-movement-Part-2#uo-movethroughcorner) · [UO.moveThroughNPC](RU-UO-Topic-movement-Part-2#uo-movethroughnpc) · [UO.moveTurnCost](RU-UO-Topic-movement-Part-2#uo-moveturncost)

### Прогнозируемый X / Y / Z

[UO.PredictedX](RU-UO-Topic-movement#uo-predictedx) · [UO.PredictedY](RU-UO-Topic-movement#uo-predictedy) · [UO.PredictedZ](RU-UO-Topic-movement#uo-predictedz)

### Таймеры движения

[UO.GetRunMountTimer](RU-UO-Topic-movement#uo-getrunmounttimer) · [UO.GetRunUnMountTimer](RU-UO-Topic-movement#uo-getrununmounttimer) · [UO.GetWalkMountTimer](RU-UO-Topic-movement#uo-getwalkmounttimer) · [UO.GetWalkUnmountTimer](RU-UO-Topic-movement#uo-getwalkunmounttimer) · [UO.SetRunMountTimer](RU-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [UO.SetRunUnmountTimer](RU-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [UO.SetWalkMountTimer](RU-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [UO.SetWalkUnmountTimer](RU-UO-Topic-movement-Part-2#uo-setwalkunmounttimer)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.NewMoveXY

[Параметры, результат и все сценарии](RU-UO-Topic-movement#uo-newmovexy)

```csharp
var x = UO.GetX() + 3;
var y = UO.GetY();
var ok = UO.NewMoveXY(x, y, true, 0, false);
if (Truth(ok))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetPathArray3D

[Параметры, результат и все сценарии](RU-UO-Topic-movement#uo-getpatharray3d)

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var path = UO.GetPathArray3D(x, y, z, x + 4, y, z, UO.WorldNum(), 0, 0, false);
if (Truth(ArrayLength(path) > 0))
{
    UO.Print("Steps: " + Convert.ToString(ArrayLength(path) - 1));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

## Части справочника

[1](RU-UO-Topic-movement) · [2](RU-UO-Topic-movement-Part-2)

## Полное описание команд

---

<a name="uo-adddir"></a>
## UO.AddDir

[Українська](UO-Topic-movement#uo-adddir) · [Русский](RU-UO-Topic-movement#uo-adddir) · [English](EN-UO-Topic-movement#uo-adddir) · [Deutsch](DE-UO-Topic-movement#uo-adddir) · [Français](FR-UO-Topic-movement#uo-adddir) · [Italiano](IT-UO-Topic-movement#uo-adddir) · [Español](ES-UO-Topic-movement#uo-adddir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-adddir) · [日本語](JA-UO-Topic-movement#uo-adddir) · [한국어](KO-UO-Topic-movement#uo-adddir)

<a name="uo-adddir-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.AddDir(object? arg0);
```

<a name="uo-adddir-параметры"></a>
### Параметры

- `directions` — строка, сохраняемая в legacy-списке. Смысл и формат значения зависят от совместимого скрипта, который его использует.

<a name="uo-adddir-возвращает"></a>
### Возвращает

`void`. Добавленная запись не является подтверждением движения.

<a name="uo-adddir-поведение"></a>
### Поведение

- Значение добавляется в список `AddDir` текущего состояния runtime. Сам вызов не передаёт пакет движения, не двигает персонажа и не имеет документированного публичного getter для чтения этого списка.

<a name="uo-adddir-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-adddir-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.AddDir");
UO.AddDir("E");
```

<a name="uo-adddir-1-сохранить-направление-как-совместимую-legacy-запись-не-двигая-персонажа--прямой-скрипт"></a>
#### 1. Сохранить направление как совместимую legacy-запись, не двигая персонажа. — прямой скрипт

**Параметры и ход выполнения:**

- Сохранить направление как совместимую legacy-запись, не двигая персонажа.

```csharp
UO.AddDir("E");
```

<a name="uo-adddir-2-передать-значение-из-переменной-в-legacy-список-adddir--функция-сценария"></a>
#### 2. Передать значение из переменной в legacy-список AddDir. — функция сценария

**Параметры и ход выполнения:**

- Передать значение из переменной в legacy-список AddDir.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var directionEntry = "north-east";
    UO.AddDir(directionEntry);
    return null;
}
```

<a name="uo-adddir-3-каждый-вызов-добавляет-ещё-одну-строковую-запись-в-состояние-runtime--класс-сценария"></a>
#### 3. Каждый вызов добавляет ещё одну строковую запись в состояние runtime. — класс сценария

**Параметры и ход выполнения:**

- Каждый вызов добавляет ещё одну строковую запись в состояние runtime.
- Вспомогательная процедура также не отправляет команду движения.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        AddLegacyDirection("W");
        return null;
    }

    void AddLegacyDirection(dynamic entry)
    {
        UO.AddDir(entry);
    }
}
```

---

<a name="uo-addstep"></a>
## UO.AddStep

[Українська](UO-Topic-movement#uo-addstep) · [Русский](RU-UO-Topic-movement#uo-addstep) · [English](EN-UO-Topic-movement#uo-addstep) · [Deutsch](DE-UO-Topic-movement#uo-addstep) · [Français](FR-UO-Topic-movement#uo-addstep) · [Italiano](IT-UO-Topic-movement#uo-addstep) · [Español](ES-UO-Topic-movement#uo-addstep) · [繁體中文](ZH-TW-UO-Topic-movement#uo-addstep) · [日本語](JA-UO-Topic-movement#uo-addstep) · [한국어](KO-UO-Topic-movement#uo-addstep)

<a name="uo-addstep-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.AddStep(object? arg0);
```

<a name="uo-addstep-параметры"></a>
### Параметры

- `directions` — значение, которое runtime преобразует в текст и добавляет в compatibility-список `AddStep`. Направление само по себе не интерпретируется.

<a name="uo-addstep-возвращает"></a>
### Возвращает

`void`. Вызов не возвращает значение и не подтверждает перемещение.

<a name="uo-addstep-поведение"></a>
### Поведение

- Каждый вызов добавляет строковое представление аргумента в список `AddStep` текущего состояния runtime. Эта legacy-запись не отправляет команду движения и не имеет публичного getter в текущей реализации.

<a name="uo-addstep-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-addstep-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.AddStep");
UO.AddStep(2);
```

<a name="uo-addstep-1-записать-значение-в-legacy-список-персонаж-не-перемещается--прямой-скрипт"></a>
#### 1. Записать значение в legacy-список; персонаж не перемещается. — прямой скрипт

**Параметры и ход выполнения:**

- Записать значение в legacy-список; персонаж не перемещается.

```csharp
UO.AddStep(2);
```

<a name="uo-addstep-2-передать-текстовое-значение-оно-сохраняется-как-запись-а-не-выполняется-как-направление--функция-сценария"></a>
#### 2. Передать текстовое значение: оно сохраняется как запись, а не выполняется как направление. — функция сценария

**Параметры и ход выполнения:**

- Передать текстовое значение: оно сохраняется как запись, а не выполняется как направление.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var legacyValue = "east";
    UO.AddStep(legacyValue);
    return null;
}
```

<a name="uo-addstep-3-каждый-вызов-добавляет-отдельную-запись-в-addstep-текущего-runtime--класс-сценария"></a>
#### 3. Каждый вызов добавляет отдельную запись в AddStep текущего runtime. — класс сценария

**Параметры и ход выполнения:**

- Каждый вызов добавляет отдельную запись в AddStep текущего runtime.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        UO.AddStep(1);
        UO.AddStep(2);
        return null;
    }
}
```

---

<a name="uo-alwaysrun"></a>
## UO.AlwaysRun

[Українська](UO-Topic-movement#uo-alwaysrun) · [Русский](RU-UO-Topic-movement#uo-alwaysrun) · [English](EN-UO-Topic-movement#uo-alwaysrun) · [Deutsch](DE-UO-Topic-movement#uo-alwaysrun) · [Français](FR-UO-Topic-movement#uo-alwaysrun) · [Italiano](IT-UO-Topic-movement#uo-alwaysrun) · [Español](ES-UO-Topic-movement#uo-alwaysrun) · [繁體中文](ZH-TW-UO-Topic-movement#uo-alwaysrun) · [日本語](JA-UO-Topic-movement#uo-alwaysrun) · [한국어](KO-UO-Topic-movement#uo-alwaysrun)

<a name="uo-alwaysrun-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.AlwaysRun();
void UO.AlwaysRun(object? arg0);
```

Читает или меняет настройку постоянного бега текущего профиля ClassicUO.

<a name="uo-alwaysrun-параметры"></a>
### Параметры

- `enabled` — `0` отключает постоянный бег; любое ненулевое значение включает его.

<a name="uo-alwaysrun-возвращает"></a>
### Возвращает

Форма без аргументов возвращает `1`, если настройка включена, иначе `0`. Форма с аргументом возвращает `null`.

<a name="uo-alwaysrun-поведение"></a>
### Поведение

- Значение читается из текущего профиля. Установка изменяет `AlwaysRun` и сохраняет текущий профиль. Без активного профиля getter возвращает `0`, а setter сообщает об ошибке в клиентский журнал и не меняет настройку.

<a name="uo-alwaysrun-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-alwaysrun-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.AlwaysRun();
UO.Print("AlwaysRun: " + Convert.ToString(result));
```

<a name="uo-alwaysrun-1-прочитать-настройку-1-означает-что-постоянный-бег-включён--прямой-скрипт"></a>
#### 1. Прочитать настройку; 1 означает, что постоянный бег включён. — прямой скрипт

**Параметры и ход выполнения:**

- Прочитать настройку; 1 означает, что постоянный бег включён.

```csharp
var isAlwaysRunning = UO.AlwaysRun();
UO.Print(Convert.ToString(isAlwaysRunning));
```

<a name="uo-alwaysrun-2-включить-постоянный-бег-и-сохранить-настройку-текущего-профиля--функция-сценария"></a>
#### 2. Включить постоянный бег и сохранить настройку текущего профиля. — функция сценария

**Параметры и ход выполнения:**

- Включить постоянный бег и сохранить настройку текущего профиля.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AlwaysRun(1);
    return null;
}
```

<a name="uo-alwaysrun-3-отключить-постоянный-бег-только-если-он-сейчас-включён--класс-сценария"></a>
#### 3. Отключить постоянный бег, только если он сейчас включён. — класс сценария

**Параметры и ход выполнения:**

- Отключить постоянный бег, только если он сейчас включён.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        if (Truth(UO.AlwaysRun() != 0))
        {
            UO.AlwaysRun(0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-calcdir"></a>
## UO.CalcDir

[Українська](UO-Topic-movement#uo-calcdir) · [Русский](RU-UO-Topic-movement#uo-calcdir) · [English](EN-UO-Topic-movement#uo-calcdir) · [Deutsch](DE-UO-Topic-movement#uo-calcdir) · [Français](FR-UO-Topic-movement#uo-calcdir) · [Italiano](IT-UO-Topic-movement#uo-calcdir) · [Español](ES-UO-Topic-movement#uo-calcdir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-calcdir) · [日本語](JA-UO-Topic-movement#uo-calcdir) · [한국어](KO-UO-Topic-movement#uo-calcdir)

<a name="uo-calcdir-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.CalcDir(object? arg0, object? arg1, object? arg2, object? arg3);
```

Вычисляет направление от одной мировой точки к другой. Персонаж при этом не передвигается.

<a name="uo-calcdir-параметры"></a>
### Параметры

- `Xfrom` — Координата X исходной точки.
- `Yfrom` — Координата Y исходной точки.
- `Xto` — Координата X назначения.
- `Yto` — Координата Y назначения.

<a name="uo-calcdir-возвращает"></a>
### Возвращает

int — код направления: 0=север, 1=северо-восток, 2=восток, 3=юго-восток, 4=юг, 5=юго-запад, 6=запад, 7=северо-запад. Совпавшие точки дают 100. Это не bool: 0 означает север, а не неудачу; 1 означает северо-восток, а не успех. Не передавайте 100 команде шага как направление.

<a name="uo-calcdir-поведение"></a>
### Поведение

- Только вычисление координат: без пакетов, ожиданий, загрузки карты, проверки препятствий, Z и карты мира. Команда не ищет проходимый маршрут и не гарантирует достижение цели. Точки должны относиться к одной системе координат; обход препятствий может увеличить путь.
- Нужны все четыре параметра. Передавайте мировые координаты int в документированном диапазоне 0..65535. object? в сигнатуре обозначает универсальный адаптер, а не ID предмета. Значений по умолчанию, координат внутри сундука, пятого Z и перегрузки с одним объектом у этих команд нет.
- Из координат назначения вычитаются исходные, затем проверяются знаки разностей. Уменьшение Y — север, увеличение X — восток. Если меняются обе координаты, выбирается диагональ независимо от величины разностей. Если обе разности нулевые — 100.

<a name="uo-calcdir-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-calcdir-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.CalcDir(100, 100, 101, 100);
UO.Print("CalcDir: " + Convert.ToString(result));
```

<a name="uo-calcdir-1-прямое-вычисление--прямой-скрипт"></a>
#### 1. Прямое вычисление — прямой скрипт

**Параметры и ход выполнения:**

- Исходная точка (100,100), назначение (101,100): X увеличивается, Y не меняется. Main возвращает int 2 — восток. Команда передвижения не вызывается.
- int — код направления: 0=север, 1=северо-восток, 2=восток, 3=юго-восток, 4=юг, 5=юго-запад, 6=запад, 7=северо-запад. Совпавшие точки дают 100. Это не bool: 0 означает север, а не неудачу; 1 означает северо-восток, а не успех. Не передавайте 100 команде шага как направление.
- Из координат назначения вычитаются исходные, затем проверяются знаки разностей. Уменьшение Y — север, увеличение X — восток. Если меняются обе координаты, выбирается диагональ независимо от величины разностей. Если обе разности нулевые — 100.

```csharp
return UO.CalcDir(100,100,101,100);
```

<a name="uo-calcdir-2-правильная-проверка-результата--функция-сценария"></a>
#### 2. Правильная проверка результата — функция сценария

**Параметры и ход выполнения:**

- Обе точки равны (100,100). direction=100 означает совпадение, поэтому Main возвращает string "already there". При разных точках сработает другая ветка. Проверяется именно 100, а не true.
- int — код направления: 0=север, 1=северо-восток, 2=восток, 3=юго-восток, 4=юг, 5=юго-запад, 6=запад, 7=северо-запад. Совпавшие точки дают 100. Это не bool: 0 означает север, а не неудачу; 1 означает северо-восток, а не успех. Не передавайте 100 команде шага как направление.
- Из координат назначения вычитаются исходные, затем проверяются знаки разностей. Уменьшение Y — север, увеличение X — восток. Если меняются обе координаты, выбирается диагональ независимо от величины разностей. Если обе разности нулевые — 100.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var direction = UO.CalcDir(100, 100, 100, 100);
    if (Truth(direction == 100))
    {
        return "already there";
    }

    return "different point";
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-calcdir-3-полный-скриптовый-разбор--класс-сценария"></a>
#### 3. Полный скриптовый разбор — класс сценария

**Параметры и ход выполнения:**

- При переходе от (20,20) к (19,21) X уменьшается, Y увеличивается: UO.CalcDir возвращает 5. RebuildDirection показывает все ветви этого алгоритма и тоже даёт 5. Main возвращает "5:5". Все четыре параметра помощника имеют тот же смысл координат.
- int — код направления: 0=север, 1=северо-восток, 2=восток, 3=юго-восток, 4=юг, 5=юго-запад, 6=запад, 7=северо-запад. Совпавшие точки дают 100. Это не bool: 0 означает север, а не неудачу; 1 означает северо-восток, а не успех. Не передавайте 100 команде шага как направление.
- Из координат назначения вычитаются исходные, затем проверяются знаки разностей. Уменьшение Y — север, увеличение X — восток. Если меняются обе координаты, выбирается диагональ независимо от величины разностей. Если обе разности нулевые — 100.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var actual = UO.CalcDir(20, 20, 19, 21);
        var rebuilt = RebuildDirection(20, 20, 19, 21);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildDirection(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Xto - Xfrom;
        var dy = Yto - Yfrom;
        if (Truth(dx == 0) && Truth(dy == 0))
        {
            return 100;
        }

        if (Truth(dx == 0))
        {
            if (Truth(dy < 0))
            {
                return 0;
            }

            return 4;
        }

        if (Truth(dy == 0))
        {
            if (Truth(dx > 0))
            {
                return 2;
            }

            return 6;
        }

        if (Truth(dx > 0))
        {
            if (Truth(dy < 0))
            {
                return 1;
            }

            return 3;
        }

        if (Truth(dy > 0))
        {
            return 5;
        }

        return 7;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-cancelmove"></a>
## UO.CancelMove

[Українська](UO-Topic-movement#uo-cancelmove) · [Русский](RU-UO-Topic-movement#uo-cancelmove) · [English](EN-UO-Topic-movement#uo-cancelmove) · [Deutsch](DE-UO-Topic-movement#uo-cancelmove) · [Français](FR-UO-Topic-movement#uo-cancelmove) · [Italiano](IT-UO-Topic-movement#uo-cancelmove) · [Español](ES-UO-Topic-movement#uo-cancelmove) · [繁體中文](ZH-TW-UO-Topic-movement#uo-cancelmove) · [日本語](JA-UO-Topic-movement#uo-cancelmove) · [한국어](KO-UO-Topic-movement#uo-cancelmove)

<a name="uo-cancelmove-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.CancelMove();
```

Отключает разрешение дальнейшего движения скриптом через MoveOff.

<a name="uo-cancelmove-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-cancelmove-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="uo-cancelmove-поведение"></a>
### Поведение

- Вызывает MoveOff, который переводит runtime/менеджер в состояние MoveEnabled=false. Чтобы снова разрешить движение, нужен MoveOn. Команда не откатывает уже отправленные шаги.

<a name="uo-cancelmove-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-cancelmove-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.CancelMove");
UO.CancelMove();
```

<a name="uo-cancelmove-1-запретить-движение--прямой-скрипт"></a>
#### 1. Запретить движение — прямой скрипт

**Параметры и ход выполнения:**

- Следующие команды движения учитывают выключенное разрешение.

```csharp
UO.CancelMove();
```

<a name="uo-cancelmove-2-снова-разрешить-движение--функция-сценария"></a>
#### 2. Снова разрешить движение — функция сценария

**Параметры и ход выполнения:**

- MoveOn явно восстанавливает разрешение.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelMove();
    UO.MoveOn();
    return null;
}
```

<a name="uo-cancelmove-3-защитная-остановка-при-отсутствии-соединения--класс-сценария"></a>
#### 3. Защитная остановка при отсутствии соединения — класс сценария

**Параметры и ход выполнения:**

- Отключённое соединение используется как условие для запрета последующих шагов.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        if (!(Truth(UO.Connected())))
        {
            UO.CancelMove();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-dir"></a>
## UO.Dir

[Українська](UO-Topic-movement#uo-dir) · [Русский](RU-UO-Topic-movement#uo-dir) · [English](EN-UO-Topic-movement#uo-dir) · [Deutsch](DE-UO-Topic-movement#uo-dir) · [Français](FR-UO-Topic-movement#uo-dir) · [Italiano](IT-UO-Topic-movement#uo-dir) · [Español](ES-UO-Topic-movement#uo-dir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-dir) · [日本語](JA-UO-Topic-movement#uo-dir) · [한국어](KO-UO-Topic-movement#uo-dir)

<a name="uo-dir-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Dir();
```

Читает направление персонажа из модели клиента.

<a name="uo-dir-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-dir-возвращает"></a>
### Возвращает

int — направление mobile без бита бега: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Для неизвестного mobile возвращается 0, которое также означает север.

<a name="uo-dir-поведение"></a>
### Поведение

- Читаются уже полученные локальные данные. Запрос не открывает status и не заставляет сервер прислать обновление. После смерти, перехода карты или удаления объекта значения могут измениться между двумя вызовами.
- Это функции чтения: присваивание результата переменной сохраняет снимок. Оно не изменяет характеристику персонажа. Имена нечувствительны к регистру; используйте именно показанную форму с нужным числом аргументов.

<a name="uo-dir-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-dir-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Dir();
UO.Print("Dir: " + Convert.ToString(result));
```

<a name="uo-dir-1-вывести-текущее-значение-своего-персонажа--прямой-скрипт"></a>
#### 1. Вывести текущее значение своего персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Вызов без аргументов относится к self. Направление персонажа сохраняется в value.
- Convert.ToString преобразует число для вывода и не меняет смысл результата.

```csharp
var value = UO.Dir();
UO.Print("Dir: " + Convert.ToString(value));
```

<a name="uo-dir-2-использовать-значение-в-прикладной-проверке--функция-сценария"></a>
#### 2. Использовать значение в прикладной проверке — функция сценария

**Параметры и ход выполнения:**

- Значение читается один раз без аргументов. Направление персонажа используется в показанном расчёте или условии.
- Числовые пороги — пример условий скрипта, а не новые пределы клиента. Поле сохраняет серверные единицы и ограничения, описанные выше.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Dir();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dir-3-наблюдать-изменение-за-одну-секунду--класс-сценария"></a>
#### 3. Наблюдать изменение за одну секунду — класс сценария

**Параметры и ход выполнения:**

- Оба вызова без аргумента читают своё текущее значение. UO.Wait(1000) даёт паузу в миллисекундах между снимками.
- Сравнивается изменение: направление персонажа. Пример ничего не изменяет в мире и не ждёт бесконечно. События внутри этой секунды могут быть пропущены.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.Dir();
        await Delay(1000);
        var after = UO.Dir();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-direction"></a>
## UO.Direction

[Українська](UO-Topic-movement#uo-direction) · [Русский](RU-UO-Topic-movement#uo-direction) · [English](EN-UO-Topic-movement#uo-direction) · [Deutsch](DE-UO-Topic-movement#uo-direction) · [Français](FR-UO-Topic-movement#uo-direction) · [Italiano](IT-UO-Topic-movement#uo-direction) · [Español](ES-UO-Topic-movement#uo-direction) · [繁體中文](ZH-TW-UO-Topic-movement#uo-direction) · [日本語](JA-UO-Topic-movement#uo-direction) · [한국어](KO-UO-Topic-movement#uo-direction)

<a name="uo-direction-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Direction();
```

Читает направление персонажа из модели клиента.

<a name="uo-direction-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-direction-возвращает"></a>
### Возвращает

int — направление mobile без бита бега: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Для неизвестного mobile возвращается 0, которое также означает север.

<a name="uo-direction-поведение"></a>
### Поведение

- Читаются уже полученные локальные данные. Запрос не открывает status и не заставляет сервер прислать обновление. После смерти, перехода карты или удаления объекта значения могут измениться между двумя вызовами.
- Это функции чтения: присваивание результата переменной сохраняет снимок. Оно не изменяет характеристику персонажа. Имена нечувствительны к регистру; используйте именно показанную форму с нужным числом аргументов.

<a name="uo-direction-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-direction-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Direction();
UO.Print("Direction: " + Convert.ToString(result));
```

<a name="uo-direction-1-вывести-текущее-значение-своего-персонажа--прямой-скрипт"></a>
#### 1. Вывести текущее значение своего персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Вызов без аргументов относится к self. Направление персонажа сохраняется в value.
- Convert.ToString преобразует число для вывода и не меняет смысл результата.

```csharp
var value = UO.Direction();
UO.Print("Direction: " + Convert.ToString(value));
```

<a name="uo-direction-2-использовать-значение-в-прикладной-проверке--функция-сценария"></a>
#### 2. Использовать значение в прикладной проверке — функция сценария

**Параметры и ход выполнения:**

- Значение читается один раз без аргументов. Направление персонажа используется в показанном расчёте или условии.
- Числовые пороги — пример условий скрипта, а не новые пределы клиента. Поле сохраняет серверные единицы и ограничения, описанные выше.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Direction();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-direction-3-наблюдать-изменение-за-одну-секунду--класс-сценария"></a>
#### 3. Наблюдать изменение за одну секунду — класс сценария

**Параметры и ход выполнения:**

- Оба вызова без аргумента читают своё текущее значение. UO.Wait(1000) даёт паузу в миллисекундах между снимками.
- Сравнивается изменение: направление персонажа. Пример ничего не изменяет в мире и не ждёт бесконечно. События внутри этой секунды могут быть пропущены.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.Direction();
        await Delay(1000);
        var after = UO.Direction();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-fixwalk"></a>
## UO.FixWalk

[Українська](UO-Topic-movement#uo-fixwalk) · [Русский](RU-UO-Topic-movement#uo-fixwalk) · [English](EN-UO-Topic-movement#uo-fixwalk) · [Deutsch](DE-UO-Topic-movement#uo-fixwalk) · [Français](FR-UO-Topic-movement#uo-fixwalk) · [Italiano](IT-UO-Topic-movement#uo-fixwalk) · [Español](ES-UO-Topic-movement#uo-fixwalk) · [繁體中文](ZH-TW-UO-Topic-movement#uo-fixwalk) · [日本語](JA-UO-Topic-movement#uo-fixwalk) · [한국어](KO-UO-Topic-movement#uo-fixwalk)

<a name="uo-fixwalk-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.FixWalk();
```

Печатает уведомление, что устаревший патч нативного клиента FixWalk не требуется ClassicUO.

<a name="uo-fixwalk-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-fixwalk-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="uo-fixwalk-поведение"></a>
### Поведение

- Ветка ExecuteLegacyManualAlias только вызывает SystemMessage. Она не исправляет движение, речь, контейнеры или сетевой протокол.

<a name="uo-fixwalk-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-fixwalk-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.FixWalk");
UO.FixWalk();
```

<a name="uo-fixwalk-1-уведомление-о-совместимости--прямой-скрипт"></a>
#### 1. Уведомление о совместимости — прямой скрипт

**Параметры и ход выполнения:**

- Сообщение описывает отсутствие необходимости в старом патче.

```csharp
UO.FixWalk();
```

<a name="uo-fixwalk-2-вызов-в-процедуре--функция-сценария"></a>
#### 2. Вызов в процедуре — функция сценария

**Параметры и ход выполнения:**

- Процедура совместимости не изменяет игровой мир.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    CompatibilityNotice();
    return null;
}

void CompatibilityNotice()
{
    UO.FixWalk();
}
```

<a name="uo-fixwalk-3-продолжение-скрипта--класс-сценария"></a>
#### 3. Продолжение скрипта — класс сценария

**Параметры и ход выполнения:**

- После диагностического сообщения выполнение продолжается.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        UO.FixWalk();
        UO.Print("continued");
        return null;
    }
}
```

---

<a name="uo-follow"></a>
## UO.Follow

[Українська](UO-Topic-movement#uo-follow) · [Русский](RU-UO-Topic-movement#uo-follow) · [English](EN-UO-Topic-movement#uo-follow) · [Deutsch](DE-UO-Topic-movement#uo-follow) · [Français](FR-UO-Topic-movement#uo-follow) · [Italiano](IT-UO-Topic-movement#uo-follow) · [Español](ES-UO-Topic-movement#uo-follow) · [繁體中文](ZH-TW-UO-Topic-movement#uo-follow) · [日本語](JA-UO-Topic-movement#uo-follow) · [한국어](KO-UO-Topic-movement#uo-follow)

<a name="uo-follow-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Follow();
int UO.Follow(object? arg0);
int UO.Follow(object? arg0, object? arg1);
int UO.Follow(object? arg0, object? arg1, object? arg2);
int UO.Follow(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.Follow(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.Follow(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Включает фоновое следование за загруженным персонажем/NPC либо движение к точке X, Y, Z. Во время движения клиент проверяет переданные условия остановки; скрипт продолжает выполнение сразу после вызова.

<a name="uo-follow-параметры"></a>
### Параметры

- `target` — Serial персонажа/NPC: int, hex/десятичная строка, lasttarget либо имя, ранее сохранённое через AddObject. Это не graphic/type и не координаты. Нельзя следовать за собой или предметом. 0 останавливает следование. Без аргументов Follow() также останавливает его; прицел не появляется.
- `distance` — Допуск по X/Y в клетках: максимум |dx| и |dy|. Для персонажа int 1..18, по умолчанию 1; разница Z до 16 допустима. Для точки int 0..18, аргумент обязателен: 0 требует точного X/Y, 2 допускает остановку в пределах двух клеток; Z должен совпасть точно. Недопустимое значение не заменяет прежний режим.
- `running` — bool-совместимое значение: true/1 — бег, false/0 — ходьба; по умолчанию true. Серверные ограничения скорости, выносливость, паралич и препятствия сохраняются. Флаг не ускоряет серверные шаги.
- `stopConditions` — Необязательный массив условий остановки: четвёртый аргумент для персонажа, шестой для координат. Каждый элемент — массив ровно из трёх значений [field, comparison, threshold]. field и comparison — строки, threshold — int/double; для флагов подходят true/false (1/0). Срабатывание ЛЮБОГО условия прекращает Follow (OR). Пустой массив не добавляет условий. Число элементов не ограничено фиксированными 3/5/10 пунктами, но ограничено памятью; большие списки проверяются порциями. Разрешённые поля и единицы перечислены ниже; неизвестное поле, оператор или неправильная форма массива вызывают ошибку до замены прежнего Follow.
- `x` — Только формы с 5/6 аргументами: целые мировые координаты на текущей карте, 0..65535 и внутри загруженных границ карты. Это не координаты окна/gump и не serial. Переход на другую карту не выполняется.
- `y` — Только формы с 5/6 аргументами: целые мировые координаты на текущей карте, 0..65535 и внутри загруженных границ карты. Это не координаты окна/gump и не serial. Переход на другую карту не выполняется.
- `z` — Только формы с 5/6 аргументами: целая высота мира -128..127. Для завершения требуется именно эта высота, поэтому указывайте Z доступной поверхности нужного этажа. Отдельных значений «любой Z» или автоматического выбора высоты нет.

<a name="uo-follow-возвращает"></a>
### Возвращает

int 1 (true) — режим следования принят клиентом, либо выполнен запрос остановки; int 0 (false) — нет подходящего загруженного персонажа, игрок недоступен/мёртв, цель вне обзора, неверна дистанция или клиент не поддерживает команду. Это не результат прибытия, не serial и не число шагов. В C# используйте if (result != 0) либо if (result == 1); result имеет тип int, а не bool. Ошибки типов/неизвестного имени объекта могут вызвать ошибку скрипта. Для координат 0 также означает недопустимые X/Y/Z или допуск. 1 означает только принятие фоновой задачи; прибытие и будущая проходимость ещё не подтверждены.

<a name="uo-follow-поведение"></a>
### Поведение

- Ровно один режим Follow на клиента: персонаж или координаты. Повторный успешный вызов заменяет цель и параметры. Неуспешный вызов не отменяет прежнюю цель. Для следования за персонажем он должен уже находиться в загруженном списке Mobiles в пределах ClientViewRange; координатная точка может находиться дальше обзора.
- При достижении distance возле персонажа ходьба прекращается, но режим остаётся включённым и возобновляет движение, когда цель отходит. Возле координатной точки задача полностью завершается при соблюдении допуска X/Y и точного Z. Команда не сообщает о гарантированной достижимости маршрута при запуске.
- Follow(), Follow(0), MoverStop(), ручное перемещение мышью/стрелками, новый скриптовый маршрут или стандартное следование клиента прекращают этот режим. TerminateAll/Terminate("all") также его останавливают. Отмена ещё выполняющегося скрипта-владельца останавливает его Follow.
- Оба режима прекращаются при смене карты или персонажа, смерти игрока и разрыве соединения. Следование за персонажем дополнительно прекращается при исчезновении цели из памяти/обзора. Появление цели позднее не запускает режим автоматически: нужен новый Follow.
- Закрытие IDE не останавливает режим. Нормальное завершение запустившего скрипта оставляет Follow включённым. Пауза скрипта сама по себе не является паузой этого клиентского режима; перед паузой используйте Follow(0), когда движение нужно прекратить.
- Pathfinder рассчитывает путь порциями на игровом потоке; незавершённый поиск не перезапускается. Для mobile обычное обновление маршрута ограничено 500 мс. После отказа или окончания маршрута без приближения первые три задержки повторной попытки равны 1000 мс, затем 2000, 4000 и максимум 5000 мс. Счётчик отказов сбрасывается при изменении X/Y/Z игрока или цели; изменение цели может сократить ожидание до 500 мс. Общего предела числа повторов для доступной mobile-цели нет: режим может оставаться активным без движения, поэтому задайте elapsed или явно остановите его. Координатная задача при окончательном отказе пути завершается.
- Поля расстояния/времени: distance — текущая дистанция до цели в клетках max(abs(dx),abs(dy)); height — абсолютная разность Z в единицах мира; elapsed — миллисекунды с принятия этого Follow. distance > 12 останавливает при удалении дальше 12 клеток, elapsed >= 30000 — после 30 секунд. Повторный успешный Follow начинает отсчёт заново.
- Состояние своего персонажа: self.hp / self.mana / self.stam — текущие значения; self.hppercent / self.manapercent / self.stampercent — проценты 0..100 от соответствующего максимума. Неизвестный максимум (<=0) означает неизвестное значение: условие по этой характеристике не срабатывает, а не получает выдуманный 0.
- Логические поля своего персонажа: self.poisoned (отравлен), self.paralyzed (парализован), self.hidden (скрыт). Значения 1/0. В массиве условий Follow правило для поля "self.paralyzed" с оператором "=" и значением true прекращает следование при параличе. Это строковое имя поля правила, а не C#-переменная self.
- Поля цели: target.dead — мёртвый mobile, target.hidden — скрыт, target.visible — видим клиенту (не CheckLOS), target.hp / target.hppercent — загруженные HP/проценты. Если HP max неизвестен, условие HP не срабатывает. Сервер может прислать относительную шкалу HP чужого персонажа, поэтому для неё удобнее hppercent.
- Дополнительные поля цели: target.notoriety — статус 0..7 (0 неизвестный, 1 Innocent, 2 Ally, 3 Gray, 4 Criminal, 5 Enemy, 6 Murderer, 7 Invulnerable); target.body — числовой graphic тела. Это не type одежды. Например target.notoriety != 2 прекращает сопровождение при потере статуса Ally.
- Копия условий фиксируется при вызове, включая числовые пороги. Изменение исходного массива/переменной не обновляет режим; повторите Follow с новым массивом. Отменённый режим сам не возобновляется, когда условие перестанет выполняться.
- Условия проверяются и во время движения, и когда персонаж уже стоит возле цели. Обычный список до 64 элементов проверяется за один игровой кадр, следующая проверка не раньше чем через 250 мс. Больший список — по 64 элемента за кадр, затем пауза 250 мс. Поле elapsed может остановить позже порога на время проверки/кадра: это не точный таймер.
- До окончания первой проверки всего списка новый маршрут не начинается. Если условие уже выполнено, Follow вернёт 1 за принятый запрос, затем остановится на обновлении без первого шага. Пакеты шагов от прежнего движения уже могли быть отправлены.
- Новые условия не отключают обязательные причины остановки: потерю цели/игрока/карты/соединения, смерть игрока, отмену владельца, Terminate all и ручное/другое движение. Скриптовый код не выполняется на игровом потоке; проверяются только перечисленные локальные значения.
- Координатные формы: Follow(x,y,z,distance,running) и Follow(x,y,z,distance,running,stopConditions). Первые пять аргументов обязательны. Follow(x,y,z) не является короткой записью координат: три аргумента по-прежнему означают target,distance,running.
- В координатном режиме distance в условии означает оставшееся расстояние по X/Y до точки, height — абсолютную разницу с её Z; elapsed и все self.* работают как обычно. Поля target.* недопустимы: у точки нет HP, тела или статуса. Попытка передать их вызывает ошибку скрипта до замены прежнего режима.
- Условия проверяются до первого маршрута, во время его расчёта и пока персонаж движется. Срабатывание любого условия снимает задачу и отменяет принадлежащий ей путь. Частота и обработка больших списков такие же, как при следовании за персонажем; уже отправленные серверу шаги могут завершиться.
- Координатная задача завершается при достижении точки либо отказе/окончании поиска и движения без достижения. Бесконечные повторы к недоступной точке не запускаются. Обычные внутренние перерасчёты Pathfinder при препятствиях сохраняются. После завершения уход с места не возобновляет задачу.
- Если Pathfinder уже отправил последние шаги и закончил путь, но эти шаги ещё выполняются/ожидают подтверждения, задача продолжает проверять условия. Сама очередь отправленных шагов не стирается: её должен обработать обычный механизм движения и подтверждений сервера.
- Список можно собрать через List.Add в DO … конец цикла или FOR, а затем один раз передать checks.ToArray() последним аргументом соответствующей формы. Не нужно вызывать Follow заново на каждой итерации: это заменяет режим и сбрасывает elapsed. Количество строк не ограничено небольшим числом, но набор поддерживаемых field ограничен перечисленными выше полями.
- После 2000 мс без изменения X/Y/Z игрока mobile-Follow может заново запросить путь к неподвижной цели. Проверка выполняется только при наступлении очередного срока, вне поиска, после освобождения Player.Steps и очереди Walker и когда разрешён следующий шаг. Медленный темп движения и ожидание подтверждений не обходятся; отправленные шаги не стираются. Координатный Follow не запускает такой внешний бесконечный повтор: восстановлением его пути занимается ограниченный Pathfinder.
- Общий Pathfinder хранит до 8 временных запретов направленного перехода X/Y/Z на 2000 мс, только по отклонённому перемещению соответствующего активного запроса. Поворот, неизвестный sequence, ресинхронизация и старый/чужой запрос не создают такой запрет. Новый внешний запрос и потеря контекста карты/игрока очищают их. Поиск по загруженной геометрии пытается обойти переход; это не знание всех серверных препятствий. Без изменения X/Y/Z игрока разрешены до 8 внутренних перерасчётов с паузой не меньше 40 мс. Нет полного пути или исчерпан этот бюджет — маршрут заканчивается. Координатная задача затем завершается после обработки отправленных шагов; mobile-Follow может повторить попытку по своей задержке.
- Контроллер сравнивает номер собственного запроса движения, а не факт AutoWalking: естественное окончание пути не считается чужой командой. StopOwnedPath передаёт сохранённый номер в StopAutoWalkIfRequestGeneration. Новый внешний запрос прекращает старый Follow; его остановка не отменяет новый чужой маршрут.

<a name="uo-follow-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-follow-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Follow();
UO.Print("Follow: " + Convert.ToString(result));
```

<a name="uo-follow-1-бежать-за-последней-целью--прямой-скрипт"></a>
#### 1. Бежать за последней целью — прямой скрипт

**Параметры и ход выполнения:**

- leader — serial последней цели. Единица подтверждает принятие режима, а не прибытие. После конец метода режим продолжает работать до остановки/потери цели.

```csharp
var leader = UO.GetSerial("lasttarget");
var accepted = UO.Follow(leader);
if (Truth(Truth(accepted) == true))
{
    UO.Print("Following is enabled; script continues");
}
else
{
    UO.Print("Select a loaded nearby character");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-2-идти-пешком-на-расстоянии-трёх-клеток-затем-остановиться--функция-сценария"></a>
#### 2. Идти пешком на расстоянии трёх клеток, затем остановиться — функция сценария

**Параметры и ход выполнения:**

- UO.Wait измеряется в миллисекундах. Follow(0) выключает общий режим следования; последующие перемещения цели больше не вызывают движение.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var leader = UO.GetSerial("lasttarget");
    if (Truth(UO.Follow(leader, 3, false) == 1))
    {
        await Delay(10000);
        UO.Follow(0);
        UO.Print("Following stopped");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-3-ограничить-время-следования-и-гарантированно-выключить-его--класс-сценария"></a>
#### 3. Ограничить время следования и гарантированно выключить его — класс сценария

**Параметры и ход выполнения:**

- distance=2, running=true; максимум 20 ожиданий по 500 мс. Exists проверяет наличие объекта, не достижимость пути. `finally` останавливает режим при обычном выходе/ошибке; аварийная отмена владельца дополнительно обрабатывается клиентом.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var leader = UO.GetSerial("leader");
        if (Truth(UO.Follow(leader, 2, true) == 0))
        {
            UO.Print("Cannot start following");
            return null;
        }

        try
        {
            var attempts = 0;
            while (Truth(attempts < 20) && Truth(UO.Exists(leader)))
            {
                await Delay(500);
                attempts = attempts + 1;
            }
        }
        finally
        {
            UO.Follow();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-follow-4-остановиться-по-расстоянию-своим-hp-или-времени--прямой-скрипт"></a>
#### 4. Остановиться по расстоянию, своим HP или времени — прямой скрипт

**Параметры и ход выполнения:**

- Остановка по ЛЮБОМУ условию: цель дальше 12 клеток ИЛИ наши HP не больше 40% ИЛИ прошло 30 секунд. Это не AND. StopWhen приведена полностью, её можно вынести в Include. Единица означает принятие, не прибытие.

```csharp
var leader = UO.GetSerial("lasttarget");
dynamic[] conditions = new dynamic[checked((int)(2) + 1)];
conditions[0] = StopWhen("distance", ">", 12);
conditions[1] = StopWhen("self.hppercent", "<=", 40);
conditions[2] = StopWhen("elapsed", ">=", 30000);
var accepted = UO.Follow(leader, 2, true, conditions);
if (Truth(accepted == 0))
{
    UO.Print("Cannot follow this target");
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-5-добавлять-условия-через-список-без-заранее-заданного-размера--функция-сценария"></a>
#### 5. Добавлять условия через список без заранее заданного размера — функция сценария

**Параметры и ход выполнения:**

- Останавливаемся, если цель скрылась/умерла/перестала быть Ally, осталось не больше 5 выносливости либо перепад Z превысил 16. false означает идти пешком. ToArray передаёт список строк условий; размер заранее не задаётся. Если цель уже не Ally, движение не начнётся.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var checks = new List<object?>();
    checks.Add(StopWhen("target.hidden", "=", true));
    checks.Add(StopWhen("target.dead", "=", true));
    checks.Add(StopWhen("target.notoriety", "<>", 2));
    checks.Add(StopWhen("self.stam", "<=", 5));
    checks.Add(StopWhen("height", ">", 16));
    var leader = UO.GetSerial("lasttarget");
    var conditions = checks.ToArray();
    UO.Follow(leader, 2, false, conditions);
    return null;
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

<a name="uo-follow-6-следовать-до-приближения-затем-полностью-выключить-режим--класс-сценария"></a>
#### 6. Следовать до приближения, затем полностью выключить режим — класс сценария

**Параметры и ход выполнения:**

- Поддерживаемая дистанция 1, условие остановки <=3; проверка каждые 250 мс может заметить достижение с задержкой. Таймаут 15000 мс не позволяет сопровождать бесконечно. Возврат Follow всё ещё означает принятие, не достижение трёх клеток.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        dynamic[] conditions = new dynamic[checked((int)(1) + 1)];
        conditions[0] = StopWhen("distance", "<=", 3);
        conditions[1] = StopWhen("elapsed", ">=", 15000);
        UO.Follow(UO.GetSerial("lasttarget"), 1, true, conditions);
        return null;
    }

    dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
    {
        dynamic[] rule = new dynamic[checked((int)(2) + 1)];
        rule[0] = field;
        rule[1] = comparison;
        rule[2] = threshold;
        return rule;
    }
}
```

<a name="uo-follow-7-собрать-условия-в-do--конец-цикла-остановиться-при-статусе-5-или-6--прямой-скрипт"></a>
#### 7. Собрать условия в DO … конец цикла: остановиться при статусе 5 или 6 — прямой скрипт

**Параметры и ход выполнения:**

- while собирает отдельное условие для каждого элемента statuses. Остановка при статусе 5 ИЛИ 6, своих HP <=40% ИЛИ через 30000 мс. Пустой statuses пропустит цикл, но два следующих условия останутся. Новые строки добавляйте до Follow; последующее изменение List не изменяет уже установленную копию. Для background-проверок тело цикла не требуется выполнять повторно.

```csharp
var statuses = new List<object?>();
statuses.Add(5);
statuses.Add(6);
var checks = new List<object?>();
var index = 0;
while (index < statuses.Count)
{
checks.Add(StopWhen("target.notoriety", "=", statuses[index]));
index += 1;
}
checks.Add(StopWhen("self.hppercent", "<=", 40));
checks.Add(StopWhen("elapsed", ">=", 30000));
var accepted = UO.Follow(UO.GetSerial("lasttarget"), 2, true, checks.ToArray());
if (Truth(accepted == 0))
{
    UO.Print("Select a loaded nearby character");
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-8-свои-выражения-в-конец-цикла-until-и-обязательная-остановка-в-finally--функция-сценария"></a>
#### 8. Свои выражения в конец цикла UNTIL и обязательная остановка в Finally — функция сценария

**Параметры и ход выполнения:**

- StopEscort(leader, startedAt) возвращает bool-совместимые 1/0: цель дальше 12 клеток ИЛИ свои HP <=30 ИЛИ прошло 30 секунд. Добавляйте || (ещё_условие); для обязательного сочетания двух проверок используйте (условиеA && условиеB). Неизвестные HP могут читаться как 0; пример тогда отказывается начинать. Пока скрипт выполняется, он проверяет выражения примерно каждые 250 мс; пауза скрипта приостанавливает эти проверки. Finally отправляет остановку при обычном выходе/ошибке; отмену владельца дополнительно отслеживает клиент. Если цель исчезла и клиент уже остановил Follow, этот цикл завершится по своим условиям, не позже проверки таймаута. Для работы после конец метода используйте четвёртый аргумент, как в предыдущих примерах.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var leader = UO.GetSerial("lasttarget");
    var startedAt = Now();
    if (Truth(leader == "0x00000000") || Truth(StopEscort(leader, startedAt)))
    {
        return null;
    }

    if (Truth(UO.Follow(leader, 2, true) == 0))
    {
        return null;
    }

    try
    {
        do
        {
            UO.Wait(250);
        }
        while (!StopEscort(leader, startedAt));
    }
    finally
    {
        UO.Follow(0);
    }

    return null;
}

dynamic StopEscort(dynamic leader, dynamic startedAt)
{
    return (UO.GetDistance(leader) > 12) || (UO.GetHP("self") <= 30) || (Now() - startedAt >= 30000);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-9-бежать-к-точному-x-y-z--класс-сценария"></a>
#### 9. Бежать к точному X, Y, Z — класс сценария

**Параметры и ход выполнения:**

- Пять аргументов: X=1445, Y=1690, Z=0, допуск X/Y=0, бег. Возврат 1 означает принятие, а не уже выполненное прибытие. На месте задача выключится полностью. Для досрочной ручной остановки вызовите UO.Follow(0).

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var accepted = UO.Follow(1445, 1690, 0, 0, true);
        if (Truth(accepted == 0))
        {
            UO.Print("Coordinate task was not accepted");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-follow-10-к-точке-с-остановкой-по-своим-hp-параличу-или-времени--прямой-скрипт"></a>
#### 10. К точке с остановкой по своим HP, параличу или времени — прямой скрипт

**Параметры и ход выполнения:**

- При HP <=40%, параличе или после 30 секунд клиент прекращает текущий путь. Иначе задача завершится в пределах двух клеток X/Y от (1445,1690), строго на Z=0. Проверки продолжаются и при поиске пути, и в движении; это не разовая проверка перед стартом. target.* здесь не применяется.

```csharp
var checks = new List<object?>();
checks.Add(StopWhen("self.hppercent", "<=", 40));
checks.Add(StopWhen("self.paralyzed", "=", true));
checks.Add(StopWhen("elapsed", ">=", 30000));
UO.Follow(1445, 1690, 0, 2, true, checks.ToArray());

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

<a name="uo-follow-11-идти-к-точке-но-закончить-сопровождение-за-три-клетки-до-неё--функция-сценария"></a>
#### 11. Идти к точке, но закончить сопровождение за три клетки до неё — функция сценария

**Параметры и ход выполнения:**

- distance=0 в вызове задаёт точное прибытие, но условие distance<=3 прекращает задачу раньше, когда очередная проверка заметит такое расстояние. false означает ходьбу. Перепад Z>16 или 20000 мс тоже останавливают задачу. Направление не гарантирует проходимости; замените смещение на точку своего маршрута.

<a name="uo-follow-стандартная-скорость-движения"></a>
### Стандартная скорость движения

Минимальный интервал шага: пешком — ходьба 400 мс, бег 200 мс; верхом — ходьба 200 мс, бег 100 мс.

Это стандартные пределы клиента, а не автоматически определённые настройки вашего шарда. Серверные режимы скорости и полёт учитываются отдельно. Таймеры скрипта могут замедлить движение, но не уменьшить эти пределы.

Шаги, маршруты, Follow, управление мышью/клавишами и карта используют общую очередь персонажа. Замена маршрута, поворот или коррекция позиции сервером не отменяют оставшуюся паузу после запроса шага. После задержки нет ускоренной серии для компенсации пропущенных кадров. Ожидание подтверждения, препятствия и плохая связь могут замедлить движение.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var checks = new List<object?>();
    checks.Add(StopWhen("distance", "<=", 3));
    checks.Add(StopWhen("height", ">", 16));
    checks.Add(StopWhen("elapsed", ">=", 20000));
    var x = UO.GetX("self") + 10;
    var y = UO.GetY("self");
    var z = UO.GetZ("self");
    UO.Follow(x, y, z, 0, false, checks.ToArray());
    return null;
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

---

<a name="uo-getdir"></a>
## UO.GetDir

[Українська](UO-Topic-movement#uo-getdir) · [Русский](RU-UO-Topic-movement#uo-getdir) · [English](EN-UO-Topic-movement#uo-getdir) · [Deutsch](DE-UO-Topic-movement#uo-getdir) · [Français](FR-UO-Topic-movement#uo-getdir) · [Italiano](IT-UO-Topic-movement#uo-getdir) · [Español](ES-UO-Topic-movement#uo-getdir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getdir) · [日本語](JA-UO-Topic-movement#uo-getdir) · [한국어](KO-UO-Topic-movement#uo-getdir)

<a name="uo-getdir-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetDir();
int UO.GetDir(object? arg0);
```

Читает направление персонажа из модели клиента.

<a name="uo-getdir-параметры"></a>
### Параметры

- `id` — Необязательный объект только в указанных однопараметрических формах: serial числом/hex-строкой, "self", "lasttarget" или имя AddObject. Это не graphic/type. Без аргумента читается собственный персонаж. Перед чтением другого объекта проверяйте UO.Exists; неизвестное имя не открывает прицел.

<a name="uo-getdir-возвращает"></a>
### Возвращает

int — направление mobile без бита бега: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Для неизвестного mobile возвращается 0, которое также означает север.

<a name="uo-getdir-поведение"></a>
### Поведение

- Читаются уже полученные локальные данные. Запрос не открывает status и не заставляет сервер прислать обновление. После смерти, перехода карты или удаления объекта значения могут измениться между двумя вызовами.
- Это функции чтения: присваивание результата переменной сохраняет снимок. Оно не изменяет характеристику персонажа. Имена нечувствительны к регистру; используйте именно показанную форму с нужным числом аргументов.

<a name="uo-getdir-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getdir-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetDir();
UO.Print("GetDir: " + Convert.ToString(result));
```

<a name="uo-getdir-1-вывести-текущее-значение-своего-персонажа--прямой-скрипт"></a>
#### 1. Вывести текущее значение своего персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Вызов без аргументов относится к self. Направление персонажа сохраняется в value.
- Convert.ToString преобразует число для вывода и не меняет смысл результата.

```csharp
var value = UO.GetDir();
UO.Print("GetDir: " + Convert.ToString(value));
```

<a name="uo-getdir-2-использовать-значение-в-прикладной-проверке--функция-сценария"></a>
#### 2. Использовать значение в прикладной проверке — функция сценария

**Параметры и ход выполнения:**

- Значение читается один раз без аргументов. Направление персонажа используется в показанном расчёте или условии.
- Числовые пороги — пример условий скрипта, а не новые пределы клиента. Поле сохраняет серверные единицы и ограничения, описанные выше.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetDir();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getdir-3-прочитать-свойство-выбранного-объекта--класс-сценария"></a>
#### 3. Прочитать свойство выбранного объекта — класс сценария

**Параметры и ход выполнения:**

- Единственный аргумент выбирает объект lasttarget; его serial должен быть известен клиенту. Graphic/type сюда не передаётся.
- Данные другого объекта могут быть неизвестны даже при положительном Exists. Для координат предмета в сумке получается позиция контейнера, а не точка мира.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        if (Truth(UO.Exists("lasttarget")))
        {
            var targetValue = UO.GetDir("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(targetValue));
        }
        else
        {
            UO.Print("Target is not loaded");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getdirection"></a>
## UO.GetDirection

[Українська](UO-Topic-movement#uo-getdirection) · [Русский](RU-UO-Topic-movement#uo-getdirection) · [English](EN-UO-Topic-movement#uo-getdirection) · [Deutsch](DE-UO-Topic-movement#uo-getdirection) · [Français](FR-UO-Topic-movement#uo-getdirection) · [Italiano](IT-UO-Topic-movement#uo-getdirection) · [Español](ES-UO-Topic-movement#uo-getdirection) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getdirection) · [日本語](JA-UO-Topic-movement#uo-getdirection) · [한국어](KO-UO-Topic-movement#uo-getdirection)

<a name="uo-getdirection-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetDirection();
dynamic UO.GetDirection(object? arg0);
```

Читает направление персонажа из модели клиента.

<a name="uo-getdirection-параметры"></a>
### Параметры

- `ObjID` — Необязательный объект только в указанных однопараметрических формах: serial числом/hex-строкой, "self", "lasttarget" или имя AddObject. Это не graphic/type. Без аргумента читается собственный персонаж. Перед чтением другого объекта проверяйте UO.Exists; неизвестное имя не открывает прицел.

<a name="uo-getdirection-возвращает"></a>
### Возвращает

int — направление mobile без бита бега: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Для неизвестного mobile возвращается 0, которое также означает север.

<a name="uo-getdirection-поведение"></a>
### Поведение

- Читаются уже полученные локальные данные. Запрос не открывает status и не заставляет сервер прислать обновление. После смерти, перехода карты или удаления объекта значения могут измениться между двумя вызовами.
- Это функции чтения: присваивание результата переменной сохраняет снимок. Оно не изменяет характеристику персонажа. Имена нечувствительны к регистру; используйте именно показанную форму с нужным числом аргументов.

<a name="uo-getdirection-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getdirection-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetDirection();
UO.Print("GetDirection: " + Convert.ToString(result));
```

<a name="uo-getdirection-1-вывести-текущее-значение-своего-персонажа--прямой-скрипт"></a>
#### 1. Вывести текущее значение своего персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Вызов без аргументов относится к self. Направление персонажа сохраняется в value.
- Convert.ToString преобразует число для вывода и не меняет смысл результата.

```csharp
var value = UO.GetDirection();
UO.Print("GetDirection: " + Convert.ToString(value));
```

<a name="uo-getdirection-2-использовать-значение-в-прикладной-проверке--функция-сценария"></a>
#### 2. Использовать значение в прикладной проверке — функция сценария

**Параметры и ход выполнения:**

- Значение читается один раз без аргументов. Направление персонажа используется в показанном расчёте или условии.
- Числовые пороги — пример условий скрипта, а не новые пределы клиента. Поле сохраняет серверные единицы и ограничения, описанные выше.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetDirection();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getdirection-3-прочитать-свойство-выбранного-объекта--класс-сценария"></a>
#### 3. Прочитать свойство выбранного объекта — класс сценария

**Параметры и ход выполнения:**

- Единственный аргумент выбирает объект lasttarget; его serial должен быть известен клиенту. Graphic/type сюда не передаётся.
- Данные другого объекта могут быть неизвестны даже при положительном Exists. Для координат предмета в сумке получается позиция контейнера, а не точка мира.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        if (Truth(UO.Exists("lasttarget")))
        {
            var targetValue = UO.GetDirection("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(targetValue));
        }
        else
        {
            UO.Print("Target is not loaded");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getpatharray"></a>
## UO.GetPathArray

[Українська](UO-Topic-movement#uo-getpatharray) · [Русский](RU-UO-Topic-movement#uo-getpatharray) · [English](EN-UO-Topic-movement#uo-getpatharray) · [Deutsch](DE-UO-Topic-movement#uo-getpatharray) · [Français](FR-UO-Topic-movement#uo-getpatharray) · [Italiano](IT-UO-Topic-movement#uo-getpatharray) · [Español](ES-UO-Topic-movement#uo-getpatharray) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getpatharray) · [日本語](JA-UO-Topic-movement#uo-getpatharray) · [한국어](KO-UO-Topic-movement#uo-getpatharray)

<a name="uo-getpatharray-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetPathArray(object? arg0, object? arg1, object? arg2, object? arg3);
```

Возвращает путь от текущего положения персонажа к X/Y без выполнения движения.

<a name="uo-getpatharray-параметры"></a>
### Параметры

- `Xdst` — Мировая координата X назначения, 0..65535. Это не serial и не позиция внутри гампа.
- `x` — Мировая координата X назначения, 0..65535. Это не serial и не позиция внутри гампа.
- `Ydst` — Мировая координата Y назначения, 0..65535.
- `y` — Мировая координата Y назначения, 0..65535.
- `Optimized` — true разрешает диагональные переходы; false оставляет четыре прямых направления в этой совместимой форме. Это отличается от смысла Optimized у MoveXY.
- `Accuracy` — Допуск по X и Y в клетках: оба отклонения должны укладываться в него. Значение ограничивается диапазоном 0..20; 0 требует точных X/Y.

<a name="uo-getpatharray-возвращает"></a>
### Возвращает

Array из записей `[x,y,z]`, каждое поле — int. `[0]` внешнего массива — начальная точка; последняя запись находится в заданном допуске цели. Количество шагов равно ArrayLength(path)-1 только для непустого массива. Пустой массив `[]` означает, что полный допустимый путь не получен (недоступная цель/карта, ограничения или предел поиска). Если начальная точка уже подходит, возвращается одна запись и число шагов равно 0. Частичный путь не возвращается.

<a name="uo-getpatharray-поведение"></a>
### Поведение

- Команда только рассчитывает маршрут; она не запускает движение и не открывает двери. Для исполнения используйте NewMoveXY/MoveXYZ и проверяйте их собственный результат.
- Поиск обходит препятствия, считая соседние перемещения одинаковыми по стоимости; на неизменной карте ищется путь с наименьшим числом шагов. Проверяется реальная проходимость каждого ребра, включая высоту и ограничения диагоналей клиента.
- Не более 4096 раскрытых узлов и не более 4096 шагов. Лимит работы может дать пустой массив даже при наличии далёкого сложного пути; делите длинные маршруты на участки.
- В клиенте расчёт разбивается на порции до 32 узлов с проверкой бюджета около 1 мс между узлами. Отмена проверяется между порциями. Чтение карты остаётся на игровом потоке; это не обещание фиксированного времени отдельного чтения диска.
- Карта может измениться после проверки: персонажи перемещаются, двери закрываются, сервер исправляет положение. Полученный массив — план по доступным локальным данным, не подтверждение сервера.
- SetBadLocation исключает клетки, SetBadObject — зоны вокруг подходящих загруженных предметов мира. Используется снимок списков своего runtime на момент запроса; запреты другого запуска не наследуются. Начальная клетка не проверяется на возможность стоять: она задаётся вызывающим кодом. Нельзя использовать произвольный Z внутри стены как достоверную исходную позицию.
- Текущая карта, исходные X/Y/Z и целевой Z берутся у персонажа. Допуск Z=255. Дополнительных фильтров mobiles/statics и разрешения закрытых дверей в четырёхаргументной форме нет.

<a name="uo-getpatharray-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getpatharray-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetPathArray(UO.GetX() + 5, UO.GetY(), true, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getpatharray-1-узнать-число-шагов--прямой-скрипт"></a>
#### 1. Узнать число шагов — прямой скрипт

**Параметры и ход выполнения:**

- Xdst — пять клеток восточнее; Ydst прежний; Optimized=true; Accuracy=0.
- count включает начальную точку. Вычитание 1 выполняется только после проверки непустого массива.

```csharp
var path = UO.GetPathArray(UO.GetX() + 5, UO.GetY(), true, 0);
var count = ArrayLength(path);
if (Truth(count > 0))
{
    UO.Print("Steps: " + Convert.ToString(count - 1));
}
else
{
    UO.Print("Complete path is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpatharray-2-перебрать-координаты-маршрута--функция-сценария"></a>
#### 2. Перебрать координаты маршрута — функция сценария

**Параметры и ход выполнения:**

- Цель 1445/1690; Optimized=false исключает диагонали; Accuracy=1 разрешает ближайшую клетку в квадрате допуска.
- point[0]/[1]/[2] — X/Y/Z. Это не graphic, serial или тип поверхности.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var path = UO.GetPathArray(1445, 1690, false, 1);
    var i = 0;
    while (Truth(i < ArrayLength(path)))
    {
        var point = path[i];
        UO.Print(Convert.ToString(point[0]) + "," + Convert.ToString(point[1]) + "," + Convert.ToString(point[2]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpatharray-3-проверить-путь-перед-отдельной-командой-движения--класс-сценария"></a>
#### 3. Проверить путь перед отдельной командой движения — класс сценария

**Параметры и ход выполнения:**

- Первая команда только считает путь. Вторая заново проверяет/исполняет движение, callback=0, timeout=5000.
- Если нужно просто идти, предварительный GetPathArray не обязателен и добавляет работу.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var x = UO.GetX() + 3;
        var y = UO.GetY();
        var path = UO.GetPathArray(x, y, true, 0);
        if (Truth(ArrayLength(path) > 0))
        {
            var ok = UO.NewMoveXY(x, y, true, 0, false, 0, 5000);
            UO.Print("Movement result: " + Convert.ToString(ok));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getpatharray3d"></a>
## UO.GetPathArray3D

[Українська](UO-Topic-movement#uo-getpatharray3d) · [Русский](RU-UO-Topic-movement#uo-getpatharray3d) · [English](EN-UO-Topic-movement#uo-getpatharray3d) · [Deutsch](DE-UO-Topic-movement#uo-getpatharray3d) · [Français](FR-UO-Topic-movement#uo-getpatharray3d) · [Italiano](IT-UO-Topic-movement#uo-getpatharray3d) · [Español](ES-UO-Topic-movement#uo-getpatharray3d) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getpatharray3d) · [日本語](JA-UO-Topic-movement#uo-getpatharray3d) · [한국어](KO-UO-Topic-movement#uo-getpatharray3d)

<a name="uo-getpatharray3d-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
```

Рассчитывает массив полного пути между двумя точками мира с контролем высоты и дополнительными фильтрами.

<a name="uo-getpatharray3d-параметры"></a>
### Параметры

- `startX` — Исходный мировой X, 0..65535.
- `startY` — Исходный мировой Y, 0..65535.
- `startZ` — Исходная высота -128..127.
- `finishX` — Целевой мировой X, 0..65535.
- `finishY` — Целевой мировой Y, 0..65535.
- `finishZ` — Целевая высота -128..127.
- `map` — Номер текущей загруженной карты, например UO.WorldNum(). Другая карта даёт пустой массив, включая совпадающие X/Y/Z.
- `accuracyXY` — Допуск по X и Y в клетках: оба отклонения должны укладываться в него. Значение ограничивается диапазоном 0..20; 0 требует точных X/Y.
- `accuracyZ` — Допуск высоты: abs(фактическая Z - требуемая Z), ограничивается 0..255. Ноль требует точной высоты; 255 практически отключает ограничение Z.
- `run` — Обязательный совместимый флаг бега. Запрос ничего не двигает; в этой форме Optimized всегда true, поэтому run не меняет последовательность клеток или число шагов.
- `maxSteps` — Необязательный предел числа рёбер пути, без начальной точки. 0/отрицательное/отсутствие используют общий предел 4096. Здесь считаются клетки, в отличие от наблюдаемых изменений у NewMoveXY.
- `maxDistance` — Необязательный предел исходного расстояния max(abs(dx),abs(dy)) до цели. 0/отсутствие отключают его. Это не разрешённое отклонение при обходе и не длина найденного пути.
- `avoidMobiles` — true исключает X/Y загруженных персонажей, кроме self, по снимку в начале вызова; высота этого фильтра не учитывается. По умолчанию false. Обычная проверка проходимости клиента всё равно действует.
- `avoidStatics` — true исключает клетку с любой записью static, даже проходимой или на другой высоте. По умолчанию false. Это строгий фильтр, а не только запрет непроходимых стен.
- `allowDoors` — true допускает предварительный путь через клетку найденной двери, даже если закрытая дверь не пропускает обычную проверку. По умолчанию false. Дверь не открывается; доступ, Z и проходимость при исполнении надо проверять заново.
- `allowDiagonal` — true/отсутствие разрешает восемь направлений с проверкой углов; false — только четыре прямых направления.

<a name="uo-getpatharray3d-возвращает"></a>
### Возвращает

Array из записей `[x,y,z]`, каждое поле — int. `[0]` внешнего массива — начальная точка; последняя запись находится в заданном допуске цели. Количество шагов равно ArrayLength(path)-1 только для непустого массива. Пустой массив `[]` означает, что полный допустимый путь не получен (недоступная цель/карта, ограничения или предел поиска). Если начальная точка уже подходит, возвращается одна запись и число шагов равно 0. Частичный путь не возвращается.

<a name="uo-getpatharray3d-поведение"></a>
### Поведение

- Команда только рассчитывает маршрут; она не запускает движение и не открывает двери. Для исполнения используйте NewMoveXY/MoveXYZ и проверяйте их собственный результат.
- Поиск обходит препятствия, считая соседние перемещения одинаковыми по стоимости; на неизменной карте ищется путь с наименьшим числом шагов. Проверяется реальная проходимость каждого ребра, включая высоту и ограничения диагоналей клиента.
- Не более 4096 раскрытых узлов и не более 4096 шагов. Лимит работы может дать пустой массив даже при наличии далёкого сложного пути; делите длинные маршруты на участки.
- В клиенте расчёт разбивается на порции до 32 узлов с проверкой бюджета около 1 мс между узлами. Отмена проверяется между порциями. Чтение карты остаётся на игровом потоке; это не обещание фиксированного времени отдельного чтения диска.
- Карта может измениться после проверки: персонажи перемещаются, двери закрываются, сервер исправляет положение. Полученный массив — план по доступным локальным данным, не подтверждение сервера.
- SetBadLocation исключает клетки, SetBadObject — зоны вокруг подходящих загруженных предметов мира. Используется снимок списков своего runtime на момент запроса; запреты другого запуска не наследуются. Начальная клетка не проверяется на возможность стоять: она задаётся вызывающим кодом. Нельзя использовать произвольный Z внутри стены как достоверную исходную позицию.

<a name="uo-getpatharray3d-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getpatharray3d-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), UO.GetX() + 4, UO.GetY(), UO.GetZ(), UO.WorldNum(), 0, 0, false);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getpatharray3d-1-путь-на-той-же-высоте-с-точным-допуском--прямой-скрипт"></a>
#### 1. Путь на той же высоте с точным допуском — прямой скрипт

**Параметры и ход выполнения:**

- Первые три значения — исходные X/Y/Z; следующие три — назначение.
- map=WorldNum(), accuracyXY=0, accuracyZ=0 требуют точной позиции. run=false не запускает ходьбу.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var path = UO.GetPathArray3D(x, y, z, x + 4, y, z, UO.WorldNum(), 0, 0, false);
if (Truth(ArrayLength(path) > 0))
{
    UO.Print("Steps: " + Convert.ToString(ArrayLength(path) - 1));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpatharray3d-2-все-параметры-с-фильтрами--функция-сценария"></a>
#### 2. Все параметры с фильтрами — функция сценария

**Параметры и ход выполнения:**

- Цель 1445/1690/20; accuracyXY=1, accuracyZ=2; run=true остаётся флагом совместимости.
- maxSteps=80, maxDistance=30; avoidMobiles=true, avoidStatics=false, allowDoors=true, allowDiagonal=false. Массив может быть пустым.
- Разрешение дверей является предположением для планирования; гарантии открытия и прохождения нет.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 20, UO.WorldNum(), 1, 2, true, 80, 30, true, false, true, false);
    UO.Print("Points: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getpatharray3d-3-прочитать-последнюю-достигнутую-точку--класс-сценария"></a>
#### 3. Прочитать последнюю достигнутую точку — класс сценария

**Параметры и ход выполнения:**

- accuracyXY=2/accuracyZ=5 разрешают ближайшую подходящую точку; maxSteps=100.
- last — последняя запись плана, а не текущее положение персонажа. Команда не перемещает его.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 0, UO.WorldNum(), 2, 5, false, 100);
        var count = ArrayLength(path);
        if (Truth(count > 0))
        {
            var last = path[count - 1];
            UO.Print("X=" + Convert.ToString(last[0]) + " Y=" + Convert.ToString(last[1]) + " Z=" + Convert.ToString(last[2]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getrun"></a>
## UO.GetRun

[Українська](UO-Topic-movement#uo-getrun) · [Русский](RU-UO-Topic-movement#uo-getrun) · [English](EN-UO-Topic-movement#uo-getrun) · [Deutsch](DE-UO-Topic-movement#uo-getrun) · [Français](FR-UO-Topic-movement#uo-getrun) · [Italiano](IT-UO-Topic-movement#uo-getrun) · [Español](ES-UO-Topic-movement#uo-getrun) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getrun) · [日本語](JA-UO-Topic-movement#uo-getrun) · [한국어](KO-UO-Topic-movement#uo-getrun)

<a name="uo-getrun-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetRun();
int UO.GetRun(object? arg0);
```

Проверяет флаг бега в последнем известном направлении mobile.

<a name="uo-getrun-параметры"></a>
### Параметры

- `id` — Обязательный serial/ID конкретного объекта: int, hex-строка либо алиас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse или имя AddObject. Это не graphic/type. Неустановленное имя разрешается в 0; никакой новый target команда не открывает. У GetRun также есть форма GetRun() для self.
- `ObjID` — Обязательный serial/ID конкретного объекта: int, hex-строка либо алиас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse или имя AddObject. Это не graphic/type. Неустановленное имя разрешается в 0; никакой новый target команда не открывает. У GetRun также есть форма GetRun() для self.
- `MobID` — Обязательный serial/ID конкретного объекта: int, hex-строка либо алиас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse или имя AddObject. Это не graphic/type. Неустановленное имя разрешается в 0; никакой новый target команда не открывает. У GetRun также есть форма GetRun() для self.

<a name="uo-getrun-возвращает"></a>
### Возвращает

int 1 — загруженный mobile имеет признак Direction.Running. int 0 — признак отсутствует, объект не является mobile, неизвестен или удалён. Последний флаг бега может сохраниться после остановки. Это не активность маршрута, не скорость и не количество оставшихся шагов. Для движения self используйте также Moving().

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-getrun-поведение"></a>
### Поведение

- Читается локальная модель клиента; запросов серверу, ожидания и перемещения нет.
- Результат относится к моменту чтения. После UO.Wait или другого действия объект и его флаги могут измениться.
- Последний флаг бега может сохраниться после остановки. Это не активность маршрута, не скорость и не количество оставшихся шагов. Для движения self используйте также Moving().

<a name="uo-getrun-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getrun-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetRun("self");
UO.Print("GetRun: " + Convert.ToString(result));
```

<a name="uo-getrun-1-проверить-собственное-состояние--прямой-скрипт"></a>
#### 1. Проверить собственное состояние — прямой скрипт

**Параметры и ход выполнения:**

- Аргумент self явно выбирает своего персонажа. state — только 1/0.
- Последний флаг бега может сохраниться после остановки. Это не активность маршрута, не скорость и не количество оставшихся шагов. Для движения self используйте также Moving().

```csharp
var state = UO.GetRun("self");
var moving = UO.Moving();
UO.Print("Running flag: " + Convert.ToString(state));
UO.Print("Self movement active: " + Convert.ToString(moving));
```

<a name="uo-getrun-2-проверить-выбранного-mobile--функция-сценария"></a>
#### 2. Проверить выбранного mobile — функция сценария

**Параметры и ход выполнения:**

- IsNpc исключает предмет и неизвестный объект. target сохраняет один serial, а не живую ссылку на меняющийся lasttarget.
- Результат относится к полю Direction.Running. Данные обновляются только после получения соответствующего состояния клиентом.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetRun(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getrun-3-сравнить-состояние-до-и-после-паузы--класс-сценария"></a>
#### 3. Сравнить состояние до и после паузы — класс сценария

**Параметры и ход выполнения:**

- UO.Wait(500) — пауза в миллисекундах. После неё отдельно проверяется, что mobile ещё существует.
- Сравниваются два снимка. Промежуточные изменения могут быть пропущены, и это не непрерывная подписка на серверные события.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.GetRun(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.GetRun(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getrunmounttimer"></a>
## UO.GetRunMountTimer

[Українська](UO-Topic-movement#uo-getrunmounttimer) · [Русский](RU-UO-Topic-movement#uo-getrunmounttimer) · [English](EN-UO-Topic-movement#uo-getrunmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getrunmounttimer) · [Français](FR-UO-Topic-movement#uo-getrunmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getrunmounttimer) · [Español](ES-UO-Topic-movement#uo-getrunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getrunmounttimer) · [日本語](JA-UO-Topic-movement#uo-getrunmounttimer) · [한국어](KO-UO-Topic-movement#uo-getrunmounttimer)

<a name="uo-getrunmounttimer-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetRunMountTimer();
```

Показывает настроенный интервал одного шага бега верхом в миллисекундах. Полезна для проверки режима, оценки времени и сохранения настройки перед временным замедлением.

<a name="uo-getrunmounttimer-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-getrunmounttimer-возвращает"></a>
### Возвращает

int от 100 до 2000 включительно — настроенный интервал в миллисекундах. По умолчанию 100. Это число времени, не true/false, не ID и не количество пройденных клеток.

<a name="uo-getrunmounttimer-поведение"></a>
### Поведение

- Настройка относится к режиму бега верхом. Стандартное и минимально разрешённое значение — 100 мс; верхняя граница — 2000 мс. Остальные три режима имеют отдельные настройки.
- Это локальный интервал движения персонажа, а не ping, FPS, тайм-аут поиска пути или измеренная длительность серверного шага. Увеличение числа замедляет движение; уменьшение ниже стандартного интервала не ускоряет отправку пакетов.
- Команда сама не начинает движение, не садится на ездовое животное и не меняет режим ходьбы/бега. Режим выбирается при движении; заданный сервером режим скорости и полёт также учитываются клиентом.
- Настройка общая для движения этого клиента: её могут использовать ручное управление, маршрут карты и другие скрипты. Временно меняя её, сохраните прежнее значение и восстановите после операции; не меняйте один режим одновременно из нескольких процедур.
- Поворот и отклонённый шаг отличаются от обычного перемещения. Серверное подтверждение, задержки связи и препятствия могут увеличить фактическое время. Клиент не отправляет серию ускоренных шагов, чтобы догнать пропущенные кадры.

<a name="uo-getrunmounttimer-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getrunmounttimer-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetRunMountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getrunmounttimer-1-проверить-текущий-интервал--прямой-скрипт"></a>
#### 1. Проверить текущий интервал — прямой скрипт

**Параметры и ход выполнения:**

- UO.GetRunMountTimer() вызывается без аргументов. delayMs — интервал именно бега верхом; другие режимы здесь не измеряются.

```csharp
var delayMs = UO.GetRunMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="uo-getrunmounttimer-2-оценить-вклад-задержек-в-короткий-маршрут--функция-сценария"></a>
#### 2. Оценить вклад задержек в короткий маршрут — функция сценария

**Параметры и ход выполнения:**

- steps=5 — число шагов для оценки, а не параметр команды. Умножение даёт только вклад настроенных задержек; это не обещание времени прибытия и не тайм-аут маршрута.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var steps = 5;
    var delayMs = UO.GetRunMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="uo-getrunmounttimer-3-убрать-ранее-добавленное-замедление--класс-сценария"></a>
#### 3. Убрать ранее добавленное замедление — класс сценария

**Параметры и ход выполнения:**

- previous сравнивается с 100 мс. Устанавливается стандартный интервал, остальные три режима сохраняются. Персонаж никуда не движется от самого вызова.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var previous = UO.GetRunMountTimer();
        if (Truth(previous > 100))
        {
            UO.SetRunMountTimer(100);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getrununmounttimer"></a>
## UO.GetRunUnMountTimer

[Українська](UO-Topic-movement#uo-getrununmounttimer) · [Русский](RU-UO-Topic-movement#uo-getrununmounttimer) · [English](EN-UO-Topic-movement#uo-getrununmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getrununmounttimer) · [Français](FR-UO-Topic-movement#uo-getrununmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getrununmounttimer) · [Español](ES-UO-Topic-movement#uo-getrununmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getrununmounttimer) · [日本語](JA-UO-Topic-movement#uo-getrununmounttimer) · [한국어](KO-UO-Topic-movement#uo-getrununmounttimer)

<a name="uo-getrununmounttimer-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetRunUnMountTimer();
```

Показывает настроенный интервал одного шага бега пешком в миллисекундах. Полезна для проверки режима, оценки времени и сохранения настройки перед временным замедлением.

<a name="uo-getrununmounttimer-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-getrununmounttimer-возвращает"></a>
### Возвращает

int от 200 до 2000 включительно — настроенный интервал в миллисекундах. По умолчанию 200. Это число времени, не true/false, не ID и не количество пройденных клеток.

<a name="uo-getrununmounttimer-поведение"></a>
### Поведение

- Настройка относится к режиму бега пешком. Стандартное и минимально разрешённое значение — 200 мс; верхняя граница — 2000 мс. Остальные три режима имеют отдельные настройки.
- Это локальный интервал движения персонажа, а не ping, FPS, тайм-аут поиска пути или измеренная длительность серверного шага. Увеличение числа замедляет движение; уменьшение ниже стандартного интервала не ускоряет отправку пакетов.
- Команда сама не начинает движение, не садится на ездовое животное и не меняет режим ходьбы/бега. Режим выбирается при движении; заданный сервером режим скорости и полёт также учитываются клиентом.
- Настройка общая для движения этого клиента: её могут использовать ручное управление, маршрут карты и другие скрипты. Временно меняя её, сохраните прежнее значение и восстановите после операции; не меняйте один режим одновременно из нескольких процедур.
- Поворот и отклонённый шаг отличаются от обычного перемещения. Серверное подтверждение, задержки связи и препятствия могут увеличить фактическое время. Клиент не отправляет серию ускоренных шагов, чтобы догнать пропущенные кадры.

<a name="uo-getrununmounttimer-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getrununmounttimer-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetRunUnMountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getrununmounttimer-1-проверить-текущий-интервал--прямой-скрипт"></a>
#### 1. Проверить текущий интервал — прямой скрипт

**Параметры и ход выполнения:**

- UO.GetRunUnmountTimer() вызывается без аргументов. delayMs — интервал именно бега пешком; другие режимы здесь не измеряются.

```csharp
var delayMs = UO.GetRunUnMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="uo-getrununmounttimer-2-оценить-вклад-задержек-в-короткий-маршрут--функция-сценария"></a>
#### 2. Оценить вклад задержек в короткий маршрут — функция сценария

**Параметры и ход выполнения:**

- steps=5 — число шагов для оценки, а не параметр команды. Умножение даёт только вклад настроенных задержек; это не обещание времени прибытия и не тайм-аут маршрута.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var steps = 5;
    var delayMs = UO.GetRunUnMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="uo-getrununmounttimer-3-убрать-ранее-добавленное-замедление--класс-сценария"></a>
#### 3. Убрать ранее добавленное замедление — класс сценария

**Параметры и ход выполнения:**

- previous сравнивается с 200 мс. Устанавливается стандартный интервал, остальные три режима сохраняются. Персонаж никуда не движется от самого вызова.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var previous = UO.GetRunUnMountTimer();
        if (Truth(previous > 200))
        {
            UO.SetRunUnmountTimer(200);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getwalkmounttimer"></a>
## UO.GetWalkMountTimer

[Українська](UO-Topic-movement#uo-getwalkmounttimer) · [Русский](RU-UO-Topic-movement#uo-getwalkmounttimer) · [English](EN-UO-Topic-movement#uo-getwalkmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getwalkmounttimer) · [Français](FR-UO-Topic-movement#uo-getwalkmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getwalkmounttimer) · [Español](ES-UO-Topic-movement#uo-getwalkmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getwalkmounttimer) · [日本語](JA-UO-Topic-movement#uo-getwalkmounttimer) · [한국어](KO-UO-Topic-movement#uo-getwalkmounttimer)

<a name="uo-getwalkmounttimer-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetWalkMountTimer();
```

Показывает настроенный интервал одного шага ходьбы верхом в миллисекундах. Полезна для проверки режима, оценки времени и сохранения настройки перед временным замедлением.

<a name="uo-getwalkmounttimer-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-getwalkmounttimer-возвращает"></a>
### Возвращает

int от 200 до 2000 включительно — настроенный интервал в миллисекундах. По умолчанию 200. Это число времени, не true/false, не ID и не количество пройденных клеток.

<a name="uo-getwalkmounttimer-поведение"></a>
### Поведение

- Настройка относится к режиму ходьбы верхом. Стандартное и минимально разрешённое значение — 200 мс; верхняя граница — 2000 мс. Остальные три режима имеют отдельные настройки.
- Это локальный интервал движения персонажа, а не ping, FPS, тайм-аут поиска пути или измеренная длительность серверного шага. Увеличение числа замедляет движение; уменьшение ниже стандартного интервала не ускоряет отправку пакетов.
- Команда сама не начинает движение, не садится на ездовое животное и не меняет режим ходьбы/бега. Режим выбирается при движении; заданный сервером режим скорости и полёт также учитываются клиентом.
- Настройка общая для движения этого клиента: её могут использовать ручное управление, маршрут карты и другие скрипты. Временно меняя её, сохраните прежнее значение и восстановите после операции; не меняйте один режим одновременно из нескольких процедур.
- Поворот и отклонённый шаг отличаются от обычного перемещения. Серверное подтверждение, задержки связи и препятствия могут увеличить фактическое время. Клиент не отправляет серию ускоренных шагов, чтобы догнать пропущенные кадры.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

<a name="uo-getwalkmounttimer-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getwalkmounttimer-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetWalkMountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getwalkmounttimer-1-проверить-текущий-интервал--прямой-скрипт"></a>
#### 1. Проверить текущий интервал — прямой скрипт

**Параметры и ход выполнения:**

- UO.GetWalkMountTimer() вызывается без аргументов. delayMs — интервал именно ходьбы верхом; другие режимы здесь не измеряются.

```csharp
var delayMs = UO.GetWalkMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="uo-getwalkmounttimer-2-оценить-вклад-задержек-в-короткий-маршрут--функция-сценария"></a>
#### 2. Оценить вклад задержек в короткий маршрут — функция сценария

**Параметры и ход выполнения:**

- steps=5 — число шагов для оценки, а не параметр команды. Умножение даёт только вклад настроенных задержек; это не обещание времени прибытия и не тайм-аут маршрута.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var steps = 5;
    var delayMs = UO.GetWalkMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="uo-getwalkmounttimer-3-убрать-ранее-добавленное-замедление--класс-сценария"></a>
#### 3. Убрать ранее добавленное замедление — класс сценария

**Параметры и ход выполнения:**

- previous сравнивается с 200 мс. Устанавливается стандартный интервал, остальные три режима сохраняются. Персонаж никуда не движется от самого вызова.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var previous = UO.GetWalkMountTimer();
        if (Truth(previous > 200))
        {
            UO.SetWalkMountTimer(200);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getwalkunmounttimer"></a>
## UO.GetWalkUnmountTimer

[Українська](UO-Topic-movement#uo-getwalkunmounttimer) · [Русский](RU-UO-Topic-movement#uo-getwalkunmounttimer) · [English](EN-UO-Topic-movement#uo-getwalkunmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getwalkunmounttimer) · [Français](FR-UO-Topic-movement#uo-getwalkunmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getwalkunmounttimer) · [Español](ES-UO-Topic-movement#uo-getwalkunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getwalkunmounttimer) · [日本語](JA-UO-Topic-movement#uo-getwalkunmounttimer) · [한국어](KO-UO-Topic-movement#uo-getwalkunmounttimer)

<a name="uo-getwalkunmounttimer-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetWalkUnmountTimer();
```

Показывает настроенный интервал одного шага ходьбы пешком в миллисекундах. Полезна для проверки режима, оценки времени и сохранения настройки перед временным замедлением.

<a name="uo-getwalkunmounttimer-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-getwalkunmounttimer-возвращает"></a>
### Возвращает

int от 400 до 2000 включительно — настроенный интервал в миллисекундах. По умолчанию 400. Это число времени, не true/false, не ID и не количество пройденных клеток.

<a name="uo-getwalkunmounttimer-поведение"></a>
### Поведение

- Настройка относится к режиму ходьбы пешком. Стандартное и минимально разрешённое значение — 400 мс; верхняя граница — 2000 мс. Остальные три режима имеют отдельные настройки.
- Это локальный интервал движения персонажа, а не ping, FPS, тайм-аут поиска пути или измеренная длительность серверного шага. Увеличение числа замедляет движение; уменьшение ниже стандартного интервала не ускоряет отправку пакетов.
- Команда сама не начинает движение, не садится на ездовое животное и не меняет режим ходьбы/бега. Режим выбирается при движении; заданный сервером режим скорости и полёт также учитываются клиентом.
- Настройка общая для движения этого клиента: её могут использовать ручное управление, маршрут карты и другие скрипты. Временно меняя её, сохраните прежнее значение и восстановите после операции; не меняйте один режим одновременно из нескольких процедур.
- Поворот и отклонённый шаг отличаются от обычного перемещения. Серверное подтверждение, задержки связи и препятствия могут увеличить фактическое время. Клиент не отправляет серию ускоренных шагов, чтобы догнать пропущенные кадры.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

<a name="uo-getwalkunmounttimer-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getwalkunmounttimer-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetWalkUnmountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getwalkunmounttimer-1-проверить-текущий-интервал--прямой-скрипт"></a>
#### 1. Проверить текущий интервал — прямой скрипт

**Параметры и ход выполнения:**

- UO.GetWalkUnmountTimer() вызывается без аргументов. delayMs — интервал именно ходьбы пешком; другие режимы здесь не измеряются.

```csharp
var delayMs = UO.GetWalkUnmountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="uo-getwalkunmounttimer-2-оценить-вклад-задержек-в-короткий-маршрут--функция-сценария"></a>
#### 2. Оценить вклад задержек в короткий маршрут — функция сценария

**Параметры и ход выполнения:**

- steps=5 — число шагов для оценки, а не параметр команды. Умножение даёт только вклад настроенных задержек; это не обещание времени прибытия и не тайм-аут маршрута.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var steps = 5;
    var delayMs = UO.GetWalkUnmountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="uo-getwalkunmounttimer-3-убрать-ранее-добавленное-замедление--класс-сценария"></a>
#### 3. Убрать ранее добавленное замедление — класс сценария

**Параметры и ход выполнения:**

- previous сравнивается с 400 мс. Устанавливается стандартный интервал, остальные три режима сохраняются. Персонаж никуда не движется от самого вызова.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var previous = UO.GetWalkUnmountTimer();
        if (Truth(previous > 400))
        {
            UO.SetWalkUnmountTimer(400);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-ismoving"></a>
## UO.IsMoving

[Українська](UO-Topic-movement#uo-ismoving) · [Русский](RU-UO-Topic-movement#uo-ismoving) · [English](EN-UO-Topic-movement#uo-ismoving) · [Deutsch](DE-UO-Topic-movement#uo-ismoving) · [Français](FR-UO-Topic-movement#uo-ismoving) · [Italiano](IT-UO-Topic-movement#uo-ismoving) · [Español](ES-UO-Topic-movement#uo-ismoving) · [繁體中文](ZH-TW-UO-Topic-movement#uo-ismoving) · [日本語](JA-UO-Topic-movement#uo-ismoving) · [한국어](KO-UO-Topic-movement#uo-ismoving)

<a name="uo-ismoving-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.IsMoving();
```

Проверяет движение своего персонажа.

<a name="uo-ismoving-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-ismoving-возвращает"></a>
### Возвращает

int bool (1/0): 1 — активен автоматический Pathfinder либо в очереди персонажа ещё есть шаги; 0 — оба отсутствуют или персонаж не загружен. Это не подтверждение достижения цели и не количество шагов.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-ismoving-поведение"></a>
### Поведение

- Читаются уже полученные локальные данные. Запрос не открывает status и не заставляет сервер прислать обновление. После смерти, перехода карты или удаления объекта значения могут измениться между двумя вызовами.
- Это функции чтения: присваивание результата переменной сохраняет снимок. Оно не изменяет характеристику персонажа. Имена нечувствительны к регистру; используйте именно показанную форму с нужным числом аргументов.

<a name="uo-ismoving-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-ismoving-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.IsMoving();
UO.Print("IsMoving: " + Convert.ToString(result));
```

<a name="uo-ismoving-1-проверить-собственное-состояние--прямой-скрипт"></a>
#### 1. Проверить собственное состояние — прямой скрипт

**Параметры и ход выполнения:**

- Пустые скобки читают self. active — число 1 или 0; текст сообщения служит примером обработки ветвей.
- 1 — активен автоматический Pathfinder либо в очереди персонажа ещё есть шаги; 0 — оба отсутствуют или персонаж не загружен. Это не подтверждение достижения цели и не количество шагов.

```csharp
var active = UO.IsMoving();
if (Truth(active))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ismoving-2-проверка-с-учётом-наличия-персонажа--функция-сценария"></a>
#### 2. Проверка с учётом наличия персонажа — функция сценария

**Параметры и ход выполнения:**

- У команды нет аргумента объекта: даже после Exists(self) она читает только собственное состояние.
- Exists(self) проверяет загруженность игрока отдельно от запрашиваемого флага. Между проверками мир может измениться.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("self")))
    {
        var state = UO.IsMoving();
        UO.Print("State 1/0: " + Convert.ToString(state));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ismoving-3-заметить-изменение-состояния-без-бесконечного-ожидания--класс-сценария"></a>
#### 3. Заметить изменение состояния без бесконечного ожидания — класс сценария

**Параметры и ход выполнения:**

- Два вызова без аргументов читают self; UO.Wait(500) — пауза полсекунды.
- Сравниваются два снимка флага. Переходы между снимками могут быть пропущены; это не подписка на все серверные события.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.IsMoving();
        await Delay(500);
        var after = UO.IsMoving();
        if (Truth(before != after))
        {
            UO.Print("State changed from " + Convert.ToString(before) + " to " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isrunning"></a>
## UO.IsRunning

[Українська](UO-Topic-movement#uo-isrunning) · [Русский](RU-UO-Topic-movement#uo-isrunning) · [English](EN-UO-Topic-movement#uo-isrunning) · [Deutsch](DE-UO-Topic-movement#uo-isrunning) · [Français](FR-UO-Topic-movement#uo-isrunning) · [Italiano](IT-UO-Topic-movement#uo-isrunning) · [Español](ES-UO-Topic-movement#uo-isrunning) · [繁體中文](ZH-TW-UO-Topic-movement#uo-isrunning) · [日本語](JA-UO-Topic-movement#uo-isrunning) · [한국어](KO-UO-Topic-movement#uo-isrunning)

<a name="uo-isrunning-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.IsRunning(object? arg0);
```

Проверяет флаг бега в последнем известном направлении mobile.

<a name="uo-isrunning-параметры"></a>
### Параметры

- `id` — Обязательный serial/ID конкретного объекта: int, hex-строка либо алиас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse или имя AddObject. Это не graphic/type. Неустановленное имя разрешается в 0; никакой новый target команда не открывает. Аргумент обязателен; для себя передайте self.
- `ObjID` — Обязательный serial/ID конкретного объекта: int, hex-строка либо алиас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse или имя AddObject. Это не graphic/type. Неустановленное имя разрешается в 0; никакой новый target команда не открывает. Аргумент обязателен; для себя передайте self.
- `MobID` — Обязательный serial/ID конкретного объекта: int, hex-строка либо алиас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse или имя AddObject. Это не graphic/type. Неустановленное имя разрешается в 0; никакой новый target команда не открывает. Аргумент обязателен; для себя передайте self.

<a name="uo-isrunning-возвращает"></a>
### Возвращает

int 1 — загруженный mobile имеет признак Direction.Running. int 0 — признак отсутствует, объект не является mobile, неизвестен или удалён. Последний флаг бега может сохраниться после остановки. Это не активность маршрута, не скорость и не количество оставшихся шагов. Для движения self используйте также Moving().

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-isrunning-поведение"></a>
### Поведение

- Читается локальная модель клиента; запросов серверу, ожидания и перемещения нет.
- Результат относится к моменту чтения. После UO.Wait или другого действия объект и его флаги могут измениться.
- Последний флаг бега может сохраниться после остановки. Это не активность маршрута, не скорость и не количество оставшихся шагов. Для движения self используйте также Moving().

<a name="uo-isrunning-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-isrunning-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.IsRunning("self");
UO.Print("IsRunning: " + Convert.ToString(result));
```

<a name="uo-isrunning-1-проверить-собственное-состояние--прямой-скрипт"></a>
#### 1. Проверить собственное состояние — прямой скрипт

**Параметры и ход выполнения:**

- Аргумент self явно выбирает своего персонажа. state — только 1/0.
- Последний флаг бега может сохраниться после остановки. Это не активность маршрута, не скорость и не количество оставшихся шагов. Для движения self используйте также Moving().

```csharp
var state = UO.IsRunning("self");
var moving = UO.Moving();
UO.Print("Running flag: " + Convert.ToString(state));
UO.Print("Self movement active: " + Convert.ToString(moving));
```

<a name="uo-isrunning-2-проверить-выбранного-mobile--функция-сценария"></a>
#### 2. Проверить выбранного mobile — функция сценария

**Параметры и ход выполнения:**

- IsNpc исключает предмет и неизвестный объект. target сохраняет один serial, а не живую ссылку на меняющийся lasttarget.
- Результат относится к полю Direction.Running. Данные обновляются только после получения соответствующего состояния клиентом.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsRunning(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isrunning-3-сравнить-состояние-до-и-после-паузы--класс-сценария"></a>
#### 3. Сравнить состояние до и после паузы — класс сценария

**Параметры и ход выполнения:**

- UO.Wait(500) — пауза в миллисекундах. После неё отдельно проверяется, что mobile ещё существует.
- Сравниваются два снимка. Промежуточные изменения могут быть пропущены, и это не непрерывная подписка на серверные события.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.IsRunning(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsRunning(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-laststepquseddoor"></a>
## UO.LastStepQUsedDoor

[Українська](UO-Topic-movement#uo-laststepquseddoor) · [Русский](RU-UO-Topic-movement#uo-laststepquseddoor) · [English](EN-UO-Topic-movement#uo-laststepquseddoor) · [Deutsch](DE-UO-Topic-movement#uo-laststepquseddoor) · [Français](FR-UO-Topic-movement#uo-laststepquseddoor) · [Italiano](IT-UO-Topic-movement#uo-laststepquseddoor) · [Español](ES-UO-Topic-movement#uo-laststepquseddoor) · [繁體中文](ZH-TW-UO-Topic-movement#uo-laststepquseddoor) · [日本語](JA-UO-Topic-movement#uo-laststepquseddoor) · [한국어](KO-UO-Topic-movement#uo-laststepquseddoor)

<a name="uo-laststepquseddoor-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.LastStepQUsedDoor();
dynamic UO.LastStepQUsedDoor(object? arg0);
```

Читает либо вручную изменяет отметку попытки открытия двери последней командой StepQ.

<a name="uo-laststepquseddoor-параметры"></a>
### Параметры

- `value` — Необязательное целое. С аргументом сохраняется ровно это число; без аргумента выполняется чтение.

<a name="uo-laststepquseddoor-возвращает"></a>
### Возвращает

int — сохранённая отметка. Обычный StepQ сбрасывает её в 0 и при включённом moveOpenDoor записывает результат TryOpenDoorForStep: 1 при обнаруженной попытке, 0 иначе. Ручная форма допускает и другие числа. Это не serial двери и не подтверждение её открытия.

<a name="uo-laststepquseddoor-поведение"></a>
### Поведение

- Проверка не читает состояние двери с сервера. Резервный вызов OpenDoor не меняет нулевую отметку.
- При раннем отказе StepQ из-за соединения/выносливости сброс ещё не выполняется, поэтому может остаться предыдущее значение.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

<a name="uo-laststepquseddoor-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-laststepquseddoor-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.LastStepQUsedDoor();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-laststepquseddoor-1-прочитать-отметку--прямой-скрипт"></a>
#### 1. Прочитать отметку — прямой скрипт

**Параметры и ход выполнения:**

- Без аргументов читается сохранённое число.
- Не используйте его как ID для UseObject.

```csharp
UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
```

<a name="uo-laststepquseddoor-2-сбросить-перед-попыткой-шага--функция-сценария"></a>
#### 2. Сбросить перед попыткой шага — функция сценария

**Параметры и ход выполнения:**

- value=0 очищает прежнюю отметку. direction=2 — E; run=false.
- Результат StepQ и отметка двери имеют разные значения.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.LastStepQUsedDoor(0);
    var status = UO.StepQ(2, false);
    UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
    return null;
}
```

<a name="uo-laststepquseddoor-3-сохранить-и-восстановить-отметку--класс-сценария"></a>
#### 3. Сохранить и восстановить отметку — класс сценария

**Параметры и ход выполнения:**

- previous — сохранённое значение.
- Ручное восстановление не выполняет никаких действий с дверью.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var previous = UO.LastStepQUsedDoor();
        UO.LastStepQUsedDoor(0);
        UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
        UO.LastStepQUsedDoor(previous);
        return null;
    }
}
```

---

<a name="uo-move"></a>
## UO.Move

[Українська](UO-Topic-movement#uo-move) · [Русский](RU-UO-Topic-movement#uo-move) · [English](EN-UO-Topic-movement#uo-move) · [Deutsch](DE-UO-Topic-movement#uo-move) · [Français](FR-UO-Topic-movement#uo-move) · [Italiano](IT-UO-Topic-movement#uo-move) · [Español](ES-UO-Topic-movement#uo-move) · [繁體中文](ZH-TW-UO-Topic-movement#uo-move) · [日本語](JA-UO-Topic-movement#uo-move) · [한국어](KO-UO-Topic-movement#uo-move)

<a name="uo-move-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Move();
```

Читает, есть ли автоматический маршрут или ещё не завершённые шаги персонажа.

<a name="uo-move-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-move-возвращает"></a>
### Возвращает

int 1 — активен Pathfinder либо в очереди анимации персонажа остаются шаги; 0 — оба отсутствуют или персонаж не загружен. Это не число шагов, не результат достижения предыдущей цели и не признак удержания мыши.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-move-поведение"></a>
### Поведение

- Команда только читает состояние. При ненулевом результате обновляется совместимый таймер TicksAnim. Учитываются и шаги, запрошенные мышью/клавишами, пока они остаются в очереди.
- Для остановки автоматического маршрута используйте MoverStop. MoveOff управляет другими, клавишными шагами.

<a name="uo-move-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-move-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Move();
UO.Print("Move: " + Convert.ToString(result));
```

<a name="uo-move-1-показать-состояние--прямой-скрипт"></a>
#### 1. Показать состояние — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет.
- 0 не доказывает, что цель достигнута: маршрут мог быть отменён.

```csharp
UO.Print("Movement active or queued: " + Convert.ToString(UO.Move()));
```

<a name="uo-move-2-ограниченно-дождаться-остановки--функция-сценария"></a>
#### 2. Ограниченно дождаться остановки — функция сценария

**Параметры и ход выполнения:**

- 100 ожиданий по 50 мс задают приблизительный предел 5 секунд.
- Выполнение этой проверки само не запускает и не останавливает движение.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var attempts = 0;
    while (Truth(UO.Move()) && Truth(attempts < 100))
    {
        await Delay(50);
        attempts = attempts + 1;
    }

    UO.Print("Still moving: " + Convert.ToString(UO.Move()));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-move-3-остановить-активный-маршрут--класс-сценария"></a>
#### 3. Остановить активный маршрут — класс сценария

**Параметры и ход выполнения:**

- Move() проверяет активность, MoverStop() снимает маршрут.
- Уже отправленные пакеты могут ещё подтверждаться сервером.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        if (Truth(UO.Move()))
        {
            UO.MoverStop();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-moveoff"></a>
## UO.MoveOff

[Українська](UO-Topic-movement#uo-moveoff) · [Русский](RU-UO-Topic-movement#uo-moveoff) · [English](EN-UO-Topic-movement#uo-moveoff) · [Deutsch](DE-UO-Topic-movement#uo-moveoff) · [Français](FR-UO-Topic-movement#uo-moveoff) · [Italiano](IT-UO-Topic-movement#uo-moveoff) · [Español](ES-UO-Topic-movement#uo-moveoff) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moveoff) · [日本語](JA-UO-Topic-movement#uo-moveoff) · [한국어](KO-UO-Topic-movement#uo-moveoff)

<a name="uo-moveoff-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.MoveOff();
```

Запрещает совместимые клавишные шаги PMove.

<a name="uo-moveoff-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-moveoff-возвращает"></a>
### Возвращает

void — возвращаемого значения нет. Вызывайте отдельной строкой; это не true/false и не число шагов.

<a name="uo-moveoff-поведение"></a>
### Поведение

- Меняет флаг MoveEnabled в состоянии runtime. Это не универсальная блокировка персонажа: NewMoveXY, MoveXYZ, Step и мышь не управляются этим флагом.
- MoveOff не останавливает уже работающий Pathfinder; для него нужна MoverStop.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

<a name="uo-moveoff-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-moveoff-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.MoveOff");
UO.MoveOff();
```

<a name="uo-moveoff-1-изменить-разрешение-клавишных-шагов--прямой-скрипт"></a>
#### 1. Изменить разрешение клавишных шагов — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет.
- Изменяется флаг PMove, без возвращаемого значения.

```csharp
UO.MoveOff();
```

<a name="uo-moveoff-2-явно-разрешить-следующий-pmove--функция-сценария"></a>
#### 2. Явно разрешить следующий PMove — функция сценария

**Параметры и ход выполнения:**

- MoveOn включает клавишные шаги перед PMove; MoveOff выключает после его обычного завершения.
- Это последовательные команды; выключенный флаг не является аварийной остановкой всех процедур.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MoveOn();
    UO.PMove(UO.GetX() + 1, UO.GetY());
    UO.MoveOff();
    return null;
}
```

<a name="uo-moveoff-3-выключить-шаги-и-отдельно-снять-автоматический-маршрут--класс-сценария"></a>
#### 3. Выключить шаги и отдельно снять автоматический маршрут — класс сценария

**Параметры и ход выполнения:**

- Две команды управляют разными механизмами движения.
- Move() читает автоматический маршрут; не считайте его проверкой MoveEnabled.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        UO.MoveOff();
        UO.MoverStop();
        UO.Print(Convert.ToString(UO.Move()));
        return null;
    }
}
```

---

<a name="uo-moveon"></a>
## UO.MoveOn

[Українська](UO-Topic-movement#uo-moveon) · [Русский](RU-UO-Topic-movement#uo-moveon) · [English](EN-UO-Topic-movement#uo-moveon) · [Deutsch](DE-UO-Topic-movement#uo-moveon) · [Français](FR-UO-Topic-movement#uo-moveon) · [Italiano](IT-UO-Topic-movement#uo-moveon) · [Español](ES-UO-Topic-movement#uo-moveon) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moveon) · [日本語](JA-UO-Topic-movement#uo-moveon) · [한국어](KO-UO-Topic-movement#uo-moveon)

<a name="uo-moveon-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.MoveOn();
```

Разрешает совместимые клавишные шаги PMove.

<a name="uo-moveon-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-moveon-возвращает"></a>
### Возвращает

void — возвращаемого значения нет. Вызывайте отдельной строкой; это не true/false и не число шагов.

<a name="uo-moveon-поведение"></a>
### Поведение

- Меняет флаг MoveEnabled в состоянии runtime. Это не универсальная блокировка персонажа: NewMoveXY, MoveXYZ, Step и мышь не управляются этим флагом.
- MoveOff не останавливает уже работающий Pathfinder; для него нужна MoverStop.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

<a name="uo-moveon-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-moveon-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.MoveOn");
UO.MoveOn();
```

<a name="uo-moveon-1-изменить-разрешение-клавишных-шагов--прямой-скрипт"></a>
#### 1. Изменить разрешение клавишных шагов — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет.
- Изменяется флаг PMove, без возвращаемого значения.

```csharp
UO.MoveOn();
```

<a name="uo-moveon-2-явно-разрешить-следующий-pmove--функция-сценария"></a>
#### 2. Явно разрешить следующий PMove — функция сценария

**Параметры и ход выполнения:**

- MoveOn включает клавишные шаги перед PMove; MoveOff выключает после его обычного завершения.
- Это последовательные команды; выключенный флаг не является аварийной остановкой всех процедур.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MoveOn();
    UO.PMove(UO.GetX() + 1, UO.GetY());
    UO.MoveOff();
    return null;
}
```

<a name="uo-moveon-3-восстановить-клавишное-движение-перед-pmove--класс-сценария"></a>
#### 3. Восстановить клавишное движение перед PMove — класс сценария

**Параметры и ход выполнения:**

- MoveOn разрешает совместимые клавишные шаги PMove и не возвращает значение. Результат перемещения проверяется по координатам; MoveOn не управляет всеми способами движения.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        UO.MoveOn();
        int destinationX = UO.GetX() + 1;
        int destinationY = UO.GetY();
        UO.PMove(destinationX, destinationY);
        UO.Print($"Reached requested tile: {UO.GetX() == destinationX && UO.GetY() == destinationY}");
        return null;
    }
}
```

---

<a name="uo-movexy"></a>
## UO.MoveXY

[Українська](UO-Topic-movement#uo-movexy) · [Русский](RU-UO-Topic-movement#uo-movexy) · [English](EN-UO-Topic-movement#uo-movexy) · [Deutsch](DE-UO-Topic-movement#uo-movexy) · [Français](FR-UO-Topic-movement#uo-movexy) · [Italiano](IT-UO-Topic-movement#uo-movexy) · [Español](ES-UO-Topic-movement#uo-movexy) · [繁體中文](ZH-TW-UO-Topic-movement#uo-movexy) · [日本語](JA-UO-Topic-movement#uo-movexy) · [한국어](KO-UO-Topic-movement#uo-movexy)

<a name="uo-movexy-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.MoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Перемещает персонажа к X/Y с пятью обязательными параметрами и ожидает результат.

<a name="uo-movexy-параметры"></a>
### Параметры

- `Xdst` — Мировая координата X назначения, 0..65535. Это не serial и не позиция внутри гампа.
- `x` — Мировая координата X назначения, 0..65535. Это не serial и не позиция внутри гампа.
- `Ydst` — Мировая координата Y назначения, 0..65535.
- `y` — Мировая координата Y назначения, 0..65535.
- `Optimized` — true — обычный режим поиска и проверки пути вперёд; false — уменьшенная эвристика и проверка ближайшего шага. false не отключает обход препятствий.
- `Accuracy` — Допуск по X и Y в клетках: оба отклонения должны укладываться в него. Значение ограничивается диапазоном 0..20; 0 требует точных X/Y.
- `Running` — true/1 — запрос бега, false/0 — шаг. Серверные задержки движения сохраняются; это не множитель скорости.

<a name="uo-movexy-возвращает"></a>
### Возвращает

int 1 — в конце проверки персонаж находится в заданном допуске X/Y/Z, в том числе когда уже был там до вызова. int 0 — недопустимые координаты, отказ запуска, недостигнутая точка или сработавшее условие остановки. Это не число шагов и не serial; при аварийной отмене процедура прерывается вместо обычного возврата 0.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-movexy-поведение"></a>
### Поведение

- Полный маршрут A* строится до первого шага, короткими порциями между обновлениями клиента. При Optimized=true проверяются следующие 4 клетки пути; при false — ближайший шаг. Это проверка уже рассчитанного пути, а не дальность всего маршрута и не ползунки обхода при движении мышью.
- Отказ сервера DenyWalk или новое препятствие запрашивает перерасчёт от текущей позиции после завершения очереди шагов. Число повторов и частота перерасчёта ограничены; отсутствие пути может завершить движение с 0.
- Маршрут принадлежит запустившей его процедуре: её аварийная остановка отменяет оставшийся автоматический путь. Если другой запуск или пользователь уже заменил маршрут, отмена прежнего владельца новый маршрут не трогает. Уже отправленные шаги не отзываются.
- SetBadLocation и SetBadObject применяются как снимок запретов текущего runtime при запуске маршрута. Они сохраняются при его внутреннем перерасчёте. Изменение или очистка списков влияет на следующий маршрут, а не переписывает уже выполняющийся.
- После принятия запроса вызов ждёт на потоке скрипта. Первоначальный поиск и пересчёт выполняются на игровом потоке порциями: максимум 32 раскрытия узлов и мягкий бюджет около 1 мс за порцию. Одна сложная проверка клетки или чтение карты может превысить этот бюджет. Между порциями клиент продолжает обновления; полный лимит поиска остаётся 10000 узлов.
- timeout отсчитывается после принятия запроса и включает последующие порции поиска и пересчёта. stopOnStuck не считает работающий поиск застреванием персонажа; после завершения планирования отсутствие изменений позиции снова учитывается. Итоговый 1/0 проверяет фактические координаты, а не только готовность пути.
- Результат учитывает локальную позицию клиента; последующая серверная коррекция всё ещё возможна. Запуск конкурирующих команд движения из разных процедур меняет общий маршрут персонажа.
- Настройки moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost и moveBetweenTwoCorners влияют на исполнение. Явные avoidMobiles/openDoors заменяют соответствующие значения для этого вызова.
- Результат 0 не сообщает точную причину. Проверяйте координаты, соединение, выносливость и журнал; не повторяйте движение бесконечно без UO.Wait и лимита попыток.
- Целевой Z берётся при вызове, допуск Z=255. Для дополнительных ограничений используйте NewMoveXY; для выбора высоты — MoveXYZ.
- Основной bridge фиксирует номер запроса, экземпляры игрока/Pathfinder/карты и индекс карты. Новый запрос, смена контекста или окончательный отказ дают 0; проверка повторяется после чтения координат и последнего callback. Timeout, maxSteps и callback=0 останавливают только сохранённый запрос, не новый чужой маршрут. Временный Blocked при ещё активном восстановлении не теряет владение: ожидание продолжается. Для внешнего legacy-bridge без IApiMovementOwnershipBridge сохранён прежний совместимый механизм.
- Общий Pathfinder хранит до 8 временных запретов направленного перехода X/Y/Z на 2000 мс, только по отклонённому перемещению соответствующего активного запроса. Поворот, неизвестный sequence, ресинхронизация и старый/чужой запрос не создают такой запрет. Новый внешний запрос и потеря контекста карты/игрока очищают их. Поиск по загруженной геометрии пытается обойти переход; это не знание всех серверных препятствий. Без изменения X/Y/Z игрока разрешены до 8 внутренних перерасчётов с паузой не меньше 40 мс. Нет полного пути или исчерпан этот бюджет — маршрут заканчивается. Координатная задача затем завершается после обработки отправленных шагов; mobile-Follow может повторить попытку по своей задержке.

<a name="uo-movexy-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-movexy-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.MoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movexy-1-точная-точка-пешком--прямой-скрипт"></a>
#### 1. Точная точка пешком — прямой скрипт

**Параметры и ход выполнения:**

- Xdst — две клетки восточнее; Ydst не меняется.
- Optimized=true, Accuracy=0, Running=false. Вызов возвращает результат после завершения.

```csharp
var ok = UO.MoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false);
UO.Print(Convert.ToString(ok));
```

<a name="uo-movexy-2-подойти-к-объекту--функция-сценария"></a>
#### 2. Подойти к объекту — функция сценария

**Параметры и ход выполнения:**

- Xdst/Ydst читаются из выбранного объекта; он должен быть объектом мира, не предметом внутри контейнера.
- Accuracy=1 позволяет стать рядом; Running=true. Высота не ограничивается этим вызовом.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var ok = UO.MoveXY(UO.GetX("lasttarget"), UO.GetY("lasttarget"), true, 1, true);
        UO.Print("Approach result: " + Convert.ToString(ok));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-movexy-3-временно-задать-минимальную-выносливость--класс-сценария"></a>
#### 3. Временно задать минимальную выносливость — класс сценария

**Параметры и ход выполнения:**

- Цель 1445/1690 замените своей. Порог выносливости задаётся отдельной настройкой, не шестым параметром MoveXY.
- После нормального возврата исходное значение восстанавливается. При аварийном прерывании дальнейшие строки не выполняются.

<a name="uo-movexy-стандартная-скорость-движения"></a>
### Стандартная скорость движения

Минимальный интервал шага: пешком — ходьба 400 мс, бег 200 мс; верхом — ходьба 200 мс, бег 100 мс.

Это стандартные пределы клиента, а не автоматически определённые настройки вашего шарда. Серверные режимы скорости и полёт учитываются отдельно. Таймеры скрипта могут замедлить движение, но не уменьшить эти пределы.

Шаги, маршруты, Follow, управление мышью/клавишами и карта используют общую очередь персонажа. Замена маршрута, поворот или коррекция позиции сервером не отменяют оставшуюся паузу после запроса шага. После задержки нет ускоренной серии для компенсации пропущенных кадров. Ожидание подтверждения, препятствия и плохая связь могут замедлить движение.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var previous = UO.moveCheckStamina();
        UO.moveCheckStamina(15);
        var ok = UO.MoveXY(1445, 1690, true, 0, false);
        UO.moveCheckStamina(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

---

<a name="uo-movexyz"></a>
## UO.MoveXYZ

[Українська](UO-Topic-movement#uo-movexyz) · [Русский](RU-UO-Topic-movement#uo-movexyz) · [English](EN-UO-Topic-movement#uo-movexyz) · [Deutsch](DE-UO-Topic-movement#uo-movexyz) · [Français](FR-UO-Topic-movement#uo-movexyz) · [Italiano](IT-UO-Topic-movement#uo-movexyz) · [Español](ES-UO-Topic-movement#uo-movexyz) · [繁體中文](ZH-TW-UO-Topic-movement#uo-movexyz) · [日本語](JA-UO-Topic-movement#uo-movexyz) · [한국어](KO-UO-Topic-movement#uo-movexyz)

<a name="uo-movexyz-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.MoveXYZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.MoveXYZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.MoveXYZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.MoveXYZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
int UO.MoveXYZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
```

Перемещает персонажа к точке мира с отдельными допусками по горизонтали и высоте.

<a name="uo-movexyz-параметры"></a>
### Параметры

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
### Возвращает

int 1 — в конце проверки персонаж находится в заданном допуске X/Y/Z, в том числе когда уже был там до вызова. int 0 — недопустимые координаты, отказ запуска, недостигнутая точка или сработавшее условие остановки. Это не число шагов и не serial; при аварийной отмене процедура прерывается вместо обычного возврата 0.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-movexyz-поведение"></a>
### Поведение

- Как работает, шаг 1: проверяет координаты, настроенные условия соединения и выносливости. Если персонаж уже находится в пределах accuracyXY и accuracyZ, сразу возвращает 1 без нового маршрута.
- Шаг 2: строит маршрут на текущей карте с учётом высоты поверхности, препятствий и выбранных условий прохода. Режим Optimized здесь включён внутри команды; передавать такой параметр в MoveXYZ не нужно.
- Шаг 3: запускает ходьбу или бег по маршруту и ждёт результат в текущей процедуре. Строка после вызова выполняется после его завершения; интерфейс клиента продолжает работать.
- Шаг 4: при отказе шага или новом препятствии клиент может пересчитать маршрут от текущего положения. Попытки ограничены. При тайм-ауте или достижении лимита наблюдаемых перемещений за пределами цели движение останавливается с 0.
- Шаг 5: после окончания движения сравнивает фактические X/Y/Z клиента с целью. Требуются одновременно abs(X-x)<=accuracyXY, abs(Y-y)<=accuracyXY и abs(Z-z)<=accuracyZ. Например, для цели 1279/540/20 с допусками 1 и 2 подходят X=1278..1280, Y=539..541, Z=18..22.
- Минимальная форма содержит шесть аргументов: UO.MoveXYZ(1279,540,20,1,2,true). Дополнительные аргументы добавляются справа в порядке timeout, maxSteps, avoidMobiles, openDoors. Чтобы указать openDoors, нужно передать и предыдущие позиции; пустые места между запятыми не поддерживаются.
- Отличие от NewMoveXY: MoveXYZ получает целевую высоту третьим аргументом. У NewMoveXY третий аргумент — Optimized; передавать туда высоту нельзя. Callback у MoveXYZ в этом runtime отсутствует.
- Маршрут принадлежит запустившей его процедуре: её аварийная остановка отменяет оставшийся автоматический путь. Если другой запуск или пользователь уже заменил маршрут, отмена прежнего владельца новый маршрут не трогает. Уже отправленные шаги не отзываются.
- SetBadLocation и SetBadObject применяются как снимок запретов текущего runtime при запуске маршрута. Они сохраняются при его внутреннем перерасчёте. Изменение или очистка списков влияет на следующий маршрут, а не переписывает уже выполняющийся.
- После принятия запроса вызов ждёт на потоке скрипта. Первоначальный поиск и пересчёт выполняются на игровом потоке порциями: максимум 32 раскрытия узлов и мягкий бюджет около 1 мс за порцию. Одна сложная проверка клетки или чтение карты может превысить этот бюджет. Между порциями клиент продолжает обновления; полный лимит поиска остаётся 10000 узлов.
- timeout отсчитывается после принятия запроса и включает последующие порции поиска и пересчёта. stopOnStuck не считает работающий поиск застреванием персонажа; после завершения планирования отсутствие изменений позиции снова учитывается. Итоговый 1/0 проверяет фактические координаты, а не только готовность пути.
- Результат учитывает локальную позицию клиента; последующая серверная коррекция всё ещё возможна. Запуск конкурирующих команд движения из разных процедур меняет общий маршрут персонажа.
- Настройки moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost и moveBetweenTwoCorners влияют на исполнение. Явные avoidMobiles/openDoors заменяют соответствующие значения для этого вызова.
- Результат 0 не сообщает точную причину. Проверяйте координаты, соединение, выносливость и журнал; не повторяйте движение бесконечно без UO.Wait и лимита попыток.
- Основной bridge фиксирует номер запроса, экземпляры игрока/Pathfinder/карты и индекс карты. Новый запрос, смена контекста или окончательный отказ дают 0; проверка повторяется после чтения координат и последнего callback. Timeout, maxSteps и callback=0 останавливают только сохранённый запрос, не новый чужой маршрут. Временный Blocked при ещё активном восстановлении не теряет владение: ожидание продолжается. Для внешнего legacy-bridge без IApiMovementOwnershipBridge сохранён прежний совместимый механизм.
- Общий Pathfinder хранит до 8 временных запретов направленного перехода X/Y/Z на 2000 мс, только по отклонённому перемещению соответствующего активного запроса. Поворот, неизвестный sequence, ресинхронизация и старый/чужой запрос не создают такой запрет. Новый внешний запрос и потеря контекста карты/игрока очищают их. Поиск по загруженной геометрии пытается обойти переход; это не знание всех серверных препятствий. Без изменения X/Y/Z игрока разрешены до 8 внутренних перерасчётов с паузой не меньше 40 мс. Нет полного пути или исчерпан этот бюджет — маршрут заканчивается. Координатная задача затем завершается после обработки отправленных шагов; mobile-Follow может повторить попытку по своей задержке.

<a name="uo-movexyz-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-movexyz-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, false);
UO.Print("MoveXYZ: " + Convert.ToString(result));
```

<a name="uo-movexyz-1-соседняя-клетка-на-той-же-высоте--прямой-скрипт"></a>
#### 1. Соседняя клетка на той же высоте — прямой скрипт

**Параметры и ход выполнения:**

- x/y/z — целевая точка. accuracyXY=0 и accuracyZ=0 требуют точной позиции.
- running=false — ходьба. Если соседняя поверхность имеет другую высоту, результат может быть 0.

```csharp
var ok = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, false);
UO.Print(Convert.ToString(ok));
```

<a name="uo-movexyz-2-подойти-к-точке-на-нужной-высоте-и-проверить-результат--функция-сценария"></a>
#### 2. Подойти к точке на нужной высоте и проверить результат — функция сценария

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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
#### 3. Бег с лимитами и запретом открывать двери — класс сценария

**Параметры и ход выполнения:**

- x/y/z=1445/1690/0; accuracyXY=1, accuracyZ=3; running=true.
- timeout=5000, maxSteps=60 наблюдаемых перемещений, avoidMobiles=true и openDoors=false.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var ok = UO.MoveXYZ(1445, 1690, 0, 1, 3, true, 5000, 60, true, false);
        UO.Print("Result: " + Convert.ToString(ok));
        return null;
    }
}
```

<a name="uo-movexyz-4-готовая-функция-с-комментариями-внутри-скрипта--прямой-скрипт"></a>
#### 4. Готовая функция с комментариями внутри скрипта — прямой скрипт

**Параметры и ход выполнения:**

- Строки с # — комментарии C#: они сохраняются при копировании и не выполняются. Пример содержит обе необходимые части: функцию GoToPoint и запускаемую процедуру Main.
- Все шесть параметров GoToPoint передаются в MoveXYZ без изменения. Четыре дополнительных параметра заданы внутри функции: 8000 мс, 100 наблюдаемых изменений позиции, обход персонажей и открывание дверей.
- Для цели 1279/540/20 с допусками 1/2 подходят X=1278..1280, Y=539..541, Z=18..22. Точка на другой высоте за пределами 18..22 не считается достигнутой.
- Это обёртка над настоящей командой, а не вторая реализация поиска пути на скрипте. Она не вызывает лишний GetPathArray и не запускает бесконечные повторные попытки. При недостижении вызывающая процедура получает 0 и сама выбирает дальнейшее действие.

<a name="uo-movexyz-стандартная-скорость-движения"></a>
### Стандартная скорость движения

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

---

<a name="uo-moverstop"></a>
## UO.MoverStop

[Українська](UO-Topic-movement#uo-moverstop) · [Русский](RU-UO-Topic-movement#uo-moverstop) · [English](EN-UO-Topic-movement#uo-moverstop) · [Deutsch](DE-UO-Topic-movement#uo-moverstop) · [Français](FR-UO-Topic-movement#uo-moverstop) · [Italiano](IT-UO-Topic-movement#uo-moverstop) · [Español](ES-UO-Topic-movement#uo-moverstop) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moverstop) · [日本語](JA-UO-Topic-movement#uo-moverstop) · [한국어](KO-UO-Topic-movement#uo-moverstop)

<a name="uo-moverstop-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.MoverStop();
```

Останавливает автоматический маршрут Pathfinder.

<a name="uo-moverstop-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-moverstop-возвращает"></a>
### Возвращает

void — возвращаемого значения нет. Вызывайте отдельной строкой; это не true/false и не число шагов.

<a name="uo-moverstop-поведение"></a>
### Поведение

- Снимает локальное автоматическое движение. Уже отправленные шаги и серверные подтверждения не отзываются.
- Это не TerminateAll: выполнение остальных строк скрипта и других процедур продолжается.

<a name="uo-moverstop-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-moverstop-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.MoverStop");
UO.MoverStop();
```

<a name="uo-moverstop-1-снять-маршрут--прямой-скрипт"></a>
#### 1. Снять маршрут — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет.
- Команда не возвращает код успеха.

```csharp
UO.MoverStop();
```

<a name="uo-moverstop-2-остановить-только-при-активном-маршруте--функция-сценария"></a>
#### 2. Остановить только при активном маршруте — функция сценария

**Параметры и ход выполнения:**

- Move() читает автоматическое движение.
- Print — локальное сообщение скрипта; оно не является подтверждением сервера.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Move()))
    {
        UO.MoverStop();
        UO.Print("Route stopped");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-moverstop-3-прекратить-движение-и-проверить-позицию--класс-сценария"></a>
#### 3. Прекратить движение и проверить позицию — класс сценария

**Параметры и ход выполнения:**

- UO.Wait=100 мс даёт клиенту обработать очередные события.
- После остановки координаты читаются отдельно; задержка не гарантирует получение всех сетевых подтверждений.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        UO.MoverStop();
        await Delay(100);
        UO.Print(Convert.ToString(UO.GetX()) + "," + Convert.ToString(UO.GetY()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-moving"></a>
## UO.Moving

[Українська](UO-Topic-movement#uo-moving) · [Русский](RU-UO-Topic-movement#uo-moving) · [English](EN-UO-Topic-movement#uo-moving) · [Deutsch](DE-UO-Topic-movement#uo-moving) · [Français](FR-UO-Topic-movement#uo-moving) · [Italiano](IT-UO-Topic-movement#uo-moving) · [Español](ES-UO-Topic-movement#uo-moving) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moving) · [日本語](JA-UO-Topic-movement#uo-moving) · [한국어](KO-UO-Topic-movement#uo-moving)

<a name="uo-moving-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Moving();
```

Проверяет движение своего персонажа.

<a name="uo-moving-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-moving-возвращает"></a>
### Возвращает

int bool (1/0): 1 — активен автоматический Pathfinder либо в очереди персонажа ещё есть шаги; 0 — оба отсутствуют или персонаж не загружен. Это не подтверждение достижения цели и не количество шагов.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-moving-поведение"></a>
### Поведение

- Читаются уже полученные локальные данные. Запрос не открывает status и не заставляет сервер прислать обновление. После смерти, перехода карты или удаления объекта значения могут измениться между двумя вызовами.
- Это функции чтения: присваивание результата переменной сохраняет снимок. Оно не изменяет характеристику персонажа. Имена нечувствительны к регистру; используйте именно показанную форму с нужным числом аргументов.

<a name="uo-moving-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-moving-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Moving();
UO.Print("Moving: " + Convert.ToString(result));
```

<a name="uo-moving-1-проверить-собственное-состояние--прямой-скрипт"></a>
#### 1. Проверить собственное состояние — прямой скрипт

**Параметры и ход выполнения:**

- Пустые скобки читают self. active — число 1 или 0; текст сообщения служит примером обработки ветвей.
- 1 — активен автоматический Pathfinder либо в очереди персонажа ещё есть шаги; 0 — оба отсутствуют или персонаж не загружен. Это не подтверждение достижения цели и не количество шагов.

```csharp
var active = UO.Moving();
if (Truth(active))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-moving-2-проверка-с-учётом-наличия-персонажа--функция-сценария"></a>
#### 2. Проверка с учётом наличия персонажа — функция сценария

**Параметры и ход выполнения:**

- У команды нет аргумента объекта: даже после Exists(self) она читает только собственное состояние.
- Exists(self) проверяет загруженность игрока отдельно от запрашиваемого флага. Между проверками мир может измениться.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("self")))
    {
        var state = UO.Moving();
        UO.Print("State 1/0: " + Convert.ToString(state));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-moving-3-заметить-изменение-состояния-без-бесконечного-ожидания--класс-сценария"></a>
#### 3. Заметить изменение состояния без бесконечного ожидания — класс сценария

**Параметры и ход выполнения:**

- Два вызова без аргументов читают self; UO.Wait(500) — пауза полсекунды.
- Сравниваются два снимка флага. Переходы между снимками могут быть пропущены; это не подписка на все серверные события.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.Moving();
        await Delay(500);
        var after = UO.Moving();
        if (Truth(before != after))
        {
            UO.Print("State changed from " + Convert.ToString(before) + " to " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-newmovexy"></a>
## UO.NewMoveXY

[Українська](UO-Topic-movement#uo-newmovexy) · [Русский](RU-UO-Topic-movement#uo-newmovexy) · [English](EN-UO-Topic-movement#uo-newmovexy) · [Deutsch](DE-UO-Topic-movement#uo-newmovexy) · [Français](FR-UO-Topic-movement#uo-newmovexy) · [Italiano](IT-UO-Topic-movement#uo-newmovexy) · [Español](ES-UO-Topic-movement#uo-newmovexy) · [繁體中文](ZH-TW-UO-Topic-movement#uo-newmovexy) · [日本語](JA-UO-Topic-movement#uo-newmovexy) · [한국어](KO-UO-Topic-movement#uo-newmovexy)

<a name="uo-newmovexy-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
```

Перемещает персонажа к X/Y, ожидает окончание и проверяет достижение цели; поддерживает дополнительные ограничения и callback.

<a name="uo-newmovexy-параметры"></a>
### Параметры

- `Xdst` — Мировая координата X назначения, 0..65535. Это не serial и не позиция внутри гампа.
- `x` — Мировая координата X назначения, 0..65535. Это не serial и не позиция внутри гампа.
- `Ydst` — Мировая координата Y назначения, 0..65535.
- `y` — Мировая координата Y назначения, 0..65535.
- `Optimized` — true — обычный режим поиска и проверки пути вперёд; false — уменьшенная эвристика и проверка ближайшего шага. false не отключает обход препятствий.
- `Accuracy` — Допуск по X и Y в клетках: оба отклонения должны укладываться в него. Значение ограничивается диапазоном 0..20; 0 требует точных X/Y.
- `Running` — true/1 — запрос бега, false/0 — шаг. Серверные задержки движения сохраняются; это не множитель скорости.
- `timeout` — Необязательный предел ожидания в миллисекундах; отсутствующий аргумент, 0 и отрицательное значение означают отсутствие этого дополнительного предела.
- `maxSteps` — Необязательный предел замеченных изменений позиции, не сетевых пакетов. 0/отрицательное/отсутствие — без этого лимита. Между опросами может пройти несколько шагов, поэтому это не точный счётчик клеток.
- `maxDistance` — Необязательный предел исходного расстояния max(abs(dx),abs(dy)) до цели. 0/отсутствие отключают его. Это не разрешённое отклонение при обходе и не длина найденного пути.
- `AccuracyZ` — Допуск высоты: abs(фактическая Z - требуемая Z), ограничивается 0..255. Ноль требует точной высоты; 255 практически отключает ограничение Z. Для NewMoveXY целевой Z равен Z персонажа при вызове; по умолчанию допуск 255.
- `avoidMobiles` — Необязательный флаг: true запрещает проход сквозь учитываемых персонажей; false разрешает попытку. Без аргумента используется moveThroughNPC. Сервер всё равно может запретить проход.
- `openDoors` — Необязательный флаг открывания дверей по пути. Без аргумента используется moveOpenDoor; true не предоставляет доступ к запертым дверям.
- `stopOnStuck` — true завершает движение с 0, если после планирования примерно 1000 мс не менялись X/Y/Z. Активные порции поиска и пересчёта сбрасывают этот таймер; отдельный timeout продолжает действовать. По умолчанию false.

<a name="uo-newmovexy-возвращает"></a>
### Возвращает

int 1 — в конце проверки персонаж находится в заданном допуске X/Y/Z, в том числе когда уже был там до вызова. int 0 — недопустимые координаты, отказ запуска, недостигнутая точка или сработавшее условие остановки. Это не число шагов и не serial; при аварийной отмене процедура прерывается вместо обычного возврата 0.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-newmovexy-поведение"></a>
### Поведение

- Полный маршрут A* строится до первого шага, короткими порциями между обновлениями клиента. При Optimized=true проверяются следующие 4 клетки пути; при false — ближайший шаг. Это проверка уже рассчитанного пути, а не дальность всего маршрута и не ползунки обхода при движении мышью.
- Отказ сервера DenyWalk или новое препятствие запрашивает перерасчёт от текущей позиции после завершения очереди шагов. Число повторов и частота перерасчёта ограничены; отсутствие пути может завершить движение с 0.
- Маршрут принадлежит запустившей его процедуре: её аварийная остановка отменяет оставшийся автоматический путь. Если другой запуск или пользователь уже заменил маршрут, отмена прежнего владельца новый маршрут не трогает. Уже отправленные шаги не отзываются.
- SetBadLocation и SetBadObject применяются как снимок запретов текущего runtime при запуске маршрута. Они сохраняются при его внутреннем перерасчёте. Изменение или очистка списков влияет на следующий маршрут, а не переписывает уже выполняющийся.
- После принятия запроса вызов ждёт на потоке скрипта. Первоначальный поиск и пересчёт выполняются на игровом потоке порциями: максимум 32 раскрытия узлов и мягкий бюджет около 1 мс за порцию. Одна сложная проверка клетки или чтение карты может превысить этот бюджет. Между порциями клиент продолжает обновления; полный лимит поиска остаётся 10000 узлов.
- timeout отсчитывается после принятия запроса и включает последующие порции поиска и пересчёта. stopOnStuck не считает работающий поиск застреванием персонажа; после завершения планирования отсутствие изменений позиции снова учитывается. Итоговый 1/0 проверяет фактические координаты, а не только готовность пути.
- Результат учитывает локальную позицию клиента; последующая серверная коррекция всё ещё возможна. Запуск конкурирующих команд движения из разных процедур меняет общий маршрут персонажа.
- Настройки moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost и moveBetweenTwoCorners влияют на исполнение. Явные avoidMobiles/openDoors заменяют соответствующие значения для этого вызова.
- Результат 0 не сообщает точную причину. Проверяйте координаты, соединение, выносливость и журнал; не повторяйте движение бесконечно без UO.Wait и лимита попыток.
- Основной bridge фиксирует номер запроса, экземпляры игрока/Pathfinder/карты и индекс карты. Новый запрос, смена контекста или окончательный отказ дают 0; проверка повторяется после чтения координат и последнего callback. Timeout, maxSteps и callback=0 останавливают только сохранённый запрос, не новый чужой маршрут. Временный Blocked при ещё активном восстановлении не теряет владение: ожидание продолжается. Для внешнего legacy-bridge без IApiMovementOwnershipBridge сохранён прежний совместимый механизм.
- Общий Pathfinder хранит до 8 временных запретов направленного перехода X/Y/Z на 2000 мс, только по отклонённому перемещению соответствующего активного запроса. Поворот, неизвестный sequence, ресинхронизация и старый/чужой запрос не создают такой запрет. Новый внешний запрос и потеря контекста карты/игрока очищают их. Поиск по загруженной геометрии пытается обойти переход; это не знание всех серверных препятствий. Без изменения X/Y/Z игрока разрешены до 8 внутренних перерасчётов с паузой не меньше 40 мс. Нет полного пути или исчерпан этот бюджет — маршрут заканчивается. Координатная задача затем завершается после обработки отправленных шагов; mobile-Follow может повторить попытку по своей задержке.

Callback шага в C# явно регистрируется через RegisterStepCallback(name, Func<int,int,int,bool>) либо Func<int,int,int,int>. Координаты x/y/z передаются как int; false/0 останавливает маршрут, true/ненулевое число продолжает. Регистрация действует в текущем выполнении и освобождается вместе с ним.

<a name="uo-newmovexy-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-newmovexy-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.NewMoveXY((UO.GetX() + 3), UO.GetY(), true, 0, false);
UO.Print("NewMoveXY: " + Convert.ToString(result));
```

<a name="uo-newmovexy-1-дойти-до-соседней-точки-и-проверить-результат--прямой-скрипт"></a>
#### 1. Дойти до соседней точки и проверить результат — прямой скрипт

**Параметры и ход выполнения:**

- x/y — мировая цель; Optimized=true, Accuracy=0 требуют точных X/Y, Running=false задаёт ходьбу.
- ok — int 1 или 0, а не количество пройденных клеток. Цель должна быть доступна на текущей карте.

```csharp
var x = UO.GetX() + 3;
var y = UO.GetY();
var ok = UO.NewMoveXY(x, y, true, 0, false);
if (Truth(ok))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-newmovexy-2-бег-с-пределом-времени-и-расстояния--функция-сценария"></a>
#### 2. Бег с пределом времени и расстояния — функция сценария

**Параметры и ход выполнения:**

- 1445/1690 — пример цели; Accuracy=1 разрешает остановку рядом. Running=true. StepCallback=0 отключает callback.
- timeout=5000 мс; maxSteps=100 наблюдаемых перемещений; maxDistance=30 проверяется от исходной точки.
- AccuracyZ=255 не требует этажа; avoidMobiles=true, openDoors=true, stopOnStuck=true включают эти условия.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.NewMoveXY(1445, 1690, true, 1, true, 0, 5000, 100, 30, 255, true, true, true);
    UO.Print("Move result: " + Convert.ToString(ok));
    return null;
}
```

<a name="uo-newmovexy-3-проверять-выносливость-в-callback--класс-сценария"></a>
#### 3. Проверять выносливость в callback — класс сценария

**Параметры и ход выполнения:**

- StepCallback="AfterStep" получает три координаты. Регистрация RegisterStepCallback связывает имя с bool-делегатом. При Stamina <= 10 он возвращает false и прекращает движение; true продолжает маршрут.
- timeout=5000 мс ограничивает ожидание. Callback вызывается после замеченного изменения, а не гарантированно на каждый сетевой шаг; не выполняйте в нём долгое ожидание или новый маршрут.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var stepRegistration = RegisterStepCallback("AfterStep", AfterStep);
        var ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), true, 0, false, "AfterStep", 5000);
        UO.Print("Move result: " + Convert.ToString(ok));
        return null;
    }

    bool AfterStep(int x, int y, int z)
    {
        UO.Print("Position: " + Convert.ToString(x) + "," + Convert.ToString(y) + "," + Convert.ToString(z));
        return UO.Stamina() > 10;
    }

    private IDisposable RegisterStepCallback(string name, Func<int, int, int, bool> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterStepCallback(name, handler);
    private IDisposable RegisterStepCallback(string name, Func<int, int, int, int> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterStepCallback(name, handler);
}
```

<a name="uo-newmovexy-4-gotopoint-полный-код-вспомогательной-функции-и-main--прямой-скрипт"></a>
#### 4. GoToPoint: полный код вспомогательной функции и Main — прямой скрипт

**Параметры и ход выполнения:**

- GoToPoint — вспомогательная функция только этого примера. Её четыре параметра x/y/accuracy/running описаны над объявление функции; полное тело функции находится в том же копируемом блоке.
- Main вычисляет цель и вызывает GoToPoint. Она добавляет optimized=true, callback=0, timeout=8000 и maxSteps=100, вызывает NewMoveXY один раз и передаёт возвращённый int обратно в Main.
- NewMoveXY является встроенной командой клиента. Её поиск A*, проверка проходимости и обработка серверных шагов реализованы в клиенте, а не в дополнительных скрытых процедурах этого скрипта.
- В этом примере callback отключён. Если в другом примере задаётся имя callback или вызывается дополнительная функция скрипта, её определение также должно быть приведено целиком.
- В C# проверяйте if (reached != 0); числовой результат 0 означает неуспех. Прямое сравнение int с bool недопустимо. Аварийная отмена прерывает исполнение и не обязана возвращать false.

```csharp
var x = UO.GetX() + 3;
var y = UO.GetY();
var reached = GoToPoint(x, y, 0, true);
if (Truth(Truth(reached) == true))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

dynamic GoToPoint(dynamic x, dynamic y, dynamic accuracy, dynamic running)
{
    dynamic optimized = true;
    var callback = 0;
    var timeout = 8000;
    var maxSteps = 100;
    var reached = UO.NewMoveXY(x, y, optimized, accuracy, running, callback, timeout, maxSteps);
    return reached;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

---

<a name="uo-opendoor"></a>
## UO.OpenDoor

[Українська](UO-Topic-movement#uo-opendoor) · [Русский](RU-UO-Topic-movement#uo-opendoor) · [English](EN-UO-Topic-movement#uo-opendoor) · [Deutsch](DE-UO-Topic-movement#uo-opendoor) · [Français](FR-UO-Topic-movement#uo-opendoor) · [Italiano](IT-UO-Topic-movement#uo-opendoor) · [Español](ES-UO-Topic-movement#uo-opendoor) · [繁體中文](ZH-TW-UO-Topic-movement#uo-opendoor) · [日本語](JA-UO-Topic-movement#uo-opendoor) · [한국어](KO-UO-Topic-movement#uo-opendoor)

<a name="uo-opendoor-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.OpenDoor();
```

Запрашивает открывание двери перед персонажем.

<a name="uo-opendoor-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-opendoor-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-opendoor-поведение"></a>
### Поведение

- OpenDoor вызывает GameActions.OpenDoor через Invoke. Serial двери не принимается; поиск и правила открытия принадлежат GameActions/серверу.
- В примерах UO.Wait задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

<a name="uo-opendoor-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-opendoor-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.OpenDoor");
UO.OpenDoor();
```

<a name="uo-opendoor-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Запрашивает открывание двери перед персонажем.

```csharp
UO.OpenDoor();
```

<a name="uo-opendoor-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- OpenDoor вызывает GameActions.OpenDoor через Invoke. Serial двери не принимается; поиск и правила открытия принадлежат GameActions/серверу.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsOnline()))
    {
        UO.OpenDoor();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-opendoor-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- В примерах UO.Wait задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        UO.OpenDoor();
        UO.Wait(250);
        UO.Print("Door request sent");
        return null;
    }
}
```

---

<a name="uo-pmove"></a>
## UO.PMove

[Українська](UO-Topic-movement#uo-pmove) · [Русский](RU-UO-Topic-movement#uo-pmove) · [English](EN-UO-Topic-movement#uo-pmove) · [Deutsch](DE-UO-Topic-movement#uo-pmove) · [Français](FR-UO-Topic-movement#uo-pmove) · [Italiano](IT-UO-Topic-movement#uo-pmove) · [Español](ES-UO-Topic-movement#uo-pmove) · [繁體中文](ZH-TW-UO-Topic-movement#uo-pmove) · [日本語](JA-UO-Topic-movement#uo-pmove) · [한국어](KO-UO-Topic-movement#uo-pmove)

<a name="uo-pmove-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.PMove(object? arg0, object? arg1);
void UO.PMove(object? arg0, object? arg1, object? arg2);
```

Совместимая команда движения к X/Y через отдельные клавишные шаги с пределом 30 секунд.

<a name="uo-pmove-параметры"></a>
### Параметры

- `targetX` — Целевой мировой X.
- `x` — Целевой мировой X.
- `targetY` — Целевой мировой Y.
- `y` — Целевой мировой Y.
- `z` — Третий совместимый аргумент принимается, но игнорируется. Для контроля высоты используйте MoveXYZ.

<a name="uo-pmove-возвращает"></a>
### Возвращает

void — возвращаемого значения нет. Вызывайте отдельной строкой; это не true/false и не число шагов.

<a name="uo-pmove-поведение"></a>
### Поведение

- Это простое движение в сторону цели с паузой 75 мс между попытками, без полноценного поиска обхода. Для новых сценариев с препятствиями используйте NewMoveXY.
- Если за 30 секунд точные X/Y не достигнуты, выводится сообщение. Из результата void нельзя получить успех; сравнивайте координаты.
- MoveOff запрещает клавишные шаги этой команды, MoveOn снова разрешает. PMove при выключенном движении всё равно может ждать до предела.

<a name="uo-pmove-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-pmove-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.PMove");
UO.PMove((UO.GetX() + 1), UO.GetY());
```

<a name="uo-pmove-1-пройти-соседнюю-клетку--прямой-скрипт"></a>
#### 1. Пройти соседнюю клетку — прямой скрипт

**Параметры и ход выполнения:**

- x/y задают назначение. MoveOn разрешает клавишные шаги.
- PMove не возвращает число: позиция читается отдельно.

```csharp
var x = UO.GetX() + 1;
var y = UO.GetY();
UO.MoveOn();
UO.PMove(x, y);
UO.Print("X=" + Convert.ToString(UO.GetX()));
```

<a name="uo-pmove-2-проверить-результат-по-координатам--функция-сценария"></a>
#### 2. Проверить результат по координатам — функция сценария

**Параметры и ход выполнения:**

- 1445/1690 замените своей доступной точкой.
- Проверка сравнивает обе координаты; Unit не подходит для if UO.PMove(...).

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 1445;
    var y = 1690;
    UO.PMove(x, y);
    if (Truth(UO.GetX() == x) && Truth(UO.GetY() == y))
    {
        UO.Print("Exact XY reached");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-pmove-3-совместимая-форма-с-третьим-аргументом--класс-сценария"></a>
#### 3. Совместимая форма с третьим аргументом — класс сценария

**Параметры и ход выполнения:**

- X/Y совпадают с текущими, поэтому идти не требуется.
- z=20 игнорируется и не поднимает на верхний этаж. Для этого нужен MoveXYZ с реальной точкой лестницы.

<a name="uo-pmove-стандартная-скорость-движения"></a>
### Стандартная скорость движения

Минимальный интервал шага: пешком — ходьба 400 мс, бег 200 мс; верхом — ходьба 200 мс, бег 100 мс.

Это стандартные пределы клиента, а не автоматически определённые настройки вашего шарда. Серверные режимы скорости и полёт учитываются отдельно. Таймеры скрипта могут замедлить движение, но не уменьшить эти пределы.

Шаги, маршруты, Follow, управление мышью/клавишами и карта используют общую очередь персонажа. Замена маршрута, поворот или коррекция позиции сервером не отменяют оставшуюся паузу после запроса шага. После задержки нет ускоренной серии для компенсации пропущенных кадров. Ожидание подтверждения, препятствия и плохая связь могут замедлить движение.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        UO.PMove(UO.GetX(), UO.GetY(), 20);
        UO.Print("Actual Z=" + Convert.ToString(UO.GetZ()));
        return null;
    }
}
```

---

<a name="uo-predicteddirection"></a>
## UO.PredictedDirection

[Українська](UO-Topic-movement#uo-predicteddirection) · [Русский](RU-UO-Topic-movement#uo-predicteddirection) · [English](EN-UO-Topic-movement#uo-predicteddirection) · [Deutsch](DE-UO-Topic-movement#uo-predicteddirection) · [Français](FR-UO-Topic-movement#uo-predicteddirection) · [Italiano](IT-UO-Topic-movement#uo-predicteddirection) · [Español](ES-UO-Topic-movement#uo-predicteddirection) · [繁體中文](ZH-TW-UO-Topic-movement#uo-predicteddirection) · [日本語](JA-UO-Topic-movement#uo-predicteddirection) · [한국어](KO-UO-Topic-movement#uo-predicteddirection)

<a name="uo-predicteddirection-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.PredictedDirection();
```

Читает прогнозируемую сторону направления после уже поставленных в очередь шагов персонажа.

<a name="uo-predicteddirection-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-predicteddirection-возвращает"></a>
### Возвращает

int направления 0..7, без бита бега. 0 — север либо отсутствие персонажа.

<a name="uo-predicteddirection-поведение"></a>
### Поведение

- Только показанная в синтаксисе функция UO без аргументов. Нет параметров target, serial, type, цели, дистанции или timeout. Число не bool, ID или запись tile: 1 не означает достижение цели.
- GetEndPosition читает X/Y/Z/направление последнего уже добавленного Mobile.Step. При пустой очереди читает текущее положение/направление персонажа. Это чтение O(1): шаг не извлекается, движение и пакет не отправляются, маршрут не рассчитывается, достижения команда не ждёт.
- Направления мира: 0 север, 1 северо-восток, 2 восток, 3 юго-восток, 4 юг, 5 юго-запад, 6 запад, 7 северо-запад. Экран изометрический. Direction.Mask убирает флаг бега; скорость не возвращается.
- Это локальный прогноз, не подтверждённое прибытие. Новые/завершённые шаги, отказ сервера, очистка очереди или телепорт могут его изменить. Отдельные вызовы компонентов не атомарны; совпадение X не доказывает совпадение Y/Z или подтверждение сервера.
- Invoke выполняет чтение на игровом потоке; с рабочего потока ожидается обработка запроса менеджером. Отмена скрипта прерывает ожидание. Паузы и дополнительные сетевые запросы не добавляются.
- Внешние реализации IApiBridge без IPredictedMovementBridge сохраняют запасное чтение текущих координат/направления. Classic UO реализует интерфейс с учётом очереди.

<a name="uo-predicteddirection-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-predicteddirection-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.PredictedDirection();
UO.Print("PredictedDirection: " + Convert.ToString(result));
```

<a name="uo-predicteddirection-1-прочитать-один-компонент--прямой-скрипт"></a>
#### 1. Прочитать один компонент — прямой скрипт

**Параметры и ход выполнения:**

- predicted сохраняет один вызов без аргументов; Convert.ToString форматирует число для журнала.

```csharp
var predicted = UO.PredictedDirection();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predicteddirection-2-наблюдать-изменение-прогноза--функция-сценария"></a>
#### 2. Наблюдать изменение прогноза — функция сценария

**Параметры и ход выполнения:**

- UO.Wait(100) приостанавливает пример на 100 мс. before и after могут совпасть даже при промежуточном движении; эти чтения движение не запускают.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedDirection();
    await Delay(100);
    var after = UO.PredictedDirection();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-predicteddirection-3-полная-функция-сравнения--класс-сценария"></a>
#### 3. Полная функция сравнения — класс сценария

**Параметры и ход выполнения:**

- expected — пример координаты/высоты/направления, не аргумент нативной команды. PredictionEquals проверяет UO.Self(), читает значение один раз и возвращает 1 (условие выполнено) при равенстве, иначе 0 (условие не выполнено). Весь код функции показан ниже Main. Совпадение одного компонента не означает прибытие.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        if (Truth(Truth(PredictionEquals(4)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedDirection();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-predictedx"></a>
## UO.PredictedX

[Українська](UO-Topic-movement#uo-predictedx) · [Русский](RU-UO-Topic-movement#uo-predictedx) · [English](EN-UO-Topic-movement#uo-predictedx) · [Deutsch](DE-UO-Topic-movement#uo-predictedx) · [Français](FR-UO-Topic-movement#uo-predictedx) · [Italiano](IT-UO-Topic-movement#uo-predictedx) · [Español](ES-UO-Topic-movement#uo-predictedx) · [繁體中文](ZH-TW-UO-Topic-movement#uo-predictedx) · [日本語](JA-UO-Topic-movement#uo-predictedx) · [한국어](KO-UO-Topic-movement#uo-predictedx)

<a name="uo-predictedx-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.PredictedX();
```

Читает прогнозируемую координату X после уже поставленных в очередь шагов персонажа.

<a name="uo-predictedx-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-predictedx-возвращает"></a>
### Возвращает

int X в клетках карты. 0 — допустимая координата либо отсутствие персонажа.

<a name="uo-predictedx-поведение"></a>
### Поведение

- Только показанная в синтаксисе функция UO без аргументов. Нет параметров target, serial, type, цели, дистанции или timeout. Число не bool, ID или запись tile: 1 не означает достижение цели.
- GetEndPosition читает X/Y/Z/направление последнего уже добавленного Mobile.Step. При пустой очереди читает текущее положение/направление персонажа. Это чтение O(1): шаг не извлекается, движение и пакет не отправляются, маршрут не рассчитывается, достижения команда не ждёт.
- X и Y — координаты мира/карты, не пиксели гампа контейнера. Z — высота, не номер этажа. Возвращается один компонент, не массив и не конечная цель всего маршрута.
- Это локальный прогноз, не подтверждённое прибытие. Новые/завершённые шаги, отказ сервера, очистка очереди или телепорт могут его изменить. Отдельные вызовы компонентов не атомарны; совпадение X не доказывает совпадение Y/Z или подтверждение сервера.
- Invoke выполняет чтение на игровом потоке; с рабочего потока ожидается обработка запроса менеджером. Отмена скрипта прерывает ожидание. Паузы и дополнительные сетевые запросы не добавляются.
- Внешние реализации IApiBridge без IPredictedMovementBridge сохраняют запасное чтение текущих координат/направления. Classic UO реализует интерфейс с учётом очереди.

<a name="uo-predictedx-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-predictedx-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.PredictedX();
UO.Print("PredictedX: " + Convert.ToString(result));
```

<a name="uo-predictedx-1-прочитать-один-компонент--прямой-скрипт"></a>
#### 1. Прочитать один компонент — прямой скрипт

**Параметры и ход выполнения:**

- predicted сохраняет один вызов без аргументов; Convert.ToString форматирует число для журнала.

```csharp
var predicted = UO.PredictedX();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predictedx-2-наблюдать-изменение-прогноза--функция-сценария"></a>
#### 2. Наблюдать изменение прогноза — функция сценария

**Параметры и ход выполнения:**

- UO.Wait(100) приостанавливает пример на 100 мс. before и after могут совпасть даже при промежуточном движении; эти чтения движение не запускают.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedX();
    await Delay(100);
    var after = UO.PredictedX();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-predictedx-3-полная-функция-сравнения--класс-сценария"></a>
#### 3. Полная функция сравнения — класс сценария

**Параметры и ход выполнения:**

- expected — пример координаты/высоты/направления, не аргумент нативной команды. PredictionEquals проверяет UO.Self(), читает значение один раз и возвращает 1 (условие выполнено) при равенстве, иначе 0 (условие не выполнено). Весь код функции показан ниже Main. Совпадение одного компонента не означает прибытие.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        if (Truth(Truth(PredictionEquals(1445)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedX();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-predictedy"></a>
## UO.PredictedY

[Українська](UO-Topic-movement#uo-predictedy) · [Русский](RU-UO-Topic-movement#uo-predictedy) · [English](EN-UO-Topic-movement#uo-predictedy) · [Deutsch](DE-UO-Topic-movement#uo-predictedy) · [Français](FR-UO-Topic-movement#uo-predictedy) · [Italiano](IT-UO-Topic-movement#uo-predictedy) · [Español](ES-UO-Topic-movement#uo-predictedy) · [繁體中文](ZH-TW-UO-Topic-movement#uo-predictedy) · [日本語](JA-UO-Topic-movement#uo-predictedy) · [한국어](KO-UO-Topic-movement#uo-predictedy)

<a name="uo-predictedy-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.PredictedY();
```

Читает прогнозируемую координату Y после уже поставленных в очередь шагов персонажа.

<a name="uo-predictedy-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-predictedy-возвращает"></a>
### Возвращает

int Y в клетках карты. 0 — допустимая координата либо отсутствие персонажа.

<a name="uo-predictedy-поведение"></a>
### Поведение

- Только показанная в синтаксисе функция UO без аргументов. Нет параметров target, serial, type, цели, дистанции или timeout. Число не bool, ID или запись tile: 1 не означает достижение цели.
- GetEndPosition читает X/Y/Z/направление последнего уже добавленного Mobile.Step. При пустой очереди читает текущее положение/направление персонажа. Это чтение O(1): шаг не извлекается, движение и пакет не отправляются, маршрут не рассчитывается, достижения команда не ждёт.
- X и Y — координаты мира/карты, не пиксели гампа контейнера. Z — высота, не номер этажа. Возвращается один компонент, не массив и не конечная цель всего маршрута.
- Это локальный прогноз, не подтверждённое прибытие. Новые/завершённые шаги, отказ сервера, очистка очереди или телепорт могут его изменить. Отдельные вызовы компонентов не атомарны; совпадение X не доказывает совпадение Y/Z или подтверждение сервера.
- Invoke выполняет чтение на игровом потоке; с рабочего потока ожидается обработка запроса менеджером. Отмена скрипта прерывает ожидание. Паузы и дополнительные сетевые запросы не добавляются.
- Внешние реализации IApiBridge без IPredictedMovementBridge сохраняют запасное чтение текущих координат/направления. Classic UO реализует интерфейс с учётом очереди.

<a name="uo-predictedy-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-predictedy-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.PredictedY();
UO.Print("PredictedY: " + Convert.ToString(result));
```

<a name="uo-predictedy-1-прочитать-один-компонент--прямой-скрипт"></a>
#### 1. Прочитать один компонент — прямой скрипт

**Параметры и ход выполнения:**

- predicted сохраняет один вызов без аргументов; Convert.ToString форматирует число для журнала.

```csharp
var predicted = UO.PredictedY();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predictedy-2-наблюдать-изменение-прогноза--функция-сценария"></a>
#### 2. Наблюдать изменение прогноза — функция сценария

**Параметры и ход выполнения:**

- UO.Wait(100) приостанавливает пример на 100 мс. before и after могут совпасть даже при промежуточном движении; эти чтения движение не запускают.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedY();
    await Delay(100);
    var after = UO.PredictedY();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-predictedy-3-полная-функция-сравнения--класс-сценария"></a>
#### 3. Полная функция сравнения — класс сценария

**Параметры и ход выполнения:**

- expected — пример координаты/высоты/направления, не аргумент нативной команды. PredictionEquals проверяет UO.Self(), читает значение один раз и возвращает 1 (условие выполнено) при равенстве, иначе 0 (условие не выполнено). Весь код функции показан ниже Main. Совпадение одного компонента не означает прибытие.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        if (Truth(Truth(PredictionEquals(1690)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedY();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-predictedz"></a>
## UO.PredictedZ

[Українська](UO-Topic-movement#uo-predictedz) · [Русский](RU-UO-Topic-movement#uo-predictedz) · [English](EN-UO-Topic-movement#uo-predictedz) · [Deutsch](DE-UO-Topic-movement#uo-predictedz) · [Français](FR-UO-Topic-movement#uo-predictedz) · [Italiano](IT-UO-Topic-movement#uo-predictedz) · [Español](ES-UO-Topic-movement#uo-predictedz) · [繁體中文](ZH-TW-UO-Topic-movement#uo-predictedz) · [日本語](JA-UO-Topic-movement#uo-predictedz) · [한국어](KO-UO-Topic-movement#uo-predictedz)

<a name="uo-predictedz-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.PredictedZ();
```

Читает прогнозируемую высоту Z после уже поставленных в очередь шагов персонажа.

<a name="uo-predictedz-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-predictedz-возвращает"></a>
### Возвращает

int Z, знаковая высота -128..127; отрицательное значение сохраняется. 0 — допустимая высота либо отсутствие персонажа.

<a name="uo-predictedz-поведение"></a>
### Поведение

- Только показанная в синтаксисе функция UO без аргументов. Нет параметров target, serial, type, цели, дистанции или timeout. Число не bool, ID или запись tile: 1 не означает достижение цели.
- GetEndPosition читает X/Y/Z/направление последнего уже добавленного Mobile.Step. При пустой очереди читает текущее положение/направление персонажа. Это чтение O(1): шаг не извлекается, движение и пакет не отправляются, маршрут не рассчитывается, достижения команда не ждёт.
- X и Y — координаты мира/карты, не пиксели гампа контейнера. Z — высота, не номер этажа. Возвращается один компонент, не массив и не конечная цель всего маршрута.
- Это локальный прогноз, не подтверждённое прибытие. Новые/завершённые шаги, отказ сервера, очистка очереди или телепорт могут его изменить. Отдельные вызовы компонентов не атомарны; совпадение X не доказывает совпадение Y/Z или подтверждение сервера.
- Invoke выполняет чтение на игровом потоке; с рабочего потока ожидается обработка запроса менеджером. Отмена скрипта прерывает ожидание. Паузы и дополнительные сетевые запросы не добавляются.
- Внешние реализации IApiBridge без IPredictedMovementBridge сохраняют запасное чтение текущих координат/направления. Classic UO реализует интерфейс с учётом очереди.

<a name="uo-predictedz-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-predictedz-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.PredictedZ();
UO.Print("PredictedZ: " + Convert.ToString(result));
```

<a name="uo-predictedz-1-прочитать-один-компонент--прямой-скрипт"></a>
#### 1. Прочитать один компонент — прямой скрипт

**Параметры и ход выполнения:**

- predicted сохраняет один вызов без аргументов; Convert.ToString форматирует число для журнала.

```csharp
var predicted = UO.PredictedZ();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predictedz-2-наблюдать-изменение-прогноза--функция-сценария"></a>
#### 2. Наблюдать изменение прогноза — функция сценария

**Параметры и ход выполнения:**

- UO.Wait(100) приостанавливает пример на 100 мс. before и after могут совпасть даже при промежуточном движении; эти чтения движение не запускают.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedZ();
    await Delay(100);
    var after = UO.PredictedZ();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-predictedz-3-полная-функция-сравнения--класс-сценария"></a>
#### 3. Полная функция сравнения — класс сценария

**Параметры и ход выполнения:**

- expected — пример координаты/высоты/направления, не аргумент нативной команды. PredictionEquals проверяет UO.Self(), читает значение один раз и возвращает 1 (условие выполнено) при равенстве, иначе 0 (условие не выполнено). Весь код функции показан ниже Main. Совпадение одного компонента не означает прибытие.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        if (Truth(Truth(PredictionEquals(-4)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedZ();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
