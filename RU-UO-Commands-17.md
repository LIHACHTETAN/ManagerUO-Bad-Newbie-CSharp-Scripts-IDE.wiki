# Команды UO 17

<a name="entry-api-uo-getstatictilesarrayex"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatictilesarrayex) · [Русский](RU-UO-Commands-17#entry-api-uo-getstatictilesarrayex) · [English](EN-UO-Commands-13#entry-api-uo-getstatictilesarrayex) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstatictilesarrayex) · [Français](FR-UO-Commands-14#entry-api-uo-getstatictilesarrayex) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatictilesarrayex) · [Español](ES-UO-Commands-14#entry-api-uo-getstatictilesarrayex) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatictilesarrayex) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatictilesarrayex) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatictilesarrayex)

<a name="entry-api-uo-getstatictilesarrayex-uogetstatictilesarrayex"></a>
## UO.GetStaticTilesArrayEx

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getstatictilesarrayex-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetStaticTilesArrayEx(object? xmin, object? ymin, object? xmax, object? ymax, object? worldNum, object? tileTypes);
```

Ищет записи Static/Multi/Item по graphic/type в прямоугольнике.

<a name="entry-api-uo-getstatictilesarrayex-параметры"></a>
### Параметры

- `xmin` — Мировые координаты двух углов, включительно; 0..65535. Переставленные углы нормализуются. Область не более 1 000 000 клеток; недопустимые границы вызывают ошибку скрипта до чтения карты.
- `ymin` — Мировые координаты двух углов, включительно; 0..65535. Переставленные углы нормализуются. Область не более 1 000 000 клеток; недопустимые границы вызывают ошибку скрипта до чтения карты.
- `xmax` — Мировые координаты двух углов, включительно; 0..65535. Переставленные углы нормализуются. Область не более 1 000 000 клеток; недопустимые границы вызывают ошибку скрипта до чтения карты.
- `ymax` — Мировые координаты двух углов, включительно; 0..65535. Переставленные углы нормализуются. Область не более 1 000 000 клеток; недопустимые границы вызывают ошибку скрипта до чтения карты.
- `worldNum` — Карта/фасет 0..255; используйте UO.WorldNum(). Другая карта даёт пустой Array. Если карта меняется между порциями, частичный результат отбрасывается.
- `tileTypes` — Array числовых graphic/type; каждый совпадающий type включается. Повторение type не дублирует записи. Скаляр также принимается как один type. Пустой Array означает все type; массив из одного 0 ищет только 0.

<a name="entry-api-uo-getstatictilesarrayex-возвращает"></a>
### Возвращает

Array записей [graphic, X, Y, Z, hue]; все поля int. graphic — type, Z — основание, hue — цвет. Несколько записей клетки остаются отдельными. Нет совпадений: пустой Array. Количество — ArrayLength(result), не сам результат. Индексы начинаются с 0. Это не bool, serial или Pascal record; седьмого выходного параметра нет.

<a name="entry-api-uo-getstatictilesarrayex-поведение"></a>
### Поведение

- Читаются локальные данные. Поиск не меняет FindItem/FindCount и не выполняет движение, target или сетевую команду.
- Порядок: X по возрастанию, внутри X — Y по возрастанию. Записи одной клетки сохраняют порядок bridge; это не сортировка по расстоянию или высоте.
- Поиск обрабатывается порциями до 32 клеток с мягким бюджетом около 1 мс. Отмена проверяется между порциями. Сложная клетка или холодное чтение могут превысить бюджет. Большую область лучше делить; мир может меняться во время чтения.
- Static-ветка текущего клиента включает Static, Multi и Item из клетки, включая загруженные предметы на земле; Land и Mobile не включаются. Она шире классической выборки только статик из файлов.

<a name="entry-api-uo-getstatictilesarrayex-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getstatictilesarrayex-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetStaticTilesArrayEx(UO.X(), UO.Y(), UO.X() + 1, UO.Y() + 1, UO.WorldNum(), new[] { 0x0CCA });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstatictilesarrayex-1-поиск-рядом-с-персонажем--прямой-скрипт"></a>
#### 1. Поиск рядом с персонажем — прямой скрипт

**Параметры и ход выполнения:**

- x/y — позиция self, map — текущая карта. Область 3×3 включает границы. В Ex передаются два type, в обычной форме один. Измените образцы под свои ресурсы; это graphic, не ID объекта.

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0CCA;
types[1] = 0x0CCB;
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetStaticTilesArrayEx(x, y, x + 2, y + 2, map, types);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getstatictilesarrayex-2-переставленные-углы-и-вывод-всех-полей--функция-сценария"></a>
#### 2. Переставленные углы и вывод всех полей — функция сценария

**Параметры и ход выполнения:**

- Область 2×2 передана от большего угла к меньшему. Алгоритм сам нормализует границы. row — одна запись; PrintTile объявлена целиком и только форматирует числа, ничего не перемещая. graphic — type, x/y — координаты, z — высота, hue — цвет. Для земли передан условный hue=0: в записи земли нет поля цвета.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] types = new dynamic[checked((int)(1) + 1)];
    types[0] = 0x0CCA;
    types[1] = 0x0CCB;
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetStaticTilesArrayEx(x + 1, y + 1, x, y, map, types);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], row[4]);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictilesarrayex-3-повторный-опрос-с-ограничением-попыток--класс-сценария"></a>
#### 3. Повторный опрос с ограничением попыток — класс сценария

**Параметры и ход выполнения:**

- Не более трёх поисков одной клетки; между попытками WaitAsync(250). Каждый вызов создаёт новый результат. Нулевая длина означает отсутствие совпадений сейчас, а не постоянное отсутствие объекта на сервере.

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
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = 0x0CCA;
        types[1] = 0x0CCB;
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetStaticTilesArrayEx(x, y, x, y, map, types);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatictilesarrayex-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getstatictilesarrayex-uogetstatictilesarrayexxmin-ymin-xmax-ymax-worldnum-tiletypes--uogetstatictilesarrayexanyanyanyanyanyany"></a>
#### `UO.GetStaticTilesArrayEx(xmin, ymin, xmax, ymax, worldNum, tileTypes)` — `UO.GetStaticTilesArrayEx(Any,Any,Any,Any,Any,Any)`

**Параметры:** `xmin` (Any), `ymin` (Any), `xmax` (Any), `ymax` (Any), `worldNum` (Any), `tileTypes` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-A#helper-a65e60c1ddd251d1).
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](RU-Runtime-Helpers-F#helper-fdd414f5fdb81c43): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](RU-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(5)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getstatictilesarrayex":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatus"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatus) · [Русский](RU-UO-Commands-17#entry-api-uo-getstatus) · [English](EN-UO-Commands-13#entry-api-uo-getstatus) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstatus) · [Français](FR-UO-Commands-14#entry-api-uo-getstatus) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatus) · [Español](ES-UO-Commands-14#entry-api-uo-getstatus) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatus) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatus) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatus)

<a name="entry-api-uo-getstatus-uogetstatus"></a>
## UO.GetStatus

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getstatus-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.GetStatus(object? id);
```

Отправляет серверный запрос статуса указанного mobile.

<a name="entry-api-uo-getstatus-параметры"></a>
### Параметры

- `id` — Serial объекта или поддерживаемое имя self/backpack/lasttarget/сохранённого объекта; числовые строки и 0x-строки разрешаются runtime.

<a name="entry-api-uo-getstatus-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="entry-api-uo-getstatus-поведение"></a>
### Поведение

- string-форма разрешает имя через GetObject; int-форма передаёт serial прямо. Bridge вызывает GameActions.RequestMobileStatus(world,serial,true). Команда не возвращает данные и не ждёт ответа. Читайте GetHP/GetMaxHP и другие getters отдельно после обновления мира.

<a name="entry-api-uo-getstatus-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getstatus-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.GetStatus");
UO.GetStatus("self");
```

<a name="entry-api-uo-getstatus-1-запрос-статуса-себя--прямой-скрипт"></a>
#### 1. Запрос статуса себя — прямой скрипт

**Параметры и ход выполнения:**

- Отправляется запрос статуса, без ожидания ответа.

```csharp
UO.GetStatus("self");
```

<a name="entry-api-uo-getstatus-2-запрос-по-serial--функция-сценария"></a>
#### 2. Запрос по serial — функция сценария

**Параметры и ход выполнения:**

- int-форма направляет тот же запрос.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.Self();
    UO.GetStatus(id);
    return null;
}
```

<a name="entry-api-uo-getstatus-3-чтение-после-паузы--класс-сценария"></a>
#### 3. Чтение после паузы — класс сценария

**Параметры и ход выполнения:**

