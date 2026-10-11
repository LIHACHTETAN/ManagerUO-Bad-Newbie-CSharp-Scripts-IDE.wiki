[Українська](UO-Topic-movement) · [Русский](RU-UO-Topic-movement) · [English](EN-UO-Topic-movement) · [Deutsch](DE-UO-Topic-movement) · [Français](FR-UO-Topic-movement) · [Italiano](IT-UO-Topic-movement) · [Español](ES-UO-Topic-movement) · [繁體中文](ZH-TW-UO-Topic-movement) · [日本語](JA-UO-Topic-movement) · [한국어](KO-UO-Topic-movement)

# Рух персонажа

[Головна](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [Команди UO](UO-API-by-Topic) · [За абеткою](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Мови](Languages)

Кроки, біг, рух до координат, пошук шляху, двері та перешкоди. Перенесення речей описано окремо в розділі «Предмети».

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Слідування за ціллю | [UO.Follow](UO-Topic-movement#uo-follow) — фонове проходження, дистанція та зупинка. |
| Рух до точки | [UO.Move](UO-Topic-movement#uo-move) |
| Рух за координатами X і Y | [UO.MoveXY](UO-Topic-movement#uo-movexy) |
| Рух за координатами X, Y і Z | [UO.MoveXYZ](UO-Topic-movement#uo-movexyz) |
| Рух за X і Y з параметрами | [UO.NewMoveXY](UO-Topic-movement#uo-newmovexy) |
| Крок | [UO.Step](UO-Topic-movement-Part-2#uo-step) |
| Крок без очікування | [UO.StepQ](UO-Topic-movement-Part-2#uo-stepq) |
| Рух із параметрами | [UO.PMove](UO-Topic-movement#uo-pmove) |
| Напрямок | [UO.Direction](UO-Topic-movement#uo-direction) |
| Обчислення напрямку | [UO.CalcDir](UO-Topic-movement#uo-calcdir) |
| Постійний біг | [UO.AlwaysRun](UO-Topic-movement#uo-alwaysrun) |
| Пошук шляху | [UO.GetPathArray](UO-Topic-movement#uo-getpatharray) · [UO.GetPathArray3D](UO-Topic-movement#uo-getpatharray3d) · [UO.NewMoveXY](UO-Topic-movement#uo-newmovexy) |
| Маршрут на площині | [UO.GetPathArray](UO-Topic-movement#uo-getpatharray) |
| Маршрут з урахуванням висоти | [UO.GetPathArray3D](UO-Topic-movement#uo-getpatharray3d) |
| Маршрут клієнта | [UO.ClientPath](UO-Topic-profiles-configuration#uo-clientpath) - шлях до папки клієнта, не ігровий маршрут; див. Profiles & Configuration. |
| Двері | [UO.OpenDoor](UO-Topic-movement#uo-opendoor) · [UO.LastStepQUsedDoor](UO-Topic-movement#uo-laststepquseddoor) · [UO.moveOpenDoor](UO-Topic-movement-Part-2#uo-moveopendoor) |
| Перешкоди | [UO.IsWorldCellPassable](UO-Topic-world-geometry#uo-isworldcellpassable) · [UO.SetBadLocation](UO-Topic-search-Part-2#uo-setbadlocation) · [UO.moveThroughNPC](UO-Topic-movement-Part-2#uo-movethroughnpc) · [UO.moveThroughCorner](UO-Topic-movement-Part-2#uo-movethroughcorner) |
| Налаштування руху | [UO.moveCheckStamina](UO-Topic-movement-Part-2#uo-movecheckstamina) · [UO.moveExitOnDisconnect](UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [UO.moveHeuristicMult](UO-Topic-movement-Part-2#uo-moveheuristicmult) · [UO.moveTurnCost](UO-Topic-movement-Part-2#uo-moveturncost) · [UO.moveBetweenTwoCorners](UO-Topic-movement-Part-2#uo-movebetweentwocorners) |
| Прогнозовані координати X, Y і Z | [UO.PredictedX](UO-Topic-movement#uo-predictedx) · [UO.PredictedY](UO-Topic-movement#uo-predictedy) · [UO.PredictedZ](UO-Topic-movement#uo-predictedz) |
| Таймери руху | [UO.GetRunMountTimer](UO-Topic-movement#uo-getrunmounttimer) · [UO.GetRunUnMountTimer](UO-Topic-movement#uo-getrununmounttimer) · [UO.GetWalkMountTimer](UO-Topic-movement#uo-getwalkmounttimer) · [UO.GetWalkUnmountTimer](UO-Topic-movement#uo-getwalkunmounttimer) · [UO.SetRunMountTimer](UO-Topic-movement-Part-2#uo-setrunmounttimer) · [UO.SetRunUnmountTimer](UO-Topic-movement-Part-2#uo-setrununmounttimer) · [UO.SetWalkMountTimer](UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [UO.SetWalkUnmountTimer](UO-Topic-movement-Part-2#uo-setwalkunmounttimer) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Рух

[UO.Move](UO-Topic-movement#uo-move) · [UO.MoveXY](UO-Topic-movement#uo-movexy) · [UO.MoveXYZ](UO-Topic-movement#uo-movexyz) · [UO.NewMoveXY](UO-Topic-movement#uo-newmovexy) · [UO.Step](UO-Topic-movement-Part-2#uo-step) · [UO.StepQ](UO-Topic-movement-Part-2#uo-stepq) · [UO.PMove](UO-Topic-movement#uo-pmove) · [UO.MoveOn](UO-Topic-movement#uo-moveon) · [UO.MoveOff](UO-Topic-movement#uo-moveoff) · [UO.MoverStop](UO-Topic-movement#uo-moverstop) · [UO.CancelMove](UO-Topic-movement#uo-cancelmove) · [UO.Moving](UO-Topic-movement#uo-moving) · [UO.IsMoving](UO-Topic-movement#uo-ismoving) · [UO.GetRun](UO-Topic-movement#uo-getrun) · [UO.IsRunning](UO-Topic-movement#uo-isrunning) · [UO.AlwaysRun](UO-Topic-movement#uo-alwaysrun) · [UO.FixWalk](UO-Topic-movement#uo-fixwalk)

### Напрямок

[UO.Dir](UO-Topic-movement#uo-dir) · [UO.Direction](UO-Topic-movement#uo-direction) · [UO.GetDir](UO-Topic-movement#uo-getdir) · [UO.GetDirection](UO-Topic-movement#uo-getdirection) · [UO.CalcDir](UO-Topic-movement#uo-calcdir) · [UO.PredictedDirection](UO-Topic-movement#uo-predicteddirection)

### Пошук шляху

[UO.GetPathArray](UO-Topic-movement#uo-getpatharray) · [UO.GetPathArray3D](UO-Topic-movement#uo-getpatharray3d) · [UO.AddStep](UO-Topic-movement#uo-addstep) · [UO.AddDir](UO-Topic-movement#uo-adddir)

### Двері

[UO.OpenDoor](UO-Topic-movement#uo-opendoor) · [UO.LastStepQUsedDoor](UO-Topic-movement#uo-laststepquseddoor)

### Налаштування руху

[UO.moveBetweenTwoCorners](UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [UO.moveCheckStamina](UO-Topic-movement-Part-2#uo-movecheckstamina) · [UO.moveExitOnDisconnect](UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [UO.moveHeuristicMult](UO-Topic-movement-Part-2#uo-moveheuristicmult) · [UO.moveOpenDoor](UO-Topic-movement-Part-2#uo-moveopendoor) · [UO.moveThroughCorner](UO-Topic-movement-Part-2#uo-movethroughcorner) · [UO.moveThroughNPC](UO-Topic-movement-Part-2#uo-movethroughnpc) · [UO.moveTurnCost](UO-Topic-movement-Part-2#uo-moveturncost)

### Прогнозовані координати X, Y і Z

[UO.PredictedX](UO-Topic-movement#uo-predictedx) · [UO.PredictedY](UO-Topic-movement#uo-predictedy) · [UO.PredictedZ](UO-Topic-movement#uo-predictedz)

### Таймери руху

[UO.GetRunMountTimer](UO-Topic-movement#uo-getrunmounttimer) · [UO.GetRunUnMountTimer](UO-Topic-movement#uo-getrununmounttimer) · [UO.GetWalkMountTimer](UO-Topic-movement#uo-getwalkmounttimer) · [UO.GetWalkUnmountTimer](UO-Topic-movement#uo-getwalkunmounttimer) · [UO.SetRunMountTimer](UO-Topic-movement-Part-2#uo-setrunmounttimer) · [UO.SetRunUnmountTimer](UO-Topic-movement-Part-2#uo-setrununmounttimer) · [UO.SetWalkMountTimer](UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [UO.SetWalkUnmountTimer](UO-Topic-movement-Part-2#uo-setwalkunmounttimer)

## Приклади на тему

Нижче наведено короткі приклади. У повному описі кожної команди є параметри, результат, обмеження та кілька самостійних скриптів: прямий код, варіант із функцією та варіант із класом.

### UO.NewMoveXY

[Параметри, результат та всі сценарії](UO-Topic-movement#uo-newmovexy)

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

[Параметри, результат та всі сценарії](UO-Topic-movement#uo-getpatharray3d)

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

## Частини довідника

[1](UO-Topic-movement) · [2](UO-Topic-movement-Part-2)

## Повний опис команд

---

<a name="uo-adddir"></a>
## UO.AddDir

[Українська](UO-Topic-movement#uo-adddir) · [Русский](RU-UO-Topic-movement#uo-adddir) · [English](EN-UO-Topic-movement#uo-adddir) · [Deutsch](DE-UO-Topic-movement#uo-adddir) · [Français](FR-UO-Topic-movement#uo-adddir) · [Italiano](IT-UO-Topic-movement#uo-adddir) · [Español](ES-UO-Topic-movement#uo-adddir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-adddir) · [日本語](JA-UO-Topic-movement#uo-adddir) · [한국어](KO-UO-Topic-movement#uo-adddir)

<a name="uo-adddir-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.AddDir(object? arg0);
```

<a name="uo-adddir-параметри"></a>
### Параметри

- `directions` - рядок, що зберігається в legacy-списку. Сенс і формат значення залежить від сумісного скрипта, який його використовує.

<a name="uo-adddir-повернене-значення"></a>
### Повернене значення

`void`. Доданий запис не є підтвердженням руху.

<a name="uo-adddir-поведінка"></a>
### Поведінка

- Значення додається до списку `AddDir` поточного стану runtime. Сам виклик не передає пакет руху, не рухає персонажа та не має документованого публічного getter для читання цього списку.

<a name="uo-adddir-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-adddir-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.AddDir");
UO.AddDir("E");
```

<a name="uo-adddir-1-зберегти-напрямок-як-сумісний-legacy-запис-не-рухаючи-персонажа---прямий-скрипт"></a>
#### 1. Зберегти напрямок як сумісний legacy-запис, не рухаючи персонажа. - Прямий скрипт

**Параметри та порядок виконання:**

- Зберегти напрямок як сумісний legacy-запис, не рухаючи персонажа.

```csharp
UO.AddDir("E");
```

<a name="uo-adddir-2-передати-значення-зі-змінної-в-legacy-список-adddir---функція-сценарію"></a>
#### 2. Передати значення зі змінної в legacy-список AddDir. - Функція сценарію

**Параметри та порядок виконання:**

- Передати значення зі змінної в legacy-список AddDir.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var directionEntry = "north-east";
    UO.AddDir(directionEntry);
    return null;
}
```

<a name="uo-adddir-3-кожен-дзвінок-додає-ще-один-рядковий-запис-у-стан-runtime---клас-сценарію"></a>
#### 3. Кожен дзвінок додає ще один рядковий запис у стан runtime. - Клас сценарію

**Параметри та порядок виконання:**

- Кожен дзвінок додає ще один рядковий запис у стан runtime.
- Допоміжна процедура також не надсилає команду руху.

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

<a name="uo-addstep-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.AddStep(object? arg0);
```

<a name="uo-addstep-параметри"></a>
### Параметри

- `directions` — значення, яке runtime перетворює на текст і додає в compatibility-список `AddStep`. Напрямок сам собою не інтерпретується.

<a name="uo-addstep-повернене-значення"></a>
### Повернене значення

`void`. Виклик не повертає значення та не підтверджує переміщення.

<a name="uo-addstep-поведінка"></a>
### Поведінка

- Кожен виклик додає рядкове представлення аргументу до списку `AddStep` поточного стану runtime. Ця legacy-запис не відправляє команду руху і не має публічного getter у поточній реалізації.

<a name="uo-addstep-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-addstep-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.AddStep");
UO.AddStep(2);
```

<a name="uo-addstep-1-записати-значення-в-legacy-список-персонаж-не-рухається---прямий-скрипт"></a>
#### 1. Записати значення в legacy-список; персонаж не рухається. - Прямий скрипт

**Параметри та порядок виконання:**

- Записати значення в legacy-список; персонаж не рухається.

```csharp
UO.AddStep(2);
```

<a name="uo-addstep-2-надіслати-текстове-значення-воно-зберігається-як-запис-а-не-виконується-як-напрямок---функція-сценарію"></a>
#### 2. Надіслати текстове значення: воно зберігається як запис, а не виконується як напрямок. - Функція сценарію

**Параметри та порядок виконання:**

- Надіслати текстове значення: воно зберігається як запис, а не виконується як напрямок.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var legacyValue = "east";
    UO.AddStep(legacyValue);
    return null;
}
```

<a name="uo-addstep-3-кожен-виклик-додає-окремий-запис-до-addstep-поточного-runtime---клас-сценарію"></a>
#### 3. Кожен виклик додає окремий запис до AddStep поточного runtime. - Клас сценарію

**Параметри та порядок виконання:**

- Кожен виклик додає окремий запис до AddStep поточного runtime.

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

<a name="uo-alwaysrun-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.AlwaysRun();
void UO.AlwaysRun(object? arg0);
```

Читає або змінює налаштування постійного бігу поточного профілю ClassicUO.

<a name="uo-alwaysrun-параметри"></a>
### Параметри

- `enabled` - `0` відключає постійний біг; будь-яке ненульове значення включає його.

<a name="uo-alwaysrun-повернене-значення"></a>
### Повернене значення

Форма без аргументів повертає `1`, якщо налаштування увімкнено, інакше `0`. Форма з аргументом повертає `null`.

<a name="uo-alwaysrun-поведінка"></a>
### Поведінка

- Значення читається із поточного профілю. Установка змінює `AlwaysRun` та зберігає поточний профіль. Без активного профілю getter повертає `0`, а setter повідомляє про помилку в клієнтський журнал і не змінює настроювання.

<a name="uo-alwaysrun-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-alwaysrun-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.AlwaysRun();
UO.Print("AlwaysRun: " + Convert.ToString(result));
```

<a name="uo-alwaysrun-1-прочитати-налаштування-1-означає-що-постійний-біг-увімкнено---прямий-скрипт"></a>
#### 1. Прочитати налаштування; 1 означає, що постійний біг увімкнено. - Прямий скрипт

**Параметри та порядок виконання:**

- Прочитати налаштування; 1 означає, що постійний біг увімкнено.

```csharp
var isAlwaysRunning = UO.AlwaysRun();
UO.Print(Convert.ToString(isAlwaysRunning));
```

<a name="uo-alwaysrun-2-увімкнути-постійний-біг-і-зберегти-налаштування-поточного-профілю---функція-сценарію"></a>
#### 2. Увімкнути постійний біг і зберегти налаштування поточного профілю. - Функція сценарію

**Параметри та порядок виконання:**

- Увімкнути постійний біг і зберегти налаштування поточного профілю.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AlwaysRun(1);
    return null;
}
```

<a name="uo-alwaysrun-3-вимкнути-постійний-біг-тільки-якщо-він-зараз-увімкнений---клас-сценарію"></a>
#### 3. Вимкнути постійний біг, тільки якщо він зараз увімкнений. - Клас сценарію

**Параметри та порядок виконання:**

- Вимкнути постійний біг, тільки якщо він зараз увімкнений.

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

<a name="uo-calcdir-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.CalcDir(object? arg0, object? arg1, object? arg2, object? arg3);
```

Обчислює напрямок від однієї світової точки до іншої. Персонаж у своїй не пересувається.

<a name="uo-calcdir-параметри"></a>
### Параметри

- `Xfrom` - Координата X вихідної точки.
- `Yfrom` - Координата Y вихідної точки.
- `Xto` - Координата X призначення.
- `Yto` - Координата Y призначення.

<a name="uo-calcdir-повернене-значення"></a>
### Повернене значення

int - код напряму: 0=північ, 1=північний схід, 2=схід, 3= південний схід, 4=південь, 5=південний захід, 6=захід, 7=північний захід. Збіглі точки дають 100. Це не bool: 0 означає північ, а чи не невдачу; 1 означає північний схід, а чи не успіх. Не передавайте 100 команді кроку як напрямок.

<a name="uo-calcdir-поведінка"></a>
### Поведінка

- Тільки обчислення координат: без пакетів, очікувань, завантаження карти, перевірки перешкод, Z та карти світу. Команда не шукає прохідного маршруту і не гарантує досягнення мети. Крапки повинні відноситися до однієї системи координат; обхід перешкод може збільшити шлях.
- Потрібні всі чотири параметри. Передавайте світові координати int у документованому діапазоні 0..65535. object? у сигнатурі позначає універсальний адаптер, а не ID предмета. Значень за умовчанням координат всередині скрині, п'ятого Z і перевантаження з одним об'єктом у цих команд немає.
- З координат призначення віднімаються вихідні, потім перевіряються знаки різниці. Зменшення Y – північ, збільшення X – схід. Якщо обидві координати змінюються, вибирається діагональ незалежно від величини різниць. Якщо обидві різниці нульові - 100.

<a name="uo-calcdir-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-calcdir-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.CalcDir(100, 100, 101, 100);
UO.Print("CalcDir: " + Convert.ToString(result));
```

<a name="uo-calcdir-1-пряме-обчислення--прямий-скрипт"></a>
#### 1. Пряме обчислення – прямий скрипт

**Параметри та порядок виконання:**

- Вихідна точка (100,100), призначення (101,100): X збільшується, Y не змінюється. Main повертає int 2 - схід. Команда пересування не викликається.
- int - код напряму: 0=північ, 1=північний схід, 2=схід, 3= південний схід, 4=південь, 5=південний захід, 6=захід, 7=північний захід. Збіглі точки дають 100. Це не bool: 0 означає північ, а чи не невдачу; 1 означає північний схід, а чи не успіх. Не передавайте 100 команді кроку як напрямок.
- З координат призначення віднімаються вихідні, потім перевіряються знаки різниці. Зменшення Y – північ, збільшення X – схід. Якщо обидві координати змінюються, вибирається діагональ незалежно від величини різниць. Якщо обидві різниці нульові - 100.

```csharp
return UO.CalcDir(100,100,101,100);
```

<a name="uo-calcdir-2-правильна-перевірка-результату--функція-сценарію"></a>
#### 2. Правильна перевірка результату – функція сценарію

**Параметри та порядок виконання:**

- Обидві точки дорівнюють (100,100). direction=100 означає збіг, тому Main повертає string "already there". При різних точках спрацює інша гілка. Перевіряється саме 100, а не true.
- int - код напряму: 0=північ, 1=північний схід, 2=схід, 3= південний схід, 4=південь, 5=південний захід, 6=захід, 7=північний захід. Збіглі точки дають 100. Це не bool: 0 означає північ, а чи не невдачу; 1 означає північний схід, а чи не успіх. Не передавайте 100 команді кроку як напрямок.
- З координат призначення віднімаються вихідні, потім перевіряються знаки різниці. Зменшення Y – північ, збільшення X – схід. Якщо обидві координати змінюються, вибирається діагональ незалежно від величини різниць. Якщо обидві різниці нульові - 100.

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

<a name="uo-calcdir-3-повний-аналіз-сценарію---клас-сценарію"></a>
#### 3. Повний аналіз сценарію - клас сценарію

**Параметри та порядок виконання:**

- При переході від (20,20) до (19,21) X зменшується, Y збільшується: UO.CalcDir повертає 5. RebuildDirection показує всі гілки цього алгоритму і теж дає 5. Main повертає "5:5". Усі чотири параметри помічника мають той самий сенс координат.
- int - код напряму: 0=північ, 1=північний схід, 2=схід, 3= південний схід, 4=південь, 5=південний захід, 6=захід, 7=північний захід. Збіглі точки дають 100. Це не bool: 0 означає північ, а чи не невдачу; 1 означає північний схід, а чи не успіх. Не передавайте 100 команді кроку як напрямок.
- З координат призначення віднімаються вихідні, потім перевіряються знаки різниці. Зменшення Y – північ, збільшення X – схід. Якщо обидві координати змінюються, вибирається діагональ незалежно від величини різниць. Якщо обидві різниці нульові - 100.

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

<a name="uo-cancelmove-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.CancelMove();
```

Відключає дозвіл подальшого руху скриптом через MoveOff.

<a name="uo-cancelmove-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-cancelmove-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="uo-cancelmove-поведінка"></a>
### Поведінка

- Викликає MoveOff, який переводить runtime/менеджер у стан MoveEnabled=false. Щоб знову дозволити рух, потрібен MoveOn. Команда не відкочує вже надіслані кроки.

<a name="uo-cancelmove-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-cancelmove-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.CancelMove");
UO.CancelMove();
```

<a name="uo-cancelmove-1-заборонити-рух---прямий-скрипт"></a>
#### 1. Заборонити рух - прямий скрипт

**Параметри та порядок виконання:**

- Наступні команди руху враховують вимкнений дозвіл.

```csharp
UO.CancelMove();
```

<a name="uo-cancelmove-2-знову-дозволити-рух--функція-сценарію"></a>
#### 2. Знову дозволити рух – функція сценарію

**Параметри та порядок виконання:**

- MoveOn явно відновлює дозвіл.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelMove();
    UO.MoveOn();
    return null;
}
```

<a name="uo-cancelmove-3-захисна-зупинка-за-відсутності-зєднання--клас-сценарію"></a>
#### 3. Захисна зупинка за відсутності з'єднання — клас сценарію

**Параметри та порядок виконання:**

- Вимкнене з'єднання використовується як умова для заборони наступних кроків.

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

<a name="uo-dir-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Dir();
```

Читає напрямок персонажа з моделі клієнта.

<a name="uo-dir-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-dir-повернене-значення"></a>
### Повернене значення

int - напрямок mobile без біта бігу: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Для невідомого mobile повертається 0, що також означає північ.

<a name="uo-dir-поведінка"></a>
### Поведінка

- Читаються вже отримані локальні дані. Запит не відкриває статус і не змушує сервер надіслати оновлення. Після смерті, переходу на карту або видалення об'єкта значення можуть змінитися між двома викликами.
- Це функції читання: надання результату змінної зберігає знімок. Воно не змінює характеристику персонажа. Імена нечутливі до регістру; використовуйте саме показану форму з необхідною кількістю аргументів.

<a name="uo-dir-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-dir-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Dir();
UO.Print("Dir: " + Convert.ToString(result));
```

<a name="uo-dir-1-вивести-поточне-значення-свого-персонажа---прямий-скрипт"></a>
#### 1. Вивести поточне значення свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Виклик без аргументів відноситься до self. Напрямок персонажа зберігається у value.
- Convert.ToString перетворює число для виведення і не змінює значення результату.

```csharp
var value = UO.Dir();
UO.Print("Dir: " + Convert.ToString(value));
```

<a name="uo-dir-2-використовувати-значення-у-прикладній-перевірці--функція-сценарію"></a>
#### 2. Використовувати значення у прикладній перевірці – функція сценарію

**Параметри та порядок виконання:**

- Значення читається одного разу без аргументів. Напрямок персонажа використовується у наведеному розрахунку або умові.
- Числові пороги — приклад умов скрипту, а чи не нові межі клієнта. Поле зберігає серверні одиниці та обмеження, описані вище.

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

<a name="uo-dir-3-спостерігати-зміну-за-одну-секунду--клас-сценарію"></a>
#### 3. Спостерігати зміну за одну секунду – клас сценарію

**Параметри та порядок виконання:**

- Обидва дзвінки без аргументу читають своє поточне значення. UO.Wait(1000) дає паузу в мілісекундах між знімками.
- Порівнюється зміна: напрямок персонажа. Приклад нічого не змінює у світі і не чекає нескінченно. Події всередині цієї секунди можуть бути пропущені.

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

<a name="uo-direction-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Direction();
```

Читає напрямок персонажа з моделі клієнта.

<a name="uo-direction-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-direction-повернене-значення"></a>
### Повернене значення

int - напрямок mobile без біта бігу: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Для невідомого mobile повертається 0, що також означає північ.

<a name="uo-direction-поведінка"></a>
### Поведінка

- Читаються вже отримані локальні дані. Запит не відкриває статус і не змушує сервер надіслати оновлення. Після смерті, переходу на карту або видалення об'єкта значення можуть змінитися між двома викликами.
- Це функції читання: надання результату змінної зберігає знімок. Воно не змінює характеристику персонажа. Імена нечутливі до регістру; використовуйте саме показану форму з необхідною кількістю аргументів.

<a name="uo-direction-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-direction-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Direction();
UO.Print("Direction: " + Convert.ToString(result));
```

<a name="uo-direction-1-вивести-поточне-значення-свого-персонажа---прямий-скрипт"></a>
#### 1. Вивести поточне значення свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Виклик без аргументів відноситься до self. Напрямок персонажа зберігається у value.
- Convert.ToString перетворює число для виведення і не змінює значення результату.

```csharp
var value = UO.Direction();
UO.Print("Direction: " + Convert.ToString(value));
```

<a name="uo-direction-2-використовувати-значення-у-прикладній-перевірці--функція-сценарію"></a>
#### 2. Використовувати значення у прикладній перевірці – функція сценарію

**Параметри та порядок виконання:**

- Значення читається одного разу без аргументів. Напрямок персонажа використовується у наведеному розрахунку або умові.
- Числові пороги — приклад умов скрипту, а чи не нові межі клієнта. Поле зберігає серверні одиниці та обмеження, описані вище.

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

<a name="uo-direction-3-спостерігати-зміну-за-одну-секунду--клас-сценарію"></a>
#### 3. Спостерігати зміну за одну секунду – клас сценарію

**Параметри та порядок виконання:**

- Обидва дзвінки без аргументу читають своє поточне значення. UO.Wait(1000) дає паузу в мілісекундах між знімками.
- Порівнюється зміна: напрямок персонажа. Приклад нічого не змінює у світі і не чекає нескінченно. Події всередині цієї секунди можуть бути пропущені.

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

<a name="uo-fixwalk-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.FixWalk();
```

Друкує повідомлення, що застарілий патч нативного клієнта FixWalk не потрібний ClassicUO.

<a name="uo-fixwalk-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-fixwalk-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="uo-fixwalk-поведінка"></a>
### Поведінка

- Гілка ExecuteLegacyManualAlias тільки викликає SystemMessage. Вона не виправляє рух, мовлення, контейнери чи мережевий протокол.

<a name="uo-fixwalk-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-fixwalk-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.FixWalk");
UO.FixWalk();
```

<a name="uo-fixwalk-1-сповіщення-про-сумісність--прямий-скрипт"></a>
#### 1. Сповіщення про сумісність — прямий скрипт

**Параметри та порядок виконання:**

- Повідомлення описує відсутність потреби у старому патчі.

```csharp
UO.FixWalk();
```

<a name="uo-fixwalk-2-виклик-у-процедурі--функція-сценарію"></a>
#### 2. Виклик у процедурі – функція сценарію

**Параметри та порядок виконання:**

- Процедура сумісності не змінює світ ігор.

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

<a name="uo-fixwalk-3-продовження-скрипту--клас-сценарію"></a>
#### 3. Продовження скрипту – клас сценарію

**Параметри та порядок виконання:**

- Після діагностичного повідомлення виконання продовжується.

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

<a name="uo-follow-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Follow();
int UO.Follow(object? arg0);
int UO.Follow(object? arg0, object? arg1);
int UO.Follow(object? arg0, object? arg1, object? arg2);
int UO.Follow(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.Follow(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.Follow(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Включає фонове слідування за завантаженим персонажем/NPC або рух до точки X, Y, Z. Під час руху клієнт перевіряє передані умови зупинки; скрипт продовжує виконання одразу після виклику.

<a name="uo-follow-параметри"></a>
### Параметри

- `target` - Serial персонажа/NPC: int, hex/десятковий рядок, lasttarget або ім'я, раніше збережене через AddObject. Це не graphic/type і не координати. Не можна слідувати за собою чи предметом. 0 зупиняє слідування. Без аргументів Follow() також зупиняє його; приціл не з'являється.
- `distance` — Допуск X/Y у клітинах: максимум |dx| та |dy|. Для персонажа int 1..18, за замовчуванням 1; різниця Z до 16 допустима. Для точки int 0..18, аргумент обов'язковий: 0 вимагає точного X/Y, 2 допускає зупинку в межах двох клітин; Z повинен збігтися точно. Неприпустиме значення не замінює попередній режим.
- `running` — bool-сумісне значення: true/1 — біг, false/0 — ходьба; за промовчанням true. Серверні обмеження швидкості, витривалість, параліч та перешкоди зберігаються. Прапор не прискорює серверні кроки.
- `stopConditions` - Необов'язковий масив умов зупинки: четвертий аргумент для персонажа, шостий для координат. Кожен елемент - масив рівно із трьох значень [field, comparison, threshold]. field і comparison - рядки, threshold - int/double; для прапорів підходять true/false (1/0). Спрацювання будь-якої умови припиняє Follow (OR). Порожній масив не додає умов. Кількість елементів не обмежена фіксованими 3/5/10 пунктами, але обмежена пам'яттю; великі списки перевіряються порціями. Дозволені поля та одиниці перераховані нижче; невідоме поле, оператор або неправильна форма масиву викликають помилку до заміни колишнього Follow.
- `x` — Тільки форми з 5/6 аргументами: цілі світові координати на поточній карті, 0..65535 і всередині завантажених меж карти. Це не координати вікна/gump та не serial. Перехід на іншу картку не виконується.
- `y` — Тільки форми з 5/6 аргументами: цілі світові координати на поточній карті, 0..65535 і всередині завантажених меж карти. Це не координати вікна/gump та не serial. Перехід на іншу картку не виконується.
- `z` — Тільки форми з 5/6 аргументами: ціла висота світу -128..127. Для завершення потрібна ця висота, тому вказуйте Z доступної поверхні потрібного поверху. Окремих значень будь-якої Z або автоматичного вибору висоти немає.

<a name="uo-follow-повернене-значення"></a>
### Повернене значення

int 1 (true) - режим прямування прийнятий клієнтом, або виконано запит зупинки; int 0 (false) — немає відповідного завантаженого персонажа, гравець недоступний/мертвий, мета поза оглядом, неправильна дистанція або клієнт не підтримує команду. Це не результат прибуття, не serial і не число кроків. У C# використовуйте if (result != 0) або if (result == 1); result має тип int, а не bool. Помилки типів/невідомого імені об'єкта можуть спричинити помилку скрипту. Для координат 0 також означає неприпустимі X/Y/Z або допуск. 1 означає лише прийняття фонового завдання; прибуття та майбутня прохідність ще не підтверджені.

<a name="uo-follow-поведінка"></a>
### Поведінка

- Рівно один режим Follow на клієнта: персонаж чи координати. Повторний успішний виклик замінює ціль та параметри. Невдалий виклик не скасовує колишню мету. Для слідування за персонажем він повинен перебувати в завантаженому списку Mobiles в межах ClientViewRange; координатна точка може бути далі огляду.
- При досягненні distance біля персонажа ходьба припиняється, але режим залишається увімкненим і відновлює рух, коли ціль відходить. Біля координатної точки завдання повністю завершується за дотриманням допуску X/Y та точного Z. Команда не повідомляє про гарантовану досяжність маршруту при запуску.
- Follow(), Follow(0), MoverStop(), ручне переміщення мишею/стрілками, новий скриптовий маршрут або стандартне проходження клієнта припиняють цей режим. TerminateAll/Terminate("all") також його зупиняють. Скасування скрипта-власника, що ще виконується, зупиняє його Follow.
- Обидва режими припиняються при зміні карти або персонажа, смерті гравця та розриві з'єднання. Слідування за персонажем додатково припиняється при зникненні мети пам'яті/огляду. Поява мети пізніше не запускає режим автоматично: потрібний новий Follow.
- Закриття IDE не зупиняє режим. Звичайне завершення скрипта, який його запустив, залишає Follow увімкненим. Пауза скрипта сама собою не є паузою цього клієнтського режиму; перед паузою використовуйте Follow(0), якщо рух треба припинити.
- Pathfinder розраховує шлях порціями на ігровому потоці; незавершений пошук не перезапускається. Для mobile звичайне оновлення маршруту обмежено 500 мс. Після відмови або закінчення маршруту без наближення перші три затримки повторної спроби дорівнюють 1000 мс, потім 2000, 4000 і максимум 5000 мс. Лічильник відмов скидається при зміні X/Y/Z гравця або мети; зміна мети може скоротити очікування до 500 мс. Загальної межі числа повторів для доступної mobile-мети немає: режим може залишатися активним без руху, тому задайте elapsed або явно зупиніть його. Координатна задача при остаточному відмові шляху завершується.
- Поля відстані/часу: distance - поточна дистанція до мети в клітинах max(abs(dx),abs(dy)); height - абсолютна різниця Z в одиницях світу; elapsed - мілісекунди з прийняття цього Follow. distance > 12 зупиняє при видаленні далі 12 клітин, elapsed >= 30000 — після ?30? секунд. Повторний успішний Follow починає відлік заново.
- Стан свого персонажа: self.hp/self.mana/self.stam - поточні значення; self.hppercent / self.manapercent / self.stampercent - відсотки 0..100 від відповідного максимуму. Невідомий максимум (<= 0) означає невідоме значення: умова за цією характеристикою не спрацьовує, а не отримує вигаданий 0.
- Логічні поля свого персонажа: self.poisoned (отруєний), self.paralyzed (паралізований), self.hidden (прихований). Значення 1/0. У масиві умов Follow правило для поля self.paralyzed з оператором "=" і значенням true припиняє слідування при паралічі. Це рядкове ім'я поля правила, а не C#-змінна self.
- Поля мети: target.dead – мертвий mobile, target.hidden – прихований, target.visible – бачимо клієнту (не CheckLOS), target.hp/target.hppercent – ​​завантажені HP/відсотки. Якщо HP max невідомий, умова HP не спрацьовує. Сервер може надіслати відносну шкалу HP чужого персонажа, тому для неї зручніше hppercent.
- Додаткові поля мети: target.notoriety - статус 0..7 (0 невідомий, 1 Innocent, 2 Ally, 3 Gray, 4 Criminal, 5 Enemy, 6 Murderer, 7 Invulnerable); target.body - Чисельний graphic тіла. Це не type одягу. Наприклад target.notoriety != 2 припиняє супровід у разі втрати статусу Ally.
- Копія умов фіксується під час виклику, включаючи числові пороги. Зміна вихідного масиву/змінної не оновлює режим; повторіть Follow із новим масивом. Скасований режим сам не відновлюється, коли умова перестане виконуватись.
- Умови перевіряються і під час руху, і коли персонаж стоїть біля мети. Звичайний список до 64 елементів перевіряється за один ігровий кадр, наступна перевірка не раніше ніж через 250 мс. Більший список - по 64 елемента за кадр, потім пауза 250 мс. Поле elapsed може зупинити пізніше порога під час перевірки/кадру: це не точний таймер.
- До закінчення першої перевірки всього списку новий маршрут не розпочинається. Якщо умова вже виконана, Follow поверне 1 за прийнятий запит, а потім зупиниться на оновленні без першого кроку. Пакети кроків від колишнього руху вже могли бути надіслані.
- Нові умови не відключають обов'язкові причини зупинки: втрата мети/гравця/карти/з'єднання, смерть гравця, скасування власника, Terminate all та ручний/інший рух. Скриптовий код не виконується на ігровому потоці; перевіряються лише перелічені локальні значення.
- Координатні форми: Follow(x,y,z,distance,running) і Follow(x,y,z,distance,running, stopConditions). Перші п'ять аргументів є обов'язковими. Follow(x,y,z) не є коротким записом координат: три аргументи, як і раніше, означають target,distance,running.
- У координатному режимі distance в умові означає відстань, що залишилася по X/Y до точки, height - абсолютну різницю з її Z; elapsed та всі self.* працюють як завжди. Поля target.* неприпустимі: точка не має HP, тіла або статусу. Спроба передати їх викликає помилку скрипта до заміни попереднього режиму.
- Умови перевіряються до першого маршруту, під час його розрахунку і поки що персонаж рухається. Спрацювання будь-якої умови знімає завдання і скасовує належний їй шлях. Частота та обробка великих списків такі ж, як при прямуванні за персонажем; вже надіслані серверу кроки можуть завершитися.
- Координатна задача завершується при досягненні точки або відмові/закінченні пошуку та руху без досягнення. Нескінченні повтори до недоступної точки не запускаються. Звичайні внутрішні перерахунки Pathfinder зберігаються при перешкодах. Після завершення відхід з місця не поновлює завдання.
- Якщо Pathfinder вже відправив останні кроки і закінчив шлях, але ці кроки ще виконуються/очікують на підтвердження, завдання продовжує перевіряти умови. Сама черга відправлених кроків не стирається: її має опрацювати звичайний механізм руху та підтверджень сервера.
- Список можна зібрати через List.Add в DO … кінець циклу або FOR, а потім один раз передати checks.ToArray() останнім аргументом відповідної форми. Не потрібно викликати Follow знову на кожній ітерації: це замінює режим і скидає elapsed. Кількість рядків не обмежена невеликим числом, але набір field, що підтримуються, обмежений переліченими вище полями.
- Після 2000 мс без зміни X/Y/Z гравця mobile-Follow може знову запросити шлях до нерухомої мети. Перевірка виконується тільки при наступі чергового терміну, поза пошуком, після звільнення Player.Steps та черги Walker і коли дозволено наступний крок. Повільний темп руху та очікування підтверджень не обходяться; відправлені кроки не стираються. Координатний Follow не запускає такий зовнішній нескінченний повторення: відновленням його шляху займається обмежений Pathfinder.
- Загальний Pathfinder зберігає до 8 тимчасових заборон спрямованості X/Y/Z на 2000 мс, лише якщо відхилений рух відповідного активного запиту. Ротація, невідома послідовність, повторна синхронізація та старий/чужий запит не створюють такої заборони. Новий зовнішній запит і втрата контексту карти/програвача очищає їх. Пошук завантаженої геометрії намагається обійти перехід; це не знання всіх перешкод на сервері. Без зміни X/Y/Z гравця дозволено внутрішні перерахунки до 8 з паузою щонайменше 40 мс. Немає повного шляху або цей бюджет вичерпано – маршрут закінчується. Потім завдання координат завершується після обробки поданих кроків; mobile-Follow може повторити спробу через затримку.
- Контролер порівнює номер власного запиту руху, а чи не факт AutoWalking: природне закінчення шляху не вважається чужою командою. StopOwnedPath передає збережений номер у StopAutoWalkIfRequestGeneration. Новий зовнішній запит припиняє старий Follow; його зупинка не скасовує новий чужий маршрут.

<a name="uo-follow-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-follow-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Follow();
UO.Print("Follow: " + Convert.ToString(result));
```

<a name="uo-follow-1-бігти-за-останньою-метою--прямий-скрипт"></a>
#### 1. Бігти за останньою метою – прямий скрипт

**Параметри та порядок виконання:**

- leader - serial останньої мети. Одиниця підтверджує ухвалення режиму, а не прибуття. Після закінчення методу режим продовжує працювати до зупинки/втрати мети.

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

<a name="uo-follow-2-йти-пішки-на-відстані-трьох-клітинок-потім-зупинитись--функція-сценарію"></a>
#### 2. Йти пішки на відстані трьох клітинок, потім зупинитись — функція сценарію

**Параметри та порядок виконання:**

- UO.Wait вимірюється в мілісекундах. Follow(0) вимикає загальний режим слідування; подальші переміщення цілі більше не спричиняють рух.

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

<a name="uo-follow-3-обмежити-час-і-гарантовано-вимкнути-його--клас-сценарію"></a>
#### 3. Обмежити час і гарантовано вимкнути його — клас сценарію

**Параметри та порядок виконання:**

- distance=2, running=true; максимум 20 очікувань по 500 мс. Exists перевіряє наявність об'єкта, чи не досяжність шляху. `finally` зупиняє режим при звичайному виході/помилці; аварійне скасування власника додатково обробляється клієнтом.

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

<a name="uo-follow-4-зупинитись-по-відстані-своїм-hp-або-часу--прямий-скрипт"></a>
#### 4. Зупинитись по відстані, своїм HP або часу — прямий скрипт

**Параметри та порядок виконання:**

- Зупинка за будь-якою умовою: мета далі 12 клітин АБО наші HP не більше 40% АБО пройшло 30 секунд. Це не AND. StopWhen наведена повністю, її можна винести в Include. Одиниця означає ухвалення, не прибуття.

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

<a name="uo-follow-5-додавати-умови-через-список-без-попередньо-заданого-розміру--функція-сценарію"></a>
#### 5. Додавати умови через список без попередньо заданого розміру — функція сценарію

**Параметри та порядок виконання:**

- Зупиняємося, якщо мета зникла/померла/перестала бути Ally, залишилося не більше 5 витривалості або перепад Z перевищив 16. false означає йти пішки. ToArray передає список рядків умов; розмір заздалегідь не задається. Якщо мета вже не Ally, рух не розпочнеться.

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

<a name="uo-follow-6-слідувати-до-наближення-потім-повністю-вимкнути-режим--клас-сценарію"></a>
#### 6. Слідувати до наближення, потім повністю вимкнути режим – клас сценарію

**Параметри та порядок виконання:**

- Підтримувана дистанція 1, умова зупинки <=3; перевірка кожні 250 мс може помітити досягнення із затримкою. Таймаут 15000 мс не дозволяє супроводжувати нескінченно. Повернення Follow все ще означає прийняття, не досягнення трьох клітин.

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

<a name="uo-follow-7-зібрати-умови-в-do--кінець-циклу-зупинитись-при-статусі-5-або-6--прямий-скрипт"></a>
#### 7. Зібрати умови в DO … кінець циклу: зупинитись при статусі 5 або 6 — прямий скрипт

**Параметри та порядок виконання:**

- while збирає окрему умову для кожного елемента статусу. Зупинка при статусі 5 АБО 6, своїх HP <=40% АБО через 30000 мс. Порожній статус пропустить цикл, але дві наступні умови залишаться. Нові рядки додавайте до Follow; подальша зміна List не змінює вже встановлену копію. Для background-перевірок тіло циклу не потрібно виконувати повторно.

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

<a name="uo-follow-8-свої-вирази-в-кінець-циклу-until-і-обовязкова-зупинка-finally--функція-сценарію"></a>
#### 8. Свої вирази в кінець циклу UNTIL і обов'язкова зупинка Finally — функція сценарію

**Параметри та порядок виконання:**

- StopEscort(leader, startedAt) повертає bool-сумісні 1/0: мета далі 12 клітин АБО свої HP <=30 АБО минуло 30 секунд. Додайте || (ще_умова); для обов'язкового поєднання двох перевірок використовуйте (умову A && умову B). Невідомі HP можуть читатися як 0; приклад тоді відмовляється розпочинати. Поки скрипт виконується, він перевіряє вирази приблизно кожні 250 мс; пауза скрипта зупиняє ці перевірки. Finally відправляє зупинку за звичайного виходу/помилки; скасування власника додатково відстежує клієнт. Якщо ціль зникла і клієнт вже зупинив Follow, цей цикл завершиться за своїми умовами, пізніше перевірки таймууту. Для роботи після закінчення методу використовуйте четвертий аргумент, як у попередніх прикладах.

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

<a name="uo-follow-9-бігти-до-точного-x-y-z--клас-сценарію"></a>
#### 9. Бігти до точного X, Y, Z – клас сценарію

**Параметри та порядок виконання:**

- П'ять аргументів: X = 1445, Y = 1690, Z = 0, допуск X / Y = 0, біг. Повернення 1 означає ухвалення, а не вже виконане прибуття. На місці завдання повністю вимкнеться. Для дострокової ручної зупинки викличте UO.Follow(0).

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

<a name="uo-follow-10-до-точки-зі-зупинкою-за-своїми-hp-паралічем-або-часом--прямий-скрипт"></a>
#### 10. До точки зі зупинкою за своїми HP, паралічем або часом — прямий скрипт

**Параметри та порядок виконання:**

- При HP <=40%, паралічі або після 30 секунд клієнт припиняє поточний шлях. Інакше завдання завершиться в межах двох клітин X/Y від (1445,1690), суворо на Z = 0. Перевірки тривають і під час пошуку шляху, й у русі; це не разова перевірка перед стартом. target.* тут не застосовується.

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

<a name="uo-follow-11-йти-до-точки-але-закінчити-супровід-за-три-клітини-до-неї--функція-сценарію"></a>
#### 11. Йти до точки, але закінчити супровід за три клітини до неї – функція сценарію

**Параметри та порядок виконання:**

- distance=0 у викликі задає точне прибуття, але умова distance<=3 припиняє завдання раніше, коли чергова перевірка помітить таку відстань. false означає ходьбу. Перепад Z>16 або 20000 мс теж зупиняють завдання. Напрямок не гарантує прохідності; замініть усунення на точку свого маршруту.

<a name="uo-follow-стандартна-швидкість-руху"></a>
### Стандартна швидкість руху

Мінімальний інтервал кроку: пішки — ходьба 400 мс, біг 200 мс; верхи - ходьба 200 мс, біг 100 мс.

Це стандартні межі клієнта, а не автоматично визначені налаштування вашого шарда. Серверні режими швидкості й політ враховуються окремо. Таймери скрипта можуть уповільнити рух, але не зменшити ці межі.

Кроки, маршрути, Follow, керування мишею/клавішами та карта використовують загальну чергу персонажа. Заміна маршруту, поворот або корекція позиції сервером не скасовують паузу, що залишилася після запиту кроку. Після затримки немає прискореної серії компенсації пропущених кадрів. Очікування підтвердження, перешкоди та поганий зв'язок можуть сповільнити рух.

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

<a name="uo-getdir-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetDir();
int UO.GetDir(object? arg0);
```

Читає напрямок персонажа з моделі клієнта.

<a name="uo-getdir-параметри"></a>
### Параметри

- `id` — Необов'язковий об'єкт тільки у зазначених однопараметричних формах: serial числом/hex-рядком, "self", "lasttarget" або ім'я AddObject. Це не graphic/type. Без аргументу читається свій персонаж. Перед читанням іншого об'єкта перевіряйте UO.Exists; невідоме ім'я не відкриває прицілу.

<a name="uo-getdir-повернене-значення"></a>
### Повернене значення

int - напрямок mobile без біта бігу: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Для невідомого mobile повертається 0, що також означає північ.

<a name="uo-getdir-поведінка"></a>
### Поведінка

- Читаються вже отримані локальні дані. Запит не відкриває статус і не змушує сервер надіслати оновлення. Після смерті, переходу на карту або видалення об'єкта значення можуть змінитися між двома викликами.
- Це функції читання: надання результату змінної зберігає знімок. Воно не змінює характеристику персонажа. Імена нечутливі до регістру; використовуйте саме показану форму з необхідною кількістю аргументів.

<a name="uo-getdir-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getdir-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetDir();
UO.Print("GetDir: " + Convert.ToString(result));
```

<a name="uo-getdir-1-вивести-поточне-значення-свого-персонажа---прямий-скрипт"></a>
#### 1. Вивести поточне значення свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Виклик без аргументів відноситься до self. Напрямок персонажа зберігається у value.
- Convert.ToString перетворює число для виведення і не змінює значення результату.

```csharp
var value = UO.GetDir();
UO.Print("GetDir: " + Convert.ToString(value));
```

<a name="uo-getdir-2-використовувати-значення-у-прикладній-перевірці--функція-сценарію"></a>
#### 2. Використовувати значення у прикладній перевірці – функція сценарію

**Параметри та порядок виконання:**

- Значення читається одного разу без аргументів. Напрямок персонажа використовується у наведеному розрахунку або умові.
- Числові пороги — приклад умов скрипту, а чи не нові межі клієнта. Поле зберігає серверні одиниці та обмеження, описані вище.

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

<a name="uo-getdir-3-прочитати-властивість-вибраного-обєкта---клас-сценарію"></a>
#### 3. Прочитати властивість вибраного об'єкта - клас сценарію

**Параметри та порядок виконання:**

- Єдиний аргумент вибирає об'єкт lasttarget; його serial має бути відомий клієнту. Graphic/type сюди не передається.
- Дані іншого об'єкта можуть бути невідомі навіть за позитивного Exists. Для координат предмета у сумці виходить позиція контейнера, а чи не точка світу.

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

<a name="uo-getdirection-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetDirection();
dynamic UO.GetDirection(object? arg0);
```

Читає напрямок персонажа з моделі клієнта.

<a name="uo-getdirection-параметри"></a>
### Параметри

- `ObjID` — Необов'язковий об'єкт тільки у зазначених однопараметричних формах: serial числом/hex-рядком, "self", "lasttarget" або ім'я AddObject. Це не graphic/type. Без аргументу читається свій персонаж. Перед читанням іншого об'єкта перевіряйте UO.Exists; невідоме ім'я не відкриває прицілу.

<a name="uo-getdirection-повернене-значення"></a>
### Повернене значення

int - напрямок mobile без біта бігу: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Для невідомого mobile повертається 0, що також означає північ.

<a name="uo-getdirection-поведінка"></a>
### Поведінка

- Читаються вже отримані локальні дані. Запит не відкриває статус і не змушує сервер надіслати оновлення. Після смерті, переходу на карту або видалення об'єкта значення можуть змінитися між двома викликами.
- Це функції читання: надання результату змінної зберігає знімок. Воно не змінює характеристику персонажа. Імена нечутливі до регістру; використовуйте саме показану форму з необхідною кількістю аргументів.

<a name="uo-getdirection-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getdirection-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetDirection();
UO.Print("GetDirection: " + Convert.ToString(result));
```

<a name="uo-getdirection-1-вивести-поточне-значення-свого-персонажа---прямий-скрипт"></a>
#### 1. Вивести поточне значення свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Виклик без аргументів відноситься до self. Напрямок персонажа зберігається у value.
- Convert.ToString перетворює число для виведення і не змінює значення результату.

```csharp
var value = UO.GetDirection();
UO.Print("GetDirection: " + Convert.ToString(value));
```

<a name="uo-getdirection-2-використовувати-значення-у-прикладній-перевірці--функція-сценарію"></a>
#### 2. Використовувати значення у прикладній перевірці – функція сценарію

**Параметри та порядок виконання:**

- Значення читається одного разу без аргументів. Напрямок персонажа використовується у наведеному розрахунку або умові.
- Числові пороги — приклад умов скрипту, а чи не нові межі клієнта. Поле зберігає серверні одиниці та обмеження, описані вище.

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

<a name="uo-getdirection-3-прочитати-властивість-вибраного-обєкта---клас-сценарію"></a>
#### 3. Прочитати властивість вибраного об'єкта - клас сценарію

**Параметри та порядок виконання:**

- Єдиний аргумент вибирає об'єкт lasttarget; його serial має бути відомий клієнту. Graphic/type сюди не передається.
- Дані іншого об'єкта можуть бути невідомі навіть за позитивного Exists. Для координат предмета у сумці виходить позиція контейнера, а чи не точка світу.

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

<a name="uo-getpatharray-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetPathArray(object? arg0, object? arg1, object? arg2, object? arg3);
```

Повертає шлях від поточного положення персонажа X/Y без виконання руху.

<a name="uo-getpatharray-параметри"></a>
### Параметри

- `Xdst` — Світова координата X призначення, 0..65535. Це не serial та не позиція всередині гампа.
- `x` — Світова координата X призначення, 0..65535. Це не serial та не позиція всередині гампа.
- `Ydst` - Світова координата Y призначення, 0..65535.
- `y` - Світова координата Y призначення, 0..65535.
- `Optimized` - true дозволяє діагональні переходи; false залишає чотири прямі напрямки у цій сумісній формі. Це відрізняється від сенсу Optimized у MoveXY.
- `Accuracy` — Допуск X і Y у клітинах: обидва відхилення повинні вкладатися в нього. Значення обмежується діапазоном 0..20; 0 вимагає точних X/Y.

<a name="uo-getpatharray-повернене-значення"></a>
### Повернене значення

Array із записів `[x,y,z]`, кожне поле - int. `[0]` зовнішнього масиву - початкова точка; останній запис знаходиться у заданому допуску мети. Кількість кроків дорівнює ArrayLength(path)-1 тільки для непустого масиву. Порожній масив `[]` означає, що повний допустимий шлях не отримано (недоступна мета/картка, обмеження або межа пошуку). Якщо початкова точка вже підходить, повертається один запис і кількість кроків дорівнює 0. Частковий шлях не повертається.

<a name="uo-getpatharray-поведінка"></a>
### Поведінка

- Команда лише розраховує маршрут; вона не запускає рух і не відчиняє двері. Для виконання використовуйте NewMoveXY/MoveXYZ та перевіряйте їх власний результат.
- Пошук оминає перешкоди, вважаючи сусідні переміщення однаковими за вартістю; на постійній карті шукається шлях із найменшим числом кроків. Перевіряється реальна прохідність кожного ребра, включаючи висоту та обмеження діагоналей клієнта.
- Не більше 4096 розкритих вузлів і не більше 4096 кроків. Ліміт роботи може дати порожній масив навіть за наявності далекого складного шляху; діліть довгі маршрути на ділянки.
- У клієнті розрахунок розбивається на порції до 32 вузлів з перевіркою бюджету близько 1 мс між вузлами. Скасування перевіряється між порціями. Читання картки залишається на ігровому потоці; це не обіцянка фіксованого часу окремого читання диска.
- Карта може змінитися після перевірки: персонажі переміщуються, двері зачиняються, сервер виправляє положення. Отриманий масив — план доступних локальних даних, не підтвердження сервера.
- SetBadLocation виключає клітини, SetBadObject — зони навколо відповідних завантажених предметів світу. Використовується знімок списків свого runtime на момент запиту; заборони іншого запуску не успадковуються. Початкова клітина не перевіряється на можливість стояти: вона задається кодом, що викликає. Не можна використовувати довільний Z усередині стіни як достовірну вихідну позицію.
- Поточна карта, вихідні X/Y/Z та цільовий Z беруться у персонажа. Допуск Z = 255 ⟧. Додаткових фільтрів mobiles/statics та дозволу зачинених дверей у чотирихаргументній формі немає.

<a name="uo-getpatharray-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getpatharray-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetPathArray(UO.GetX() + 5, UO.GetY(), true, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getpatharray-1-дізнатись-кількість-кроків--прямий-скрипт"></a>
#### 1. Дізнатись кількість кроків — прямий скрипт

**Параметри та порядок виконання:**

- Xdst - п'ять клітин на схід; Ydst колишній; Optimized = true; Accuracy=0.
- count включає початкову точку. Віднімання 1 виконується лише після перевірки непустого масиву.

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

<a name="uo-getpatharray-2-перебрати-координати-маршруту--функція-сценарію"></a>
#### 2. Перебрати координати маршруту – функція сценарію

**Параметри та порядок виконання:**

- Ціль 1445/1690; Optimized=false виключає діагоналі; Accuracy=1 дозволяє найближчу клітину у квадраті допуску.
- point[0]/[1]/[2] - X/Y/Z. Це не graphic, serial або тип поверхні.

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

<a name="uo-getpatharray-3-перевірити-шлях-перед-окремою-командою-руху--клас-сценарію"></a>
#### 3. Перевірити шлях перед окремою командою руху – клас сценарію

**Параметри та порядок виконання:**

- Перша команда тільки рахує шлях. Друга знову перевіряє/виконує рух, callback=0, timeout=5000.
- Якщо потрібно просто йти, попередній GetPathArray не обов'язковий та додає роботу.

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

<a name="uo-getpatharray3d-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
```

Розраховує масив повного шляху між двома точками світу з контролем висоти та додатковими фільтрами.

<a name="uo-getpatharray3d-параметри"></a>
### Параметри

- `startX` — Вихідний світовий X, 0..65535.
- `startY` — Вихідний світовий Y, 0..65535.
- `startZ` — Вихідна висота -128..127.
- `finishX` — Цільовий світовий X, 0..65535.
- `finishY` — Цільовий світовий Y, 0..65535.
- `finishZ` — Цільова висота -128..127.
- `map` — Номер поточної завантаженої картки, наприклад UO.WorldNum(). Інша карта дає порожній масив, включаючи збігаються X/Y/Z.
- `accuracyXY` — Допуск X і Y у клітинах: обидва відхилення повинні вкладатися в нього. Значення обмежується діапазоном 0..20; 0 вимагає точних X/Y.
- `accuracyZ` — Допуск висоти: abs(фактична Z - потрібна Z), обмежується 0..255. Нуль потребує точної висоти; 255 практично відключає обмеження Z.
- `run` — Обов'язковий сумісний прапор бігу. Запит нічого не рухає; у цій формі Optimized завжди true, тому run не змінює послідовність клітин чи число кроків.
- `maxSteps` — Необов'язкова межа числа ребер шляху без початкової точки. 0/негативне/відсутність використовують спільну межу 4096. Тут вважаються клітини, на відміну від змін, що спостерігаються у NewMoveXY.
- `maxDistance` — Необов'язкова межа вихідної відстані max(abs(dx),abs(dy)) до мети. 0/відсутність відключають його. Це не дозволене відхилення при обході та не довжина знайденого шляху.
- `avoidMobiles` — true виключає X/Y завантажених персонажів, крім self, за знімком на початку виклику; висота цього фільтра не враховується. За замовчуванням false. Традиційна перевірка прохідності клієнта все одно діє.
- `avoidStatics` - true виключає клітину з будь-яким записом static, навіть прохідною або на іншій висоті. За замовчуванням false. Це строгий фільтр, а не лише заборона непрохідних стінок.
- `allowDoors` — true допускає попередній шлях через клітинку знайдених дверей, навіть якщо зачинені двері не пропускають звичайну перевірку. За замовчуванням false. Двері не відчиняються; доступ, Z та прохідність при виконанні треба перевіряти заново.
- `allowDiagonal` — true/відсутність дозволяє вісім напрямків із перевіркою кутів; false — лише чотири прямі напрямки.

<a name="uo-getpatharray3d-повернене-значення"></a>
### Повернене значення

Array із записів `[x,y,z]`, кожне поле - int. `[0]` зовнішнього масиву - початкова точка; останній запис знаходиться у заданому допуску мети. Кількість кроків дорівнює ArrayLength(path)-1 тільки для непустого масиву. Порожній масив `[]` означає, що повний допустимий шлях не отримано (недоступна мета/картка, обмеження або межа пошуку). Якщо початкова точка вже підходить, повертається один запис і кількість кроків дорівнює 0. Частковий шлях не повертається.

<a name="uo-getpatharray3d-поведінка"></a>
### Поведінка

- Команда лише розраховує маршрут; вона не запускає рух і не відчиняє двері. Для виконання використовуйте NewMoveXY/MoveXYZ та перевіряйте їх власний результат.
- Пошук оминає перешкоди, вважаючи сусідні переміщення однаковими за вартістю; на постійній карті шукається шлях із найменшим числом кроків. Перевіряється реальна прохідність кожного ребра, включаючи висоту та обмеження діагоналей клієнта.
- Не більше 4096 розкритих вузлів і не більше 4096 кроків. Ліміт роботи може дати порожній масив навіть за наявності далекого складного шляху; діліть довгі маршрути на ділянки.
- У клієнті розрахунок розбивається на порції до 32 вузлів з перевіркою бюджету близько 1 мс між вузлами. Скасування перевіряється між порціями. Читання картки залишається на ігровому потоці; це не обіцянка фіксованого часу окремого читання диска.
- Карта може змінитися після перевірки: персонажі переміщуються, двері зачиняються, сервер виправляє положення. Отриманий масив — план доступних локальних даних, не підтвердження сервера.
- SetBadLocation виключає клітини, SetBadObject — зони навколо відповідних завантажених предметів світу. Використовується знімок списків свого runtime на момент запиту; заборони іншого запуску не успадковуються. Початкова клітина не перевіряється на можливість стояти: вона задається кодом, що викликає. Не можна використовувати довільний Z усередині стіни як достовірну вихідну позицію.

<a name="uo-getpatharray3d-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getpatharray3d-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), UO.GetX() + 4, UO.GetY(), UO.GetZ(), UO.WorldNum(), 0, 0, false);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getpatharray3d-1-шлях-на-тій-самій-висоті-з-точним-допуском--прямий-скрипт"></a>
#### 1. Шлях на тій самій висоті з точним допуском – прямий скрипт

**Параметри та порядок виконання:**

- Перші три значення - вихідні X/Y/Z; наступні три - призначення.
- map=WorldNum(), accuracyXY=0, accuracyZ=0 вимагають точної позиції. run=false не запускає ходьбу.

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

<a name="uo-getpatharray3d-2-усі-параметри-з-фільтрами--функція-сценарію"></a>
#### 2. Усі параметри з фільтрами – функція сценарію

**Параметри та порядок виконання:**

- Мета 1445/1690/20; accuracyXY=1, accuracyZ=2; run=true залишається прапором сумісності.
- maxSteps=80, maxDistance=30; avoidMobiles=true, avoidStatics=false, allowDoors=true, allowDiagonal=false. Масив може бути порожнім.
- Роздільна здатність дверей є припущенням для планування; гарантії відкриття та проходження немає.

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

<a name="uo-getpatharray3d-3-прочитати-останню-досягнуту-точку--клас-сценарію"></a>
#### 3. Прочитати останню досягнуту точку – клас сценарію

**Параметри та порядок виконання:**

- accuracyXY=2/accuracyZ=5 дозволяють найближчу відповідну точку; maxSteps=100.
- last - останній запис плану, а не поточне положення персонажа. Команда не переміщує його.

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

<a name="uo-getrun-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetRun();
int UO.GetRun(object? arg0);
```

Перевіряє прапор бігу у останньому відомому напрямку mobile.

<a name="uo-getrun-параметри"></a>
### Параметри

- `id` — Обов'язковий serial/ID конкретного об'єкта: int, hex-рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відкриває. У GetRun також є форма GetRun() для self.
- `ObjID` — Обов'язковий serial/ID конкретного об'єкта: int, hex-рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відкриває. У GetRun також є форма GetRun() для self.
- `MobID` — Обов'язковий serial/ID конкретного об'єкта: int, hex-рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відкриває. У GetRun також є форма GetRun() для self.

<a name="uo-getrun-повернене-значення"></a>
### Повернене значення

int 1 - завантажений mobile має ознаку Direction.Running. int 0 — ознака відсутня, об'єкт не є mobile, невідомий чи видалений. Останній прапор бігу може залишитися після зупинки. Це не активність маршруту, не швидкість і не кількість кроків, що залишилися. Для руху self також використовуйте Moving().

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-getrun-поведінка"></a>
### Поведінка

- Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.
- Результат відноситься до моменту читання. Після UO.Wait або іншої дії об'єкт та його прапори можуть змінитися.
- Останній прапор бігу може залишитися після зупинки. Це не активність маршруту, не швидкість і не кількість кроків, що залишилися. Для руху self використовуйте також Moving().

<a name="uo-getrun-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getrun-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetRun("self");
UO.Print("GetRun: " + Convert.ToString(result));
```

<a name="uo-getrun-1-перевірити-власний-стан--прямий-скрипт"></a>
#### 1. Перевірити власний стан – прямий скрипт

**Параметри та порядок виконання:**

- Аргумент self явно вибирає свого персонажа. state — лише 1/0.
- Останній прапор бігу може залишитися після зупинки. Це не активність маршруту, не швидкість і не кількість кроків, що залишилися. Для руху self використовуйте також Moving().

```csharp
var state = UO.GetRun("self");
var moving = UO.Moving();
UO.Print("Running flag: " + Convert.ToString(state));
UO.Print("Self movement active: " + Convert.ToString(moving));
```

<a name="uo-getrun-2-перевірити-вибраного-mobile---функція-сценарію"></a>
#### 2. Перевірити вибраного mobile - функція сценарію

**Параметри та порядок виконання:**

- IsNpc виключає предмет та невідомий об'єкт. target зберігає один serial, а не живе посилання на змінний lasttarget.
- Результат відноситься до поля Direction. Running. Дані оновлюються лише після отримання відповідного стану клієнтом.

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

<a name="uo-getrun-3-порівняти-стан-до-та-після-паузи--клас-сценарію"></a>
#### 3. Порівняти стан до та після паузи – клас сценарію

**Параметри та порядок виконання:**

- UO.Wait(500) - пауза в мілісекундах. Після неї окремо перевіряється, що mobile ще існує.
- Порівнюються два знімки. Проміжні зміни можуть бути пропущені, і це не безперервна передплата серверних подій.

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

<a name="uo-getrunmounttimer-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetRunMountTimer();
```

Показує налаштований інтервал одного кроку бігу верхи в мілісекундах. Корисна для перевірки режиму, оцінки часу та збереження налаштувань перед тимчасовим уповільненням.

<a name="uo-getrunmounttimer-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-getrunmounttimer-повернене-значення"></a>
### Повернене значення

int від 100 до 2000 включно — налаштований інтервал у мілісекундах. За замовчуванням 100. Це число часу, не true/false, не ID і не кількість пройдених клітин.

<a name="uo-getrunmounttimer-поведінка"></a>
### Поведінка

- Налаштування відноситься до режиму бігу верхи. Стандартне та мінімально дозволене значення - 100 мс; верхня межа - 2000 мс. Інші три режими мають окремі налаштування.
- Це локальний інтервал руху персонажа, а не ping, FPS, тайм-аут пошуку шляху або виміряна тривалість серверного кроку. Збільшення числа уповільнює рух; Зменшення нижче стандартного інтервалу не прискорює надсилання пакетів.
- Команда сама не починає рух, не сідає на їздову тварину і не змінює режим ходьби/бігу. Режим вибирається під час руху; заданий сервером режим швидкості та політ також враховуються клієнтом.
- Налаштування є загальним для руху цього клієнта: його можуть використовувати ручне керування, маршрут карти та інші скрипти. Тимчасово змінюючи її, збережіть колишнє значення та відновіть після операції; не змінюйте один режим одночасно з кількох процедур.
- Поворот та відхилений крок відрізняються від звичайного переміщення. Серверне підтвердження, затримки зв'язку та перешкоди можуть збільшити фактичний час. Клієнт не відправляє серію прискорених кроків, щоб наздогнати пропущені кадри.

<a name="uo-getrunmounttimer-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getrunmounttimer-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetRunMountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getrunmounttimer-1-перевірити-поточний-інтервал--прямий-скрипт"></a>
#### 1. Перевірити поточний інтервал – прямий скрипт

**Параметри та порядок виконання:**

- UO.GetRunMountTimer() викликається без аргументів. delayMs - інтервал саме бігу верхи; інші режими тут не вимірюються.

```csharp
var delayMs = UO.GetRunMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="uo-getrunmounttimer-2-оцінити-внесок-затримок-у-короткий-маршрут--функція-сценарію"></a>
#### 2. Оцінити внесок затримок у короткий маршрут – функція сценарію

**Параметри та порядок виконання:**

- steps = 5 - кількість кроків для оцінки, а не параметр команди. Множення дає лише вклад налаштованих затримок; це не обіцянка часу прибуття та не тайм-аут маршруту.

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

<a name="uo-getrunmounttimer-3-прибрати-додане-уповільнення---клас-сценарію"></a>
#### 3. Прибрати додане уповільнення - клас сценарію

**Параметри та порядок виконання:**

- previous порівнюється з 100 мс. Встановлюється стандартний інтервал, три інші режими зберігаються. Персонаж нікуди не рухається від виклику.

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

<a name="uo-getrununmounttimer-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetRunUnMountTimer();
```

Показує налаштований інтервал одного кроку бігу пішки у мілісекундах. Корисна для перевірки режиму, оцінки часу та збереження налаштувань перед тимчасовим уповільненням.

<a name="uo-getrununmounttimer-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-getrununmounttimer-повернене-значення"></a>
### Повернене значення

int від 200 до 2000 включно — налаштований інтервал у мілісекундах. За замовчуванням 200. Це число часу, не true/false, не ID і не кількість пройдених клітин.

<a name="uo-getrununmounttimer-поведінка"></a>
### Поведінка

- Налаштування відноситься до режиму бігу пішки. Стандартне та мінімально дозволене значення - 200 мс; верхня межа - 2000 мс. Інші три режими мають окремі налаштування.
- Це локальний інтервал руху персонажа, а не ping, FPS, тайм-аут пошуку шляху або виміряна тривалість серверного кроку. Збільшення числа уповільнює рух; Зменшення нижче стандартного інтервалу не прискорює надсилання пакетів.
- Команда сама не починає рух, не сідає на їздову тварину і не змінює режим ходьби/бігу. Режим вибирається під час руху; заданий сервером режим швидкості та політ також враховуються клієнтом.
- Налаштування є загальним для руху цього клієнта: його можуть використовувати ручне керування, маршрут карти та інші скрипти. Тимчасово змінюючи її, збережіть колишнє значення та відновіть після операції; не змінюйте один режим одночасно з кількох процедур.
- Поворот та відхилений крок відрізняються від звичайного переміщення. Серверне підтвердження, затримки зв'язку та перешкоди можуть збільшити фактичний час. Клієнт не відправляє серію прискорених кроків, щоб наздогнати пропущені кадри.

<a name="uo-getrununmounttimer-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getrununmounttimer-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetRunUnMountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getrununmounttimer-1-перевірити-поточний-інтервал--прямий-скрипт"></a>
#### 1. Перевірити поточний інтервал – прямий скрипт

**Параметри та порядок виконання:**

- UO.GetRunUnmountTimer() викликається без аргументів. delayMs - інтервал саме бігу пішки; інші режими тут не вимірюються.

```csharp
var delayMs = UO.GetRunUnMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="uo-getrununmounttimer-2-оцінити-внесок-затримок-у-короткий-маршрут--функція-сценарію"></a>
#### 2. Оцінити внесок затримок у короткий маршрут – функція сценарію

**Параметри та порядок виконання:**

- steps = 5 - кількість кроків для оцінки, а не параметр команди. Множення дає лише вклад налаштованих затримок; це не обіцянка часу прибуття та не тайм-аут маршруту.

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

<a name="uo-getrununmounttimer-3-прибрати-додане-уповільнення---клас-сценарію"></a>
#### 3. Прибрати додане уповільнення - клас сценарію

**Параметри та порядок виконання:**

- previous порівнюється з 200 мс. Встановлюється стандартний інтервал, три інші режими зберігаються. Персонаж нікуди не рухається від виклику.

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

<a name="uo-getwalkmounttimer-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetWalkMountTimer();
```

Показує налаштований інтервал одного кроку ходьби верхи в мілісекундах. Корисна для перевірки режиму, оцінки часу та збереження налаштувань перед тимчасовим уповільненням.

<a name="uo-getwalkmounttimer-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-getwalkmounttimer-повернене-значення"></a>
### Повернене значення

int від 200 до 2000 включно — налаштований інтервал у мілісекундах. За замовчуванням 200. Це число часу, не true/false, не ID і не кількість пройдених клітин.

<a name="uo-getwalkmounttimer-поведінка"></a>
### Поведінка

- Налаштування відноситься до режиму ходьби верхи. Стандартне та мінімально дозволене значення - 200 мс; верхня межа - 2000 мс. Інші три режими мають окремі налаштування.
- Це локальний інтервал руху персонажа, а не ping, FPS, тайм-аут пошуку шляху або виміряна тривалість серверного кроку. Збільшення числа уповільнює рух; Зменшення нижче стандартного інтервалу не прискорює надсилання пакетів.
- Команда сама не починає рух, не сідає на їздову тварину і не змінює режим ходьби/бігу. Режим вибирається під час руху; заданий сервером режим швидкості та політ також враховуються клієнтом.
- Налаштування є загальним для руху цього клієнта: його можуть використовувати ручне керування, маршрут карти та інші скрипти. Тимчасово змінюючи її, збережіть колишнє значення та відновіть після операції; не змінюйте один режим одночасно з кількох процедур.
- Поворот та відхилений крок відрізняються від звичайного переміщення. Серверне підтвердження, затримки зв'язку та перешкоди можуть збільшити фактичний час. Клієнт не відправляє серію прискорених кроків, щоб наздогнати пропущені кадри.
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

<a name="uo-getwalkmounttimer-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getwalkmounttimer-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetWalkMountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getwalkmounttimer-1-перевірити-поточний-інтервал--прямий-скрипт"></a>
#### 1. Перевірити поточний інтервал – прямий скрипт

**Параметри та порядок виконання:**

- UO.GetWalkMountTimer() викликається без аргументів. delayMs - інтервал саме ходьби верхи; інші режими тут не вимірюються.

```csharp
var delayMs = UO.GetWalkMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="uo-getwalkmounttimer-2-оцінити-внесок-затримок-у-короткий-маршрут--функція-сценарію"></a>
#### 2. Оцінити внесок затримок у короткий маршрут – функція сценарію

**Параметри та порядок виконання:**

- steps = 5 - кількість кроків для оцінки, а не параметр команди. Множення дає лише вклад налаштованих затримок; це не обіцянка часу прибуття та не тайм-аут маршруту.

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

<a name="uo-getwalkmounttimer-3-прибрати-додане-уповільнення---клас-сценарію"></a>
#### 3. Прибрати додане уповільнення - клас сценарію

**Параметри та порядок виконання:**

- previous порівнюється з 200 мс. Встановлюється стандартний інтервал, три інші режими зберігаються. Персонаж нікуди не рухається від виклику.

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

<a name="uo-getwalkunmounttimer-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetWalkUnmountTimer();
```

Показує налаштований інтервал одного кроку ходьби пішки у мілісекундах. Корисна для перевірки режиму, оцінки часу та збереження налаштувань перед тимчасовим уповільненням.

<a name="uo-getwalkunmounttimer-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-getwalkunmounttimer-повернене-значення"></a>
### Повернене значення

int від 400 до 2000 включно — налаштований інтервал у мілісекундах. За замовчуванням 400. Це число часу, не true/false, не ID і не кількість пройдених клітин.

<a name="uo-getwalkunmounttimer-поведінка"></a>
### Поведінка

- Налаштування стосується режиму ходьби пішки. Стандартне та мінімально дозволене значення - 400 мс; верхня межа - 2000 мс. Інші три режими мають окремі налаштування.
- Це локальний інтервал руху персонажа, а не ping, FPS, тайм-аут пошуку шляху або виміряна тривалість серверного кроку. Збільшення числа уповільнює рух; Зменшення нижче стандартного інтервалу не прискорює надсилання пакетів.
- Команда сама не починає рух, не сідає на їздову тварину і не змінює режим ходьби/бігу. Режим вибирається під час руху; заданий сервером режим швидкості та політ також враховуються клієнтом.
- Налаштування є загальним для руху цього клієнта: його можуть використовувати ручне керування, маршрут карти та інші скрипти. Тимчасово змінюючи її, збережіть колишнє значення та відновіть після операції; не змінюйте один режим одночасно з кількох процедур.
- Поворот та відхилений крок відрізняються від звичайного переміщення. Серверне підтвердження, затримки зв'язку та перешкоди можуть збільшити фактичний час. Клієнт не відправляє серію прискорених кроків, щоб наздогнати пропущені кадри.
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

<a name="uo-getwalkunmounttimer-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getwalkunmounttimer-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetWalkUnmountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getwalkunmounttimer-1-перевірити-поточний-інтервал--прямий-скрипт"></a>
#### 1. Перевірити поточний інтервал – прямий скрипт

**Параметри та порядок виконання:**

- UO.GetWalkUnmountTimer() викликається без аргументів. delayMs - інтервал саме ходьби пішки; інші режими тут не вимірюються.

```csharp
var delayMs = UO.GetWalkUnmountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="uo-getwalkunmounttimer-2-оцінити-внесок-затримок-у-короткий-маршрут--функція-сценарію"></a>
#### 2. Оцінити внесок затримок у короткий маршрут – функція сценарію

**Параметри та порядок виконання:**

- steps = 5 - кількість кроків для оцінки, а не параметр команди. Множення дає лише вклад налаштованих затримок; це не обіцянка часу прибуття та не тайм-аут маршруту.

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

<a name="uo-getwalkunmounttimer-3-прибрати-додане-уповільнення---клас-сценарію"></a>
#### 3. Прибрати додане уповільнення - клас сценарію

**Параметри та порядок виконання:**

- previous порівнюється з 400 мс. Встановлюється стандартний інтервал, три інші режими зберігаються. Персонаж нікуди не рухається від виклику.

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

<a name="uo-ismoving-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.IsMoving();
```

Перевіряє рух свого персонажа.

<a name="uo-ismoving-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-ismoving-повернене-значення"></a>
### Повернене значення

int bool (1/0): 1 - активний автоматичний Pathfinder або в черзі персонажа ще є кроки; 0 - обидва відсутні або персонаж не завантажений. Це не підтвердження досягнення мети та не кількість кроків.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-ismoving-поведінка"></a>
### Поведінка

- Читаються вже отримані локальні дані. Запит не відкриває статус і не змушує сервер надіслати оновлення. Після смерті, переходу на карту або видалення об'єкта значення можуть змінитися між двома викликами.
- Це функції читання: надання результату змінної зберігає знімок. Воно не змінює характеристику персонажа. Імена нечутливі до регістру; використовуйте саме показану форму з необхідною кількістю аргументів.

<a name="uo-ismoving-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-ismoving-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.IsMoving();
UO.Print("IsMoving: " + Convert.ToString(result));
```

<a name="uo-ismoving-1-перевірити-власний-стан--прямий-скрипт"></a>
#### 1. Перевірити власний стан – прямий скрипт

**Параметри та порядок виконання:**

- Порожні дужки читають self. active — число 1 або 0; текст повідомлення є прикладом обробки гілок.
- 1 - активний автоматичний Pathfinder або у черзі персонажа ще є кроки; 0 — обидва відсутні або персонаж не завантажений. Це не підтвердження досягнення мети та не кількість кроків.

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

<a name="uo-ismoving-2-перевірка-наявності-символу-є-функцією-сценарію"></a>
#### 2. Перевірка наявності символу є функцією сценарію

**Параметри та порядок виконання:**

- У команди немає аргументу об'єкта: навіть після Exists (self) вона читає лише власний стан.
- Exists(self) перевіряє завантаженість гравця окремо від запитуваного прапора. Між перевірками світ може змінитися.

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

<a name="uo-ismoving-3-помітити-зміну-стану-без-нескінченного-очікування--клас-сценарію"></a>
#### 3. Помітити зміну стану без нескінченного очікування – клас сценарію

**Параметри та порядок виконання:**

- Два виклики без аргументів читають self; UO.Wait(500) - пауза півсекунди.
- Порівнюються два знімки прапора. Перехід між знімками може бути пропущений; це не передплата всіх серверних подій.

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

<a name="uo-isrunning-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.IsRunning(object? arg0);
```

Перевіряє прапор бігу у останньому відомому напрямку mobile.

<a name="uo-isrunning-параметри"></a>
### Параметри

- `id` — Обов'язковий serial/ID конкретного об'єкта: int, hex-рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відкриває. Аргумент обов'язковий; для себе передайте self.
- `ObjID` — Обов'язковий serial/ID конкретного об'єкта: int, hex-рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відкриває. Аргумент обов'язковий; для себе передайте self.
- `MobID` — Обов'язковий serial/ID конкретного об'єкта: int, hex-рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відкриває. Аргумент обов'язковий; для себе передайте self.

<a name="uo-isrunning-повернене-значення"></a>
### Повернене значення

int 1 - завантажений mobile має ознаку Direction.Running. int 0 — ознака відсутня, об'єкт не є mobile, невідомий чи видалений. Останній прапор бігу може залишитися після зупинки. Це не активність маршруту, не швидкість і не кількість кроків, що залишилися. Для руху self також використовуйте Moving().

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-isrunning-поведінка"></a>
### Поведінка

- Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.
- Результат відноситься до моменту читання. Після UO.Wait або іншої дії об'єкт та його прапори можуть змінитися.
- Останній прапор бігу може залишитися після зупинки. Це не активність маршруту, не швидкість і не кількість кроків, що залишилися. Для руху self використовуйте також Moving().

<a name="uo-isrunning-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-isrunning-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.IsRunning("self");
UO.Print("IsRunning: " + Convert.ToString(result));
```

<a name="uo-isrunning-1-перевірити-власний-стан--прямий-скрипт"></a>
#### 1. Перевірити власний стан – прямий скрипт

**Параметри та порядок виконання:**

- Аргумент self явно вибирає свого персонажа. state — лише 1/0.
- Останній прапор бігу може залишитися після зупинки. Це не активність маршруту, не швидкість і не кількість кроків, що залишилися. Для руху self використовуйте також Moving().

```csharp
var state = UO.IsRunning("self");
var moving = UO.Moving();
UO.Print("Running flag: " + Convert.ToString(state));
UO.Print("Self movement active: " + Convert.ToString(moving));
```

<a name="uo-isrunning-2-перевірити-вибраного-mobile---функція-сценарію"></a>
#### 2. Перевірити вибраного mobile - функція сценарію

**Параметри та порядок виконання:**

- IsNpc виключає предмет та невідомий об'єкт. target зберігає один serial, а не живе посилання на змінний lasttarget.
- Результат відноситься до поля Direction. Running. Дані оновлюються лише після отримання відповідного стану клієнтом.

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

<a name="uo-isrunning-3-порівняти-стан-до-та-після-паузи--клас-сценарію"></a>
#### 3. Порівняти стан до та після паузи – клас сценарію

**Параметри та порядок виконання:**

- UO.Wait(500) - пауза в мілісекундах. Після неї окремо перевіряється, що mobile ще існує.
- Порівнюються два знімки. Проміжні зміни можуть бути пропущені, і це не безперервна передплата серверних подій.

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

<a name="uo-laststepquseddoor-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.LastStepQUsedDoor();
dynamic UO.LastStepQUsedDoor(object? arg0);
```

Читає або вручну змінює позначку спроби відкриття дверей останньою командою StepQ.

<a name="uo-laststepquseddoor-параметри"></a>
### Параметри

- `value` — Необов'язкове ціле. З аргументом зберігається це число; без аргументу виконується читання.

<a name="uo-laststepquseddoor-повернене-значення"></a>
### Повернене значення

int - збережена позначка. Звичайний StepQ скидає її в 0 і при включеному moveOpenDoor записує результат TryOpenDoorForStep: при 1 при виявленій спробі, 0 інакше. Ручна форма припускає й інші числа. Це не serial двері та не підтвердження її відкриття.

<a name="uo-laststepquseddoor-поведінка"></a>
### Поведінка

- Перевірка не читає стан дверей із сервера. Резервний виклик OpenDoor не змінює нульову позначку.
- У разі ранньої відмови StepQ через з'єднання/витривалість скидання ще не виконується, тому може залишитися попереднє значення.
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

<a name="uo-laststepquseddoor-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-laststepquseddoor-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.LastStepQUsedDoor();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-laststepquseddoor-1-прочитати-позначку--прямий-скрипт"></a>
#### 1. Прочитати позначку — прямий скрипт

**Параметри та порядок виконання:**

- Без аргументів читається збережене число.
- Не використовуйте його як ID для UseObject.

```csharp
UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
```

<a name="uo-laststepquseddoor-2-скинути-перед-спробою-кроку--функція-сценарію"></a>
#### 2. Скинути перед спробою кроку – функція сценарію

**Параметри та порядок виконання:**

- value=0 очищає колишню позначку. direction = 2 - E; run = false.
- Результат StepQ та позначка дверей мають різні значення.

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

<a name="uo-laststepquseddoor-3-зберегти-та-відновити-позначку--клас-сценарію"></a>
#### 3. Зберегти та відновити позначку – клас сценарію

**Параметри та порядок виконання:**

- previous - збережене значення.
- Ручне відновлення не виконує жодних дій із дверима.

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

<a name="uo-move-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Move();
```

Читає, чи є автоматичний маршрут, чи ще не завершені кроки персонажа.

<a name="uo-move-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-move-повернене-значення"></a>
### Повернене значення

int 1 - активний Pathfinder або в черзі анімації персонажа залишаються кроки; 0 — обидва відсутні або персонаж не завантажений. Не число кроків, результат досягнення попередньої мети і ознака утримання миші.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-move-поведінка"></a>
### Поведінка

- Команда лише читає стан. При ненульовому результаті оновлюється сумісний таймер TicksAnim. Враховуються й кроки, запитані мишею/клавішами, доки вони залишаються у черзі.
- Для зупинки автоматичного маршруту використовуйте MoverStop. MoveOff керує іншими, клавішними кроками.

<a name="uo-move-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-move-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Move();
UO.Print("Move: " + Convert.ToString(result));
```

<a name="uo-move-1-показати-стан---прямий-скрипт"></a>
#### 1. Показати стан - прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає.
- 0 не доводить, що мети досягнуто: маршрут міг бути скасований.

```csharp
UO.Print("Movement active or queued: " + Convert.ToString(UO.Move()));
```

<a name="uo-move-2-обмежено-дочекатися-зупинки--функція-сценарію"></a>
#### 2. Обмежено дочекатися зупинки – функція сценарію

**Параметри та порядок виконання:**

- 100 очікувань по 50 мс задають приблизну межу 5 секунд.
- Виконання цієї перевірки саме не запускає та не зупиняє рух.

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

<a name="uo-move-3-зупинити-активний-маршрут--клас-сценарію"></a>
#### 3. Зупинити активний маршрут – клас сценарію

**Параметри та порядок виконання:**

- Move() перевіряє активність, MoverStop() знімає маршрут.
- Вже надіслані пакети можуть ще підтверджуватись сервером.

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

<a name="uo-moveoff-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.MoveOff();
```

Забороняє сумісні кроки PMove.

<a name="uo-moveoff-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-moveoff-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає. Викликайте окремим рядком; це не true/false та не число кроків.

<a name="uo-moveoff-поведінка"></a>
### Поведінка

- Змінює прапор MoveEnabled у стані runtime. Це не універсальне блокування персонажа: NewMoveXY, MoveXYZ, Step і миша не керуються цим прапором.
- MoveOff не зупиняє вже працюючий Pathfinder; йому потрібна MoverStop.
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

<a name="uo-moveoff-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-moveoff-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.MoveOff");
UO.MoveOff();
```

<a name="uo-moveoff-1-змінити-роздільну-здатність-клавіш--прямий-скрипт"></a>
#### 1. Змінити роздільну здатність клавіш — прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає.
- Змінюється прапор PMove, без значення, що повертається.

```csharp
UO.MoveOff();
```

<a name="uo-moveoff-2-очевидно-дозволити-наступний-pmove---функція-сценарію"></a>
#### 2. Очевидно дозволити наступний PMove - функція сценарію

**Параметри та порядок виконання:**

- MoveOn включає клавішні кроки перед PMove; MoveOff вимикає після його звичайного завершення.
- Це послідовні команди; вимкнений прапор не є аварійною зупинкою всіх процедур.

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

<a name="uo-moveoff-3-вимкнути-кроки-та-окремо-зняти-автоматичний-маршрут--клас-сценарію"></a>
#### 3. Вимкнути кроки та окремо зняти автоматичний маршрут – клас сценарію

**Параметри та порядок виконання:**

- Дві команди керують різними механізмами руху.
- Move() читає автоматичний маршрут; не вважайте його перевіркою MoveEnabled.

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

<a name="uo-moveon-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.MoveOn();
```

Дозволяє сумісні клавіші PMove.

<a name="uo-moveon-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-moveon-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає. Викликайте окремим рядком; це не true/false та не число кроків.

<a name="uo-moveon-поведінка"></a>
### Поведінка

- Змінює прапор MoveEnabled у стані runtime. Це не універсальне блокування персонажа: NewMoveXY, MoveXYZ, Step і миша не керуються цим прапором.
- MoveOff не зупиняє вже працюючий Pathfinder; йому потрібна MoverStop.
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

<a name="uo-moveon-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-moveon-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.MoveOn");
UO.MoveOn();
```

<a name="uo-moveon-1-змінити-роздільну-здатність-клавіш--прямий-скрипт"></a>
#### 1. Змінити роздільну здатність клавіш — прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає.
- Змінюється прапор PMove, без значення, що повертається.

```csharp
UO.MoveOn();
```

<a name="uo-moveon-2-очевидно-дозволити-наступний-pmove---функція-сценарію"></a>
#### 2. Очевидно дозволити наступний PMove - функція сценарію

**Параметри та порядок виконання:**

- MoveOn включає клавішні кроки перед PMove; MoveOff вимикає після його звичайного завершення.
- Це послідовні команди; вимкнений прапор не є аварійною зупинкою всіх процедур.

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

<a name="uo-moveon-3-відновити-клавішний-рух-перед-pmove--клас-сценарію"></a>
#### 3. Відновити клавішний рух перед PMove – клас сценарію

**Параметри та порядок виконання:**

- MoveOn дозволяє сумісні клавіші PMove і не повертає значення. Результат переміщення перевіряється за координатами; MoveOn не керує всіма способами руху.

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

<a name="uo-movexy-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.MoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Переміщає персонажа до X/Y з п'ятьма обов'язковими параметрами та очікує на результат.

<a name="uo-movexy-параметри"></a>
### Параметри

- `Xdst` — Світова координата X призначення, 0..65535. Це не serial та не позиція всередині гампа.
- `x` — Світова координата X призначення, 0..65535. Це не serial та не позиція всередині гампа.
- `Ydst` - Світова координата Y призначення, 0..65535.
- `y` - Світова координата Y призначення, 0..65535.
- `Optimized` - true - звичайний режим пошуку та перевірки шляху вперед; false — зменшена евристика та перевірка найближчого кроку. false не вимикає обхід перешкод.
- `Accuracy` — Допуск X і Y у клітинах: обидва відхилення повинні вкладатися в нього. Значення обмежується діапазоном 0..20; 0 вимагає точних X/Y.
- `Running` — true/1 — запит бігу, false/0 — крок. Серверні затримки руху зберігаються; це не множник швидкості.

<a name="uo-movexy-повернене-значення"></a>
### Повернене значення

int 1 — наприкінці перевірки персонаж перебуває у заданому допуску X/Y/Z, зокрема коли був там до виклику. int 0 — неприпустимі координати, відмова запуску, недосягнута точка або умова зупинки, що спрацювала. Це не число кроків та не serial; при аварійному скасуванні процедура переривається замість звичайного повернення 0.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-movexy-поведінка"></a>
### Поведінка

- Повний маршрут A* будується до першого кроку, короткими порціями між оновленнями клієнта. За Optimized=true перевіряються наступні 4 клітинки шляху; за false — найближчий крок. Це перевірка вже розрахованого шляху, не дальність усього маршруту й не повзунки обходу під час руху мишею.
- Відмова сервера DenyWalk або нова перешкода запитує перерахунок від поточної позиції після завершення черги кроків. Число повторів та частота перерахунку обмежені; відсутність шляху може завершити рух з 0.
- Маршрут належить процедурі, що запустила: її аварійна зупинка скасовує автоматичний шлях, що залишився. Якщо інший запуск або користувач замінив маршрут, скасування колишнього власника новий маршрут не торкається. Вже надіслані кроки не відгукуються.
- SetBadLocation та SetBadObject застосовуються як знімок заборон поточного runtime при запуску маршруту. Вони зберігаються за його внутрішньому перерахунку. Зміна чи очищення списків впливає на наступний маршрут, а не переписує той, що вже виконується.
- Після прийняття запиту, виклик чекає на потоці скрипта. Початковий пошук та перерахунок виконуються на ігровому потоці порціями: максимум 32 розкриття вузлів та м'який бюджет близько 1 мс за порцію. Одна складна перевірка клітки чи читання картки може перевищити цей бюджет. Між порціями клієнт продовжує оновлення; повний ліміт пошуку залишається 10000 вузлів.
- timeout відраховується після прийняття запиту та включає наступні порції пошуку та перерахунку. stopOnStuck не вважає працюючий пошук застряганням персонажа; після завершення планування відсутність змін позиції знову враховується. Підсумковий 1/0 перевіряє фактичні координати, а не лише готовність шляху.
- Результат враховує локальну позицію клієнта; наступна серверна корекція все ще можлива. Запуск конкуруючих команд руху із різних процедур змінює загальний маршрут персонажа.
- Налаштування moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost і moveBetweenTwoCorners впливають на виконання. Явні avoidMobiles/openDoors замінюють відповідні значення для цього дзвінка.
- Результат 0 не повідомляє точну причину. Перевіряйте координати, з'єднання, витривалість та журнал; не повторюйте рух нескінченно без UO.Wait та ліміту спроб.
- Цільовий Z береться під час виклику, допуск Z=255. Для додаткових обмежень використовуйте NewMoveXY; для вибору висоти - MoveXYZ.
- Основний bridge фіксує номер запиту, екземпляри гравця/Pathfinder/карти та індекс картки. Новий запит, зміна контексту або остаточна відмова дають 0; Перевірка повторюється після читання координат та останнього callback. Timeout, maxSteps та callback=0 зупиняють лише збережений запит, не новий чужий маршрут. Тимчасовий Blocked при ще активному відновленні не втрачає володіння: очікування продовжується. Для зовнішнього legacy-bridge без IApiMovementOwnershipBridge збережено колишній сумісний механізм.
- Загальний Pathfinder зберігає до 8 тимчасових заборон спрямованості X/Y/Z на 2000 мс, лише якщо відхилений рух відповідного активного запиту. Ротація, невідома послідовність, повторна синхронізація та старий/чужий запит не створюють такої заборони. Новий зовнішній запит і втрата контексту карти/програвача очищає їх. Пошук завантаженої геометрії намагається обійти перехід; це не знання всіх перешкод на сервері. Без зміни X/Y/Z гравця дозволено внутрішні перерахунки до 8 з паузою щонайменше 40 мс. Немає повного шляху або цей бюджет вичерпано – маршрут закінчується. Потім завдання координат завершується після обробки поданих кроків; mobile-Follow може повторити спробу через затримку.

<a name="uo-movexy-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-movexy-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.MoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movexy-1-точна-точка-пішки--прямий-скрипт"></a>
#### 1. Точна точка пішки — прямий скрипт

**Параметри та порядок виконання:**

- Xdst - дві клітини на схід; Ydst не змінюється.
- Optimized = true, Accuracy = 0, Running = false. Виклик повертає результат після завершення.

```csharp
var ok = UO.MoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false);
UO.Print(Convert.ToString(ok));
```

<a name="uo-movexy-2-підійти-до-обєкта--функція-сценарію"></a>
#### 2. Підійти до об'єкта – функція сценарію

**Параметри та порядок виконання:**

- Xdst/Ydst читаються з вибраного об'єкта; він має бути об'єктом світу, не предметом усередині контейнера.
- Accuracy=1 дозволяє стати поруч; Running = true. Висота не обмежується цим викликом.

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

<a name="uo-movexy-3-тимчасово-задати-мінімальну-витривалість--клас-сценарію"></a>
#### 3. Тимчасово задати мінімальну витривалість – клас сценарію

**Параметри та порядок виконання:**

- Ціль 1445/1690 замініть своєю. Поріг витривалості визначається окремим налаштуванням, не шостим параметром MoveXY.
- Після нормального повернення вихідне значення відновлюється. При аварійному перериванні подальші рядки не виконуються.

<a name="uo-movexy-стандартна-швидкість-руху"></a>
### Стандартна швидкість руху

Мінімальний інтервал кроку: пішки — ходьба 400 мс, біг 200 мс; верхи - ходьба 200 мс, біг 100 мс.

Це стандартні межі клієнта, а не автоматично визначені налаштування вашого шарда. Серверні режими швидкості й політ враховуються окремо. Таймери скрипта можуть уповільнити рух, але не зменшити ці межі.

Кроки, маршрути, Follow, керування мишею/клавішами та карта використовують загальну чергу персонажа. Заміна маршруту, поворот або корекція позиції сервером не скасовують паузу, що залишилася після запиту кроку. Після затримки немає прискореної серії компенсації пропущених кадрів. Очікування підтвердження, перешкоди та поганий зв'язок можуть сповільнити рух.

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

<a name="uo-movexyz-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.MoveXYZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.MoveXYZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.MoveXYZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.MoveXYZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
int UO.MoveXYZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
```

Переміщає персонажа до точки світу з окремими допусками по горизонталі та висоті.

<a name="uo-movexyz-параметри"></a>
### Параметри

- `x` — Обов'язковий int: світова координата X призначення, 0..65535, на поточній карті. Чи не координата гампа.
- `y` — Обов'язковий int: світова координата Y призначення, 0..65535, на поточній карті.
- `z` — Обов'язковий int: цільова світова висота -128..127. Це висота поверхні, а чи не номер поверху.
- `accuracyXY` - Обов'язковий int. Допуск X і Y в клітинах: обидва відхилення повинні вкладатися в нього. Значення обмежується діапазоном 0..20; 0 вимагає точних X/Y.
- `accuracyZ` - Обов'язковий int. Допуск висоти: abs(фактична Z - необхідна Z), обмежується 0..255. Нуль потребує точної висоти; 255 практично відключає обмеження Z.
- `running` - Обов'язковий логічний прапор. true/1 — запит бігу, false/0 — крок. Серверні затримки руху зберігаються; це не множник швидкості.
- `timeout` — необов'язкова межа очікування в мілісекундах; відсутній аргумент, 0 та негативне значення означають відсутність цієї додаткової межі. Відлік починається після ухвалення маршруту до виконання; це не жорстка межа тривалості всього виклику разом із підготовкою маршруту.
- `maxSteps` — Необов'язкова межа помічених змін позиції, не мережних пакетів. 0/негативне/відсутність — без цього ліміту. Між опитуваннями може пройти кілька кроків, тому це не точний лічильник клітин.
- `avoidMobiles` — Необов'язковий прапор: true забороняє прохід крізь персонажів, що враховуються; false дозволяє спробу. Без аргументу використовується moveThroughNPC. Сервер може заборонити прохід.
- `openDoors` — Необов'язковий прапор відчинення дверей по дорозі. Без аргументу використовується moveOpenDoor; true не надає доступу до замкнених дверей.

<a name="uo-movexyz-повернене-значення"></a>
### Повернене значення

int 1 — наприкінці перевірки персонаж перебуває у заданому допуску X/Y/Z, зокрема коли був там до виклику. int 0 — неприпустимі координати, відмова запуску, недосягнута точка або умова зупинки, що спрацювала. Це не число кроків та не serial; при аварійному скасуванні процедура переривається замість звичайного повернення 0.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-movexyz-поведінка"></a>
### Поведінка

- Як працює, крок 1: перевіряє координати, налаштовані умови з'єднання та витривалості. Якщо персонаж вже знаходиться в межах accuracyXY і accuracyZ, відразу повертає 1 без нового маршруту.
- Крок 2: будує маршрут на поточній карті з урахуванням висоти поверхні, перешкод та вибраних умов проходу. Режим Optimized тут включений усередині команди; передавати такий параметр у MoveXYZ не потрібно.
- Крок 3: запускає ходьбу або біг за маршрутом і чекає на результат у поточній процедурі. Рядок після дзвінка виконується після його завершення; інтерфейс клієнта продовжує працювати.
- Крок 4: у разі відмови кроку або нової перешкоди клієнт може перерахувати маршрут від поточного положення. Спроби обмежені. При тайм-ауті або досягненні ліміту переміщень, що спостерігаються, за межами мети рух зупиняється з 0.
- Крок 5: після закінчення руху порівнює фактичні X/Y/Z клієнта з метою. Потрібні одночасно abs(X-x)<=accuracyXY, abs(Y-y)<=accuracyXY и abs(Z-z)<=accuracyZ. Наприклад, для мети 1279/540/20 з допусками 1 і 2 підходять X =1278..1280, Y=539..541, Z=18..22.
- Мінімальна форма містить шість аргументів: UO.MoveXYZ(1279,540,20,1,2,true). Додаткові аргументи додаються праворуч у порядку timeout, maxSteps, avoidMobiles, openDoors. Щоб вказати openDoors, потрібно передати попередні позиції; порожні місця між комами не підтримуються.
- На відміну від NewMoveXY: MoveXYZ отримує цільову висоту третім аргументом. У NewMoveXY третій аргумент - Optimized; передавати туди висоту не можна. Callback у MoveXYZ цього runtime відсутня.
- Маршрут належить процедурі, що запустила: її аварійна зупинка скасовує автоматичний шлях, що залишився. Якщо інший запуск або користувач замінив маршрут, скасування колишнього власника новий маршрут не торкається. Вже надіслані кроки не відгукуються.
- SetBadLocation та SetBadObject застосовуються як знімок заборон поточного runtime при запуску маршруту. Вони зберігаються за його внутрішньому перерахунку. Зміна чи очищення списків впливає на наступний маршрут, а не переписує той, що вже виконується.
- Після прийняття запиту, виклик чекає на потоці скрипта. Початковий пошук та перерахунок виконуються на ігровому потоці порціями: максимум 32 розкриття вузлів та м'який бюджет близько 1 мс за порцію. Одна складна перевірка клітки чи читання картки може перевищити цей бюджет. Між порціями клієнт продовжує оновлення; повний ліміт пошуку залишається 10000 вузлів.
- timeout відраховується після прийняття запиту та включає наступні порції пошуку та перерахунку. stopOnStuck не вважає працюючий пошук застряганням персонажа; після завершення планування відсутність змін позиції знову враховується. Підсумковий 1/0 перевіряє фактичні координати, а не лише готовність шляху.
- Результат враховує локальну позицію клієнта; наступна серверна корекція все ще можлива. Запуск конкуруючих команд руху із різних процедур змінює загальний маршрут персонажа.
- Налаштування moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost і moveBetweenTwoCorners впливають на виконання. Явні avoidMobiles/openDoors замінюють відповідні значення для цього дзвінка.
- Результат 0 не повідомляє точну причину. Перевіряйте координати, з'єднання, витривалість та журнал; не повторюйте рух нескінченно без UO.Wait та ліміту спроб.
- Основний bridge фіксує номер запиту, екземпляри гравця/Pathfinder/карти та індекс картки. Новий запит, зміна контексту або остаточна відмова дають 0; Перевірка повторюється після читання координат та останнього callback. Timeout, maxSteps та callback=0 зупиняють лише збережений запит, не новий чужий маршрут. Тимчасовий Blocked при ще активному відновленні не втрачає володіння: очікування продовжується. Для зовнішнього legacy-bridge без IApiMovementOwnershipBridge збережено колишній сумісний механізм.
- Загальний Pathfinder зберігає до 8 тимчасових заборон спрямованості X/Y/Z на 2000 мс, лише якщо відхилений рух відповідного активного запиту. Ротація, невідома послідовність, повторна синхронізація та старий/чужий запит не створюють такої заборони. Новий зовнішній запит і втрата контексту карти/програвача очищає їх. Пошук завантаженої геометрії намагається обійти перехід; це не знання всіх перешкод на сервері. Без зміни X/Y/Z гравця дозволено внутрішні перерахунки до 8 з паузою щонайменше 40 мс. Немає повного шляху або цей бюджет вичерпано – маршрут закінчується. Потім завдання координат завершується після обробки поданих кроків; mobile-Follow може повторити спробу через затримку.

<a name="uo-movexyz-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-movexyz-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, false);
UO.Print("MoveXYZ: " + Convert.ToString(result));
```

<a name="uo-movexyz-1-сусідна-клітка-на-тій-самій-висоті--прямий-скрипт"></a>
#### 1. Сусідна клітка на тій самій висоті — прямий скрипт.

**Параметри та порядок виконання:**

- x/y/z - цільова точка. accuracyXY=0 та accuracyZ=0 вимагають точної позиції.
- running = false - ходьба. Якщо сусідня поверхня має іншу висоту, результат може бути 0.

```csharp
var ok = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, false);
UO.Print(Convert.ToString(ok));
```

<a name="uo-movexyz-2-підійти-до-точки-на-потрібній-висоті-та-перевірити-результат--функція-сценарію"></a>
#### 2. Підійти до точки на потрібній висоті та перевірити результат – функція сценарію

**Параметри та порядок виконання:**

- Підготовка: персонаж має бути у грі, а точка має існувати на поточній карті. 1279/540/20 — навчальні координати: замініть їх своєю доступною точкою, включаючи реальну висоту поверхні.
- 1. destinationX=1279 - перший аргумент, світова координата X мети.
- 2. destinationY=540 - другий аргумент, світова координата Y мети.
- 3. destinationZ=20 - третій аргумент, висота. Команда має знайти прохід чи сходи; значення 20 саме собою не переносить поверх.
- 4. accuracyXY=1 дозволяє закінчити в межах однієї клітини за кожною горизонтальною координатою. Діагонально сусідня клітка теж підходить.
- 5. accuracyZ=2 дозволяє висоту від 18 до 22 включно. Збіг X/Y на іншому поверсі недостатньо для успіху.
- 6. running=true просить біг. Для ходьби замініть true на false.
- 7. timeout=8000 обмежує очікування після старту маршруту вісьмома секундами. Після цього часу, поки рух ще йде, команда зупиняє його і повертає 0.
- 8. maxSteps=100 обмежує кількість помічених змін позиції. Це не точна кількість пройдених клітин: між опитуваннями може виконатися кілька кроків.
- 9. avoidMobiles=true забороняє прохід крізь персонажів, що враховуються при розрахунку маршруту.
- 10. openDoors=true дозволяє спробувати відчиняти двері по дорозі. Замкнені двері або обмеження сервера цей прапор не оминає.
- reached отримує int 1 або 0 після завершення дзвінка. if reached == 1 виконує гілку успіху; else обробляє недосягнення мети без нескінченного повторення команди.
- Останній рядок виводить поточні X/Y/Z для перевірки. Під час аварійної зупинки процедури подальші рядки, включаючи цей висновок, не виконуються.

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

<a name="uo-movexyz-3-біг-із-лімітами-та-забороною-відчиняти-двері--клас-сценарію"></a>
#### 3. Біг із лімітами та забороною відчиняти двері — клас сценарію

**Параметри та порядок виконання:**

- x/y/z=1445/1690/0; accuracyXY=1, accuracyZ=3; running=true.
- timeout=5000, maxSteps=60 спостережуваних переміщень, avoidMobiles=true та openDoors=false.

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

<a name="uo-movexyz-4-готова-функція-з-коментарями-всередині-скрипта--прямий-скрипт"></a>
#### 4. Готова функція з коментарями всередині скрипта – прямий скрипт

**Параметри та порядок виконання:**

- Рядки з # — коментарі C#: вони зберігаються під час копіювання та не виконуються. Приклад містить обидві необхідні частини: функцію GoToPoint і процедуру Main, що запускається.
- Усі шість параметрів GoToPoint передаються у MoveXYZ без зміни. Чотири додаткові параметри задані всередині функції: 8000 мс, 100 спостережуваних змін позиції, обхід персонажів та відчинення дверей.
- Для цілі 1279/540/20 з допусками 1/2 підходять X =1278..1280, Y=539..541, Z=18..22. Крапка на іншій висоті за межами 18..22 не вважається досягнутою.
- Це обгортка над справжньою командою, а не друга реалізація пошуку шляху на скрипті. Вона не викликає зайвого GetPathArray і не запускає нескінченні повторні спроби. При недосягненні процедура, що викликає, отримує 0 і сама вибирає подальшу дію.

<a name="uo-movexyz-стандартна-швидкість-руху"></a>
### Стандартна швидкість руху

Мінімальний інтервал кроку: пішки — ходьба 400 мс, біг 200 мс; верхи - ходьба 200 мс, біг 100 мс.

Це стандартні межі клієнта, а не автоматично визначені налаштування вашого шарда. Серверні режими швидкості й політ враховуються окремо. Таймери скрипта можуть уповільнити рух, але не зменшити ці межі.

Кроки, маршрути, Follow, керування мишею/клавішами та карта використовують загальну чергу персонажа. Заміна маршруту, поворот або корекція позиції сервером не скасовують паузу, що залишилася після запиту кроку. Після затримки немає прискореної серії компенсації пропущених кадрів. Очікування підтвердження, перешкоди та поганий зв'язок можуть сповільнити рух.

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

<a name="uo-moverstop-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.MoverStop();
```

Зупиняє автоматичний маршрут Pathfinder.

<a name="uo-moverstop-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-moverstop-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає. Викликайте окремим рядком; це не true/false та не число кроків.

<a name="uo-moverstop-поведінка"></a>
### Поведінка

- Знімає локальний автоматичний рух. Вже надіслані кроки та серверні підтвердження не відгукуються.
- Це не TerminateAll: виконання інших рядків скрипту та інших процедур продовжується.

<a name="uo-moverstop-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-moverstop-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.MoverStop");
UO.MoverStop();
```

<a name="uo-moverstop-1-зняти-маршрут--прямий-скрипт"></a>
#### 1. Зняти маршрут – прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає.
- Команда не повертає коду успіху.

```csharp
UO.MoverStop();
```

<a name="uo-moverstop-2-зупинити-лише-за-активного-маршруту--функція-сценарію"></a>
#### 2. Зупинити лише за активного маршруту — функція сценарію

**Параметри та порядок виконання:**

- Move() читає автоматичний рух.
- Print – локальне повідомлення скрипта; воно не є підтвердженням сервера.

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

<a name="uo-moverstop-3-припинити-рух-та-перевірити-позицію--клас-сценарію"></a>
#### 3. Припинити рух та перевірити позицію – клас сценарію

**Параметри та порядок виконання:**

- UO.Wait=100 мс дає клієнту обробити чергові події.
- Після зупинки координати читаються окремо; затримка не гарантує отримання всіх підтверджень мережі.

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

<a name="uo-moving-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Moving();
```

Перевіряє рух свого персонажа.

<a name="uo-moving-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-moving-повернене-значення"></a>
### Повернене значення

int bool (1/0): 1 - активний автоматичний Pathfinder або в черзі персонажа ще є кроки; 0 - обидва відсутні або персонаж не завантажений. Це не підтвердження досягнення мети та не кількість кроків.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-moving-поведінка"></a>
### Поведінка

- Читаються вже отримані локальні дані. Запит не відкриває статус і не змушує сервер надіслати оновлення. Після смерті, переходу на карту або видалення об'єкта значення можуть змінитися між двома викликами.
- Це функції читання: надання результату змінної зберігає знімок. Воно не змінює характеристику персонажа. Імена нечутливі до регістру; використовуйте саме показану форму з необхідною кількістю аргументів.

<a name="uo-moving-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-moving-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Moving();
UO.Print("Moving: " + Convert.ToString(result));
```

<a name="uo-moving-1-перевірити-власний-стан--прямий-скрипт"></a>
#### 1. Перевірити власний стан – прямий скрипт

**Параметри та порядок виконання:**

- Порожні дужки читають self. active — число 1 або 0; текст повідомлення є прикладом обробки гілок.
- 1 - активний автоматичний Pathfinder або у черзі персонажа ще є кроки; 0 — обидва відсутні або персонаж не завантажений. Це не підтвердження досягнення мети та не кількість кроків.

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

<a name="uo-moving-2-перевірка-наявності-символу-є-функцією-сценарію"></a>
#### 2. Перевірка наявності символу є функцією сценарію

**Параметри та порядок виконання:**

- У команди немає аргументу об'єкта: навіть після Exists (self) вона читає лише власний стан.
- Exists(self) перевіряє завантаженість гравця окремо від запитуваного прапора. Між перевірками світ може змінитися.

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

<a name="uo-moving-3-помітити-зміну-стану-без-нескінченного-очікування--клас-сценарію"></a>
#### 3. Помітити зміну стану без нескінченного очікування – клас сценарію

**Параметри та порядок виконання:**

- Два виклики без аргументів читають self; UO.Wait(500) - пауза півсекунди.
- Порівнюються два знімки прапора. Перехід між знімками може бути пропущений; це не передплата всіх серверних подій.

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

<a name="uo-newmovexy-c-сигнатури"></a>
### C#-сигнатури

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

Переміщає персонажа до X/Y, чекає закінчення та перевіряє досягнення мети; підтримує додаткові обмеження та callback.

<a name="uo-newmovexy-параметри"></a>
### Параметри

- `Xdst` — Світова координата X призначення, 0..65535. Це не serial та не позиція всередині гампа.
- `x` — Світова координата X призначення, 0..65535. Це не serial та не позиція всередині гампа.
- `Ydst` - Світова координата Y призначення, 0..65535.
- `y` - Світова координата Y призначення, 0..65535.
- `Optimized` - true - звичайний режим пошуку та перевірки шляху вперед; false — зменшена евристика та перевірка найближчого кроку. false не вимикає обхід перешкод.
- `Accuracy` — Допуск X і Y у клітинах: обидва відхилення повинні вкладатися в нього. Значення обмежується діапазоном 0..20; 0 вимагає точних X/Y.
- `Running` — true/1 — запит бігу, false/0 — крок. Серверні затримки руху зберігаються; це не множник швидкості.
- `timeout` — необов'язкова межа очікування в мілісекундах; відсутній аргумент, 0 та негативне значення означають відсутність цієї додаткової межі.
- `maxSteps` — Необов'язкова межа помічених змін позиції, не мережних пакетів. 0/негативне/відсутність — без цього ліміту. Між опитуваннями може пройти кілька кроків, тому це не точний лічильник клітин.
- `maxDistance` — Необов'язкова межа вихідної відстані max(abs(dx),abs(dy)) до мети. 0/відсутність відключають його. Це не дозволене відхилення при обході та не довжина знайденого шляху.
- `AccuracyZ` — Допуск висоти: abs(фактична Z - потрібна Z), обмежується 0..255. Нуль потребує точної висоти; 255 практично відключає обмеження Z. Для NewMoveXY цільовий Z дорівнює Z персонажа під час виклику; за промовчанням допуск 255.
- `avoidMobiles` — Необов'язковий прапор: true забороняє прохід крізь персонажів, що враховуються; false дозволяє спробу. Без аргументу використовується moveThroughNPC. Сервер може заборонити прохід.
- `openDoors` — Необов'язковий прапор відчинення дверей по дорозі. Без аргументу використовується moveOpenDoor; true не надає доступу до замкнених дверей.
- `stopOnStuck` — true завершує рух з 0, якщо після планування приблизно 1000 мс не змінювалися X/Y/Z. Активні порції пошуку та перерахунку скидають цей таймер; окремий timeout продовжує діяти. За замовчуванням false.

<a name="uo-newmovexy-повернене-значення"></a>
### Повернене значення

int 1 — наприкінці перевірки персонаж перебуває у заданому допуску X/Y/Z, зокрема коли був там до виклику. int 0 — неприпустимі координати, відмова запуску, недосягнута точка або умова зупинки, що спрацювала. Це не число кроків та не serial; при аварійному скасуванні процедура переривається замість звичайного повернення 0.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-newmovexy-поведінка"></a>
### Поведінка

- Повний маршрут A* будується до першого кроку, короткими порціями між оновленнями клієнта. За Optimized=true перевіряються наступні 4 клітинки шляху; за false — найближчий крок. Це перевірка вже розрахованого шляху, не дальність усього маршруту й не повзунки обходу під час руху мишею.
- Відмова сервера DenyWalk або нова перешкода запитує перерахунок від поточної позиції після завершення черги кроків. Число повторів та частота перерахунку обмежені; відсутність шляху може завершити рух з 0.
- Маршрут належить процедурі, що запустила: її аварійна зупинка скасовує автоматичний шлях, що залишився. Якщо інший запуск або користувач замінив маршрут, скасування колишнього власника новий маршрут не торкається. Вже надіслані кроки не відгукуються.
- SetBadLocation та SetBadObject застосовуються як знімок заборон поточного runtime при запуску маршруту. Вони зберігаються за його внутрішньому перерахунку. Зміна чи очищення списків впливає на наступний маршрут, а не переписує той, що вже виконується.
- Після прийняття запиту, виклик чекає на потоці скрипта. Початковий пошук та перерахунок виконуються на ігровому потоці порціями: максимум 32 розкриття вузлів та м'який бюджет близько 1 мс за порцію. Одна складна перевірка клітки чи читання картки може перевищити цей бюджет. Між порціями клієнт продовжує оновлення; повний ліміт пошуку залишається 10000 вузлів.
- timeout відраховується після прийняття запиту та включає наступні порції пошуку та перерахунку. stopOnStuck не вважає працюючий пошук застряганням персонажа; після завершення планування відсутність змін позиції знову враховується. Підсумковий 1/0 перевіряє фактичні координати, а не лише готовність шляху.
- Результат враховує локальну позицію клієнта; наступна серверна корекція все ще можлива. Запуск конкуруючих команд руху із різних процедур змінює загальний маршрут персонажа.
- Налаштування moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost і moveBetweenTwoCorners впливають на виконання. Явні avoidMobiles/openDoors замінюють відповідні значення для цього дзвінка.
- Результат 0 не повідомляє точну причину. Перевіряйте координати, з'єднання, витривалість та журнал; не повторюйте рух нескінченно без UO.Wait та ліміту спроб.
- Основний bridge фіксує номер запиту, екземпляри гравця/Pathfinder/карти та індекс картки. Новий запит, зміна контексту або остаточна відмова дають 0; Перевірка повторюється після читання координат та останнього callback. Timeout, maxSteps та callback=0 зупиняють лише збережений запит, не новий чужий маршрут. Тимчасовий Blocked при ще активному відновленні не втрачає володіння: очікування продовжується. Для зовнішнього legacy-bridge без IApiMovementOwnershipBridge збережено колишній сумісний механізм.
- Загальний Pathfinder зберігає до 8 тимчасових заборон спрямованості X/Y/Z на 2000 мс, лише якщо відхилений рух відповідного активного запиту. Ротація, невідома послідовність, повторна синхронізація та старий/чужий запит не створюють такої заборони. Новий зовнішній запит і втрата контексту карти/програвача очищає їх. Пошук завантаженої геометрії намагається обійти перехід; це не знання всіх перешкод на сервері. Без зміни X/Y/Z гравця дозволено внутрішні перерахунки до 8 з паузою щонайменше 40 мс. Немає повного шляху або цей бюджет вичерпано – маршрут закінчується. Потім завдання координат завершується після обробки поданих кроків; mobile-Follow може повторити спробу через затримку.

Callback кроку у C# явно реєструється через RegisterStepCallback(name, Func<int,int,int,bool>) або Func<int,int,int,int>. Координати x/y/z передаються як int; false/0 зупиняє маршрут, true/ненульове число продовжує. Реєстрація діє у поточному виконанні та звільняється разом із ним.

<a name="uo-newmovexy-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-newmovexy-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.NewMoveXY((UO.GetX() + 3), UO.GetY(), true, 0, false);
UO.Print("NewMoveXY: " + Convert.ToString(result));
```

<a name="uo-newmovexy-1-дійти-до-сусідньої-точки-та-перевірити-результат--прямий-скрипт"></a>
#### 1. Дійти до сусідньої точки та перевірити результат — прямий скрипт

**Параметри та порядок виконання:**

- x/y - світова мета; Optimized=true, Accuracy=0 вимагають точних X/Y, Running=false задає ходьбу.
- ok — int 1 або 0, а не кількість пройдених клітин. Ціль повинна бути доступна на поточній карті.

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

<a name="uo-newmovexy-2-біг-з-межею-часу-та-відстані--функція-сценарію"></a>
#### 2. Біг з межею часу та відстані – функція сценарію

**Параметри та порядок виконання:**

- 1445/1690 - приклад мети; Accuracy=1 дозволяє зупинку поряд. Running = true. StepCallback=0 відключає callback.
- timeout=5000 мс; maxSteps=100 спостережуваних переміщень; maxDistance=30 перевіряється від вихідної точки.
- AccuracyZ=255 не вимагає поверху; avoidMobiles=true, openDoors=true, stopOnStuck=true включають ці умови.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.NewMoveXY(1445, 1690, true, 1, true, 0, 5000, 100, 30, 255, true, true, true);
    UO.Print("Move result: " + Convert.ToString(ok));
    return null;
}
```

<a name="uo-newmovexy-3-перевіряти-витривалість-у-callback---клас-сценарію"></a>
#### 3. Перевіряти витривалість у callback - клас сценарію

**Параметри та порядок виконання:**

- StepCallback="AfterStep" отримує три координати. Реєстрація RegisterStepCallback пов'язує ім'я з bool-делегатом. При Stamina <= 10 він повертає false і припиняє рух; true продовжує маршрут.
- timeout=5000 мс обмежує очікування. Callback викликається після поміченого зміни, а чи не гарантовано кожен мережевий крок; не виконуйте в ньому довге очікування або новий маршрут.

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

<a name="uo-newmovexy-4-gotopoint-повний-код-допоміжної-функції-та-main---прямий-скрипт"></a>
#### 4. GoToPoint: повний код допоміжної функції та Main - прямий скрипт

**Параметри та порядок виконання:**

- GoToPoint — допоміжна функція цього прикладу. Її чотири параметри x/y/accuracy/running описані над оголошенням функції; повне тіло функції знаходиться в тому ж копіюваному блоці.
- Main обчислює ціль і викликає GoToPoint. Вона додає optimized=true, callback=0, timeout=8000 та maxSteps=100, викликає NewMoveXY один раз і передає повернутий int назад у Main.
- NewMoveXY є вбудованою командою клієнта. Її пошук A*, перевірка прохідності та обробка серверних кроків реалізовані в клієнті, а не додаткових прихованих процедур цього скрипту.
- У цьому прикладі callback вимкнено. Якщо в іншому прикладі задається ім'я callback або викликається додаткова функція скрипта, її визначення також має бути наведене цілком.
- У C# перевіряйте if (reached != 0); числовий результат 0 означає неуспіх. Пряме порівняння int з bool неприпустиме. Аварійне скасування перериває виконання і має повертати false.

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

<a name="uo-opendoor-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.OpenDoor();
```

Запитує відчинення дверей перед персонажем.

<a name="uo-opendoor-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-opendoor-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-opendoor-поведінка"></a>
### Поведінка

- OpenDoor викликає GameActions.OpenDoor через Invoke. Serial двері не приймається; пошук та правила відкриття належать GameActions/серверу.
- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

<a name="uo-opendoor-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-opendoor-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.OpenDoor");
UO.OpenDoor();
```

<a name="uo-opendoor-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує відчинення дверей перед персонажем.

```csharp
UO.OpenDoor();
```

<a name="uo-opendoor-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- OpenDoor викликає GameActions.OpenDoor через Invoke. Serial двері не приймається; пошук та правила відкриття належать GameActions/серверу.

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

<a name="uo-opendoor-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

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

<a name="uo-pmove-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.PMove(object? arg0, object? arg1);
void UO.PMove(object? arg0, object? arg1, object? arg2);
```

Сумісна команда руху до X/Y через окремі клавішні кроки з межею 30 секунд.

<a name="uo-pmove-параметри"></a>
### Параметри

- `targetX` - Цільовий світовий X.
- `x` - Цільовий світовий X.
- `targetY` - Цільовий світовий Y.
- `y` - Цільовий світовий Y.
- `z` - Третій сумісний аргумент приймається, але ігнорується. Використовуйте MoveXYZ для контролю висоти.

<a name="uo-pmove-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає. Викликайте окремим рядком; це не true/false та не число кроків.

<a name="uo-pmove-поведінка"></a>
### Поведінка

- Це простий рух у бік мети з паузою 75 мс між спробами, без повноцінного пошуку обходу. Для нових сценаріїв із перешкодами використовуйте NewMoveXY.
- Якщо за 30 секунд не досягнуто точних X/Y, виводиться повідомлення. З результату void не можна здобути успіх; порівнюйте координати.
- MoveOff забороняє клавішні кроки цієї команди, MoveOn знову дозволяє. PMove при вимкненому русі все одно може чекати до краю.

<a name="uo-pmove-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-pmove-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.PMove");
UO.PMove((UO.GetX() + 1), UO.GetY());
```

<a name="uo-pmove-1-пройти-сусідню-клітинку---прямий-скрипт"></a>
#### 1. Пройти сусідню клітинку - прямий скрипт

**Параметри та порядок виконання:**

- x/y задають призначення. MoveOn дозволяє клавішні кроки.
- PMove не повертає число: позиція читається окремо.

```csharp
var x = UO.GetX() + 1;
var y = UO.GetY();
UO.MoveOn();
UO.PMove(x, y);
UO.Print("X=" + Convert.ToString(UO.GetX()));
```

<a name="uo-pmove-2-перевірити-результат-за-координатами--функція-сценарію"></a>
#### 2. Перевірити результат за координатами – функція сценарію

**Параметри та порядок виконання:**

- 1445/1690 замініть доступною точкою.
- Перевірка порівнює обидві координати; Unit не підходить для if UO.PMove(...).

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

<a name="uo-pmove-3-сумісна-форма-з-третім-аргументом--клас-сценарію"></a>
#### 3. Сумісна форма з третім аргументом – клас сценарію

**Параметри та порядок виконання:**

- X/Y збігаються з поточними, тому йти не потрібно.
- z=20 ігнорується та не піднімає на верхній поверх. Для цього потрібний MoveXYZ із реальною точкою сходів.

<a name="uo-pmove-стандартна-швидкість-руху"></a>
### Стандартна швидкість руху

Мінімальний інтервал кроку: пішки — ходьба 400 мс, біг 200 мс; верхи - ходьба 200 мс, біг 100 мс.

Це стандартні межі клієнта, а не автоматично визначені налаштування вашого шарда. Серверні режими швидкості й політ враховуються окремо. Таймери скрипта можуть уповільнити рух, але не зменшити ці межі.

Кроки, маршрути, Follow, керування мишею/клавішами та карта використовують загальну чергу персонажа. Заміна маршруту, поворот або корекція позиції сервером не скасовують паузу, що залишилася після запиту кроку. Після затримки немає прискореної серії компенсації пропущених кадрів. Очікування підтвердження, перешкоди та поганий зв'язок можуть сповільнити рух.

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

<a name="uo-predicteddirection-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.PredictedDirection();
```

Читає прогнозовану сторону напряму після вже поставлених у чергу кроків персонажа.

<a name="uo-predicteddirection-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-predicteddirection-повернене-значення"></a>
### Повернене значення

int напрямки 0..7, без біта бігу. 0 - північ чи відсутність персонажа.

<a name="uo-predicteddirection-поведінка"></a>
### Поведінка

- Тільки показана у синтаксисі функція UO без аргументів. Немає параметрів target, serial, type, мети, дистанції або timeout. Число не bool, ID або запис tile: 1 не означає досягнення мети.
- GetEndPosition читає X/Y/Z/напрямок останнього вже доданого Mobile.Step. При порожній черзі читає поточне положення/напрямок персонажа. Це читання O(1): крок не витягується, рух та пакет не відправляються, маршрут не розраховується, досягнення команда не чекає.
- Напрямки світу: 0 північ, 1 північний схід, 2 схід, 3 південний схід, 4 південь, 5 південний захід, 6 захід, 7 північний захід. Ізометричний екран. Direction.Mask прибирає прапор бігу; швидкість не повертається.
- Це локальний прогноз, що не підтверджене прибуття. Нові/завершені кроки, відмова сервера, очищення черги або телепорт можуть його змінити. Окремі виклики компонентів не є атомарними; збіг X не доводить збіг Y/Z або підтвердження сервера.
- Invoke виконує читання на ігровому потоці; з робочого потоку очікується обробка запиту менеджером. Скасування скрипта перериває очікування. Паузи та додаткові запити мережі не додаються.
- Зовнішні реалізації IApiBridge без IPredictedMovementBridge зберігають запасне читання поточних координат/напряму. Classic UO реалізує інтерфейс з урахуванням черги.

<a name="uo-predicteddirection-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-predicteddirection-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.PredictedDirection();
UO.Print("PredictedDirection: " + Convert.ToString(result));
```

<a name="uo-predicteddirection-1-прочитати-один-компонент---прямий-скрипт"></a>
#### 1. Прочитати один компонент - прямий скрипт

**Параметри та порядок виконання:**

- predicted зберігає один виклик без аргументів; Convert.ToString форматує число для журналу.

```csharp
var predicted = UO.PredictedDirection();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predicteddirection-2-спостерігати-зміну-прогнозу--функція-сценарію"></a>
#### 2. Спостерігати зміну прогнозу – функція сценарію

**Параметри та порядок виконання:**

- UO.Wait(100) призупиняє приклад на 100 мс. before і after можуть збігтися навіть за проміжному русі; ці читання рух не запускають.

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

<a name="uo-predicteddirection-3-повна-функція-порівняння---клас-сценарію"></a>
#### 3. Повна функція порівняння - клас сценарію

**Параметри та порядок виконання:**

- expected - приклад координати/висоти/напряму, не аргумент нативної команди. PredictionEquals перевіряє UO.Self(), читає значення один раз і повертає 1 (умова виконано) при рівності, інакше 0 (умова не виконано). Весь код функції показано нижче Main. Збіг одного компонента означає прибуття.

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

<a name="uo-predictedx-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.PredictedX();
```

Читає прогнозовану координату X після вже поставлених у чергу кроків персонажа.

<a name="uo-predictedx-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-predictedx-повернене-значення"></a>
### Повернене значення

int X у клітинках картки. 0 - допустима координата або відсутність персонажа.

<a name="uo-predictedx-поведінка"></a>
### Поведінка

- Тільки показана у синтаксисі функція UO без аргументів. Немає параметрів target, serial, type, мети, дистанції або timeout. Число не bool, ID або запис tile: 1 не означає досягнення мети.
- GetEndPosition читає X/Y/Z/напрямок останнього вже доданого Mobile.Step. При порожній черзі читає поточне положення/напрямок персонажа. Це читання O(1): крок не витягується, рух та пакет не відправляються, маршрут не розраховується, досягнення команда не чекає.
- X і Y — координати світу/карти, не пікселі гампа контейнера. Z — висота, не номер поверху. Повертається один компонент, не масив і не кінцева ціль усього маршруту.
- Це локальний прогноз, що не підтверджене прибуття. Нові/завершені кроки, відмова сервера, очищення черги або телепорт можуть його змінити. Окремі виклики компонентів не є атомарними; збіг X не доводить збіг Y/Z або підтвердження сервера.
- Invoke виконує читання на ігровому потоці; з робочого потоку очікується обробка запиту менеджером. Скасування скрипта перериває очікування. Паузи та додаткові запити мережі не додаються.
- Зовнішні реалізації IApiBridge без IPredictedMovementBridge зберігають запасне читання поточних координат/напряму. Classic UO реалізує інтерфейс з урахуванням черги.

<a name="uo-predictedx-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-predictedx-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.PredictedX();
UO.Print("PredictedX: " + Convert.ToString(result));
```

<a name="uo-predictedx-1-прочитати-один-компонент---прямий-скрипт"></a>
#### 1. Прочитати один компонент - прямий скрипт

**Параметри та порядок виконання:**

- predicted зберігає один виклик без аргументів; Convert.ToString форматує число для журналу.

```csharp
var predicted = UO.PredictedX();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predictedx-2-спостерігати-зміну-прогнозу--функція-сценарію"></a>
#### 2. Спостерігати зміну прогнозу – функція сценарію

**Параметри та порядок виконання:**

- UO.Wait(100) призупиняє приклад на 100 мс. before і after можуть збігтися навіть за проміжному русі; ці читання рух не запускають.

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

<a name="uo-predictedx-3-повна-функція-порівняння---клас-сценарію"></a>
#### 3. Повна функція порівняння - клас сценарію

**Параметри та порядок виконання:**

- expected - приклад координати/висоти/напряму, не аргумент нативної команди. PredictionEquals перевіряє UO.Self(), читає значення один раз і повертає 1 (умова виконано) при рівності, інакше 0 (умова не виконано). Весь код функції показано нижче Main. Збіг одного компонента означає прибуття.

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

<a name="uo-predictedy-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.PredictedY();
```

Читає прогнозовану координату Y після вже поставлених у чергу кроків персонажа.

<a name="uo-predictedy-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-predictedy-повернене-значення"></a>
### Повернене значення

int Y у клітинках картки. 0 - допустима координата або відсутність персонажа.

<a name="uo-predictedy-поведінка"></a>
### Поведінка

- Тільки показана у синтаксисі функція UO без аргументів. Немає параметрів target, serial, type, мети, дистанції або timeout. Число не bool, ID або запис tile: 1 не означає досягнення мети.
- GetEndPosition читає X/Y/Z/напрямок останнього вже доданого Mobile.Step. При порожній черзі читає поточне положення/напрямок персонажа. Це читання O(1): крок не витягується, рух та пакет не відправляються, маршрут не розраховується, досягнення команда не чекає.
- X і Y — координати світу/карти, не пікселі гампа контейнера. Z — висота, не номер поверху. Повертається один компонент, не масив і не кінцева ціль усього маршруту.
- Це локальний прогноз, що не підтверджене прибуття. Нові/завершені кроки, відмова сервера, очищення черги або телепорт можуть його змінити. Окремі виклики компонентів не є атомарними; збіг X не доводить збіг Y/Z або підтвердження сервера.
- Invoke виконує читання на ігровому потоці; з робочого потоку очікується обробка запиту менеджером. Скасування скрипта перериває очікування. Паузи та додаткові запити мережі не додаються.
- Зовнішні реалізації IApiBridge без IPredictedMovementBridge зберігають запасне читання поточних координат/напряму. Classic UO реалізує інтерфейс з урахуванням черги.

<a name="uo-predictedy-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-predictedy-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.PredictedY();
UO.Print("PredictedY: " + Convert.ToString(result));
```

<a name="uo-predictedy-1-прочитати-один-компонент---прямий-скрипт"></a>
#### 1. Прочитати один компонент - прямий скрипт

**Параметри та порядок виконання:**

- predicted зберігає один виклик без аргументів; Convert.ToString форматує число для журналу.

```csharp
var predicted = UO.PredictedY();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predictedy-2-спостерігати-зміну-прогнозу--функція-сценарію"></a>
#### 2. Спостерігати зміну прогнозу – функція сценарію

**Параметри та порядок виконання:**

- UO.Wait(100) призупиняє приклад на 100 мс. before і after можуть збігтися навіть за проміжному русі; ці читання рух не запускають.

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

<a name="uo-predictedy-3-повна-функція-порівняння---клас-сценарію"></a>
#### 3. Повна функція порівняння - клас сценарію

**Параметри та порядок виконання:**

- expected - приклад координати/висоти/напряму, не аргумент нативної команди. PredictionEquals перевіряє UO.Self(), читає значення один раз і повертає 1 (умова виконано) при рівності, інакше 0 (умова не виконано). Весь код функції показано нижче Main. Збіг одного компонента означає прибуття.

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

<a name="uo-predictedz-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.PredictedZ();
```

Читає прогнозовану висоту Z після поставлених у чергу кроків персонажа.

<a name="uo-predictedz-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-predictedz-повернене-значення"></a>
### Повернене значення

int Z, знакова висота - 128..127; негативне значення зберігається. 0 - допустима висота або відсутність персонажа.

<a name="uo-predictedz-поведінка"></a>
### Поведінка

- Тільки показана у синтаксисі функція UO без аргументів. Немає параметрів target, serial, type, мети, дистанції або timeout. Число не bool, ID або запис tile: 1 не означає досягнення мети.
- GetEndPosition читає X/Y/Z/напрямок останнього вже доданого Mobile.Step. При порожній черзі читає поточне положення/напрямок персонажа. Це читання O(1): крок не витягується, рух та пакет не відправляються, маршрут не розраховується, досягнення команда не чекає.
- X і Y — координати світу/карти, не пікселі гампа контейнера. Z — висота, не номер поверху. Повертається один компонент, не масив і не кінцева ціль усього маршруту.
- Це локальний прогноз, що не підтверджене прибуття. Нові/завершені кроки, відмова сервера, очищення черги або телепорт можуть його змінити. Окремі виклики компонентів не є атомарними; збіг X не доводить збіг Y/Z або підтвердження сервера.
- Invoke виконує читання на ігровому потоці; з робочого потоку очікується обробка запиту менеджером. Скасування скрипта перериває очікування. Паузи та додаткові запити мережі не додаються.
- Зовнішні реалізації IApiBridge без IPredictedMovementBridge зберігають запасне читання поточних координат/напряму. Classic UO реалізує інтерфейс з урахуванням черги.

<a name="uo-predictedz-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-predictedz-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.PredictedZ();
UO.Print("PredictedZ: " + Convert.ToString(result));
```

<a name="uo-predictedz-1-прочитати-один-компонент---прямий-скрипт"></a>
#### 1. Прочитати один компонент - прямий скрипт

**Параметри та порядок виконання:**

- predicted зберігає один виклик без аргументів; Convert.ToString форматує число для журналу.

```csharp
var predicted = UO.PredictedZ();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predictedz-2-спостерігати-зміну-прогнозу--функція-сценарію"></a>
#### 2. Спостерігати зміну прогнозу – функція сценарію

**Параметри та порядок виконання:**

- UO.Wait(100) призупиняє приклад на 100 мс. before і after можуть збігтися навіть за проміжному русі; ці читання рух не запускають.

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

<a name="uo-predictedz-3-повна-функція-порівняння---клас-сценарію"></a>
#### 3. Повна функція порівняння - клас сценарію

**Параметри та порядок виконання:**

- expected - приклад координати/висоти/напряму, не аргумент нативної команди. PredictionEquals перевіряє UO.Self(), читає значення один раз і повертає 1 (умова виконано) при рівності, інакше 0 (умова не виконано). Весь код функції показано нижче Main. Збіг одного компонента означає прибуття.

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
