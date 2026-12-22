# Команди UO 13

<a name="entry-api-uo-getlandtileat"></a>

[Українська](UO-Commands-13#entry-api-uo-getlandtileat) · [Русский](RU-UO-Commands-13#entry-api-uo-getlandtileat) · [English](EN-UO-Commands-10#entry-api-uo-getlandtileat) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getlandtileat) · [Français](FR-UO-Commands-11#entry-api-uo-getlandtileat) · [Italiano](IT-UO-Commands-10#entry-api-uo-getlandtileat) · [Español](ES-UO-Commands-10#entry-api-uo-getlandtileat) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getlandtileat) · [日本語](JA-UO-Commands-11#entry-api-uo-getlandtileat) · [한국어](KO-UO-Commands-11#entry-api-uo-getlandtileat)

<a name="entry-api-uo-getlandtileat-uogetlandtileat"></a>
## UO.GetLandTileAt

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getlandtileat-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetLandTileAt(object? x, object? y);
dynamic UO.GetLandTileAt(object? x, object? y, object? map);
```

Повертає розширений запис землі обраної клітини.

<a name="entry-api-uo-getlandtileat-параметри"></a>
### Параметри

- `x` - X клітини поточної завантаженої карти; світова координата, не позиція всередині гампа.
- `y` - Y клітини поточної завантаженої карти; світова координата, не позиція всередині гампа.
- `map` — Номер картки. Якщо цей аргумент відсутній у вибраній формі, використовується поточна карта. Справжній клієнт читає лише плитки з поточної завантаженої карти.

<a name="entry-api-uo-getlandtileat-повернене-значення"></a>
### Повернене значення

Array з 11 полів одного запису; індекси починаються з 0:

- `[0] kind` — string: "земля", "статичний" або "object".
- `[1] serial` - int: serial динамічного предмета; для land/static дорівнює 0.
- `[2] graphic` - int: type графіки.
- `[3] x`, `[4] y` - int: світові координати клітини.
- `[5] z` — int: висота основи у світі.
- `[6] hue` — int: колір, біля землі 0.
- `[7] flags` - int: молодші 32 біт прапорів tiledata.
- `[8] name` - string: назва з tiledata.
- `[9] layer` - int: шар екіпірування з tiledata, біля землі 0; не індекс статики.
- `[10] height` - int: висота graphic з tiledata, біля землі 0; не координати Z.

Порожній масив `[]` означає відсутність запису або недоступну картку/клітину. Для GetStaticTileAt негативний/занадто великий index також дає `[]`; переповнення індексу не вибирає чужий запис.

<a name="entry-api-uo-getlandtileat-поведінка"></a>
### Поведінка

- Дані належать до поточної завантаженої картки. Інша карта чи недоступна клітина дають порожній масив. Прямі запити тайлів можуть додатково повідомляти про розбіжність картки; GetWorldCell та GetWorldTilesArray відразу повертають порожній масив без такого повідомлення.
- Індекси масивів починаються з 0. Перед читанням поля перевіряйте ArrayLength. Z означає висоту у світі; layer – властивість екіпірування з tiledata, а index – порядковий номер запису клітини.

<a name="entry-api-uo-getlandtileat-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getlandtileat-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetLandTileAt(UO.GetX(), UO.GetY());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getlandtileat-1-окремо-прочитати-type-z-та-шар--прямий-скрипт"></a>
#### 1. Окремо прочитати type, Z та шар – прямий скрипт

**Параметри та порядок виконання:**

- x/y - становище персонажа; карта опущена та вибирається автоматично. Для GetStaticTileAt index=0 означає перший запис.
- Поля [2], [5], [9] мають різний зміст; усі читаються лише після перевірки довжини 11.

```csharp
var tile = UO.GetLandTileAt(UO.GetX(), UO.GetY());
if (Truth(ArrayLength(tile) == 11))
{
    UO.Print("Type: " + Convert.ToString(tile[2]));
    UO.Print("World Z: " + Convert.ToString(tile[5]));
    UO.Print("Equipment layer: " + Convert.ToString(tile[9]));
}
else
{
    UO.Print("Tile is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getlandtileat-2-отримати-імя-та-висоту-graphic---функція-сценарію"></a>
#### 2. Отримати ім'я та висоту graphic - функція сценарію

**Параметри та порядок виконання:**

- Використовуються самі координати; GetStaticTileAt читає index=0.
- tile[8] - рядок назви, tile[10] - розмір за висотою з tiledata, а не Z основи.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tile = UO.GetLandTileAt(UO.GetX(), UO.GetY());
    if (Truth(ArrayLength(tile) == 11))
    {
        UO.Print(tile[8]);
        UO.Print("Graphic height: " + Convert.ToString(tile[10]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getlandtileat-3-підготувати-ціль-за-type-та-координатами---клас-сценарію"></a>
#### 3. Підготувати ціль за type та координатами - клас сценарію

**Параметри та порядок виконання:**

- WaitTargetTile отримує graphic, x, y, z з полів 2…5.
- Це тільки підготовка наступного target. Приклад не запускає застосування інструменту або заклинання. serial=0 для статики не слід передавати як ID предмета.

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
        var tile = UO.GetLandTileAt(UO.GetX(), UO.GetY());
        if (Truth(ArrayLength(tile) == 11))
        {
            UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5]);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getlandtileat-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getlandtileat-uogetlandtileatx-y--uogetlandtileatanyany"></a>
#### `UO.GetLandTileAt(x, y)` — `UO.GetLandTileAt(Any,Any)`

**Параметри:** `x` (Any), `y` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetLandTileAt`](Runtime-Helpers-6#helper-64a8627a832abeb4).
- [`InjectionScript.Runtime.InjectionApiUO.GetLandTileAt`](Runtime-Helpers-A#helper-aacb1df14a10e80c): `GetLandTileAt(x, y, new InjectionValue(bridge.WorldNumber))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetLandTileAt(InjectionValue x, InjectionValue y)

            => GetLandTileAt(x, y, new InjectionValue(bridge.WorldNumber));
```

<a name="entry-api-uo-getlandtileat-uogetlandtileatx-y-map--uogetlandtileatanyanyany"></a>
#### `UO.GetLandTileAt(x, y, map)` — `UO.GetLandTileAt(Any,Any,Any)`

**Параметри:** `x` (Any), `y` (Any), `map` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetLandTileAt`](Runtime-Helpers-A#helper-aacb1df14a10e80c).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile`](Runtime-Helpers-C#helper-cf7e778e683274b1): `bridge.GetLandscapeTile(cellX, cellY, world)`.
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldTileRecord`](Runtime-Helpers-3#helper-326cd9f5f9963fb3): `BuildWorldTileRecord("land", 0, land[0], cellX, cellY, land[1], 0, 0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetLandTileAt(InjectionValue x, InjectionValue y, InjectionValue map)

        {

            int cellX = NumberConversions.ToInt(x);

            int cellY = NumberConversions.ToInt(y);

            int world = NumberConversions.ToInt(map);

            int[] land = bridge.GetLandscapeTile(cellX, cellY, world) ?? Array.Empty<int>();

            return land.Length >= 2

                ? BuildWorldTileRecord("land", 0, land[0], cellX, cellY, land[1], 0, 0)

                : new InjectionValue(Array.Empty<InjectionValue>());

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getlandtiledata"></a>

[Українська](UO-Commands-13#entry-api-uo-getlandtiledata) · [Русский](RU-UO-Commands-13#entry-api-uo-getlandtiledata) · [English](EN-UO-Commands-10#entry-api-uo-getlandtiledata) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getlandtiledata) · [Français](FR-UO-Commands-11#entry-api-uo-getlandtiledata) · [Italiano](IT-UO-Commands-10#entry-api-uo-getlandtiledata) · [Español](ES-UO-Commands-11#entry-api-uo-getlandtiledata) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getlandtiledata) · [日本語](JA-UO-Commands-11#entry-api-uo-getlandtiledata) · [한국어](KO-UO-Commands-11#entry-api-uo-getlandtiledata)

<a name="entry-api-uo-getlandtiledata-uogetlandtiledata"></a>
## UO.GetLandTileData

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getlandtiledata-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetLandTileData(object? tile);
```

Читає розширений довідковий запис землі з tiledata.

<a name="entry-api-uo-getlandtiledata-параметри"></a>
### Параметри

- `tile` — graphic/type запису, не serial і не індекс усередині клітинки. Таблицю землі визначає сама назва команди.

<a name="entry-api-uo-getlandtiledata-повернене-значення"></a>
### Повернене значення

Array з 7 полів для допустимого graphic. Усі поля int, крім name (string):

- `[0] graphic` - graphic/type запису.
- `[1] flags` — молодші 32 біта прапорів.
- `[2] name` - назва з tiledata (string).
- `[3] texId` - ID текстури землі.
- `[4] wet` — 1 якщо встановлено wet, інакше 0.
- `[5] impassable` - 1 якщо impassable, інакше 0.
- `[6] noDiagonal` — 1 якщо noDiagonal, інакше 0.

Для неприпустимого graphic довідкових властивостей немає: повертається короткий масив `[переданный graphic, 0, ""]`. Перевіряйте повну довжину перед читанням властивостей. Це не Pascal record та не список об'єктів.

<a name="entry-api-uo-getlandtiledata-поведінка"></a>
### Поведінка

- Команда читає tiledata і не вимагає предмета з цим graphic у світі. Прапори описують ресурс; результат не замінює повноцінну перевірку маршруту.

<a name="entry-api-uo-getlandtiledata-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getlandtiledata-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetLandTileData(0x0003);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getlandtiledata-1-прочитати-імя-запису--прямий-скрипт"></a>
#### 1. Прочитати ім'я запису — прямий скрипт

**Параметри та порядок виконання:**

- Tile - числовий graphic вибраної таблиці.
- data[2] містить ім'я. Перевірка довжини відокремлює повноцінний запис від короткого запису неприпустимого graphic.

```csharp
var data = UO.GetLandTileData(0x0003);
if (Truth(ArrayLength(data) == 7))
{
    UO.Print(data[2]);
}
else
{
    UO.Print("Tiledata entry is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getlandtiledata-2-перевірте-окремий-логічний-прапор---функція-сценарію"></a>
#### 2. Перевірте окремий логічний прапор - функція сценарію

**Параметри та порядок виконання:**

- data[5] — окреме поле impassable: 1 (умова виконана), 0 (умова не виконана).
- Ця перевірка не враховує інші об'єкти у клітині чи здібності персонажа.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var data = UO.GetLandTileData(0x0003);
    if (Truth(ArrayLength(data) == 7))
    {
        if (Truth(data[5]))
        {
            UO.Print("Impassable flag is set");
        }
        else
        {
            UO.Print("Impassable flag is not set");
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getlandtiledata-3-вивести-graphic-та-загальну-маску-прапорів---клас-сценарію"></a>
#### 3. Вивести graphic та загальну маску прапорів - клас сценарію

**Параметри та порядок виконання:**

- data[0] повторює переданий graphic, data[1] - загальна маска прапорів.
- Маска може одночасно містити кілька бітів; її числове значення не є serial.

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
        var data = UO.GetLandTileData(0x0003);
        if (Truth(ArrayLength(data) == 7))
        {
            UO.Print("Graphic: " + Convert.ToString(data[0]));
            UO.Print("Flags: " + Convert.ToString(data[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getlandtiledata-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getlandtiledata-uogetlandtiledatatile--uogetlandtiledataany"></a>
#### `UO.GetLandTileData(tile)` — `UO.GetLandTileData(Any)`

**Параметри:** `tile` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-5#helper-5f176945d5e54cda).
- [`InjectionScript.Runtime.InjectionApiUO.BuildTileData`](Runtime-Helpers-A#helper-aead358980b7fa11): `BuildTileData(0, Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getlandtiledata":

                    return BuildTileData(0, Arg(0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getlandtilesarray"></a>

[Українська](UO-Commands-13#entry-api-uo-getlandtilesarray) · [Русский](RU-UO-Commands-13#entry-api-uo-getlandtilesarray) · [English](EN-UO-Commands-10#entry-api-uo-getlandtilesarray) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getlandtilesarray) · [Français](FR-UO-Commands-11#entry-api-uo-getlandtilesarray) · [Italiano](IT-UO-Commands-10#entry-api-uo-getlandtilesarray) · [Español](ES-UO-Commands-11#entry-api-uo-getlandtilesarray) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getlandtilesarray) · [日本語](JA-UO-Commands-11#entry-api-uo-getlandtilesarray) · [한국어](KO-UO-Commands-11#entry-api-uo-getlandtilesarray)

<a name="entry-api-uo-getlandtilesarray-uogetlandtilesarray"></a>
## UO.GetLandTilesArray

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getlandtilesarray-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetLandTilesArray(object? xmin, object? ymin, object? xmax, object? ymax, object? worldNum, object? tileType);
```

Шукає тайли землі по graphic/type у прямокутнику.

<a name="entry-api-uo-getlandtilesarray-параметри"></a>
### Параметри

- `xmin` - Світові координати двох кутів, включно; 0..65535. Переставлені кути нормалізуються. Область не більше 1 000 000 клітин; неприпустимі межі викликають помилку скрипта до читання карти.
- `ymin` - Світові координати двох кутів, включно; 0..65535. Переставлені кути нормалізуються. Область не більше 1 000 000 клітин; неприпустимі межі викликають помилку скрипта до читання карти.
- `xmax` - Світові координати двох кутів, включно; 0..65535. Переставлені кути нормалізуються. Область не більше 1 000 000 клітин; неприпустимі межі викликають помилку скрипта до читання карти.
- `ymax` - Світові координати двох кутів, включно; 0..65535. Переставлені кути нормалізуються. Область не більше 1 000 000 клітин; неприпустимі межі викликають помилку скрипта до читання карти.
- `worldNum` — Карта/фасет 0..255; використовуйте UO.WorldNum(). Інша карта дає порожній Array. Якщо картка змінюється між порціями, частковий результат відкидається.
- `tileType` — Один graphic/type тайла, зазвичай 0..65535; це не serial. 0 — точний graphic 0, -1 не означає будь-який type. Несупадний type дає порожній результат.

<a name="entry-api-uo-getlandtilesarray-повернене-значення"></a>
### Повернене значення

Array записів [graphic, X, Y, Z]; усі поля int. graphic - type землі, Z - її основа. Немає збігів: пустий Array. Кількість - ArrayLength(result), не сам результат. Індекси починаються з 0. Це не bool, serial або Pascal record; сьомого вихідного параметра немає.

<a name="entry-api-uo-getlandtilesarray-поведінка"></a>
### Поведінка

- Читають локальні дані. Пошук не змінює FindItem/FindCount і не виконує рух, target чи мережеву команду.
- Порядок: X за зростанням, усередині X - Y за зростанням. Записи однієї клітини зберігають порядок bridge; це не сортування на відстані або висоті.
- Пошук обробляється порціями до 32 клітин з м'яким бюджетом близько 1 мс. Скасування перевіряється між порціями. Складна клітина чи холодне читання можуть перевищити бюджет. Велику область краще ділити; світ може змінюватись під час читання.

<a name="entry-api-uo-getlandtilesarray-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getlandtilesarray-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetLandTilesArray(UO.GetX(), UO.GetY(), UO.GetX() + 2, UO.GetY() + 2, UO.WorldNum(), 0x0003);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getlandtilesarray-1-пошук-поряд-з-персонажем---прямий-скрипт"></a>
#### 1. Пошук поряд з персонажем - прямий скрипт

**Параметри та порядок виконання:**

- x/y – позиція self, map – поточна карта. Область 3×3 включає межі. Ex передаються два type, у звичайній формі один. Змініть зразки під ресурси; це graphic, не ID об'єкта.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetLandTilesArray(x, y, x + 2, y + 2, map, 0x0003);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getlandtilesarray-2-переставлені-кути-та-виведення-всіх-полів--функція-сценарію"></a>
#### 2. Переставлені кути та виведення всіх полів – функція сценарію

**Параметри та порядок виконання:**

- Область 2×2 передана від більшого кута до меншого. Алгоритм сам нормалізує межі. row - один запис; PrintTile оголошена повністю і лише форматує числа, нічого не переміщуючи. graphic - type, x / y - координати, z - висота, hue - колір. Для землі переданий умовний hue=0: у записі землі немає поля кольору.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetLandTilesArray(x + 1, y + 1, x, y, map, 0x0003);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], 0);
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

<a name="entry-api-uo-getlandtilesarray-3-повторне-опитування-з-обмеженням-повторних-спроб--клас-сценарію"></a>
#### 3. Повторне опитування з обмеженням повторних спроб – клас сценарію

**Параметри та порядок виконання:**

- Не більше трьох пошуків однієї клітини; між спробами WaitAsync(250). Кожен дзвінок створює новий результат. Нульова довжина означає відсутність збігів зараз, а чи не постійна відсутність об'єкта на сервері.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetLandTilesArray(x, y, x, y, map, 0x0003);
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
<a name="entry-api-uo-getlandtilesarray-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getlandtilesarray-uogetlandtilesarrayxmin-ymin-xmax-ymax-worldnum-tiletype--uogetlandtilesarrayanyanyanyanyanyany"></a>
#### `UO.GetLandTilesArray(xmin, ymin, xmax, ymax, worldNum, tileType)` — `UO.GetLandTilesArray(Any,Any,Any,Any,Any,Any)`

**Параметри:** `xmin` (Any), `ymin` (Any), `xmax` (Any), `ymax` (Any), `worldNum` (Any), `tileType` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#helper-06d02ec5b669d141).
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](Runtime-Helpers-F#helper-fdd414f5fdb81c43): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getlandtilesarray":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, false);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getlandtilesarrayex"></a>

[Українська](UO-Commands-13#entry-api-uo-getlandtilesarrayex) · [Русский](RU-UO-Commands-13#entry-api-uo-getlandtilesarrayex) · [English](EN-UO-Commands-10#entry-api-uo-getlandtilesarrayex) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getlandtilesarrayex) · [Français](FR-UO-Commands-11#entry-api-uo-getlandtilesarrayex) · [Italiano](IT-UO-Commands-11#entry-api-uo-getlandtilesarrayex) · [Español](ES-UO-Commands-11#entry-api-uo-getlandtilesarrayex) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getlandtilesarrayex) · [日本語](JA-UO-Commands-12#entry-api-uo-getlandtilesarrayex) · [한국어](KO-UO-Commands-11#entry-api-uo-getlandtilesarrayex)

<a name="entry-api-uo-getlandtilesarrayex-uogetlandtilesarrayex"></a>
## UO.GetLandTilesArrayEx

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getlandtilesarrayex-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetLandTilesArrayEx(object? xmin, object? ymin, object? xmax, object? ymax, object? worldNum, object? tileTypes);
```

Шукає тайли землі по graphic/type у прямокутнику.

<a name="entry-api-uo-getlandtilesarrayex-параметри"></a>
### Параметри

- `xmin` - Світові координати двох кутів, включно; 0..65535. Переставлені кути нормалізуються. Область не більше 1 000 000 клітин; неприпустимі межі викликають помилку скрипта до читання карти.
- `ymin` - Світові координати двох кутів, включно; 0..65535. Переставлені кути нормалізуються. Область не більше 1 000 000 клітин; неприпустимі межі викликають помилку скрипта до читання карти.
- `xmax` - Світові координати двох кутів, включно; 0..65535. Переставлені кути нормалізуються. Область не більше 1 000 000 клітин; неприпустимі межі викликають помилку скрипта до читання карти.
- `ymax` - Світові координати двох кутів, включно; 0..65535. Переставлені кути нормалізуються. Область не більше 1 000 000 клітин; неприпустимі межі викликають помилку скрипта до читання карти.
- `worldNum` — Карта/фасет 0..255; використовуйте UO.WorldNum(). Інша карта дає порожній Array. Якщо картка змінюється між порціями, частковий результат відкидається.
- `tileTypes` — Array числових graphic/type; кожен збігається type включається. Повторення type не дублює запис. Скаляр також приймається як один type. Порожній Array означає все type; масив з одного 0 шукає тільки 0.

<a name="entry-api-uo-getlandtilesarrayex-повернене-значення"></a>
### Повернене значення

Array записів [graphic, X, Y, Z]; усі поля int. graphic - type землі, Z - її основа. Немає збігів: пустий Array. Кількість - ArrayLength(result), не сам результат. Індекси починаються з 0. Це не bool, serial або Pascal record; сьомого вихідного параметра немає.

<a name="entry-api-uo-getlandtilesarrayex-поведінка"></a>
### Поведінка

- Читають локальні дані. Пошук не змінює FindItem/FindCount і не виконує рух, target чи мережеву команду.
- Порядок: X за зростанням, усередині X - Y за зростанням. Записи однієї клітини зберігають порядок bridge; це не сортування на відстані або висоті.
- Пошук обробляється порціями до 32 клітин з м'яким бюджетом близько 1 мс. Скасування перевіряється між порціями. Складна клітина чи холодне читання можуть перевищити бюджет. Велику область краще ділити; світ може змінюватись під час читання.

<a name="entry-api-uo-getlandtilesarrayex-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getlandtilesarrayex-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetLandTilesArrayEx(UO.X(), UO.Y(), UO.X() + 1, UO.Y() + 1, UO.WorldNum(), new[] { 0x0003 });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getlandtilesarrayex-1-пошук-поряд-з-персонажем---прямий-скрипт"></a>
#### 1. Пошук поряд з персонажем - прямий скрипт

**Параметри та порядок виконання:**

- x/y – позиція self, map – поточна карта. Область 3×3 включає межі. Ex передаються два type, у звичайній формі один. Змініть зразки під ресурси; це graphic, не ID об'єкта.

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0003;
types[1] = 0x0004;
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetLandTilesArrayEx(x, y, x + 2, y + 2, map, types);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getlandtilesarrayex-2-переставлені-кути-та-виведення-всіх-полів--функція-сценарію"></a>
#### 2. Переставлені кути та виведення всіх полів – функція сценарію

**Параметри та порядок виконання:**

- Область 2×2 передана від більшого кута до меншого. Алгоритм сам нормалізує межі. row - один запис; PrintTile оголошена повністю і лише форматує числа, нічого не переміщуючи. graphic - type, x / y - координати, z - висота, hue - колір. Для землі переданий умовний hue=0: у записі землі немає поля кольору.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] types = new dynamic[checked((int)(1) + 1)];
    types[0] = 0x0003;
    types[1] = 0x0004;
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetLandTilesArrayEx(x + 1, y + 1, x, y, map, types);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], 0);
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

<a name="entry-api-uo-getlandtilesarrayex-3-повторне-опитування-з-обмеженням-повторних-спроб--клас-сценарію"></a>
#### 3. Повторне опитування з обмеженням повторних спроб – клас сценарію

**Параметри та порядок виконання:**

- Не більше трьох пошуків однієї клітини; між спробами WaitAsync(250). Кожен дзвінок створює новий результат. Нульова довжина означає відсутність збігів зараз, а чи не постійна відсутність об'єкта на сервері.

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
        types[0] = 0x0003;
        types[1] = 0x0004;
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetLandTilesArrayEx(x, y, x, y, map, types);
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
<a name="entry-api-uo-getlandtilesarrayex-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getlandtilesarrayex-uogetlandtilesarrayexxmin-ymin-xmax-ymax-worldnum-tiletypes--uogetlandtilesarrayexanyanyanyanyanyany"></a>
#### `UO.GetLandTilesArrayEx(xmin, ymin, xmax, ymax, worldNum, tileTypes)` — `UO.GetLandTilesArrayEx(Any,Any,Any,Any,Any,Any)`

**Параметри:** `xmin` (Any), `ymin` (Any), `xmax` (Any), `ymax` (Any), `worldNum` (Any), `tileTypes` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-E#helper-e7fa1105e25b6d7c).
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](Runtime-Helpers-F#helper-fdd414f5fdb81c43): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(5)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getlandtilesarrayex":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), false);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getlandscapetile"></a>

[Українська](UO-Commands-13#entry-api-uo-getlandscapetile) · [Русский](RU-UO-Commands-13#entry-api-uo-getlandscapetile) · [English](EN-UO-Commands-10#entry-api-uo-getlandscapetile) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getlandscapetile) · [Français](FR-UO-Commands-11#entry-api-uo-getlandscapetile) · [Italiano](IT-UO-Commands-11#entry-api-uo-getlandscapetile) · [Español](ES-UO-Commands-11#entry-api-uo-getlandscapetile) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getlandscapetile) · [日本語](JA-UO-Commands-12#entry-api-uo-getlandscapetile) · [한국어](KO-UO-Commands-11#entry-api-uo-getlandscapetile)

<a name="entry-api-uo-getlandscapetile-uogetlandscapetile"></a>
## UO.GetLandscapeTile

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getlandscapetile-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetLandscapeTile(object? x, object? y, object? map);
```

Читає землю однієї клітки поточної картки.

<a name="entry-api-uo-getlandscapetile-параметри"></a>
### Параметри

- `x` - X клітини поточної завантаженої карти; світова координата, не позиція всередині гампа.
- `y` - Y клітини поточної завантаженої карти; світова координата, не позиція всередині гампа.
- `map` — Номер картки. Якщо цей аргумент відсутній у вибраній формі, використовується поточна карта. Справжній клієнт читає лише плитки з поточної завантаженої карти.

<a name="entry-api-uo-getlandscapetile-повернене-значення"></a>
### Повернене значення

Array із трьох int: `[0] graphic` — type землі; `[1] z` - світова висота землі; `[2] flags` — молодші 32 біта tiledata-прапорів. Якщо карта/клітина недоступна або немає землі, повертається порожній масив `[]`. Це плоский запис, а не список із трьох тайлів.

<a name="entry-api-uo-getlandscapetile-поведінка"></a>
### Поведінка

- Дані належать до поточної завантаженої картки. Інша карта чи недоступна клітина дають порожній масив. Прямі запити тайлів можуть додатково повідомляти про розбіжність картки; GetWorldCell та GetWorldTilesArray відразу повертають порожній масив без такого повідомлення.
- Індекси масивів починаються з 0. Перед читанням поля перевіряйте ArrayLength. Z означає висоту у світі; layer – властивість екіпірування з tiledata, а index – порядковий номер запису клітини.

<a name="entry-api-uo-getlandscapetile-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getlandscapetile-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getlandscapetile-1-показати-землю-під-персонажем---прямий-скрипт"></a>
#### 1. Показати землю під персонажем - прямий скрипт

**Параметри та порядок виконання:**

- x/y беруться з позиції персонажа; map=WorldNum() вибирає поточну картку.
- Наявність трьох полів перевіряється до індексації; land[0] - graphic, land[1] - Z.

```csharp
var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
if (Truth(ArrayLength(land) >= 3))
{
    UO.Print("Graphic: " + Convert.ToString(land[0]));
    UO.Print("Ground Z: " + Convert.ToString(land[1]));
}
else
{
    UO.Print("Land is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getlandscapetile-2-порівняти-висоту-сусідньої-клітини--функція-сценарію"></a>
#### 2. Порівняти висоту сусідньої клітини – функція сценарію

**Параметри та порядок виконання:**

- x+1 — сусідня клітина, y та map зберігаються.
- deltaZ порівнює землю та персонажа. Це не перевірка прохідності: мости та статики враховуються окремо.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var land = UO.GetLandscapeTile(UO.GetX() + 1, UO.GetY(), UO.WorldNum());
    if (Truth(ArrayLength(land) >= 3))
    {
        var deltaZ = land[1] - UO.GetZ();
        UO.Print("Ground height difference: " + Convert.ToString(deltaZ));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getlandscapetile-3-прочитати-назву-знайденої-землі--клас-сценарію"></a>
#### 3. Прочитати назву знайденої землі – клас сценарію

**Параметри та порядок виконання:**

- group=0 вибирає землю; land[0] - graphic.
- GetTileName повертає текст, тоді як GetLandscapeTile повертає масив.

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
            var name = UO.GetTileName(0, land[0]);
            UO.Print(name);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getlandscapetile-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getlandscapetile-uogetlandscapetilex-y-map--uogetlandscapetileanyanyany"></a>
#### `UO.GetLandscapeTile(x, y, map)` — `UO.GetLandscapeTile(Any,Any,Any)`

**Параметри:** `x` (Any), `y` (Any), `map` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetLandscapeTile`](Runtime-Helpers-3#helper-3483b7adf5b7a959).
- [`InjectionScript.Runtime.InjectionApiUO.ToArray`](Runtime-Helpers-C#helper-c195d1df47f93812): `ToArray(bridge.GetLandscapeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile`](Runtime-Helpers-C#helper-cf7e778e683274b1): `bridge.GetLandscapeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetLandscapeTile(InjectionValue x, InjectionValue y, InjectionValue map)

            => ToArray(bridge.GetLandscapeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getlastmenuitems"></a>

[Українська](UO-Commands-13#entry-api-uo-getlastmenuitems) · [Русский](RU-UO-Commands-13#entry-api-uo-getlastmenuitems) · [English](EN-UO-Commands-10#entry-api-uo-getlastmenuitems) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getlastmenuitems) · [Français](FR-UO-Commands-11#entry-api-uo-getlastmenuitems) · [Italiano](IT-UO-Commands-11#entry-api-uo-getlastmenuitems) · [Español](ES-UO-Commands-11#entry-api-uo-getlastmenuitems) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getlastmenuitems) · [日本語](JA-UO-Commands-12#entry-api-uo-getlastmenuitems) · [한국어](KO-UO-Commands-11#entry-api-uo-getlastmenuitems)

<a name="entry-api-uo-getlastmenuitems-uogetlastmenuitems"></a>
## UO.GetLastMenuItems

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getlastmenuitems-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetLastMenuItems();
```

Читає пункти відкритого старого серверного меню.

<a name="entry-api-uo-getlastmenuitems-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getlastmenuitems-повернене-значення"></a>
### Повернене значення

Array рядків. Рядки імен/описів пунктів GetBadNewbieItems. Відсутнє потрібне меню дає порожній масив.

<a name="entry-api-uo-getlastmenuitems-поведінка"></a>
### Поведінка

- Вибирається останнє меню знімка ServerMenus. Команда не відкриває меню, не ставить hook та не вибирає пункт. Це не контекстне меню та не звичайний серверний gump.
- Порядок відповідає пунктам моделі. Список є знімком; наступні зміни меню не оновлюють збережений масив.

<a name="entry-api-uo-getlastmenuitems-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getlastmenuitems-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetLastMenuItems();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getlastmenuitems-1-вивести-всі-пункти---прямий-скрипт"></a>
#### 1. Вивести всі пункти - прямий скрипт

**Параметри та порядок виконання:**

- Порожній масив безпечно обробляється циклом.

```csharp
var items = UO.GetLastMenuItems();
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getlastmenuitems-2-перший-пункт--функція-сценарію"></a>
#### 2. Перший пункт – функція сценарію

**Параметри та порядок виконання:**

- Індекс 0 читається лише після перевірки розміру.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetLastMenuItems();
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getlastmenuitems-3-зберегти-знімок-перед-закриттям--клас-сценарію"></a>
#### 3. Зберегти знімок перед закриттям – клас сценарію

**Параметри та порядок виконання:**

- Масив залишається доступним після скасування серверного меню.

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
        var items = UO.GetLastMenuItems();
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getlastmenuitems-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getlastmenuitems-uogetlastmenuitems--uogetlastmenuitems"></a>
#### `UO.GetLastMenuItems()` — `UO.GetLastMenuItems()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-D#helper-d43a5d5e58f4574b).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetLastMenuItems())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuItems`](Runtime-Helpers-E#helper-e9ab1447f350d576): `bridge.GetLastMenuItems()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getlastmenuitems": return StringArray(bridge.GetLastMenuItems());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getlayer"></a>

[Українська](UO-Commands-13#entry-api-uo-getlayer) · [Русский](RU-UO-Commands-13#entry-api-uo-getlayer) · [English](EN-UO-Commands-10#entry-api-uo-getlayer) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getlayer) · [Français](FR-UO-Commands-11#entry-api-uo-getlayer) · [Italiano](IT-UO-Commands-11#entry-api-uo-getlayer) · [Español](ES-UO-Commands-11#entry-api-uo-getlayer) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getlayer) · [日本語](JA-UO-Commands-12#entry-api-uo-getlayer) · [한국어](KO-UO-Commands-11#entry-api-uo-getlayer)

<a name="entry-api-uo-getlayer-uogetlayer"></a>
## UO.GetLayer

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getlayer-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.GetLayer();
string UO.GetLayer(object? id);
```

<a name="entry-api-uo-getlayer-параметри"></a>
### Параметри

- `id` — Serial конкретного об'єкта або аліас, що дозволяється, наприклад "self", "backpack", "lasttarget" або ім'я, збережене AddObject. Graphic/type сюди не передається. У формі без аргументів використовується self.

<a name="entry-api-uo-getlayer-повернене-значення"></a>
### Повернене значення

string - ім'я шару, наприклад "Rhand", "Lhand", "Hat", "Bpack" або "Mount". Повертається перше канонічне ім'я для номера шару, тому Helmet виводиться як "Hat", а Backpack як "Bpack". Нульовий шар, невідомий предмет або self дають "Invalid". Невідомий ненульовий номер форматується як "0xNN". Це не serial, не graphic та не висота Z.

<a name="entry-api-uo-getlayer-поведінка"></a>
### Поведінка

- Команда читає локальні дані клієнта. Вона не надсилає target і не змінює об'єкт на сервері.
- Число 0 може бути допустимим значенням даних. Відсутність об'єкта перевіряйте Exists(serial), а чи не лише значенням його властивості.

<a name="entry-api-uo-getlayer-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getlayer-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetLayer("backpack");
UO.Print("GetLayer: " + Convert.ToString(result));
```

<a name="entry-api-uo-getlayer-1-визначити-шар-обєкта-в-правій-руці---прямий-скрипт"></a>
#### 1. Визначити шар об'єкта в правій руці - прямий скрипт

**Параметри та порядок виконання:**

- ObjAtLayer("Rhand") вибирає предмет на правій руці; 0 означає порожній слот.
- GetLayer отримує serial знайденого предмета та повертає рядок "Rhand".

```csharp
object? item = UO.ObjAtLayer("Rhand");
if (item is string serial)
{
    var layer = UO.GetLayer(serial);
    UO.Print(layer);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getlayer-2-перевірити-імя-шару-рюкзака--функція-сценарію"></a>
#### 2. Перевірити ім'я шару рюкзака – функція сценарію

**Параметри та порядок виконання:**

- id="backpack" - serial рюкзак поточного персонажа.
- Перевіряється канонічне ім'я Bpack, а чи не аліас Backpack.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var layer = UO.GetLayer("backpack");
    if (Truth(layer == "Bpack"))
    {
        UO.Print("Player backpack layer");
    }
    else
    {
        UO.Print("Layer: " + layer);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getlayer-3-обробити-відсутність-екіпірування--клас-сценарію"></a>
#### 3. Обробити відсутність екіпірування – клас сценарію.

**Параметри та порядок виконання:**

- lastobject має бути актуальним аліасом предмета.
- Invalid означає нульовий шар. Саме собою це не доводить відсутність предмета: предмет у сумці теж не екіпірований.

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
        var layer = UO.GetLayer("lastobject");
        if (Truth(layer == "Invalid"))
        {
            UO.Print("No equipment layer");
        }
        else
        {
            UO.Print("Equipment layer: " + layer);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getlayer-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getlayer-uogetlayer--uogetlayer"></a>
#### `UO.GetLayer()` — `UO.GetLayer()`

**Параметри:** Немає параметрів.

**Результат:** `string` / `String`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetLayer`](Runtime-Helpers-5#helper-5a8ffc9d0e17bfde).
- [`InjectionScript.Runtime.InjectionApiUO.GetLayer`](Runtime-Helpers-7#helper-731645e8f7334e3c): `GetLayer(new InjectionValue(bridge.Self))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetLayer() => GetLayer(new InjectionValue(bridge.Self));
```

<a name="entry-api-uo-getlayer-uogetlayerid--uogetlayerany"></a>
#### `UO.GetLayer(id)` — `UO.GetLayer(Any)`

**Параметри:** `id` (Any)

**Результат:** `string` / `String`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetLayer`](Runtime-Helpers-7#helper-731645e8f7334e3c).
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](Runtime-Helpers-F#helper-f2f5e82fcd56a770): `ConvertLayer(bridge.GetLayer(GetObject(id)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLayer`](Runtime-Helpers-A#helper-a622243a4c42b56c): `bridge.GetLayer(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetLayer(InjectionValue id) => ConvertLayer(bridge.GetLayer(GetObject(id)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getlayercount"></a>

[Українська](UO-Commands-13#entry-api-uo-getlayercount) · [Русский](RU-UO-Commands-13#entry-api-uo-getlayercount) · [English](EN-UO-Commands-10#entry-api-uo-getlayercount) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getlayercount) · [Français](FR-UO-Commands-11#entry-api-uo-getlayercount) · [Italiano](IT-UO-Commands-11#entry-api-uo-getlayercount) · [Español](ES-UO-Commands-11#entry-api-uo-getlayercount) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getlayercount) · [日本語](JA-UO-Commands-12#entry-api-uo-getlayercount) · [한국어](KO-UO-Commands-11#entry-api-uo-getlayercount)

<a name="entry-api-uo-getlayercount-uogetlayercount"></a>
## UO.GetLayerCount

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getlayercount-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetLayerCount(object? x, object? y, object? worldNum);
```

Вважає записи неземельної геометрії лише у клітині.

<a name="entry-api-uo-getlayercount-параметри"></a>
### Параметри

- `x` — Світова координата X клітинки поточної карти, не встановлена ​​в гампі.
- `y` — Світова координата Y клітини поточної картки.
- `worldNum` - Номер карти/фасета; використовуйте UO.WorldNum(). Читається лише поточна завантажена картка.

<a name="entry-api-uo-getlayercount-повернене-значення"></a>
### Повернене значення

int — кількість трійок graphic/Z/hue, отриманих GetStaticTiles. У поточному клієнті враховуються Static, Multi та Item: декілька записів однієї висоти вважаються окремо. Порожня клітина/інша карта дають 0. Це не номер шару екіпіровки, не кількість поверхів, не кількість унікальних висот та не bool.

<a name="entry-api-uo-getlayercount-поведінка"></a>
### Поведінка

- Команда читає локальну карту та не запускає рух або target. Клітина поза розмірами карти не підміняється клітиною сусіднього стовпця.
- Висота Z, graphic/type, колір hue, прапори та шар екіпіровки мають різний сенс. Нульовий graphic або Z = 0 можуть бути допустимими даними; перевіряйте форму результату.
- Склад відповідає ReadStaticsXY, а не GetLayer або ObjAtLayer. Цей клієнт включає динамічні предмети та частини Multi.

<a name="entry-api-uo-getlayercount-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getlayercount-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetLayerCount(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getlayercount-1-порахувати-записи-під-персонажем---прямий-скрипт"></a>
#### 1. Порахувати записи під персонажем - прямий скрипт

**Параметри та порядок виконання:**

- count – число записів клітини; 1 означає один запис, а не логічний успіх.

```csharp
var count = UO.GetLayerCount(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print("Tile records: " + Convert.ToString(count));
```

<a name="entry-api-uo-getlayercount-2-перевірити-сусідню-клітину--функція-сценарію"></a>
#### 2. Перевірити сусідню клітину – функція сценарію

**Параметри та порядок виконання:**

- Відсутність записів не доводить прохідність землі. Наявність запису теж не доводить, що він є стіною.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    var count = UO.GetLayerCount(x, y, UO.WorldNum());
    if (Truth(count > 0))
    {
        UO.Print("Non-land geometry exists: " + Convert.ToString(count));
    }
    else
    {
        UO.Print("No loaded non-land records");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getlayercount-3-порівняти-вміст-двох-шарів-картки---клас-сценарію"></a>
#### 3. Порівняти вміст двох шарів картки - клас сценарію

**Параметри та порядок виконання:**

- Перевіряються поточна та сусідня клітини у тому ж світі. Кількість шарів не є їхньою висотою або graphic.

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
        int x = UO.GetX();
        int y = UO.GetY();
        int world = UO.WorldNum();
        int land = UO.GetLayerCount(x, y, world);
        int nearby = UO.GetLayerCount(x + 1, y, world);
        UO.Print($"Layers here: {land}; adjacent tile: {nearby}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getlayercount-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getlayercount-uogetlayercountx-y-worldnum--uogetlayercountanyanyany"></a>
#### `UO.GetLayerCount(x, y, worldNum)` — `UO.GetLayerCount(Any,Any,Any)`

**Параметри:** `x` (Any), `y` (Any), `worldNum` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-5#helper-58ffa8c0595d94bd).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](Runtime-Helpers-D#helper-dd71c8c75041b3cd): `bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getlayercount":

                    // Stealth's deprecated GetLayerCount(X,Y,WorldNum) is the

                    // number of static records at a map cell.  The portable

                    // bridge returns each record as Graphic/Z/Hue triples.

                    return new InjectionValue(bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2)).Length / 3);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getlife"></a>

[Українська](UO-Commands-13#entry-api-uo-getlife) · [Русский](RU-UO-Commands-13#entry-api-uo-getlife) · [English](EN-UO-Commands-10#entry-api-uo-getlife) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getlife) · [Français](FR-UO-Commands-11#entry-api-uo-getlife) · [Italiano](IT-UO-Commands-11#entry-api-uo-getlife) · [Español](ES-UO-Commands-11#entry-api-uo-getlife) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getlife) · [日本語](JA-UO-Commands-12#entry-api-uo-getlife) · [한국어](KO-UO-Commands-11#entry-api-uo-getlife)

<a name="entry-api-uo-getlife-uogetlife"></a>
## UO.GetLife

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getlife-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetLife();
```

Читає здоров'я з локальної моделі.

<a name="entry-api-uo-getlife-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getlife-повернене-значення"></a>
### Повернене значення

int — значення поля Hits, не відсоток і не bool. 0 буває справжнім значенням або ознакою відсутніх даних. Нульовий максимум не можна використовувати як дільник. У чужого mobile значення можуть бути невідомі. HP/HitsMax можуть містити відносну шкалу сервера замість точних очок. HP=0 не доводить смерть; для цього є Dead/IsDead.

<a name="entry-api-uo-getlife-поведінка"></a>
### Поведінка

- Команда не відкриває status і не вимагає оновлення сервера. Клієнт лише читає вже завантажені дані. Не змінює характеристики та не відправляє пакети.
- Результат – окреме читання. Світ може змінитися між Exists та наступним викликом; Кілька запитів не утворюють атомарний знімок.
- Під час читання об'єкта World.Get відкидає відсутній або IsDestroyed і виходить 0. HP/HitsMax читаються в Entity, включаючи предмети з цими полями; Mana/Stamina – тільки у Mobile. Без аргументу читається self. Однойменний варіант без параметрів не обов'язково має варіант з ID: дивіться сигнатури.
- Читання без аргументів теж повертає 0 для відсутнього чи знищеного Player. Це стосується і прямих Mana/Stamina та їх максимумів, а не тільки форм через World.Get. Присутній мертвий персонаж може зберігати значення.

<a name="entry-api-uo-getlife-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getlife-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetLife();
UO.Print("GetLife: " + Convert.ToString(result));
```

<a name="entry-api-uo-getlife-1-вивести-значення-свого-персонажа---прямий-скрипт"></a>
#### 1. Вивести значення свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Виклик без аргументів читає self. value зберігає одне число, Convert.ToString перетворює його лише повідомлення.

```csharp
var value = UO.GetLife();
UO.Print("GetLife: " + Convert.ToString(value));
```

<a name="entry-api-uo-getlife-2-застосувати-значення-у-перевірці-чи-розрахунку--функція-сценарію"></a>
#### 2. Застосувати значення у перевірці чи розрахунку – функція сценарію

**Параметри та порядок виконання:**

- Показано прикладний поріг або розрахунок цього поля. Числа в умові – налаштування прикладу, не межі сервера. Перед розподілом на максимум перевіряється його позитивність.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetLife();
    var maximum = UO.GetMaxHP();
    if (Truth(maximum > 0) && Truth(value * 100 / maximum < 50))
    {
        UO.Print("Health below half of the known maximum");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getlife-3-повна-допоміжна-функція-readvalue---клас-сценарію"></a>
#### 3. Повна допоміжна функція ReadValue - клас сценарію

**Параметри та порядок виконання:**

- У цього імені немає форми з ID. ReadValue без параметрів читає self; два дзвінки розділені UO.Wait(1000). Порівняння двох знімків може пропустити проміжні зміни.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.GetLife();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getlife-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getlife-uogetlife--uogetlife"></a>
#### `UO.GetLife()` — `UO.GetLife()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetLife]`](Runtime-Helpers-1#helper-12c2c25ce65e439f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetHP(bridge.Self)
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getlocked"></a>

[Українська](UO-Commands-13#entry-api-uo-getlocked) · [Русский](RU-UO-Commands-13#entry-api-uo-getlocked) · [English](EN-UO-Commands-10#entry-api-uo-getlocked) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getlocked) · [Français](FR-UO-Commands-11#entry-api-uo-getlocked) · [Italiano](IT-UO-Commands-11#entry-api-uo-getlocked) · [Español](ES-UO-Commands-11#entry-api-uo-getlocked) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getlocked) · [日本語](JA-UO-Commands-12#entry-api-uo-getlocked) · [한국어](KO-UO-Commands-11#entry-api-uo-getlocked)

<a name="entry-api-uo-getlocked-uogetlocked"></a>
## UO.GetLocked

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getlocked-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetLocked(object? id);
```

Перевіряє параліч mobile.

<a name="entry-api-uo-getlocked-параметри"></a>
### Параметри

- `id` — Обов'язковий serial/ID конкретного об'єкта: int, hex-рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відкриває. Аргумент обов'язковий; для себе передайте self.

<a name="entry-api-uo-getlocked-повернене-значення"></a>
### Повернене значення

int 1 — завантажений mobile має ознаку IsParalyzed. int 0 — ознака відсутня, об'єкт не є mobile, невідомий чи видалений. Незважаючи на назву Locked, це не замок скрині, не закріпленість предмета та не будь-яка причина неможливості руху. Читається той самий прапор, що у Paralyzed.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-getlocked-поведінка"></a>
### Поведінка

- Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.
- Результат відноситься до моменту читання. Після UO.Wait або іншої дії об'єкт та його прапори можуть змінитися.
- Незважаючи на назву Locked, це не замок скрині, не закріпленість предмета та не будь-яка причина неможливості руху. Читається той самий прапор, що у Paralyzed.

<a name="entry-api-uo-getlocked-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getlocked-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetLocked("self");
UO.Print("GetLocked: " + Convert.ToString(result));
```

<a name="entry-api-uo-getlocked-1-перевірити-власний-стан--прямий-скрипт"></a>
#### 1. Перевірити власний стан – прямий скрипт

**Параметри та порядок виконання:**

- Аргумент self явно вибирає свого персонажа. state — лише 1/0.
- Незважаючи на назву Locked, це не замок скрині, не закріпленість предмета та не будь-яка причина неможливості руху. Читається той самий прапор, що у Paralyzed.

```csharp
var state = UO.GetLocked("self");
var paralyzed = UO.Paralyzed();
UO.Print("GetLocked: " + Convert.ToString(state));
UO.Print("Paralyzed: " + Convert.ToString(paralyzed));
```

<a name="entry-api-uo-getlocked-2-перевірити-вибраного-mobile---функція-сценарію"></a>
#### 2. Перевірити вибраного mobile - функція сценарію

**Параметри та порядок виконання:**

- IsNpc виключає предмет та невідомий об'єкт. target зберігає один serial, а не живе посилання на змінний lasttarget.
- Результат відноситься до поля IsParalyzed. Дані оновлюються лише після отримання відповідного стану клієнтом.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetLocked(target);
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

<a name="entry-api-uo-getlocked-3-порівняти-стан-до-та-після-паузи--клас-сценарію"></a>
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
            var before = UO.GetLocked(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.GetLocked(target);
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
<a name="entry-api-uo-getlocked-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getlocked-uogetlockedid--uogetlockedany"></a>
#### `UO.GetLocked(id)` — `UO.GetLocked(Any)`

**Параметри:** `id` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetLocked`](Runtime-Helpers-4#helper-44f0788249c91f56).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetLocked(InjectionValue id) => bridge.GetLocked(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getluck"></a>

[Українська](UO-Commands-13#entry-api-uo-getluck) · [Русский](RU-UO-Commands-13#entry-api-uo-getluck) · [English](EN-UO-Commands-10#entry-api-uo-getluck) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getluck) · [Français](FR-UO-Commands-11#entry-api-uo-getluck) · [Italiano](IT-UO-Commands-11#entry-api-uo-getluck) · [Español](ES-UO-Commands-11#entry-api-uo-getluck) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getluck) · [日本語](JA-UO-Commands-12#entry-api-uo-getluck) · [한국어](KO-UO-Commands-11#entry-api-uo-getluck)

<a name="entry-api-uo-getluck-uogetluck"></a>
## UO.GetLuck

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getluck-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetLuck();
```

Читає лічильник статусу свого персонажа: окуляри удачі.

<a name="entry-api-uo-getluck-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getluck-повернене-значення"></a>
### Повернене значення

int — окуляри удачі, 0..65535 у моделі клієнта. 0 може бути реальним значенням, відсутністю даних або відсутнім/знищеним Player. Ця кількість не bool, ID або type: 1 означає одну одиницю, а не успіх. Команда не перебирає об'єкти та не повертає масив.

<a name="entry-api-uo-getluck-поведінка"></a>
### Поведінка

- Команда не сприймає аргументів. Використовуйте точні сигнатури вище.
- Читання в ігровому потоці бере Player. Luck, якщо поточний Player існує і не знищений; інакше 0. Екіпірування не перебирається, бонуси не перераховуються, статус не запитується, очікування поновлення немає. Присутня примара не дорівнює знищеному Player.
- Luck читає серверні окуляри удачі, збережені як UInt16, зі статусу type >= 4. Це не відсоток, випадкова кількість або гарантія якості видобутку. При читанні клієнт не обчислює шанс випадання та не додає бонусів екіпірування.
- CharacterStatus перевіряє обов'язкове тіло до оновлення. Weight є у своєму розширеному статусі, слоти - з type 3, Luck - з type 4, серверний WeightMax - з type 5. Компактний/старий пакет без необов'язкового лічильника залишає його попередній кеш. Новий Player починає з нулів; дзвінок не доводить отримання свіжого статусу.
- Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди. C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.
- Кожен дзвінок читає локальні дані заново. Змінна зберігає знімок; окремі читання можуть отримати різні оновлення сервера. Ненульовий результат не перевіряє підключення. Нуль може бути значенням чи відсутністю даних.

<a name="entry-api-uo-getluck-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getluck-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetLuck();
UO.Print("GetLuck: " + Convert.ToString(result));
```

<a name="entry-api-uo-getluck-1-вивести-збережений-лічильник---прямий-скрипт"></a>
#### 1. Вивести збережений лічильник - прямий скрипт

**Параметри та порядок виконання:**

- value зберігає один виклик без аргументів для свого персонажа; Convert.ToString форматує число для журналу, не змінюючи його значення.

```csharp
var value = UO.GetLuck();
UO.Print("Luck: " + Convert.ToString(value));
```

<a name="entry-api-uo-getluck-2-спостерігати-зміну--функція-сценарію"></a>
#### 2. Спостерігати зміну – функція сценарію

**Параметри та порядок виконання:**

- UO.Wait(500) поділяє before та after на 500 мілісекунд. difference може бути позитивною, нульовою або негативною; проміжні оновлення та зміна персонажа можуть бути пропущені. Пауза належить наприклад.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetLuck();
    await Delay(500);
    var after = UO.GetLuck();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getluck-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- LuckAtLeast(minimum) отримує числову вимогу; 1000 — приклад, не межа чи відсоток. Відкидає відсутність Player, один раз читає успіх і повертає bool: true або false за value >= minimum. Сама удача не bool. Порівнюються кешовані окуляри, випадання видобутку не передбачається.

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
        if (Truth(Truth(LuckAtLeast(1000)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic LuckAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetLuck();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getluck-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getluck-uogetluck--uogetluck"></a>
#### `UO.GetLuck()` — `UO.GetLuck()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetLuck]`](Runtime-Helpers-A#helper-ab80724025fec0e7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Luck`](Runtime-Helpers-E#helper-e85e223d751ec801): `bridge.Luck`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Luck
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getmana"></a>

[Українська](UO-Commands-13#entry-api-uo-getmana) · [Русский](RU-UO-Commands-13#entry-api-uo-getmana) · [English](EN-UO-Commands-10#entry-api-uo-getmana) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getmana) · [Français](FR-UO-Commands-11#entry-api-uo-getmana) · [Italiano](IT-UO-Commands-11#entry-api-uo-getmana) · [Español](ES-UO-Commands-11#entry-api-uo-getmana) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getmana) · [日本語](JA-UO-Commands-12#entry-api-uo-getmana) · [한국어](KO-UO-Commands-11#entry-api-uo-getmana)

<a name="entry-api-uo-getmana-uogetmana"></a>
## UO.GetMana

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getmana-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetMana();
dynamic UO.GetMana(object? objID);
```

Читає ману з локальної моделі.

<a name="entry-api-uo-getmana-параметри"></a>
### Параметри

- `objID` — Необов'язковий об'єкт у показаних формах: serial числом/hex-рядком, self, lasttarget або зареєстроване ім'я AddObject. Це не type. Без аргументу читається self. Невідомий текст у деяких формах викликає помилку перетворення; перевіряйте ім'я перед викликом.

<a name="entry-api-uo-getmana-повернене-значення"></a>
### Повернене значення

int — значення поля Mana, не відсоток і не bool. 0 буває справжнім значенням або ознакою відсутніх даних. Нульовий максимум не можна використовувати як дільник. У чужого mobile значення можуть бути невідомі. HP/HitsMax можуть містити відносну шкалу сервера замість точних очок. HP=0 не доводить смерть; для цього є Dead/IsDead.

<a name="entry-api-uo-getmana-поведінка"></a>
### Поведінка

- Команда не відкриває status і не вимагає оновлення сервера. Клієнт лише читає вже завантажені дані. Не змінює характеристики та не відправляє пакети.
- Результат – окреме читання. Світ може змінитися між Exists та наступним викликом; Кілька запитів не утворюють атомарний знімок.
- Під час читання об'єкта World.Get відкидає відсутній або IsDestroyed і виходить 0. HP/HitsMax читаються в Entity, включаючи предмети з цими полями; Mana/Stamina – тільки у Mobile. Без аргументу читається self. Однойменний варіант без параметрів не обов'язково має варіант з ID: дивіться сигнатури.
- Читання без аргументів теж повертає 0 для відсутнього чи знищеного Player. Це стосується і прямих Mana/Stamina та їх максимумів, а не тільки форм через World.Get. Присутній мертвий персонаж може зберігати значення.

<a name="entry-api-uo-getmana-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getmana-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetMana();
UO.Print("GetMana: " + Convert.ToString(result));
```

<a name="entry-api-uo-getmana-1-вивести-значення-свого-персонажа---прямий-скрипт"></a>
#### 1. Вивести значення свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Виклик без аргументів читає self. value зберігає одне число, Convert.ToString перетворює його лише повідомлення.

```csharp
var value = UO.GetMana();
UO.Print("GetMana: " + Convert.ToString(value));
```

<a name="entry-api-uo-getmana-2-застосувати-значення-у-перевірці-чи-розрахунку--функція-сценарію"></a>
#### 2. Застосувати значення у перевірці чи розрахунку – функція сценарію

**Параметри та порядок виконання:**

- Показано прикладний поріг або розрахунок цього поля. Числа в умові – налаштування прикладу, не межі сервера. Перед розподілом на максимум перевіряється його позитивність.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetMana();
    if (Truth(value >= 10))
    {
        UO.Print("At least ten mana points are known");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getmana-3-повна-допоміжна-функція-readvalue---клас-сценарію"></a>
#### 3. Повна допоміжна функція ReadValue - клас сценарію

**Параметри та порядок виконання:**

- lasttarget - раніше вибраний об'єкт; Exists перевіряє наявність. obj - єдиний параметр ReadValue. Функція повертає кількість команди без змін та наведена повністю.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetMana(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getmana-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getmana-uogetmana--uogetmana"></a>
#### `UO.GetMana()` — `UO.GetMana()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMana]`](Runtime-Helpers-9#helper-99588d78f0b610ed).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`](Runtime-Helpers-3#helper-3233fd8bd13bf59f): `bridge.Mana`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Mana
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<a name="entry-api-uo-getmana-uogetmanaobjid--uogetmanaany"></a>
#### `UO.GetMana(objID)` — `UO.GetMana(Any)`

**Параметри:** `objID` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-8#helper-80354b79a52f9eac).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMana`](Runtime-Helpers-1#helper-155ae2b4d7d0e9b1): `bridge.GetMana(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`](Runtime-Helpers-3#helper-3233fd8bd13bf59f): `bridge.Mana`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getmana": return new InjectionValue(arguments.Length > 0 ? bridge.GetMana(Arg(0)) : bridge.Mana);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getmapcell"></a>

[Українська](UO-Commands-13#entry-api-uo-getmapcell) · [Русский](RU-UO-Commands-13#entry-api-uo-getmapcell) · [English](EN-UO-Commands-10#entry-api-uo-getmapcell) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getmapcell) · [Français](FR-UO-Commands-11#entry-api-uo-getmapcell) · [Italiano](IT-UO-Commands-11#entry-api-uo-getmapcell) · [Español](ES-UO-Commands-11#entry-api-uo-getmapcell) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getmapcell) · [日本語](JA-UO-Commands-12#entry-api-uo-getmapcell) · [한국어](KO-UO-Commands-11#entry-api-uo-getmapcell)

<a name="entry-api-uo-getmapcell-uogetmapcell"></a>
## UO.GetMapCell

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getmapcell-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetMapCell(object? x, object? y, object? worldNum);
```

Читає graphic, висоту та прапори землі в одній клітці карти.

<a name="entry-api-uo-getmapcell-параметри"></a>
### Параметри

- `x` — Світова координата X клітинки поточної карти, не встановлена ​​в гампі.
- `y` — Світова координата Y клітини поточної картки.
- `worldNum` - Номер карти/фасета; використовуйте UO.WorldNum(). Читається лише поточна завантажена картка.

<a name="entry-api-uo-getmapcell-повернене-значення"></a>
### Повернене значення

Array з трьох int: [0] graphic/type землі, [1] світова Z основи land, [2] молодші 32 бита прапорів tiledata. Недоступна клітка або інша карта дають порожній Array. Це не serial, bool або Pascal record; не використовуйте поля .Tile/.Z. Для кількості полів викликайте ArrayLength(cell).

<a name="entry-api-uo-getmapcell-поведінка"></a>
### Поведінка

- Команда читає локальну карту та не запускає рух або target. Клітина поза розмірами карти не підміняється клітиною сусіднього стовпця.
- Висота Z, graphic/type, колір hue, прапори та шар екіпіровки мають різний сенс. Нульовий graphic або Z = 0 можуть бути допустимими даними; перевіряйте форму результату.

<a name="entry-api-uo-getmapcell-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getmapcell-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetMapCell(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getmapcell-1-прочитати-землю-під-персонажем---прямий-скрипт"></a>
#### 1. Прочитати землю під персонажем - прямий скрипт

**Параметри та порядок виконання:**

- X/Y беруться у self, WorldNum - поточна карта. cell зберігає всі поля одного дзвінка.
- Індекси починаються з 0. cell[1] - висота, а не ознака успішного пошуку; порожній масив перевіряється до індексації.

```csharp
var cell = UO.GetMapCell(UO.GetX(), UO.GetY(), UO.WorldNum());
if (Truth(ArrayLength(cell) == 3))
{
    UO.Print("Type: " + Convert.ToString(cell[0]));
    UO.Print("Land Z: " + Convert.ToString(cell[1]));
    UO.Print("Flags: " + Convert.ToString(cell[2]));
}
else
{
    UO.Print("Map cell unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getmapcell-2-порівняти-дві-сусідні-клітини--функція-сценарію"></a>
#### 2. Порівняти дві сусідні клітини – функція сценарію

**Параметри та порядок виконання:**

- Другий виклик читає клітинку на схід, обидва використовують одну карту.
- Різниця висот землі не доводить прохідність: стіни, статики та інші об'єкти перевіряються окремо.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var here = UO.GetMapCell(x, y, map);
    var east = UO.GetMapCell(x + 1, y, map);
    if (Truth(ArrayLength(here) == 3) && Truth(ArrayLength(east) == 3))
    {
        UO.Print("Land difference: " + Convert.ToString(east[1] - here[1]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getmapcell-3-порівняти-основу-землі-із-середньою-поверхнею--клас-сценарію"></a>
#### 3. Порівняти основу землі із середньою поверхнею — клас сценарію

**Параметри та порядок виконання:**

- GetMapCell читає Land.Z; GetSurfaceZ читає Land.AverageZ.
- Обидва значення є заввишки. На похилій землі можуть відрізнятися; це не висота статі будинку.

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
        var cell = UO.GetMapCell(x, y, map);
        if (Truth(ArrayLength(cell) == 3))
        {
            var average = UO.GetSurfaceZ(x, y, map);
            UO.Print("Base: " + Convert.ToString(cell[1]) + ", average: " + Convert.ToString(average));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getmapcell-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getmapcell-uogetmapcellx-y-worldnum--uogetmapcellanyanyany"></a>
#### `UO.GetMapCell(x, y, worldNum)` — `UO.GetMapCell(Any,Any,Any)`

**Параметри:** `x` (Any), `y` (Any), `worldNum` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-3#helper-3dea6746a82d7400).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile`](Runtime-Helpers-C#helper-cf7e778e683274b1): `bridge.GetLandscapeTile(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getmapcell":

                    return new InjectionValue(bridge.GetLandscapeTile(Arg(0), Arg(1), Arg(2))

                        .Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getmaxhp"></a>

[Українська](UO-Commands-13#entry-api-uo-getmaxhp) · [Русский](RU-UO-Commands-13#entry-api-uo-getmaxhp) · [English](EN-UO-Commands-10#entry-api-uo-getmaxhp) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getmaxhp) · [Français](FR-UO-Commands-11#entry-api-uo-getmaxhp) · [Italiano](IT-UO-Commands-11#entry-api-uo-getmaxhp) · [Español](ES-UO-Commands-11#entry-api-uo-getmaxhp) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getmaxhp) · [日本語](JA-UO-Commands-12#entry-api-uo-getmaxhp) · [한국어](KO-UO-Commands-11#entry-api-uo-getmaxhp)

<a name="entry-api-uo-getmaxhp-uogetmaxhp"></a>
## UO.GetMaxHP

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getmaxhp-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetMaxHP();
int UO.GetMaxHP(object? id);
```

Читає максимальне здоров'я із локальної моделі.

<a name="entry-api-uo-getmaxhp-параметри"></a>
### Параметри

- `id` — Необов'язковий об'єкт у показаних формах: serial числом/hex-рядком, self, lasttarget або зареєстроване ім'я AddObject. Це не type. Без аргументу читається self. Невідомий текст у деяких формах викликає помилку перетворення; перевіряйте ім'я перед викликом.

<a name="entry-api-uo-getmaxhp-повернене-значення"></a>
### Повернене значення

int — значення поля HitsMax, не відсоток і не bool. 0 буває справжнім значенням або ознакою відсутніх даних. Нульовий максимум не можна використовувати як дільник. У чужого mobile значення можуть бути невідомі. HP/HitsMax можуть містити відносну шкалу сервера замість точних очок. HP=0 не доводить смерть; для цього є Dead/IsDead.

<a name="entry-api-uo-getmaxhp-поведінка"></a>
### Поведінка

- Команда не відкриває status і не вимагає оновлення сервера. Клієнт лише читає вже завантажені дані. Не змінює характеристики та не відправляє пакети.
- Результат – окреме читання. Світ може змінитися між Exists та наступним викликом; Кілька запитів не утворюють атомарний знімок.
- Під час читання об'єкта World.Get відкидає відсутній або IsDestroyed і виходить 0. HP/HitsMax читаються в Entity, включаючи предмети з цими полями; Mana/Stamina – тільки у Mobile. Без аргументу читається self. Однойменний варіант без параметрів не обов'язково має варіант з ID: дивіться сигнатури.
- Читання без аргументів теж повертає 0 для відсутнього чи знищеного Player. Це стосується і прямих Mana/Stamina та їх максимумів, а не тільки форм через World.Get. Присутній мертвий персонаж може зберігати значення.

<a name="entry-api-uo-getmaxhp-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getmaxhp-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetMaxHP();
UO.Print("GetMaxHP: " + Convert.ToString(result));
```

<a name="entry-api-uo-getmaxhp-1-вивести-значення-свого-персонажа---прямий-скрипт"></a>
#### 1. Вивести значення свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Виклик без аргументів читає self. value зберігає одне число, Convert.ToString перетворює його лише повідомлення.

```csharp
var value = UO.GetMaxHP();
UO.Print("GetMaxHP: " + Convert.ToString(value));
```

<a name="entry-api-uo-getmaxhp-2-застосувати-значення-у-перевірці-чи-розрахунку--функція-сценарію"></a>
#### 2. Застосувати значення у перевірці чи розрахунку – функція сценарію

**Параметри та порядок виконання:**

- Показано прикладний поріг або розрахунок цього поля. Числа в умові – налаштування прикладу, не межі сервера. Перед розподілом на максимум перевіряється його позитивність.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetMaxHP();
    if (Truth(value > 0))
    {
        UO.Print("Known HP percent: " + Convert.ToString(UO.GetHP() * 100 / value));
    }
    else
    {
        UO.Print("HP maximum unavailable");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getmaxhp-3-повна-допоміжна-функція-readvalue---клас-сценарію"></a>
#### 3. Повна допоміжна функція ReadValue - клас сценарію

**Параметри та порядок виконання:**

- lasttarget - раніше вибраний об'єкт; Exists перевіряє наявність. obj - єдиний параметр ReadValue. Функція повертає кількість команди без змін та наведена повністю.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetMaxHP(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getmaxhp-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getmaxhp-uogetmaxhp--uogetmaxhp"></a>
#### `UO.GetMaxHP()` — `UO.GetMaxHP()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetMaxHP`](Runtime-Helpers-E#helper-ebc128cac63c03e4).
- [`InjectionScript.Runtime.InjectionApiUO.GetMaxHP`](Runtime-Helpers-B#helper-bcc512da59f1e98f): `GetMaxHP("self")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetMaxHP() => GetMaxHP("self");
```

<a name="entry-api-uo-getmaxhp-uogetmaxhpid--uogetmaxhpany"></a>
#### `UO.GetMaxHP(id)` — `UO.GetMaxHP(Any)`

**Параметри:** `id` (Any/Integer/String)

**Результат:** `int` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-2#helper-219b571561e31f7c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getmaxhp": return new InjectionValue(bridge.GetMaxHP(Arg(0, bridge.Self)));
```

<a name="entry-api-uo-getmaxhp-uogetmaxhpid--uogetmaxhpinteger"></a>
#### `UO.GetMaxHP(id)` — `UO.GetMaxHP(Integer)`

**Параметри:** `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetMaxHP`](Runtime-Helpers-9#helper-9e920aba57bdf223).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetMaxHP(int id) => bridge.GetMaxHP(id);
```

<a name="entry-api-uo-getmaxhp-uogetmaxhpid--uogetmaxhpstring"></a>
#### `UO.GetMaxHP(id)` — `UO.GetMaxHP(String)`

**Параметри:** `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetMaxHP`](Runtime-Helpers-B#helper-bcc512da59f1e98f).
- [`InjectionScript.Runtime.InjectionApiUO.GetMaxHP`](Runtime-Helpers-9#helper-9e920aba57bdf223): `GetMaxHP(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetMaxHP(string id) => GetMaxHP(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getmaxlife"></a>

[Українська](UO-Commands-13#entry-api-uo-getmaxlife) · [Русский](RU-UO-Commands-13#entry-api-uo-getmaxlife) · [English](EN-UO-Commands-10#entry-api-uo-getmaxlife) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getmaxlife) · [Français](FR-UO-Commands-11#entry-api-uo-getmaxlife) · [Italiano](IT-UO-Commands-11#entry-api-uo-getmaxlife) · [Español](ES-UO-Commands-11#entry-api-uo-getmaxlife) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getmaxlife) · [日本語](JA-UO-Commands-12#entry-api-uo-getmaxlife) · [한국어](KO-UO-Commands-11#entry-api-uo-getmaxlife)

<a name="entry-api-uo-getmaxlife-uogetmaxlife"></a>
## UO.GetMaxLife

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getmaxlife-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetMaxLife();
```

Читає максимальне здоров'я із локальної моделі.

<a name="entry-api-uo-getmaxlife-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getmaxlife-повернене-значення"></a>
### Повернене значення

int — значення поля HitsMax, не відсоток і не bool. 0 буває справжнім значенням або ознакою відсутніх даних. Нульовий максимум не можна використовувати як дільник. У чужого mobile значення можуть бути невідомі. HP/HitsMax можуть містити відносну шкалу сервера замість точних очок. HP=0 не доводить смерть; для цього є Dead/IsDead.

<a name="entry-api-uo-getmaxlife-поведінка"></a>
### Поведінка

- Команда не відкриває status і не вимагає оновлення сервера. Клієнт лише читає вже завантажені дані. Не змінює характеристики та не відправляє пакети.
- Результат – окреме читання. Світ може змінитися між Exists та наступним викликом; Кілька запитів не утворюють атомарний знімок.
- Під час читання об'єкта World.Get відкидає відсутній або IsDestroyed і виходить 0. HP/HitsMax читаються в Entity, включаючи предмети з цими полями; Mana/Stamina – тільки у Mobile. Без аргументу читається self. Однойменний варіант без параметрів не обов'язково має варіант з ID: дивіться сигнатури.
- Читання без аргументів теж повертає 0 для відсутнього чи знищеного Player. Це стосується і прямих Mana/Stamina та їх максимумів, а не тільки форм через World.Get. Присутній мертвий персонаж може зберігати значення.

<a name="entry-api-uo-getmaxlife-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getmaxlife-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetMaxLife();
UO.Print("GetMaxLife: " + Convert.ToString(result));
```

<a name="entry-api-uo-getmaxlife-1-вивести-значення-свого-персонажа---прямий-скрипт"></a>
#### 1. Вивести значення свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Виклик без аргументів читає self. value зберігає одне число, Convert.ToString перетворює його лише повідомлення.

```csharp
var value = UO.GetMaxLife();
UO.Print("GetMaxLife: " + Convert.ToString(value));
```

<a name="entry-api-uo-getmaxlife-2-застосувати-значення-у-перевірці-чи-розрахунку--функція-сценарію"></a>
#### 2. Застосувати значення у перевірці чи розрахунку – функція сценарію

**Параметри та порядок виконання:**

- Показано прикладний поріг або розрахунок цього поля. Числа в умові – налаштування прикладу, не межі сервера. Перед розподілом на максимум перевіряється його позитивність.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetMaxLife();
    if (Truth(value > 0))
    {
        UO.Print("Known HP percent: " + Convert.ToString(UO.GetHP() * 100 / value));
    }
    else
    {
        UO.Print("HP maximum unavailable");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getmaxlife-3-повна-допоміжна-функція-readvalue---клас-сценарію"></a>
#### 3. Повна допоміжна функція ReadValue - клас сценарію

**Параметри та порядок виконання:**

- У цього імені немає форми з ID. ReadValue без параметрів читає self; два дзвінки розділені UO.Wait(1000). Порівняння двох знімків може пропустити проміжні зміни.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.GetMaxLife();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getmaxlife-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getmaxlife-uogetmaxlife--uogetmaxlife"></a>
#### `UO.GetMaxLife()` — `UO.GetMaxLife()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxLife]`](Runtime-Helpers-2#helper-2f88967e5a13c513).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetMaxHP(bridge.Self)
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getmaxmana"></a>

[Українська](UO-Commands-13#entry-api-uo-getmaxmana) · [Русский](RU-UO-Commands-13#entry-api-uo-getmaxmana) · [English](EN-UO-Commands-10#entry-api-uo-getmaxmana) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getmaxmana) · [Français](FR-UO-Commands-11#entry-api-uo-getmaxmana) · [Italiano](IT-UO-Commands-11#entry-api-uo-getmaxmana) · [Español](ES-UO-Commands-11#entry-api-uo-getmaxmana) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getmaxmana) · [日本語](JA-UO-Commands-12#entry-api-uo-getmaxmana) · [한국어](KO-UO-Commands-11#entry-api-uo-getmaxmana)

<a name="entry-api-uo-getmaxmana-uogetmaxmana"></a>
## UO.GetMaxMana

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getmaxmana-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetMaxMana();
dynamic UO.GetMaxMana(object? objID);
```

Читає максимальну ману із локальної моделі.

<a name="entry-api-uo-getmaxmana-параметри"></a>
### Параметри

- `objID` — Необов'язковий об'єкт у показаних формах: serial числом/hex-рядком, self, lasttarget або зареєстроване ім'я AddObject. Це не type. Без аргументу читається self. Невідомий текст у деяких формах викликає помилку перетворення; перевіряйте ім'я перед викликом.

<a name="entry-api-uo-getmaxmana-повернене-значення"></a>
### Повернене значення

int — значення поля ManaMax, не відсоток і не bool. 0 буває справжнім значенням або ознакою відсутніх даних. Нульовий максимум не можна використовувати як дільник. У чужого mobile значення можуть бути невідомі. HP/HitsMax можуть містити відносну шкалу сервера замість точних очок. HP=0 не доводить смерть; для цього є Dead/IsDead.

<a name="entry-api-uo-getmaxmana-поведінка"></a>
### Поведінка

- Команда не відкриває status і не вимагає оновлення сервера. Клієнт лише читає вже завантажені дані. Не змінює характеристики та не відправляє пакети.
- Результат – окреме читання. Світ може змінитися між Exists та наступним викликом; Кілька запитів не утворюють атомарний знімок.
- Під час читання об'єкта World.Get відкидає відсутній або IsDestroyed і виходить 0. HP/HitsMax читаються в Entity, включаючи предмети з цими полями; Mana/Stamina – тільки у Mobile. Без аргументу читається self. Однойменний варіант без параметрів не обов'язково має варіант з ID: дивіться сигнатури.
- Читання без аргументів теж повертає 0 для відсутнього чи знищеного Player. Це стосується і прямих Mana/Stamina та їх максимумів, а не тільки форм через World.Get. Присутній мертвий персонаж може зберігати значення.

<a name="entry-api-uo-getmaxmana-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getmaxmana-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetMaxMana();
UO.Print("GetMaxMana: " + Convert.ToString(result));
```

<a name="entry-api-uo-getmaxmana-1-вивести-значення-свого-персонажа---прямий-скрипт"></a>
#### 1. Вивести значення свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Виклик без аргументів читає self. value зберігає одне число, Convert.ToString перетворює його лише повідомлення.

```csharp
var value = UO.GetMaxMana();
UO.Print("GetMaxMana: " + Convert.ToString(value));
```

<a name="entry-api-uo-getmaxmana-2-застосувати-значення-у-перевірці-чи-розрахунку--функція-сценарію"></a>
#### 2. Застосувати значення у перевірці чи розрахунку – функція сценарію

**Параметри та порядок виконання:**

- Показано прикладний поріг або розрахунок цього поля. Числа в умові – налаштування прикладу, не межі сервера. Перед розподілом на максимум перевіряється його позитивність.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetMaxMana();
    if (Truth(value > 0))
    {
        UO.Print("Mana percent: " + Convert.ToString(UO.Mana() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getmaxmana-3-повна-допоміжна-функція-readvalue---клас-сценарію"></a>
#### 3. Повна допоміжна функція ReadValue - клас сценарію

**Параметри та порядок виконання:**

- lasttarget - раніше вибраний об'єкт; Exists перевіряє наявність. obj - єдиний параметр ReadValue. Функція повертає кількість команди без змін та наведена повністю.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetMaxMana(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getmaxmana-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getmaxmana-uogetmaxmana--uogetmaxmana"></a>
#### `UO.GetMaxMana()` — `UO.GetMaxMana()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxMana]`](Runtime-Helpers-0#helper-0d404dcbaea10516).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxMana`](Runtime-Helpers-7#helper-761d2d1a6c5d63f8): `bridge.MaxMana`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxMana
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<a name="entry-api-uo-getmaxmana-uogetmaxmanaobjid--uogetmaxmanaany"></a>
#### `UO.GetMaxMana(objID)` — `UO.GetMaxMana(Any)`

**Параметри:** `objID` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-C#helper-c35942ad08c6c1e4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxMana`](Runtime-Helpers-B#helper-bf70d11a7da50361): `bridge.GetMaxMana(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getmaxmana": return new InjectionValue(bridge.GetMaxMana(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getmaxstam"></a>

[Українська](UO-Commands-13#entry-api-uo-getmaxstam) · [Русский](RU-UO-Commands-13#entry-api-uo-getmaxstam) · [English](EN-UO-Commands-10#entry-api-uo-getmaxstam) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getmaxstam) · [Français](FR-UO-Commands-12#entry-api-uo-getmaxstam) · [Italiano](IT-UO-Commands-11#entry-api-uo-getmaxstam) · [Español](ES-UO-Commands-11#entry-api-uo-getmaxstam) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getmaxstam) · [日本語](JA-UO-Commands-12#entry-api-uo-getmaxstam) · [한국어](KO-UO-Commands-12#entry-api-uo-getmaxstam)

<a name="entry-api-uo-getmaxstam-uogetmaxstam"></a>
## UO.GetMaxStam

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getmaxstam-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetMaxStam();
dynamic UO.GetMaxStam(object? objID);
```

Читає максимальну витривалість із локальної моделі.

<a name="entry-api-uo-getmaxstam-параметри"></a>
### Параметри

- `objID` — Необов'язковий об'єкт у показаних формах: serial числом/hex-рядком, self, lasttarget або зареєстроване ім'я AddObject. Це не type. Без аргументу читається self. Невідомий текст у деяких формах викликає помилку перетворення; перевіряйте ім'я перед викликом.

<a name="entry-api-uo-getmaxstam-повернене-значення"></a>
### Повернене значення

int — значення поля StaminaMax, не відсоток і не bool. 0 буває справжнім значенням або ознакою відсутніх даних. Нульовий максимум не можна використовувати як дільник. У чужого mobile значення можуть бути невідомі. HP/HitsMax можуть містити відносну шкалу сервера замість точних очок. HP=0 не доводить смерть; для цього є Dead/IsDead.

<a name="entry-api-uo-getmaxstam-поведінка"></a>
### Поведінка

- Команда не відкриває status і не вимагає оновлення сервера. Клієнт лише читає вже завантажені дані. Не змінює характеристики та не відправляє пакети.
- Результат – окреме читання. Світ може змінитися між Exists та наступним викликом; Кілька запитів не утворюють атомарний знімок.
- Під час читання об'єкта World.Get відкидає відсутній або IsDestroyed і виходить 0. HP/HitsMax читаються в Entity, включаючи предмети з цими полями; Mana/Stamina – тільки у Mobile. Без аргументу читається self. Однойменний варіант без параметрів не обов'язково має варіант з ID: дивіться сигнатури.
- Читання без аргументів теж повертає 0 для відсутнього чи знищеного Player. Це стосується і прямих Mana/Stamina та їх максимумів, а не тільки форм через World.Get. Присутній мертвий персонаж може зберігати значення.

<a name="entry-api-uo-getmaxstam-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getmaxstam-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetMaxStam();
UO.Print("GetMaxStam: " + Convert.ToString(result));
```

<a name="entry-api-uo-getmaxstam-1-вивести-значення-свого-персонажа---прямий-скрипт"></a>
#### 1. Вивести значення свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Виклик без аргументів читає self. value зберігає одне число, Convert.ToString перетворює його лише повідомлення.

```csharp
var value = UO.GetMaxStam();
UO.Print("GetMaxStam: " + Convert.ToString(value));
```

<a name="entry-api-uo-getmaxstam-2-застосувати-значення-у-перевірці-чи-розрахунку--функція-сценарію"></a>
#### 2. Застосувати значення у перевірці чи розрахунку – функція сценарію

**Параметри та порядок виконання:**

- Показано прикладний поріг або розрахунок цього поля. Числа в умові – налаштування прикладу, не межі сервера. Перед розподілом на максимум перевіряється його позитивність.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetMaxStam();
    if (Truth(value > 0))
    {
        UO.Print("Stamina percent: " + Convert.ToString(UO.Stamina() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getmaxstam-3-повна-допоміжна-функція-readvalue---клас-сценарію"></a>
#### 3. Повна допоміжна функція ReadValue - клас сценарію

**Параметри та порядок виконання:**

- lasttarget - раніше вибраний об'єкт; Exists перевіряє наявність. obj - єдиний параметр ReadValue. Функція повертає кількість команди без змін та наведена повністю.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetMaxStam(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getmaxstam-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getmaxstam-uogetmaxstam--uogetmaxstam"></a>
#### `UO.GetMaxStam()` — `UO.GetMaxStam()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxStam]`](Runtime-Helpers-5#helper-58123b27b6ce1d07).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina`](Runtime-Helpers-A#helper-a792123dee121e06): `bridge.MaxStamina`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxStamina
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<a name="entry-api-uo-getmaxstam-uogetmaxstamobjid--uogetmaxstamany"></a>
#### `UO.GetMaxStam(objID)` — `UO.GetMaxStam(Any)`

**Параметри:** `objID` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-2#helper-23e6ac3843073b71).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxStamina`](Runtime-Helpers-F#helper-f3d033d016b3d9e6): `bridge.GetMaxStamina(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getmaxstam": return new InjectionValue(bridge.GetMaxStamina(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getmaxstamina"></a>

[Українська](UO-Commands-13#entry-api-uo-getmaxstamina) · [Русский](RU-UO-Commands-13#entry-api-uo-getmaxstamina) · [English](EN-UO-Commands-10#entry-api-uo-getmaxstamina) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getmaxstamina) · [Français](FR-UO-Commands-12#entry-api-uo-getmaxstamina) · [Italiano](IT-UO-Commands-11#entry-api-uo-getmaxstamina) · [Español](ES-UO-Commands-11#entry-api-uo-getmaxstamina) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getmaxstamina) · [日本語](JA-UO-Commands-12#entry-api-uo-getmaxstamina) · [한국어](KO-UO-Commands-12#entry-api-uo-getmaxstamina)

<a name="entry-api-uo-getmaxstamina-uogetmaxstamina"></a>
## UO.GetMaxStamina

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getmaxstamina-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetMaxStamina();
```

Читає максимальну витривалість із локальної моделі.

<a name="entry-api-uo-getmaxstamina-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getmaxstamina-повернене-значення"></a>
### Повернене значення

int — значення поля StaminaMax, не відсоток і не bool. 0 буває справжнім значенням або ознакою відсутніх даних. Нульовий максимум не можна використовувати як дільник. У чужого mobile значення можуть бути невідомі. HP/HitsMax можуть містити відносну шкалу сервера замість точних очок. HP=0 не доводить смерть; для цього є Dead/IsDead.

<a name="entry-api-uo-getmaxstamina-поведінка"></a>
### Поведінка

- Команда не відкриває status і не вимагає оновлення сервера. Клієнт лише читає вже завантажені дані. Не змінює характеристики та не відправляє пакети.
- Результат – окреме читання. Світ може змінитися між Exists та наступним викликом; Кілька запитів не утворюють атомарний знімок.
- Під час читання об'єкта World.Get відкидає відсутній або IsDestroyed і виходить 0. HP/HitsMax читаються в Entity, включаючи предмети з цими полями; Mana/Stamina – тільки у Mobile. Без аргументу читається self. Однойменний варіант без параметрів не обов'язково має варіант з ID: дивіться сигнатури.
- Читання без аргументів теж повертає 0 для відсутнього чи знищеного Player. Це стосується і прямих Mana/Stamina та їх максимумів, а не тільки форм через World.Get. Присутній мертвий персонаж може зберігати значення.

<a name="entry-api-uo-getmaxstamina-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getmaxstamina-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetMaxStamina();
UO.Print("GetMaxStamina: " + Convert.ToString(result));
```

<a name="entry-api-uo-getmaxstamina-1-вивести-значення-свого-персонажа---прямий-скрипт"></a>
#### 1. Вивести значення свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Виклик без аргументів читає self. value зберігає одне число, Convert.ToString перетворює його лише повідомлення.

```csharp
var value = UO.GetMaxStamina();
UO.Print("GetMaxStamina: " + Convert.ToString(value));
```

<a name="entry-api-uo-getmaxstamina-2-застосувати-значення-у-перевірці-чи-розрахунку--функція-сценарію"></a>
#### 2. Застосувати значення у перевірці чи розрахунку – функція сценарію

**Параметри та порядок виконання:**

- Показано прикладний поріг або розрахунок цього поля. Числа в умові – налаштування прикладу, не межі сервера. Перед розподілом на максимум перевіряється його позитивність.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetMaxStamina();
    if (Truth(value > 0))
    {
        UO.Print("Stamina percent: " + Convert.ToString(UO.Stamina() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getmaxstamina-3-повна-допоміжна-функція-readvalue---клас-сценарію"></a>
#### 3. Повна допоміжна функція ReadValue - клас сценарію

**Параметри та порядок виконання:**

- У цього імені немає форми з ID. ReadValue без параметрів читає self; два дзвінки розділені UO.Wait(1000). Порівняння двох знімків може пропустити проміжні зміни.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.GetMaxStamina();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getmaxstamina-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getmaxstamina-uogetmaxstamina--uogetmaxstamina"></a>
#### `UO.GetMaxStamina()` — `UO.GetMaxStamina()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxStamina]`](Runtime-Helpers-F#helper-fee04bd9e5187916).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina`](Runtime-Helpers-A#helper-a792123dee121e06): `bridge.MaxStamina`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxStamina
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getmaxweight"></a>

[Українська](UO-Commands-13#entry-api-uo-getmaxweight) · [Русский](RU-UO-Commands-14#entry-api-uo-getmaxweight) · [English](EN-UO-Commands-10#entry-api-uo-getmaxweight) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getmaxweight) · [Français](FR-UO-Commands-12#entry-api-uo-getmaxweight) · [Italiano](IT-UO-Commands-11#entry-api-uo-getmaxweight) · [Español](ES-UO-Commands-11#entry-api-uo-getmaxweight) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getmaxweight) · [日本語](JA-UO-Commands-12#entry-api-uo-getmaxweight) · [한국어](KO-UO-Commands-12#entry-api-uo-getmaxweight)

<a name="entry-api-uo-getmaxweight-uogetmaxweight"></a>
## UO.GetMaxWeight

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getmaxweight-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetMaxWeight();
```

Читає лічильник статусу свого персонажа: максимальна вага у stones.

<a name="entry-api-uo-getmaxweight-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getmaxweight-повернене-значення"></a>
### Повернене значення

int — максимальна вага в stones, 0..65535 у моделі клієнта. 0 може бути реальним значенням, відсутністю даних або відсутнім/знищеним Player. Ця кількість не bool, ID або type: 1 означає одну одиницю, а не успіх. Команда не перебирає об'єкти та не повертає масив.

<a name="entry-api-uo-getmaxweight-поведінка"></a>
### Поведінка

- Команда не сприймає аргументів. Використовуйте точні сигнатури вище.
- Читання в ігровому потоці бере Player. WeightMax, якщо поточний Player існує і не знищений; інакше 0. Екіпірування не перебирається, бонуси не перераховуються, статус не запитується, очікування поновлення немає. Присутня примара не дорівнює знищеному Player.
- MaxWeight читає кеш WeightMax. Власний статус type >= 5 задає серверну межу UInt16, навіть якщо вона дорівнює 0. Старий розширений статус обчислює його один раз під час прийому: протокол UO >= 5.0.0a — 7 * floor(Strength / 2) + 40; старіший - Strength * 4 + 25. Результат зберігається як UInt16; крайні значення обертаються за модулем 65536. Strength=101 дає відповідно 390 або 429. При окремій зміні Strength сам getter межа не перераховує.
- CharacterStatus перевіряє обов'язкове тіло до оновлення. Weight є у своєму розширеному статусі, слоти - з type 3, Luck - з type 4, серверний WeightMax - з type 5. Компактний/старий пакет без необов'язкового лічильника залишає його попередній кеш. Новий Player починає з нулів; дзвінок не доводить отримання свіжого статусу.
- Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди. C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.
- Кожен дзвінок читає локальні дані заново. Змінна зберігає знімок; окремі читання можуть отримати різні оновлення сервера. Ненульовий результат не перевіряє підключення. Нуль може бути значенням чи відсутністю даних.

<a name="entry-api-uo-getmaxweight-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getmaxweight-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetMaxWeight();
UO.Print("GetMaxWeight: " + Convert.ToString(result));
```

<a name="entry-api-uo-getmaxweight-1-вивести-збережений-лічильник---прямий-скрипт"></a>
#### 1. Вивести збережений лічильник - прямий скрипт

**Параметри та порядок виконання:**

- value зберігає один виклик без аргументів для свого персонажа; Convert.ToString форматує число для журналу, не змінюючи його значення.

```csharp
var value = UO.GetMaxWeight();
UO.Print("WeightMax: " + Convert.ToString(value));
```

<a name="entry-api-uo-getmaxweight-2-спостерігати-зміну--функція-сценарію"></a>
#### 2. Спостерігати зміну – функція сценарію

**Параметри та порядок виконання:**

- UO.Wait(500) поділяє before та after на 500 мілісекунд. difference може бути позитивною, нульовою або негативною; проміжні оновлення та зміна персонажа можуть бути пропущені. Пауза належить наприклад.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetMaxWeight();
    await Delay(500);
    var after = UO.GetMaxWeight();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getmaxweight-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- CanCarry(extra) отримує додаткову вагу в stones; 10 - приклад, не число стопок. Відкидає негативний extra, відсутність Player або maximum <= 0, читає поточну вагу та межу, потім повертає bool: true або false за extra <= maximum - current. Віднімання уникає переповнення current + extra. При перевантаженні результат false навіть для extra=0. Це локальна оцінка, не дозвіл сервера; Читання не атомарні, а нульова вага може бути невідомою.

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

        var current = UO.Weight();
        var maximum = UO.GetMaxWeight();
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
<a name="entry-api-uo-getmaxweight-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getmaxweight-uogetmaxweight--uogetmaxweight"></a>
#### `UO.GetMaxWeight()` — `UO.GetMaxWeight()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxWeight]`](Runtime-Helpers-7#helper-71dd229996974103).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxWeight`](Runtime-Helpers-3#helper-3b0194126ceaafa7): `bridge.MaxWeight`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxWeight
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getmenuitems"></a>

[Українська](UO-Commands-13#entry-api-uo-getmenuitems) · [Русский](RU-UO-Commands-14#entry-api-uo-getmenuitems) · [English](EN-UO-Commands-10#entry-api-uo-getmenuitems) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getmenuitems) · [Français](FR-UO-Commands-12#entry-api-uo-getmenuitems) · [Italiano](IT-UO-Commands-11#entry-api-uo-getmenuitems) · [Español](ES-UO-Commands-11#entry-api-uo-getmenuitems) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getmenuitems) · [日本語](JA-UO-Commands-12#entry-api-uo-getmenuitems) · [한국어](KO-UO-Commands-12#entry-api-uo-getmenuitems)

<a name="entry-api-uo-getmenuitems-uogetmenuitems"></a>
## UO.GetMenuItems

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getmenuitems-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetMenuItems(object? caption);
```

Читає пункти відкритого старого серверного меню.

<a name="entry-api-uo-getmenuitems-параметри"></a>
### Параметри

- `caption` — Підстроювання заголовка старого серверного меню; пошук OrdinalIgnoreCase. Порожній рядок відповідає будь-якому заголовку.

<a name="entry-api-uo-getmenuitems-повернене-значення"></a>
### Повернене значення

Array рядків. Рядки імен/описів пунктів GetBadNewbieItems. Відсутнє потрібне меню дає порожній масив.

<a name="entry-api-uo-getmenuitems-поведінка"></a>
### Поведінка

- Вибирається останнє не-Disposed меню з підрядком заголовка. Команда не відкриває меню, не ставить hook та не вибирає пункт. Це не контекстне меню та не звичайний серверний gump.
- Порядок відповідає пунктам моделі. Список є знімком; наступні зміни меню не оновлюють збережений масив.

<a name="entry-api-uo-getmenuitems-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getmenuitems-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetMenuItems("");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getmenuitems-1-вивести-всі-пункти---прямий-скрипт"></a>
#### 1. Вивести всі пункти - прямий скрипт

**Параметри та порядок виконання:**

- Порожній масив безпечно обробляється циклом.

```csharp
var items = UO.GetMenuItems("");
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getmenuitems-2-перший-пункт--функція-сценарію"></a>
#### 2. Перший пункт – функція сценарію

**Параметри та порядок виконання:**

- Індекс 0 читається лише після перевірки розміру.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetMenuItems("");
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getmenuitems-3-зберегти-знімок-перед-закриттям--клас-сценарію"></a>
#### 3. Зберегти знімок перед закриттям – клас сценарію

**Параметри та порядок виконання:**

- Масив залишається доступним після скасування серверного меню.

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
        var items = UO.GetMenuItems("");
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getmenuitems-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getmenuitems-uogetmenuitemscaption--uogetmenuitemsany"></a>
#### `UO.GetMenuItems(caption)` — `UO.GetMenuItems(Any)`

**Параметри:** `caption` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-6#helper-6d2cfed2c462cfe9).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetMenuItems(Text(0), false))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMenuItems`](Runtime-Helpers-0#helper-007451697e3063b0): `bridge.GetMenuItems(Text(0), false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getmenuitems": return StringArray(bridge.GetMenuItems(Text(0), false));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getmenuitemsex"></a>

[Українська](UO-Commands-13#entry-api-uo-getmenuitemsex) · [Русский](RU-UO-Commands-14#entry-api-uo-getmenuitemsex) · [English](EN-UO-Commands-11#entry-api-uo-getmenuitemsex) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getmenuitemsex) · [Français](FR-UO-Commands-12#entry-api-uo-getmenuitemsex) · [Italiano](IT-UO-Commands-11#entry-api-uo-getmenuitemsex) · [Español](ES-UO-Commands-11#entry-api-uo-getmenuitemsex) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getmenuitemsex) · [日本語](JA-UO-Commands-12#entry-api-uo-getmenuitemsex) · [한국어](KO-UO-Commands-12#entry-api-uo-getmenuitemsex)

<a name="entry-api-uo-getmenuitemsex-uogetmenuitemsex"></a>
## UO.GetMenuItemsEx

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getmenuitemsex-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetMenuItemsEx(object? caption);
```

Читає пункти відкритого старого серверного меню.

<a name="entry-api-uo-getmenuitemsex-параметри"></a>
### Параметри

- `caption` — Підстроювання заголовка старого серверного меню; пошук OrdinalIgnoreCase. Порожній рядок відповідає будь-якому заголовку.

<a name="entry-api-uo-getmenuitemsex-повернене-значення"></a>
### Повернене значення

Array рядків. Рядки graphicHex|hueHex|index|name, наприклад 0x0001|0x0000|1|choice. Відсутнє потрібне меню дає порожній масив.

<a name="entry-api-uo-getmenuitemsex-поведінка"></a>
### Поведінка

- Вибирається останнє не-Disposed меню з підрядком заголовка. Команда не відкриває меню, не ставить hook та не вибирає пункт. Це не контекстне меню та не звичайний серверний gump.
- Порядок відповідає пунктам моделі. Список є знімком; наступні зміни меню не оновлюють збережений масив.

<a name="entry-api-uo-getmenuitemsex-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getmenuitemsex-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetMenuItemsEx("");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getmenuitemsex-1-вивести-всі-пункти---прямий-скрипт"></a>
#### 1. Вивести всі пункти - прямий скрипт

**Параметри та порядок виконання:**

- Порожній масив безпечно обробляється циклом.

```csharp
var items = UO.GetMenuItemsEx("");
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getmenuitemsex-2-перший-пункт--функція-сценарію"></a>
#### 2. Перший пункт – функція сценарію

**Параметри та порядок виконання:**

- Індекс 0 читається лише після перевірки розміру.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetMenuItemsEx("");
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getmenuitemsex-3-зберегти-знімок-перед-закриттям--клас-сценарію"></a>
#### 3. Зберегти знімок перед закриттям – клас сценарію

**Параметри та порядок виконання:**

- Масив залишається доступним після скасування серверного меню.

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
        var items = UO.GetMenuItemsEx("");
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getmenuitemsex-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getmenuitemsex-uogetmenuitemsexcaption--uogetmenuitemsexany"></a>
#### `UO.GetMenuItemsEx(caption)` — `UO.GetMenuItemsEx(Any)`

**Параметри:** `caption` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-F#helper-fba3d54c9d334e2a).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetMenuItems(Text(0), true))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMenuItems`](Runtime-Helpers-0#helper-007451697e3063b0): `bridge.GetMenuItems(Text(0), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getmenuitemsex": return StringArray(bridge.GetMenuItems(Text(0), true));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getmobile"></a>

[Українська](UO-Commands-13#entry-api-uo-getmobile) · [Русский](RU-UO-Commands-14#entry-api-uo-getmobile) · [English](EN-UO-Commands-11#entry-api-uo-getmobile) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getmobile) · [Français](FR-UO-Commands-12#entry-api-uo-getmobile) · [Italiano](IT-UO-Commands-11#entry-api-uo-getmobile) · [Español](ES-UO-Commands-11#entry-api-uo-getmobile) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getmobile) · [日本語](JA-UO-Commands-12#entry-api-uo-getmobile) · [한국어](KO-UO-Commands-12#entry-api-uo-getmobile)

<a name="entry-api-uo-getmobile-uogetmobile"></a>
## UO.GetMobile

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getmobile-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetMobile(object? id);
```

Збирає компактний запис властивостей по одному ID.

<a name="entry-api-uo-getmobile-параметри"></a>
### Параметри

- `id` — Serial/ID конкретного об'єкта: int, десятковий/hex-рядок або встановлений аліас self, backpack, lasttarget, lastobject або ім'я AddObject. Це не graphic/type.

<a name="entry-api-uo-getmobile-повернене-значення"></a>
### Повернене значення

Array з 9 полів: [0] int serial, [1] string ім'я, [2] int X, [3] int Y, [4] int Z, [5] int HP, [6] int MaxHP, [7] int notoriety, [8] int напрям 0..7. Для невідомого ID масив теж має 9 полів: переданий ID зберігається, ім'я порожнє, недоступні числові властивості рівні 0. Це не повний Pascal record TMobile.

<a name="entry-api-uo-getmobile-поведінка"></a>
### Поведінка

- Читаються дані, які вже завантажені клієнтом. Команда не відкриває контейнер, не переміщає предмети та не завантажує об'єкти з усього сервера.
- Array - масив з індексами від 0. Зберігайте його у var, перевіряйте ArrayLength перед доступом. Елементи можуть зникнути зі світу після зйомки: перед дією перевіряйте Exists(serial).
- Наявність дев'яти полів не підтверджує існування персонажа; Використовуйте Exists. Команда сама не перевіряє, що ID належить саме Mobile. Для предмета можуть повернутися його ім'я/координати та нульові властивості персонажа.
- HP/MaxHP іншого персонажа залежать від надісланої сервером шкали. Z – висота, не шар екіпірування.

<a name="entry-api-uo-getmobile-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getmobile-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetMobile("self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getmobile-1-прочитати-імя-та-здоровя-свого-персонажа--прямий-скрипт"></a>
#### 1. Прочитати ім'я та здоров'я свого персонажа — прямий скрипт

**Параметри та порядок виконання:**

- ID=self. [1] - ім'я, [5]/[6] - поточні та максимальні HP, а не Mana.
- Масив має фіксовані дев'ять полів. Порожнє ім'я та 0/0 можливі до входу у світ.

```csharp
var mobile = UO.GetMobile("self");
UO.Print(mobile[1] + ": " + Convert.ToString(mobile[5]) + "/" + Convert.ToString(mobile[6]));
```

<a name="entry-api-uo-getmobile-2-прочитати-координати-обраного-персонажа--функція-сценарію"></a>
#### 2. Прочитати координати обраного персонажа – функція сценарію

**Параметри та порядок виконання:**

- lasttarget повинен вказувати на персонажа. [2]/[3]/[4] — X/Y/Z світу.
- Спочатку перевіряється наявність об'єкта. Якщо target – предмет у сумці, координати відносяться до його гампа.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        var mobile = UO.GetMobile(target);
        UO.Print(Convert.ToString(mobile[2]) + "," + Convert.ToString(mobile[3]) + "," + Convert.ToString(mobile[4]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getmobile-3-перевірити-стан-вибраного-класу-mobile---скрипт"></a>
#### 3. Перевірити стан вибраного класу Mobile - скрипт

**Параметри та порядок виконання:**

- [7] – значення notoriety, [8] – напрямок 0..7. Жодне поле не є type.
- Команда читає відомі дані, не спрямовує персонажа і не перемикає бойовий режим.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(target)))
        {
            var mobile = UO.GetMobile(target);
            UO.Print("Notoriety: " + Convert.ToString(mobile[7]));
            UO.Print("Direction: " + Convert.ToString(mobile[8]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getmobile-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getmobile-uogetmobileid--uogetmobileany"></a>
#### `UO.GetMobile(id)` — `UO.GetMobile(Any)`

**Параметри:** `id` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-A#helper-af1b3c5f8d25a804).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getmobile":

                {

                    int id = Arg(0);

                    return new InjectionValue(new[]

                    {

                        new InjectionValue(id), new InjectionValue(bridge.GetName(id)), new InjectionValue(bridge.GetX(id)),

                        new InjectionValue(bridge.GetY(id)), new InjectionValue(bridge.GetZ(id)), new InjectionValue(bridge.GetHP(id)),

                        new InjectionValue(bridge.GetMaxHP(id)), new InjectionValue(bridge.GetNotoriety(id)), new InjectionValue(bridge.GetDir(id))

                    });

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