- Пауза не гарантирует новый ответ; getters возвращают текущую локальную модель.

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
        UO.GetStatus("self");
        await Delay(500);
        UO.Print(Convert.ToString(UO.GetHP()) + "/" + Convert.ToString(UO.GetMaxHP()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatus-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getstatus-uogetstatusid--uogetstatusinteger"></a>
#### `UO.GetStatus(id)` — `UO.GetStatus(Integer)`

**Параметры:** `id` (Integer/String)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStatus`](RU-Runtime-Helpers-F#helper-f77c0bca38007aa5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStatus`](RU-Runtime-Helpers-D#helper-d1a8167088abf29b): `bridge.GetStatus(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void GetStatus(int id) => bridge.GetStatus(id);
```

<a name="entry-api-uo-getstatus-uogetstatusid--uogetstatusstring"></a>
#### `UO.GetStatus(id)` — `UO.GetStatus(String)`

**Параметры:** `id` (Integer/String)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStatus`](RU-Runtime-Helpers-8#helper-8148f73a535b4d61).
- [`InjectionScript.Runtime.InjectionApiUO.GetStatus`](RU-Runtime-Helpers-F#helper-f77c0bca38007aa5): `GetStatus(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void GetStatus(string id) => GetStatus(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstr"></a>

[Українська](UO-Commands-16#entry-api-uo-getstr) · [Русский](RU-UO-Commands-17#entry-api-uo-getstr) · [English](EN-UO-Commands-13#entry-api-uo-getstr) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstr) · [Français](FR-UO-Commands-14#entry-api-uo-getstr) · [Italiano](IT-UO-Commands-14#entry-api-uo-getstr) · [Español](ES-UO-Commands-14#entry-api-uo-getstr) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstr) · [日本語](JA-UO-Commands-15#entry-api-uo-getstr) · [한국어](KO-UO-Commands-14#entry-api-uo-getstr)

<a name="entry-api-uo-getstr-uogetstr"></a>
## UO.GetStr

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getstr-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetStr();
int UO.GetStr(object? objID);
```

Читает текущую силу (Strength, Str) персонажа.

<a name="entry-api-uo-getstr-параметры"></a>
### Параметры

- `objID` — ObjID только в показанной форме с одним аргументом: serial персонажа числом, десятичной/0x hex-строкой, "self", "lasttarget" или именем AddObject. Выбирает объект, не graphic/type. Без аргумента читается текущий персонаж.

<a name="entry-api-uo-getstr-возвращает"></a>
### Возвращает

int — текущие очки характеристики, 0..65535 в модели клиента; не процент, ID, навык, режим блокировки или bool. 0 также означает отсутствие/удаление персонажа или недоступный объект. Сравнивайте с числовым требованием, не == true. Это не предел характеристики и не гарантированное базовое значение без модификаторов.

<a name="entry-api-uo-getstr-поведение"></a>
### Поведение

- Поддерживаются () для self и (ObjID) для явного объекта. Других необязательных аргументов нет.
- Читает Player.Strength, если Player существует и не уничтожен; иначе 0. Присутствующий мёртвый персонаж не является удалённым объектом. Характеристика не вычисляется из HP, маны или выносливости.
- GetStr/GetInt/GetDex принимают ObjID. Данные PlayerMobile доступны только для self; для другого serial — 0, даже для загруженного mobile. Чужая характеристика не подставляется и не угадывается.
- Invoke читает на игровом потоке с возможностью отменить ожидание скриптом. Не запрашивает status, не открывает target, не посылает пакет, не меняет характеристику и не добавляет задержку.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.
- C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool. `UO.Str()`, `UO.Strength()`, `UO.GetStr()`, `UO.GetStrength()`.
- ExecuteClientApiCompatibility.Arg сначала разрешает имя объекта, затем преобразует число. Неизвестная нечисловая строка вызывает ошибку преобразования, не прицел. double приводится к int, Array/void — к 0. Для выбора персонажа используйте корректный serial, не такие преобразования.

<a name="entry-api-uo-getstr-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getstr-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetStr();
UO.Print("GetStr: " + Convert.ToString(result));
```

<a name="entry-api-uo-getstr-1-прочитать-и-вывести-очки--прямой-скрипт"></a>
#### 1. Прочитать и вывести очки — прямой скрипт

**Параметры и ход выполнения:**

- value сохраняет числовой результат; Convert.ToString лишь форматирует его для журнала. Аргументов и действия персонажа нет.

```csharp
var value = UO.GetStr();
UO.Print("Strength: " + Convert.ToString(value));
```

<a name="entry-api-uo-getstr-2-сравнить-два-снимка--функция-сценария"></a>
#### 2. Сравнить два снимка — функция сценария

**Параметры и ход выполнения:**

- before и after разделяет 1000 мс; UO.Wait добавлен в пример. change=after-before бывает положительным, нулевым или отрицательным. Сам по себе он не различает все промежуточные обновления и выход из мира.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetStr();
    await Delay(1000);
    var after = UO.GetStr();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getstr-3-полная-функция-проверки-требования--класс-сценария"></a>
#### 3. Полная функция проверки требования — класс сценария

**Параметры и ход выполнения:**

- minimum=80 — пример требования, не предел клиента. AttributeAtLeast(minimum) отвергает отсутствующего персонажа, один раз читает характеристику и возвращает bool: true или false по условию >= minimum. Логическое значение даёт сравнение, не сама характеристика.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetStr();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-getstr-4-выбрать-персонажа-по-serial-и-имени-объекта--прямой-скрипт"></a>
#### 4. Выбрать персонажа по serial и имени объекта — прямой скрипт

**Параметры и ход выполнения:**

- id — результат UO.Self(), не type. AddObject сохраняет ID под именем statSubject без прицела, поскольку второй аргумент указан. Оба вызова выбирают одного персонажа, но чтения не атомарны.

```csharp
var id = UO.Self();
if (Truth(id != 0))
{
    UO.AddObject("statSubject", id);
    var direct = UO.GetStr(id);
    var byName = UO.GetStr("statSubject");
    UO.Print("Direct: " + Convert.ToString(direct) + "; alias: " + Convert.ToString(byName));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstr-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getstr-uogetstr--uogetstr"></a>
#### `UO.GetStr()` — `UO.GetStr()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStr]`](RU-Runtime-Helpers-7#helper-7d51d3220950c429).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](RU-Runtime-Helpers-1#helper-126cfe9679ef7bc9): `bridge.Strength`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Strength
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](RU-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="entry-api-uo-getstr-uogetstrobjid--uogetstrany"></a>
#### `UO.GetStr(objID)` — `UO.GetStr(Any)`

**Параметры:** `objID` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-0#helper-033adff8e390a04d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStrength`](RU-Runtime-Helpers-0#helper-08e7ede148fd8f33): `bridge.GetStrength(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](RU-Runtime-Helpers-1#helper-126cfe9679ef7bc9): `bridge.Strength`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getstr": return new InjectionValue(arguments.Length > 0 ? bridge.GetStrength(Arg(0)) : bridge.Strength);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstrength"></a>

[Українська](UO-Commands-16#entry-api-uo-getstrength) · [Русский](RU-UO-Commands-17#entry-api-uo-getstrength) · [English](EN-UO-Commands-13#entry-api-uo-getstrength) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstrength) · [Français](FR-UO-Commands-14#entry-api-uo-getstrength) · [Italiano](IT-UO-Commands-14#entry-api-uo-getstrength) · [Español](ES-UO-Commands-14#entry-api-uo-getstrength) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstrength) · [日本語](JA-UO-Commands-15#entry-api-uo-getstrength) · [한국어](KO-UO-Commands-14#entry-api-uo-getstrength)

<a name="entry-api-uo-getstrength-uogetstrength"></a>
## UO.GetStrength

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getstrength-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetStrength();
```

Читает текущую силу (Strength, Str) персонажа.

<a name="entry-api-uo-getstrength-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-getstrength-возвращает"></a>
### Возвращает

int — текущие очки характеристики, 0..65535 в модели клиента; не процент, ID, навык, режим блокировки или bool. 0 также означает отсутствие/удаление персонажа или недоступный объект. Сравнивайте с числовым требованием, не == true. Это не предел характеристики и не гарантированное базовое значение без модификаторов.

<a name="entry-api-uo-getstrength-поведение"></a>
### Поведение

- Команда не принимает аргументов. Используйте точные сигнатуры выше.
- Читает Player.Strength, если Player существует и не уничтожен; иначе 0. Присутствующий мёртвый персонаж не является удалённым объектом. Характеристика не вычисляется из HP, маны или выносливости.
- GetStr/GetInt/GetDex принимают ObjID. Данные PlayerMobile доступны только для self; для другого serial — 0, даже для загруженного mobile. Чужая характеристика не подставляется и не угадывается.
- Invoke читает на игровом потоке с возможностью отменить ожидание скриптом. Не запрашивает status, не открывает target, не посылает пакет, не меняет характеристику и не добавляет задержку.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.
- C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool. `UO.Str()`, `UO.Strength()`, `UO.GetStr()`, `UO.GetStrength()`.

<a name="entry-api-uo-getstrength-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getstrength-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetStrength();
UO.Print("GetStrength: " + Convert.ToString(result));
```

<a name="entry-api-uo-getstrength-1-прочитать-и-вывести-очки--прямой-скрипт"></a>
#### 1. Прочитать и вывести очки — прямой скрипт

**Параметры и ход выполнения:**

- value сохраняет числовой результат; Convert.ToString лишь форматирует его для журнала. Аргументов и действия персонажа нет.

```csharp
var value = UO.GetStrength();
UO.Print("Strength: " + Convert.ToString(value));
```

<a name="entry-api-uo-getstrength-2-сравнить-два-снимка--функция-сценария"></a>
#### 2. Сравнить два снимка — функция сценария

**Параметры и ход выполнения:**

- before и after разделяет 1000 мс; UO.Wait добавлен в пример. change=after-before бывает положительным, нулевым или отрицательным. Сам по себе он не различает все промежуточные обновления и выход из мира.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetStrength();
    await Delay(1000);
    var after = UO.GetStrength();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getstrength-3-полная-функция-проверки-требования--класс-сценария"></a>
#### 3. Полная функция проверки требования — класс сценария

**Параметры и ход выполнения:**

- minimum=80 — пример требования, не предел клиента. AttributeAtLeast(minimum) отвергает отсутствующего персонажа, один раз читает характеристику и возвращает bool: true или false по условию >= minimum. Логическое значение даёт сравнение, не сама характеристика.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetStrength();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstrength-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getstrength-uogetstrength--uogetstrength"></a>
#### `UO.GetStrength()` — `UO.GetStrength()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStrength]`](RU-Runtime-Helpers-0#helper-0410b28080c2b41c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](RU-Runtime-Helpers-1#helper-126cfe9679ef7bc9): `bridge.Strength`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Strength
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](RU-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getsurfacez"></a>

[Українська](UO-Commands-17#entry-api-uo-getsurfacez) · [Русский](RU-UO-Commands-17#entry-api-uo-getsurfacez) · [English](EN-UO-Commands-13#entry-api-uo-getsurfacez) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getsurfacez) · [Français](FR-UO-Commands-14#entry-api-uo-getsurfacez) · [Italiano](IT-UO-Commands-14#entry-api-uo-getsurfacez) · [Español](ES-UO-Commands-14#entry-api-uo-getsurfacez) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getsurfacez) · [日本語](JA-UO-Commands-15#entry-api-uo-getsurfacez) · [한국어](KO-UO-Commands-14#entry-api-uo-getsurfacez)

<a name="entry-api-uo-getsurfacez-uogetsurfacez"></a>
## UO.GetSurfaceZ

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getsurfacez-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetSurfaceZ(object? x, object? y, object? worldNum);
```

Читает среднюю высоту поверхности земли в клетке.

<a name="entry-api-uo-getsurfacez-параметры"></a>
### Параметры

- `x` — Мировая координата X клетки текущей карты, не положение в гампе.
- `y` — Мировая координата Y клетки текущей карты.
- `worldNum` — Номер карты/фасета; используйте UO.WorldNum(). Читается только текущая загруженная карта.

<a name="entry-api-uo-getsurfacez-возвращает"></a>
### Возвращает

int — Land.AverageZ, в том числе отрицательная высота и 0. При отсутствии карты/земли либо несовпадении карты возвращается 0, поэтому это значение не отличает отсутствие данных от настоящей высоты 0. Это не bool, этаж или высота ближайшей статики.

<a name="entry-api-uo-getsurfacez-поведение"></a>
### Поведение

- Команда читает локальную карту и не запускает движение или target. Клетка за пределами размеров карты не подменяется клеткой соседнего столбца.
- Высота Z, graphic/type, цвет hue, флаги и слой экипировки имеют разный смысл. Нулевой graphic или Z=0 могут быть допустимыми данными; проверяйте форму результата.

<a name="entry-api-uo-getsurfacez-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getsurfacez-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetSurfaceZ(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getsurfacez-1-средняя-высота-под-персонажем--прямой-скрипт"></a>
#### 1. Средняя высота под персонажем — прямой скрипт

**Параметры и ход выполнения:**

- Все три параметра относятся к текущей клетке карты. z — числовая высота, не результат движения.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var z = UO.GetSurfaceZ(x, y, map);
UO.Print("Average land Z: " + Convert.ToString(z));
```

<a name="entry-api-uo-getsurfacez-2-проверить-доступность-земли-до-чтения--функция-сценария"></a>
#### 2. Проверить доступность земли до чтения — функция сценария

**Параметры и ход выполнения:**

- GetMapCell нужен, чтобы отличить отсутствующие данные от высоты 0. Между двумя вызовами карта всё равно может измениться.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    var map = UO.WorldNum();
    var cell = UO.GetMapCell(x, y, map);
    if (Truth(ArrayLength(cell) == 3))
    {
        UO.Print("Average: " + Convert.ToString(UO.GetSurfaceZ(x, y, map)));
    }
    else
    {
        UO.Print("No land data");
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getsurfacez-3-показать-изменение-средней-высоты-к-востоку--класс-сценария"></a>
#### 3. Показать изменение средней высоты к востоку — класс сценария

**Параметры и ход выполнения:**

- Разность показывает наклон земли. Этот пример ничего не перемещает и не считает маршрут.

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
        var map = UO.WorldNum();
        var a = UO.GetMapCell(x, y, map);
        var b = UO.GetMapCell(x + 1, y, map);
        if (Truth(ArrayLength(a) == 3) && Truth(ArrayLength(b) == 3))
        {
            var difference = UO.GetSurfaceZ(x + 1, y, map) - UO.GetSurfaceZ(x, y, map);
            UO.Print("Average difference: " + Convert.ToString(difference));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getsurfacez-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getsurfacez-uogetsurfacezx-y-worldnum--uogetsurfacezanyanyany"></a>
#### `UO.GetSurfaceZ(x, y, worldNum)` — `UO.GetSurfaceZ(Any,Any,Any)`

**Параметры:** `x` (Any), `y` (Any), `worldNum` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-D#helper-dd8d0b18b0a64089).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSurfaceZ`](RU-Runtime-Helpers-3#helper-3063d097ac255001): `bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getsurfacez":

                    return new InjectionValue(bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettileflags"></a>

[Українська](UO-Commands-17#entry-api-uo-gettileflags) · [Русский](RU-UO-Commands-17#entry-api-uo-gettileflags) · [English](EN-UO-Commands-13#entry-api-uo-gettileflags) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettileflags) · [Français](FR-UO-Commands-14#entry-api-uo-gettileflags) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettileflags) · [Español](ES-UO-Commands-14#entry-api-uo-gettileflags) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-gettileflags) · [日本語](JA-UO-Commands-15#entry-api-uo-gettileflags) · [한국어](KO-UO-Commands-14#entry-api-uo-gettileflags)

<a name="entry-api-uo-gettileflags-uogettileflags"></a>
## UO.GetTileFlags

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-gettileflags-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetTileFlags(object? group, object? tileId);
```

Читает битовую маску свойств graphic из записи tiledata.

<a name="entry-api-uo-gettileflags-параметры"></a>
### Параметры

- `group` — 0 — таблица земли (land); 1 — таблица статических graphic. Реализация считает любое ненулевое group второй таблицей; используйте 0 или 1.
- `tileId` — Graphic/type записи в tiledata, обычно целое 0…65535. Это не serial предмета и не индекс статики внутри клетки.

<a name="entry-api-uo-gettileflags-возвращает"></a>
### Возвращает

int — младшие 32 бита флагов tiledata. Установленный старший бит даёт отрицательное знаковое число. 0 означает отсутствие этих флагов либо недопустимый tileId; это не самостоятельный признак ошибки и не bool. Несколько свойств могут быть установлены одновременно.

<a name="entry-api-uo-gettileflags-поведение"></a>
### Поведение

- Эта команда читает справочную запись graphic; координаты мира не нужны. group=0 и group=1 выбирают разные таблицы даже при одинаковом tileId.
- Свойство читается из данных graphic, а не из текущего состояния конкретного предмета.

<a name="entry-api-uo-gettileflags-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-gettileflags-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetTileFlags(1, 0x0CCA);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettileflags-1-прочитать-свойство-известного-static-graphic--прямой-скрипт"></a>
#### 1. Прочитать свойство известного static graphic — прямой скрипт

**Параметры и ход выполнения:**

- group=1 выбирает static tiledata; tileId=0x0CCA — graphic дерева.
- value содержит результат, описанный в разделе «Возвращает»; его смысл не совпадает с serial.

```csharp
var value = UO.GetTileFlags(1, 0x0CCA);
if (Truth((Convert.ToUInt64(value) & 0x40UL) != 0))
{
    UO.Print("Impassable flag is set");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettileflags-2-прочитать-свойство-graphic-найденного-предмета--функция-сценария"></a>
#### 2. Прочитать свойство graphic найденного предмета — функция сценария

**Параметры и ход выполнения:**

- FindType возвращает serial. GetType превращает его в числовой graphic.
- group=1 используется для предметов; в tileId передаётся graphic, не item.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileFlags(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettileflags-3-прочитать-свойство-земли-под-персонажем--класс-сценария"></a>
#### 3. Прочитать свойство земли под персонажем — класс сценария

**Параметры и ход выполнения:**

- Первые два аргумента GetLandscapeTile — текущие мировые X/Y; третий — текущая карта.
- land[0] содержит graphic земли. group=0 выбирает land tiledata. Для GetTileLayer/GetTileHeight земля даёт 0.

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
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileFlags(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettileflags-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-gettileflags-uogettileflagsgroup-tileid--uogettileflagsanyany"></a>
#### `UO.GetTileFlags(group, tileId)` — `UO.GetTileFlags(Any,Any)`

**Параметры:** `group` (Any), `tileId` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetTileFlags`](RU-Runtime-Helpers-5#helper-5d7a996621ce497d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileFlags`](RU-Runtime-Helpers-E#helper-ee188dc314ab1eb5): `bridge.GetTileFlags(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(group)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetTileFlags(InjectionValue group, InjectionValue tileId)

            => new InjectionValue(unchecked((int)bridge.GetTileFlags(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettileheight"></a>

[Українська](UO-Commands-17#entry-api-uo-gettileheight) · [Русский](RU-UO-Commands-17#entry-api-uo-gettileheight) · [English](EN-UO-Commands-13#entry-api-uo-gettileheight) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettileheight) · [Français](FR-UO-Commands-14#entry-api-uo-gettileheight) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettileheight) · [Español](ES-UO-Commands-14#entry-api-uo-gettileheight) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-gettileheight) · [日本語](JA-UO-Commands-15#entry-api-uo-gettileheight) · [한국어](KO-UO-Commands-14#entry-api-uo-gettileheight)

<a name="entry-api-uo-gettileheight-uogettileheight"></a>
## UO.GetTileHeight

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-gettileheight-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetTileHeight(object? group, object? tileId);
```

Читает высоту graphic из записи tiledata.

<a name="entry-api-uo-gettileheight-параметры"></a>
### Параметры

- `group` — 0 — таблица земли (land); 1 — таблица статических graphic. Реализация считает любое ненулевое group второй таблицей; используйте 0 или 1.
- `tileId` — Graphic/type записи в tiledata, обычно целое 0…65535. Это не serial предмета и не индекс статики внутри клетки.

<a name="entry-api-uo-gettileheight-возвращает"></a>
### Возвращает

int — высота графики в единицах Z из tiledata. Это размер графики по высоте, а не мировая координата её основания Z. Для земли, отсутствующей записи или нулевой высоты возвращается 0. Высота сама по себе не доказывает проходимость.

<a name="entry-api-uo-gettileheight-поведение"></a>
### Поведение

- Эта команда читает справочную запись graphic; координаты мира не нужны. group=0 и group=1 выбирают разные таблицы даже при одинаковом tileId.
- Свойство читается из данных graphic, а не из текущего состояния конкретного предмета.

<a name="entry-api-uo-gettileheight-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-gettileheight-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetTileHeight(1, 0x0CCA);
UO.Print("GetTileHeight: " + Convert.ToString(result));
```

<a name="entry-api-uo-gettileheight-1-прочитать-свойство-известного-static-graphic--прямой-скрипт"></a>
#### 1. Прочитать свойство известного static graphic — прямой скрипт

**Параметры и ход выполнения:**

- group=1 выбирает static tiledata; tileId=0x0CCA — graphic дерева.
- value содержит результат, описанный в разделе «Возвращает»; его смысл не совпадает с serial.

```csharp
var value = UO.GetTileHeight(1, 0x0CCA);
UO.Print("Tiledata height: " + Convert.ToString(value));
```

<a name="entry-api-uo-gettileheight-2-прочитать-свойство-graphic-найденного-предмета--функция-сценария"></a>
#### 2. Прочитать свойство graphic найденного предмета — функция сценария

**Параметры и ход выполнения:**

- FindType возвращает serial. GetType превращает его в числовой graphic.
- group=1 используется для предметов; в tileId передаётся graphic, не item.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileHeight(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettileheight-3-прочитать-свойство-земли-под-персонажем--класс-сценария"></a>
#### 3. Прочитать свойство земли под персонажем — класс сценария

**Параметры и ход выполнения:**

- Первые два аргумента GetLandscapeTile — текущие мировые X/Y; третий — текущая карта.
- land[0] содержит graphic земли. group=0 выбирает land tiledata. Для GetTileLayer/GetTileHeight земля даёт 0.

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
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileHeight(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettileheight-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-gettileheight-uogettileheightgroup-tileid--uogettileheightanyany"></a>
#### `UO.GetTileHeight(group, tileId)` — `UO.GetTileHeight(Any,Any)`

**Параметры:** `group` (Any), `tileId` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetTileHeight`](RU-Runtime-Helpers-9#helper-9984bfa7393e8b91).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(group)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataProperties`](RU-Runtime-Helpers-D#helper-dd27d1460f41acd4): `bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId))`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetTileHeight(InjectionValue group, InjectionValue tileId)

        {

            int tileGroup = NumberConversions.ToInt(group);

            int[] properties = bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId)) ?? Array.Empty<int>();

            return tileGroup == 0 || properties.Length < 7 ? 0 : properties[6];

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettilelayer"></a>

[Українська](UO-Commands-17#entry-api-uo-gettilelayer) · [Русский](RU-UO-Commands-17#entry-api-uo-gettilelayer) · [English](EN-UO-Commands-13#entry-api-uo-gettilelayer) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettilelayer) · [Français](FR-UO-Commands-14#entry-api-uo-gettilelayer) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettilelayer) · [Español](ES-UO-Commands-14#entry-api-uo-gettilelayer) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettilelayer) · [日本語](JA-UO-Commands-15#entry-api-uo-gettilelayer) · [한국어](KO-UO-Commands-14#entry-api-uo-gettilelayer)

<a name="entry-api-uo-gettilelayer-uogettilelayer"></a>
## UO.GetTileLayer

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-gettilelayer-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetTileLayer(object? group, object? tileId);
```

Читает номер слоя экипировки из записи tiledata.

<a name="entry-api-uo-gettilelayer-параметры"></a>
### Параметры

- `group` — 0 — таблица земли (land); 1 — таблица статических graphic. Реализация считает любое ненулевое group второй таблицей; используйте 0 или 1.
- `tileId` — Graphic/type записи в tiledata, обычно целое 0…65535. Это не serial предмета и не индекс статики внутри клетки.

<a name="entry-api-uo-gettilelayer-возвращает"></a>
### Возвращает

int — номер слоя экипировки graphic: например 1=Rhand, 2=Lhand, 21=Backpack. Для земли, отсутствующей записи или нулевого слоя возвращается 0. Это не порядок статики в клетке, не этаж и не Z.

<a name="entry-api-uo-gettilelayer-поведение"></a>
### Поведение

- Эта команда читает справочную запись graphic; координаты мира не нужны. group=0 и group=1 выбирают разные таблицы даже при одинаковом tileId.
- Свойство читается из данных graphic, а не из текущего состояния конкретного предмета.

<a name="entry-api-uo-gettilelayer-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-gettilelayer-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetTileLayer(1, 0x0CCA);
UO.Print("GetTileLayer: " + Convert.ToString(result));
```

<a name="entry-api-uo-gettilelayer-1-прочитать-свойство-известного-static-graphic--прямой-скрипт"></a>
#### 1. Прочитать свойство известного static graphic — прямой скрипт

**Параметры и ход выполнения:**

- group=1 выбирает static tiledata; tileId=0x0CCA — graphic дерева.
- value содержит результат, описанный в разделе «Возвращает»; его смысл не совпадает с serial.

```csharp
var value = UO.GetTileLayer(1, 0x0CCA);
if (Truth(value == 1))
{
    UO.Print("Right-hand graphic");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettilelayer-2-прочитать-свойство-graphic-найденного-предмета--функция-сценария"></a>
#### 2. Прочитать свойство graphic найденного предмета — функция сценария

**Параметры и ход выполнения:**

- FindType возвращает serial. GetType превращает его в числовой graphic.
- group=1 используется для предметов; в tileId передаётся graphic, не item.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileLayer(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettilelayer-3-прочитать-свойство-земли-под-персонажем--класс-сценария"></a>
#### 3. Прочитать свойство земли под персонажем — класс сценария

**Параметры и ход выполнения:**

- Первые два аргумента GetLandscapeTile — текущие мировые X/Y; третий — текущая карта.
- land[0] содержит graphic земли. group=0 выбирает land tiledata. Для GetTileLayer/GetTileHeight земля даёт 0.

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
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileLayer(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettilelayer-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-gettilelayer-uogettilelayergroup-tileid--uogettilelayeranyany"></a>
#### `UO.GetTileLayer(group, tileId)` — `UO.GetTileLayer(Any,Any)`

**Параметры:** `group` (Any), `tileId` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetTileLayer`](RU-Runtime-Helpers-E#helper-e8ae529f01cd0d22).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(group)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataProperties`](RU-Runtime-Helpers-D#helper-dd27d1460f41acd4): `bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId))`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetTileLayer(InjectionValue group, InjectionValue tileId)

        {

            int tileGroup = NumberConversions.ToInt(group);

            int[] properties = bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId)) ?? Array.Empty<int>();

            return tileGroup == 0 || properties.Length < 2 ? 0 : properties[1];

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettilename"></a>

[Українська](UO-Commands-17#entry-api-uo-gettilename) · [Русский](RU-UO-Commands-17#entry-api-uo-gettilename) · [English](EN-UO-Commands-13#entry-api-uo-gettilename) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettilename) · [Français](FR-UO-Commands-14#entry-api-uo-gettilename) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettilename) · [Español](ES-UO-Commands-14#entry-api-uo-gettilename) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettilename) · [日本語](JA-UO-Commands-15#entry-api-uo-gettilename) · [한국어](KO-UO-Commands-14#entry-api-uo-gettilename)

<a name="entry-api-uo-gettilename-uogettilename"></a>
## UO.GetTileName

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-gettilename-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.GetTileName(object? group, object? tileId);
```

Читает название graphic из записи tiledata.

<a name="entry-api-uo-gettilename-параметры"></a>
### Параметры

- `group` — 0 — таблица земли (land); 1 — таблица статических graphic. Реализация считает любое ненулевое group второй таблицей; используйте 0 или 1.
- `tileId` — Graphic/type записи в tiledata, обычно целое 0…65535. Это не serial предмета и не индекс статики внутри клетки.

<a name="entry-api-uo-gettilename-возвращает"></a>
### Возвращает

string — название из игровых файлов tiledata. Пустая строка означает пустое имя или недопустимый tileId. Название берётся из ресурсов игры и не переводится автоматически на язык интерфейса IDE. Это не имя конкретного предмета от сервера.

<a name="entry-api-uo-gettilename-поведение"></a>
### Поведение

- Эта команда читает справочную запись graphic; координаты мира не нужны. group=0 и group=1 выбирают разные таблицы даже при одинаковом tileId.
- Свойство читается из данных graphic, а не из текущего состояния конкретного предмета.

<a name="entry-api-uo-gettilename-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-gettilename-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetTileName(1, 0x0CCA);
UO.Print("GetTileName: " + Convert.ToString(result));
```

<a name="entry-api-uo-gettilename-1-прочитать-свойство-известного-static-graphic--прямой-скрипт"></a>
#### 1. Прочитать свойство известного static graphic — прямой скрипт

**Параметры и ход выполнения:**

- group=1 выбирает static tiledata; tileId=0x0CCA — graphic дерева.
- value содержит результат, описанный в разделе «Возвращает»; его смысл не совпадает с serial.

```csharp
var value = UO.GetTileName(1, 0x0CCA);
if (Truth(value != ""))
{
    UO.Print(value);
}
else
{
    UO.Print("No tiledata name");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettilename-2-прочитать-свойство-graphic-найденного-предмета--функция-сценария"></a>
#### 2. Прочитать свойство graphic найденного предмета — функция сценария

**Параметры и ход выполнения:**

- FindType возвращает serial. GetType превращает его в числовой graphic.
- group=1 используется для предметов; в tileId передаётся graphic, не item.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileName(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettilename-3-прочитать-свойство-земли-под-персонажем--класс-сценария"></a>
#### 3. Прочитать свойство земли под персонажем — класс сценария

**Параметры и ход выполнения:**

- Первые два аргумента GetLandscapeTile — текущие мировые X/Y; третий — текущая карта.
- land[0] содержит graphic земли. group=0 выбирает land tiledata. Для GetTileLayer/GetTileHeight земля даёт 0.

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
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileName(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettilename-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-gettilename-uogettilenamegroup-tileid--uogettilenameanyany"></a>
#### `UO.GetTileName(group, tileId)` — `UO.GetTileName(Any,Any)`

**Параметры:** `group` (Any), `tileId` (Any)

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetTileName`](RU-Runtime-Helpers-6#helper-63c78b4a32419299).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataName`](RU-Runtime-Helpers-3#helper-3b3a2e4bb1083701): `bridge.GetTileDataName(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(group)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetTileName(InjectionValue group, InjectionValue tileId)

            => bridge.GetTileDataName(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettilexym"></a>

[Українська](UO-Commands-17#entry-api-uo-gettilexym) · [Русский](RU-UO-Commands-17#entry-api-uo-gettilexym) · [English](EN-UO-Commands-13#entry-api-uo-gettilexym) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettilexym) · [Français](FR-UO-Commands-14#entry-api-uo-gettilexym) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettilexym) · [Español](ES-UO-Commands-14#entry-api-uo-gettilexym) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettilexym) · [日本語](JA-UO-Commands-15#entry-api-uo-gettilexym) · [한국어](KO-UO-Commands-14#entry-api-uo-gettilexym)

<a name="entry-api-uo-gettilexym-uogettilexym"></a>
## UO.GetTileXYM

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-gettilexym-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetTileXYM(object? x, object? y, object? map, object? tileStart, object? tileEnd, object? uoPath);
```

Читает совпавшие graphic ID из цепочки объектов клетки текущей загруженной игровой карты.

<a name="entry-api-uo-gettilexym-параметры"></a>
### Параметры

- `x` — Координата X клетки, int.
- `y` — Координата Y клетки, int.
- `map` — Номер карты; должен совпадать с World.MapIndex, и World.Map должен существовать.
- `tileStart` — Нижняя включённая граница Graphic.
- `tileEnd` — Верхняя включённая граница Graphic. Обратный диапазон не переставляется и не даёт совпадений.
- `uoPath` — Параметр совместимости преобразуется в string, но текущий bridge его не использует и не загружает другую папку файлов UO.

<a name="entry-api-uo-gettilexym-возвращает"></a>
### Возвращает

Array int с плоскими четвёрками [graphic,x,y,z,graphic,x,y,z,...]. Ошибка карты даёт пустой массив и сообщение; отсутствие совпадений также даёт пустой массив.

<a name="entry-api-uo-gettilexym-поведение"></a>
### Поведение

- Идёт по World.Map.GetTile(x,y).TNext и проверяет tileStart<=Graphic<=tileEnd. Типы объектов отдельно не фильтруются: это цепочка клетки, а не только statics.
- Команда читает клиентскую загруженную геометрию. Данные с другого map/facet не загружаются. Параметр uoPath не используется для загрузки файлов; число записей равно длине массива/4.

<a name="entry-api-uo-gettilexym-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-gettilexym-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 0, 65535, "");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettilexym-1-все-графики-текущей-клетки--прямой-скрипт"></a>
#### 1. Все графики текущей клетки — прямой скрипт

**Параметры и ход выполнения:**

- Каждая запись занимает четыре int.

```csharp
var tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,"");
UO.Print(Convert.ToString(ArrayLength(tiles)/4));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-gettilexym-2-печатать-graphic-и-высоту--функция-сценария"></a>
#### 2. Печатать graphic и высоту — функция сценария

**Параметры и ход выполнения:**

- Индексы i и i+3 соответствуют graphic и z одной записи.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tiles = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 0, 65535, "");
    for (int i = (int)(0); i <= ArrayLength(tiles) - 1; i += (int)(4))
    {
        UO.Print(Convert.ToString(tiles[i]) + " " + Convert.ToString(tiles[i + 3]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-gettilexym-3-обратный-диапазон--класс-сценария"></a>
#### 3. Обратный диапазон — класс сценария

**Параметры и ход выполнения:**

- Диапазон 100..99 не содержит ни одного graphic и даёт пустой массив.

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
        var tiles = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 100, 99, "");
        UO.Print(Convert.ToString(ArrayLength(tiles)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettilexym-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-gettilexym-uogettilexymx-y-map-tilestart-tileend-uopath--uogettilexymanyanyanyanyanyany"></a>
#### `UO.GetTileXYM(x, y, map, tileStart, tileEnd, uoPath)` — `UO.GetTileXYM(Any,Any,Any,Any,Any,Any)`

**Параметры:** `x` (Any), `y` (Any), `map` (Any), `tileStart` (Any), `tileEnd` (Any), `uoPath` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetTileXYM`](RU-Runtime-Helpers-E#helper-e5ba7598b36efea2).
- [`InjectionScript.Runtime.InjectionApiUO.ToArray`](RU-Runtime-Helpers-C#helper-c195d1df47f93812): `ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileXYM`](RU-Runtime-Helpers-3#helper-3381bc5a5da7d9bf): `bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#helper-62aab63838058ca3): `uoPath.ToString()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetTileXYM(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue tileStart, InjectionValue tileEnd, InjectionValue uoPath)

            => ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettitle"></a>

[Українська](UO-Commands-17#entry-api-uo-gettitle) · [Русский](RU-UO-Commands-17#entry-api-uo-gettitle) · [English](EN-UO-Commands-13#entry-api-uo-gettitle) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettitle) · [Français](FR-UO-Commands-14#entry-api-uo-gettitle) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettitle) · [Español](ES-UO-Commands-14#entry-api-uo-gettitle) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettitle) · [日本語](JA-UO-Commands-15#entry-api-uo-gettitle) · [한국어](KO-UO-Commands-14#entry-api-uo-gettitle)

<a name="entry-api-uo-gettitle-uogettitle"></a>
## UO.GetTitle

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-gettitle-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetTitle(object? objID);
```

Читает известный клиенту титул персонажа: например, профессию или подпись после имени.

<a name="entry-api-uo-gettitle-параметры"></a>
### Параметры

- `objID` — Обязательный serial/ID объекта, не type и не cliloc. Допускается int, десятичная/hex-строка, self, backpack, lasttarget, finditem или имя AddObject. 0 означает отсутствие объекта.

<a name="entry-api-uo-gettitle-возвращает"></a>
### Возвращает

string — текст поля Title у Mobile. Пустая строка, если титул неизвестен, объект не является персонажем или ID отсутствует. Это не serial, не полное имя и не массив свойств. GetAltName использует то же поле, что GetTitle.

<a name="entry-api-uo-gettitle-поведение"></a>
### Поведение

- Сам вызов читает локальные данные, не ждёт сервер и не отправляет одиночный клик. Для запроса имени/титула используйте ClickOnObject отдельно; ответ приходит асинхронно.
- Пустая строка допустима и у существующего персонажа. Проверка Exists отвечает на другой вопрос — загружен ли объект.
- В этой реализации альтернативное имя сопоставлено полю Title персонажа.

<a name="entry-api-uo-gettitle-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-gettitle-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetTitle("self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettitle-1-титул-своего-персонажа--прямой-скрипт"></a>
#### 1. Титул своего персонажа — прямой скрипт

**Параметры и ход выполнения:**

- ObjID=self — персонаж текущего клиента.
- title содержит только титул; пустое поле не означает ошибку скрипта.

```csharp
var title = UO.GetTitle("self");
UO.Print(title);
```

<a name="entry-api-uo-gettitle-2-проверить-выбранного-персонажа--функция-сценария"></a>
#### 2. Проверить выбранного персонажа — функция сценария

**Параметры и ход выполнения:**

- ObjID=id — serial последней цели. GetName и титул читаются отдельно.
- Цель-предмет не имеет поля Title и даст пустую строку.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)))
    {
        var title = UO.GetTitle(id);
        if (Truth(title != ""))
        {
            UO.Print(UO.GetName(id) + " " + title);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettitle-3-запросить-имя-перед-чтением--класс-сценария"></a>
#### 3. Запросить имя перед чтением — класс сценария

**Параметры и ход выполнения:**

- 350 — пример паузы в миллисекундах после одиночного клика; это не параметр getter.
- Сервер может ответить позже или не передать титул. Сохраняйте обработку пустой строки.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ClickOnObject(id);
            UO.Wait(350);
            UO.Print(UO.GetTitle(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettitle-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-gettitle-uogettitleobjid--uogettitleany"></a>
#### `UO.GetTitle(objID)` — `UO.GetTitle(Any)`

**Параметры:** `objID` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-3#helper-360b98374ee0570c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTitle`](RU-Runtime-Helpers-D#helper-d7cc9f79cfb25bbc): `bridge.GetTitle(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "gettitle": return new InjectionValue(bridge.GetTitle(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettooltip"></a>

[Українська](UO-Commands-17#entry-api-uo-gettooltip) · [Русский](RU-UO-Commands-17#entry-api-uo-gettooltip) · [English](EN-UO-Commands-13#entry-api-uo-gettooltip) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettooltip) · [Français](FR-UO-Commands-14#entry-api-uo-gettooltip) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettooltip) · [Español](ES-UO-Commands-14#entry-api-uo-gettooltip) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettooltip) · [日本語](JA-UO-Commands-15#entry-api-uo-gettooltip) · [한국어](KO-UO-Commands-14#entry-api-uo-gettooltip)

<a name="entry-api-uo-gettooltip-uogettooltip"></a>
## UO.GetTooltip

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-gettooltip-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetTooltip(object? objID);
```

Читает готовый текст свойств объекта из OPL. GetTooltip и GetCliloc являются синонимами.

<a name="entry-api-uo-gettooltip-параметры"></a>
### Параметры

- `objID` — Обязательный serial/ID объекта, не type и не cliloc. Допускается int, десятичная/hex-строка, self, backpack, lasttarget, finditem или имя AddObject. 0 означает отсутствие объекта.

<a name="entry-api-uo-gettooltip-возвращает"></a>
### Возвращает

string — имя и текст свойств, разделённые переводом строки, либо только непустая часть. Пустая строка при ObjID=0 или если свойства не получены. Это готовый текст; числовые ID cliloc и параметры возвращает GetTooltipRec.

<a name="entry-api-uo-gettooltip-поведение"></a>
### Поведение

- Если запись уже есть в OPL, возвращается её текст сразу. При отсутствии записи отправляется запрос свойств и ожидается ответ до 200 мс с проверкой каждые 10 мс. Пауза не означает гарантированное получение ответа.
- Нужны доступный объект и поддержка свойств сервером. Пустой результат не является доказательством отсутствия объекта: используйте Exists отдельно.
- Текст может содержать разметку сервера. Не разбирайте числовые свойства по позиции строки; для этого используйте GetTooltipRec.

<a name="entry-api-uo-gettooltip-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-gettooltip-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetTooltip("backpack");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettooltip-1-свойства-предмета-в-рюкзаке--прямой-скрипт"></a>
#### 1. Свойства предмета в рюкзаке — прямой скрипт

**Параметры и ход выполнения:**

- FindType: золото 0x0EED, любой hue=-1, прямое содержимое backpack. ObjID=item — найденный serial.
- Результат getter — текст, а не количество золота. Для количества используйте FindCount(item).

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetTooltip(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettooltip-2-обработать-отсутствие-ответа--функция-сценария"></a>
#### 2. Обработать отсутствие ответа — функция сценария

**Параметры и ход выполнения:**

- ObjID=lasttarget должен указывать на нужный объект.
- Пустая строка обрабатывается отдельно; автоматически повторять запрос в бесконечном цикле не нужно.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.GetTooltip("lasttarget");
    if (Truth(text == ""))
    {
        UO.Print("No properties received");
    }
    else
    {
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettooltip-3-сохранить-текст-до-следующего-действия--класс-сценария"></a>
#### 3. Сохранить текст до следующего действия — класс сценария

**Параметры и ход выполнения:**

- id и saved — отдельные переменные: уникальный ID объекта и снимок его текста.
- saved не изменится автоматически, если свойства на сервере позже поменяются.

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
        var id = UO.GetSerial("lasttarget");
        var saved = UO.GetTooltip(id);
        UO.Print("Object: 0x" + Hex(id));
        UO.Print(saved);
        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettooltip-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-gettooltip-uogettooltipobjid--uogettooltipany"></a>
#### `UO.GetTooltip(objID)` — `UO.GetTooltip(Any)`

**Параметры:** `objID` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-F#helper-fcebda33d6606690).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip`](RU-Runtime-Helpers-A#helper-a6274cedb9841759): `bridge.GetTooltip(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getcliloc":

                case "gettooltip":

                    return new InjectionValue(bridge.GetTooltip(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettooltiprec"></a>

[Українська](UO-Commands-17#entry-api-uo-gettooltiprec) · [Русский](RU-UO-Commands-17#entry-api-uo-gettooltiprec) · [English](EN-UO-Commands-13#entry-api-uo-gettooltiprec) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettooltiprec) · [Français](FR-UO-Commands-14#entry-api-uo-gettooltiprec) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettooltiprec) · [Español](ES-UO-Commands-14#entry-api-uo-gettooltiprec) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettooltiprec) · [日本語](JA-UO-Commands-15#entry-api-uo-gettooltiprec) · [한국어](KO-UO-Commands-14#entry-api-uo-gettooltiprec)

<a name="entry-api-uo-gettooltiprec-uogettooltiprec"></a>
## UO.GetTooltipRec

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-gettooltiprec-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetTooltipRec(object? objID);
```

Читает структурированные свойства: cliloc ID и параметры каждой записи OPL.

<a name="entry-api-uo-gettooltiprec-параметры"></a>
### Параметры

- `objID` — Обязательный serial/ID объекта, не type и не cliloc. Допускается int, десятичная/hex-строка, self, backpack, lasttarget, finditem или имя AddObject. 0 означает отсутствие объекта.

<a name="entry-api-uo-gettooltiprec-возвращает"></a>
### Возвращает

Array<Array> — отдельный снимок строк свойств. Каждая строка равна [clilocID:int, parameters:Array<string>]. rows[i][0] — номер локализованного сообщения, rows[i][1] — массив параметров. ArrayLength(rows) — число свойств; ArrayLength(parameters) — число параметров одного свойства. Пустой массив при ObjID=0 или отсутствии полученных записей. Это не список ID предметов и не готовый текст.

<a name="entry-api-uo-gettooltiprec-поведение"></a>
### Поведение

- Запись из кэша возвращается сразу. При отсутствии OPL запрашиваются свойства с ожиданием до 120 мс; отмена процедуры прерывает ожидание. Известная пустая OPL не вызывает ожидание.
- Начальные служебные табуляции пропускаются как в ClilocLoader. Пустые внутренние параметры сохраняют позиции; #число сохраняется строкой для последующей локализации. Неизвестные параметры дают пустой массив.
- Изменение возвращённого массива не меняет кэш клиента. Для текста используйте GetTooltip/GetCliloc; для перевода одной строки — GetClilocByID(clilocID, parameters).

<a name="entry-api-uo-gettooltiprec-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-gettooltiprec-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetTooltipRec("lasttarget");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettooltiprec-1-посмотреть-номера-всех-свойств--прямой-скрипт"></a>
#### 1. Посмотреть номера всех свойств — прямой скрипт

**Параметры и ход выполнения:**

- ObjID=lasttarget — объект. rows содержит свойства, i — индекс от 0. row[0] является cliloc, а не serial.
- Цикл не выполняется для пустого массива. Каждая запись обрабатывается один раз.

```csharp
var rows = UO.GetTooltipRec("lasttarget");
var i = 0;
while (Truth(i < ArrayLength(rows)))
{
    var row = rows[i];
    UO.Print("Cliloc: " + Convert.ToString(row[0]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettooltiprec-2-перевести-каждую-запись-с-её-параметрами--функция-сценария"></a>
#### 2. Перевести каждую запись с её параметрами — функция сценария

**Параметры и ход выполнения:**

- GetClilocByID получает clilocID=row[0] и массив подстановок=row[1].
- Параметры сохраняют порядок. Не передавайте весь row вместо массива параметров.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var rows = UO.GetTooltipRec("lasttarget");
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        var text = UO.GetClilocByID(row[0], row[1]);
        UO.Print(text);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettooltiprec-3-получить-числовой-параметр-известного-свойства--класс-сценария"></a>
#### 3. Получить числовой параметр известного свойства — класс сценария

**Параметры и ход выполнения:**

- wanted — пример ID свойства; замените нужным cliloc. args[0] — первый параметр, исходно string.
- Перед Val проверяются число параметров и числовой формат. Параметр может быть текстом или ссылкой #cliloc.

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
        var rows = UO.GetTooltipRec("lasttarget");
        var wanted = 1060401;
        var i = 0;
        while (Truth(i < ArrayLength(rows)))
        {
            var row = rows[i];
            var args = row[1];
            if (Truth(row[0] == wanted) && Truth(ArrayLength(args) > 0))
            {
                if (Truth(IsNumeric(args[0])))
                {
                    UO.Print("Value: " + Convert.ToString(Val(args[0])));
                }
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettooltiprec-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-gettooltiprec-uogettooltiprecobjid--uogettooltiprecany"></a>
#### `UO.GetTooltipRec(objID)` — `UO.GetTooltipRec(Any)`

**Параметры:** `objID` (Any)

**Результат:** `dynamic` / `Array`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-4#helper-4d5a2ca7814a1250).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltipRecords`](RU-Runtime-Helpers-F#helper-f1fa2dac15e6c48d): `bridge.GetTooltipRecords(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "gettooltiprec":

                    return new InjectionValue(bridge.GetTooltipRecords(Arg(0)).Select(entry =>

                        new InjectionValue(new[]

                        {

                            new InjectionValue(entry.ClilocID),

                            new InjectionValue(entry.Parameters.Select(value => new InjectionValue(value)).ToArray())

                        })).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettradecontainer"></a>

[Українська](UO-Commands-17#entry-api-uo-gettradecontainer) · [Русский](RU-UO-Commands-17#entry-api-uo-gettradecontainer) · [English](EN-UO-Commands-13#entry-api-uo-gettradecontainer) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettradecontainer) · [Français](FR-UO-Commands-15#entry-api-uo-gettradecontainer) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettradecontainer) · [Español](ES-UO-Commands-14#entry-api-uo-gettradecontainer) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettradecontainer) · [日本語](JA-UO-Commands-15#entry-api-uo-gettradecontainer) · [한국어](KO-UO-Commands-15#entry-api-uo-gettradecontainer)

<a name="entry-api-uo-gettradecontainer-uogettradecontainer"></a>
## UO.GetTradeContainer

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-gettradecontainer-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetTradeContainer(object? tradeNum, object? num);
```

Возвращает числовой serial одного из двух контейнеров обмена.

<a name="entry-api-uo-gettradecontainer-параметры"></a>
### Параметры

- `tradeNum` — Целое число: текущий номер окна от 1 до TradeCount(). 0 и отрицательные значения недопустимы. Это не serial.
- `num` — 1 — свой контейнер, 2 — контейнер партнёра. Остальные значения возвращают 0.

<a name="entry-api-uo-gettradecontainer-возвращает"></a>
### Возвращает

int: 32 бита serial контейнера; 0 при отсутствии окна или неверном Num. Это не type. Старший бит сохраняется: проверяйте != 0, а не > 0 или == true.

<a name="entry-api-uo-gettradecontainer-поведение"></a>
### Поведение

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade нумеруют окна с 1; TradeContainer/TradeOpponent/TradeName и все формы TradeCheck — с 0. Это явная совместимость данного клиента: внешние справочники разных движков используют разные начала отсчёта.
- Чтение выполняется на игровом потоке по живым окнам текущего мира. Закрытые окна не считаются. Вызовы чтения не отправляют пакетов и не ждут ответа. Порядок UI может меняться при открытии, закрытии и переносе окна наверх; номер не является постоянным идентификатором.
- ConfirmTrade и запись своего TradeCheck отправляют пакет только при изменении согласия. Чужое согласие задаёт сервер. CancelTrade отправляет отмену один раз. 1/true — локальное состояние/обработка, а не гарантия завершения обмена. Имена и оба согласия не доказывают, что состав предметов не изменился.

<a name="entry-api-uo-gettradecontainer-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-gettradecontainer-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetTradeContainer(1, 1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettradecontainer-1-прямое-чтение-или-действие--прямой-скрипт"></a>
#### 1. Прямое чтение или действие — прямой скрипт

**Параметры и ход выполнения:**

- Вызов сделан один раз, результат сохранён в value/result. 0 — первый индекс, 1 — первый номер (см. синтаксис этой команды). HEX показывает числовой serial; Convert.ToString — число или строку.

```csharp
var value = UO.GetTradeContainer(1, 1);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-gettradecontainer-2-другой-сценарий-и-параметры--функция-сценария"></a>
#### 2. Другой сценарий и параметры — функция сценария

**Параметры и ход выполнения:**

- total — снимок числа окон; index — текущий индекс/номер. Пример перебора ничего не подтверждает. В GetTradeContainer два вызова читают свой контейнер (1) и чужой (2) первого окна (1).

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ours = UO.GetTradeContainer(1, 1);
    var theirs = UO.GetTradeContainer(1, 2);
    UO.Print(Hex(ours) + " / " + Hex(theirs));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-gettradecontainer-3-полный-помощник-со-всеми-функциями--класс-сценария"></a>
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
        var value = ReadTradeValue(1);
        UO.Print(Hex(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 1) || Truth(index >= total + 1))
        {
            return 0;
        }

        return UO.GetTradeContainer(index, 1);
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettradecontainer-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-gettradecontainer-uogettradecontainertradenum-num--uogettradecontaineranyany"></a>
#### `UO.GetTradeContainer(tradeNum, num)` — `UO.GetTradeContainer(Any,Any)`

**Параметры:** `tradeNum` (Any), `num` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-A#helper-a9168436bca9384f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeContainer`](RU-Runtime-Helpers-4#helper-4f25c3323732446c): `bridge.GetTradeContainer(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "gettradecontainer": return new InjectionValue(bridge.GetTradeContainer(Arg(0), Arg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettradeopponent"></a>

[Українська](UO-Commands-17#entry-api-uo-gettradeopponent) · [Русский](RU-UO-Commands-17#entry-api-uo-gettradeopponent) · [English](EN-UO-Commands-13#entry-api-uo-gettradeopponent) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettradeopponent) · [Français](FR-UO-Commands-15#entry-api-uo-gettradeopponent) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettradeopponent) · [Español](ES-UO-Commands-14#entry-api-uo-gettradeopponent) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettradeopponent) · [日本語](JA-UO-Commands-15#entry-api-uo-gettradeopponent) · [한국어](KO-UO-Commands-15#entry-api-uo-gettradeopponent)

<a name="entry-api-uo-gettradeopponent-uogettradeopponent"></a>
## UO.GetTradeOpponent

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-gettradeopponent-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetTradeOpponent(object? tradeNum);
```

Возвращает числовой serial персонажа-партнёра.

<a name="entry-api-uo-gettradeopponent-параметры"></a>
### Параметры

- `tradeNum` — Целое число: текущий номер окна от 1 до TradeCount(). 0 и отрицательные значения недопустимы. Это не serial.

<a name="entry-api-uo-gettradeopponent-возвращает"></a>
### Возвращает

int: serial персонажа из LocalSerial окна; 0 при отсутствии окна. Не контейнер и не bool; проверяйте != 0.

<a name="entry-api-uo-gettradeopponent-поведение"></a>
### Поведение

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade нумеруют окна с 1; TradeContainer/TradeOpponent/TradeName и все формы TradeCheck — с 0. Это явная совместимость данного клиента: внешние справочники разных движков используют разные начала отсчёта.
- Чтение выполняется на игровом потоке по живым окнам текущего мира. Закрытые окна не считаются. Вызовы чтения не отправляют пакетов и не ждут ответа. Порядок UI может меняться при открытии, закрытии и переносе окна наверх; номер не является постоянным идентификатором.
- ConfirmTrade и запись своего TradeCheck отправляют пакет только при изменении согласия. Чужое согласие задаёт сервер. CancelTrade отправляет отмену один раз. 1/true — локальное состояние/обработка, а не гарантия завершения обмена. Имена и оба согласия не доказывают, что состав предметов не изменился.

<a name="entry-api-uo-gettradeopponent-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-gettradeopponent-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetTradeOpponent(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettradeopponent-1-прямое-чтение-или-действие--прямой-скрипт"></a>
#### 1. Прямое чтение или действие — прямой скрипт

**Параметры и ход выполнения:**

- Вызов сделан один раз, результат сохранён в value/result. 0 — первый индекс, 1 — первый номер (см. синтаксис этой команды). HEX показывает числовой serial; Convert.ToString — число или строку.

```csharp
var value = UO.GetTradeOpponent(1);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-gettradeopponent-2-другой-сценарий-и-параметры--функция-сценария"></a>
#### 2. Другой сценарий и параметры — функция сценария

**Параметры и ход выполнения:**

- total — снимок числа окон; index — текущий индекс/номер. Пример перебора ничего не подтверждает. В GetTradeContainer два вызова читают свой контейнер (1) и чужой (2) первого окна (1).

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.TradeCount();
    for (int index = (int)(1); index <= total - 0; index += (int)(1))
    {
        var value = UO.GetTradeOpponent(index);
        UO.Print(Convert.ToString(index) + ": " + Hex(value));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-gettradeopponent-3-полный-помощник-со-всеми-функциями--класс-сценария"></a>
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
        var value = ReadTradeValue(1);
        UO.Print(Hex(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 1) || Truth(index >= total + 1))
        {
            return 0;
        }

        return UO.GetTradeOpponent(index);
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettradeopponent-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-gettradeopponent-uogettradeopponenttradenum--uogettradeopponentany"></a>
#### `UO.GetTradeOpponent(tradeNum)` — `UO.GetTradeOpponent(Any)`

**Параметры:** `tradeNum` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-F#helper-fef7d3a8ed043652).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponent`](RU-Runtime-Helpers-0#helper-0a6d6b7119f461ab): `bridge.GetTradeOpponent(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "gettradeopponent": return new InjectionValue(bridge.GetTradeOpponent(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettradeopponentname"></a>

[Українська](UO-Commands-17#entry-api-uo-gettradeopponentname) · [Русский](RU-UO-Commands-17#entry-api-uo-gettradeopponentname) · [English](EN-UO-Commands-13#entry-api-uo-gettradeopponentname) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettradeopponentname) · [Français](FR-UO-Commands-15#entry-api-uo-gettradeopponentname) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettradeopponentname) · [Español](ES-UO-Commands-14#entry-api-uo-gettradeopponentname) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettradeopponentname) · [日本語](JA-UO-Commands-15#entry-api-uo-gettradeopponentname) · [한국어](KO-UO-Commands-15#entry-api-uo-gettradeopponentname)

<a name="entry-api-uo-gettradeopponentname-uogettradeopponentname"></a>
## UO.GetTradeOpponentName

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-gettradeopponentname-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetTradeOpponentName(object? tradeNum);
```

Возвращает имя партнёра, полученное вместе с окном обмена.

<a name="entry-api-uo-gettradeopponentname-параметры"></a>
### Параметры

- `tradeNum` — Целое число: текущий номер окна от 1 до TradeCount(). 0 и отрицательные значения недопустимы. Это не serial.

<a name="entry-api-uo-gettradeopponentname-возвращает"></a>
### Возвращает

string: имя из пакета открытия обмена; пустая строка при отсутствии окна или имени. Не запрашивает имя заново.

<a name="entry-api-uo-gettradeopponentname-поведение"></a>
### Поведение

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade нумеруют окна с 1; TradeContainer/TradeOpponent/TradeName и все формы TradeCheck — с 0. Это явная совместимость данного клиента: внешние справочники разных движков используют разные начала отсчёта.
- Чтение выполняется на игровом потоке по живым окнам текущего мира. Закрытые окна не считаются. Вызовы чтения не отправляют пакетов и не ждут ответа. Порядок UI может меняться при открытии, закрытии и переносе окна наверх; номер не является постоянным идентификатором.
- ConfirmTrade и запись своего TradeCheck отправляют пакет только при изменении согласия. Чужое согласие задаёт сервер. CancelTrade отправляет отмену один раз. 1/true — локальное состояние/обработка, а не гарантия завершения обмена. Имена и оба согласия не доказывают, что состав предметов не изменился.

<a name="entry-api-uo-gettradeopponentname-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-gettradeopponentname-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetTradeOpponentName(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettradeopponentname-1-прямое-чтение-или-действие--прямой-скрипт"></a>
#### 1. Прямое чтение или действие — прямой скрипт

**Параметры и ход выполнения:**

- Вызов сделан один раз, результат сохранён в value/result. 0 — первый индекс, 1 — первый номер (см. синтаксис этой команды). HEX показывает числовой serial; Convert.ToString — число или строку.

```csharp
var value = UO.GetTradeOpponentName(1);
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-gettradeopponentname-2-другой-сценарий-и-параметры--функция-сценария"></a>
#### 2. Другой сценарий и параметры — функция сценария

**Параметры и ход выполнения:**

- total — снимок числа окон; index — текущий индекс/номер. Пример перебора ничего не подтверждает. В GetTradeContainer два вызова читают свой контейнер (1) и чужой (2) первого окна (1).

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.TradeCount();
    for (int index = (int)(1); index <= total - 0; index += (int)(1))
    {
        var value = UO.GetTradeOpponentName(index);
        UO.Print(Convert.ToString(index) + ": " + Convert.ToString(value));
    }

    return null;
}
```

<a name="entry-api-uo-gettradeopponentname-3-полный-помощник-со-всеми-функциями--класс-сценария"></a>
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
        var value = ReadTradeValue(1);
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 1) || Truth(index >= total + 1))
        {
            return "";
        }

        return UO.GetTradeOpponentName(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettradeopponentname-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-gettradeopponentname-uogettradeopponentnametradenum--uogettradeopponentnameany"></a>
#### `UO.GetTradeOpponentName(tradeNum)` — `UO.GetTradeOpponentName(Any)`

**Параметры:** `tradeNum` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-A#helper-a422fc033dd56d44).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponentName`](RU-Runtime-Helpers-7#helper-7448292fe0f6224a): `bridge.GetTradeOpponentName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "gettradeopponentname": return new InjectionValue(bridge.GetTradeOpponentName(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettype"></a>

[Українська](UO-Commands-17#entry-api-uo-gettype) · [Русский](RU-UO-Commands-17#entry-api-uo-gettype) · [English](EN-UO-Commands-13#entry-api-uo-gettype) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettype) · [Français](FR-UO-Commands-15#entry-api-uo-gettype) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettype) · [Español](ES-UO-Commands-14#entry-api-uo-gettype) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettype) · [日本語](JA-UO-Commands-15#entry-api-uo-gettype) · [한국어](KO-UO-Commands-15#entry-api-uo-gettype)

<a name="entry-api-uo-gettype-uogettype"></a>
## UO.GetType

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-gettype-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetType(object? objID);
```

Читает числовой graphic предмета или body персонажа.

<a name="entry-api-uo-gettype-параметры"></a>
### Параметры

<a name="entry-api-uo-gettype-возвращает"></a>
### Возвращает

int — graphic/type предмета либо body персонажа, например 0x0EED (3821) для золота. Значение 0 возвращается, если объект не найден. GetType не возвращает serial или текст "0x…"; строковую форму даёт GetGraphic.

<a name="entry-api-uo-gettype-поведение"></a>
### Поведение

- Команда читает локальные данные клиента. Она не посылает target и не меняет объект на сервере.
- Число 0 может быть допустимым значением данных. Отсутствие объекта проверяйте Exists(serial), а не только значением его свойства.

<a name="entry-api-uo-gettype-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-gettype-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetType("lastobject");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettype-1-сравнить-числовой-type-с-константой--прямой-скрипт"></a>
#### 1. Сравнить числовой type с константой — прямой скрипт

**Параметры и ход выполнения:**

- ObjID="lastobject" — алиас конкретного объекта.
- 0x0EED является числом graphic; сравнение не ищет объект с таким serial.

```csharp
var graphic = UO.GetType("lastobject");
if (Truth(graphic == 0x0EED))
{
    UO.Print("Gold graphic");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettype-2-получить-type-собственного-рюкзака--функция-сценария"></a>
#### 2. Получить type собственного рюкзака — функция сценария

**Параметры и ход выполнения:**

- ObjID="backpack" — текущий рюкзак.
- Convert.ToString форматирует возвращённое число для вывода.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var graphic = UO.GetType("backpack");
    UO.Print("Backpack type: " + Convert.ToString(graphic));
    return null;
}
```

<a name="entry-api-uo-gettype-3-проверить-существование-объекта-до-чтения-type--класс-сценария"></a>
#### 3. Проверить существование объекта до чтения type — класс сценария

**Параметры и ход выполнения:**

- Пустая строка FindType проверяется до Exists.
- Exists возвращает логическое 1/0; GetType возвращает номер graphic.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            if (Truth(UO.Exists(item)))
            {
                UO.Print("Type: " + Convert.ToString(UO.GetType(item)));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettype-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-gettype-uogettypeobjid--uogettypeany"></a>
#### `UO.GetType(objID)` — `UO.GetType(Any)`

**Параметры:** `objID` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-5#helper-5515e7422f2a4933).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](RU-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "gettype": return new InjectionValue(bridge.GetGraphics(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getusercodepage"></a>

[Українська](UO-Commands-17#entry-api-uo-getusercodepage) · [Русский](RU-UO-Commands-17#entry-api-uo-getusercodepage) · [English](EN-UO-Commands-13#entry-api-uo-getusercodepage) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getusercodepage) · [Français](FR-UO-Commands-15#entry-api-uo-getusercodepage) · [Italiano](IT-UO-Commands-14#entry-api-uo-getusercodepage) · [Español](ES-UO-Commands-14#entry-api-uo-getusercodepage) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getusercodepage) · [日本語](JA-UO-Commands-15#entry-api-uo-getusercodepage) · [한국어](KO-UO-Commands-15#entry-api-uo-getusercodepage)

<a name="entry-api-uo-getusercodepage-uogetusercodepage"></a>
## UO.GetUserCodepage

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getusercodepage-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetUserCodepage();
```

Возвращает Encoding.Default.CodePage без чтения настроек профиля.

<a name="entry-api-uo-getusercodepage-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-getusercodepage-возвращает"></a>
### Возвращает

int — Encoding.Default.CodePage текущего процесса. Это кодировка .NET, а не выбранная кодировка речи UO.

<a name="entry-api-uo-getusercodepage-поведение"></a>
### Поведение

- Возвращает Encoding.Default.CodePage без чтения настроек профиля. Значение зависит от среды .NET; его нельзя считать гарантированно Windows ANSI.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

<a name="entry-api-uo-getusercodepage-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getusercodepage-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetUserCodepage();
UO.Print("GetUserCodepage: " + Convert.ToString(result));
```

<a name="entry-api-uo-getusercodepage-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Возвращает Encoding.Default.CodePage без чтения настроек профиля.

```csharp
UO.Print(UO.GetUserCodepage());
```

<a name="entry-api-uo-getusercodepage-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Возвращает Encoding.Default.CodePage без чтения настроек профиля. Значение зависит от среды .NET; его нельзя считать гарантированно Windows ANSI.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var codepage = UO.GetUserCodepage();
    if (Truth(codepage == 65001))
    {
        UO.Print("UTF-8");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getusercodepage-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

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
        var before = UO.GetUserCodepage();
        UO.Wait(500);
        var after = UO.GetUserCodepage();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getusercodepage-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getusercodepage-uogetusercodepage--uogetusercodepage"></a>
#### `UO.GetUserCodepage()` — `UO.GetUserCodepage()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetUserCodepage`](RU-Runtime-Helpers-5#helper-5ad8f0934b2d1581).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetUserCodepage() => Encoding.Default.CodePage;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getuserstatic"></a>

[Українська](UO-Commands-17#entry-api-uo-getuserstatic) · [Русский](RU-UO-Commands-17#entry-api-uo-getuserstatic) · [English](EN-UO-Commands-13#entry-api-uo-getuserstatic) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getuserstatic) · [Français](FR-UO-Commands-15#entry-api-uo-getuserstatic) · [Italiano](IT-UO-Commands-14#entry-api-uo-getuserstatic) · [Español](ES-UO-Commands-14#entry-api-uo-getuserstatic) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getuserstatic) · [日本語](JA-UO-Commands-15#entry-api-uo-getuserstatic) · [한국어](KO-UO-Commands-15#entry-api-uo-getuserstatic)

<a name="entry-api-uo-getuserstatic-uogetuserstatic"></a>
## UO.GetUserStatic

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getuserstatic-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.GetUserStatic(object? id);
```

Читает сохранённую пользовательскую static-запись.

<a name="entry-api-uo-getuserstatic-параметры"></a>
### Параметры

- `id` — int ID, полученный AddUserStatic; не graphic/type и не serial мира.

<a name="entry-api-uo-getuserstatic-возвращает"></a>
### Возвращает

string — сохранённая сериализованная запись; неизвестный ID даёт пустую строку.

<a name="entry-api-uo-getuserstatic-поведение"></a>
### Поведение

- state.UserStatics.TryGetValue возвращает строку без её разбора. Геометрическая запись — "graphic|x|y|z|hue|map"; старые текстовые записи могут быть другим текстом.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.
- Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область. Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

<a name="entry-api-uo-getuserstatic-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getuserstatic-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetUserStatic(1);
UO.Print("GetUserStatic: " + Convert.ToString(result));
```

<a name="entry-api-uo-getuserstatic-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Читает сохранённую пользовательскую static-запись.

```csharp
UO.Print(UO.GetUserStatic(1));
```

<a name="entry-api-uo-getuserstatic-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- state.UserStatics.TryGetValue возвращает строку без её разбора. Геометрическая запись — "graphic|x|y|z|hue|map"; старые текстовые записи могут быть другим текстом.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.GetUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getuserstatic-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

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
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            UO.Print(UO.GetUserStatic(records[0][0]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getuserstatic-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getuserstatic-uogetuserstaticid--uogetuserstaticany"></a>
#### `UO.GetUserStatic(id)` — `UO.GetUserStatic(Any)`

**Параметры:** `id` (Any)

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetUserStatic`](RU-Runtime-Helpers-6#helper-6ca2648abc52b697).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetUserStatic(InjectionValue id)

            => state.UserStatics.TryGetValue(NumberConversions.ToInt(id), out string value) ? value : string.Empty;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getuserstatics"></a>

[Українська](UO-Commands-17#entry-api-uo-getuserstatics) · [Русский](RU-UO-Commands-17#entry-api-uo-getuserstatics) · [English](EN-UO-Commands-13#entry-api-uo-getuserstatics) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getuserstatics) · [Français](FR-UO-Commands-15#entry-api-uo-getuserstatics) · [Italiano](IT-UO-Commands-14#entry-api-uo-getuserstatics) · [Español](ES-UO-Commands-14#entry-api-uo-getuserstatics) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getuserstatics) · [日本語](JA-UO-Commands-16#entry-api-uo-getuserstatics) · [한국어](KO-UO-Commands-15#entry-api-uo-getuserstatics)

<a name="entry-api-uo-getuserstatics-uogetuserstatics"></a>
## UO.GetUserStatics

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getuserstatics-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetUserStatics();
```

Читает state.UserStatics.

<a name="entry-api-uo-getuserstatics-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-getuserstatics-возвращает"></a>
### Возвращает

Array строк [id, serializedText], отсортированных по id. Каждый id — int, serializedText — string; пустой словарь даёт пустой массив.

<a name="entry-api-uo-getuserstatics-поведение"></a>
### Поведение

- Читает state.UserStatics. Геометрическая запись хранится как "graphic|x|y|z|hue|map"; старые текстовые записи AddUserStatic могут иметь другой формат. Это локальные пользовательские записи, не все статики карты.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.
- Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область. Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

<a name="entry-api-uo-getuserstatics-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getuserstatics-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetUserStatics();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getuserstatics-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Читает state.UserStatics.

```csharp
var records = UO.GetUserStatics();
UO.Print(UO.GetArrayLength(records));
```

<a name="entry-api-uo-getuserstatics-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Читает state.UserStatics. Геометрическая запись хранится как "graphic|x|y|z|hue|map"; старые текстовые записи AddUserStatic могут иметь другой формат. Это локальные пользовательские записи, не все статики карты.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var records = UO.GetUserStatics();
    if (Truth(UO.GetArrayLength(records) > 0))
    {
        UO.Print(records[0][0]);
        UO.Print(records[0][1]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getuserstatics-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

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
        var before = UO.GetUserStatics();
        UO.Wait(500);
        var after = UO.GetUserStatics();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getuserstatics-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getuserstatics-uogetuserstatics--uogetuserstatics"></a>
#### `UO.GetUserStatics()` — `UO.GetUserStatics()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetUserStatics`](RU-Runtime-Helpers-A#helper-a0bf85e9c2a4a7d5).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetUserStatics()

            => new InjectionValue(state.UserStatics.OrderBy(pair => pair.Key)

                .Select(pair => new InjectionValue(new[] { new InjectionValue(pair.Key), new InjectionValue(pair.Value) }))

                .ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getwalkmounttimer"></a>

<a name="entry-api-uo-getwalkmounttimer-uogetwalkmounttimer"></a>
## UO.GetWalkMountTimer

[Українська](UO-Topic-movement#uo-getwalkmounttimer) · [Русский](RU-UO-Topic-movement#uo-getwalkmounttimer) · [English](EN-UO-Topic-movement#uo-getwalkmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getwalkmounttimer) · [Français](FR-UO-Topic-movement#uo-getwalkmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getwalkmounttimer) · [Español](ES-UO-Topic-movement#uo-getwalkmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getwalkmounttimer) · [日本語](JA-UO-Topic-movement#uo-getwalkmounttimer) · [한국어](KO-UO-Topic-movement#uo-getwalkmounttimer)

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-c-сигнатуры"></a>
<a name="entry-api-uo-getwalkmounttimer-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetWalkMountTimer();
```

Показывает настроенный интервал одного шага ходьбы верхом в миллисекундах. Полезна для проверки режима, оценки времени и сохранения настройки перед временным замедлением.

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-параметры"></a>
<a name="entry-api-uo-getwalkmounttimer-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-возвращает"></a>
<a name="entry-api-uo-getwalkmounttimer-возвращает"></a>
### Возвращает

int от 200 до 2000 включительно — настроенный интервал в миллисекундах. По умолчанию 200. Это число времени, не true/false, не ID и не количество пройденных клеток.

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-поведение"></a>
<a name="entry-api-uo-getwalkmounttimer-поведение"></a>
### Поведение

- Настройка относится к режиму ходьбы верхом. Стандартное и минимально разрешённое значение — 200 мс; верхняя граница — 2000 мс. Остальные три режима имеют отдельные настройки.
- Это локальный интервал движения персонажа, а не ping, FPS, тайм-аут поиска пути или измеренная длительность серверного шага. Увеличение числа замедляет движение; уменьшение ниже стандартного интервала не ускоряет отправку пакетов.
- Команда сама не начинает движение, не садится на ездовое животное и не меняет режим ходьбы/бега. Режим выбирается при движении; заданный сервером режим скорости и полёт также учитываются клиентом.
- Настройка общая для движения этого клиента: её могут использовать ручное управление, маршрут карты и другие скрипты. Временно меняя её, сохраните прежнее значение и восстановите после операции; не меняйте один режим одновременно из нескольких процедур.
- Поворот и отклонённый шаг отличаются от обычного перемещения. Серверное подтверждение, задержки связи и препятствия могут увеличить фактическое время. Клиент не отправляет серию ускоренных шагов, чтобы догнать пропущенные кадры.
- Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область. Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-самостоятельные-c-скрипты"></a>
<a name="entry-api-uo-getwalkmounttimer-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-простой-пример"></a>
<a name="entry-api-uo-getwalkmounttimer-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetWalkMountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-1-проверить-текущий-интервал--прямой-скрипт"></a>
<a name="entry-api-uo-getwalkmounttimer-1-проверить-текущий-интервал--прямой-скрипт"></a>
#### 1. Проверить текущий интервал — прямой скрипт

**Параметры и ход выполнения:**

- UO.GetWalkMountTimer() вызывается без аргументов. delayMs — интервал именно ходьбы верхом; другие режимы здесь не измеряются.

```csharp
var delayMs = UO.GetWalkMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-2-оценить-вклад-задержек-в-короткий-маршрут--функция-сценария"></a>
<a name="entry-api-uo-getwalkmounttimer-2-оценить-вклад-задержек-в-короткий-маршрут--функция-сценария"></a>
#### 2. Оценить вклад задержек в короткий маршрут — функция сценария

**Параметры и ход выполнения:**

- steps=5 — число шагов для оценки, а не параметр команды. Умножение даёт только вклад настроенных задержек; это не обещание времени прибытия и не тайм-аут маршрута.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var steps = 5;
    var delayMs = UO.GetWalkMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-3-убрать-ранее-добавленное-замедление--класс-сценария"></a>
<a name="entry-api-uo-getwalkmounttimer-3-убрать-ранее-добавленное-замедление--класс-сценария"></a>
#### 3. Убрать ранее добавленное замедление — класс сценария

**Параметры и ход выполнения:**

- previous сравнивается с 200 мс. Устанавливается стандартный интервал, остальные три режима сохраняются. Персонаж никуда не движется от самого вызова.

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-реализация-команды"></a>
<a name="entry-api-uo-getwalkmounttimer-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-uogetwalkmounttimer--uogetwalkmounttimer"></a>
<a name="entry-api-uo-getwalkmounttimer-uogetwalkmounttimer--uogetwalkmounttimer"></a>
#### `UO.GetWalkMountTimer()` — `UO.GetWalkMountTimer()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-9#helper-94b3a30973f11448).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getwalkmounttimer": return new InjectionValue(state.WalkMountTimer);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkunmounttimer"></a>


<a name="entry-api-uo-getwalkunmounttimer"></a>

<a name="entry-api-uo-getwalkunmounttimer-uogetwalkunmounttimer"></a>
## UO.GetWalkUnmountTimer

[Українська](UO-Topic-movement#uo-getwalkunmounttimer) · [Русский](RU-UO-Topic-movement#uo-getwalkunmounttimer) · [English](EN-UO-Topic-movement#uo-getwalkunmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getwalkunmounttimer) · [Français](FR-UO-Topic-movement#uo-getwalkunmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getwalkunmounttimer) · [Español](ES-UO-Topic-movement#uo-getwalkunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getwalkunmounttimer) · [日本語](JA-UO-Topic-movement#uo-getwalkunmounttimer) · [한국어](KO-UO-Topic-movement#uo-getwalkunmounttimer)

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-c-сигнатуры"></a>
<a name="entry-api-uo-getwalkunmounttimer-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetWalkUnmountTimer();
```

Показывает настроенный интервал одного шага ходьбы пешком в миллисекундах. Полезна для проверки режима, оценки времени и сохранения настройки перед временным замедлением.

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-параметры"></a>
<a name="entry-api-uo-getwalkunmounttimer-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-возвращает"></a>
<a name="entry-api-uo-getwalkunmounttimer-возвращает"></a>
### Возвращает

int от 400 до 2000 включительно — настроенный интервал в миллисекундах. По умолчанию 400. Это число времени, не true/false, не ID и не количество пройденных клеток.

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-поведение"></a>
<a name="entry-api-uo-getwalkunmounttimer-поведение"></a>
### Поведение

- Настройка относится к режиму ходьбы пешком. Стандартное и минимально разрешённое значение — 400 мс; верхняя граница — 2000 мс. Остальные три режима имеют отдельные настройки.
- Это локальный интервал движения персонажа, а не ping, FPS, тайм-аут поиска пути или измеренная длительность серверного шага. Увеличение числа замедляет движение; уменьшение ниже стандартного интервала не ускоряет отправку пакетов.
- Команда сама не начинает движение, не садится на ездовое животное и не меняет режим ходьбы/бега. Режим выбирается при движении; заданный сервером режим скорости и полёт также учитываются клиентом.
- Настройка общая для движения этого клиента: её могут использовать ручное управление, маршрут карты и другие скрипты. Временно меняя её, сохраните прежнее значение и восстановите после операции; не меняйте один режим одновременно из нескольких процедур.
- Поворот и отклонённый шаг отличаются от обычного перемещения. Серверное подтверждение, задержки связи и препятствия могут увеличить фактическое время. Клиент не отправляет серию ускоренных шагов, чтобы догнать пропущенные кадры.
- Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область. Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-самостоятельные-c-скрипты"></a>
<a name="entry-api-uo-getwalkunmounttimer-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-простой-пример"></a>
<a name="entry-api-uo-getwalkunmounttimer-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetWalkUnmountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-1-проверить-текущий-интервал--прямой-скрипт"></a>
<a name="entry-api-uo-getwalkunmounttimer-1-проверить-текущий-интервал--прямой-скрипт"></a>
#### 1. Проверить текущий интервал — прямой скрипт

**Параметры и ход выполнения:**

- UO.GetWalkUnmountTimer() вызывается без аргументов. delayMs — интервал именно ходьбы пешком; другие режимы здесь не измеряются.

```csharp
var delayMs = UO.GetWalkUnmountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-2-оценить-вклад-задержек-в-короткий-маршрут--функция-сценария"></a>
<a name="entry-api-uo-getwalkunmounttimer-2-оценить-вклад-задержек-в-короткий-маршрут--функция-сценария"></a>
#### 2. Оценить вклад задержек в короткий маршрут — функция сценария

**Параметры и ход выполнения:**

- steps=5 — число шагов для оценки, а не параметр команды. Умножение даёт только вклад настроенных задержек; это не обещание времени прибытия и не тайм-аут маршрута.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var steps = 5;
    var delayMs = UO.GetWalkUnmountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-3-убрать-ранее-добавленное-замедление--класс-сценария"></a>
<a name="entry-api-uo-getwalkunmounttimer-3-убрать-ранее-добавленное-замедление--класс-сценария"></a>
#### 3. Убрать ранее добавленное замедление — класс сценария

**Параметры и ход выполнения:**

- previous сравнивается с 400 мс. Устанавливается стандартный интервал, остальные три режима сохраняются. Персонаж никуда не движется от самого вызова.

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-реализация-команды"></a>
<a name="entry-api-uo-getwalkunmounttimer-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-uogetwalkunmounttimer--uogetwalkunmounttimer"></a>
<a name="entry-api-uo-getwalkunmounttimer-uogetwalkunmounttimer--uogetwalkunmounttimer"></a>
#### `UO.GetWalkUnmountTimer()` — `UO.GetWalkUnmountTimer()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-8#helper-8a6f53c3b388b9ba).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getwalkunmounttimer": return new InjectionValue(state.WalkUnmountTimer);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-getwalkunmounttimer-uo-ismoving"></a>


<a name="entry-api-uo-getweaponabilities"></a>

[Українська](UO-Commands-17#entry-api-uo-getweaponabilities) · [Русский](RU-UO-Commands-17#entry-api-uo-getweaponabilities) · [English](EN-UO-Commands-13#entry-api-uo-getweaponabilities) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getweaponabilities) · [Français](FR-UO-Commands-15#entry-api-uo-getweaponabilities) · [Italiano](IT-UO-Commands-14#entry-api-uo-getweaponabilities) · [Español](ES-UO-Commands-14#entry-api-uo-getweaponabilities) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getweaponabilities) · [日本語](JA-UO-Commands-16#entry-api-uo-getweaponabilities) · [한국어](KO-UO-Commands-15#entry-api-uo-getweaponabilities)

<a name="entry-api-uo-getweaponabilities-uogetweaponabilities"></a>
## UO.GetWeaponAbilities

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getweaponabilities-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetWeaponAbilities();
```

Bridge читает Player.Abilities, применяет ((byte)value & 0x7F), сохраняет положительные ID в исходном порядке.

<a name="entry-api-uo-getweaponabilities-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-getweaponabilities-возвращает"></a>
### Возвращает

Array положительных int ID способностей текущего оружия. Старший флаг 0x80 снят; нулевые значения исключены. Без Player — пустой массив.

<a name="entry-api-uo-getweaponabilities-поведение"></a>
### Поведение

- Bridge читает Player.Abilities, применяет ((byte)value & 0x7F), сохраняет положительные ID в исходном порядке. Возвращает доступные ID, а не факт активного режима и не имена.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

<a name="entry-api-uo-getweaponabilities-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getweaponabilities-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetWeaponAbilities();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getweaponabilities-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Bridge читает Player.Abilities, применяет ((byte)value & 0x7F), сохраняет положительные ID в исходном порядке.

```csharp
var abilities = UO.GetWeaponAbilities();
UO.Print(UO.GetArrayLength(abilities));
```

<a name="entry-api-uo-getweaponabilities-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Bridge читает Player.Abilities, применяет ((byte)value & 0x7F), сохраняет положительные ID в исходном порядке. Возвращает доступные ID, а не факт активного режима и не имена.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var abilities = UO.GetWeaponAbilities();
    if (Truth(UO.GetArrayLength(abilities) > 0))
    {
        UO.Print(UO.GetAbilityName(abilities[0]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getweaponabilities-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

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
        var before = UO.GetWeaponAbilities();
        UO.Wait(500);
        var after = UO.GetWeaponAbilities();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getweaponabilities-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getweaponabilities-uogetweaponabilities--uogetweaponabilities"></a>
#### `UO.GetWeaponAbilities()` — `UO.GetWeaponAbilities()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetWeaponAbilities`](RU-Runtime-Helpers-A#helper-a8c34f17abe1edec).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWeaponAbilities`](RU-Runtime-Helpers-F#helper-f5a53279216a0ff4): `bridge.GetWeaponAbilities()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetWeaponAbilities() => new InjectionValue(

            (bridge.GetWeaponAbilities() ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getweight"></a>

[Українська](UO-Commands-17#entry-api-uo-getweight) · [Русский](RU-UO-Commands-17#entry-api-uo-getweight) · [English](EN-UO-Commands-13#entry-api-uo-getweight) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getweight) · [Français](FR-UO-Commands-15#entry-api-uo-getweight) · [Italiano](IT-UO-Commands-14#entry-api-uo-getweight) · [Español](ES-UO-Commands-14#entry-api-uo-getweight) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getweight) · [日本語](JA-UO-Commands-16#entry-api-uo-getweight) · [한국어](KO-UO-Commands-15#entry-api-uo-getweight)

<a name="entry-api-uo-getweight-uogetweight"></a>
## UO.GetWeight

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getweight-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetWeight();
```

Читает счётчик статуса своего персонажа: текущий вес в stones.

<a name="entry-api-uo-getweight-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-getweight-возвращает"></a>
### Возвращает

int — текущий вес в stones, 0..65535 в модели клиента. 0 может быть реальным значением, отсутствием данных либо отсутствующим/уничтоженным Player. Это количество, не bool, ID или type: 1 означает одну единицу, а не успех. Команда не перебирает объекты и не возвращает массив.

<a name="entry-api-uo-getweight-поведение"></a>
### Поведение

- Команда не принимает аргументов. Используйте точные сигнатуры выше.
- Чтение в игровом потоке берёт Player.Weight, если текущий Player существует и не уничтожен; иначе 0. Экипировка не перебирается, бонусы не пересчитываются, статус не запрашивается, ожидания обновления нет. Присутствующий призрак не равен уничтоженному Player.
- Weight читает общий вес, сообщённый сервером, в stones. Какие веса тела, экипировки и вложенных сумок входят в сумму, определяют правила шарда. Команда не обходит контейнеры, не суммирует веса предметов и не обновляет закрытые сумки. Это не свойство Weight отдельного предмета и не число items.
- CharacterStatus проверяет обязательное тело до обновления. Weight есть в собственном расширенном статусе, слоты — с type 3, Luck — с type 4, серверный WeightMax — с type 5. Компактный/старый пакет без необязательного счётчика оставляет его предыдущий кэш. Новый Player начинает с нулей; вызов не доказывает получение свежего статуса.
- Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды. C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.

<a name="entry-api-uo-getweight-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getweight-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetWeight();
UO.Print("GetWeight: " + Convert.ToString(result));
```

<a name="entry-api-uo-getweight-1-вывести-сохранённый-счётчик--прямой-скрипт"></a>
#### 1. Вывести сохранённый счётчик — прямой скрипт

**Параметры и ход выполнения:**

- value хранит один вызов без аргументов для собственного персонажа; Convert.ToString форматирует число для журнала, не меняя его смысл.

```csharp
var value = UO.GetWeight();
UO.Print("Weight: " + Convert.ToString(value));
```

<a name="entry-api-uo-getweight-2-наблюдать-изменение--функция-сценария"></a>
#### 2. Наблюдать изменение — функция сценария

**Параметры и ход выполнения:**

- UO.Wait(500) разделяет before и after на 500 миллисекунд. difference может быть положительной, нулевой или отрицательной; промежуточные обновления и смена персонажа могут быть пропущены. Пауза относится к примеру.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetWeight();
    await Delay(500);
    var after = UO.GetWeight();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getweight-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- CanCarry(extra) получает дополнительный вес в stones; 10 — пример, не число стопок. Отвергает отрицательный extra, отсутствие Player или maximum <= 0, читает текущий вес и предел, затем возвращает bool: true либо false по extra <= maximum - current. Вычитание избегает переполнения current + extra. При перегрузе результат false даже для extra=0. Это локальная оценка, не разрешение сервера; чтения не атомарны, а нулевой вес может быть неизвестным.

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
        if (Truth(Truth(CanCarry(10)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic CanCarry(dynamic extra)
    {
        if (Truth(extra < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.GetWeight();
        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extra <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getweight-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getweight-uogetweight--uogetweight"></a>
#### `UO.GetWeight()` — `UO.GetWeight()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Weight`](RU-Runtime-Helpers-C#helper-c7580d9a1421cf06).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Weight`](RU-Runtime-Helpers-B#helper-ba8d744b2c98ef05): `bridge.Weight`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Weight() => bridge.Weight;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


