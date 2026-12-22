# Команды UO 21

<a name="entry-api-uo-isrunning"></a>

<a name="entry-api-uo-isrunning-uoisrunning"></a>
## UO.IsRunning

[Українська](UO-Topic-movement#uo-isrunning) · [Русский](RU-UO-Topic-movement#uo-isrunning) · [English](EN-UO-Topic-movement#uo-isrunning) · [Deutsch](DE-UO-Topic-movement#uo-isrunning) · [Français](FR-UO-Topic-movement#uo-isrunning) · [Italiano](IT-UO-Topic-movement#uo-isrunning) · [Español](ES-UO-Topic-movement#uo-isrunning) · [繁體中文](ZH-TW-UO-Topic-movement#uo-isrunning) · [日本語](JA-UO-Topic-movement#uo-isrunning) · [한국어](KO-UO-Topic-movement#uo-isrunning)

<a name="entry-api-uo-isrunning-uo-isrunning-c-сигнатуры"></a>
<a name="entry-api-uo-isrunning-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.IsRunning(object? objID);
```

Проверяет флаг бега в последнем известном направлении mobile.

<a name="entry-api-uo-isrunning-uo-isrunning-параметры"></a>
<a name="entry-api-uo-isrunning-параметры"></a>
### Параметры

- `objID` — Обязательный serial/ID конкретного объекта: int, hex-строка либо алиас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse или имя AddObject. Это не graphic/type. Неустановленное имя разрешается в 0; никакой новый target команда не открывает. Аргумент обязателен; для себя передайте self.

<a name="entry-api-uo-isrunning-uo-isrunning-возвращает"></a>
<a name="entry-api-uo-isrunning-возвращает"></a>
### Возвращает

int 1 — загруженный mobile имеет признак Direction.Running. int 0 — признак отсутствует, объект не является mobile, неизвестен или удалён. Последний флаг бега может сохраниться после остановки. Это не активность маршрута, не скорость и не количество оставшихся шагов. Для движения self используйте также Moving().

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="entry-api-uo-isrunning-uo-isrunning-поведение"></a>
<a name="entry-api-uo-isrunning-поведение"></a>
### Поведение

- Читается локальная модель клиента; запросов серверу, ожидания и перемещения нет.
- Результат относится к моменту чтения. После UO.Wait или другого действия объект и его флаги могут измениться.
- Последний флаг бега может сохраниться после остановки. Это не активность маршрута, не скорость и не количество оставшихся шагов. Для движения self используйте также Moving().

<a name="entry-api-uo-isrunning-uo-isrunning-самостоятельные-c-скрипты"></a>
<a name="entry-api-uo-isrunning-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-isrunning-uo-isrunning-простой-пример"></a>
<a name="entry-api-uo-isrunning-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.IsRunning("self");
UO.Print("IsRunning: " + Convert.ToString(result));
```

<a name="entry-api-uo-isrunning-uo-isrunning-1-проверить-собственное-состояние--прямой-скрипт"></a>
<a name="entry-api-uo-isrunning-1-проверить-собственное-состояние--прямой-скрипт"></a>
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

<a name="entry-api-uo-isrunning-uo-isrunning-2-проверить-выбранного-mobile--функция-сценария"></a>
<a name="entry-api-uo-isrunning-2-проверить-выбранного-mobile--функция-сценария"></a>
#### 2. Проверить выбранного mobile — функция сценария

**Параметры и ход выполнения:**

- IsNpc исключает предмет и неизвестный объект. target сохраняет один serial, а не живую ссылку на меняющийся lasttarget.
- Результат относится к полю Direction.Running. Данные обновляются только после получения соответствующего состояния клиентом.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-isrunning-uo-isrunning-3-сравнить-состояние-до-и-после-паузы--класс-сценария"></a>
<a name="entry-api-uo-isrunning-3-сравнить-состояние-до-и-после-паузы--класс-сценария"></a>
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isrunning-uo-isrunning-реализация-команды"></a>
<a name="entry-api-uo-isrunning-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-isrunning-uo-isrunning-uoisrunningobjid--uoisrunningany"></a>
<a name="entry-api-uo-isrunning-uoisrunningobjid--uoisrunningany"></a>
#### `UO.IsRunning(objID)` — `UO.IsRunning(Any)`

**Параметры:** `objID` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-5#helper-5e617299a76d225d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun`](RU-Runtime-Helpers-A#helper-a10a815b62b6f713): `bridge.GetRun(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "isrunning": return new InjectionValue(bridge.GetRun(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-isrunning-uo-laststepquseddoor"></a>


<a name="entry-api-uo-istrade"></a>

[Українська](UO-Commands-20#entry-api-uo-istrade) · [Русский](RU-UO-Commands-21#entry-api-uo-istrade) · [English](EN-UO-Commands-16#entry-api-uo-istrade) · [Deutsch](DE-UO-Commands-17#entry-api-uo-istrade) · [Français](FR-UO-Commands-17#entry-api-uo-istrade) · [Italiano](IT-UO-Commands-17#entry-api-uo-istrade) · [Español](ES-UO-Commands-17#entry-api-uo-istrade) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-istrade) · [日本語](JA-UO-Commands-19#entry-api-uo-istrade) · [한국어](KO-UO-Commands-18#entry-api-uo-istrade)

<a name="entry-api-uo-istrade-uoistrade"></a>
## UO.IsTrade

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-istrade-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.IsTrade();
```

Проверяет наличие открытого окна безопасного обмена.

<a name="entry-api-uo-istrade-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-istrade-возвращает"></a>
### Возвращает

int: 1 (условие выполнено) — есть открытый обмен; 0 (условие не выполнено) — нет.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="entry-api-uo-istrade-поведение"></a>
### Поведение

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade нумеруют окна с 1; TradeContainer/TradeOpponent/TradeName и все формы TradeCheck — с 0. Это явная совместимость данного клиента: внешние справочники разных движков используют разные начала отсчёта.
- Чтение выполняется на игровом потоке по живым окнам текущего мира. Закрытые окна не считаются. Вызовы чтения не отправляют пакетов и не ждут ответа. Порядок UI может меняться при открытии, закрытии и переносе окна наверх; номер не является постоянным идентификатором.
- ConfirmTrade и запись своего TradeCheck отправляют пакет только при изменении согласия. Чужое согласие задаёт сервер. CancelTrade отправляет отмену один раз. 1/true — локальное состояние/обработка, а не гарантия завершения обмена. Имена и оба согласия не доказывают, что состав предметов не изменился.

<a name="entry-api-uo-istrade-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-istrade-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.IsTrade();
UO.Print("IsTrade: " + Convert.ToString(result));
```

<a name="entry-api-uo-istrade-1-прямое-чтение-или-действие--прямой-скрипт"></a>
#### 1. Прямое чтение или действие — прямой скрипт

**Параметры и ход выполнения:**

- Вызов сделан один раз, результат сохранён в value/result. 0 — первый индекс, 1 — первый номер (см. синтаксис этой команды). HEX показывает числовой serial; Convert.ToString — число или строку.

```csharp
var value = UO.IsTrade();
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-istrade-2-другой-сценарий-и-параметры--функция-сценария"></a>
#### 2. Другой сценарий и параметры — функция сценария

**Параметры и ход выполнения:**

- before/after — два отдельных снимка с интервалом 500 миллисекунд. Пауза не ждёт конкретный обмен; между чтениями состояние может измениться несколько раз.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.IsTrade();
    await Delay(500);
    var after = UO.IsTrade();
    UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-istrade-3-полный-помощник-со-всеми-функциями--класс-сценария"></a>
#### 3. Полный помощник со всеми функциями — класс сценария

**Параметры и ход выполнения:**

- Помощник приведён полностью и действительно вызывается из Main. Проверки диапазона/ID снижают риск ошибки, но несколько вызовов не атомарны: окно может смениться между ними. Для действия expectedPartner — сохранённый serial персонажа; это не проверка цены или содержимого обмена.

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
        var value = ReadTradeState();
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeState()
    {
        return UO.IsTrade();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-istrade-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-istrade-uoistrade--uoistrade"></a>
#### `UO.IsTrade()` — `UO.IsTrade()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-0#helper-0ccdc1949a57d12c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTrade`](RU-Runtime-Helpers-E#helper-eff247e972bae18d): `bridge.IsTrade()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "istrade": return new InjectionValue(bridge.IsTrade());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-istreetile"></a>

[Українська](UO-Commands-20#entry-api-uo-istreetile) · [Русский](RU-UO-Commands-21#entry-api-uo-istreetile) · [English](EN-UO-Commands-16#entry-api-uo-istreetile) · [Deutsch](DE-UO-Commands-17#entry-api-uo-istreetile) · [Français](FR-UO-Commands-17#entry-api-uo-istreetile) · [Italiano](IT-UO-Commands-17#entry-api-uo-istreetile) · [Español](ES-UO-Commands-17#entry-api-uo-istreetile) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-istreetile) · [日本語](JA-UO-Commands-19#entry-api-uo-istreetile) · [한국어](KO-UO-Commands-18#entry-api-uo-istreetile)

<a name="entry-api-uo-istreetile-uoistreetile"></a>
## UO.IsTreeTile

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-istreetile-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.IsTreeTile(object? x, object? y);
```

Проверяет признаки клетки по локальным данным карты.

<a name="entry-api-uo-istreetile-параметры"></a>
### Параметры

- `x` — int X клетки текущей карты; мировая координата, не экранный пиксель.
- `y` — int Y клетки текущей карты; мировая координата, не экранный пиксель.

<a name="entry-api-uo-istreetile-возвращает"></a>
### Возвращает

Числовой флаг int: 1 — найден объект, соответствующий условию; 0 — такого объекта нет или клетка/карта недоступна.

<a name="entry-api-uo-istreetile-поведение"></a>
### Поведение

- AnyTileAt обходит TNext-цепочку загруженной клетки. Условие IsTreeTile: Static/Multi, распознанный StaticFilters.IsTree.
- Проверка описывает локальные tiledata/фильтры. Она не обещает наличие добываемого ресурса, проходимость, дальность или разрешение сервера на добычу.

<a name="entry-api-uo-istreetile-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-istreetile-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.IsTreeTile(UO.GetX(), UO.GetY());
UO.Print("IsTreeTile: " + Convert.ToString(result));
```

<a name="entry-api-uo-istreetile-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Проверяет признаки клетки по локальным данным карты.

```csharp
UO.Print(UO.IsTreeTile(UO.GetX(), UO.GetY()));
```

<a name="entry-api-uo-istreetile-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- AnyTileAt обходит TNext-цепочку загруженной клетки. Условие IsTreeTile: Static/Multi, распознанный StaticFilters.IsTree.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsTreeTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-istreetile-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Проверка описывает локальные tiledata/фильтры. Она не обещает наличие добываемого ресурса, проходимость, дальность или разрешение сервера на добычу.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var before = UO.IsTreeTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsTreeTile(x, y));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-istreetile-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-istreetile-uoistreetilex-y--uoistreetileanyany"></a>
#### `UO.IsTreeTile(x, y)` — `UO.IsTreeTile(Any,Any)`

**Параметры:** `x` (Any), `y` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.IsTreeTile`](RU-Runtime-Helpers-6#helper-6dcd41d0b81b99cc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTreeTile`](RU-Runtime-Helpers-8#helper-8578db0117182c4c): `bridge.IsTreeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int IsTreeTile(InjectionValue x, InjectionValue y) => bridge.IsTreeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-iswaittargetactive"></a>

[Українська](UO-Commands-20#entry-api-uo-iswaittargetactive) · [Русский](RU-UO-Commands-21#entry-api-uo-iswaittargetactive) · [English](EN-UO-Commands-16#entry-api-uo-iswaittargetactive) · [Deutsch](DE-UO-Commands-17#entry-api-uo-iswaittargetactive) · [Français](FR-UO-Commands-18#entry-api-uo-iswaittargetactive) · [Italiano](IT-UO-Commands-17#entry-api-uo-iswaittargetactive) · [Español](ES-UO-Commands-17#entry-api-uo-iswaittargetactive) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-iswaittargetactive) · [日本語](JA-UO-Commands-19#entry-api-uo-iswaittargetactive) · [한국어](KO-UO-Commands-18#entry-api-uo-iswaittargetactive)

<a name="entry-api-uo-iswaittargetactive-uoiswaittargetactive"></a>
## UO.IsWaitTargetActive

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-iswaittargetactive-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.IsWaitTargetActive();
```

Проверяет, остались ли подготовленные ответы в очереди target.

<a name="entry-api-uo-iswaittargetactive-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-iswaittargetactive-возвращает"></a>
### Возвращает

int 1 — есть неотменённая отложенная цель объекта, тайла или отмена следующего прицела; 0 — очередь пуста. Это не наличие открытого курсора; для курсора используйте TargetPresent/Targeting.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="entry-api-uo-iswaittargetactive-поведение"></a>
### Поведение

- Читается очередь всего клиента. Если одновременно работают несколько процедур, учитываются ответы каждой из них.
- Ноль означает только отсутствие ожидающего ответа. Он не подтверждает успешное применение навыка или заклинания на сервере.

<a name="entry-api-uo-iswaittargetactive-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-iswaittargetactive-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.IsWaitTargetActive();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-iswaittargetactive-1-проверить-подготовку--прямой-скрипт"></a>
#### 1. Проверить подготовку — прямой скрипт

**Параметры и ход выполнения:**

- После WaitTargetSelf и до серверного target ожидается 1.
- CancelWaitTarget убирает очередь; следующая проверка даст 0.

```csharp
UO.WaitTargetSelf();
UO.Print(Convert.ToString(UO.IsWaitTargetActive()));
UO.CancelWaitTarget();
```

<a name="entry-api-uo-iswaittargetactive-2-ограниченно-дождаться-расходования-ответа--функция-сценария"></a>
#### 2. Ограниченно дождаться расходования ответа — функция сценария

**Параметры и ход выполнения:**

- Параметров у проверки нет. UO.Wait=50 мс, максимум 20 ожиданий.
- При оставшемся ответе он отменяется. Проверку результата серверного действия добавляйте отдельно.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var attempts = 0;
    while (Truth(UO.IsWaitTargetActive()) && Truth(attempts < 20))
    {
        await Delay(50);
        attempts = attempts + 1;
    }

    if (Truth(UO.IsWaitTargetActive()))
    {
        UO.CancelWaitTarget();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-iswaittargetactive-3-показать-разницу-между-очередью-и-прицелом--класс-сценария"></a>
#### 3. Показать разницу между очередью и прицелом — класс сценария

**Параметры и ход выполнения:**

- Первая строка показывает отложенные ответы, вторая — состояние прицела.
- Возможна очередь без курсора и курсор без очереди; эти значения не взаимозаменяемы.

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
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        UO.Print("Cursor: " + Convert.ToString(UO.TargetPresent()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-iswaittargetactive-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-iswaittargetactive-uoiswaittargetactive--uoiswaittargetactive"></a>
#### `UO.IsWaitTargetActive()` — `UO.IsWaitTargetActive()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-7#helper-78ff6b4281589647).
- [`InjectionScript.Runtime.InjectionApiUO.Waiting`](RU-Runtime-Helpers-E#helper-e1bada92fcb5c152): `Waiting()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "iswaittargetactive": return new InjectionValue(Waiting());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-iswarmode"></a>

[Українська](UO-Commands-21#entry-api-uo-iswarmode) · [Русский](RU-UO-Commands-21#entry-api-uo-iswarmode) · [English](EN-UO-Commands-16#entry-api-uo-iswarmode) · [Deutsch](DE-UO-Commands-17#entry-api-uo-iswarmode) · [Français](FR-UO-Commands-18#entry-api-uo-iswarmode) · [Italiano](IT-UO-Commands-17#entry-api-uo-iswarmode) · [Español](ES-UO-Commands-17#entry-api-uo-iswarmode) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-iswarmode) · [日本語](JA-UO-Commands-19#entry-api-uo-iswarmode) · [한국어](KO-UO-Commands-18#entry-api-uo-iswarmode)

<a name="entry-api-uo-iswarmode-uoiswarmode"></a>
## UO.IsWarMode

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-iswarmode-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.IsWarMode(object? objID);
```

Проверяет боевую стойку mobile.

<a name="entry-api-uo-iswarmode-параметры"></a>
### Параметры

- `objID` — Обязательный serial/ID конкретного объекта: int, hex-строка либо алиас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse или имя AddObject. Это не graphic/type. Неустановленное имя разрешается в 0; никакой новый target команда не открывает. Аргумент обязателен; для себя передайте self.

<a name="entry-api-uo-iswarmode-возвращает"></a>
### Возвращает

int 1 — загруженный mobile имеет признак InWarMode. int 0 — признак отсутствует, объект не является mobile, неизвестен или удалён. Не сообщает, кого атакует персонаж, и не включает боевой режим. Чтение чужого режима ограничено полученными от сервера данными.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="entry-api-uo-iswarmode-поведение"></a>
### Поведение

- Читается локальная модель клиента; запросов серверу, ожидания и перемещения нет.
- Результат относится к моменту чтения. После UO.Wait или другого действия объект и его флаги могут измениться.
- Не сообщает, кого атакует персонаж, и не включает боевой режим. Чтение чужого режима ограничено полученными от сервера данными.

<a name="entry-api-uo-iswarmode-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-iswarmode-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.IsWarMode("self");
UO.Print("IsWarMode: " + Convert.ToString(result));
```

<a name="entry-api-uo-iswarmode-1-проверить-собственное-состояние--прямой-скрипт"></a>
#### 1. Проверить собственное состояние — прямой скрипт

**Параметры и ход выполнения:**

- Аргумент self явно выбирает своего персонажа. state — только 1/0.
- Не сообщает, кого атакует персонаж, и не включает боевой режим. Чтение чужого режима ограничено полученными от сервера данными.

```csharp
var state = UO.IsWarMode("self");
if (Truth(state))
{
    UO.Print("Combat stance is active");
}
else
{
    UO.Print("Combat stance is inactive");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-iswarmode-2-проверить-выбранного-mobile--функция-сценария"></a>
#### 2. Проверить выбранного mobile — функция сценария

**Параметры и ход выполнения:**

- IsNpc исключает предмет и неизвестный объект. target сохраняет один serial, а не живую ссылку на меняющийся lasttarget.
- Результат относится к полю InWarMode. Данные обновляются только после получения соответствующего состояния клиентом.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsWarMode(target);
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

<a name="entry-api-uo-iswarmode-3-сравнить-состояние-до-и-после-паузы--класс-сценария"></a>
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
            var before = UO.IsWarMode(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsWarMode(target);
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-iswarmode-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-iswarmode-uoiswarmodeobjid--uoiswarmodeany"></a>
#### `UO.IsWarMode(objID)` — `UO.IsWarMode(Any)`

**Параметры:** `objID` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-9#helper-9a336a317d3ff622).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsWarMode`](RU-Runtime-Helpers-8#helper-873267b0dfd86703): `bridge.IsWarMode(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.WarMode`](RU-Runtime-Helpers-2#helper-2663962ee080d5f2): `WarMode()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "iswarmode": return new InjectionValue(arguments.Length > 0 ? bridge.IsWarMode(Arg(0)) : WarMode());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-iswatertile"></a>

[Українська](UO-Commands-21#entry-api-uo-iswatertile) · [Русский](RU-UO-Commands-21#entry-api-uo-iswatertile) · [English](EN-UO-Commands-16#entry-api-uo-iswatertile) · [Deutsch](DE-UO-Commands-17#entry-api-uo-iswatertile) · [Français](FR-UO-Commands-18#entry-api-uo-iswatertile) · [Italiano](IT-UO-Commands-17#entry-api-uo-iswatertile) · [Español](ES-UO-Commands-17#entry-api-uo-iswatertile) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-iswatertile) · [日本語](JA-UO-Commands-19#entry-api-uo-iswatertile) · [한국어](KO-UO-Commands-18#entry-api-uo-iswatertile)

<a name="entry-api-uo-iswatertile-uoiswatertile"></a>
## UO.IsWaterTile

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-iswatertile-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.IsWaterTile(object? x, object? y);
```

Проверяет признаки клетки по локальным данным карты.

<a name="entry-api-uo-iswatertile-параметры"></a>
### Параметры

- `x` — int X клетки текущей карты; мировая координата, не экранный пиксель.
- `y` — int Y клетки текущей карты; мировая координата, не экранный пиксель.

<a name="entry-api-uo-iswatertile-возвращает"></a>
### Возвращает

Числовой флаг int: 1 — найден объект, соответствующий условию; 0 — такого объекта нет или клетка/карта недоступна.

<a name="entry-api-uo-iswatertile-поведение"></a>
### Поведение

- AnyTileAt обходит TNext-цепочку загруженной клетки. Условие IsWaterTile: Land с TileData.IsWet либо объект с допустимым static graphic и флагом IsWet.
- Проверка описывает локальные tiledata/фильтры. Она не обещает наличие добываемого ресурса, проходимость, дальность или разрешение сервера на добычу.

<a name="entry-api-uo-iswatertile-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-iswatertile-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.IsWaterTile(UO.GetX(), UO.GetY());
UO.Print("IsWaterTile: " + Convert.ToString(result));
```

<a name="entry-api-uo-iswatertile-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Проверяет признаки клетки по локальным данным карты.

```csharp
UO.Print(UO.IsWaterTile(UO.GetX(), UO.GetY()));
```

<a name="entry-api-uo-iswatertile-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- AnyTileAt обходит TNext-цепочку загруженной клетки. Условие IsWaterTile: Land с TileData.IsWet либо объект с допустимым static graphic и флагом IsWet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsWaterTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-iswatertile-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Проверка описывает локальные tiledata/фильтры. Она не обещает наличие добываемого ресурса, проходимость, дальность или разрешение сервера на добычу.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var before = UO.IsWaterTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsWaterTile(x, y));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-iswatertile-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-iswatertile-uoiswatertilex-y--uoiswatertileanyany"></a>
#### `UO.IsWaterTile(x, y)` — `UO.IsWaterTile(Any,Any)`

**Параметры:** `x` (Any), `y` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.IsWaterTile`](RU-Runtime-Helpers-1#helper-174e3f1711c255a3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsWaterTile`](RU-Runtime-Helpers-7#helper-7c40fe2ad071ff48): `bridge.IsWaterTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int IsWaterTile(InjectionValue x, InjectionValue y) => bridge.IsWaterTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isworldcellpassable"></a>

[Українська](UO-Commands-21#entry-api-uo-isworldcellpassable) · [Русский](RU-UO-Commands-21#entry-api-uo-isworldcellpassable) · [English](EN-UO-Commands-16#entry-api-uo-isworldcellpassable) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isworldcellpassable) · [Français](FR-UO-Commands-18#entry-api-uo-isworldcellpassable) · [Italiano](IT-UO-Commands-17#entry-api-uo-isworldcellpassable) · [Español](ES-UO-Commands-17#entry-api-uo-isworldcellpassable) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isworldcellpassable) · [日本語](JA-UO-Commands-19#entry-api-uo-isworldcellpassable) · [한국어](KO-UO-Commands-18#entry-api-uo-isworldcellpassable)

<a name="entry-api-uo-isworldcellpassable-uoisworldcellpassable"></a>
## UO.IsWorldCellPassable

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-isworldcellpassable-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.IsWorldCellPassable(object? currX, object? currY, object? currZ, object? destX, object? destY, object? destZ, object? worldNum);
```

Проверяет один переход в соседнюю мировую клетку и возвращает флаг проходимости вместе с высотой.

<a name="entry-api-uo-isworldcellpassable-параметры"></a>
### Параметры

- `currX` — Обязательная мировая координата X исходной клетки. Целое 0..65535 в пределах загруженной карты; это не координата гампа.
- `currY` — Обязательная мировая координата Y исходной клетки. Целое 0..65535 в пределах загруженной карты; это не координата гампа.
- `currZ` — Обязательная исходная высота −128..127. Это высота мира, не номер этажа. Недопустимая высота отклоняется, не обрезается.
- `destX` — Обязательная мировая координата X целевой клетки. Целое 0..65535 в пределах загруженной карты; это не координата гампа.
- `destY` — Обязательная мировая координата Y целевой клетки. Целое 0..65535 в пределах загруженной карты; это не координата гампа.
- `destZ` — Обязательный входной запасной Z, обычно CurrZ. Это не var: переменная не меняется и не задаёт требуемый этаж. Рассчитанную высоту читайте из результата [1]. Этот bridge всегда возвращает свою высоту; аргумент нужен для совместимости с формой Pascal.
- `worldNum` — Обязательный номер карты: UO.WorldNum(). Проверяется только текущая карта с известными размерами; другая карта не загружается.

<a name="entry-api-uo-isworldcellpassable-возвращает"></a>
### Возвращает

Array из двух int: [0] — проходимость, 1 (условие выполнено), 0 (условие не выполнено); [1] — рассчитанная Z. Только первый элемент логический. Сам массив нельзя сравнивать с true. Высота 0/отрицательная допустима; при [0]=0 высота не доказывает достижимость. Отклонение аргументов возвращает [0, CurrZ].

<a name="entry-api-uo-isworldcellpassable-поведение"></a>
### Поведение

- Нет движения, открытия дверей, прицела или сетевых пакетов. Читается имеющаяся локальная геометрия; сервер может позднее отклонить шаг. Два запроса могут увидеть разное состояние.
- Принимается соседняя клетка (разница X/Y не больше 1). Более далёкая цель, выход за карту, отсутствие персонажа/карты и IsDestroyed дают отказ до расчёта. Для полноценного маршрута используйте GetPathArray.
- Одинаковые допустимые X/Y дают [1, CurrZ] без проверки коллизий: шаг не нужен. Это не проверка возможности уйти с клетки. Состояние персонажа и действующие правила Pathfinder влияют на соседний шаг; без загруженной геометрии он может быть отклонён.

<a name="entry-api-uo-isworldcellpassable-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-isworldcellpassable-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.IsWorldCellPassable(UO.GetX(), UO.GetY(), UO.GetZ(), UO.GetX() + 1, UO.GetY(), UO.GetZ(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-isworldcellpassable-1-проверить-клетку-к-востоку--прямой-скрипт"></a>
#### 1. Проверить клетку к востоку — прямой скрипт

**Параметры и ход выполнения:**

- x/y/z — исходная позиция, x+1/y — соседняя клетка, шестой параметр z — запасной Z, последний — текущая карта. result[0] проверяется до использования result[1].

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var result = UO.IsWorldCellPassable(x,y,z,x+1,y,z,UO.WorldNum());
if (Truth(Truth(result[0]) == true))
{
    UO.Print("Passable, Z=" + Convert.ToString(result[1]));
}
else
{
    UO.Print("Blocked");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isworldcellpassable-2-прочитать-z-без-изменения-входного-аргумента--функция-сценария"></a>
#### 2. Прочитать Z без изменения входного аргумента — функция сценария

**Параметры и ход выполнения:**

- proposedZ остаётся 0 после вызова. targetZ берётся из result[1], а не из аргумента. При отказе пример не делает выводов о высоте.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var proposedZ = 0;
    var result = UO.IsWorldCellPassable(x, y, z, x, y + 1, proposedZ, UO.WorldNum());
    if (Truth(result[0] == 1))
    {
        var targetZ = result[1];
        UO.Print("Input=" + Convert.ToString(proposedZ) + "; result=" + Convert.ToString(targetZ));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isworldcellpassable-3-полная-функция-iscellopen--класс-сценария"></a>
#### 3. Полная функция IsCellOpen — класс сценария

**Параметры и ход выполнения:**

- Полный помощник ниже Main принимает исходные X/Y/Z, целевые X/Y и карту. Он добавляет обязательный шестой аргумент и возвращает только int 1/0, а не массив. Поэтому результат IsCellOpen можно сравнивать с true. Код не двигает персонажа.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var openCell = IsCellOpen(x, y, UO.GetZ(), x + 1, y + 1, UO.WorldNum());
        if (Truth(Truth(openCell) == true))
        {
            UO.Print("Diagonal cell is locally passable");
        }

        return null;
    }

    dynamic IsCellOpen(dynamic x, dynamic y, dynamic z, dynamic toX, dynamic toY, dynamic map)
    {
        var cellResult = UO.IsWorldCellPassable(x, y, z, toX, toY, z, map);
        if (Truth(ArrayLength(cellResult) != 2))
        {
            return 0;
        }

        return cellResult[0];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isworldcellpassable-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-isworldcellpassable-uoisworldcellpassablecurrx-curry-currz-destx-desty-destz-worldnum--uoisworldcellpassableanyanyanyanyanyanyany"></a>
#### `UO.IsWorldCellPassable(currX, currY, currZ, destX, destY, destZ, worldNum)` — `UO.IsWorldCellPassable(Any,Any,Any,Any,Any,Any,Any)`

**Параметры:** `currX` (Any), `currY` (Any), `currZ` (Any), `destX` (Any), `destY` (Any), `destZ` (Any), `worldNum` (Any)

**Результат:** `dynamic` / `Array`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-A#helper-a658a6365e8b74ee).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(5)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckWorldStep`](RU-Runtime-Helpers-3#helper-3c55a22e7586f433): `bridge.CheckWorldStep(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(6))`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "isworldcellpassable":

                {

                    int destinationZFallback = Arg(5);

                    int[] step = bridge.CheckWorldStep(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(6));

                    int passable = step.Length > 0 ? step[0] : 0;

                    int destinationZ = step.Length > 1 ? step[1] : destinationZFallback;

                    return new InjectionValue(new[] { new InjectionValue(passable), new InjectionValue(destinationZ) });

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isyellowhits"></a>

[Українська](UO-Commands-21#entry-api-uo-isyellowhits) · [Русский](RU-UO-Commands-21#entry-api-uo-isyellowhits) · [English](EN-UO-Commands-16#entry-api-uo-isyellowhits) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isyellowhits) · [Français](FR-UO-Commands-18#entry-api-uo-isyellowhits) · [Italiano](IT-UO-Commands-17#entry-api-uo-isyellowhits) · [Español](ES-UO-Commands-17#entry-api-uo-isyellowhits) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isyellowhits) · [日本語](JA-UO-Commands-19#entry-api-uo-isyellowhits) · [한국어](KO-UO-Commands-18#entry-api-uo-isyellowhits)

<a name="entry-api-uo-isyellowhits-uoisyellowhits"></a>
## UO.IsYellowHits

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-isyellowhits-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.IsYellowHits(object? objID);
```

Проверяет флаг жёлтой полосы здоровья mobile.

<a name="entry-api-uo-isyellowhits-параметры"></a>
### Параметры

- `objID` — Обязательный serial/ID конкретного объекта: int, hex-строка либо алиас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse или имя AddObject. Это не graphic/type. Неустановленное имя разрешается в 0; никакой новый target команда не открывает. Аргумент обязателен; для себя передайте self.

<a name="entry-api-uo-isyellowhits-возвращает"></a>
### Возвращает

int 1 — загруженный mobile имеет признак IsYellowHits. int 0 — признак отсутствует, объект не является mobile, неизвестен или удалён. Это серверный/совместимый флаг, а не цвет темы IDE и не количество HP. Отсутствие флага не доказывает уязвимость: сервер может обозначать защиту иначе.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="entry-api-uo-isyellowhits-поведение"></a>
### Поведение

- Читается локальная модель клиента; запросов серверу, ожидания и перемещения нет.
- Результат относится к моменту чтения. После UO.Wait или другого действия объект и его флаги могут измениться.
- Это серверный/совместимый флаг, а не цвет темы IDE и не количество HP. Отсутствие флага не доказывает уязвимость: сервер может обозначать защиту иначе.

<a name="entry-api-uo-isyellowhits-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-isyellowhits-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.IsYellowHits("self");
UO.Print("IsYellowHits: " + Convert.ToString(result));
```

<a name="entry-api-uo-isyellowhits-1-проверить-собственное-состояние--прямой-скрипт"></a>
#### 1. Проверить собственное состояние — прямой скрипт

**Параметры и ход выполнения:**

- Аргумент self явно выбирает своего персонажа. state — только 1/0.
- Это серверный/совместимый флаг, а не цвет темы IDE и не количество HP. Отсутствие флага не доказывает уязвимость: сервер может обозначать защиту иначе.

```csharp
var state = UO.IsYellowHits("self");
var hp = UO.GetHP("self");
UO.Print("Yellow flag: " + Convert.ToString(state));
UO.Print("Known HP: " + Convert.ToString(hp));
```

<a name="entry-api-uo-isyellowhits-2-проверить-выбранного-mobile--функция-сценария"></a>
#### 2. Проверить выбранного mobile — функция сценария

**Параметры и ход выполнения:**

- IsNpc исключает предмет и неизвестный объект. target сохраняет один serial, а не живую ссылку на меняющийся lasttarget.
- Результат относится к полю IsYellowHits. Данные обновляются только после получения соответствующего состояния клиентом.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsYellowHits(target);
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

<a name="entry-api-uo-isyellowhits-3-сравнить-состояние-до-и-после-паузы--класс-сценария"></a>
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
            var before = UO.IsYellowHits(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsYellowHits(target);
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isyellowhits-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-isyellowhits-uoisyellowhitsobjid--uoisyellowhitsany"></a>
#### `UO.IsYellowHits(objID)` — `UO.IsYellowHits(Any)`

**Параметры:** `objID` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-9#helper-91ca3b3a37424af8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetYellowBar`](RU-Runtime-Helpers-4#helper-4df1b57a54e32332): `bridge.GetYellowBar(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "isyellowhits": return new InjectionValue(bridge.GetYellowBar(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-journal"></a>

[Українська](UO-Commands-21#entry-api-uo-journal) · [Русский](RU-UO-Commands-21#entry-api-uo-journal) · [English](EN-UO-Commands-16#entry-api-uo-journal) · [Deutsch](DE-UO-Commands-17#entry-api-uo-journal) · [Français](FR-UO-Commands-18#entry-api-uo-journal) · [Italiano](IT-UO-Commands-17#entry-api-uo-journal) · [Español](ES-UO-Commands-17#entry-api-uo-journal) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-journal) · [日本語](JA-UO-Commands-19#entry-api-uo-journal) · [한국어](KO-UO-Commands-18#entry-api-uo-journal)

<a name="entry-api-uo-journal-uojournal"></a>
## UO.Journal

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-journal-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.Journal(object? index);
```

Читает текст строки по текущему индексу и выбирает эту запись для GetFoundedText/Line*.

<a name="entry-api-uo-journal-параметры"></a>
### Параметры

- `index` — Обязательный int — текущий индекс: 0 означает самую новую строку, 1 — предыдущую. Индексы сдвигаются при приходе сообщений. Это не serial, не ID варианта шаблона и не положительный результат InJournal.

<a name="entry-api-uo-journal-возвращает"></a>
### Возвращает

string — текст строки, либо пустая строка при неверном индексе/пустом журнале. У существующей строки текст тоже может быть пустым: после чтения LineIndex >= 0 подтверждает, что запись была выбрана. Это не количество строк.

<a name="entry-api-uo-journal-поведение"></a>
### Поведение

- Поиск и Journal/GetJournal/LastJournalMessage сохраняют текст и поля одной записи в текущем скрипте. Новые сообщения не подменяют эти поля. Если запись вытеснена из ограниченного журнала, сохранённые поля остаются, но LineIndex/GetFoundedTextIndex возвращают -1. Следующий поиск или чтение выбирает другую запись; неудачный поиск, неверный индекс и очистка через этот скрипт сбрасывают выбор.
- Прямое чтение сбрасывает ID альтернативы; GetFoundedTextID/FoundedParamId после него дают 0. Сам Journal не пересчитывает LineCount.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

<a name="entry-api-uo-journal-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-journal-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Journal(0);
UO.Print("Journal: " + Convert.ToString(result));
```

<a name="entry-api-uo-journal-1-последняя-строка-и-её-автор--прямой-скрипт"></a>
#### 1. Последняя строка и её автор — прямой скрипт

**Параметры и ход выполнения:**

- 0 — самая новая строка. Сначала читаются текст и автор, затем выводится результат.
- Print может добавить сообщение; сохранённые text/author относятся к прежней выбранной записи.

```csharp
var text = UO.Journal(0);
var author = UO.LineName();
UO.Print(author + ": " + text);
```

<a name="entry-api-uo-journal-2-предыдущая-строка-если-она-существует--функция-сценария"></a>
#### 2. Предыдущая строка, если она существует — функция сценария

**Параметры и ход выполнения:**

- 1 — предыдущая запись, HighJournal — максимальный доступный индекс.
- Журнал может изменяться между вызовами. Для данных уже найденной строки используйте GetFoundedText.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var text = UO.Journal(1);
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journal-3-отличить-пустой-текст-от-отсутствия-строки--класс-сценария"></a>
#### 3. Отличить пустой текст от отсутствия строки — класс сценария

**Параметры и ход выполнения:**

- LineIndex=-1 означает отсутствие/удаление выбранной записи. Len(text)=0 само по себе этого не означает.
- Сохраняйте результат проверки до диагностического вывода, который пополняет журнал.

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
        var index = UO.LineIndex();
        if (Truth(index < 0))
        {
            UO.Print("No record");
        }
        else
        {
            UO.Print("Text length: " + Convert.ToString(Len(text)));
        }

        return null;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-journal-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-journal-uojournalindex--uojournalany"></a>
#### `UO.Journal(index)` — `UO.Journal(Any)`

**Параметры:** `index` (Any/Integer)

**Результат:** `string` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-3#helper-3168d49df456227a).
- [`InjectionScript.Runtime.InjectionApiUO.GetJournalText`](RU-Runtime-Helpers-0#helper-06acf6150c9a526d): `GetJournalText(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "journal": return new InjectionValue(GetJournalText(Arg(0)));
```

<a name="entry-api-uo-journal-uojournalindex--uojournalinteger"></a>
#### `UO.Journal(index)` — `UO.Journal(Integer)`

**Параметры:** `index` (Any/Integer)

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetJournalText`](RU-Runtime-Helpers-0#helper-06acf6150c9a526d).
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`](RU-Runtime-Helpers-F#helper-f235666fb4823fd4): `SelectJournalEntry(ReadJournalSnapshot(index))`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadJournalSnapshot`](RU-Runtime-Helpers-F#helper-f57873b3e2886c31): `ReadJournalSnapshot(index)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetJournalText(int index)

        {

            SelectJournalEntry(ReadJournalSnapshot(index));

            return selectedJournalEntry?.Text ?? string.Empty;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-journalcolor"></a>

[Українська](UO-Commands-21#entry-api-uo-journalcolor) · [Русский](RU-UO-Commands-21#entry-api-uo-journalcolor) · [English](EN-UO-Commands-16#entry-api-uo-journalcolor) · [Deutsch](DE-UO-Commands-17#entry-api-uo-journalcolor) · [Français](FR-UO-Commands-18#entry-api-uo-journalcolor) · [Italiano](IT-UO-Commands-17#entry-api-uo-journalcolor) · [Español](ES-UO-Commands-17#entry-api-uo-journalcolor) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-journalcolor) · [日本語](JA-UO-Commands-19#entry-api-uo-journalcolor) · [한국어](KO-UO-Commands-18#entry-api-uo-journalcolor)

<a name="entry-api-uo-journalcolor-uojournalcolor"></a>
## UO.JournalColor

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-journalcolor-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.JournalColor(object? index);
```

Читает поле hue строки по текущему индексу, не меняя выбранную запись.

<a name="entry-api-uo-journalcolor-параметры"></a>
### Параметры

- `index` — Обязательный int — текущий индекс: 0 означает самую новую строку, 1 — предыдущую. Индексы сдвигаются при приходе сообщений. Это не serial, не ID варианта шаблона и не положительный результат InJournal.

<a name="entry-api-uo-journalcolor-возвращает"></a>
### Возвращает

string — UO hue как 0x0044; при неверном индексе 0x0000. Это не RGB.

<a name="entry-api-uo-journalcolor-поведение"></a>
### Поведение

- Каждый вызов читает текущую позицию. Для согласованного текста и полей одной записи сначала Journal(index), затем GetFoundedText/Line*. Нулевые значения могут быть настоящими данными.

<a name="entry-api-uo-journalcolor-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-journalcolor-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.JournalColor(0);
UO.Print("JournalColor: " + Convert.ToString(result));
```

<a name="entry-api-uo-journalcolor-1-поле-новой-записи--прямой-скрипт"></a>
#### 1. Поле новой записи — прямой скрипт

**Параметры и ход выполнения:**

- 0 — индекс новой строки. Проверяется наличие буфера.
- string — UO hue как 0x0044; при неверном индексе 0x0000. Это не RGB.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.JournalColor(0);
    UO.Print(Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journalcolor-2-поле-предыдущей-записи--функция-сценария"></a>
#### 2. Поле предыдущей записи — функция сценария

**Параметры и ход выполнения:**

- 1 — предыдущая строка, не serial=1.
- Выбранная поиском запись GetFoundedText/Line* не изменяется.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var value = UO.JournalColor(1);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journalcolor-3-сохранить-значение-перед-следующим-действием--класс-сценария"></a>
#### 3. Сохранить значение перед следующим действием — класс сценария

**Параметры и ход выполнения:**

- value копирует поле на момент вызова. Ожидание не обновляет переменную.
- Чтобы снова читать текущую строку 0, вызовите команду ещё раз; это уже может быть другая запись.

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
        var value = UO.JournalColor(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-journalcolor-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-journalcolor-uojournalcolorindex--uojournalcolorinteger"></a>
#### `UO.JournalColor(index)` — `UO.JournalColor(Integer)`

**Параметры:** `index` (Integer)

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.JournalColor`](RU-Runtime-Helpers-8#helper-83a282b59164d61f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalColor`](RU-Runtime-Helpers-D#helper-d9a8be7a6f1f9354): `bridge.JournalColor(index)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string JournalColor(int index) => bridge.JournalColor(index);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-journalserial"></a>

[Українська](UO-Commands-21#entry-api-uo-journalserial) · [Русский](RU-UO-Commands-21#entry-api-uo-journalserial) · [English](EN-UO-Commands-16#entry-api-uo-journalserial) · [Deutsch](DE-UO-Commands-17#entry-api-uo-journalserial) · [Français](FR-UO-Commands-18#entry-api-uo-journalserial) · [Italiano](IT-UO-Commands-17#entry-api-uo-journalserial) · [Español](ES-UO-Commands-17#entry-api-uo-journalserial) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-journalserial) · [日本語](JA-UO-Commands-19#entry-api-uo-journalserial) · [한국어](KO-UO-Commands-18#entry-api-uo-journalserial)

<a name="entry-api-uo-journalserial-uojournalserial"></a>
## UO.JournalSerial

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-journalserial-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.JournalSerial(object? index);
```

Читает поле serial строки по текущему индексу, не меняя выбранную запись.

<a name="entry-api-uo-journalserial-параметры"></a>
### Параметры

- `index` — Обязательный int — текущий индекс: 0 означает самую новую строку, 1 — предыдущую. Индексы сдвигаются при приходе сообщений. Это не serial, не ID варианта шаблона и не положительный результат InJournal.

<a name="entry-api-uo-journalserial-возвращает"></a>
### Возвращает

string — serial автора как 0x00001234; при неверном индексе 0x00000000.

<a name="entry-api-uo-journalserial-поведение"></a>
### Поведение

- Каждый вызов читает текущую позицию. Для согласованного текста и полей одной записи сначала Journal(index), затем GetFoundedText/Line*. Нулевые значения могут быть настоящими данными.

<a name="entry-api-uo-journalserial-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-journalserial-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.JournalSerial(0);
UO.Print("JournalSerial: " + Convert.ToString(result));
```

<a name="entry-api-uo-journalserial-1-поле-новой-записи--прямой-скрипт"></a>
#### 1. Поле новой записи — прямой скрипт

**Параметры и ход выполнения:**

- 0 — индекс новой строки. Проверяется наличие буфера.
- string — serial автора как 0x00001234; при неверном индексе 0x00000000.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.JournalSerial(0);
    UO.Print(Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journalserial-2-поле-предыдущей-записи--функция-сценария"></a>
#### 2. Поле предыдущей записи — функция сценария

**Параметры и ход выполнения:**

- 1 — предыдущая строка, не serial=1.
- Выбранная поиском запись GetFoundedText/Line* не изменяется.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var value = UO.JournalSerial(1);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journalserial-3-сохранить-значение-перед-следующим-действием--класс-сценария"></a>
#### 3. Сохранить значение перед следующим действием — класс сценария

**Параметры и ход выполнения:**

- value копирует поле на момент вызова. Ожидание не обновляет переменную.
- Чтобы снова читать текущую строку 0, вызовите команду ещё раз; это уже может быть другая запись.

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
        var value = UO.JournalSerial(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-journalserial-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-journalserial-uojournalserialindex--uojournalserialinteger"></a>
#### `UO.JournalSerial(index)` — `UO.JournalSerial(Integer)`

**Параметры:** `index` (Integer)

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.JournalSerial`](RU-Runtime-Helpers-1#helper-14f838d465e5408e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalSerial`](RU-Runtime-Helpers-D#helper-d1c5e4d2e9f5248f): `bridge.JournalSerial(index)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string JournalSerial(int index) => bridge.JournalSerial(index);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-journaltimer"></a>

[Українська](UO-Commands-21#entry-api-uo-journaltimer) · [Русский](RU-UO-Commands-21#entry-api-uo-journaltimer) · [English](EN-UO-Commands-16#entry-api-uo-journaltimer) · [Deutsch](DE-UO-Commands-17#entry-api-uo-journaltimer) · [Français](FR-UO-Commands-18#entry-api-uo-journaltimer) · [Italiano](IT-UO-Commands-17#entry-api-uo-journaltimer) · [Español](ES-UO-Commands-17#entry-api-uo-journaltimer) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-journaltimer) · [日本語](JA-UO-Commands-19#entry-api-uo-journaltimer) · [한국어](KO-UO-Commands-18#entry-api-uo-journaltimer)

<a name="entry-api-uo-journaltimer-uojournaltimer"></a>
## UO.JournalTimer

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-journaltimer-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.JournalTimer(object? index);
```

Читает поле timestamp строки по текущему индексу, не меняя выбранную запись.

<a name="entry-api-uo-journaltimer-параметры"></a>
### Параметры

- `index` — Обязательный int — текущий индекс: 0 означает самую новую строку, 1 — предыдущую. Индексы сдвигаются при приходе сообщений. Это не serial, не ID варианта шаблона и не положительный результат InJournal.

<a name="entry-api-uo-journaltimer-возвращает"></a>
### Возвращает

int — метка записи в миллисекундах от начала runtime, совместимая с Now(). 0 для записи до запуска runtime; -1 для неверного индекса/времени. Это не возраст записи и не десятые секунды UO.Timer().

<a name="entry-api-uo-journaltimer-поведение"></a>
### Поведение

- Каждый вызов читает текущую позицию. Для согласованного текста и полей одной записи сначала Journal(index), затем GetFoundedText/Line*. Нулевые значения могут быть настоящими данными.

<a name="entry-api-uo-journaltimer-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-journaltimer-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.JournalTimer(0);
UO.Print("JournalTimer: " + Convert.ToString(result));
```

<a name="entry-api-uo-journaltimer-1-поле-новой-записи--прямой-скрипт"></a>
#### 1. Поле новой записи — прямой скрипт

**Параметры и ход выполнения:**

- 0 — индекс новой строки. Проверяется наличие буфера.
- int — метка записи в миллисекундах от начала runtime, совместимая с Now(). 0 для записи до запуска runtime; -1 для неверного индекса/времени. Это не возраст записи и не десятые секунды UO.Timer().

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.JournalTimer(0);
    UO.Print(Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journaltimer-2-поле-предыдущей-записи--функция-сценария"></a>
#### 2. Поле предыдущей записи — функция сценария

**Параметры и ход выполнения:**

- 1 — предыдущая строка, не serial=1.
- Выбранная поиском запись GetFoundedText/Line* не изменяется.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var value = UO.JournalTimer(1);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journaltimer-3-сохранить-значение-перед-следующим-действием--класс-сценария"></a>
#### 3. Сохранить значение перед следующим действием — класс сценария

**Параметры и ход выполнения:**

- value копирует поле на момент вызова. Ожидание не обновляет переменную.
- Чтобы снова читать текущую строку 0, вызовите команду ещё раз; это уже может быть другая запись.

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
        var value = UO.JournalTimer(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-journaltimer-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-journaltimer-uojournaltimerindex--uojournaltimerinteger"></a>
#### `UO.JournalTimer(index)` — `UO.JournalTimer(Integer)`

**Параметры:** `index` (Integer)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.JournalTimer`](RU-Runtime-Helpers-0#helper-0c35a47d75a68f4f).
- [`InjectionScript.Runtime.InjectionApiUO.JournalEntryTime`](RU-Runtime-Helpers-6#helper-6f9bab2b0df7c587): `JournalEntryTime(index)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int JournalTimer(int index) => JournalEntryTime(index);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-keepgumpopen"></a>

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen"></a>
<a name="entry-api-uo-keepgumpopen-uokeepgumpopen"></a>
## UO.KeepGumpOpen

[Код точки входа](RU-Runtime-Entry-Points#entry-uo-keepgumpopen)

[Українська](UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [English](EN-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen)

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-signatures"></a>
<a name="entry-api-uo-keepgumpopen-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.KeepGumpOpen();
void UO.KeepGumpOpen(object selector);
void UO.KeepGumpOpen(object selector, bool enabled);
```

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-purpose"></a>
<a name="entry-api-uo-keepgumpopen-назначение"></a>
### Назначение

удержание игрового окна открытым.

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-parameters"></a>
<a name="entry-api-uo-keepgumpopen-параметры"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `selector` | `object` | `"last"` — последний серверный гамп либо последний логический контейнер, если гампа нет; `"all"` — все соответствующие окна; ненулевое число — ID гампа или serial контейнера. Неизвестное окно вызывает ошибку. |
| `enabled` | `bool` | `true` отключает только клиентское автозакрытие по расстоянию; `false` возвращает его. Без этого аргумента используется `true`. |

`KeepGumpOpen()` = `KeepGumpOpen("last", true)`.

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-returns"></a>
<a name="entry-api-uo-keepgumpopen-возвращаемое-значение"></a>
### Возвращаемое значение

`void`.

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-ownership"></a>
<a name="entry-api-uo-keepgumpopen-область-действия"></a>
### Область действия

Политика принадлежит игровой сессии и конкретным серверным окнам, а не графическому Profile. Она сохраняется после завершения скрипта и отсоединения UI; снимается соответствующей командой, закрытием окна или очисткой мира.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-behavior"></a>
<a name="entry-api-uo-keepgumpopen-реальное-поведение"></a>
### Реальное поведение

Логическая политика окон сессии управляет реальными клиентскими проверками закрытия по расстоянию. `all` действует и на следующие соответствующие окна; false для одного окна может быть исключением из all.

`GumpRetentionPolicy → PlayerMobile.CloseRangedGumps / SessionContainers / SessionServerGumps`.

Серверное закрытие, удаление объекта и явное закрытие пользователем остаются действительными. Сохранённое окно не даёт доступа к серверным действиям или свежему содержимому вопреки правилам сервера.

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-examples"></a>
<a name="entry-api-uo-keepgumpopen-самостоятельные-примеры"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
UO.KeepGumpOpen("last", true);
UO.Print("The last server window is protected from local distance auto-close.");
```

```csharp
UO.KeepGumpOpen("all", true);
UO.Wait(2000);
UO.KeepGumpOpen("all", false);
UO.Print("Normal local distance auto-close is restored.");
```

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-chat"></a>
<a name="entry-api-uo-keepgumpopen-через-чат"></a>
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,KeepGumpOpen last true
,KeepGumpOpen all false
,KeepGumpOpen 0x40001234 true
```

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-related"></a>
<a name="entry-api-uo-keepgumpopen-связанные-команды"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings)


<a name="entry-api-uo-keypress"></a>

[Українська](UO-Commands-21#entry-api-uo-keypress) · [Русский](RU-UO-Commands-21#entry-api-uo-keypress) · [English](EN-UO-Commands-16#entry-api-uo-keypress) · [Deutsch](DE-UO-Commands-17#entry-api-uo-keypress) · [Français](FR-UO-Commands-18#entry-api-uo-keypress) · [Italiano](IT-UO-Commands-17#entry-api-uo-keypress) · [Español](ES-UO-Commands-17#entry-api-uo-keypress) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-keypress) · [日本語](JA-UO-Commands-19#entry-api-uo-keypress) · [한국어](KO-UO-Commands-18#entry-api-uo-keypress)

<a name="entry-api-uo-keypress-uokeypress"></a>
## UO.KeyPress

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-keypress-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.KeyPress(object? key);
void UO.KeyPress(object? key, object? count);
void UO.KeyPress(object? key, object? count, object? delay);
```

Синтезирует одно или несколько нажатий virtual-key.

<a name="entry-api-uo-keypress-параметры"></a>
### Параметры

- `key` — int virtual-key Windows, приводится к byte. Это не строка символа и не ID target.
- `count` — Необязательное число повторов, по умолчанию 1. 0/отрицательное — ни одного нажатия и ожидания.
- `delay` — Необязательная пауза миллисекунд после каждого нажатия, включая последнее; по умолчанию 105. Передаётся bridge.Wait без дополнительного ограничения этой функцией.

<a name="entry-api-uo-keypress-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="entry-api-uo-keypress-поведение"></a>
### Поведение

- Press пересылает все формы KeyPress. KeyPress выполняет цикл count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge отправляет user32 keybd_event вниз/вверх.
- Требуется открытое графическое ClassicUO с фокусом ввода; иначе RequireGameInput бросает ошибку. Нажатие обрабатывает текущий интерфейс/макрос, результат серверной команды не возвращается.

<a name="entry-api-uo-keypress-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-keypress-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.KeyPress");
UO.KeyPress(0x70);
```

<a name="entry-api-uo-keypress-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Синтезирует одно или несколько нажатий virtual-key.

```csharp
UO.KeyPress(0x70);
```

<a name="entry-api-uo-keypress-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Press пересылает все формы KeyPress. KeyPress выполняет цикл count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge отправляет user32 keybd_event вниз/вверх.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.KeyPress(0x70, 2, 250);
    return null;
}
```

<a name="entry-api-uo-keypress-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Требуется открытое графическое ClassicUO с фокусом ввода; иначе RequireGameInput бросает ошибку. Нажатие обрабатывает текущий интерфейс/макрос, результат серверной команды не возвращается.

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
        UO.KeyPress(0x70, 0);
        UO.Print("Zero count sends no key");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-keypress-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-keypress-uokeypresskey--uokeypressinteger"></a>
#### `UO.KeyPress(key)` — `UO.KeyPress(Integer)`

**Параметры:** `key` (Integer)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](RU-Runtime-Helpers-B#helper-bf13ca12b8aed727).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](RU-Runtime-Helpers-E#helper-e08ad21e0d20a63d): `KeyPress(key, 1)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key) => KeyPress(key, 1);
```

<a name="entry-api-uo-keypress-uokeypresskey-count--uokeypressintegerinteger"></a>
#### `UO.KeyPress(key, count)` — `UO.KeyPress(Integer,Integer)`

**Параметры:** `key` (Integer), `count` (Integer)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](RU-Runtime-Helpers-E#helper-e08ad21e0d20a63d).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](RU-Runtime-Helpers-4#helper-40017d6d528c3ba6): `KeyPress(key, count, 105)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key, int count) => KeyPress(key, count, 105);
```

<a name="entry-api-uo-keypress-uokeypresskey-count-delay--uokeypressintegerintegerinteger"></a>
#### `UO.KeyPress(key, count, delay)` — `UO.KeyPress(Integer,Integer,Integer)`

**Параметры:** `key` (Integer), `count` (Integer), `delay` (Integer)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](RU-Runtime-Helpers-4#helper-40017d6d528c3ba6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.KeyPress`](RU-Runtime-Helpers-F#helper-f2bbd82ff5829c85): `bridge.KeyPress(key)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](RU-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(delay)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key, int count, int delay)

        {

            while (count > 0)

            {

                bridge.KeyPress(key);

                bridge.Wait(delay);

                count--;

            }

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lclick"></a>

[Українська](UO-Commands-21#entry-api-uo-lclick) · [Русский](RU-UO-Commands-21#entry-api-uo-lclick) · [English](EN-UO-Commands-16#entry-api-uo-lclick) · [Deutsch](DE-UO-Commands-17#entry-api-uo-lclick) · [Français](FR-UO-Commands-18#entry-api-uo-lclick) · [Italiano](IT-UO-Commands-17#entry-api-uo-lclick) · [Español](ES-UO-Commands-17#entry-api-uo-lclick) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lclick) · [日本語](JA-UO-Commands-19#entry-api-uo-lclick) · [한국어](KO-UO-Commands-18#entry-api-uo-lclick)

<a name="entry-api-uo-lclick-uolclick"></a>
## UO.LClick

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-lclick-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.LClick(object? x, object? y);
```

Синтезирует одиночное нажатие мыши: левая кнопка.

<a name="entry-api-uo-lclick-параметры"></a>
### Параметры

- `x` — int X в пикселях окна ClassicUO, не мировая координата.
- `y` — int Y в пикселях окна ClassicUO, не мировая координата.

<a name="entry-api-uo-lclick-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="entry-api-uo-lclick-поведение"></a>
### Поведение

- Bridge вызывает WarpMouse(x,y), обновляет Mouse.Position и SDL_WarpMouseInWindow, затем один раз MouseButton down/up. Пауза между двойными кликами не добавляется.
- Требуется открытое графическое окно ClassicUO с фокусом ввода; иначе RequireGameInput бросает InvalidOperationException. user32 mouse_event доступен на Windows. Кнопка/объект под точкой зависит от текущего интерфейса.

<a name="entry-api-uo-lclick-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-lclick-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.LClick");
UO.LClick(100, 100);
```

<a name="entry-api-uo-lclick-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Синтезирует одиночное нажатие мыши: левая кнопка.

```csharp
UO.LClick(100, 100);
```

<a name="entry-api-uo-lclick-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Bridge вызывает WarpMouse(x,y), обновляет Mouse.Position и SDL_WarpMouseInWindow, затем один раз MouseButton down/up. Пауза между двойными кликами не добавляется.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 120;
    var y = 140;
    UO.LClick(x, y);
    return null;
}
```

<a name="entry-api-uo-lclick-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Требуется открытое графическое окно ClassicUO с фокусом ввода; иначе RequireGameInput бросает InvalidOperationException. user32 mouse_event доступен на Windows. Кнопка/объект под точкой зависит от текущего интерфейса.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.LClick(x, y);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lclick-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-lclick-uolclickx-y--uolclickintegerinteger"></a>
#### `UO.LClick(x, y)` — `UO.LClick(Integer,Integer)`

**Параметры:** `x` (Integer), `y` (Integer)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.LClick`](RU-Runtime-Helpers-B#helper-b2a0be5ea5699171).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LClick`](RU-Runtime-Helpers-E#helper-ee3bc2e231659a50): `bridge.LClick(x, y)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void LClick(int x, int y) => bridge.LClick(x, y);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ldblclick"></a>

[Українська](UO-Commands-21#entry-api-uo-ldblclick) · [Русский](RU-UO-Commands-21#entry-api-uo-ldblclick) · [English](EN-UO-Commands-16#entry-api-uo-ldblclick) · [Deutsch](DE-UO-Commands-17#entry-api-uo-ldblclick) · [Français](FR-UO-Commands-18#entry-api-uo-ldblclick) · [Italiano](IT-UO-Commands-17#entry-api-uo-ldblclick) · [Español](ES-UO-Commands-17#entry-api-uo-ldblclick) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-ldblclick) · [日本語](JA-UO-Commands-19#entry-api-uo-ldblclick) · [한국어](KO-UO-Commands-18#entry-api-uo-ldblclick)

<a name="entry-api-uo-ldblclick-uoldblclick"></a>
## UO.LDblClick

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-ldblclick-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.LDblClick(object? x, object? y);
```

Синтезирует двойное нажатие мыши: левая кнопка.

<a name="entry-api-uo-ldblclick-параметры"></a>
### Параметры

- `x` — int X в пикселях окна ClassicUO, не мировая координата.
- `y` — int Y в пикселях окна ClassicUO, не мировая координата.

<a name="entry-api-uo-ldblclick-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="entry-api-uo-ldblclick-поведение"></a>
### Поведение

- Bridge вызывает WarpMouse(x,y), обновляет Mouse.Position и SDL_WarpMouseInWindow, затем два раза MouseButton down/up. Пауза между двойными кликами не добавляется.
- Требуется открытое графическое окно ClassicUO с фокусом ввода; иначе RequireGameInput бросает InvalidOperationException. user32 mouse_event доступен на Windows. Кнопка/объект под точкой зависит от текущего интерфейса.

<a name="entry-api-uo-ldblclick-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-ldblclick-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.LDblClick");
UO.LDblClick(100, 100);
```

<a name="entry-api-uo-ldblclick-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Синтезирует двойное нажатие мыши: левая кнопка.

```csharp
UO.LDblClick(100, 100);
```

<a name="entry-api-uo-ldblclick-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Bridge вызывает WarpMouse(x,y), обновляет Mouse.Position и SDL_WarpMouseInWindow, затем два раза MouseButton down/up. Пауза между двойными кликами не добавляется.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 120;
    var y = 140;
    UO.LDblClick(x, y);
    return null;
}
```

<a name="entry-api-uo-ldblclick-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Требуется открытое графическое окно ClassicUO с фокусом ввода; иначе RequireGameInput бросает InvalidOperationException. user32 mouse_event доступен на Windows. Кнопка/объект под точкой зависит от текущего интерфейса.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.LDblClick(x, y);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ldblclick-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-ldblclick-uoldblclickx-y--uoldblclickintegerinteger"></a>
#### `UO.LDblClick(x, y)` — `UO.LDblClick(Integer,Integer)`

**Параметры:** `x` (Integer), `y` (Integer)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.LDblClick`](RU-Runtime-Helpers-B#helper-bf2a627e05e1d679).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LDblClick`](RU-Runtime-Helpers-5#helper-5e8a900043d0a164): `bridge.LDblClick(x, y)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void LDblClick(int x, int y) => bridge.LDblClick(x, y);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-losoptions"></a>

[Українська](UO-Commands-21#entry-api-uo-losoptions) · [Русский](RU-UO-Commands-21#entry-api-uo-losoptions) · [English](EN-UO-Commands-16#entry-api-uo-losoptions) · [Deutsch](DE-UO-Commands-17#entry-api-uo-losoptions) · [Français](FR-UO-Commands-18#entry-api-uo-losoptions) · [Italiano](IT-UO-Commands-17#entry-api-uo-losoptions) · [Español](ES-UO-Commands-17#entry-api-uo-losoptions) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-losoptions) · [日本語](JA-UO-Commands-19#entry-api-uo-losoptions) · [한국어](KO-UO-Commands-18#entry-api-uo-losoptions)

<a name="entry-api-uo-losoptions-uolosoptions"></a>
## UO.LOSOptions

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-losoptions-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.LOSOptions();
dynamic UO.LOSOptions(object? value);
```

Читает или сохраняет локальную маску параметров LOS runtime.

<a name="entry-api-uo-losoptions-параметры"></a>
### Параметры

- `value` — Необязательный int; без аргумента только чтение. В этой ветке диапазон и отдельные биты не проверяются. Младший byte (value & 0xFF) выбирает алгоритм 1..4; другие значения младшего byte в CheckLosCell используют алгоритм 3. Алгоритмы 1/2 блокируют Wall и Impassable, 3 дополнительно NoShoot, а 4 включает NoShoot только с 0x200 и пропускает препятствия Window только с 0x400. Бит 0x100 дополнительно проверяет обе боковые клетки каждого диагонального шага луча при любом выбранном алгоритме. value=0 отключает дополнительные CheckLosCell/диагональные проверки, но BadLocations и CheckWorldStep остаются. Например 4+0x100+0x200+0x400 выбирает custom с тремя флагами; setter сохраняет исходный int, не нормализованный алгоритм.

<a name="entry-api-uo-losoptions-возвращает"></a>
### Возвращает

int — state.LosOptions после возможной записи. Это код/маска параметров, не bool и не результат проверки видимости.

<a name="entry-api-uo-losoptions-поведение"></a>
### Поведение

- ExecuteClientApiCompatibility присваивает state.LosOptions при наличии аргумента и возвращает это же поле. Вызов не выполняет CheckLOS и не проверяет стены.
- Настройка принадлежит runtime. Она не гарантирует серверную видимость и не является способом перемещения через препятствия.
- Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область. Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.
- Младший byte (value & 0xFF) выбирает алгоритм 1..4; другие значения младшего byte в CheckLosCell используют алгоритм 3. Алгоритмы 1/2 блокируют Wall и Impassable, 3 дополнительно NoShoot, а 4 включает NoShoot только с 0x200 и пропускает препятствия Window только с 0x400. Бит 0x100 дополнительно проверяет обе боковые клетки каждого диагонального шага луча при любом выбранном алгоритме. value=0 отключает дополнительные CheckLosCell/диагональные проверки, но BadLocations и CheckWorldStep остаются. Например 4+0x100+0x200+0x400 выбирает custom с тремя флагами; setter сохраняет исходный int, не нормализованный алгоритм.
- Луч ненулевой длины читает только текущую загруженную _world.Map/World.Map: через CheckWorldStep нужны WorldNum == _world.MapIndex и живой Player.Pathfinder. Другой facet не загружается и не запрашивается; нет карты/персонажа/pathfinder либо шаг недоступен — 0. Исключение одинаковых X/Y пропускает весь цикл клеток: при X/Y в 0..65535, WorldNum в 0..255 и abs(Zfrom-Zto)<=20 возвращает 1 даже без загруженной карты или с другим номером карты. Это не доказательство геометрии или достижимости. Результат локальный, не решение LOS сервера.
- CheckLosCell обходит загруженные Land/Static/Multi/Item одной клетки. Impassable Land блокирует при abs(rayZ-land.Z)<=20. Флаги Static/Multi/Item действуют только в диапазоне tile.Z-2 .. tile.Z+max(1,Height)+2; разрешённый custom Window пропускается до проверки Wall/Impassable/NoShoot. Луч X/Y использует Bresenham, максимум 4096 шагов; Z берётся из поверхностей CheckWorldStep, не интерполируется к Zto, конечный допуск высоты — 20.

<a name="entry-api-uo-losoptions-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-losoptions-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.LOSOptions();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-losoptions-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Читает или сохраняет локальную маску параметров LOS runtime.

```csharp
UO.Print(UO.LOSOptions());
```

<a name="entry-api-uo-losoptions-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- ExecuteClientApiCompatibility присваивает state.LosOptions при наличии аргумента и возвращает это же поле. Вызов не выполняет CheckLOS и не проверяет стены.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var before = UO.LOSOptions();
    UO.Print(UO.LOSOptions(0));
    UO.LOSOptions(before);
    return null;
}
```

<a name="entry-api-uo-losoptions-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Настройка принадлежит runtime. Она не гарантирует серверную видимость и не является способом перемещения через препятствия.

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
        var original = UO.LOSOptions();
        UO.LOSOptions(original);
        UO.Print(Convert.ToString(UO.LOSOptions() == original));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-losoptions-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-losoptions-uolosoptions--uolosoptions"></a>
#### `UO.LOSOptions()` — `UO.LOSOptions()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-E#helper-e5ca073e2ccb7f25).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "losoptions": if (arguments.Length > 0) state.LosOptions = Arg(0); return new InjectionValue(state.LosOptions);
```

<a name="entry-api-uo-losoptions-uolosoptionsvalue--uolosoptionsany"></a>
#### `UO.LOSOptions(value)` — `UO.LOSOptions(Any)`

**Параметры:** `value` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-E#helper-e5ca073e2ccb7f25).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "losoptions": if (arguments.Length > 0) state.LosOptions = Arg(0); return new InjectionValue(state.LosOptions);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lastgump"></a>

[Українська](UO-Commands-21#entry-api-uo-lastgump) · [Русский](RU-UO-Commands-21#entry-api-uo-lastgump) · [English](EN-UO-Commands-16#entry-api-uo-lastgump) · [Deutsch](DE-UO-Commands-17#entry-api-uo-lastgump) · [Français](FR-UO-Commands-18#entry-api-uo-lastgump) · [Italiano](IT-UO-Commands-17#entry-api-uo-lastgump) · [Español](ES-UO-Commands-17#entry-api-uo-lastgump) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lastgump) · [日本語](JA-UO-Commands-19#entry-api-uo-lastgump) · [한국어](KO-UO-Commands-18#entry-api-uo-lastgump)

<a name="entry-api-uo-lastgump-uolastgump"></a>
## UO.LastGump

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-lastgump-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.LastGump(object? identifier);
dynamic UO.LastGump(object? identifier, object? key);
```

Читает одно поле выбранного серверного гампа. Использует выбранное этим скриптом окно или последний элемент текущего списка.

<a name="entry-api-uo-lastgump-параметры"></a>
### Параметры

- `identifier` — string без учёта регистра. Все поддерживаемые значения и типы результатов перечислены в разделе «Возвращает». Неизвестное имя возвращает пустую строку.
- `key` — Необязательный int, по умолчанию -1. Индекс с 0 для button/text/object/command; это не ID контроля. Отрицательный индекс и выход за границу дают 0 для button или пустую строку для текстовых полей. Остальные identifier не используют key.

<a name="entry-api-uo-lastgump-возвращает"></a>
### Возвращает

Тип результата зависит от identifier. int: buttonlen — число обычных кнопок; button — ButtonID по индексу key; textlen — число доступных текстовых элементов; injid — текущий индекс окна; replyed — 0 (история ответов не хранится); inclient — 1 для найденного живого окна, 0 при отсутствии; objectcount — число живых контролов, включая вложенные. string: serial и gumpid — hex-строки 0xXXXXXXXX; text — текст элемента по индексу key; object — имя типа контрола; command — описание контрола (тип, page, ID, координаты, размеры и поддерживаемые поля). При отсутствии окна числовые identifier дают 0, строковые — пустую строку. injid=0 также является допустимым первым индексом: сам по себе 0 не доказывает отсутствие окна. Это не Array и не Pascal TGumpInfo.

<a name="entry-api-uo-lastgump-поведение"></a>
### Поведение

- Работает с активными серверными гампами. Рюкзак, карта, настройки и другие локальные окна не входят в этот список. Один вызов читает данные в игровом потоке; разные вызовы могут увидеть разные состояния списка.
- SelectGump/InfoGump задают выбранное окно только в текущем runtime. Если выбранное окно закрыто, используется последний элемент текущего списка, который не обязательно является самым новым по времени.
- textlen/text относятся к доступным текстовым контролам, а не исходному пулу строк серверного пакета. object/command относятся ко всему дереву живых контролов. Индексы разных списков нельзя смешивать.
- Каждый вызов читает текущее состояние отдельно. Для согласованных serial, GumpID и списков используйте GetGumpInfo.

<a name="entry-api-uo-lastgump-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-lastgump-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.LastGump("gumpid");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-lastgump-1-прочитать-id-выбранного-окна--прямой-скрипт"></a>
#### 1. Прочитать ID выбранного окна — прямой скрипт

**Параметры и ход выполнения:**

- gumpid и serial возвращают строки, уже оформленные в hex; дополнительный Hex не нужен. Пустые строки означают отсутствие окна при чтении.

```csharp
var id = UO.LastGump("gumpid");
var serial = UO.LastGump("serial");
UO.Print(id + " / " + serial);
```

<a name="entry-api-uo-lastgump-2-перечислить-buttonid--функция-сценария"></a>
#### 2. Перечислить ButtonID — функция сценария

**Параметры и ход выполнения:**

- buttonlen — количество кнопок; i — индекс строки от 0 до count-1. button — ID для ответа, не графика и не индекс. При изменении окон перечитайте список.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var count = UO.LastGump("buttonlen");
    var i = 0;
    while (Truth(i < count))
    {
        var button = UO.LastGump("button", i);
        UO.Print(Convert.ToString(button));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lastgump-3-прочитать-текст-после-выбора--класс-сценария"></a>
#### 3. Прочитать текст после выбора — класс сценария

**Параметры и ход выполнения:**

- 0x12345678 — пример GumpID/serial, замените ID нужной формы. text с key=0 читает первый доступный текстовый контроль; это другой список, чем button.
- SelectGump сообщает об отсутствии указанного окна, но не блокирует последующее чтение: при необходимости отдельно проверяйте возвращённый gumpid.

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
        UO.SelectGump(0x12345678);
        if (Truth(UO.LastGump("inclient")))
        {
            var count = UO.LastGump("textlen");
            if (Truth(count > 0))
            {
                UO.Print(UO.LastGump("text", 0));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lastgump-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-lastgump-uolastgumpidentifier--uolastgumpstring"></a>
#### `UO.LastGump(identifier)` — `UO.LastGump(String)`

**Параметры:** `identifier` (String)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](RU-Runtime-Helpers-4#helper-401e20bd202fb9a7).
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](RU-Runtime-Helpers-7#helper-7961ca739090ec56): `LastGump(identifier, -1)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue LastGump(string identifier) => LastGump(identifier, -1);
```

<a name="entry-api-uo-lastgump-uolastgumpidentifier-key--uolastgumpstringinteger"></a>
#### `UO.LastGump(identifier, key)` — `UO.LastGump(String,Integer)`

**Параметры:** `identifier` (String), `key` (Integer)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](RU-Runtime-Helpers-7#helper-7961ca739090ec56).
- [`InjectionScript.Runtime.InjectionApiUO.ConvertGumpValue`](RU-Runtime-Helpers-B#helper-b45c2c620d345f06): `ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpValue`](RU-Runtime-Helpers-1#helper-194482a749b7eca4): `bridge.GetGumpValue(-1, identifier, key)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue LastGump(string identifier, int key) => ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lastjournalmessage"></a>

[Українська](UO-Commands-21#entry-api-uo-lastjournalmessage) · [Русский](RU-UO-Commands-21#entry-api-uo-lastjournalmessage) · [English](EN-UO-Commands-16#entry-api-uo-lastjournalmessage) · [Deutsch](DE-UO-Commands-17#entry-api-uo-lastjournalmessage) · [Français](FR-UO-Commands-18#entry-api-uo-lastjournalmessage) · [Italiano](IT-UO-Commands-17#entry-api-uo-lastjournalmessage) · [Español](ES-UO-Commands-17#entry-api-uo-lastjournalmessage) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lastjournalmessage) · [日本語](JA-UO-Commands-19#entry-api-uo-lastjournalmessage) · [한국어](KO-UO-Commands-18#entry-api-uo-lastjournalmessage)

<a name="entry-api-uo-lastjournalmessage-uolastjournalmessage"></a>
## UO.LastJournalMessage

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-lastjournalmessage-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.LastJournalMessage();
```

Читает текст самой новой записи локального журнала.

<a name="entry-api-uo-lastjournalmessage-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-lastjournalmessage-возвращает"></a>
### Возвращает

string — текст новой записи; пустая строка, если журнала нет или сама запись содержит пустой текст.

<a name="entry-api-uo-lastjournalmessage-поведение"></a>
### Поведение

- Поиск и Journal/GetJournal/LastJournalMessage сохраняют текст и поля одной записи в текущем скрипте. Новые сообщения не подменяют эти поля. Если запись вытеснена из ограниченного журнала, сохранённые поля остаются, но LineIndex/GetFoundedTextIndex возвращают -1. Следующий поиск или чтение выбирает другую запись; неудачный поиск, неверный индекс и очистка через этот скрипт сбрасывают выбор.
- Обновляет выбор и поля Line* так же, как Journal(0).

<a name="entry-api-uo-lastjournalmessage-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-lastjournalmessage-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.LastJournalMessage();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-lastjournalmessage-1-прочитать-и-сохранить-текст--прямой-скрипт"></a>
#### 1. Прочитать и сохранить текст — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет; text копирует текущую последнюю строку.
- Печать после чтения может сама стать последним сообщением.

```csharp
var text = UO.LastJournalMessage();
UO.Print(text);
```

<a name="entry-api-uo-lastjournalmessage-2-проверить-подстроку--функция-сценария"></a>
#### 2. Проверить подстроку — функция сценария

**Параметры и ход выполнения:**

- FindText возвращает позицию от 1 либо 0. Проверяется только одна последняя строка.
- Для поиска по всему журналу используйте InJournal.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.LastJournalMessage();
    if (Truth(FindText(text, "bank") > 0))
    {
        UO.Print("Text contains bank");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

<a name="entry-api-uo-lastjournalmessage-3-сравнить-с-результатом-поиска--класс-сценария"></a>
#### 3. Сравнить с результатом поиска — класс сценария

**Параметры и ход выполнения:**

- matched сохраняется до чтения latest, поэтому не меняется при новом выборе.
- Последнее сообщение может отличаться от найденного; found > 0 означает успешный поиск.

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
        var found = UO.InJournal("needle");
        var matched = UO.GetFoundedText();
        var latest = UO.LastJournalMessage();
        UO.Print("Found: " + matched);
        UO.Print("Latest: " + latest);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lastjournalmessage-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-lastjournalmessage-uolastjournalmessage--uolastjournalmessage"></a>
#### `UO.LastJournalMessage()` — `UO.LastJournalMessage()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-9#helper-9262b63927d260f2).
- [`InjectionScript.Runtime.InjectionApiUO.GetJournalText`](RU-Runtime-Helpers-0#helper-06acf6150c9a526d): `GetJournalText(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "lastjournalmessage": return new InjectionValue(GetJournalText(0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lastmessage"></a>

[Українська](UO-Commands-21#entry-api-uo-lastmessage) · [Русский](RU-UO-Commands-21#entry-api-uo-lastmessage) · [English](EN-UO-Commands-16#entry-api-uo-lastmessage) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lastmessage) · [Français](FR-UO-Commands-18#entry-api-uo-lastmessage) · [Italiano](IT-UO-Commands-17#entry-api-uo-lastmessage) · [Español](ES-UO-Commands-17#entry-api-uo-lastmessage) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lastmessage) · [日本語](JA-UO-Commands-19#entry-api-uo-lastmessage) · [한국어](KO-UO-Commands-18#entry-api-uo-lastmessage)

<a name="entry-api-uo-lastmessage-uolastmessage"></a>
## UO.LastMessage

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-lastmessage-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.LastMessage();
```

Читает текст самой новой записи локального журнала.

<a name="entry-api-uo-lastmessage-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-lastmessage-возвращает"></a>
### Возвращает

string — текст новой записи; пустая строка, если журнала нет или сама запись содержит пустой текст.

<a name="entry-api-uo-lastmessage-поведение"></a>
### Поведение

- Этот getter читает новую запись, но сохраняет прежний выбор GetFoundedText/Line*. Для выбора последней записи используйте LastJournalMessage или Journal(0).
- Первичный справочник: https://forum.yoko.com.ua/viewtopic.php?p=27633 .

<a name="entry-api-uo-lastmessage-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-lastmessage-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.LastMessage();
UO.Print("LastMessage: " + Convert.ToString(result));
```

<a name="entry-api-uo-lastmessage-1-прочитать-и-сохранить-текст--прямой-скрипт"></a>
#### 1. Прочитать и сохранить текст — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет; text копирует текущую последнюю строку.
- Печать после чтения может сама стать последним сообщением.

```csharp
var text = UO.LastMessage();
UO.Print(text);
```

<a name="entry-api-uo-lastmessage-2-проверить-подстроку--функция-сценария"></a>
#### 2. Проверить подстроку — функция сценария

**Параметры и ход выполнения:**

- FindText возвращает позицию от 1 либо 0. Проверяется только одна последняя строка.
- Для поиска по всему журналу используйте InJournal.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.LastMessage();
    if (Truth(FindText(text, "bank") > 0))
    {
        UO.Print("Text contains bank");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

<a name="entry-api-uo-lastmessage-3-сравнить-с-результатом-поиска--класс-сценария"></a>
#### 3. Сравнить с результатом поиска — класс сценария

**Параметры и ход выполнения:**

- matched сохраняется до чтения latest, поэтому не меняется при новом выборе.
- Последнее сообщение может отличаться от найденного; found > 0 означает успешный поиск.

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
        var found = UO.InJournal("needle");
        var matched = UO.GetFoundedText();
        var latest = UO.LastMessage();
        UO.Print("Found: " + matched);
        UO.Print("Latest: " + latest);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lastmessage-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-lastmessage-uolastmessage--uolastmessage"></a>
#### `UO.LastMessage()` — `UO.LastMessage()`

**Параметры:** Параметров нет.

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.LastMessage`](RU-Runtime-Helpers-F#helper-fee22eee2bf104fb).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastMessage`](RU-Runtime-Helpers-1#helper-11649e9542d02552): `bridge.LastMessage()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string LastMessage() => bridge.LastMessage();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-laststatus"></a>

[Українська](UO-Commands-21#entry-api-uo-laststatus) · [Русский](RU-UO-Commands-21#entry-api-uo-laststatus) · [English](EN-UO-Commands-16#entry-api-uo-laststatus) · [Deutsch](DE-UO-Commands-18#entry-api-uo-laststatus) · [Français](FR-UO-Commands-18#entry-api-uo-laststatus) · [Italiano](IT-UO-Commands-17#entry-api-uo-laststatus) · [Español](ES-UO-Commands-17#entry-api-uo-laststatus) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-laststatus) · [日本語](JA-UO-Commands-19#entry-api-uo-laststatus) · [한국어](KO-UO-Commands-18#entry-api-uo-laststatus)

<a name="entry-api-uo-laststatus-uolaststatus"></a>
## UO.LastStatus

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-laststatus-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.LastStatus();
```

Возвращает serial последнего объекта, для которого клиент принял статус.

<a name="entry-api-uo-laststatus-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-laststatus-возвращает"></a>
### Возвращает

int — 32 бита serial, не type и не логический результат. 0: ещё нет принятого статуса либо мир очищен. Старший бит сохраняется; отрицательное число тоже может представлять serial. Проверяйте != 0, а не > 0 и не == true.

<a name="entry-api-uo-laststatus-поведение"></a>
### Поведение

- Без параметров. Чтение не отправляет пакеты, не открывает окно и не ждёт ответа. UO.GetStatus(id), RequestStats и UpdateObject лишь запрашивают данные: отправка не меняет LastStatus.
- Принятый пакет 0x11 сохраняет serial и известные клиенту X/Y вместе в World для всех скриптов. Неизвестный/уничтоженный объект и неполный базовый пакет не заменяют запись. Последующие пакеты других объектов могут её заменить.
- X/Y — снимок Entity на момент получения, а не текущая позиция. Для mobile это мировые клетки; для предмета внутри контейнера это могут быть координаты содержимого. Пакет статуса сам не передаёт X/Y. Перемещение/удаление объекта после приёма не меняет снимок; World.Clear сбрасывает его. Для текущих координат существующего объекта используйте GetX/GetY.
- Отдельные вызовы не образуют атомарный снимок; сервер может обновить запись между ними. Равенство serial не доказывает новый ответ именно на ваш запрос. laststatus без скобок — живое встроенное значение, если скрипт не переопределил его переменной; UO.LastStatus() — зарегистрированная функция.

<a name="entry-api-uo-laststatus-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-laststatus-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.LastStatus();
UO.Print("LastStatus: " + Convert.ToString(result));
```

<a name="entry-api-uo-laststatus-1-прочитать-последнее-значение--прямой-скрипт"></a>
#### 1. Прочитать последнее значение — прямой скрипт

**Параметры и ход выполнения:**

- Значение читается один раз. Для serial HEX сохраняет удобную шестнадцатеричную запись; для координаты Convert.ToString выводит число. Вызов не выбирает объект.

```csharp
var value = UO.LastStatus();
UO.Print("Saved value: " + Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-laststatus-2-запросить-статус-и-прочитать-известные-данные--функция-сценария"></a>
#### 2. Запросить статус и прочитать известные данные — функция сценария

**Параметры и ход выполнения:**

- subject — serial self. 500 — пауза в миллисекундах, выбранная только для примера. Она не гарантирует ответа: показана текущая запись, которая могла остаться старой или принадлежать другому объекту.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatus();
        UO.Print("Known value: " + Hex(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-laststatus-3-полный-помощник-readsavedstatus--класс-сценария"></a>
#### 3. Полный помощник ReadSavedStatus — класс сценария

**Параметры и ход выполнения:**

- expectedId — serial, сохранённый в Main. Помощник полностью определён ниже; -1 означает, что выбранной записи уже нет, и не является результатом самой команды. Проверка до/после снижает риск смешения объектов, но не гарантирует атомарность при обновлениях того же serial.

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatus();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-laststatus-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-laststatus-uolaststatus--uolaststatus"></a>
#### `UO.LastStatus()` — `UO.LastStatus()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-4#helper-4229dc78479af25d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastStatus`](RU-Runtime-Helpers-3#helper-39519c232bd67abc): `bridge.LastStatus`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "laststatus": return new InjectionValue(bridge.LastStatus);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-laststatusx"></a>

[Українська](UO-Commands-21#entry-api-uo-laststatusx) · [Русский](RU-UO-Commands-21#entry-api-uo-laststatusx) · [English](EN-UO-Commands-17#entry-api-uo-laststatusx) · [Deutsch](DE-UO-Commands-18#entry-api-uo-laststatusx) · [Français](FR-UO-Commands-18#entry-api-uo-laststatusx) · [Italiano](IT-UO-Commands-17#entry-api-uo-laststatusx) · [Español](ES-UO-Commands-18#entry-api-uo-laststatusx) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-laststatusx) · [日本語](JA-UO-Commands-19#entry-api-uo-laststatusx) · [한국어](KO-UO-Commands-18#entry-api-uo-laststatusx)

<a name="entry-api-uo-laststatusx-uolaststatusx"></a>
## UO.LastStatusX

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-laststatusx-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.LastStatusX();
```

Возвращает сохранённую координату X объекта последнего принятого статуса.

<a name="entry-api-uo-laststatusx-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-laststatusx-возвращает"></a>
### Возвращает

int — сохранённая координата X, не пиксель окна статуса и не bool. До первого статуса или после очистки мира — 0; сама координата 0 тоже допустима. Проверяйте UO.LastStatus() для отличия отсутствия записи.

<a name="entry-api-uo-laststatusx-поведение"></a>
### Поведение

- Без параметров. Чтение не отправляет пакеты, не открывает окно и не ждёт ответа. UO.GetStatus(id), RequestStats и UpdateObject лишь запрашивают данные: отправка не меняет LastStatus.
- Принятый пакет 0x11 сохраняет serial и известные клиенту X/Y вместе в World для всех скриптов. Неизвестный/уничтоженный объект и неполный базовый пакет не заменяют запись. Последующие пакеты других объектов могут её заменить.
- X/Y — снимок Entity на момент получения, а не текущая позиция. Для mobile это мировые клетки; для предмета внутри контейнера это могут быть координаты содержимого. Пакет статуса сам не передаёт X/Y. Перемещение/удаление объекта после приёма не меняет снимок; World.Clear сбрасывает его. Для текущих координат существующего объекта используйте GetX/GetY.
- Отдельные вызовы не образуют атомарный снимок; сервер может обновить запись между ними. Равенство serial не доказывает новый ответ именно на ваш запрос. laststatus без скобок — живое встроенное значение, если скрипт не переопределил его переменной; UO.LastStatus() — зарегистрированная функция.

<a name="entry-api-uo-laststatusx-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-laststatusx-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.LastStatusX();
UO.Print("LastStatusX: " + Convert.ToString(result));
```

<a name="entry-api-uo-laststatusx-1-прочитать-последнее-значение--прямой-скрипт"></a>
#### 1. Прочитать последнее значение — прямой скрипт

**Параметры и ход выполнения:**

- Значение читается один раз. Для serial HEX сохраняет удобную шестнадцатеричную запись; для координаты Convert.ToString выводит число. Вызов не выбирает объект.

```csharp
var value = UO.LastStatusX();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="entry-api-uo-laststatusx-2-запросить-статус-и-прочитать-известные-данные--функция-сценария"></a>
#### 2. Запросить статус и прочитать известные данные — функция сценария

**Параметры и ход выполнения:**

- subject — serial self. 500 — пауза в миллисекундах, выбранная только для примера. Она не гарантирует ответа: показана текущая запись, которая могла остаться старой или принадлежать другому объекту.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatusX();
        UO.Print("Known value: " + Convert.ToString(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-laststatusx-3-полный-помощник-readsavedstatus--класс-сценария"></a>
#### 3. Полный помощник ReadSavedStatus — класс сценария

**Параметры и ход выполнения:**

- expectedId — serial, сохранённый в Main. Помощник полностью определён ниже; -1 означает, что выбранной записи уже нет, и не является результатом самой команды. Проверка до/после снижает риск смешения объектов, но не гарантирует атомарность при обновлениях того же serial.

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatusX();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-laststatusx-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-laststatusx-uolaststatusx--uolaststatusx"></a>
#### `UO.LastStatusX()` — `UO.LastStatusX()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.LastStatusX`](RU-Runtime-Helpers-5#helper-5a7c58019c9a3e56).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](RU-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.LastStatus)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastStatus`](RU-Runtime-Helpers-3#helper-39519c232bd67abc): `bridge.LastStatus`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int LastStatusX() => bridge is IStatusSnapshotBridge snapshot ? snapshot.LastStatusX : bridge.GetX(bridge.LastStatus);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-laststatusy"></a>

[Українська](UO-Commands-21#entry-api-uo-laststatusy) · [Русский](RU-UO-Commands-21#entry-api-uo-laststatusy) · [English](EN-UO-Commands-17#entry-api-uo-laststatusy) · [Deutsch](DE-UO-Commands-18#entry-api-uo-laststatusy) · [Français](FR-UO-Commands-18#entry-api-uo-laststatusy) · [Italiano](IT-UO-Commands-17#entry-api-uo-laststatusy) · [Español](ES-UO-Commands-18#entry-api-uo-laststatusy) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-laststatusy) · [日本語](JA-UO-Commands-19#entry-api-uo-laststatusy) · [한국어](KO-UO-Commands-18#entry-api-uo-laststatusy)

<a name="entry-api-uo-laststatusy-uolaststatusy"></a>
## UO.LastStatusY

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-laststatusy-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.LastStatusY();
```

Возвращает сохранённую координату Y объекта последнего принятого статуса.

<a name="entry-api-uo-laststatusy-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-laststatusy-возвращает"></a>
### Возвращает

int — сохранённая координата Y, не пиксель окна статуса и не bool. До первого статуса или после очистки мира — 0; сама координата 0 тоже допустима. Проверяйте UO.LastStatus() для отличия отсутствия записи.

<a name="entry-api-uo-laststatusy-поведение"></a>
### Поведение

- Без параметров. Чтение не отправляет пакеты, не открывает окно и не ждёт ответа. UO.GetStatus(id), RequestStats и UpdateObject лишь запрашивают данные: отправка не меняет LastStatus.
- Принятый пакет 0x11 сохраняет serial и известные клиенту X/Y вместе в World для всех скриптов. Неизвестный/уничтоженный объект и неполный базовый пакет не заменяют запись. Последующие пакеты других объектов могут её заменить.
- X/Y — снимок Entity на момент получения, а не текущая позиция. Для mobile это мировые клетки; для предмета внутри контейнера это могут быть координаты содержимого. Пакет статуса сам не передаёт X/Y. Перемещение/удаление объекта после приёма не меняет снимок; World.Clear сбрасывает его. Для текущих координат существующего объекта используйте GetX/GetY.
- Отдельные вызовы не образуют атомарный снимок; сервер может обновить запись между ними. Равенство serial не доказывает новый ответ именно на ваш запрос. laststatus без скобок — живое встроенное значение, если скрипт не переопределил его переменной; UO.LastStatus() — зарегистрированная функция.

<a name="entry-api-uo-laststatusy-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-laststatusy-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.LastStatusY();
UO.Print("LastStatusY: " + Convert.ToString(result));
```

<a name="entry-api-uo-laststatusy-1-прочитать-последнее-значение--прямой-скрипт"></a>
#### 1. Прочитать последнее значение — прямой скрипт

**Параметры и ход выполнения:**

- Значение читается один раз. Для serial HEX сохраняет удобную шестнадцатеричную запись; для координаты Convert.ToString выводит число. Вызов не выбирает объект.

```csharp
var value = UO.LastStatusY();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="entry-api-uo-laststatusy-2-запросить-статус-и-прочитать-известные-данные--функция-сценария"></a>
#### 2. Запросить статус и прочитать известные данные — функция сценария

**Параметры и ход выполнения:**

- subject — serial self. 500 — пауза в миллисекундах, выбранная только для примера. Она не гарантирует ответа: показана текущая запись, которая могла остаться старой или принадлежать другому объекту.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatusY();
        UO.Print("Known value: " + Convert.ToString(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-laststatusy-3-полный-помощник-readsavedstatus--класс-сценария"></a>
#### 3. Полный помощник ReadSavedStatus — класс сценария

**Параметры и ход выполнения:**

- expectedId — serial, сохранённый в Main. Помощник полностью определён ниже; -1 означает, что выбранной записи уже нет, и не является результатом самой команды. Проверка до/после снижает риск смешения объектов, но не гарантирует атомарность при обновлениях того же serial.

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatusY();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-laststatusy-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-laststatusy-uolaststatusy--uolaststatusy"></a>
#### `UO.LastStatusY()` — `UO.LastStatusY()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.LastStatusY`](RU-Runtime-Helpers-B#helper-b61438d97552e9e3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](RU-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.LastStatus)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastStatus`](RU-Runtime-Helpers-3#helper-39519c232bd67abc): `bridge.LastStatus`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int LastStatusY() => bridge is IStatusSnapshotBridge snapshot ? snapshot.LastStatusY : bridge.GetY(bridge.LastStatus);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-laststepquseddoor"></a>

<a name="entry-api-uo-laststepquseddoor-uolaststepquseddoor"></a>
## UO.LastStepQUsedDoor

[Українська](UO-Topic-movement#uo-laststepquseddoor) · [Русский](RU-UO-Topic-movement#uo-laststepquseddoor) · [English](EN-UO-Topic-movement#uo-laststepquseddoor) · [Deutsch](DE-UO-Topic-movement#uo-laststepquseddoor) · [Français](FR-UO-Topic-movement#uo-laststepquseddoor) · [Italiano](IT-UO-Topic-movement#uo-laststepquseddoor) · [Español](ES-UO-Topic-movement#uo-laststepquseddoor) · [繁體中文](ZH-TW-UO-Topic-movement#uo-laststepquseddoor) · [日本語](JA-UO-Topic-movement#uo-laststepquseddoor) · [한국어](KO-UO-Topic-movement#uo-laststepquseddoor)

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-c-сигнатуры"></a>
<a name="entry-api-uo-laststepquseddoor-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.LastStepQUsedDoor();
dynamic UO.LastStepQUsedDoor(object? value);
```

Читает либо вручную изменяет отметку попытки открытия двери последней командой StepQ.

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-параметры"></a>
<a name="entry-api-uo-laststepquseddoor-параметры"></a>
### Параметры

- `value` — Необязательное целое. С аргументом сохраняется ровно это число; без аргумента выполняется чтение.

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-возвращает"></a>
<a name="entry-api-uo-laststepquseddoor-возвращает"></a>
### Возвращает

int — сохранённая отметка. Обычный StepQ сбрасывает её в 0 и при включённом moveOpenDoor записывает результат TryOpenDoorForStep: 1 при обнаруженной попытке, 0 иначе. Ручная форма допускает и другие числа. Это не serial двери и не подтверждение её открытия.

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-поведение"></a>
<a name="entry-api-uo-laststepquseddoor-поведение"></a>
### Поведение

- Проверка не читает состояние двери с сервера. Резервный вызов OpenDoor не меняет нулевую отметку.
- При раннем отказе StepQ из-за соединения/выносливости сброс ещё не выполняется, поэтому может остаться предыдущее значение.
- Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область. Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-самостоятельные-c-скрипты"></a>
<a name="entry-api-uo-laststepquseddoor-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-простой-пример"></a>
<a name="entry-api-uo-laststepquseddoor-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.LastStepQUsedDoor();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-1-прочитать-отметку--прямой-скрипт"></a>
<a name="entry-api-uo-laststepquseddoor-1-прочитать-отметку--прямой-скрипт"></a>
#### 1. Прочитать отметку — прямой скрипт

**Параметры и ход выполнения:**

- Без аргументов читается сохранённое число.
- Не используйте его как ID для UseObject.

```csharp
UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
```

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-2-сбросить-перед-попыткой-шага--функция-сценария"></a>
<a name="entry-api-uo-laststepquseddoor-2-сбросить-перед-попыткой-шага--функция-сценария"></a>
#### 2. Сбросить перед попыткой шага — функция сценария

**Параметры и ход выполнения:**

- value=0 очищает прежнюю отметку. direction=2 — E; run=false.
- Результат StepQ и отметка двери имеют разные значения.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.LastStepQUsedDoor(0);
    var status = UO.StepQ(2, false);
    UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
    return null;
}
```

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-3-сохранить-и-восстановить-отметку--класс-сценария"></a>
<a name="entry-api-uo-laststepquseddoor-3-сохранить-и-восстановить-отметку--класс-сценария"></a>
#### 3. Сохранить и восстановить отметку — класс сценария

**Параметры и ход выполнения:**

- previous — сохранённое значение.
- Ручное восстановление не выполняет никаких действий с дверью.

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
        var previous = UO.LastStepQUsedDoor();
        UO.LastStepQUsedDoor(0);
        UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
        UO.LastStepQUsedDoor(previous);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-реализация-команды"></a>
<a name="entry-api-uo-laststepquseddoor-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-uolaststepquseddoor--uolaststepquseddoor"></a>
<a name="entry-api-uo-laststepquseddoor-uolaststepquseddoor--uolaststepquseddoor"></a>
#### `UO.LastStepQUsedDoor()` — `UO.LastStepQUsedDoor()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-F#helper-f6f5f16c273c671c).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "laststepquseddoor":

                    if (arguments.Length > 0) state.LastStepUsedDoor = Arg(0);

                    return new InjectionValue(state.LastStepUsedDoor);
```

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-uolaststepquseddoorvalue--uolaststepquseddoorany"></a>
<a name="entry-api-uo-laststepquseddoor-uolaststepquseddoorvalue--uolaststepquseddoorany"></a>
#### `UO.LastStepQUsedDoor(value)` — `UO.LastStepQUsedDoor(Any)`

**Параметры:** `value` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-F#helper-f6f5f16c273c671c).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "laststepquseddoor":

                    if (arguments.Length > 0) state.LastStepUsedDoor = Arg(0);

                    return new InjectionValue(state.LastStepUsedDoor);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-laststepquseddoor-uo-move"></a>


<a name="entry-api-uo-lasttarget"></a>

[Українська](UO-Commands-21#entry-api-uo-lasttarget) · [Русский](RU-UO-Commands-21#entry-api-uo-lasttarget) · [English](EN-UO-Commands-17#entry-api-uo-lasttarget) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lasttarget) · [Français](FR-UO-Commands-18#entry-api-uo-lasttarget) · [Italiano](IT-UO-Commands-18#entry-api-uo-lasttarget) · [Español](ES-UO-Commands-18#entry-api-uo-lasttarget) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lasttarget) · [日本語](JA-UO-Commands-19#entry-api-uo-lasttarget) · [한국어](KO-UO-Commands-18#entry-api-uo-lasttarget)

<a name="entry-api-uo-lasttarget-uolasttarget"></a>
## UO.LastTarget

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-lasttarget-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.LastTarget();
```

Читает serial последней сохранённой цели-объекта.

<a name="entry-api-uo-lasttarget-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-lasttarget-возвращает"></a>
### Возвращает

int — serial/ID, не type и не bool. 0 означает отсутствие цели-объекта; земля и статика тоже имеют serial 0, хотя координаты могут быть сохранены. Все 32 бита сохраняются. Для проверки ненулевого ID используйте != 0, не > 0 или == true.

<a name="entry-api-uo-lasttarget-поведение"></a>
### Поведение

- Без параметров. Не включает прицел, не выбирает новую цель, не атакует и не отправляет пакеты. LastTarget отличается от LastAttack и LastStatus. Обычный выбор self не заменяет последнюю цель; явный ClientMarkChar может изменить её.
- При SetEntity сохраняются известные Entity.X/Y; для предмета в контейнере это могут быть координаты содержимого. SetLand/SetStatic сохраняют мировые X/Y выбранной точки. Последующее движение/удаление объекта не меняет сохранённые координаты. Для актуальной позиции используйте GetX/GetY(serial).
- Clear и World.Clear сбрасывают запись, в том числе когда скрипты сохраняются. Неизвестный serial в явной установке не наследует прежние X/Y: они становятся 0. Это не гарантирует существование цели на сервере.
- Чтение serial и X/Y отдельными командами не атомарно. Для цели-объекта LastTile сохраняет сетевые X/Y=65535; это не сохранённая позиция объекта. Для земли/статики LastTile(1)/(2) читают выбранные X/Y. lasttarget без скобок — встроенное живое значение, если не перекрыто переменной.
- World.Clear вызывает ClearWorldState: сбрасывает активный прицел/callback, сохранённую цель и пакет повтора. Обычный Reset сохраняет историю. Внутренний TargetLast посылает сохранённый пакет только для активного серверного прицела; без истории или для локального callback ничего не посылает и сохраняет прицел. Активный клиентский callback один раз получает null как отмену: ClientTargetResponsePresent становится 1 при пустом ответе. Завершённый выбор повторно не уведомляется.

<a name="entry-api-uo-lasttarget-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-lasttarget-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.LastTarget();
UO.Print("LastTarget: " + Convert.ToString(result));
```

<a name="entry-api-uo-lasttarget-1-прочитать-сохранённое-значение--прямой-скрипт"></a>
#### 1. Прочитать сохранённое значение — прямой скрипт

**Параметры и ход выполнения:**

- value — единственный результат команды; HEX показывает ID, Convert.ToString — координату. Вызов ничего не выбирает.

```csharp
var value = UO.LastTarget();
UO.Print("Saved value: " + Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-lasttarget-2-сравнить-сохранённую-и-текущую-позицию--функция-сценария"></a>
#### 2. Сравнить сохранённую и текущую позицию — функция сценария

**Параметры и ход выполнения:**

- id — сохранённый serial. Exists проверяет наличие объекта перед GetX/GetY. Сохранённые координаты и текущие могут различаться. При serial=0 пример печатает выбранную точку, но сама 0 не доказывает, что точка была выбрана.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lasttarget-3-полный-помощник-readtargetvalue--класс-сценария"></a>
#### 3. Полный помощник ReadTargetValue — класс сценария

**Параметры и ход выполнения:**

- minimum/maximum задают допустимый диапазон результата помощника, не параметры API. Помощник полностью определён; -1 — его собственный признак выхода за диапазон. Для ID проверка вместо диапазона сохраняет любой ненулевой serial, включая старший бит.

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
        var value = ReadTargetValue();
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue()
    {
        var value = UO.LastTarget();
        if (Truth(value == 0))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lasttarget-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-lasttarget-uolasttarget--uolasttarget"></a>
#### `UO.LastTarget()` — `UO.LastTarget()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-9#helper-943919f6cf2f615d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](RU-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "lasttarget": return new InjectionValue(bridge.LastTarget);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


