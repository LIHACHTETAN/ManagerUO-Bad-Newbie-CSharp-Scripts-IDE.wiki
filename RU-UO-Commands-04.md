# Команды UO 4

<a name="entry-api-uo-charactertitle"></a>

[Українська](UO-Commands-03#entry-api-uo-charactertitle) · [Русский](RU-UO-Commands-04#entry-api-uo-charactertitle) · [English](EN-UO-Commands-03#entry-api-uo-charactertitle) · [Deutsch](DE-UO-Commands-03#entry-api-uo-charactertitle) · [Français](FR-UO-Commands-03#entry-api-uo-charactertitle) · [Italiano](IT-UO-Commands-03#entry-api-uo-charactertitle) · [Español](ES-UO-Commands-03#entry-api-uo-charactertitle) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-charactertitle) · [日本語](JA-UO-Commands-03#entry-api-uo-charactertitle) · [한국어](KO-UO-Commands-03#entry-api-uo-charactertitle)

<a name="entry-api-uo-charactertitle-uocharactertitle"></a>
## UO.CharacterTitle

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-charactertitle-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.CharacterTitle();
```

Читает титул персонажа.

<a name="entry-api-uo-charactertitle-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-charactertitle-возвращает"></a>
### Возвращает

string — известное клиенту титул. Пустая строка означает пустое/неизвестное значение либо отсутствие объекта. Это не serial и не путь профиля. Игровое имя/титул не переводится по языку IDE.

<a name="entry-api-uo-charactertitle-поведение"></a>
### Поведение

- Читаются уже полученные локальные данные. Запрос не открывает status и не заставляет сервер прислать обновление. После смерти, перехода карты или удаления объекта значения могут измениться между двумя вызовами.
- C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-charactertitle-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-charactertitle-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.CharacterTitle();
UO.Print("CharacterTitle: " + Convert.ToString(result));
```

<a name="entry-api-uo-charactertitle-1-показать-текст-после-входа--прямой-скрипт"></a>
#### 1. Показать текст после входа — прямой скрипт

**Параметры и ход выполнения:**

- Параметров нет: читается self.
- Пустая строка обрабатывается явно; это не текст "0".

```csharp
var text = UO.CharacterTitle();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-charactertitle-2-добавить-текст-в-сообщение-журнала--функция-сценария"></a>
#### 2. Добавить текст в сообщение журнала — функция сценария

**Параметры и ход выполнения:**

- Читается свой персонаж, значение сохраняется строкой.
- Оператор + соединяет строки; Convert.ToString для этого результата не нужен.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.CharacterTitle();
    UO.Print("Player титул: " + text);
    return null;
}
```

<a name="entry-api-uo-charactertitle-3-сравнить-два-снимка--класс-сценария"></a>
#### 3. Сравнить два снимка — класс сценария

**Параметры и ход выполнения:**

- Оба вызова относятся к self; UO.Wait задаёт паузу 1000 мс.
- Различие может означать обновление данных либо выход из мира. Пример не меняет имя или титул.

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
        var previous = UO.CharacterTitle();
        await Delay(1000);
        var current = UO.CharacterTitle();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-charactertitle-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-charactertitle-uocharactertitle--uocharactertitle"></a>
#### `UO.CharacterTitle()` — `UO.CharacterTitle()`

**Параметры:** Параметров нет.

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [CharacterTitle]`](RU-Runtime-Helpers-2#helper-25f1a82d3cec42ab).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle`](RU-Runtime-Helpers-A#helper-a99463f681371ae4): `bridge.CharacterTitle`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.CharacterTitle
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddText`](RU-Runtime-Helpers-6#helper-69230d5b0add3341).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-checklos"></a>

[Українська](UO-Commands-04#entry-api-uo-checklos) · [Русский](RU-UO-Commands-04#entry-api-uo-checklos) · [English](EN-UO-Commands-03#entry-api-uo-checklos) · [Deutsch](DE-UO-Commands-03#entry-api-uo-checklos) · [Français](FR-UO-Commands-03#entry-api-uo-checklos) · [Italiano](IT-UO-Commands-03#entry-api-uo-checklos) · [Español](ES-UO-Commands-03#entry-api-uo-checklos) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-checklos) · [日本語](JA-UO-Commands-03#entry-api-uo-checklos) · [한국어](KO-UO-Commands-03#entry-api-uo-checklos)

<a name="entry-api-uo-checklos-uochecklos"></a>
## UO.CheckLOS

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-checklos-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.CheckLOS(object? xfrom, object? yfrom, object? zfrom, object? xto, object? yto, object? zto, object? worldNum);
```

Проверяет локальную проходимость линии между двумя точками карты через CheckPortableLineOfSight.

<a name="entry-api-uo-checklos-параметры"></a>
### Параметры

- `xfrom` — Исходный X: 0..65535.
- `yfrom` — Исходный Y: 0..65535.
- `zfrom` — Исходная Z, int.
- `xto` — Конечный X: 0..65535.
- `yto` — Конечный Y: 0..65535.
- `zto` — Конечная Z, int.
- `worldNum` — 0..255. Луч ненулевой длины читает только текущую загруженную _world.Map/World.Map: через CheckWorldStep нужны WorldNum == _world.MapIndex и живой Player.Pathfinder. Другой facet не загружается и не запрашивается; нет карты/персонажа/pathfinder либо шаг недоступен — 0. Исключение одинаковых X/Y пропускает весь цикл клеток: при X/Y в 0..65535, WorldNum в 0..255 и abs(Zfrom-Zto)<=20 возвращает 1 даже без загруженной карты или с другим номером карты. Это не доказательство геометрии или достижимости. Результат локальный, не решение LOS сервера.

<a name="entry-api-uo-checklos-возвращает"></a>
### Возвращает

int 1 — локальный луч достиг X/Y и конечная высота отличается от Zto не более чем на 20; 0 — недопустимые координаты, препятствие или предел проверки.

<a name="entry-api-uo-checklos-поведение"></a>
### Поведение

- Луч идёт алгоритмом Bresenham, максимум 4096 шагов. На каждой клетке учитываются BadLocations, CheckWorldStep и возвращённая высота.
- При LosOptions != 0 дополнительно используется CheckLosCell; бит 0x100 проверяет обе боковые клетки диагонали. Проверка локальной геометрии не удостоверяет правила LOS конкретного сервера и ничего не перемещает.
- Младший byte (value & 0xFF) выбирает алгоритм 1..4; другие значения младшего byte в CheckLosCell используют алгоритм 3. Алгоритмы 1/2 блокируют Wall и Impassable, 3 дополнительно NoShoot, а 4 включает NoShoot только с 0x200 и пропускает препятствия Window только с 0x400. Бит 0x100 дополнительно проверяет обе боковые клетки каждого диагонального шага луча при любом выбранном алгоритме. value=0 отключает дополнительные CheckLosCell/диагональные проверки, но BadLocations и CheckWorldStep остаются. Например 4+0x100+0x200+0x400 выбирает custom с тремя флагами; setter сохраняет исходный int, не нормализованный алгоритм.
- Луч ненулевой длины читает только текущую загруженную _world.Map/World.Map: через CheckWorldStep нужны WorldNum == _world.MapIndex и живой Player.Pathfinder. Другой facet не загружается и не запрашивается; нет карты/персонажа/pathfinder либо шаг недоступен — 0. Исключение одинаковых X/Y пропускает весь цикл клеток: при X/Y в 0..65535, WorldNum в 0..255 и abs(Zfrom-Zto)<=20 возвращает 1 даже без загруженной карты или с другим номером карты. Это не доказательство геометрии или достижимости. Результат локальный, не решение LOS сервера.
- CheckLosCell обходит загруженные Land/Static/Multi/Item одной клетки. Impassable Land блокирует при abs(rayZ-land.Z)<=20. Флаги Static/Multi/Item действуют только в диапазоне tile.Z-2 .. tile.Z+max(1,Height)+2; разрешённый custom Window пропускается до проверки Wall/Impassable/NoShoot. Луч X/Y использует Bresenham, максимум 4096 шагов; Z берётся из поверхностей CheckWorldStep, не интерполируется к Zto, конечный допуск высоты — 20.

<a name="entry-api-uo-checklos-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-checklos-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.CheckLOS(UO.X(), UO.Y(), UO.Z(), UO.X() + 1, UO.Y(), UO.Z(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-checklos-1-линия-на-текущей-клетке--прямой-скрипт"></a>
#### 1. Линия на текущей клетке — прямой скрипт

**Параметры и ход выполнения:**

- Одинаковые точки проходят при допустимых X/Y/map.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var visible = UO.CheckLOS(x,y,z,x,y,z,UO.WorldNum());
UO.Print(Convert.ToString(visible));
```

<a name="entry-api-uo-checklos-2-проверка-соседней-клетки--функция-сценария"></a>
#### 2. Проверка соседней клетки — функция сценария

**Параметры и ход выполнения:**

- Высота и проходимость соседней клетки читаются из локальной карты.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var clear = UO.CheckLOS(x, y, z, x + 1, y, z, UO.WorldNum());
    UO.Print(Convert.ToString(clear));
    return null;
}
```

<a name="entry-api-uo-checklos-3-недопустимая-координата--класс-сценария"></a>
#### 3. Недопустимая координата — класс сценария

**Параметры и ход выполнения:**

- Отрицательный X отклоняется с результатом 0 без прохода по карте.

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
        var clear = UO.CheckLOS(-1, 0, 0, 0, 0, 0, 0);
        UO.Print(Convert.ToString(clear));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-checklos-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-checklos-uochecklosxfrom-yfrom-zfrom-xto-yto-zto-worldnum--uochecklosanyanyanyanyanyanyany"></a>
#### `UO.CheckLOS(xfrom, yfrom, zfrom, xto, yto, zto, worldNum)` — `UO.CheckLOS(Any,Any,Any,Any,Any,Any,Any)`

**Параметры:** `xfrom` (Any), `yfrom` (Any), `zfrom` (Any), `xto` (Any), `yto` (Any), `zto` (Any), `worldNum` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-3#helper-3cd9c5950d82e4d6).
- [`InjectionScript.Runtime.InjectionApiUO.CheckPortableLineOfSight`](RU-Runtime-Helpers-3#helper-37be45f6071c39dd): `CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "checklos": return new InjectionValue(CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6)) ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-checklag"></a>

[Українська](UO-Commands-04#entry-api-uo-checklag) · [Русский](RU-UO-Commands-04#entry-api-uo-checklag) · [English](EN-UO-Commands-03#entry-api-uo-checklag) · [Deutsch](DE-UO-Commands-03#entry-api-uo-checklag) · [Français](FR-UO-Commands-03#entry-api-uo-checklag) · [Italiano](IT-UO-Commands-03#entry-api-uo-checklag) · [Español](ES-UO-Commands-03#entry-api-uo-checklag) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-checklag) · [日本語](JA-UO-Commands-03#entry-api-uo-checklag) · [한국어](KO-UO-Commands-03#entry-api-uo-checklag)

<a name="entry-api-uo-checklag-uochecklag"></a>
## UO.CheckLag

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-checklag-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.CheckLag();
dynamic UO.CheckLag(object? timeoutMS);
int UO.CheckLag(object? timeout, object? retries);
```

Проверяет, получен ли свежий ответ игрового сервера за отведённое время. Удобна перед продолжением скрипта после сетевой задержки.

<a name="entry-api-uo-checklag-параметры"></a>
### Параметры

- `timeout` — timeout / timeoutMS — время ожидания одной попытки в миллисекундах, преобразуется в int. Отрицательное значение ограничивается нулём. При 0 запрос может быть отправлен, но ожидания ответа нет; это не бесконечный тайм-аут.
- `timeoutMS` — timeout / timeoutMS — время ожидания одной попытки в миллисекундах, преобразуется в int. Отрицательное значение ограничивается нулём. При 0 запрос может быть отправлен, но ожидания ответа нет; это не бесконечный тайм-аут.
- `retries` — retries — ОБЩЕЕ число попыток, а не число дополнительных повторов. Преобразуется в int и ограничивается снизу единицей. Например, (250, 3) — до трёх попыток по 250 мс; успешный ответ завершает проверку раньше.

<a name="entry-api-uo-checklag-возвращает"></a>
### Возвращает

Числовой флаг int: 1 (условие выполнено) — свежий ответ получен; 0 (условие не выполнено) — запрос невозможен либо срок истёк. Однопараметрическая регистрация object? фактически возвращает этот int. Это не величина пинга и не число попыток.

<a name="entry-api-uo-checklag-поведение"></a>
### Поведение

- CheckLag() выполняет одну попытку с ожиданием до 10000 мс. CheckLag(timeoutMS) — одну попытку с указанным ожиданием. CheckLag(timeout, retries) повторяет проверку до успеха или исчерпания общего числа попыток.
- Ожидание задерживает вызывающий скрипт, а не подтверждает игровое действие. Команда не переподключается и не меняет настройки сети. Сервер может не отвечать на echo: неудача сама по себе не доказывает разрыв связи. Срок зависит также от планирования потоков; не вызывайте активную проверку на каждом кадре. Остановка скрипта прерывает ожидание.
- [UO.GetPing](RU-UO-Commands-15#entry-api-uo-getping) · [UO.CheckLag](RU-UO-Commands-04#entry-api-uo-checklag) · [UO.IsOnline](RU-UO-Commands-20#entry-api-uo-isonline)

<a name="entry-api-uo-checklag-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-checklag-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.CheckLag();
UO.Print("CheckLag: " + Convert.ToString(result));
```

<a name="entry-api-uo-checklag-1-checklag--1--прямой-скрипт"></a>
#### 1. CheckLag — 1 — прямой скрипт

**Параметры и ход выполнения:**

- Форма без параметров может ждать до 10 секунд. true означает свежий echo-ответ. Hiding вызывается отдельной командой и может быть отклонён игровой механикой.

```csharp
if (Truth(Truth(UO.CheckLag()) == true))
{
    UO.UseSkill("Hiding");
}
else
{
    UO.Print("No fresh server response");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-checklag-2-checklag--2--функция-сценария"></a>
#### 2. CheckLag — 2 — функция сценария

**Параметры и ход выполнения:**

- 250 — ожидание одной попытки, 3 — всего попыток. При успехе дальнейшие попытки не выполняются; при 0 скрипт не продолжает действие. Это не измерение пинга 250 мс и не три дополнительных повтора.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var responsive = UO.CheckLag(250, 3);
    if (Truth(responsive == 0))
    {
        UO.Print("No response after the allowed attempts");
        return null;
    }

    UO.Print("Fresh response received; the script can continue");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-checklag-3-checklag--3--класс-сценария"></a>
#### 3. CheckLag — 3 — класс сценария

**Параметры и ход выполнения:**

- CanContinue(timeoutMs, attempts) сначала проверяет UO.IsOnline, затем свежий ответ. false и 0 равнозначны именно для этого предиката. 500 мс и 2 попытки задаются отдельно; функция не запускает автоматическое переподключение.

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
        if (!(Truth(CanContinue(500, 2))))
        {
            return null;
        }

        UO.UseSkill("Hiding");
        return null;
    }

    dynamic CanContinue(dynamic timeoutMs, dynamic attempts)
    {
        if (Truth(Truth(UO.IsOnline()) == false))
        {
            return false;
        }

        return Truth(Truth(UO.CheckLag(timeoutMs, attempts)) == true);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-checklag-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-checklag-uochecklag--uochecklag"></a>
#### `UO.CheckLag()` — `UO.CheckLag()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.CheckLag`](RU-Runtime-Helpers-5#helper-5b8ef4d5ca9a4cd5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](RU-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(10_000)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int CheckLag() => bridge.CheckLag(10_000);
```

<a name="entry-api-uo-checklag-uochecklagtimeoutms--uochecklagany"></a>
#### `UO.CheckLag(timeoutMS)` — `UO.CheckLag(Any)`

**Параметры:** `timeoutMS` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-8#helper-80a2a28531973060).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](RU-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(Arg(0, 10_000))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, 10_000)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "checklag": return new InjectionValue(bridge.CheckLag(Arg(0, 10_000)));
```

<a name="entry-api-uo-checklag-uochecklagtimeout-retries--uochecklaganyany"></a>
#### `UO.CheckLag(timeout, retries)` — `UO.CheckLag(Any,Any)`

**Параметры:** `timeout` (Any), `retries` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.CheckLag`](RU-Runtime-Helpers-7#helper-756e27fce6e13197).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](RU-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(timeoutMs)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int CheckLag(InjectionValue timeout, InjectionValue retries)

        {

            int timeoutMs = Math.Max(0, NumberConversions.ToInt(timeout));

            int attempts = Math.Max(1, NumberConversions.ToInt(retries));

            for (int attempt = 0; attempt < attempts; attempt++)

            {

                if (bridge.CheckLag(timeoutMs) != 0)

                    return 1;

            }

            return 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-circletrans"></a>

[Українська](UO-Commands-04#entry-api-uo-circletrans) · [Русский](RU-UO-Commands-04#entry-api-uo-circletrans) · [English](EN-UO-Commands-03#entry-api-uo-circletrans) · [Deutsch](DE-UO-Commands-03#entry-api-uo-circletrans) · [Français](FR-UO-Commands-03#entry-api-uo-circletrans) · [Italiano](IT-UO-Commands-03#entry-api-uo-circletrans) · [Español](ES-UO-Commands-03#entry-api-uo-circletrans) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-circletrans) · [日本語](JA-UO-Commands-03#entry-api-uo-circletrans) · [한국어](KO-UO-Commands-03#entry-api-uo-circletrans)

<a name="entry-api-uo-circletrans-uocircletrans"></a>
## UO.CircleTrans

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-circletrans-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.CircleTrans();
void UO.CircleTrans(object? enabled);
```

Читает или меняет настройку круга прозрачности активного профиля.

<a name="entry-api-uo-circletrans-параметры"></a>
### Параметры

- `enabled` — int: 0 выключает, любое ненулевое значение включает. Без аргумента настройка только читается.

<a name="entry-api-uo-circletrans-возвращает"></a>
### Возвращает

Без аргумента int 1/0; форма с аргументом возвращает null.

<a name="entry-api-uo-circletrans-поведение"></a>
### Поведение

- Чтение при отсутствии профиля даёт 0. Запись при отсутствии профиля печатает ошибку; при наличии профиля меняет UseCircleOfTransparency и сохраняет профиль. Это визуальная настройка клиента.

<a name="entry-api-uo-circletrans-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-circletrans-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.CircleTrans();
UO.Print("CircleTrans: " + Convert.ToString(result));
```

<a name="entry-api-uo-circletrans-1-прочитать-настройку--прямой-скрипт"></a>
#### 1. Прочитать настройку — прямой скрипт

**Параметры и ход выполнения:**

- Чтение не меняет профиль.

```csharp
var enabled = UO.CircleTrans();
UO.Print(Convert.ToString(enabled));
```

<a name="entry-api-uo-circletrans-2-включить-прозрачность--функция-сценария"></a>
#### 2. Включить прозрачность — функция сценария

**Параметры и ход выполнения:**

- Запись сохраняет включённый круг прозрачности.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CircleTrans(1);
    return null;
}
```

<a name="entry-api-uo-circletrans-3-восстановить-прежнее-значение--класс-сценария"></a>
#### 3. Восстановить прежнее значение — класс сценария

**Параметры и ход выполнения:**

- Сохранённый флаг восстанавливается после временной смены настройки.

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
        var previous = UO.CircleTrans();
        UO.CircleTrans(0);
        UO.CircleTrans(previous);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-circletrans-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-circletrans-uocircletrans--uocircletrans"></a>
#### `UO.CircleTrans()` — `UO.CircleTrans()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.CircleTrans`](RU-Runtime-Helpers-E#helper-e00f11bc787f52de).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`](RU-Runtime-Helpers-F#helper-f82f7b8c0202ae8a): `bridge.CircleTrans()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int CircleTrans() => bridge.CircleTrans();
```

<a name="entry-api-uo-circletrans-uocircletransenabled--uocircletransinteger"></a>
#### `UO.CircleTrans(enabled)` — `UO.CircleTrans(Integer)`

**Параметры:** `enabled` (Integer)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.CircleTrans`](RU-Runtime-Helpers-D#helper-d60653e1e790917d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`](RU-Runtime-Helpers-5#helper-5f9c3819d88f5ee7): `bridge.CircleTrans(enabled)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void CircleTrans(int enabled) => bridge.CircleTrans(enabled);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearbadlocationlist"></a>

[Українська](UO-Commands-04#entry-api-uo-clearbadlocationlist) · [Русский](RU-UO-Commands-04#entry-api-uo-clearbadlocationlist) · [English](EN-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [Français](FR-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [Español](ES-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [日本語](JA-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [한국어](KO-UO-Commands-03#entry-api-uo-clearbadlocationlist)

<a name="entry-api-uo-clearbadlocationlist-uoclearbadlocationlist"></a>
## UO.ClearBadLocationList

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-clearbadlocationlist-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ClearBadLocationList();
```

Удаляет все пары, сохранённые SetBadLocation.

<a name="entry-api-uo-clearbadlocationlist-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-clearbadlocationlist-возвращает"></a>
### Возвращает

void — возвращаемого значения нет. Вызывайте отдельной строкой; это не true/false и не число шагов.

<a name="entry-api-uo-clearbadlocationlist-поведение"></a>
### Поведение

- Не меняет карту, персонажей или препятствия на сервере. Очищается только прикладной список runtime.
- Уже полученный массив пути и снимок запретов идущего маршрута не изменяются. Для нового результата повторите запрос пути или запустите движение заново. Список SetBadObject очищается отдельно.

<a name="entry-api-uo-clearbadlocationlist-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-clearbadlocationlist-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ClearBadLocationList");
UO.ClearBadLocationList();
```

<a name="entry-api-uo-clearbadlocationlist-1-очистить-список--прямой-скрипт"></a>
#### 1. Очистить список — прямой скрипт

**Параметры и ход выполнения:**

- Параметров нет.
- Возвращаемого значения нет.

```csharp
UO.ClearBadLocationList();
```

<a name="entry-api-uo-clearbadlocationlist-2-начать-новый-набор-запретов--функция-сценария"></a>
#### 2. Начать новый набор запретов — функция сценария

**Параметры и ход выполнения:**

- Сначала удаляются прежние пары, затем добавляется новая.
- Это не физическое препятствие и не изменение клиентской карты.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearBadLocationList();
    UO.SetBadLocation(1445, 1690);
    return null;
}
```

<a name="entry-api-uo-clearbadlocationlist-3-повторить-расчёт-после-очистки--класс-сценария"></a>
#### 3. Повторить расчёт после очистки — класс сценария

**Параметры и ход выполнения:**

- Цель — четыре клетки восточнее, Optimized=true, Accuracy=0.
- Пустой массив после очистки может объясняться обычным препятствием или лимитом поиска.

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
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
        if (Truth(ArrayLength(path) == 0))
        {
            UO.Print("No complete path under current constraints");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearbadlocationlist-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-clearbadlocationlist-uoclearbadlocationlist--uoclearbadlocationlist"></a>
#### `UO.ClearBadLocationList()` — `UO.ClearBadLocationList()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-1#helper-14ef9787c740ea3e).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clearbadlocationlist": state.BadLocations.Clear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearbadobjectlist"></a>

[Українська](UO-Commands-04#entry-api-uo-clearbadobjectlist) · [Русский](RU-UO-Commands-04#entry-api-uo-clearbadobjectlist) · [English](EN-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [Français](FR-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [Español](ES-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [日本語](JA-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [한국어](KO-UO-Commands-03#entry-api-uo-clearbadobjectlist)

<a name="entry-api-uo-clearbadobjectlist-uoclearbadobjectlist"></a>
## UO.ClearBadObjectList

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-clearbadobjectlist-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ClearBadObjectList();
```

Удаляет все правила type/hue/radius, добавленные SetBadObject в текущем runtime.

<a name="entry-api-uo-clearbadobjectlist-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-clearbadobjectlist-возвращает"></a>
### Возвращает

void — возвращаемого значения нет. Вызывайте отдельной строкой; это не true/false и не число шагов.

<a name="entry-api-uo-clearbadobjectlist-поведение"></a>
### Поведение

- Параметров нет. Повторный вызов при пустом списке безопасен.
- Не очищает SetBadLocation и не убирает естественные препятствия. Новое движение или запрос пути использует очищенный список; ранее запущенный маршрут сохраняет собственный снимок.

<a name="entry-api-uo-clearbadobjectlist-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-clearbadobjectlist-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ClearBadObjectList");
UO.ClearBadObjectList();
```

<a name="entry-api-uo-clearbadobjectlist-1-сбросить-правила-предметов--прямой-скрипт"></a>
#### 1. Сбросить правила предметов — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет; вызов записывается отдельной строкой.
- Нет результата true/false и нет количества удалённых правил.

```csharp
UO.ClearBadObjectList();
```

<a name="entry-api-uo-clearbadobjectlist-2-заменить-набор-правил--функция-сценария"></a>
#### 2. Заменить набор правил — функция сценария

**Параметры и ход выполнения:**

- После очистки добавляется только type=0x398C любого цвета.
- Radius=2 исключает квадрат 5×5 вокруг подходящих предметов при следующем маршруте.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, -1, 2);
    return null;
}
```

<a name="entry-api-uo-clearbadobjectlist-3-пересчитать-путь-после-полного-сброса-прикладных-запретов--класс-сценария"></a>
#### 3. Пересчитать путь после полного сброса прикладных запретов — класс сценария

**Параметры и ход выполнения:**

- Два списка независимы: для сброса обоих вызываются обе команды.
- Три клетки восточнее — пример цели. Проходимость карты, высота и лимит поиска сохраняются; пустой массив остаётся допустимым результатом.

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
        UO.ClearBadObjectList();
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearbadobjectlist-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-clearbadobjectlist-uoclearbadobjectlist--uoclearbadobjectlist"></a>
#### `UO.ClearBadObjectList()` — `UO.ClearBadObjectList()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-8#helper-8c66bd14721298cc).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clearbadobjectlist": state.BadObjects.Clear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearchatuserignore"></a>

[Українська](UO-Commands-04#entry-api-uo-clearchatuserignore) · [Русский](RU-UO-Commands-04#entry-api-uo-clearchatuserignore) · [English](EN-UO-Commands-03#entry-api-uo-clearchatuserignore) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearchatuserignore) · [Français](FR-UO-Commands-03#entry-api-uo-clearchatuserignore) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearchatuserignore) · [Español](ES-UO-Commands-03#entry-api-uo-clearchatuserignore) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearchatuserignore) · [日本語](JA-UO-Commands-03#entry-api-uo-clearchatuserignore) · [한국어](KO-UO-Commands-03#entry-api-uo-clearchatuserignore)

<a name="entry-api-uo-clearchatuserignore-uoclearchatuserignore"></a>
## UO.ClearChatUserIgnore

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-clearchatuserignore-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ClearChatUserIgnore();
```

Удаляет все регистронезависимые фильтры имён отправителей JournalManager.

<a name="entry-api-uo-clearchatuserignore-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-clearchatuserignore-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="entry-api-uo-clearchatuserignore-поведение"></a>
### Поведение

- Удаление фильтров не удаляет записи истории и не отменяет текстовые фильтры AddJournalIgnore.

<a name="entry-api-uo-clearchatuserignore-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-clearchatuserignore-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ClearChatUserIgnore");
UO.ClearChatUserIgnore();
```

<a name="entry-api-uo-clearchatuserignore-1-очистить-состояние--прямой-скрипт"></a>
#### 1. Очистить состояние — прямой скрипт

**Параметры и ход выполнения:**

- Удаляет все регистронезависимые фильтры имён отправителей JournalManager.

```csharp
UO.ClearChatUserIgnore();
```

<a name="entry-api-uo-clearchatuserignore-2-очистить-после-настройки--функция-сценария"></a>
#### 2. Очистить после настройки — функция сценария

**Параметры и ход выполнения:**

- Снова разрешить отображение сообщений от имени Vendor.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddChatUserIgnore("Vendor");
    UO.ClearChatUserIgnore();
    return null;
}
```

<a name="entry-api-uo-clearchatuserignore-3-повторная-очистка--класс-сценария"></a>
#### 3. Повторная очистка — класс сценария

**Параметры и ход выполнения:**

- Очистка пустого набора допустима и не создаёт новую настройку.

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
        UO.ClearChatUserIgnore();
        UO.ClearChatUserIgnore();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearchatuserignore-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-clearchatuserignore-uoclearchatuserignore--uoclearchatuserignore"></a>
#### `UO.ClearChatUserIgnore()` — `UO.ClearChatUserIgnore()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-5#helper-55c3395fc29a09fc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearChatUserIgnore`](RU-Runtime-Helpers-D#helper-df67821e71bcc138): `bridge.ClearChatUserIgnore()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clearchatuserignore": bridge.ClearChatUserIgnore(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearclassmask"></a>

[Українська](UO-Commands-04#entry-api-uo-clearclassmask) · [Русский](RU-UO-Commands-04#entry-api-uo-clearclassmask) · [English](EN-UO-Commands-03#entry-api-uo-clearclassmask) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearclassmask) · [Français](FR-UO-Commands-03#entry-api-uo-clearclassmask) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearclassmask) · [Español](ES-UO-Commands-03#entry-api-uo-clearclassmask) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearclassmask) · [日本語](JA-UO-Commands-03#entry-api-uo-clearclassmask) · [한국어](KO-UO-Commands-03#entry-api-uo-clearclassmask)

<a name="entry-api-uo-clearclassmask-uoclearclassmask"></a>
## UO.ClearClassMask

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-clearclassmask-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.ClearClassMask();
int UO.ClearClassMask(object? name);
```

Удаляет одно пользовательское правило экипировки либо все правила текущего скриптового runtime. Полезно перед перенастройкой наборов или отключением временного приоритета.

<a name="entry-api-uo-clearclassmask-параметры"></a>
### Параметры

- `name` — Необязательное имя, переданное SetClassMask. Регистр не важен. Без аргументов удаляются все правила этого runtime. Это не строка приоритетов: "mage|tank" здесь недопустимо; удаляйте по одному или вызовите без аргументов.

<a name="entry-api-uo-clearclassmask-возвращает"></a>
### Возвращает

int — количество удалённых правил. С именем 1 означает удалено, 0 — такого правила не было. Без аргументов возвращается 0..N, не логический флаг. Поэтому общий результат сравнивайте с > 0, а не с true.

<a name="entry-api-uo-clearclassmask-поведение"></a>
### Поведение

- Не отменяет уже отправленную атаку и не останавливает скрипт. Не изменяет экипировку персонажей.
- После удаления имя остаётся неизвестным для следующего AttackNearest. Удалите его также из classMask или зарегистрируйте снова; неизвестное имя блокирует весь выбор.
- Чужие runtime и их правила не затрагиваются. Для обычного поиска без классов используйте classMask=-1, а не пустой набор обязательной одежды.

<a name="entry-api-uo-clearclassmask-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-clearclassmask-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.ClearClassMask();
UO.Print("ClearClassMask: " + Convert.ToString(result));
```

<a name="entry-api-uo-clearclassmask-1-удалить-временный-класс-и-использовать-оставшийся--прямой-скрипт"></a>
#### 1. Удалить временный класс и использовать оставшийся — прямой скрипт

**Параметры и ход выполнения:**

- Удаление не переключает оружие и не завершает бой. Оно меняет только дальнейшую классификацию.

```csharp
UO.SetClassMask("временный", 0x13B2);
UO.SetClassMask("основной", 0x1415);
UO.ClearClassMask("временный");
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "основной", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("main_enemy", enemy);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clearclassmask-2-пересоздать-все-правила-для-другой-задачи--функция-сценария"></a>
#### 2. Пересоздать все правила для другой задачи — функция сценария

**Параметры и ход выполнения:**

- removed — число удалённых правил. Новый набор создаётся в том же runtime, без перезапуска клиента.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetClassMask("старый_набор", 0x13B2);
    var removed = UO.ClearClassMask();
    UO.SetClassMask("новый_набор", 0x0F50);
    var enemy = UO.AttackNearest(5, 8, -1, 4, true, -1, "новый_набор", true, true);
    if (Truth(enemy != 0))
    {
        UO.AddObject("new_enemy", enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clearclassmask-3-сбросить-правила-и-перейти-к-обычной-ближайшей-цели--класс-сценария"></a>
#### 3. Сбросить правила и перейти к обычной ближайшей цели — класс сценария

**Параметры и ход выполнения:**

- Не передавайте удалённое имя: результат был бы 0. -1 отключает только одежду; остальные фильтры продолжают работать.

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
        UO.SetClassMask("по_одежде", 0x13C4);
        UO.ClearClassMask();
        var classes = -1;
        var enemy = UO.AttackNearest(5, 5, -1, 4, true, -1, classes, true, true);
        if (Truth(enemy != 0))
        {
            UO.AddObject("enemy_without_classes", enemy);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearclassmask-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-clearclassmask-uoclearclassmask--uoclearclassmask"></a>
#### `UO.ClearClassMask()` — `UO.ClearClassMask()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [ClearClassMask]`](RU-Runtime-Helpers-B#helper-b0630efda832f0ad).
- [`InjectionScript.Runtime.InjectionApiUO.ClearClassMask`](RU-Runtime-Helpers-0#helper-05e4c63b67c51d20): `ClearClassMask(null)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(ClearClassMask(null))
```

<a name="entry-api-uo-clearclassmask-uoclearclassmaskname--uoclearclassmaskany"></a>
#### `UO.ClearClassMask(name)` — `UO.ClearClassMask(Any)`

**Параметры:** `name` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [ClearClassMask]`](RU-Runtime-Helpers-4#helper-40c20bfd791b7655).
- [`InjectionScript.Runtime.InjectionApiUO.ClearClassMask`](RU-Runtime-Helpers-0#helper-05e4c63b67c51d20): `ClearClassMask(ReadClassName(args[0]))`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadClassName`](RU-Runtime-Helpers-F#helper-f745a2499208f808): `ReadClassName(args[0])`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(ClearClassMask(ReadClassName(args[0])))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearcontextmenu"></a>

[Українська](UO-Commands-04#entry-api-uo-clearcontextmenu) · [Русский](RU-UO-Commands-04#entry-api-uo-clearcontextmenu) · [English](EN-UO-Commands-03#entry-api-uo-clearcontextmenu) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearcontextmenu) · [Français](FR-UO-Commands-03#entry-api-uo-clearcontextmenu) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearcontextmenu) · [Español](ES-UO-Commands-03#entry-api-uo-clearcontextmenu) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearcontextmenu) · [日本語](JA-UO-Commands-03#entry-api-uo-clearcontextmenu) · [한국어](KO-UO-Commands-03#entry-api-uo-clearcontextmenu)

<a name="entry-api-uo-clearcontextmenu-uoclearcontextmenu"></a>
## UO.ClearContextMenu

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-clearcontextmenu-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ClearContextMenu();
```

Удаляет текущую локальную модель контекстного меню.

<a name="entry-api-uo-clearcontextmenu-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-clearcontextmenu-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="entry-api-uo-clearcontextmenu-поведение"></a>
### Поведение

- Вызывает Dispose у ServerMenus.Context, если модель есть; новое серверное меню может появиться после следующего запроса. Это не CloseMenu.

<a name="entry-api-uo-clearcontextmenu-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-clearcontextmenu-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ClearContextMenu");
UO.ClearContextMenu();
```

<a name="entry-api-uo-clearcontextmenu-1-очистить-состояние--прямой-скрипт"></a>
#### 1. Очистить состояние — прямой скрипт

**Параметры и ход выполнения:**

- Удаляет текущую локальную модель контекстного меню.

```csharp
UO.ClearContextMenu();
```

<a name="entry-api-uo-clearcontextmenu-2-очистить-после-настройки--функция-сценария"></a>
#### 2. Очистить после настройки — функция сценария

**Параметры и ход выполнения:**

- Снять локальное контекстное меню после чтения снимка.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var entries = UO.GetContextMenu();
    UO.ClearContextMenu();
    return null;
}
```

<a name="entry-api-uo-clearcontextmenu-3-повторная-очистка--класс-сценария"></a>
#### 3. Повторная очистка — класс сценария

**Параметры и ход выполнения:**

- Очистка пустого набора допустима и не создаёт новую настройку.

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
        UO.ClearContextMenu();
        UO.ClearContextMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearcontextmenu-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-clearcontextmenu-uoclearcontextmenu--uoclearcontextmenu"></a>
#### `UO.ClearContextMenu()` — `UO.ClearContextMenu()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-F#helper-fcfa5ca733504de5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearContextMenu`](RU-Runtime-Helpers-1#helper-1fe5ea627519f4a1): `bridge.ClearContextMenu()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clearcontextmenu": bridge.ClearContextMenu(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearfigures"></a>

[Українська](UO-Commands-04#entry-api-uo-clearfigures) · [Русский](RU-UO-Commands-04#entry-api-uo-clearfigures) · [English](EN-UO-Commands-03#entry-api-uo-clearfigures) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearfigures) · [Français](FR-UO-Commands-03#entry-api-uo-clearfigures) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearfigures) · [Español](ES-UO-Commands-03#entry-api-uo-clearfigures) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearfigures) · [日本語](JA-UO-Commands-03#entry-api-uo-clearfigures) · [한국어](KO-UO-Commands-03#entry-api-uo-clearfigures)

<a name="entry-api-uo-clearfigures-uoclearfigures"></a>
## UO.ClearFigures

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-clearfigures-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ClearFigures();
```

Удаляет все пользовательские фигуры карты и их записи runtime.

<a name="entry-api-uo-clearfigures-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-clearfigures-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="entry-api-uo-clearfigures-поведение"></a>
### Поведение

- Очищает WorldMapGump.ClearBadNewbieMapFigures и state.MapFigures. Базовая карта и UserStatics не изменяются.
- ClearBadNewbieMapFigures очищает статическую коллекцию WorldMapGump в процессе, затем команда очищает MapFigures своего runtime state. Эта область очистки определяется общей клиентской коллекцией, а не только именем вызывающего скрипта.
- Обычные пользовательские метки карты (userMarkers.usr) сохраняются.

<a name="entry-api-uo-clearfigures-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-clearfigures-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ClearFigures");
UO.ClearFigures();
```

<a name="entry-api-uo-clearfigures-1-очистить-состояние--прямой-скрипт"></a>
#### 1. Очистить состояние — прямой скрипт

**Параметры и ход выполнения:**

- Удаляет все пользовательские фигуры карты и их записи runtime.

```csharp
UO.ClearFigures();
```

<a name="entry-api-uo-clearfigures-2-очистить-после-настройки--функция-сценария"></a>
#### 2. Очистить после настройки — функция сценария

**Параметры и ход выполнения:**

- Создать локальную фигуру текущей карты, затем удалить все пользовательские фигуры.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] figure = new dynamic[checked((int)(9) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = figure[2] + 1;
    figure[5] = figure[3] + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    var figureId = UO.AddFigure(figure);
    UO.ClearFigures();
    return null;
}
```

<a name="entry-api-uo-clearfigures-3-повторная-очистка--класс-сценария"></a>
#### 3. Повторная очистка — класс сценария

**Параметры и ход выполнения:**

- Очистка пустого набора допустима и не создаёт новую настройку.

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
        UO.ClearFigures();
        UO.ClearFigures();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearfigures-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-clearfigures-uoclearfigures--uoclearfigures"></a>
#### `UO.ClearFigures()` — `UO.ClearFigures()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-C#helper-c03cec55412ccfa2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMapFigures`](RU-Runtime-Helpers-D#helper-d8671edf399a1709): `bridge.ClearMapFigures()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clearfigures":

                    bridge.ClearMapFigures();

                    state.MapFigures.Clear();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearfindlist"></a>

[Українська](UO-Commands-04#entry-api-uo-clearfindlist) · [Русский](RU-UO-Commands-04#entry-api-uo-clearfindlist) · [English](EN-UO-Commands-03#entry-api-uo-clearfindlist) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearfindlist) · [Français](FR-UO-Commands-03#entry-api-uo-clearfindlist) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearfindlist) · [Español](ES-UO-Commands-03#entry-api-uo-clearfindlist) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearfindlist) · [日本語](JA-UO-Commands-04#entry-api-uo-clearfindlist) · [한국어](KO-UO-Commands-03#entry-api-uo-clearfindlist)

<a name="entry-api-uo-clearfindlist-uoclearfindlist"></a>
## UO.ClearFindList

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-clearfindlist-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ClearFindList();
void UO.ClearFindList(object? list);
```

Удаляет определения одного именованного набора поиска или всех наборов AddFindList текущего runtime. Используется перед повторной настройкой фильтров, чтобы правила не накапливались.

<a name="entry-api-uo-clearfindlist-параметры"></a>
### Параметры

- `list` — Имя набора правил, например "loot". Передавайте строку без |: этот знак используется внутри записи как разделитель. Регистр имени не учитывается. Это не serial контейнера и не массив найденных предметов. Если аргумент отсутствует, удаляются ВСЕ определения AddFindList в этом runtime.

<a name="entry-api-uo-clearfindlist-возвращает"></a>
### Возвращает

void: возвращаемого значения нет. Не присваивайте вызов переменной и не проверяйте его на true/1. Состояние определений можно вывести UO.InfoFindList(); сам поиск запускается отдельно через UO.FindList().

<a name="entry-api-uo-clearfindlist-поведение"></a>
### Поведение

- Определения находятся в состоянии данного скриптового runtime. Самостоятельный другой runtime имеет свой набор; закрытие окна IDE не является очисткой этих правил. Это не файл настроек и не список глобальных объектов игры.
- AddFindList дописывает запись в конец; повторения не удаляются. Для повторной подготовки своего набора сначала вызывайте ClearFindList("имя"). Изменение определений не очищает уже полученные FindItem/FindCount/GetFoundItems.
- Запись хранит текстовые поля. Числовой литерал 0x0EED сохраняется как "3821", строка "0x0EED" — как "0x0EED". Поиск преобразует оба варианта в число, а DeleteFindList сравнивает именно сохранённый текст. Используйте одинаковую форму при добавлении и удалении.
- Неизвестное имя в FindList не является пустым зарегистрированным набором: движок пытается разобрать его как список числовых типов. Нечисловое имя вызывает ошибку преобразования. После удаления последней записи создайте новый набор до поиска по этому имени.
- Несуществующее имя безопасно: ничего не удаляется. Команда не удаляет игровые предметы, не очищает Ignore и не отменяет движение.

<a name="entry-api-uo-clearfindlist-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-clearfindlist-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ClearFindList");
UO.ClearFindList();
```

<a name="entry-api-uo-clearfindlist-1-повторная-настройка-одного-набора--прямой-скрипт"></a>
#### 1. Повторная настройка одного набора — прямой скрипт

**Параметры и ход выполнения:**

- Внутри BuildLoot очищается только loot. Другие именованные наборы этого скрипта сохраняются.

```csharp
BuildLoot();
BuildLoot();
UO.InfoFindList();

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}
```

<a name="entry-api-uo-clearfindlist-2-заменить-сезонный-набор-сохранить-запасной--функция-сценария"></a>
#### 2. Заменить сезонный набор, сохранить запасной — функция сценария

**Параметры и ход выполнения:**

- Регистр SEASON не важен. reserve остаётся; в season теперь только новый type/hue. После очистки сначала добавляется запись, затем разрешён поиск по имени.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddFindList("reserve", 0x0EED);
    UO.AddFindList("season", 0x0F7A);
    UO.ClearFindList("SEASON");
    UO.AddFindList("season", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

<a name="entry-api-uo-clearfindlist-3-полный-сброс-перед-новым-режимом-скрипта--класс-сценария"></a>
#### 3. Полный сброс перед новым режимом скрипта — класс сценария

**Параметры и ход выполнения:**

- ClearFindList() действует на все определения текущего runtime, поэтому для библиотечной процедуры обычно лучше форма с собственным именем.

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
        UO.AddFindList("old_loot", 0x0EED);
        UO.AddFindList("old_watch", 0x0190);
        UO.AddFindList("old_watch", 0x0191);
        UO.ClearFindList();
        UO.AddFindList("current", 0x0F7A, -1);
        var found = UO.FindList("current", "backpack");
        if (Truth(found != ""))
        {
            UO.AddObject("current_supply", found);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearfindlist-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-clearfindlist-uoclearfindlist--uoclearfindlist"></a>
#### `UO.ClearFindList()` — `UO.ClearFindList()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-6#helper-6a92903e09756c67).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](RU-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](RU-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clearfindlist":

                    if (arguments.Length == 0) LegacyList("AddFindList").Clear();

                    else LegacyList("AddFindList").RemoveAll(value => value.Split('|')[0]

                        .Equals(Text(0), StringComparison.OrdinalIgnoreCase));

                    break;
```

<a name="entry-api-uo-clearfindlist-uoclearfindlistlist--uoclearfindlistany"></a>
#### `UO.ClearFindList(list)` — `UO.ClearFindList(Any)`

**Параметры:** `list` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-6#helper-6a92903e09756c67).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](RU-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](RU-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clearfindlist":

                    if (arguments.Length == 0) LegacyList("AddFindList").Clear();

                    else LegacyList("AddFindList").RemoveAll(value => value.Split('|')[0]

                        .Equals(Text(0), StringComparison.OrdinalIgnoreCase));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-cleargumpsignore"></a>

[Українська](UO-Commands-04#entry-api-uo-cleargumpsignore) · [Русский](RU-UO-Commands-04#entry-api-uo-cleargumpsignore) · [English](EN-UO-Commands-03#entry-api-uo-cleargumpsignore) · [Deutsch](DE-UO-Commands-03#entry-api-uo-cleargumpsignore) · [Français](FR-UO-Commands-03#entry-api-uo-cleargumpsignore) · [Italiano](IT-UO-Commands-03#entry-api-uo-cleargumpsignore) · [Español](ES-UO-Commands-03#entry-api-uo-cleargumpsignore) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-cleargumpsignore) · [日本語](JA-UO-Commands-04#entry-api-uo-cleargumpsignore) · [한국어](KO-UO-Commands-03#entry-api-uo-cleargumpsignore)

<a name="entry-api-uo-cleargumpsignore-uocleargumpsignore"></a>
## UO.ClearGumpsIgnore

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-cleargumpsignore-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ClearGumpsIgnore();
```

Очищает оба набора игнорируемых gump ID и gump serial runtime.

<a name="entry-api-uo-cleargumpsignore-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-cleargumpsignore-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="entry-api-uo-cleargumpsignore-поведение"></a>
### Поведение

- Не закрывает окна. После очистки GetGumpInfo снова может вернуть снимок ранее игнорируемого gump.

<a name="entry-api-uo-cleargumpsignore-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-cleargumpsignore-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ClearGumpsIgnore");
UO.ClearGumpsIgnore();
```

<a name="entry-api-uo-cleargumpsignore-1-очистить-состояние--прямой-скрипт"></a>
#### 1. Очистить состояние — прямой скрипт

**Параметры и ход выполнения:**

- Очищает оба набора игнорируемых gump ID и gump serial runtime.

```csharp
UO.ClearGumpsIgnore();
```

<a name="entry-api-uo-cleargumpsignore-2-очистить-после-настройки--функция-сценария"></a>
#### 2. Очистить после настройки — функция сценария

**Параметры и ход выполнения:**

- Снять добавленное правило игнорирования.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddGumpIgnoreByID(0x1234);
    UO.ClearGumpsIgnore();
    return null;
}
```

<a name="entry-api-uo-cleargumpsignore-3-повторная-очистка--класс-сценария"></a>
#### 3. Повторная очистка — класс сценария

**Параметры и ход выполнения:**

- Очистка пустого набора допустима и не создаёт новую настройку.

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
        UO.ClearGumpsIgnore();
        UO.ClearGumpsIgnore();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-cleargumpsignore-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-cleargumpsignore-uocleargumpsignore--uocleargumpsignore"></a>
#### `UO.ClearGumpsIgnore()` — `UO.ClearGumpsIgnore()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-C#helper-cf53488cc8e74306).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "cleargumpsignore":

                    state.IgnoredGumpIds.Clear(); state.IgnoredGumpSerials.Clear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearignorelist"></a>

[Українська](UO-Commands-04#entry-api-uo-clearignorelist) · [Русский](RU-UO-Commands-04#entry-api-uo-clearignorelist) · [English](EN-UO-Commands-03#entry-api-uo-clearignorelist) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearignorelist) · [Français](FR-UO-Commands-03#entry-api-uo-clearignorelist) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearignorelist) · [Español](ES-UO-Commands-03#entry-api-uo-clearignorelist) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearignorelist) · [日本語](JA-UO-Commands-04#entry-api-uo-clearignorelist) · [한국어](KO-UO-Commands-03#entry-api-uo-clearignorelist)

<a name="entry-api-uo-clearignorelist-uoclearignorelist"></a>
## UO.ClearIgnoreList

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-clearignorelist-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ClearIgnoreList();
void UO.ClearIgnoreList(object? list);
```

Сбрасывает исключения поиска. С именем — только один набор type/hue. Без аргументов — все именованные наборы и все serial, добавленные через Ignore. Полезно начать новую сортировку с чистыми правилами.

<a name="entry-api-uo-clearignorelist-параметры"></a>
### Параметры

- `list` — Произвольное непустое имя, например "loot_skip". Имя не учитывает регистр. Это не имя предмета, не serial контейнера и не имя FindList. Необязателен. Его отсутствие означает общий сброс, а не только активный список.

<a name="entry-api-uo-clearignorelist-возвращает"></a>
### Возвращает

void — значения нет. Используйте отдельной строкой без var result = и без проверки =true. Команда изменяет локальный фильтр; не возвращает число предметов и ничего не отправляет серверу.

<a name="entry-api-uo-clearignorelist-поведение"></a>
### Поведение

- ClearIgnoreList("name") по результату равнозначен DeleteIgnoreList("name"). Пустая строка здесь недопустима; для отключения без удаления используйте SelectIgnoreList("").
- Именованный список содержит правила graphic/type + hue, а обычный Ignore содержит конкретные serial. Это разные фильтры: они объединяются при поддерживающем их поиске. Объекты остаются видимыми и доступными прямому UseObject/MoveItem; это не Hide и не запрет действий.
- Имя списка не учитывает регистр; пробелы по краям удаляются. Активен один именованный список, первоначально default. AddIgnoreList не выбирает его автоматически. SelectIgnoreList("") отключает только именованный фильтр.
- Правила действуют на новые поиски, включая предметы, загруженные ПОСЛЕ их добавления. Уже полученный массив и предыдущий результат FindCount не пересчитываются до нового поиска. Не выбирайте список с правилом -1,-1, если не хотите исключить всё.
- Фильтр учитывают FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx и расширенные выборки GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, где он предусмотрен, обходит и serial, и type/hue. Полное перечисление GetContent/GetEquipment, GetWorldItems() без аргументов и словесный FindMobile(human,near,...) не используют эти правила.
- GetIgnoreList возвращает только явно добавленные serial; строки именованного списка в этот массив не входят. IgnoreReset очищает весь serial-фильтр, IgnoreOff(serial) снимает одно serial-исключение; именованные правила сохраняются. ClearIgnoreList() без аргументов очищает оба вида.
- Состояние принадлежит общему состоянию скриптов профиля клиента; изменение влияет на другие скрипты с этим состоянием. Настройки входят в сохраняемый снимок. После изменения правил другой скрипт может уже выполнять поиск со снятым ранее снимком — следующий поиск увидит обновление.

<a name="entry-api-uo-clearignorelist-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-clearignorelist-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ClearIgnoreList");
UO.ClearIgnoreList();
```

<a name="entry-api-uo-clearignorelist-1-очистить-временный-набор-сохранив-остальные--прямой-скрипт"></a>
#### 1. Очистить временный набор, сохранив остальные — прямой скрипт

**Параметры и ход выполнения:**

- Удалён temporary, keep продолжает исключать робы. Обычный список serial не очищается.

```csharp
UO.AddIgnoreList("temporary", 0x0EED);
UO.AddIgnoreList("keep", 0x1F03);
UO.ClearIgnoreList("temporary");
UO.SelectIgnoreList("keep");
```

<a name="entry-api-uo-clearignorelist-2-начать-поиск-без-прежних-исключений--функция-сценария"></a>
#### 2. Начать поиск без прежних исключений — функция сценария

**Параметры и ход выполнения:**

- Без аргументов снимаются оба вида исключений. Старые переменные/массивы не очищаются. Новый FindType заново формирует результат.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearIgnoreList();
    var item = UO.FindType(0x0EED, -1, "ground");
    if (Truth(item != ""))
    {
        UO.AddObject("fresh_gold", item);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clearignorelist-3-заменить-содержимое-набора--класс-сценария"></a>
#### 3. Заменить содержимое набора — класс сценария

**Параметры и ход выполнения:**

- Старые правила sorting удалены до добавления новых: всё золото и только окраска 0x0044 у робы. Между отдельными командами другой скрипт может увидеть промежуточное состояние.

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
        UO.ClearIgnoreList("sorting");
        UO.AddIgnoreList("sorting", 0x0EED);
        UO.AddIgnoreList("sorting", 0x1F03, 0x0044);
        UO.SelectIgnoreList("sorting");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearignorelist-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-clearignorelist-uoclearignorelist--uoclearignorelist"></a>
#### `UO.ClearIgnoreList()` — `UO.ClearIgnoreList()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-4#helper-44f2ee4f5c0a76b4).
- [`InjectionScript.Runtime.InjectionApiUO.IgnoreReset`](RU-Runtime-Helpers-5#helper-54efd6ebcecd42b1): `IgnoreReset()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Clear`](RU-Runtime-Helpers-F#helper-f3810679ce130441): `state.IgnoreTypeLists.Clear()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](RU-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](RU-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clearignorelist":

                    if (arguments.Length == 0)

                    {

                        IgnoreReset();

                        state.IgnoreTypeLists.Clear();

                    }

                    else

                        state.IgnoreTypeLists.Remove(Text(0));

                    break;
```

<a name="entry-api-uo-clearignorelist-uoclearignorelistlist--uoclearignorelistany"></a>
#### `UO.ClearIgnoreList(list)` — `UO.ClearIgnoreList(Any)`

**Параметры:** `list` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-4#helper-44f2ee4f5c0a76b4).
- [`InjectionScript.Runtime.InjectionApiUO.IgnoreReset`](RU-Runtime-Helpers-5#helper-54efd6ebcecd42b1): `IgnoreReset()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Clear`](RU-Runtime-Helpers-F#helper-f3810679ce130441): `state.IgnoreTypeLists.Clear()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](RU-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](RU-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clearignorelist":

                    if (arguments.Length == 0)

                    {

                        IgnoreReset();

                        state.IgnoreTypeLists.Clear();

                    }

                    else

                        state.IgnoreTypeLists.Remove(Text(0));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearinfowindow"></a>

[Українська](UO-Commands-04#entry-api-uo-clearinfowindow) · [Русский](RU-UO-Commands-04#entry-api-uo-clearinfowindow) · [English](EN-UO-Commands-03#entry-api-uo-clearinfowindow) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearinfowindow) · [Français](FR-UO-Commands-03#entry-api-uo-clearinfowindow) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearinfowindow) · [Español](ES-UO-Commands-03#entry-api-uo-clearinfowindow) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearinfowindow) · [日本語](JA-UO-Commands-04#entry-api-uo-clearinfowindow) · [한국어](KO-UO-Commands-03#entry-api-uo-clearinfowindow)

<a name="entry-api-uo-clearinfowindow-uoclearinfowindow"></a>
## UO.ClearInfoWindow

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-clearinfowindow-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ClearInfoWindow();
```

Очищает строки клиентского текстового окна.

<a name="entry-api-uo-clearinfowindow-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-clearinfowindow-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="entry-api-uo-clearinfowindow-поведение"></a>
### Поведение

- TextClear очищает буфер; если окно было открыто, обновляет его пустым содержимым. Окно не обязательно закрывается.

<a name="entry-api-uo-clearinfowindow-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-clearinfowindow-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ClearInfoWindow");
UO.ClearInfoWindow();
```

<a name="entry-api-uo-clearinfowindow-1-очистить-состояние--прямой-скрипт"></a>
#### 1. Очистить состояние — прямой скрипт

**Параметры и ход выполнения:**

- Очищает строки клиентского текстового окна.

```csharp
UO.ClearInfoWindow();
```

<a name="entry-api-uo-clearinfowindow-2-очистить-после-настройки--функция-сценария"></a>
#### 2. Очистить после настройки — функция сценария

**Параметры и ход выполнения:**

- Очистить ранее добавленную строку текстового окна.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FillInfoWindow("status");
    UO.ClearInfoWindow();
    return null;
}
```

<a name="entry-api-uo-clearinfowindow-3-повторная-очистка--класс-сценария"></a>
#### 3. Повторная очистка — класс сценария

**Параметры и ход выполнения:**

- Очистка пустого набора допустима и не создаёт новую настройку.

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
        UO.ClearInfoWindow();
        UO.ClearInfoWindow();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearinfowindow-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-clearinfowindow-uoclearinfowindow--uoclearinfowindow"></a>
#### `UO.ClearInfoWindow()` — `UO.ClearInfoWindow()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-7#helper-7b60ca5d159440b4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](RU-Runtime-Helpers-4#helper-488d2e1c9f8a315a): `bridge.TextClear()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clearinfowindow": bridge.TextClear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearjournal"></a>

[Українська](UO-Commands-04#entry-api-uo-clearjournal) · [Русский](RU-UO-Commands-04#entry-api-uo-clearjournal) · [English](EN-UO-Commands-03#entry-api-uo-clearjournal) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearjournal) · [Français](FR-UO-Commands-03#entry-api-uo-clearjournal) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearjournal) · [Español](ES-UO-Commands-03#entry-api-uo-clearjournal) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearjournal) · [日本語](JA-UO-Commands-04#entry-api-uo-clearjournal) · [한국어](KO-UO-Commands-03#entry-api-uo-clearjournal)

<a name="entry-api-uo-clearjournal-uoclearjournal"></a>
## UO.ClearJournal

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-clearjournal-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ClearJournal();
```

Удаляет строки из общего локального журнала.

<a name="entry-api-uo-clearjournal-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-clearjournal-возвращает"></a>
### Возвращает

void — нет возвращаемого значения. Не возвращает число удалённых строк. Счётчик совпадений и выбор текущего скрипта сбрасываются.

<a name="entry-api-uo-clearjournal-поведение"></a>
### Поведение

- Общий буфер доступен всем скриптам: удалённые строки перестают находиться. Снимки, ранее сохранённые другими скриптами, могут остаться, но их индекс станет -1.
- Без текстового фильтра очищается весь буфер Classic UO, включая System. Локальный файл журнала и сообщения сервера не удаляются.

<a name="entry-api-uo-clearjournal-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-clearjournal-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ClearJournal");
UO.ClearJournal();
```

<a name="entry-api-uo-clearjournal-1-очистить-выбранную-область-журнала--прямой-скрипт"></a>
#### 1. Очистить выбранную область журнала — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет. Удаляются все строки общего буфера.
- Счётчик последнего поиска становится 0; Print после очистки может добавить новую строку.

```csharp
UO.ClearJournal();
var count = UO.LineCount();
UO.Print("Search matches after clear: " + Convert.ToString(count));
```

<a name="entry-api-uo-clearjournal-2-очистить-перед-ожиданием--функция-сценария"></a>
#### 2. Очистить перед ожиданием — функция сценария

**Параметры и ход выполнения:**

- Очистка выполняется до сохранения временной метки. 1000 — ограниченное ожидание в миллисекундах.
- Для исключения старых сообщений обычно достаточно метки времени; очистка затрагивает и другие скрипты.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearJournal();
    var started = Now();
    var found = UO.WaitJournalLine(started, "notice", 1000);
    UO.Print(Convert.ToString(found));
    return null;
}
```

<a name="entry-api-uo-clearjournal-3-проверить-сброс-выбранной-записи--класс-сценария"></a>
#### 3. Проверить сброс выбранной записи — класс сценария

**Параметры и ход выполнения:**

- После очистки через текущий скрипт index=-1, даже если удалялась только часть буфера.
- Переменная text сохраняет ранее прочитанную копию, а GetFoundedText уже очищен.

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
        var text = UO.Journal(0);
        UO.ClearJournal();
        var index = UO.LineIndex();
        UO.Print(Convert.ToString(index));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearjournal-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-clearjournal-uoclearjournal--uoclearjournal"></a>
#### `UO.ClearJournal()` — `UO.ClearJournal()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-0#helper-062ccd5908b91ff8).
- [`InjectionScript.Runtime.InjectionApiUO.DeleteJournal`](RU-Runtime-Helpers-9#helper-9e196c36580c027b): `DeleteJournal()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clearjournal": DeleteJournal(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearjournalignore"></a>

[Українська](UO-Commands-04#entry-api-uo-clearjournalignore) · [Русский](RU-UO-Commands-04#entry-api-uo-clearjournalignore) · [English](EN-UO-Commands-03#entry-api-uo-clearjournalignore) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearjournalignore) · [Français](FR-UO-Commands-03#entry-api-uo-clearjournalignore) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearjournalignore) · [Español](ES-UO-Commands-03#entry-api-uo-clearjournalignore) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearjournalignore) · [日本語](JA-UO-Commands-04#entry-api-uo-clearjournalignore) · [한국어](KO-UO-Commands-03#entry-api-uo-clearjournalignore)

<a name="entry-api-uo-clearjournalignore-uoclearjournalignore"></a>
## UO.ClearJournalIgnore

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-clearjournalignore-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ClearJournalIgnore();
```

Удаляет все текстовые фильтры JournalManager.

<a name="entry-api-uo-clearjournalignore-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-clearjournalignore-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="entry-api-uo-clearjournalignore-поведение"></a>
### Поведение

- Удаление фильтров не удаляет историю и не отменяет фильтры имён AddChatUserIgnore.

<a name="entry-api-uo-clearjournalignore-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-clearjournalignore-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ClearJournalIgnore");
UO.ClearJournalIgnore();
```

<a name="entry-api-uo-clearjournalignore-1-очистить-состояние--прямой-скрипт"></a>
#### 1. Очистить состояние — прямой скрипт

**Параметры и ход выполнения:**

- Удаляет все текстовые фильтры JournalManager.

```csharp
UO.ClearJournalIgnore();
```

<a name="entry-api-uo-clearjournalignore-2-очистить-после-настройки--функция-сценария"></a>
#### 2. Очистить после настройки — функция сценария

**Параметры и ход выполнения:**

- Снова разрешить отображение текста You see.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddJournalIgnore("You see");
    UO.ClearJournalIgnore();
    return null;
}
```

<a name="entry-api-uo-clearjournalignore-3-повторная-очистка--класс-сценария"></a>
#### 3. Повторная очистка — класс сценария

**Параметры и ход выполнения:**

- Очистка пустого набора допустима и не создаёт новую настройку.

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
        UO.ClearJournalIgnore();
        UO.ClearJournalIgnore();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearjournalignore-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-clearjournalignore-uoclearjournalignore--uoclearjournalignore"></a>
#### `UO.ClearJournalIgnore()` — `UO.ClearJournalIgnore()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-1#helper-10fd624dfcfa2ea5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearJournalIgnore`](RU-Runtime-Helpers-5#helper-51362c06d1211035): `bridge.ClearJournalIgnore()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clearjournalignore": bridge.ClearJournalIgnore(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearshoplist"></a>

<a name="entry-api-uo-clearshoplist-uo-clearshoplist"></a>
<a name="entry-api-uo-clearshoplist-uoclearshoplist"></a>
## UO.ClearShopList

[Код точки входа](RU-Runtime-Entry-Points#entry-uo-clearshoplist)

[Українська](UO-Topic-shops-vendors#uo-clearshoplist) · [English](EN-UO-Topic-shops-vendors#uo-clearshoplist) · [Русский](RU-UO-Topic-shops-vendors#uo-clearshoplist) · [Deutsch](DE-UO-Topic-shops-vendors#uo-clearshoplist) · [Français](FR-UO-Topic-shops-vendors#uo-clearshoplist) · [Italiano](IT-UO-Topic-shops-vendors#uo-clearshoplist) · [Español](ES-UO-Topic-shops-vendors#uo-clearshoplist) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-clearshoplist) · [日本語](JA-UO-Topic-shops-vendors#uo-clearshoplist) · [한국어](KO-UO-Topic-shops-vendors#uo-clearshoplist)

<a name="entry-api-uo-clearshoplist-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ClearShopList();
```

<a name="entry-api-uo-clearshoplist-назначение"></a>
### Назначение

Очищает правила покупки/продажи этого владельца и отключает обе автоматизации. Определения списков и правила добычи остаются. Уже отправленный серверу запрос не отменяется.

<a name="entry-api-uo-clearshoplist-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-clearshoplist-возвращаемое-значение"></a>
### Возвращаемое значение

`void`. Getter только читает текущее состояние. Setter настраивает следующие соответствующие действия и не подтверждает результат на сервере.

<a name="entry-api-uo-clearshoplist-область-действия"></a>
### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

<a name="entry-api-uo-clearshoplist-реальное-поведение"></a>
### Реальное поведение

Контроллер обрабатывает фактическое предложение продавца от сервера, применяет пределы количества/цены и отправляет запрос покупки/продажи. Getter не открывает торговлю. Задержка назначается после запроса, не является Wait и не переносит уже назначенное время. Автоматизация скрипта прекращается после завершения его выполнения или Stop. Оставляйте выполнение активным на время нужных действий; скрипт, который только задаёт правила и возвращается, не оставляет фоновый контроллер.

Автоматизация скрипта работает, пока его выполнение активно; завершение или Stop убирает его контроллер. В примере 5000 — ожидание в миллисекундах, в течение которого вручную откройте предложение нужного NPC. Настройка правила сама не открывает магазин и не подтверждает сделку.

Исполняются правила всех включённых списков (`Enabled=true`), независимо от списка, открытого в GUI-редакторе. Список `default` сохраняется; потерянные ссылки восстанавливаются как выключенные списки.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="entry-api-uo-clearshoplist-самостоятельные-примеры"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
UO.ClearShopList();
UO.Print("Buy enabled: " + UO.AutoBuyEnabled());
UO.Print("Sell enabled: " + UO.AutoSellEnabled());
```

```csharp
UO.Buy(0x0E21, -1, 10);
UO.Wait(5000);
UO.ClearShopList();
```

<a name="entry-api-uo-clearshoplist-через-чат"></a>
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,ClearShopList
```

[Покупка и продажа: владельцы правил и предложение продавца](RU-Shop-Lists)


<a name="entry-api-uo-clearsystemjournal"></a>

[Українська](UO-Commands-04#entry-api-uo-clearsystemjournal) · [Русский](RU-UO-Commands-04#entry-api-uo-clearsystemjournal) · [English](EN-UO-Commands-03#entry-api-uo-clearsystemjournal) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearsystemjournal) · [Français](FR-UO-Commands-04#entry-api-uo-clearsystemjournal) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearsystemjournal) · [Español](ES-UO-Commands-03#entry-api-uo-clearsystemjournal) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearsystemjournal) · [日本語](JA-UO-Commands-04#entry-api-uo-clearsystemjournal) · [한국어](KO-UO-Commands-04#entry-api-uo-clearsystemjournal)

<a name="entry-api-uo-clearsystemjournal-uoclearsystemjournal"></a>
## UO.ClearSystemJournal

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-clearsystemjournal-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ClearSystemJournal();
```

Удаляет строки с именем автора System.

<a name="entry-api-uo-clearsystemjournal-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-clearsystemjournal-возвращает"></a>
### Возвращает

void — нет возвращаемого значения. Не возвращает число удалённых строк. Счётчик совпадений и выбор текущего скрипта сбрасываются.

<a name="entry-api-uo-clearsystemjournal-поведение"></a>
### Поведение

- Общий буфер доступен всем скриптам: удалённые строки перестают находиться. Снимки, ранее сохранённые другими скриптами, могут остаться, но их индекс станет -1.
- System распознаётся по имени автора без учёта регистра; это фильтр общего журнала ClassicUO.

<a name="entry-api-uo-clearsystemjournal-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-clearsystemjournal-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ClearSystemJournal");
UO.ClearSystemJournal();
```

<a name="entry-api-uo-clearsystemjournal-1-очистить-выбранную-область-журнала--прямой-скрипт"></a>
#### 1. Очистить выбранную область журнала — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет. Удаляются только строки System.
- Счётчик последнего поиска становится 0; Print после очистки может добавить новую строку.

```csharp
UO.ClearSystemJournal();
var count = UO.LineCount();
UO.Print("Search matches after clear: " + Convert.ToString(count));
```

<a name="entry-api-uo-clearsystemjournal-2-очистить-перед-ожиданием--функция-сценария"></a>
#### 2. Очистить перед ожиданием — функция сценария

**Параметры и ход выполнения:**

- Очистка выполняется до сохранения временной метки. 1000 — ограниченное ожидание в миллисекундах.
- Для исключения старых сообщений обычно достаточно метки времени; очистка затрагивает и другие скрипты.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearSystemJournal();
    var started = Now();
    var found = UO.WaitJournalLine(started, "notice", 1000);
    UO.Print(Convert.ToString(found));
    return null;
}
```

<a name="entry-api-uo-clearsystemjournal-3-проверить-сброс-выбранной-записи--класс-сценария"></a>
#### 3. Проверить сброс выбранной записи — класс сценария

**Параметры и ход выполнения:**

- После очистки через текущий скрипт index=-1, даже если удалялась только часть буфера.
- Переменная text сохраняет ранее прочитанную копию, а GetFoundedText уже очищен.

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
        var text = UO.Journal(0);
        UO.ClearSystemJournal();
        var index = UO.LineIndex();
        UO.Print(Convert.ToString(index));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearsystemjournal-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-clearsystemjournal-uoclearsystemjournal--uoclearsystemjournal"></a>
#### `UO.ClearSystemJournal()` — `UO.ClearSystemJournal()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-E#helper-edcc14212f74c013).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DeleteSystemJournal`](RU-Runtime-Helpers-A#helper-a39e54070f27000e): `bridge.DeleteSystemJournal()`.
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`](RU-Runtime-Helpers-F#helper-f235666fb4823fd4): `SelectJournalEntry(null)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clearsystemjournal": bridge.DeleteSystemJournal(); SelectJournalEntry(null); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearuserstatics"></a>

[Українська](UO-Commands-04#entry-api-uo-clearuserstatics) · [Русский](RU-UO-Commands-04#entry-api-uo-clearuserstatics) · [English](EN-UO-Commands-03#entry-api-uo-clearuserstatics) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearuserstatics) · [Français](FR-UO-Commands-04#entry-api-uo-clearuserstatics) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearuserstatics) · [Español](ES-UO-Commands-03#entry-api-uo-clearuserstatics) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearuserstatics) · [日本語](JA-UO-Commands-04#entry-api-uo-clearuserstatics) · [한국어](KO-UO-Commands-04#entry-api-uo-clearuserstatics)

<a name="entry-api-uo-clearuserstatics-uoclearuserstatics"></a>
## UO.ClearUserStatics

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-clearuserstatics-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ClearUserStatics();
```

Удаляет все пользовательские static записи runtime и локальные статические объекты менеджера.

<a name="entry-api-uo-clearuserstatics-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-clearuserstatics-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="entry-api-uo-clearuserstatics-поведение"></a>
### Поведение

- State.UserStatics и менеджерские объекты очищаются. Загруженные файлы карты и реальные серверные предметы не удаляются.

<a name="entry-api-uo-clearuserstatics-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-clearuserstatics-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ClearUserStatics");
UO.ClearUserStatics();
```

<a name="entry-api-uo-clearuserstatics-1-очистить-состояние--прямой-скрипт"></a>
#### 1. Очистить состояние — прямой скрипт

**Параметры и ход выполнения:**

- Удаляет все пользовательские static записи runtime и локальные статические объекты менеджера.

```csharp
UO.ClearUserStatics();
```

<a name="entry-api-uo-clearuserstatics-2-очистить-после-настройки--функция-сценария"></a>
#### 2. Очистить после настройки — функция сценария

**Параметры и ход выполнения:**

- Добавить локальный статик на текущей клетке, затем удалить все пользовательские статики.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var localStatic = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.WorldNum());
    UO.ClearUserStatics();
    return null;
}
```

<a name="entry-api-uo-clearuserstatics-3-повторная-очистка--класс-сценария"></a>
#### 3. Повторная очистка — класс сценария

**Параметры и ход выполнения:**

- Очистка пустого набора допустима и не создаёт новую настройку.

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
        UO.ClearUserStatics();
        UO.ClearUserStatics();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearuserstatics-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-clearuserstatics-uoclearuserstatics--uoclearuserstatics"></a>
#### `UO.ClearUserStatics()` — `UO.ClearUserStatics()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-5#helper-5cd902a7b12af474).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearUserStatics`](RU-Runtime-Helpers-2#helper-2d31e6881aa2ee90): `bridge.ClearUserStatics()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clearuserstatics": state.UserStatics.Clear(); bridge.ClearUserStatics(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-click"></a>

[Українська](UO-Commands-04#entry-api-uo-click) · [Русский](RU-UO-Commands-04#entry-api-uo-click) · [English](EN-UO-Commands-03#entry-api-uo-click) · [Deutsch](DE-UO-Commands-04#entry-api-uo-click) · [Français](FR-UO-Commands-04#entry-api-uo-click) · [Italiano](IT-UO-Commands-04#entry-api-uo-click) · [Español](ES-UO-Commands-04#entry-api-uo-click) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-click) · [日本語](JA-UO-Commands-04#entry-api-uo-click) · [한국어](KO-UO-Commands-04#entry-api-uo-click)

<a name="entry-api-uo-click-uoclick"></a>
## UO.Click

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-click-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.Click(object? name);
```

Отправляет одиночный щелчок по объекту через GameActions.SingleClick.

<a name="entry-api-uo-click-параметры"></a>
### Параметры

- `name` — Serial объекта или поддерживаемое имя self/backpack/lasttarget/сохранённого объекта; числовые строки и 0x-строки разрешаются runtime.

<a name="entry-api-uo-click-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="entry-api-uo-click-поведение"></a>
### Поведение

- Click разрешает ссылку через ObjectChecked. ClickOnObject сначала использует Arg для serial и вызывает Click(int). Это запрос подписи/информации объекта, а не DoubleClick и не использование предмета. Серверный ответ приходит асинхронно.

<a name="entry-api-uo-click-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-click-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.Click");
UO.Click("self");
```

<a name="entry-api-uo-click-1-щёлкнуть-по-персонажу--прямой-скрипт"></a>
#### 1. Щёлкнуть по персонажу — прямой скрипт

**Параметры и ход выполнения:**

- Одиночный щелчок отправляется по self.

```csharp
UO.Click("self");
```

<a name="entry-api-uo-click-2-щёлкнуть-по-последней-цели--функция-сценария"></a>
#### 2. Щёлкнуть по последней цели — функция сценария

**Параметры и ход выполнения:**

- Перед отправкой проверяется локальное существование цели.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.Click(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-click-3-щёлкнуть-по-рюкзаку--класс-сценария"></a>
#### 3. Щёлкнуть по рюкзаку — класс сценария

**Параметры и ход выполнения:**

- Одиночный щелчок по рюкзаку не открывает его как двойной щелчок.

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
        var bag = UO.Backpack();
        if (Truth(bag != 0))
        {
            UO.Click(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-click-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-click-uoclickname--uoclickany"></a>
#### `UO.Click(name)` — `UO.Click(Any)`

**Параметры:** `name` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Click`](RU-Runtime-Helpers-4#helper-49dc839cfccb5dba).
- [`InjectionScript.Runtime.InjectionApiUO.ObjectChecked`](RU-Runtime-Helpers-E#helper-e3fd377b33eb7902): `ObjectChecked(name, id => Click(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.Click`](RU-Runtime-Helpers-C#helper-c3c0e744ec0ddecc): `Click(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void Click(InjectionValue name) => ObjectChecked(name, id => Click(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clickonobject"></a>

[Українська](UO-Commands-04#entry-api-uo-clickonobject) · [Русский](RU-UO-Commands-04#entry-api-uo-clickonobject) · [English](EN-UO-Commands-03#entry-api-uo-clickonobject) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clickonobject) · [Français](FR-UO-Commands-04#entry-api-uo-clickonobject) · [Italiano](IT-UO-Commands-04#entry-api-uo-clickonobject) · [Español](ES-UO-Commands-04#entry-api-uo-clickonobject) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clickonobject) · [日本語](JA-UO-Commands-04#entry-api-uo-clickonobject) · [한국어](KO-UO-Commands-04#entry-api-uo-clickonobject)

<a name="entry-api-uo-clickonobject-uoclickonobject"></a>
## UO.ClickOnObject

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-clickonobject-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ClickOnObject(object? objID);
```

Отправляет одиночный щелчок по объекту через GameActions.SingleClick.

<a name="entry-api-uo-clickonobject-параметры"></a>
### Параметры

- `objID` — Serial объекта или поддерживаемое имя self/backpack/lasttarget/сохранённого объекта; числовые строки и 0x-строки разрешаются runtime.

<a name="entry-api-uo-clickonobject-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="entry-api-uo-clickonobject-поведение"></a>
### Поведение

- Click разрешает ссылку через ObjectChecked. ClickOnObject сначала использует Arg для serial и вызывает Click(int). Это запрос подписи/информации объекта, а не DoubleClick и не использование предмета. Серверный ответ приходит асинхронно.

<a name="entry-api-uo-clickonobject-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-clickonobject-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ClickOnObject");
UO.ClickOnObject("self");
```

<a name="entry-api-uo-clickonobject-1-щёлкнуть-по-персонажу--прямой-скрипт"></a>
#### 1. Щёлкнуть по персонажу — прямой скрипт

**Параметры и ход выполнения:**

- Одиночный щелчок отправляется по self.

```csharp
UO.ClickOnObject("self");
```

<a name="entry-api-uo-clickonobject-2-щёлкнуть-по-последней-цели--функция-сценария"></a>
#### 2. Щёлкнуть по последней цели — функция сценария

**Параметры и ход выполнения:**

- Перед отправкой проверяется локальное существование цели.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.ClickOnObject(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clickonobject-3-щёлкнуть-по-рюкзаку--класс-сценария"></a>
#### 3. Щёлкнуть по рюкзаку — класс сценария

**Параметры и ход выполнения:**

- Одиночный щелчок по рюкзаку не открывает его как двойной щелчок.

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
        var bag = UO.Backpack();
        if (Truth(bag != 0))
        {
            UO.ClickOnObject(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clickonobject-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-clickonobject-uoclickonobjectobjid--uoclickonobjectany"></a>
#### `UO.ClickOnObject(objID)` — `UO.ClickOnObject(Any)`

**Параметры:** `objID` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-E#helper-e06e1aab57c89ed6).
- [`InjectionScript.Runtime.InjectionApiUO.Click`](RU-Runtime-Helpers-C#helper-c3c0e744ec0ddecc): `Click(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clickonobject": Click(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clienthide"></a>

[Українська](UO-Commands-04#entry-api-uo-clienthide) · [Русский](RU-UO-Commands-04#entry-api-uo-clienthide) · [English](EN-UO-Commands-03#entry-api-uo-clienthide) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clienthide) · [Français](FR-UO-Commands-04#entry-api-uo-clienthide) · [Italiano](IT-UO-Commands-04#entry-api-uo-clienthide) · [Español](ES-UO-Commands-04#entry-api-uo-clienthide) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clienthide) · [日本語](JA-UO-Commands-04#entry-api-uo-clienthide) · [한국어](KO-UO-Commands-04#entry-api-uo-clienthide)

<a name="entry-api-uo-clienthide-uoclienthide"></a>
## UO.ClientHide

Hide скрывает загруженный объект локально и не использует Hiding. Resend/Resync сбрасывает это скрытие и восстанавливает прежнее состояние отображения загруженных объектов, в том числе после повторного Hide. Данные объекта не удаляются; серверный Hidden не изменяется.


[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-clienthide-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.ClientHide(object? objID);
```

Скрывает по serial загруженный предмет или другого персонажа только в отображении ClassicUO, включая контейнеры, paperdoll и надетые вещи.

<a name="entry-api-uo-clienthide-параметры"></a>
### Параметры

- `objID` — Serial конкретного загруженного объекта: int либо hex/десятичная строка. Это не graphic/type. Для сохранённого имени используйте GetSerial(name). Параметр обязателен; прицел не появляется.

<a name="entry-api-uo-clienthide-возвращает"></a>
### Возвращает

int 1 после передачи команды bridge. Исторический результат не подтверждает наличие объекта: даже для неизвестного serial или self bridge выводит отказ, а runtime возвращает 1. Не используйте это значение как проверку успешного скрытия. В метаданных совместимости указан object?.

<a name="entry-api-uo-clienthide-поведение"></a>
### Поведение

- Требуется ровно один аргумент. Для выбора мышью используйте UO.Hide().
- Hide(serial) действует сразу на известный загруженный объект. Передавайте serial конкретной стопки/предмета, а не graphic/type. Выбранная стопка скрывается целиком независимо от Amount.
- Предмет остаётся в контейнере: количество, владелец, содержимое и серверное состояние не меняются. FindType/GetContent по-прежнему могут его найти. Скрытие не является фильтром поиска, переносом, удалением, навыком Hiding или серверной невидимостью.
- Обычный контейнер, торговое окно и сетка добычи не рисуют скрытый предмет и не принимают по нему клики/перетаскивание. Флаг сохраняется при перестройке и повторном открытии окна, пока используется тот же загруженный объект.
- Надетая вещь исчезает с paperdoll, из маленького слота и с изображения персонажа. Она остаётся надетой: слой, броня и состояние на сервере не меняются. Скрытая роба больше не перекрывает нижнюю одежду. Изображение персонажа в менеджере обновляется по тому же флагу; список настоящей экипировки остаётся доступным.
- Собственного персонажа, землю и статику Hide не скрывает. Несуществующий serial даёт сообщение. Если скрыть саму сумку, это не закрывает уже открытое окно её содержимого и не скрывает каждый вложенный предмет автоматически.
- Отдельной команды Unhide в текущем API нет. Скрытие принадлежит загруженному экземпляру объекта: его удаление из мира клиента и новая загрузка (например, при переподключении) сбрасывают флаг. Простое закрытие/открытие сундука не является гарантированным способом вернуть предмет.

<a name="entry-api-uo-clienthide-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-clienthide-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.ClientHide(0x40001234);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-clienthide-1-скрыть-предмет-по-известному-id--прямой-скрипт"></a>
#### 1. Скрыть предмет по известному ID — прямой скрипт

**Параметры и ход выполнения:**

- ObjID — конкретный предмет, не его type. Он исчезает из отображения, оставаясь в своём контейнере.

```csharp
var item = 0x40001234;
if (Truth(UO.Exists(item)))
{
    UO.ClientHide(item);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clienthide-2-скрыть-найденную-стопку--функция-сценария"></a>
#### 2. Скрыть найденную стопку — функция сценария

**Параметры и ход выполнения:**

- FindType ищет graphic 0x0EED любого цвета в backpack. В ClientHide передаётся возвращённый serial; вся стопка скрывается целиком.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        UO.ClientHide(item);
        UO.Print("Amount is still: " + Convert.ToString(UO.GetQuantity(item)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clienthide-3-использовать-именованный-объект--класс-сценария"></a>
#### 3. Использовать именованный объект — класс сценария

**Параметры и ход выполнения:**

- GetSerial разрешает ранее сохранённое имя decoration. Предмет нужно предварительно загрузить, например открыть его контейнер.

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
        var item = UO.GetSerial("decoration");
        if (Truth(UO.Exists(item)) && Truth(item != UO.GetSerial("self")))
        {
            UO.ClientHide(item);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clienthide-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-clienthide-uoclienthideobjid--uoclienthideany"></a>
#### `UO.ClientHide(objID)` — `UO.ClientHide(Any)`

**Параметры:** `objID` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-7#helper-7c38c5d10758ead5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`](RU-Runtime-Helpers-2#helper-207c56325672a43e): `bridge.ClientHide(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clienthide": bridge.ClientHide(Arg(0)); return InjectionValue.True;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientinfo"></a>

[Українська](UO-Commands-04#entry-api-uo-clientinfo) · [Русский](RU-UO-Commands-04#entry-api-uo-clientinfo) · [English](EN-UO-Commands-03#entry-api-uo-clientinfo) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientinfo) · [Français](FR-UO-Commands-04#entry-api-uo-clientinfo) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientinfo) · [Español](ES-UO-Commands-04#entry-api-uo-clientinfo) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientinfo) · [日本語](JA-UO-Commands-04#entry-api-uo-clientinfo) · [한국어](KO-UO-Commands-04#entry-api-uo-clientinfo)

<a name="entry-api-uo-clientinfo-uoclientinfo"></a>
## UO.ClientInfo

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-clientinfo-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.ClientInfo();
```

Читает краткие сведения о запущенном клиенте.

<a name="entry-api-uo-clientinfo-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-clientinfo-возвращает"></a>
### Возвращает

Array из трёх string: [0] — название продукта, [1] — версия запущенного клиента, [2] — каталог клиента. Индексы начинаются с 0. Это не строка JSON и не словарь.

<a name="entry-api-uo-clientinfo-поведение"></a>
### Поведение

- Данные читаются из RuntimeProductName, RuntimeProductVersion и ClientPath. Команда ничего не меняет и не отправляет серверу.
- Используйте ArrayLength перед индексированием в общей вспомогательной функции. Не путайте сведения о клиенте с характеристиками персонажа или версией сервера.
- Читает сведения о текущем клиенте ClassicUO.

<a name="entry-api-uo-clientinfo-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-clientinfo-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.ClientInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-clientinfo-1-прочитать-все-три-поля--прямой-скрипт"></a>
#### 1. Прочитать все три поля — прямой скрипт

**Параметры и ход выполнения:**

- 0 — продукт, 1 — версия, 2 — каталог. Значение версии берётся при запуске, в примере оно не зафиксировано.

```csharp
var info = UO.ClientInfo();
UO.Print("Product: " + info[0]);
UO.Print("Client version: " + info[1]);
UO.Print("Client folder: " + info[2]);
```

<a name="entry-api-uo-clientinfo-2-перебрать-массив--функция-сценария"></a>
#### 2. Перебрать массив — функция сценария

**Параметры и ход выполнения:**

- ArrayLength возвращает число полей. Последний допустимый индекс равен длине минус 1.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var info = UO.ClientInfo();
    var i = 0;
    while (Truth(i < ArrayLength(info)))
    {
        UO.Print(Convert.ToString(i) + ": " + info[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientinfo-3-полная-функция-получения-подписи-клиента--класс-сценария"></a>
#### 3. Полная функция получения подписи клиента — класс сценария

**Параметры и ход выполнения:**

- ClientCaption возвращает строку из названия и версии. Исходный массив не изменяется.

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
        UO.Print(ClientCaption());
        return null;
    }

    dynamic ClientCaption()
    {
        var info = UO.ClientInfo();
        if (Truth(ArrayLength(info) < 2))
        {
            return "Client information unavailable";
        }

        return info[0] + " / " + info[1];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientinfo-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-clientinfo-uoclientinfo--uoclientinfo"></a>
#### `UO.ClientInfo()` — `UO.ClientInfo()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Array`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-F#helper-f163501b231ae31c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductName`](RU-Runtime-Helpers-A#helper-a0531e710e3c33a8): `bridge.RuntimeProductName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductVersion`](RU-Runtime-Helpers-0#helper-0582d841b89f6032): `bridge.RuntimeProductVersion`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](RU-Runtime-Helpers-3#helper-3422af6b90270cdd): `bridge.ClientPath`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clientinfo":

                    return new InjectionValue(new[]

                    {

                        new InjectionValue(bridge.RuntimeProductName),

                        new InjectionValue(bridge.RuntimeProductVersion),

                        new InjectionValue(bridge.ClientPath)

                    });
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientmarkchar"></a>

[Українська](UO-Commands-04#entry-api-uo-clientmarkchar) · [Русский](RU-UO-Commands-04#entry-api-uo-clientmarkchar) · [English](EN-UO-Commands-03#entry-api-uo-clientmarkchar) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientmarkchar) · [Français](FR-UO-Commands-04#entry-api-uo-clientmarkchar) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientmarkchar) · [Español](ES-UO-Commands-04#entry-api-uo-clientmarkchar) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientmarkchar) · [日本語](JA-UO-Commands-04#entry-api-uo-clientmarkchar) · [한국어](KO-UO-Commands-04#entry-api-uo-clientmarkchar)

<a name="entry-api-uo-clientmarkchar-uoclientmarkchar"></a>
## UO.ClientMarkChar

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-clientmarkchar-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ClientMarkChar(object? actionIndex, object? id);
```

Обновляет клиентские метки LastTarget и/или LastAttack.

<a name="entry-api-uo-clientmarkchar-параметры"></a>
### Параметры

- `actionIndex` — int: 1 — LastTarget; 2 — LastAttack; 3 — обе. Другие значения печатают ошибку.
- `id` — Serial объекта или поддерживаемое имя self/backpack/lasttarget/сохранённого объекта; числовые строки и 0x-строки разрешаются runtime.

<a name="entry-api-uo-clientmarkchar-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="entry-api-uo-clientmarkchar-поведение"></a>
### Поведение

- ClientMarkChar изменяет сохранённые цели, не отправляя атаку и не отвечая на серверный target. Последующие команды могут использовать новую метку.

<a name="entry-api-uo-clientmarkchar-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-clientmarkchar-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ClientMarkChar");
UO.ClientMarkChar(1, "self");
```

<a name="entry-api-uo-clientmarkchar-1-обновить-lasttarget--прямой-скрипт"></a>
#### 1. Обновить LastTarget — прямой скрипт

**Параметры и ход выполнения:**

- Сохранённой целью становится собственный персонаж.

```csharp
UO.ClientMarkChar(1,"self");
```

<a name="entry-api-uo-clientmarkchar-2-обновить-обе-метки--функция-сценария"></a>
#### 2. Обновить обе метки — функция сценария

**Параметры и ход выполнения:**

- Последняя цель используется для обеих клиентских меток.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.ClientMarkChar(3, target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientmarkchar-3-неверное-действие--класс-сценария"></a>
#### 3. Неверное действие — класс сценария

**Параметры и ход выполнения:**

- Ноль не входит в набор действий и приводит к сообщению об ошибке.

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
        UO.ClientMarkChar(0, "self");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientmarkchar-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-clientmarkchar-uoclientmarkcharactionindex-id--uoclientmarkcharanyany"></a>
#### `UO.ClientMarkChar(actionIndex, id)` — `UO.ClientMarkChar(Any,Any)`

**Параметры:** `actionIndex` (Any), `id` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ClientMarkChar`](RU-Runtime-Helpers-C#helper-c93867236dc9ea37).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientMarkChar`](RU-Runtime-Helpers-3#helper-385eb9360b147d46): `bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(actionIndex)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void ClientMarkChar(InjectionValue actionIndex, InjectionValue id)

            => bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientpath"></a>

[Українська](UO-Commands-04#entry-api-uo-clientpath) · [Русский](RU-UO-Commands-04#entry-api-uo-clientpath) · [English](EN-UO-Commands-03#entry-api-uo-clientpath) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientpath) · [Français](FR-UO-Commands-04#entry-api-uo-clientpath) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientpath) · [Español](ES-UO-Commands-04#entry-api-uo-clientpath) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientpath) · [日本語](JA-UO-Commands-04#entry-api-uo-clientpath) · [한국어](KO-UO-Commands-04#entry-api-uo-clientpath)

<a name="entry-api-uo-clientpath-uoclientpath"></a>
## UO.ClientPath

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-clientpath-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.ClientPath();
```

Возвращает каталог установки/исполняемых файлов клиента.

<a name="entry-api-uo-clientpath-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-clientpath-возвращает"></a>
### Возвращает

string — путь к каталогу. Это не bool, не массив и не ID. Пустой путь означает, что значение недоступно; не используйте его как текущую рабочую папку по умолчанию.

<a name="entry-api-uo-clientpath-поведение"></a>
### Поведение

- Читается CUOEnviroment.ExecutablePath. Это не маршрут движения, не список точек, не папка скрипта и не путь к данным игры.
- Команда только читает путь, ничего не открывает, не создаёт и не сохраняет. Конечный разделитель не следует предполагать; пример helper добавляет его при необходимости.
- Имя является игровым/клиентским API и пишется с UO. ClientPath возвращает каталог клиента, ClientProfilePath — каталог активного профиля.

<a name="entry-api-uo-clientpath-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-clientpath-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.ClientPath();
UO.Print("ClientPath: " + Convert.ToString(result));
```

<a name="entry-api-uo-clientpath-1-прочитать-путь--прямой-скрипт"></a>
#### 1. Прочитать путь — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет. folder — строка; пустое значение обрабатывается отдельно.

```csharp
var folder = UO.ClientPath();
if (Truth(folder == ""))
{
    UO.Print("Folder is not available");
    return null;
}
UO.Print(folder);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientpath-2-сравнить-папку-клиента-с-папкой-профиля--функция-сценария"></a>
#### 2. Сравнить папку клиента с папкой профиля — функция сценария

**Параметры и ход выполнения:**

- Эти папки имеют разное назначение. Скрипт выводит обе строки, не меняя конфигурацию или профиль.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var client = UO.ClientPath();
    var profile = UO.ClientProfilePath();
    UO.Print("Client: " + client);
    if (Truth(profile == ""))
    {
        UO.Print("No current profile");
    }
    else
    {
        UO.Print("Profile: " + profile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientpath-3-полная-функция-построения-пути-к-своему-файлу--класс-сценария"></a>
#### 3. Полная функция построения пути к своему файлу — класс сценария

**Параметры и ход выполнения:**

- ChildPath показана целиком: folder — полученный каталог, leaf — имя файла. Это соединение строк для заданного имени, не универсальный нормализатор путей.
- Файл не создаётся и не читается; сначала можно проверить полученную строку.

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
        var folder = UO.ClientPath();
        var filePath = ChildPath(folder, "sample.json");
        if (Truth(filePath != ""))
        {
            UO.Print("Example path: " + filePath);
        }

        return null;
    }

    dynamic ChildPath(dynamic folder, dynamic leaf)
    {
        if (Truth(folder == ""))
        {
            return "";
        }

        var last = Right(folder, 1);
        if (Truth(last == "/") || Truth(last == "\\"))
        {
            return folder + leaf;
        }

        return folder + "/" + leaf;
    }

    string Right(object? value, int count)
    {
        string text = Convert.ToString(value) ?? "";
        return text[Math.Max(0, text.Length - count)..];
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientpath-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-clientpath-uoclientpath--uoclientpath"></a>
#### `UO.ClientPath()` — `UO.ClientPath()`

**Параметры:** Параметров нет.

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-C#helper-cd6115196f08b7e0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](RU-Runtime-Helpers-3#helper-3422af6b90270cdd): `bridge.ClientPath`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clientpath": return new InjectionValue(bridge.ClientPath);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientprint"></a>

[Українська](UO-Commands-04#entry-api-uo-clientprint) · [Русский](RU-UO-Commands-04#entry-api-uo-clientprint) · [English](EN-UO-Commands-03#entry-api-uo-clientprint) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientprint) · [Français](FR-UO-Commands-04#entry-api-uo-clientprint) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientprint) · [Español](ES-UO-Commands-04#entry-api-uo-clientprint) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientprint) · [日本語](JA-UO-Commands-04#entry-api-uo-clientprint) · [한국어](KO-UO-Commands-04#entry-api-uo-clientprint)

<a name="entry-api-uo-clientprint-uoclientprint"></a>
## UO.ClientPrint

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-clientprint-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ClientPrint(object? text);
```

Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.

<a name="entry-api-uo-clientprint-параметры"></a>
### Параметры

<a name="entry-api-uo-clientprint-возвращает"></a>
### Возвращает

Вызов метода с возвращаемым типом `void` пишется как самостоятельный оператор C#; присваивать или проверять результат нельзя. Завершение оператора не является подтверждением игрового сервера.

<a name="entry-api-uo-clientprint-поведение"></a>
### Поведение

- Сообщение идёт в нижнюю левую область игрового окна и локальный журнал. Копия доступна в выводе IDE. В общем журнале менеджера включите фильтр сообщений скриптов (script): запись доступна и без игрового окна. Фильтр серверных системных сообщений (system) такие записи не выбирает. Сетевой пакет речи не отправляется. Для надписи над головой есть UO.CharPrint.
- `UO.Print` добавляет новую запись в журнал игровых сообщений: сначала прочитайте или сохраните нужную строку/результат поиска, затем запишите диагностическое сообщение. В быстром цикле записывайте сообщения при изменениях, а не на каждой итерации.
- Используется цвет системных сообщений данного скриптового runtime: первоначально 0x0440, изменяется UO.ConColor. Это локальная запись; имя команды не означает отправку серверу.
- [UO.Print](RU-UO-Commands-25#entry-api-uo-print) · [UO.CharPrint](RU-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](RU-UO-Commands-26#entry-api-uo-say) · [UO.ConColor](RU-UO-Commands-05#entry-api-uo-concolor)

<a name="entry-api-uo-clientprint-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-clientprint-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой и не возвращает значение (`void`). Текст сообщения указан прямо в вызове.

```csharp
UO.ClientPrint("Hello from C#");
```

<a name="entry-api-uo-clientprint-1-краткий-отчёт--прямой-скрипт"></a>
#### 1. Краткий отчёт — прямой скрипт

**Параметры и ход выполнения:**

- processed=12 — демонстрационное число уже обработанных предметов. Convert.ToString превращает его в строку. Этот пример только сообщает число, сам предметы не переносит.

```csharp
var processed = 12;
UO.ClientPrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-clientprint-2-предупреждение-о-перегрузе--функция-сценария"></a>
#### 2. Предупреждение о перегрузе — функция сценария

**Параметры и ход выполнения:**

- Читаются вес и максимум персонажа. Нулевой/неизвестный максимум не считается перегрузом. При weight >= maximum печатается одна строка и Main завершается; предметы не выбрасываются.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ClientPrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientprint-3-сообщать-только-об-изменении-веса--класс-сценария"></a>
#### 3. Сообщать только об изменении веса — класс сценария

**Параметры и ход выполнения:**

- Main запоминает вес, ждёт 1000 миллисекунд и вызывает полностью объявленный ReportWeight. Помощник печатает только если вес изменился и возвращает новый вес для следующей проверки. Сам он не создаёт бесконечный цикл.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ClientPrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientprint-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-clientprint-uoclientprinttext--uoclientprintany"></a>
#### `UO.ClientPrint(text)` — `UO.ClientPrint(Any)`

**Параметры:** `text` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-F#helper-fb3378221a657d3f).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "addtojournal":

                case "addtosystemjournal":

                case "clientprint":

                    SystemMessage(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientprintex"></a>

[Українська](UO-Commands-04#entry-api-uo-clientprintex) · [Русский](RU-UO-Commands-04#entry-api-uo-clientprintex) · [English](EN-UO-Commands-03#entry-api-uo-clientprintex) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientprintex) · [Français](FR-UO-Commands-04#entry-api-uo-clientprintex) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientprintex) · [Español](ES-UO-Commands-04#entry-api-uo-clientprintex) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientprintex) · [日本語](JA-UO-Commands-04#entry-api-uo-clientprintex) · [한국어](KO-UO-Commands-04#entry-api-uo-clientprintex)

<a name="entry-api-uo-clientprintex-uoclientprintex"></a>
## UO.ClientPrintEx

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-clientprintex-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ClientPrintEx(object? senderID, object? color, object? font, object? text);
```

Создаёт видимую только вам надпись над загруженным объектом: например, пометку выбранной цели или предупреждение над своим персонажем. Это не речь персонажа и не сообщение внизу игрового окна.

<a name="entry-api-uo-clientprintex-параметры"></a>
### Параметры

- `senderID` — Serial объекта, а не graphic/type или координата. UO.CharPrint в форме с тремя аргументами понимает также self, lasttarget и сохранённые имена объектов. Для SenderID в UO.ClientPrintEx используйте число, например UO.Hex2Int(UO.GetSerial("self")); строковые псевдонимы там не разрешаются как объекты.
- `color` — UO hue, а не RGB. Берутся младшие 16 бит числа; 0x0044 — пример. -1 превращается в 0xFFFF, а не означает «любой цвет». Цвет ConColor здесь не используется.
- `font` — Номер шрифта UO, не размер в пунктах и не имя Windows-шрифта. Число ограничивается диапазоном 0..255; наличие конкретного шрифта зависит от файлов игры. В примере 3 — обычный номер шрифта.

<a name="entry-api-uo-clientprintex-возвращает"></a>
### Возвращает

Вызов метода с возвращаемым типом `void` пишется как самостоятельный оператор C#; присваивать или проверять результат нельзя. Завершение оператора не является подтверждением игрового сервера.

<a name="entry-api-uo-clientprintex-поведение"></a>
### Поведение

- Объект должен существовать в загруженном мире и не быть удалённым; пустой текст или отсутствующая цель не рисуются. Команда не загружает объект с сервера. Сервер и другие игроки эту надпись не получают. Без игрового окна надпись невозможно увидеть в мире; это не замена системному журналу менеджера.
- UO.CharPrint(color, msg) выбирает своего персонажа. UO.CharPrint(id, color, msg) выбирает указанный объект. Обе формы используют шрифт 3. UO.ClientPrintEx требует все четыре аргумента в порядке SenderID, Color, Font, Text.
- Номер шрифта UO, не размер в пунктах и не имя Windows-шрифта. Число ограничивается диапазоном 0..255; наличие конкретного шрифта зависит от файлов игры. В примере 3 — обычный номер шрифта.
- GetSerial возвращает hex-строку. Hex2Int превращает её в int перед сравнением с числом 0; строку "0x00000000" нельзя проверять как число 0.
- [UO.Print](RU-UO-Commands-25#entry-api-uo-print) · [UO.CharPrint](RU-UO-Commands-03#entry-api-uo-charprint) · [UO.ClientPrintEx](RU-UO-Commands-04#entry-api-uo-clientprintex) · [UO.AddToSystemJournalEx](RU-UO-Commands-01#entry-api-uo-addtosystemjournalex)

<a name="entry-api-uo-clientprintex-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-clientprintex-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ClientPrintEx");
UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready");
```

<a name="entry-api-uo-clientprintex-1-uoclientprintex--1--прямой-скрипт"></a>
#### 1. UO.ClientPrintEx — 1 — прямой скрипт

**Параметры и ход выполнения:**

- Первая форма CharPrint помещает Ready над своим персонажем. ClientPrintEx получает его serial через UO.Hex2Int(UO.GetSerial("self")) и явно передаёт шрифт 3. Надпись не включает никакой игровой режим.
- GetSerial возвращает hex-строку. Hex2Int превращает её в int перед сравнением с числом 0; строку "0x00000000" нельзя проверять как число 0.

```csharp
UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready");
```

<a name="entry-api-uo-clientprintex-2-uoclientprintex--2--функция-сценария"></a>
#### 2. UO.ClientPrintEx — 2 — функция сценария

**Параметры и ход выполнения:**

- target — serial последней цели. Ноль означает, что в этом примере отмечать некого. Selected target — только локальная подпись: цель не атакуется и активный серверный таргет не заполняется.
- GetSerial возвращает hex-строку. Hex2Int превращает её в int перед сравнением с числом 0; строку "0x00000000" нельзя проверять как число 0.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.Hex2Int(UO.GetSerial("lasttarget"));
    if (Truth(target != 0))
    {
        UO.ClientPrintEx(target, 0x0044, 3, "Selected target");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientprintex-3-uoclientprintex--3--класс-сценария"></a>
#### 3. UO.ClientPrintEx — 3 — класс сценария

**Параметры и ход выполнения:**

- ShowWeightWarning полностью объявлена ниже. Она сравнивает вес с положительным известным пределом и пишет над своим персонажем только при перегрузе; ничего не выбрасывает. Convert.ToString превращает вес в текст.
- GetSerial возвращает hex-строку. Hex2Int превращает её в int перед сравнением с числом 0; строку "0x00000000" нельзя проверять как число 0.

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
        ShowWeightWarning(UO.Weight(), UO.MaxWeight());
        return null;
    }

    void ShowWeightWarning(dynamic weight, dynamic maximum)
    {
        if (Truth(maximum > 0) && Truth(weight >= maximum))
        {
            UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Too heavy: " + Convert.ToString(weight));
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientprintex-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-clientprintex-uoclientprintexsenderid-color-font-text--uoclientprintexanyanyanyany"></a>
#### `UO.ClientPrintEx(senderID, color, font, text)` — `UO.ClientPrintEx(Any,Any,Any,Any)`

**Параметры:** `senderID` (Any), `color` (Any), `font` (Any), `text` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-7#helper-70cefee220f133ae).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrintEx`](RU-Runtime-Helpers-B#helper-bbd923faacaec229): `bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(3)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clientprintex":

                    bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientprofilepath"></a>

[Українська](UO-Commands-04#entry-api-uo-clientprofilepath) · [Русский](RU-UO-Commands-04#entry-api-uo-clientprofilepath) · [English](EN-UO-Commands-04#entry-api-uo-clientprofilepath) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientprofilepath) · [Français](FR-UO-Commands-04#entry-api-uo-clientprofilepath) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientprofilepath) · [Español](ES-UO-Commands-04#entry-api-uo-clientprofilepath) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientprofilepath) · [日本語](JA-UO-Commands-04#entry-api-uo-clientprofilepath) · [한국어](KO-UO-Commands-04#entry-api-uo-clientprofilepath)

<a name="entry-api-uo-clientprofilepath-uoclientprofilepath"></a>
## UO.ClientProfilePath

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-clientprofilepath-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.ClientProfilePath();
```

Возвращает текущий каталог профиля клиента.

<a name="entry-api-uo-clientprofilepath-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-clientprofilepath-возвращает"></a>
### Возвращает

string — путь к каталогу. Это не bool, не массив и не ID. Пустой путь означает, что значение недоступно; не используйте его как текущую рабочую папку по умолчанию.

<a name="entry-api-uo-clientprofilepath-поведение"></a>
### Поведение

- Читается ProfileManager.ProfilePath; если профиль ещё не выбран, возвращается пустая строка. Сам вызов не создаёт профиль и не переносит настройки.
- Команда только читает путь, ничего не открывает, не создаёт и не сохраняет. Конечный разделитель не следует предполагать; пример helper добавляет его при необходимости.
- Имя является игровым/клиентским API и пишется с UO. ClientPath возвращает каталог клиента, ClientProfilePath — каталог активного профиля.

<a name="entry-api-uo-clientprofilepath-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-clientprofilepath-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.ClientProfilePath();
UO.Print("ClientProfilePath: " + Convert.ToString(result));
```

<a name="entry-api-uo-clientprofilepath-1-прочитать-путь--прямой-скрипт"></a>
#### 1. Прочитать путь — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет. folder — строка; пустое значение обрабатывается отдельно.

```csharp
var folder = UO.ClientProfilePath();
if (Truth(folder == ""))
{
    UO.Print("Folder is not available");
    return null;
}
UO.Print(folder);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientprofilepath-2-сравнить-папку-клиента-с-папкой-профиля--функция-сценария"></a>
#### 2. Сравнить папку клиента с папкой профиля — функция сценария

**Параметры и ход выполнения:**

- Эти папки имеют разное назначение. Скрипт выводит обе строки, не меняя конфигурацию или профиль.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var client = UO.ClientPath();
    var profile = UO.ClientProfilePath();
    UO.Print("Client: " + client);
    if (Truth(profile == ""))
    {
        UO.Print("No current profile");
    }
    else
    {
        UO.Print("Profile: " + profile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientprofilepath-3-полная-функция-построения-пути-к-своему-файлу--класс-сценария"></a>
#### 3. Полная функция построения пути к своему файлу — класс сценария

**Параметры и ход выполнения:**

- ChildPath показана целиком: folder — полученный каталог, leaf — имя файла. Это соединение строк для заданного имени, не универсальный нормализатор путей.
- Файл не создаётся и не читается; сначала можно проверить полученную строку.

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
        var folder = UO.ClientProfilePath();
        var filePath = ChildPath(folder, "sample.json");
        if (Truth(filePath != ""))
        {
            UO.Print("Example path: " + filePath);
        }

        return null;
    }

    dynamic ChildPath(dynamic folder, dynamic leaf)
    {
        if (Truth(folder == ""))
        {
            return "";
        }

        var last = Right(folder, 1);
        if (Truth(last == "/") || Truth(last == "\\"))
        {
            return folder + leaf;
        }

        return folder + "/" + leaf;
    }

    string Right(object? value, int count)
    {
        string text = Convert.ToString(value) ?? "";
        return text[Math.Max(0, text.Length - count)..];
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientprofilepath-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-clientprofilepath-uoclientprofilepath--uoclientprofilepath"></a>
#### `UO.ClientProfilePath()` — `UO.ClientProfilePath()`

**Параметры:** Параметров нет.

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-A#helper-a7ddadfc918f28b2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](RU-Runtime-Helpers-0#helper-03791d9cd245078e): `bridge.CurrentProfilePath`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "shardpath":

                case "clientprofilepath": return new InjectionValue(bridge.CurrentProfilePath);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


