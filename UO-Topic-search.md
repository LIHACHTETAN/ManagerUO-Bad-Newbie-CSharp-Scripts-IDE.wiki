[Українська](UO-Topic-search) · [Русский](RU-UO-Topic-search) · [English](EN-UO-Topic-search) · [Deutsch](DE-UO-Topic-search) · [Français](FR-UO-Topic-search) · [Italiano](IT-UO-Topic-search) · [Español](ES-UO-Topic-search) · [繁體中文](ZH-TW-UO-Topic-search) · [日本語](JA-UO-Topic-search) · [한국어](KO-UO-Topic-search)

# Пошук об’єктів

[Головна](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [Команди UO](UO-API-by-Topic) · [За абеткою](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Мови](Languages)

Пошук предметів і істот за типом, відстанню, координатами та іншими умовами. Результатом може бути ідентифікатор, кількість або список. Значення «не знайдено» потрібно перевіряти за описом конкретної команди.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Пошук предметів | [UO.FindType](UO-Topic-search#uo-findtype) · [UO.FindTypeEx](UO-Topic-search#uo-findtypeex) · [UO.FindTypesArrayEx](UO-Topic-search#uo-findtypesarrayex) · [UO.FindAnyType](UO-Topic-search#uo-findanytype) |
| Пошук істот | [UO.FindMobile](UO-Topic-search#uo-findmobile) · [UO.FindType](UO-Topic-search#uo-findtype) |
| Пошук гравців | [UO.FindMobile](UO-Topic-search#uo-findmobile) · [UO.FindType](UO-Topic-search#uo-findtype) |
| Пошук NPC | [UO.FindMobile](UO-Topic-search#uo-findmobile) · [UO.FindType](UO-Topic-search#uo-findtype) |
| Пошук монстрів | [UO.FindMobile](UO-Topic-search#uo-findmobile) · [UO.FindType](UO-Topic-search#uo-findtype) |
| Пошук за ідентифікатором | [UO.Exists](UO-Topic-items#uo-exists) · [UO.GetSerial](UO-Topic-items#uo-getserial) |
| Пошук за типом | [UO.FindType](UO-Topic-search#uo-findtype) · [UO.FindTypeEx](UO-Topic-search#uo-findtypeex) · [UO.FindTypesArrayEx](UO-Topic-search#uo-findtypesarrayex) |
| Пошук за репутацією | [UO.FindByNotoriety](UO-Topic-search#uo-findbynotoriety) · [UO.FindNotoriety](UO-Topic-search#uo-findnotoriety) |
| Пошук за відстанню | [UO.FindDistance](UO-Topic-search#uo-finddistance) · [UO.FindType](UO-Topic-search#uo-findtype) |
| Пошук за координатами | [UO.FindAtCoord](UO-Topic-search#uo-findatcoord) |
| Пошук за висотою | [UO.FindVertical](UO-Topic-search#uo-findvertical) · [UO.FindType](UO-Topic-search#uo-findtype) |
| Пошук на землі | [UO.FindType](UO-Topic-search#uo-findtype) · [UO.CountGround](UO-Topic-search#uo-countground) |
| Пошук у контейнерах | [UO.FindTypeEx](UO-Topic-search#uo-findtypeex) · [UO.OpenContainer](UO-Topic-containers#uo-opencontainer) |
| Списки пошуку та результати | [UO.AddFindList](UO-Topic-search#uo-addfindlist) · [UO.FindList](UO-Topic-search#uo-findlist) · [UO.GetFindedList](UO-Topic-search#uo-getfindedlist) · [UO.GetFoundItems](UO-Topic-search#uo-getfounditems) · [UO.FindItem](UO-Topic-search#uo-finditem) · [UO.FindCount](UO-Topic-search#uo-findcount) · [UO.FindQuantity](UO-Topic-search#uo-findquantity) · [UO.FindFullQuantity](UO-Topic-search#uo-findfullquantity) |
| Списки ігнорування | [UO.Ignore](UO-Topic-search-Part-2#uo-ignore) · [UO.IgnoreOff](UO-Topic-search-Part-2#uo-ignoreoff) · [UO.IgnoreReset](UO-Topic-search-Part-2#uo-ignorereset) · [UO.AddIgnoreList](UO-Topic-search#uo-addignorelist) · [UO.SelectIgnoreList](UO-Topic-search-Part-2#uo-selectignorelist) |
| Виключені об’єкти | [UO.SetBadObject](UO-Topic-search-Part-2#uo-setbadobject) · [UO.ClearBadObjectList](UO-Topic-search#uo-clearbadobjectlist) |
| Виключені точки | [UO.SetBadLocation](UO-Topic-search-Part-2#uo-setbadlocation) · [UO.ClearBadLocationList](UO-Topic-search#uo-clearbadlocationlist) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Пошук предметів

[UO.FindType](UO-Topic-search#uo-findtype) · [UO.FindTypeEx](UO-Topic-search#uo-findtypeex) · [UO.FindTypesArrayEx](UO-Topic-search#uo-findtypesarrayex) · [UO.FindAnyType](UO-Topic-search#uo-findanytype) · [UO.FindAtCoord](UO-Topic-search#uo-findatcoord) · [UO.FindItem](UO-Topic-search#uo-finditem) · [UO.FindCount](UO-Topic-search#uo-findcount) · [UO.FindQuantity](UO-Topic-search#uo-findquantity) · [UO.FindFullQuantity](UO-Topic-search#uo-findfullquantity) · [UO.Count](UO-Topic-search#uo-count) · [UO.CountEx](UO-Topic-search#uo-countex) · [UO.CountGround](UO-Topic-search#uo-countground) · [UO.GetWorldItems](UO-Topic-search#uo-getworlditems) · [UO.GetFoundItems](UO-Topic-search#uo-getfounditems) · [UO.GetFindedList](UO-Topic-search#uo-getfindedlist)

### Пошук істот

[UO.FindMobile](UO-Topic-search#uo-findmobile) · [UO.FindMan](UO-Topic-search#uo-findman) · [UO.FindByNotoriety](UO-Topic-search#uo-findbynotoriety) · [UO.FindNotoriety](UO-Topic-search#uo-findnotoriety)

### Пошук за відстанню та висотою

[UO.FindDistance](UO-Topic-search#uo-finddistance) · [UO.FindVertical](UO-Topic-search#uo-findvertical)

### Списки пошуку та результати

[UO.AddFindList](UO-Topic-search#uo-addfindlist) · [UO.ClearFindList](UO-Topic-search#uo-clearfindlist) · [UO.DeleteFindList](UO-Topic-search#uo-deletefindlist) · [UO.FindList](UO-Topic-search#uo-findlist) · [UO.InfoFindList](UO-Topic-search-Part-2#uo-infofindlist) · [UO.MFGI](UO-Topic-search-Part-2#uo-mfgi)

### Списки ігнорування

[UO.Ignore](UO-Topic-search-Part-2#uo-ignore) · [UO.IgnoreOff](UO-Topic-search-Part-2#uo-ignoreoff) · [UO.IgnoreReset](UO-Topic-search-Part-2#uo-ignorereset) · [UO.AddIgnoreList](UO-Topic-search#uo-addignorelist) · [UO.ClearIgnoreList](UO-Topic-search#uo-clearignorelist) · [UO.DeleteIgnoreList](UO-Topic-search#uo-deleteignorelist) · [UO.SelectIgnoreList](UO-Topic-search-Part-2#uo-selectignorelist) · [UO.GetIgnoreList](UO-Topic-search#uo-getignorelist)

### Виключені об’єкти

[UO.SetBadObject](UO-Topic-search-Part-2#uo-setbadobject) · [UO.ClearBadObjectList](UO-Topic-search#uo-clearbadobjectlist)

### Виключені точки

[UO.SetBadLocation](UO-Topic-search-Part-2#uo-setbadlocation) · [UO.ClearBadLocationList](UO-Topic-search#uo-clearbadlocationlist)

## Приклади на тему

Нижче наведено короткі приклади. У повному описі кожної команди є параметри, результат, обмеження та кілька самостійних скриптів: прямий код, варіант із функцією та варіант із класом.

### UO.FindType

[Параметри, результат та всі сценарії](UO-Topic-search#uo-findtype)

```csharp
var gold = UO.FindType(0x0EED, -1, "backpack");
if (Truth(gold == ""))
{
    UO.Print("Gold was not found in the loaded backpack");
}
else
{
    UO.Print("Gold serial: " + gold);
    UO.Info(gold);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.FindFullQuantity

[Параметри, результат та всі сценарії](UO-Topic-search#uo-findfullquantity)

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindFullQuantity();
UO.Print(Convert.ToString(value));
```

## Частини довідника

[1](UO-Topic-search) · [2](UO-Topic-search-Part-2)

## Повний опис команд

---

<a name="uo-addfindlist"></a>
## UO.AddFindList

[Українська](UO-Topic-search#uo-addfindlist) · [Русский](RU-UO-Topic-search#uo-addfindlist) · [English](EN-UO-Topic-search#uo-addfindlist) · [Deutsch](DE-UO-Topic-search#uo-addfindlist) · [Français](FR-UO-Topic-search#uo-addfindlist) · [Italiano](IT-UO-Topic-search#uo-addfindlist) · [Español](ES-UO-Topic-search#uo-addfindlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-addfindlist) · [日本語](JA-UO-Topic-search#uo-addfindlist) · [한국어](KO-UO-Topic-search#uo-addfindlist)

<a name="uo-addfindlist-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.AddFindList(object? arg0, object? arg1);
void UO.AddFindList(object? arg0, object? arg1, object? arg2);
```

Додає правило type/hue до іменованого набору для UO.FindList. Набір дозволяє повторно шукати кілька видів предметів або тіл mobiles і задавати пріоритет типів порядку додавання.

<a name="uo-addfindlist-параметри"></a>
### Параметри

- `list` - Ім'я набору правил, наприклад "loot". Передавайте рядок без |: цей знак використовується всередині запису як роздільник. Реєстр імені не враховується. Це не serial контейнер та не масив знайдених предметів.
- `type` — Graphic/type предмета або body mobile, а не його serial. Зазвичай int 0..65535, включаючи 0x0EED; -1 або 0xFFFF означають будь-який type при пошуку. Вказуйте значення на запис. Декілька типів додаються окремими дзвінками.
- `color` — Hue предмета/тіла, не RGB. int 0..65535; 0 - звичайний hue 0, -1 або 0xFFFF - будь-який. У AddFindList пропуск color означає будь-який hue при пошуку.

<a name="uo-addfindlist-повернене-значення"></a>
### Повернене значення

void: значення, що повертається, немає. Не привласнюйте виклик змінною та не перевіряйте його на true/1. Стан визначень можна вивести UO.InfoFindList(); сам пошук запускається окремо через UO.FindList().

<a name="uo-addfindlist-поведінка"></a>
### Поведінка

- Визначення перебувають у стані даного скриптового runtime. Самостійний інший runtime має свій набір; закриття вікна IDE не є очищенням цих правил. Це не файл налаштувань та не список глобальних об'єктів гри.
- AddFindList дописує запис до кінця; повторення не видаляються. Для повторної підготовки свого набору спершу викликайте ClearFindList("ім'я"). Зміна визначень не очищає вже отримані FindItem/FindCount/GetFoundItems.
- Запис зберігає текстові поля. Числовий літерал "0x0EED" зберігається як "3821", рядок "0x0EED" - як "0x0EED". Пошук перетворює обидва варіанти на число, а DeleteFindList порівнює саме збережений текст. Використовуйте однакову форму при додаванні та видаленні.
- Невідоме ім'я в FindList не є порожнім зареєстрованим набором: двигун намагається розібрати його як список числових типів. Число ім'я викликає помилку перетворення. Після видалення останнього запису створіть новий набір до пошуку цього імені.
- Аргументи зберігаються одночасно; перевірка числового type/hue виконується при FindList. AddFindList не шукає, не переносить предмети і не додає serial у Ignore.

<a name="uo-addfindlist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-addfindlist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.AddFindList");
UO.AddFindList("simple_loot", 0x0EED);
```

<a name="uo-addfindlist-1-підготувати-власний-набір-видобутку-та-отримати-результати--прямий-скрипт"></a>
#### 1. Підготувати власний набір видобутку та отримати результати – прямий скрипт

**Параметри та порядок виконання:**

- 0x0EED - золото, 0x0F7A - другий graphic набору. За інших даних сервера замініть graphics. Повна процедура BuildLoot наведена вище.
- FindCount(item) читає кількість одиниць конкретного стека; GetFoundItems містить distinct serial. Жодного перенесення цей приклад не виконує.

```csharp
BuildLoot();
var first = UO.FindList("loot", "ground", 2, -1, false, 5, false);
if (Truth(first == ""))
{
    UO.Print("No matching loot nearby");
    return null;
}
var items = UO.GetFoundItems();
foreach (var item in items)
{
    UO.Print(UO.GetName(item) + " | stack: " + Convert.ToString(UO.FindCount(item)));
}

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addfindlist-2-шукати-тільки-предмет-потрібного-забарвлення-у-рюкзаку--функція-сценарію"></a>
#### 2. Шукати тільки предмет потрібного забарвлення у рюкзаку – функція сценарію

**Параметри та порядок виконання:**

- 0x0044 фільтрує hue; це не serial. backpack шукає прямий вміст рюкзака. AddObject зберігає вибраний об'єкт під ім'ям у цьому runtime.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearFindList("colored");
    UO.AddFindList("colored", 0x0EED, 0x0044);
    var first = UO.FindList("colored", "backpack");
    if (Truth(first != ""))
    {
        UO.AddObject("colored_item", first);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addfindlist-3-типи-тіл-та-кілька-значень-notoriety--клас-сценарію"></a>
#### 3. Типи тіл та кілька значень notoriety – клас сценарію

**Параметри та порядок виконання:**

- У кожному записі відсутній color означає будь-який hue. Рядок "5|6" дозволяє два коди notoriety; цей фільтр виключає звичайні Item. Пошук не атакує та не запускає Follow.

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
        UO.ClearFindList("watch");
        UO.AddFindList("watch", 0x0190);
        UO.AddFindList("watch", 0x0191);
        var nearby = UO.FindList("watch", "ground", 12, "5|6", true, 10);
        if (Truth(nearby != ""))
        {
            UO.AddObject("watched_mobile", nearby);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-addignorelist"></a>
## UO.AddIgnoreList

[Українська](UO-Topic-search#uo-addignorelist) · [Русский](RU-UO-Topic-search#uo-addignorelist) · [English](EN-UO-Topic-search#uo-addignorelist) · [Deutsch](DE-UO-Topic-search#uo-addignorelist) · [Français](FR-UO-Topic-search#uo-addignorelist) · [Italiano](IT-UO-Topic-search#uo-addignorelist) · [Español](ES-UO-Topic-search#uo-addignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-addignorelist) · [日本語](JA-UO-Topic-search#uo-addignorelist) · [한국어](KO-UO-Topic-search#uo-addignorelist)

<a name="uo-addignorelist-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.AddIgnoreList(object? arg0, object? arg1);
void UO.AddIgnoreList(object? arg0, object? arg1, object? arg2);
```

Готує іменований набір речей, які треба пропускати під час пошуку: наприклад, не підбирати золото або не вибирати речі певного кольору. Правило задається за type і hue, тому поширюється на всі відповідні об’єкти, включно з тими, що з’являться пізніше. Після налаштування ввімкніть набір через SelectIgnoreList.

<a name="uo-addignorelist-параметри"></a>
### Параметри

- `list` - Довільне непусте ім'я, наприклад "loot_skip". Ім'я не враховує регістру. Це не назва предмета, не serial контейнера і не назва FindList.
- `type` - Graphic/type предмета або body mobile. Наприклад 0x0EED — золото, 0x0191 — жіноче людське тіло. Число або числовий рядок ("0x0EED", "3821"); -1/інше негативне/0xFFFF - будь-який type. Значення більше 65535 неприпустимі. Для кількох type додайте кілька правил.
- `color` - Hue: 0 - тільки незабарвлені, 0x0044 - приклад точного кольору; негативне або 0xFFFF - будь-який. Значення більше 65535 неприпустимі. У Add за замовчуванням - 1. Type і hue всередині одного правила з'єднуються умовою І; різні правила - АБО.

<a name="uo-addignorelist-повернене-значення"></a>
### Повернене значення

void - значення немає. Використовуйте окремий рядок без var result = і без перевірки = true. Команда змінює локальний фільтр; не повертає кількість предметів і не надсилає серверу.

<a name="uo-addignorelist-поведінка"></a>
### Поведінка

- Додає до списку, вказаного ПЕРШИМ аргументом, незалежно від обраного списку. Повторна чисельно однакова пара не дублюється.
- Іменований список містить правила graphic/type + hue, а звичайний Ignore містить конкретні serial. Це різні фільтри: вони об'єднуються при підтримуючому їх пошуку. Об'єкти залишаються видимими та доступними прямому UseObject/MoveItem; це не Hide і не заборона дій.
- Ім'я списку не враховує регістр; пробіли з обох боків видаляються. Активний один іменований список, спочатку default. AddIgnoreList не вибирає його автоматично. SelectIgnoreList("") вимикає лише іменований фільтр.
- Правила діють нові пошуки, включаючи предмети, завантажені ПІСЛЯ їх додавання. Вже отриманий масив та попередній результат FindCount не перераховуються до нового пошуку. Не вибирайте список із правилом -1, -1, якщо не хочете виключити все.
- Фільтр враховують FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx та розширені вибірки GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, де його передбачено, обходить і serial, і type/hue. Повний перелік GetContent/GetEquipment, GetWorldItems() без аргументів та словесний FindMobile(Human, near, ...) не використовують ці правила.
- GetIgnoreList повертає тільки явно додані serial; рядки іменованого списку до цього масиву не входять. IgnoreReset очищає весь serial-фільтр, IgnoreOff(serial) знімає одне serial-виключення; іменовані правила зберігаються. ClearIgnoreList() без аргументів очищає обидва види.
- Стан належить загальному стану скриптів профілю клієнта; зміна впливає інші скрипти з цим станом. Установки входять у знімок, що зберігається. Після зміни правил інший скрипт може вже виконувати пошук зі знятим раніше знімком наступний пошук побачить оновлення.

<a name="uo-addignorelist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-addignorelist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.AddIgnoreList");
UO.AddIgnoreList("simple_skip", 0x0EED);
```

<a name="uo-addignorelist-1-пропускати-всі-чарки-золота-при-пошуку-на-землі---прямий-скрипт"></a>
#### 1. Пропускати всі чарки золота при пошуку на землі - прямий скрипт

**Параметри та порядок виконання:**

- loot_skip – назва набору. Пропущений color означає будь-який hue. FindType повертає hex-рядок ID або порожній рядок; тут результат зберігається під next_loot, а предмет не переміщується. Пошук землі може знайти і mobile.

```csharp
UO.AddIgnoreList("loot_skip", 0x0EED);
UO.SelectIgnoreList("loot_skip");
var item = UO.FindType(-1, -1, "ground");
if (Truth(item == ""))
{
    UO.Print("No unignored ground object found");
    return null;
}
UO.AddObject("next_loot", item);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addignorelist-2-виключити-лише-одне-забарвлення-роби--функція-сценарію"></a>
#### 2. Виключити лише одне забарвлення роби – функція сценарію

**Параметри та порядок виконання:**

- 0x1F03 - graphic роби; 0x0044 — приклад забарвлення, що захищається. Робу іншого hue пошук допускає. Це захист від вибору фільтруючим пошуком, не від прямого MoveItem за відомим ID.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddIgnoreList("keep_colored", 0x1F03, 0x0044);
    UO.SelectIgnoreList("keep_colored");
    var robe = UO.FindType(0x1F03, -1, "backpack");
    if (Truth(robe != ""))
    {
        UO.AddObject("candidate_robe", robe);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addignorelist-3-створити-два-незалежні-набори-та-включити-один--клас-сценарію"></a>
#### 3. Створити два незалежні набори та включити один – клас сценарію

**Параметри та порядок виконання:**

- Правила зберігаються у обох списках. Щоб виключати і золото, і роби одночасно, додайте обидва type в один список.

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
        UO.AddIgnoreList("skip_gold", 0x0EED);
        UO.AddIgnoreList("skip_robes", 0x1F03);
        UO.SelectIgnoreList("skip_gold");
        UO.SelectIgnoreList("skip_robes");
        return null;
    }
}
```

---

<a name="uo-clearbadlocationlist"></a>
## UO.ClearBadLocationList

[Українська](UO-Topic-search#uo-clearbadlocationlist) · [Русский](RU-UO-Topic-search#uo-clearbadlocationlist) · [English](EN-UO-Topic-search#uo-clearbadlocationlist) · [Deutsch](DE-UO-Topic-search#uo-clearbadlocationlist) · [Français](FR-UO-Topic-search#uo-clearbadlocationlist) · [Italiano](IT-UO-Topic-search#uo-clearbadlocationlist) · [Español](ES-UO-Topic-search#uo-clearbadlocationlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearbadlocationlist) · [日本語](JA-UO-Topic-search#uo-clearbadlocationlist) · [한국어](KO-UO-Topic-search#uo-clearbadlocationlist)

<a name="uo-clearbadlocationlist-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.ClearBadLocationList();
```

Видаляє всі пари, збережені SetBadLocation.

<a name="uo-clearbadlocationlist-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-clearbadlocationlist-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає. Викликайте окремим рядком; це не true/false та не число кроків.

<a name="uo-clearbadlocationlist-поведінка"></a>
### Поведінка

- Не змінює карту, персонажів чи перешкоди на сервері. Очищається лише прикладний список runtime.
- Вже отриманий масив шляху і знімок заборони маршруту, що йде, не змінюються. Для нового результату повторіть запит шляху або запустіть рух знову. Список SetBadObject очищається окремо.

<a name="uo-clearbadlocationlist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-clearbadlocationlist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.ClearBadLocationList");
UO.ClearBadLocationList();
```

<a name="uo-clearbadlocationlist-1-очистити-список--прямий-скрипт"></a>
#### 1. Очистити список – прямий скрипт

**Параметри та порядок виконання:**

- Параметрів немає.
- Значення, що повертається, немає.

```csharp
UO.ClearBadLocationList();
```

<a name="uo-clearbadlocationlist-2-почати-новий-набір-заборон---функція-сценарію"></a>
#### 2. Почати новий набір заборон - функція сценарію

**Параметри та порядок виконання:**

- Спочатку видаляються попередні пари, потім додається нова.
- Це не фізична перешкода та не зміна клієнтської картки.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadLocationList();
    UO.SetBadLocation(1445, 1690);
    return null;
}
```

<a name="uo-clearbadlocationlist-3-повторити-розрахунок-після-очищення--клас-сценарію"></a>
#### 3. Повторити розрахунок після очищення – клас сценарію

**Параметри та порядок виконання:**

- Мета - чотири клітини на схід, Optimized = true, Accuracy = 0.
- Порожній масив після очищення може пояснюватись звичайною перешкодою або лімітом пошуку.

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

---

<a name="uo-clearbadobjectlist"></a>
## UO.ClearBadObjectList

[Українська](UO-Topic-search#uo-clearbadobjectlist) · [Русский](RU-UO-Topic-search#uo-clearbadobjectlist) · [English](EN-UO-Topic-search#uo-clearbadobjectlist) · [Deutsch](DE-UO-Topic-search#uo-clearbadobjectlist) · [Français](FR-UO-Topic-search#uo-clearbadobjectlist) · [Italiano](IT-UO-Topic-search#uo-clearbadobjectlist) · [Español](ES-UO-Topic-search#uo-clearbadobjectlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearbadobjectlist) · [日本語](JA-UO-Topic-search#uo-clearbadobjectlist) · [한국어](KO-UO-Topic-search#uo-clearbadobjectlist)

<a name="uo-clearbadobjectlist-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.ClearBadObjectList();
```

Видаляє всі правила type/hue/radius, додані SetBadObject у поточному runtime.

<a name="uo-clearbadobjectlist-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-clearbadobjectlist-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає. Викликайте окремим рядком; це не true/false та не число кроків.

<a name="uo-clearbadobjectlist-поведінка"></a>
### Поведінка

- Параметрів немає. Повторний дзвінок при порожньому списку є безпечним.
- Не очищає SetBadLocation і не прибирає природних перешкод. Новий рух або запит на шляху використовує очищений список; Раніше запущений маршрут зберігає власний знімок.

<a name="uo-clearbadobjectlist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-clearbadobjectlist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.ClearBadObjectList");
UO.ClearBadObjectList();
```

<a name="uo-clearbadobjectlist-1-скинути-правила-предметів--прямий-скрипт"></a>
#### 1. Скинути правила предметів – прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає; дзвінок записується окремим рядком.
- Немає результату true/false та немає кількості віддалених правил.

```csharp
UO.ClearBadObjectList();
```

<a name="uo-clearbadobjectlist-2-замінити-набір-правил--функція-сценарію"></a>
#### 2. Замінити набір правил – функція сценарію

**Параметри та порядок виконання:**

- Після очищення додається лише type=0x398C будь-якого кольору.
- Radius=2 виключає квадрат 5×5 навколо відповідних предметів при наступному маршруті.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, -1, 2);
    return null;
}
```

<a name="uo-clearbadobjectlist-3-перерахувати-шлях-після-повного-скидання-прикладних-заборон--клас-сценарію"></a>
#### 3. Перерахувати шлях після повного скидання прикладних заборон – клас сценарію

**Параметри та порядок виконання:**

- Два списки є незалежними: для скидання обох викликаються обидві команди.
- Три клітини на схід — приклад мети. Прохідність картки, висота та ліміт пошуку зберігаються; порожній масив залишається допустимим результатом.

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
        UO.ClearBadObjectList();
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

---

<a name="uo-clearfindlist"></a>
## UO.ClearFindList

[Українська](UO-Topic-search#uo-clearfindlist) · [Русский](RU-UO-Topic-search#uo-clearfindlist) · [English](EN-UO-Topic-search#uo-clearfindlist) · [Deutsch](DE-UO-Topic-search#uo-clearfindlist) · [Français](FR-UO-Topic-search#uo-clearfindlist) · [Italiano](IT-UO-Topic-search#uo-clearfindlist) · [Español](ES-UO-Topic-search#uo-clearfindlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearfindlist) · [日本語](JA-UO-Topic-search#uo-clearfindlist) · [한국어](KO-UO-Topic-search#uo-clearfindlist)

<a name="uo-clearfindlist-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.ClearFindList();
void UO.ClearFindList(object? arg0);
```

Видаляє визначення одного найменованого набору пошуку або всіх наборів AddFindList поточного runtime. Використовується перед повторним налаштуванням фільтрів, щоб правила не накопичувалися.

<a name="uo-clearfindlist-параметри"></a>
### Параметри

- `list` - Ім'я набору правил, наприклад "loot". Передавайте рядок без |: цей знак використовується всередині запису як роздільник. Реєстр імені не враховується. Це не serial контейнер та не масив знайдених предметів. Якщо аргумент відсутній, видаляються ВСІ визначення AddFindList у цьому runtime.

<a name="uo-clearfindlist-повернене-значення"></a>
### Повернене значення

void: значення, що повертається, немає. Не привласнюйте виклик змінною та не перевіряйте його на true/1. Стан визначень можна вивести UO.InfoFindList(); сам пошук запускається окремо через UO.FindList().

<a name="uo-clearfindlist-поведінка"></a>
### Поведінка

- Визначення перебувають у стані даного скриптового runtime. Самостійний інший runtime має свій набір; закриття вікна IDE не є очищенням цих правил. Це не файл налаштувань та не список глобальних об'єктів гри.
- AddFindList дописує запис до кінця; повторення не видаляються. Для повторної підготовки свого набору спершу викликайте ClearFindList("ім'я"). Зміна визначень не очищає вже отримані FindItem/FindCount/GetFoundItems.
- Запис зберігає текстові поля. Числовий літерал "0x0EED" зберігається як "3821", рядок "0x0EED" - як "0x0EED". Пошук перетворює обидва варіанти на число, а DeleteFindList порівнює саме збережений текст. Використовуйте однакову форму при додаванні та видаленні.
- Невідоме ім'я в FindList не є порожнім зареєстрованим набором: двигун намагається розібрати його як список числових типів. Число ім'я викликає помилку перетворення. Після видалення останнього запису створіть новий набір до пошуку цього імені.
- Неіснуюче ім'я є безпечним: нічого не видаляється. Команда не видаляє ігрові предмети, не очищає Ignore та не скасовує рух.

<a name="uo-clearfindlist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-clearfindlist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.ClearFindList");
UO.ClearFindList();
```

<a name="uo-clearfindlist-1-повторне-налаштування-одного-набору--прямий-скрипт"></a>
#### 1. Повторне налаштування одного набору – прямий скрипт

**Параметри та порядок виконання:**

- Усередині BuildLoot очищається лише loot. Інші іменовані набори цього сценарію зберігаються.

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

<a name="uo-clearfindlist-2-замінити-сезонний-набір-зберегти-запасний---функція-сценарію"></a>
#### 2. Замінити сезонний набір, зберегти запасний - функція сценарію

**Параметри та порядок виконання:**

- Реєстр SEASON не важливий. reserve залишається; у season тепер тільки новий type/hue. Після очищення спочатку додається запис, потім дозволено пошук на ім'я.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddFindList("reserve", 0x0EED);
    UO.AddFindList("season", 0x0F7A);
    UO.ClearFindList("SEASON");
    UO.AddFindList("season", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

<a name="uo-clearfindlist-3-повне-скидання-перед-новим-режимом-скрипта--клас-сценарію"></a>
#### 3. Повне скидання перед новим режимом скрипта – клас сценарію

**Параметри та порядок виконання:**

- ClearFindList() діє на всі визначення поточного runtime, тому для бібліотечної процедури зазвичай краще форма з власним ім'ям.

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

---

<a name="uo-clearignorelist"></a>
## UO.ClearIgnoreList

[Українська](UO-Topic-search#uo-clearignorelist) · [Русский](RU-UO-Topic-search#uo-clearignorelist) · [English](EN-UO-Topic-search#uo-clearignorelist) · [Deutsch](DE-UO-Topic-search#uo-clearignorelist) · [Français](FR-UO-Topic-search#uo-clearignorelist) · [Italiano](IT-UO-Topic-search#uo-clearignorelist) · [Español](ES-UO-Topic-search#uo-clearignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearignorelist) · [日本語](JA-UO-Topic-search#uo-clearignorelist) · [한국어](KO-UO-Topic-search#uo-clearignorelist)

<a name="uo-clearignorelist-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.ClearIgnoreList();
void UO.ClearIgnoreList(object? arg0);
```

Скидає винятки пошуку. З ім'ям лише один набір type/hue. Без аргументів — усі іменовані набори та всі serial, додані через Ignore. Корисно розпочати нове сортування із чистими правилами.

<a name="uo-clearignorelist-параметри"></a>
### Параметри

- `list` — Довільне непусте ім'я, наприклад "loot_skip". Ім'я не враховує регістру. Це не назва предмета, не serial контейнера і не назва FindList. Необов'язковий. Його відсутність означає загальне скидання, а не лише активний список.

<a name="uo-clearignorelist-повернене-значення"></a>
### Повернене значення

void - значення немає. Використовуйте окремий рядок без var result = і без перевірки = true. Команда змінює локальний фільтр; не повертає кількість предметів і не надсилає серверу.

<a name="uo-clearignorelist-поведінка"></a>
### Поведінка

- ClearIgnoreList("name") за результатом рівнозначний DeleteIgnoreList("name"). Порожній рядок тут неприпустимий; для вимкнення без видалення використовуйте SelectIgnoreList("").
- Іменований список містить правила graphic/type + hue, а звичайний Ignore містить конкретні serial. Це різні фільтри: вони об'єднуються при підтримуючому їх пошуку. Об'єкти залишаються видимими та доступними прямому UseObject/MoveItem; це не Hide і не заборона дій.
- Ім'я списку не враховує регістр; пробіли з обох боків видаляються. Активний один іменований список, спочатку default. AddIgnoreList не вибирає його автоматично. SelectIgnoreList("") вимикає лише іменований фільтр.
- Правила діють нові пошуки, включаючи предмети, завантажені ПІСЛЯ їх додавання. Вже отриманий масив та попередній результат FindCount не перераховуються до нового пошуку. Не вибирайте список із правилом -1, -1, якщо не хочете виключити все.
- Фільтр враховують FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx та розширені вибірки GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, де його передбачено, обходить і serial, і type/hue. Повний перелік GetContent/GetEquipment, GetWorldItems() без аргументів та словесний FindMobile(Human, near, ...) не використовують ці правила.
- GetIgnoreList повертає тільки явно додані serial; рядки іменованого списку до цього масиву не входять. IgnoreReset очищає весь serial-фільтр, IgnoreOff(serial) знімає одне serial-виключення; іменовані правила зберігаються. ClearIgnoreList() без аргументів очищає обидва види.
- Стан належить загальному стану скриптів профілю клієнта; зміна впливає інші скрипти з цим станом. Установки входять у знімок, що зберігається. Після зміни правил інший скрипт може вже виконувати пошук зі знятим раніше знімком наступний пошук побачить оновлення.

<a name="uo-clearignorelist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-clearignorelist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.ClearIgnoreList");
UO.ClearIgnoreList();
```

<a name="uo-clearignorelist-1-очистити-тимчасовий-набір-зберігши-решту--прямий-скрипт"></a>
#### 1. Очистити тимчасовий набір, зберігши решту — прямий скрипт

**Параметри та порядок виконання:**

- Видалений temporary, keep продовжує виключати роби. Звичайний список serial не очищається.

```csharp
UO.AddIgnoreList("temporary", 0x0EED);
UO.AddIgnoreList("keep", 0x1F03);
UO.ClearIgnoreList("temporary");
UO.SelectIgnoreList("keep");
```

<a name="uo-clearignorelist-2-почніть-пошук-без-попередніх-винятків---функція-скрипта"></a>
#### 2. Почніть пошук без попередніх винятків - функція скрипта

**Параметри та порядок виконання:**

- Без аргументів знімаються обидва види винятків. Старі змінні/масиви не очищаються. Новий FindType наново формує результат.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-clearignorelist-3-замінити-вміст-набору--клас-сценарію"></a>
#### 3. Замінити вміст набору – клас сценарію

**Параметри та порядок виконання:**

- Старі правила sorting видалені до додавання нових: все золото і лише забарвлення 0x0044 у роби. Між окремими командами інший скрипт може бачити проміжний стан.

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
        UO.ClearIgnoreList("sorting");
        UO.AddIgnoreList("sorting", 0x0EED);
        UO.AddIgnoreList("sorting", 0x1F03, 0x0044);
        UO.SelectIgnoreList("sorting");
        return null;
    }
}
```

---

<a name="uo-count"></a>
## UO.Count

[Українська](UO-Topic-search#uo-count) · [Русский](RU-UO-Topic-search#uo-count) · [English](EN-UO-Topic-search#uo-count) · [Deutsch](DE-UO-Topic-search#uo-count) · [Français](FR-UO-Topic-search#uo-count) · [Italiano](IT-UO-Topic-search#uo-count) · [Español](ES-UO-Topic-search#uo-count) · [繁體中文](ZH-TW-UO-Topic-search#uo-count) · [日本語](JA-UO-Topic-search#uo-count) · [한국어](KO-UO-Topic-search#uo-count)

<a name="uo-count-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Count(object? arg0);
int UO.Count(object? arg0, object? arg1);
int UO.Count(object? arg0, object? arg1, object? arg2);
```

Виконує пошук та підсумовує одиниці знайдених предметів.

<a name="uo-count-параметри"></a>
### Параметри

- `type` — Graphic/type предмета (наприклад 0x0EED), не serial. -1 або 0xFFFF - будь-який type.
- `ObjType` — Graphic/type предмета (наприклад 0x0EED), не serial. -1 або 0xFFFF - будь-який type.
- `color` - Hue предмета; -1 або 0xFFFF - будь-який колір. У Count(type) і CountGround(type) за замовчуванням -1.
- `Color` - Hue предмета; -1 або 0xFFFF - будь-який колір. У Count(type) і CountGround(type) за замовчуванням -1.
- `container` — В Count(type,color,container): my або числовий -1 — всі предмети, кореневий власник яких self (включаючи екіпірування та вкладені сумки); backpack/serial — вміст зазначеного контейнера рекурсивно; "UO.Ground()", явні "0"/"0", "ground" або "1" - предмети і Mobile на землі. У CountEx числовий -1 і 0xFFFFFFFF теж означають землю, а конкретний serial — лише прямий вміст. CountEx приймає backpack та імена AddObject; невідоме ім'я спричиняє помилку скрипта. Перевіряйте отриманий serial до виклику: явний нуль вибирає землю, а не відсутній контейнер.
- `Container` — В Count(type,color,container): my або числовий -1 — всі предмети, кореневий власник яких self (включаючи екіпірування та вкладені сумки); backpack/serial — вміст зазначеного контейнера рекурсивно; "UO.Ground()", явні "0"/"0", "ground" або "1" - предмети і Mobile на землі. У CountEx числовий -1 і 0xFFFFFFFF теж означають землю, а конкретний serial — лише прямий вміст. CountEx приймає backpack та імена AddObject; невідоме ім'я спричиняє помилку скрипта. Перевіряйте отриманий serial до виклику: явний нуль вибирає землю, а не відсутній контейнер.

<a name="uo-count-повернене-значення"></a>
### Повернене значення

int - сума max (1, Amount) знайдених предметів; кожен Mobile додає 1. 0 без збігів. Це число одиниць, не число стопок. Одночасно оновлюються "FindItem", "FindCount", "FindFullQuantity" і "GetFoundItems".

<a name="uo-count-поведінка"></a>
### Поведінка

- Count з одним або двома аргументами шукає належать self предмети, включаючи екіпірування та вкладені сумки. CountGround завжди шукає землю, включаючи відповідні Mobile, але виключаючи self.
- Count(type,color,serial) обходить вкладені сумки, CountEx(type,color,serial) — лише прямий вміст. Обмеження FindDistance/FindVertical застосовуються до землі; Ignore застосовується до знайдених об'єктів.
- Результат залежить від отриманого вмісту контейнерів. Автоматичного відкриття та серверного запиту повного інвентарю немає.

<a name="uo-count-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-count-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Count(0x0EED, -1, "backpack");
UO.Print("Count: " + Convert.ToString(result));
```

<a name="uo-count-1-порахувати-одиниці-золота---прямий-скрипт"></a>
#### 1. Порахувати одиниці золота - прямий скрипт

**Параметри та порядок виконання:**

- type=0x0EED, color=-1. Область – рюкзак; враховуйте відмінність рекурсивності Count/CountEx.
- Один фут від 1000 dast одиниць=1000, а не 1.

```csharp
var units = UO.Count(0x0EED, -1, "backpack");
UO.Print("Units: " + Convert.ToString(units));
```

<a name="uo-count-2-показати-одиниці-та-кількість-обєктів-окремо--функція-сценарію"></a>
#### 2. Показати одиниці та кількість об'єктів окремо — функція сценарію

**Параметри та порядок виконання:**

- FindCount читається відразу після Count, до іншого пошуку.
- Дві стоси по 50 дають 2 items і 100 units.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var units = UO.Count(0x0EED, -1, "backpack");
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="uo-count-3-продовжувати-лише-за-достатньої-кількості--клас-сценарію"></a>
#### 3. Продовжувати лише за достатньої кількості — клас сценарію

**Параметри та порядок виконання:**

- 100 - поріг одиниць у цьому прикладі.
- Це перевірка знімка даних, не резервування предметів. Між перевіркою та перенесенням кількість може змінитися.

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
        var units = UO.Count(0x0EED, -1, "backpack");
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-countex"></a>
## UO.CountEx

[Українська](UO-Topic-search#uo-countex) · [Русский](RU-UO-Topic-search#uo-countex) · [English](EN-UO-Topic-search#uo-countex) · [Deutsch](DE-UO-Topic-search#uo-countex) · [Français](FR-UO-Topic-search#uo-countex) · [Italiano](IT-UO-Topic-search#uo-countex) · [Español](ES-UO-Topic-search#uo-countex) · [繁體中文](ZH-TW-UO-Topic-search#uo-countex) · [日本語](JA-UO-Topic-search#uo-countex) · [한국어](KO-UO-Topic-search#uo-countex)

<a name="uo-countex-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.CountEx(object? arg0, object? arg1, object? arg2);
```

Виконує пошук та підсумовує одиниці знайдених предметів.

<a name="uo-countex-параметри"></a>
### Параметри

- `type` — Graphic/type предмета (наприклад 0x0EED), не serial. -1 або 0xFFFF - будь-який type.
- `ObjType` — Graphic/type предмета (наприклад 0x0EED), не serial. -1 або 0xFFFF - будь-який type.
- `color` - Hue предмета; -1 або 0xFFFF - будь-який колір. У Count(type) і CountGround(type) за замовчуванням -1.
- `Color` - Hue предмета; -1 або 0xFFFF - будь-який колір. У Count(type) і CountGround(type) за замовчуванням -1.
- `container` — В Count(type,color,container): my або числовий -1 — всі предмети, кореневий власник яких self (включаючи екіпірування та вкладені сумки); backpack/serial — вміст зазначеного контейнера рекурсивно; "UO.Ground()", явні "0"/"0", "ground" або "1" - предмети і Mobile на землі. У CountEx числовий -1 і 0xFFFFFFFF теж означають землю, а конкретний serial — лише прямий вміст. CountEx приймає backpack та імена AddObject; невідоме ім'я спричиняє помилку скрипта. Перевіряйте отриманий serial до виклику: явний нуль вибирає землю, а не відсутній контейнер.
- `Container` — В Count(type,color,container): my або числовий -1 — всі предмети, кореневий власник яких self (включаючи екіпірування та вкладені сумки); backpack/serial — вміст зазначеного контейнера рекурсивно; "UO.Ground()", явні "0"/"0", "ground" або "1" - предмети і Mobile на землі. У CountEx числовий -1 і 0xFFFFFFFF теж означають землю, а конкретний serial — лише прямий вміст. CountEx приймає backpack та імена AddObject; невідоме ім'я спричиняє помилку скрипта. Перевіряйте отриманий serial до виклику: явний нуль вибирає землю, а не відсутній контейнер.

<a name="uo-countex-повернене-значення"></a>
### Повернене значення

int - сума max (1, Amount) знайдених предметів; кожен Mobile додає 1. 0 без збігів. Це число одиниць, не число стопок. Одночасно оновлюються "FindItem", "FindCount", "FindFullQuantity" і "GetFoundItems".

<a name="uo-countex-поведінка"></a>
### Поведінка

- Count з одним або двома аргументами шукає належать self предмети, включаючи екіпірування та вкладені сумки. CountGround завжди шукає землю, включаючи відповідні Mobile, але виключаючи self.
- Count(type,color,serial) обходить вкладені сумки, CountEx(type,color,serial) — лише прямий вміст. Обмеження FindDistance/FindVertical застосовуються до землі; Ignore застосовується до знайдених об'єктів.
- Результат залежить від отриманого вмісту контейнерів. Автоматичного відкриття та серверного запиту повного інвентарю немає.

<a name="uo-countex-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-countex-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.CountEx(0x0EED, -1, "backpack");
UO.Print("CountEx: " + Convert.ToString(result));
```

<a name="uo-countex-1-порахувати-одиниці-золота---прямий-скрипт"></a>
#### 1. Порахувати одиниці золота - прямий скрипт

**Параметри та порядок виконання:**

- type=0x0EED, color=-1. Область – рюкзак; враховуйте відмінність рекурсивності Count/CountEx.
- Один фут від 1000 dast одиниць=1000, а не 1.

```csharp
var units = UO.CountEx(0x0EED, -1, "backpack");
UO.Print("Units: " + Convert.ToString(units));
```

<a name="uo-countex-2-показати-одиниці-та-кількість-обєктів-окремо--функція-сценарію"></a>
#### 2. Показати одиниці та кількість об'єктів окремо — функція сценарію

**Параметри та порядок виконання:**

- FindCount читається відразу після Count, до іншого пошуку.
- Дві стоси по 50 дають 2 items і 100 units.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var units = UO.CountEx(0x0EED, -1, "backpack");
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="uo-countex-3-продовжувати-лише-за-достатньої-кількості--клас-сценарію"></a>
#### 3. Продовжувати лише за достатньої кількості — клас сценарію

**Параметри та порядок виконання:**

- 100 - поріг одиниць у цьому прикладі.
- Це перевірка знімка даних, не резервування предметів. Між перевіркою та перенесенням кількість може змінитися.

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
        var units = UO.CountEx(0x0EED, -1, "backpack");
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-countground"></a>
## UO.CountGround

[Українська](UO-Topic-search#uo-countground) · [Русский](RU-UO-Topic-search#uo-countground) · [English](EN-UO-Topic-search#uo-countground) · [Deutsch](DE-UO-Topic-search#uo-countground) · [Français](FR-UO-Topic-search#uo-countground) · [Italiano](IT-UO-Topic-search#uo-countground) · [Español](ES-UO-Topic-search#uo-countground) · [繁體中文](ZH-TW-UO-Topic-search#uo-countground) · [日本語](JA-UO-Topic-search#uo-countground) · [한국어](KO-UO-Topic-search#uo-countground)

<a name="uo-countground-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.CountGround(object? arg0);
int UO.CountGround(object? arg0, object? arg1);
```

Виконує пошук та підсумовує одиниці знайдених предметів.

<a name="uo-countground-параметри"></a>
### Параметри

- `type` — Graphic/type предмета (наприклад 0x0EED), не serial. -1 або 0xFFFF - будь-який type.
- `ObjType` — Graphic/type предмета (наприклад 0x0EED), не serial. -1 або 0xFFFF - будь-який type.
- `color` - Hue предмета; -1 або 0xFFFF - будь-який колір. У Count(type) і CountGround(type) за замовчуванням -1.
- `Color` - Hue предмета; -1 або 0xFFFF - будь-який колір. У Count(type) і CountGround(type) за замовчуванням -1.

<a name="uo-countground-повернене-значення"></a>
### Повернене значення

int - сума max (1, Amount) знайдених предметів; кожен Mobile додає 1. 0 без збігів. Це число одиниць, не число стопок. Одночасно оновлюються "FindItem", "FindCount", "FindFullQuantity" і "GetFoundItems".

<a name="uo-countground-поведінка"></a>
### Поведінка

- Count з одним або двома аргументами шукає належать self предмети, включаючи екіпірування та вкладені сумки. CountGround завжди шукає землю, включаючи відповідні Mobile, але виключаючи self.
- Count(type,color,serial) обходить вкладені сумки, CountEx(type,color,serial) — лише прямий вміст. Обмеження FindDistance/FindVertical застосовуються до землі; Ignore застосовується до знайдених об'єктів.
- Результат залежить від отриманого вмісту контейнерів. Автоматичного відкриття та серверного запиту повного інвентарю немає.

<a name="uo-countground-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-countground-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.CountGround(0x0EED, -1);
UO.Print("CountGround: " + Convert.ToString(result));
```

<a name="uo-countground-1-порахувати-одиниці-золота---прямий-скрипт"></a>
#### 1. Порахувати одиниці золота - прямий скрипт

**Параметри та порядок виконання:**

- type=0x0EED, color=-1. Область - земля поруч із персонажем.
- Один фут від 1000 dast одиниць=1000, а не 1.

```csharp
var units = UO.CountGround(0x0EED, -1);
UO.Print("Units: " + Convert.ToString(units));
```

<a name="uo-countground-2-показати-одиниці-та-кількість-обєктів-окремо--функція-сценарію"></a>
#### 2. Показати одиниці та кількість об'єктів окремо — функція сценарію

**Параметри та порядок виконання:**

- FindCount читається відразу після Count, до іншого пошуку.
- Дві стоси по 50 дають 2 items і 100 units.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var units = UO.CountGround(0x0EED, -1);
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="uo-countground-3-продовжувати-лише-за-достатньої-кількості--клас-сценарію"></a>
#### 3. Продовжувати лише за достатньої кількості — клас сценарію

**Параметри та порядок виконання:**

- 100 - поріг одиниць у цьому прикладі.
- Це перевірка знімка даних, не резервування предметів. Між перевіркою та перенесенням кількість може змінитися.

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
        var units = UO.CountGround(0x0EED, -1);
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-deletefindlist"></a>
## UO.DeleteFindList

[Українська](UO-Topic-search#uo-deletefindlist) · [Русский](RU-UO-Topic-search#uo-deletefindlist) · [English](EN-UO-Topic-search#uo-deletefindlist) · [Deutsch](DE-UO-Topic-search#uo-deletefindlist) · [Français](FR-UO-Topic-search#uo-deletefindlist) · [Italiano](IT-UO-Topic-search#uo-deletefindlist) · [Español](ES-UO-Topic-search#uo-deletefindlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-deletefindlist) · [日本語](JA-UO-Topic-search#uo-deletefindlist) · [한국어](KO-UO-Topic-search#uo-deletefindlist)

<a name="uo-deletefindlist-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.DeleteFindList(object? arg0);
void UO.DeleteFindList(object? arg0, object? arg1);
void UO.DeleteFindList(object? arg0, object? arg1, object? arg2);
```

Видаляє всі визначення, що збігаються із зазначеним префіксом list, list/type або list/type/color. Дозволяє усунути один вид предметів або конкретний hue, зберігши інші правила набору.

<a name="uo-deletefindlist-параметри"></a>
### Параметри

- `list` - Ім'я набору правил, наприклад "loot". Передавайте рядок без |: цей знак використовується всередині запису як роздільник. Реєстр імені не враховується. Це не serial контейнер та не масив знайдених предметів.
- `type` — Graphic/type предмета або body mobile, а не його serial. Зазвичай int 0..65535, включаючи 0x0EED; -1 або 0xFFFF означають будь-який type при пошуку. Вказуйте значення на запис. Декілька типів додаються окремими дзвінками. Для видалення порівнюється текст поля; пропуск видаляє всі записи імені.
- `color` — Hue предмета/тіла, не RGB. int 0..65535; 0 - звичайний hue 0, -1 або 0xFFFF - будь-який. У AddFindList пропуск color означає будь-який hue при пошуку. Для видалення це буквальне поле, не wildcard: -1 видаляє тільки записи з явно збереженим -1. Пропускання color видаляє всі записи list/type незалежно від hue.

<a name="uo-deletefindlist-повернене-значення"></a>
### Повернене значення

void: значення, що повертається, немає. Не привласнюйте виклик змінною та не перевіряйте його на true/1. Стан визначень можна вивести UO.InfoFindList(); сам пошук запускається окремо через UO.FindList().

<a name="uo-deletefindlist-поведінка"></a>
### Поведінка

- Визначення перебувають у стані даного скриптового runtime. Самостійний інший runtime має свій набір; закриття вікна IDE не є очищенням цих правил. Це не файл налаштувань та не список глобальних об'єктів гри.
- AddFindList дописує запис до кінця; повторення не видаляються. Для повторної підготовки свого набору спершу викликайте ClearFindList("ім'я"). Зміна визначень не очищає вже отримані FindItem/FindCount/GetFoundItems.
- Запис зберігає текстові поля. Числовий літерал "0x0EED" зберігається як "3821", рядок "0x0EED" - як "0x0EED". Пошук перетворює обидва варіанти на число, а DeleteFindList порівнює саме збережений текст. Використовуйте однакову форму при додаванні та видаленні.
- Невідоме ім'я в FindList не є порожнім зареєстрованим набором: двигун намагається розібрати його як список числових типів. Число ім'я викликає помилку перетворення. Після видалення останнього запису створіть новий набір до пошуку цього імені.
- DeleteFindList(list,type,-1) не видаляє двопараметричний запис AddFindList(list,type): вона не має третього поля. Дублікати, що збіглися, видаляються всі; неіснуючий збіг нічого не змінює.

<a name="uo-deletefindlist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-deletefindlist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.AddFindList("simple_loot", 0x0EED);
UO.Print("Calling UO.DeleteFindList");
UO.DeleteFindList("simple_loot");
```

<a name="uo-deletefindlist-1-виключити-всі-забарвлення-одного-типу--прямий-скрипт"></a>
#### 1. Виключити всі забарвлення одного типу – прямий скрипт

**Параметри та порядок виконання:**

- Два аргументи видаляють обидві записи золота: і будь-який hue, і hue 0x0044.

```csharp
UO.ClearFindList("loot");
UO.AddFindList("loot", 0x0EED, -1);
UO.AddFindList("loot", 0x0EED, 0x0044);
UO.AddFindList("loot", 0x0F7A);
UO.DeleteFindList("loot", 0x0EED);
var found = UO.FindList("loot", "backpack");
if (Truth(found != ""))
{
    UO.AddObject("remaining_supply", found);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-deletefindlist-2-прибрати-лише-один-hue---функція-сценарію"></a>
#### 2. Прибрати лише один hue - функція сценарію

**Параметри та порядок виконання:**

- Три аргументи: кольори, graphic золото, конкретний hue. Залишається тільки hue 0. В інших наборах такий graphic не видаляється.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearFindList("colors");
    UO.AddFindList("colors", 0x0EED, 0);
    UO.AddFindList("colors", 0x0EED, 0x0044);
    UO.DeleteFindList("colors", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

<a name="uo-deletefindlist-3-видалити-набір-і-створити-заміну--клас-сценарію"></a>
#### 3. Видалити набір і створити заміну — клас сценарію

**Параметри та порядок виконання:**

- Один аргумент видаляє всі записи old. Якщо правила задаються рядком "0x0190", видаляйте тим же рядком або видаліть набір по імені.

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
        UO.AddFindList("old", 0x0190);
        UO.AddFindList("old", 0x0191);
        UO.DeleteFindList("OLD");
        UO.AddFindList("new_watch", 0x0190, -1);
        UO.AddFindList("new_watch", 0x0191, -1);
        UO.InfoFindList();
        return null;
    }
}
```

---

<a name="uo-deleteignorelist"></a>
## UO.DeleteIgnoreList

[Українська](UO-Topic-search#uo-deleteignorelist) · [Русский](RU-UO-Topic-search#uo-deleteignorelist) · [English](EN-UO-Topic-search#uo-deleteignorelist) · [Deutsch](DE-UO-Topic-search#uo-deleteignorelist) · [Français](FR-UO-Topic-search#uo-deleteignorelist) · [Italiano](IT-UO-Topic-search#uo-deleteignorelist) · [Español](ES-UO-Topic-search#uo-deleteignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-deleteignorelist) · [日本語](JA-UO-Topic-search#uo-deleteignorelist) · [한국어](KO-UO-Topic-search#uo-deleteignorelist)

<a name="uo-deleteignorelist-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.DeleteIgnoreList(object? arg0);
void UO.DeleteIgnoreList(object? arg0, object? arg1);
void UO.DeleteIgnoreList(object? arg0, object? arg1, object? arg2);
```

Видаляє весь іменований фільтр чи вибрані правила усередині нього. Використовуйте, коли певний type або hue знову потрібно допускати до пошуку, зберігши решту винятків.

<a name="uo-deleteignorelist-параметри"></a>
### Параметри

- `list` - Довільне непусте ім'я, наприклад "loot_skip". Ім'я не враховує регістру. Це не назва предмета, не serial контейнера і не назва FindList.
- `type` - Graphic/type предмета або body mobile. Наприклад 0x0EED — золото, 0x0191 — жіноче людське тіло. Число або числовий рядок ("0x0EED", "3821"); -1/інше негативне/0xFFFF - будь-який type. Значення більше 65535 неприпустимі. Для кількох type додайте кілька правил. Якщо не передано – видалити весь список; якщо переданий без color — усі правила саме цього type.
- `color` - Hue: 0 - тільки незабарвлені, 0x0044 - приклад точного кольору; негативне або 0xFFFF - будь-який. Значення більше 65535 неприпустимі. У Add за замовчуванням - 1. Type і hue всередині одного правила з'єднуються умовою І; різні правила - АБО. При видаленні задає точну маску правила; -1 видаляє правило «будь-який колір», а не всі окремі кольори.

<a name="uo-deleteignorelist-повернене-значення"></a>
### Повернене значення

void - значення немає. Використовуйте окремий рядок без var result = і без перевірки = true. Команда змінює локальний фільтр; не повертає кількість предметів і не надсилає серверу.

<a name="uo-deleteignorelist-поведінка"></a>
### Поведінка

- Число 3821 та рядок "0x0EED" позначають один type. Вилучення неіснуючого правила нічого не змінює. Ім'я вибраного списку зберігається, навіть якщо список видалений; він стає порожнім.
- Іменований список містить правила graphic/type + hue, а звичайний Ignore містить конкретні serial. Це різні фільтри: вони об'єднуються при підтримуючому їх пошуку. Об'єкти залишаються видимими та доступними прямому UseObject/MoveItem; це не Hide і не заборона дій.
- Ім'я списку не враховує регістр; пробіли з обох боків видаляються. Активний один іменований список, спочатку default. AddIgnoreList не вибирає його автоматично. SelectIgnoreList("") вимикає лише іменований фільтр.
- Правила діють нові пошуки, включаючи предмети, завантажені ПІСЛЯ їх додавання. Вже отриманий масив та попередній результат FindCount не перераховуються до нового пошуку. Не вибирайте список із правилом -1, -1, якщо не хочете виключити все.
- Фільтр враховують FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx та розширені вибірки GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, де його передбачено, обходить і serial, і type/hue. Повний перелік GetContent/GetEquipment, GetWorldItems() без аргументів та словесний FindMobile(Human, near, ...) не використовують ці правила.
- GetIgnoreList повертає тільки явно додані serial; рядки іменованого списку до цього масиву не входять. IgnoreReset очищає весь serial-фільтр, IgnoreOff(serial) знімає одне serial-виключення; іменовані правила зберігаються. ClearIgnoreList() без аргументів очищає обидва види.
- Стан належить загальному стану скриптів профілю клієнта; зміна впливає інші скрипти з цим станом. Установки входять у знімок, що зберігається. Після зміни правил інший скрипт може вже виконувати пошук зі знятим раніше знімком наступний пошук побачить оновлення.

<a name="uo-deleteignorelist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-deleteignorelist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.AddIgnoreList("simple_skip", 0x0EED);
UO.Print("Calling UO.DeleteIgnoreList");
UO.DeleteIgnoreList("simple_skip");
```

<a name="uo-deleteignorelist-1-видалити-весь-набір--прямий-скрипт"></a>
#### 1. Видалити весь набір – прямий скрипт

**Параметри та порядок виконання:**

- Видаляється тільки temporary. Інші списки та Ignore(serial) зберігаються.

```csharp
UO.AddIgnoreList("temporary", 0x0EED);
UO.SelectIgnoreList("temporary");
UO.DeleteIgnoreList("temporary");
var gold = UO.FindType(0x0EED, -1, "ground");
```

<a name="uo-deleteignorelist-2-дозволити-всі-забарвлення-одного-type--функція-сценарію"></a>
#### 2. Дозволити всі забарвлення одного type – функція сценарію

**Параметри та порядок виконання:**

- Видалено обидва правила роби, правило золота залишилося. Загальне правило -1,type-any іншого виду, якщо було додано, саме не видаляється.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddIgnoreList("sort", 0x1F03, 0);
    UO.AddIgnoreList("sort", 0x1F03, 0x0044);
    UO.AddIgnoreList("sort", 0x0EED);
    UO.DeleteIgnoreList("sort", 0x1F03);
    UO.SelectIgnoreList("sort");
    return null;
}
```

<a name="uo-deleteignorelist-3-видалити-тільки-правило-точного-кольору--клас-сценарію"></a>
#### 3. Видалити тільки правило точного кольору – клас сценарію

**Параметри та порядок виконання:**

- 68 = 0x0044: числові форми збігаються. Незабарвлені роби залишаються виключеними. Якщо існує ще правило цього type з hue = - 1, воно продовжить виключати і колір 68.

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
        UO.AddIgnoreList("robes", 0x1F03, 0);
        UO.AddIgnoreList("robes", 0x1F03, 0x0044);
        UO.DeleteIgnoreList("robes", "0x1F03", 68);
        UO.SelectIgnoreList("robes");
        var robe = UO.FindType(0x1F03, 0x0044, "backpack");
        return null;
    }
}
```

---

<a name="uo-findanytype"></a>
## UO.FindAnyType

[Українська](UO-Topic-search#uo-findanytype) · [Русский](RU-UO-Topic-search#uo-findanytype) · [English](EN-UO-Topic-search#uo-findanytype) · [Deutsch](DE-UO-Topic-search#uo-findanytype) · [Français](FR-UO-Topic-search#uo-findanytype) · [Italiano](IT-UO-Topic-search#uo-findanytype) · [Español](ES-UO-Topic-search#uo-findanytype) · [繁體中文](ZH-TW-UO-Topic-search#uo-findanytype) · [日本語](JA-UO-Topic-search#uo-findanytype) · [한국어](KO-UO-Topic-search#uo-findanytype)

<a name="uo-findanytype-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.FindAnyType(object? arg0, object? arg1);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29, object? arg30);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29, object? arg30, object? arg31);
```

Знаходить найближчого завантаженого mobile з одним із заданих graphic тіла. Застосовується для пошуку певного виду істоти. Предмети в скрині чи землі ця команда не шукає: їм потрібні FindType/FindList.

<a name="uo-findanytype-параметри"></a>
### Параметри

- `distance` — Горизонтальний радіус у клітинах включно: 5 допускає відстань 0..5. Відстань — max(abs(dx),abs(dy)), тому сусідня діагональ теж 1. За замовчуванням або за негативного числа береться UO.FindDistance(), а не безлімітний пошук. 0 залишає ту ж клітину X/Y. Чи не довжина маршруту; перешкоди та поверхи цим параметром не перевіряються.
- `type` — graphic тіла mobile, не serial і не graphic предмета. Число 0..65534 або hex-рядок, наприклад 0x003B. Кілька значень об’єднуються як OR: число 5, рядок "5|6" або плоский масив чисел/числових рядків. Можна поєднати плоский масив та окремі аргументи. Порядок значень не визначає пріоритет. Нечислові токени виключаються; повністю помилкова маска не знаходить нічого. Вкладені масиви не є числами й ігноруються як помилкові елементи; багатовимірні маски не підтримуються.
- `type2` — Додаткова необов'язкова маска type; самі форми, що з type. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `type3` — Додаткова необов'язкова маска type; самі форми, що з type. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `type4` — Додаткова необов'язкова маска type; самі форми, що з type. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `type5` — Додаткова необов'язкова маска type; самі форми, що з type. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `type6` — Додаткова необов'язкова маска type; самі форми, що з type. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `type7` — Додаткова необов'язкова маска type; самі форми, що з type. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `type8` — Додаткова необов'язкова маска type; самі форми, що з type. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `type9` — Додаткова необов'язкова маска type; самі форми, що з type. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `type10` — Додаткова необов'язкова маска type; самі форми, що з type. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `type11` — Додаткова необов'язкова маска type; самі форми, що з type. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `type12` — Додаткова необов'язкова маска type; самі форми, що з type. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `type13` — Додаткова необов'язкова маска type; самі форми, що з type. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `type14` — Додаткова необов'язкова маска type; самі форми, що з type. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `type15` — Додаткова необов'язкова маска type; самі форми, що з type. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `type16` — Додаткова необов'язкова маска type; самі форми, що з type. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `type17` — Додаткова необов'язкова маска type; самі форми, що з type. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `type18` — Додаткова необов'язкова маска type; самі форми, що з type. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `type19` — Додаткова необов'язкова маска type; самі форми, що з type. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `type20` — Додаткова необов'язкова маска type; самі форми, що з type. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `type21` — Додаткова необов'язкова маска type; самі форми, що з type. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `type22` — Додаткова необов'язкова маска type; самі форми, що з type. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `type23` — Додаткова необов'язкова маска type; самі форми, що з type. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `type24` — Додаткова необов'язкова маска type; самі форми, що з type. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `type25` — Додаткова необов'язкова маска type; самі форми, що з type. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `type26` — Додаткова необов'язкова маска type; самі форми, що з type. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `type27` — Додаткова необов'язкова маска type; самі форми, що з type. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `type28` — Додаткова необов'язкова маска type; самі форми, що з type. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `type29` — Додаткова необов'язкова маска type; самі форми, що з type. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `type30` — Додаткова необов'язкова маска type; самі форми, що з type. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `type31` — Додаткова необов'язкова маска type; самі форми, що з type. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.

<a name="uo-findanytype-повернене-значення"></a>
### Повернене значення

int — serial обраного mobile або 0, якщо потрібного немає. Це ID, і ні graphic/type, кількість знайдених об'єктів або true/false: використовуйте if (found != 0) { ... }, не знайдено == true. Знайдений ID можна передати UO.AddObject, UO.Attack або UO.Follow, але кожна ігрова дія викликається окремо.

<a name="uo-findanytype-поведінка"></a>
### Поведінка

- Пошук читає тільки мобільні, вже завантажені клієнтом; знищені записи та Ignore виключені. Сам виклик не відкриває target, не атакує, не йде до мети і не просить сервера віддалені об'єкти.
- Відстань - геометрична max (abs (dx), abs (dy)), не довжина маршруту. Близькість не гарантує відсутність стіни чи доступність іншого поверху. Стан може змінитися після повернення.
- Життя, скритність та лінія огляду автоматично не перевіряються. Якщо вони важливі, використовуйте GetMobiles з aliveOnly/visibleOnly або свої перевірки. Наявність сервера статусу Enemy не робить будь-якого NPC відповідним.
- Не змінює FindItem, FindCount або GetFoundItems. Ці поля можуть містити результати попередньої команди: використовуйте безпосередньо повернутий ID.
- Від 2 до 32 аргументів: distance і до 31 маски type. Плоский масив дозволяє передати більше значень. Кожне наступне значення після type ще body/type, не hue або notoriety.
- У цій команді немає фільтра Z, notoriety, раси гравця або класу одягу. Self НЕ виключається: якщо власний graphic входить в маску і self не в Ignore, можна отримати свій serial на відстані 0.
- Вибирає найближчого; однакова відстань дозволяється меншим serial. -1/any/0xFFFF/порожня маска без конкретних типів дають 0: команда вимагає хоча б один явний type. Поруч із конкретними type wildcard ігнорується.

<a name="uo-findanytype-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-findanytype-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.FindAnyType(10, 0x003B);
UO.Print("FindAnyType: " + Convert.ToString(result));
```

<a name="uo-findanytype-1-зберегти-найближчу-істоту-потрібного-вигляду--прямий-скрипт"></a>
#### 1. Зберегти найближчу істоту потрібного вигляду – прямий скрипт

**Параметри та порядок виконання:**

- 0x003B - body, не ID. Повернення creature - ID конкретного знайденого mobile. Команда не перевіряє Z, здоров'я чи агресивність.

```csharp
var creature = UO.FindAnyType(10, 0x003B);
if (Truth(creature != 0))
{
    UO.AddObject("creature", creature);
    UO.Print("Distance: " + Convert.ToString(UO.GetDistance(creature)));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findanytype-2-масив-видів-та-додатковий-вид---функція-сценарію"></a>
#### 2. Масив видів та додатковий вид - функція сценарію

**Параметри та порядок виконання:**

- bodies та окремий 0x000C об'єднані. Якщо знайдено self, цей приклад просто пропустить дію; він шукає наступного кандидата. Для виключення self у самому запиті використовуйте відповідний фільтр GetMobiles.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] bodies = new dynamic[checked((int)(0) + 1)];
    bodies[0] = 0x003B;
    var creature = UO.FindAnyType(18, bodies, 0x000C);
    if (Truth(creature != 0) && Truth(creature != Asc(UO.GetSerial("self"), 0)))
    {
        UO.AddObject("observed_creature", creature);
    }

    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findanytype-3-повернути-відстань-до-найближчого-виду--клас-сценарію"></a>
#### 3. Повернути відстань до найближчого виду — клас сценарію

**Параметри та порядок виконання:**

- body - graphic, radius - межа пошуку X/Y. Помічник повертає відстань або власний код - 1; сама UO.FindAnyType повертає serial або 0.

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
        var distance = DistanceToBody(0x003B, 8);
        if (Truth(distance >= 0) && Truth(distance <= 3))
        {
            UO.Print("Creature is within three cells");
        }

        return null;
    }

    dynamic DistanceToBody(dynamic body, dynamic radius)
    {
        var found = UO.FindAnyType(radius, body);
        if (Truth(found == 0))
        {
            return -1;
        }

        return UO.GetDistance(found);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findatcoord"></a>
## UO.FindAtCoord

[Українська](UO-Topic-search#uo-findatcoord) · [Русский](RU-UO-Topic-search#uo-findatcoord) · [English](EN-UO-Topic-search#uo-findatcoord) · [Deutsch](DE-UO-Topic-search#uo-findatcoord) · [Français](FR-UO-Topic-search#uo-findatcoord) · [Italiano](IT-UO-Topic-search#uo-findatcoord) · [Español](ES-UO-Topic-search#uo-findatcoord) · [繁體中文](ZH-TW-UO-Topic-search#uo-findatcoord) · [日本語](JA-UO-Topic-search#uo-findatcoord) · [한국어](KO-UO-Topic-search#uo-findatcoord)

<a name="uo-findatcoord-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.FindAtCoord(object? arg0, object? arg1);
```

Шукає завантажені об'єкти світу на одній точній клітинці X/Y поточної картки.

<a name="uo-findatcoord-параметри"></a>
### Параметри

- `X` — світова координата по горизонталі, int 0..65535. Обов'язкова; це не пікселі вікна контейнера.
- `Y` — світова координата по вертикалі, int 0..65535. Обов'язкова. Додаткових параметрів Z, карти, type або радіусу немає.

<a name="uo-findatcoord-повернене-значення"></a>
### Повернене значення

int — serial першого відповідного об'єкта у списку результатів цього клієнта. 0: збігів немає, персонаж відсутній/віддалений або координати поза 0..65535. Це ID об'єкта, не type, кількість або bool. Зберігаються всі 32 біта; перевіряйте != 0, не == true і не > 0. Той самий ID записується в FindItem().

<a name="uo-findatcoord-поведінка"></a>
### Поведінка

- Перевіряє невіддалені Item на землі та Mobile, включаючи самого персонажа на цій клітці. Вміст контейнерів та одягнені речі виключені: їх X/Y не можна вважати координатами світу. Serial зі списку Ignore виключаються.
- Підходять усі висоти Z на заданих X/Y. FindDistance та FindVertical не обмежують цей пошук точної клітини. Видно лише завантажені об'єкти поточного світу; ландшафт, статика та інша карта не завантажуються. Пакети не надсилаються, target не відкривається, предмети не переміщуються.
- Кожен дзвінок спочатку очищає попередній пошук. FindCount() вважає об'єкти, FindFullQuantity() підсумовує одиниці в стопках (Mobile додає одну), GetFoundItems() повертає знайдені serial. Спочатку обходяться Item, потім Mobile; всередині колекцій діє поточний порядок перерахування. Збережіть список до наступного пошуку, який замінить результати.
- Порядок вибору та фільтри вище описують реалізацію цього клієнта.

<a name="uo-findatcoord-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-findatcoord-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.FindAtCoord(1445, 1690);
UO.Print("FindAtCoord: " + Convert.ToString(result));
```

<a name="uo-findatcoord-1-отримати-один-id---прямий-скрипт"></a>
#### 1. Отримати один ID - прямий скрипт

**Параметри та порядок виконання:**

- 1445 та 1690 — приклад світових X/Y: замініть їх своєю клітиною. id зберігає один serial; HEX виводить його у шістнадцятковому вигляді. != 0 перевіряє наявність результату, не кількість.

```csharp
var id = UO.FindAtCoord(1445, 1690);
if (Truth(id != 0))
{
    UO.Print(Hex(id));
}
else
{
    UO.Print("No loaded object");
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findatcoord-2-переглянути-всі-обєкти-на-клітці-персонажа--функція-сценарію"></a>
#### 2. Переглянути всі об'єкти на клітці персонажа – функція сценарію

**Параметри та порядок виконання:**

- x/y читаються у персонажа; ids зберігає список поточного пошуку. Кожен id означає один об'єкт, включаючи цілу стопку. GetType(id) читає graphic/body. Предмети не вибираються та не використовуються.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX("self");
    var y = UO.GetY("self");
    UO.FindAtCoord(x, y);
    var ids = UO.GetFoundItems();
    foreach (var id in ids)
    {
        UO.Print(Hex(id) + " type=" + Hex(UO.GetType(id)));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findatcoord-3-повна-функція-countgraphicat---клас-сценарію"></a>
#### 3. Повна функція CountGraphicAt - клас сценарію

**Параметри та порядок виконання:**

- CountGraphicAt(x, y, graphic) один раз шукає клітинку, перебирає збережені ID і рахує об'єкти з потрібною графікою. graphic = 0x0EED - золото. Повертається кількість об'єктів/стопок, не сума одиниць та не true/false; один стос дає один. Функція повністю визначена після Main.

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
        var count = CountGraphicAt(1445, 1690, 0x0EED);
        UO.Print("Objects/stacks: " + Convert.ToString(count));
        return null;
    }

    dynamic CountGraphicAt(dynamic x, dynamic y, dynamic graphic)
    {
        UO.FindAtCoord(x, y);
        var ids = UO.GetFoundItems();
        var count = 0;
        foreach (var id in ids)
        {
            if (Truth(UO.GetType(id) == graphic))
            {
                count += 1;
            }
        }

        return count;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findbynotoriety"></a>
## UO.FindByNotoriety

[Українська](UO-Topic-search#uo-findbynotoriety) · [Русский](RU-UO-Topic-search#uo-findbynotoriety) · [English](EN-UO-Topic-search#uo-findbynotoriety) · [Deutsch](DE-UO-Topic-search#uo-findbynotoriety) · [Français](FR-UO-Topic-search#uo-findbynotoriety) · [Italiano](IT-UO-Topic-search#uo-findbynotoriety) · [Español](ES-UO-Topic-search#uo-findbynotoriety) · [繁體中文](ZH-TW-UO-Topic-search#uo-findbynotoriety) · [日本語](JA-UO-Topic-search#uo-findbynotoriety) · [한국어](KO-UO-Topic-search#uo-findbynotoriety)

<a name="uo-findbynotoriety-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.FindByNotoriety(object? arg0, object? arg1);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29, object? arg30);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29, object? arg30, object? arg31);
```

Знаходить найближчого іншого персонажа/NPC з одним із зазначених статусів notoriety. Корисна, коли потрібно спочатку вибрати супротивника, союзника або мету, що спостерігається, а вже потім окремо вирішувати, атакувати її чи слідувати за нею.

<a name="uo-findbynotoriety-параметри"></a>
### Параметри

- `distance` — Горизонтальний радіус у клітинах включно: 5 допускає відстань 0..5. Відстань — max(abs(dx),abs(dy)), тому сусідня діагональ теж 1. За замовчуванням або за негативного числа береться UO.FindDistance(), а не безлімітний пошук. 0 залишає ту ж клітину X/Y. Чи не довжина маршруту; перешкоди та поверхи цим параметром не перевіряються.
- `notoriety` — статус ставлення до персонажа, отриманий від сервера: 0 — невідомий, 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 — Invulnerable. Число означає один статус; "5|6" або масив чисел — будь-який із перелічених. Це не колір одягу й не клас. Від’ємне число (зазвичай -1), 0xFFFF, "any", порожній рядок або окремий порожній масив вимикають цей фільтр. Некоректний рядок без допустимих чисел не знаходить нікого. Порядок статусів не визначає пріоритет. Фільтр 5 вибирає Enemy, а не автоматично будь-якого NPC/монстра; реальні значення залежать від сервера. Кілька значень об’єднуються як OR: число 5, рядок "5|6" або плоский масив чисел/числових рядків. Можна поєднати плоский масив та окремі аргументи. Порядок значень не визначає пріоритет. Нечислові токени виключаються; повністю помилкова маска не знаходить нічого. Вкладені масиви не є числами й ігноруються як помилкові елементи; багатовимірні маски не підтримуються.
- `notoriety2` - Необов'язкова додаткова маска notoriety; ті ж форми, що й у notoriety. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `notoriety3` - Необов'язкова додаткова маска notoriety; ті ж форми, що й у notoriety. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `notoriety4` - Необов'язкова додаткова маска notoriety; ті ж форми, що й у notoriety. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `notoriety5` - Необов'язкова додаткова маска notoriety; ті ж форми, що й у notoriety. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `notoriety6` - Необов'язкова додаткова маска notoriety; ті ж форми, що й у notoriety. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `notoriety7` - Необов'язкова додаткова маска notoriety; ті ж форми, що й у notoriety. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `notoriety8` - Необов'язкова додаткова маска notoriety; ті ж форми, що й у notoriety. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `notoriety9` - Необов'язкова додаткова маска notoriety; ті ж форми, що й у notoriety. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `notoriety10` - Необов'язкова додаткова маска notoriety; ті ж форми, що й у notoriety. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `notoriety11` - Необов'язкова додаткова маска notoriety; ті ж форми, що й у notoriety. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `notoriety12` - Необов'язкова додаткова маска notoriety; ті ж форми, що й у notoriety. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `notoriety13` - Необов'язкова додаткова маска notoriety; ті ж форми, що й у notoriety. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `notoriety14` - Необов'язкова додаткова маска notoriety; ті ж форми, що й у notoriety. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `notoriety15` - Необов'язкова додаткова маска notoriety; ті ж форми, що й у notoriety. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `notoriety16` - Необов'язкова додаткова маска notoriety; ті ж форми, що й у notoriety. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `notoriety17` - Необов'язкова додаткова маска notoriety; ті ж форми, що й у notoriety. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `notoriety18` - Необов'язкова додаткова маска notoriety; ті ж форми, що й у notoriety. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `notoriety19` - Необов'язкова додаткова маска notoriety; ті ж форми, що й у notoriety. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `notoriety20` - Необов'язкова додаткова маска notoriety; ті ж форми, що й у notoriety. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `notoriety21` - Необов'язкова додаткова маска notoriety; ті ж форми, що й у notoriety. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `notoriety22` - Необов'язкова додаткова маска notoriety; ті ж форми, що й у notoriety. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `notoriety23` - Необов'язкова додаткова маска notoriety; ті ж форми, що й у notoriety. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `notoriety24` - Необов'язкова додаткова маска notoriety; ті ж форми, що й у notoriety. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `notoriety25` - Необов'язкова додаткова маска notoriety; ті ж форми, що й у notoriety. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `notoriety26` - Необов'язкова додаткова маска notoriety; ті ж форми, що й у notoriety. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `notoriety27` - Необов'язкова додаткова маска notoriety; ті ж форми, що й у notoriety. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `notoriety28` - Необов'язкова додаткова маска notoriety; ті ж форми, що й у notoriety. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `notoriety29` - Необов'язкова додаткова маска notoriety; ті ж форми, що й у notoriety. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `notoriety30` - Необов'язкова додаткова маска notoriety; ті ж форми, що й у notoriety. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.
- `notoriety31` - Необов'язкова додаткова маска notoriety; ті ж форми, що й у notoriety. Поєднується з попередніми через OR, не задає окремий радіус, hue, Z або пріоритет.

<a name="uo-findbynotoriety-повернене-значення"></a>
### Повернене значення

int — serial обраного mobile або 0, якщо потрібного немає. Це ID, і ні graphic/type, кількість знайдених об'єктів або true/false: використовуйте if (found != 0) { ... }, не знайдено == true. Знайдений ID можна передати UO.AddObject, UO.Attack або UO.Follow, але кожна ігрова дія викликається окремо.

<a name="uo-findbynotoriety-поведінка"></a>
### Поведінка

- Пошук читає тільки мобільні, вже завантажені клієнтом; знищені записи та Ignore виключені. Сам виклик не відкриває target, не атакує, не йде до мети і не просить сервера віддалені об'єкти.
- Відстань - геометрична max (abs (dx), abs (dy)), не довжина маршруту. Близькість не гарантує відсутність стіни чи доступність іншого поверху. Стан може змінитися після повернення.
- Життя, скритність та лінія огляду автоматично не перевіряються. Якщо вони важливі, використовуйте GetMobiles з aliveOnly/visibleOnly або свої перевірки. Наявність сервера статусу Enemy не робить будь-якого NPC відповідним.
- Не змінює FindItem, FindCount або GetFoundItems. Ці поля можуть містити результати попередньої команди: використовуйте безпосередньо повернутий ID.
- Мінімум два аргументи: distance, notoriety. Максимум 32: радіус і до 31 маски. Для більшої кількості значень передайте плоский масив одним аргументом. Видалення фільтра: -1/any/0xFFFF/порожній рядок або порожній масив окремо. Якщо поряд зазначені конкретні коди, вони зберігають обмеження.
- Виключає self. Дотримується UO.FindVertical() як межа різниці Z; параметра maxZ у цій команді немає. Завжди вибирає найближчого, за рівності — менший serial. Аргумент після notoriety - ще notoriety, не nearest і body.

<a name="uo-findbynotoriety-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-findbynotoriety-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.FindByNotoriety(12, "5|6");
UO.Print("FindByNotoriety: " + Convert.ToString(result));
```

<a name="uo-findbynotoriety-1-вибрати-найближчу-мету-та-зберегти-її-імя--прямий-скрипт"></a>
#### 1. Вибрати найближчу мету та зберегти її ім'я — прямий скрипт

**Параметри та порядок виконання:**

- Збережений opponent можна використовувати пізніше; цей приклад не атакує. Також діє поточний FindVertical, навіть якщо ціль близька по X/Y.

```csharp
var found = UO.FindByNotoriety(12, "5|6");
if (Truth(found != 0))
{
    UO.AddObject("opponent", found);
    UO.Print("Selected: " + UO.GetName(found));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findbynotoriety-2-список-статусів-з-масиву-плюс-окремий-код--функція-сценарію"></a>
#### 2. Список статусів з масиву плюс окремий код – функція сценарію

**Параметри та порядок виконання:**

- allowed містить Enemy, окремий 6 додає Murderer. Статуси поєднуються, а не сортуються за пріоритетом. Приклад просить атаку одного знайденого живого mobile; правила сервера визначають допустимість.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] allowed = new dynamic[checked((int)(0) + 1)];
    allowed[0] = 5;
    var found = UO.FindByNotoriety(8, allowed, 6);
    if (Truth(found != 0) && !(Truth(UO.IsDead(found))))
    {
        UO.Attack(found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findbynotoriety-3-повна-функція-пошуку-на-однаковій-висоті--клас-сценарію"></a>
#### 3. Повна функція пошуку на однаковій висоті – клас сценарію

**Параметри та порядок виконання:**

- radius - радіус X/Y у клітинах. FindVertical(0) вимагає однакову Z; це не перевірка поверху чи стін. Функція повертає ID/0, а Finally зберігає налаштування інших частин скрипту.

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
        var found = FindOpponentAtSameLevel(10);
        if (Truth(found != 0))
        {
            UO.AddObject("same_level", found);
        }

        return null;
    }

    dynamic FindOpponentAtSameLevel(dynamic radius)
    {
        var previous = UO.FindVertical();
        try
        {
            UO.FindVertical(0);
            return UO.FindByNotoriety(radius, "5|6");
        }
        finally
        {
            UO.FindVertical(previous);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findcount"></a>
## UO.FindCount

[Українська](UO-Topic-search#uo-findcount) · [Русский](RU-UO-Topic-search#uo-findcount) · [English](EN-UO-Topic-search#uo-findcount) · [Deutsch](DE-UO-Topic-search#uo-findcount) · [Français](FR-UO-Topic-search#uo-findcount) · [Italiano](IT-UO-Topic-search#uo-findcount) · [Español](ES-UO-Topic-search#uo-findcount) · [繁體中文](ZH-TW-UO-Topic-search#uo-findcount) · [日本語](JA-UO-Topic-search#uo-findcount) · [한국어](KO-UO-Topic-search#uo-findcount)

<a name="uo-findcount-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.FindCount();
int UO.FindCount(object? arg0);
```

Читає кількість одиниць у зазначеній стопці, якщо передано ID. Форма без аргументів зберігає окреме значення: кількість об'єктів останнього пошуку.

<a name="uo-findcount-параметри"></a>
### Параметри

- `id` — Serial/ID конкретного об'єкта: int, десятковий/hex-рядок або встановлений аліас self, backpack, lasttarget, lastobject або ім'я AddObject. Це не graphic/type. Необов'язковий аргумент. При переданому ID читається поточний Amount цього предмета. Аліас finditem явно вибирає перший результат пошуку. Без аргументу повертається кількість знайдених об'єктів.

<a name="uo-findcount-повернене-значення"></a>
### Повернене значення

int: FindCount(id) - кількість одиниць у зазначеній стопці (Amount); звичайний одиночний предмет дає 1, невідомий/віддалений предмет, помилковий аліас або Mobile дають 0. FindCount() без ID - кількість об'єктів в останньому пошуку: один стос вважається одним об'єктом незалежно від Amount. Наприклад, три стоси по 20, 50 і 100: FindCount()=3, FindCount(ID другий стоси) =50, FindFullQuantity()=170.

<a name="uo-findcount-поведінка"></a>
### Поведінка

- FindCount(id) еквівалентна читання GetQuantity(id), не запускає пошук і не змінює FindItem/FindCount()/FindFullQuantity/GetFoundItems.
- ID означає serial конкретного предмета, не type. Зміна кількості відображається за наступного виклику FindCount(id). Кількість у віддаленому предметі дорівнює 0; це не автоматичний пошук іншої стопки.
- Вихідна сумісність без аргументів збережена: FindCount() рахує об'єкти. FindQuantity() читає один знайдений стос, FindFullQuantity() підсумовує одиниці за останнім пошуком.
- Дані належать до останнього звичайного пошуку цього скрипта. FindType з 1–5 аргументами, FindTypeEx, Count/CountEx/CountGround замінюють результати. Розширені фільтровані команди персонажів не повинні змінювати цей знімок.
- Новий пошук без збігів обнуляє FindItem, FindCount та FindFullQuantity та очищує GetFoundItems. Читання результату саме собою новий пошук не запускає.

<a name="uo-findcount-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-findcount-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
UO.FindType(0x0EED, -1, "backpack");
var result = UO.FindCount();
UO.Print("FindCount: " + Convert.ToString(result));
```

<a name="uo-findcount-1-кількість-у-конкретній-стопці-по-id--прямий-скрипт"></a>
#### 1. Кількість у конкретній стопці по ID — прямий скрипт

**Параметри та порядок виконання:**

- id=0x40001234 - приклад serial стоси. Замініть своїм ID предмета.
- Стопка з 50 одиниць поверне 50; одиночний предмет - 1; невідомий ID - 0.

```csharp
var amount = UO.FindCount("0x40001234");
UO.Print("Units: " + Convert.ToString(amount));
```

<a name="uo-findcount-2-знайти-предмет-та-прочитати-його-кількість--функція-сценарію"></a>
#### 2. Знайти предмет та прочитати його кількість – функція сценарію

**Параметри та порядок виконання:**

- FindType отримує type золота 0x0EED, будь-який hue=-1, область backpack і повертає serial.
- У FindCount передається повернутий serial item. Сам type 0x0EED сюди передавати не можна.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var units = UO.FindCount(item);
        UO.Print(Convert.ToString(units));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findcount-3-кількість-в-останній-меті-та-в-збереженому-імені--клас-сценарію"></a>
#### 3. Кількість в останній меті та в збереженому імені – клас сценарію

**Параметри та порядок виконання:**

- lasttarget повинен вказувати на предмет. AddObject зберігає цей serial під ім'ям selected_stack.
- FindCount дозволяє ім'я в ID і читає Amount. Якщо вибрано ціль-персонаж, повертається 0.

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
        var item = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(item)))
        {
            UO.AddObject("selected_stack", item);
            UO.Print(Convert.ToString(UO.FindCount("selected_stack")));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-findcount-4-виміряти-результат-пошуку-золота--прямий-скрипт"></a>
#### 4. Виміряти результат пошуку золота – прямий скрипт

**Параметри та порядок виконання:**

- type=0x0EED - золото; color=-1 - будь-який hue; backpack — лише прямий вміст рюкзака у цій формі FindType.
- int — кількість знайдених items/персонажів, 0 без збігів. Одна стопка з 1000 одиниць вважається одним об'єктом. Не сума одиниць, нею потрібен FindFullQuantity.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindCount();
UO.Print(Convert.ToString(value));
```

<a name="uo-findcount-5-порівняти-предмети-та-одиниці---функція-сценарію"></a>
#### 5. Порівняти предмети та одиниці - функція сценарію

**Параметри та порядок виконання:**

- Усі чотири читання відносяться до одного пошуку, доки між ними не викликано іншого пошуку.
- Наприклад, дві стопки по 50: Items = 2, First stack = 50, All units = 100; First ID містить унікальний ID однієї стопки.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findcount-6-зберегти-результат-до-наступного-пошуку--клас-сценарію"></a>
#### 6. Зберегти результат до наступного пошуку – клас сценарію

**Параметри та порядок виконання:**

- Перший type - золото, другий 0x0F7A - окремий тип реагенту. Нова команда змінює спільний знімок.
- saved залишається числом із першого пошуку. Друге читання відноситься до реагента навіть за відсутності збігів.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindCount();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindCount()));
        return null;
    }
}
```

---

<a name="uo-finddistance"></a>
## UO.FindDistance

[Українська](UO-Topic-search#uo-finddistance) · [Русский](RU-UO-Topic-search#uo-finddistance) · [English](EN-UO-Topic-search#uo-finddistance) · [Deutsch](DE-UO-Topic-search#uo-finddistance) · [Français](FR-UO-Topic-search#uo-finddistance) · [Italiano](IT-UO-Topic-search#uo-finddistance) · [Español](ES-UO-Topic-search#uo-finddistance) · [繁體中文](ZH-TW-UO-Topic-search#uo-finddistance) · [日本語](JA-UO-Topic-search#uo-finddistance) · [한국어](KO-UO-Topic-search#uo-finddistance)

<a name="uo-finddistance-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.FindDistance();
void UO.FindDistance(object? arg0);
```

Читає або змінює за замовчуванням горизонтальний радіус пошуку.

<a name="uo-finddistance-параметри"></a>
### Параметри

- `value` - Необов'язковий int. Без аргументу читання; value - встановлення. Значення обмежується діапазоном 0..255; негативне стає 0, а не безлімітом. У новому runtime: 18; відновлений стан може містити інше значення. Дробова кількість усікається до нуля; допустимі також числові рядки double/0x. Використовуйте int, щоб уникнути неявного перетворення.

<a name="uo-finddistance-повернене-значення"></a>
### Повернене значення

Без аргументів: int — поточна межа (відстань у клітинах), не знайдена ID, кількість об'єктів або bool. 0 означає нульову межу, а не невдачу. З value: void - значення немає; це не true/false і не колишнє налаштування. Після встановлення прочитайте FindDistance(), щоб дізнатися збережене значення.

<a name="uo-finddistance-поведінка"></a>
### Поведінка

- Відстань: max(abs(dx), abs(dy)) від поточної точки відліку дальності клієнта; діагональна клітина вважається однією. Кордон вмикається. При 0 підходять лише об'єкти тих самих X/Y. Для мобільних відстань враховує кінцеву позицію черги кроків.
- Налаштування зберігається в runtime поточного скрипта; Його процедури використовують одне значення. У незалежних runtime налаштування окремі. Читання та запис не запускають пошук, не очищають FindItem/FindCount/GetFoundItems, не відправляють пакет, не рухають персонажа та не завантажують дальні об'єкти.
- FindTypeEx та FindTypesArrayEx використовують ці межі при пошуку на землі, але не всередині контейнера. Залишаються фільтри type, hue, Ignore та наявність завантаженого об'єкта. FindAtCoord ігнорує обидві межі. У розширених командах явні distance/maxZ можуть замінити налаштування; -1 у таких параметрах означає взяти налаштування, на відміну від установки самого налаштування -1. FindList також фільтрує Z під час пошуку в контейнерах; зазначений виняток контейнерів на нього не поширюється.
- Перед тимчасовим пошуком збережіть значення та відновіть його у Finally. Встановлення автоматично не скасовується. Finally працює при звичайному завершенні та перехоплюваній помилці скрипту; аварійну зупинку не можна використовувати як механізм очищення.

<a name="uo-finddistance-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-finddistance-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.FindDistance();
UO.Print("FindDistance: " + Convert.ToString(result));
```

<a name="uo-finddistance-1-читання-встановлення-та-обмеження-діапазону--прямий-скрипт"></a>
#### 1. Читання, встановлення та обмеження діапазону – прямий скрипт

**Параметри та порядок виконання:**

- previous зберігає фактичне налаштування. value:=5 задає звичайну межу; 1000 показує обмеження до 255. Print читає результат окремим дзвінком без аргументу. Finally відновлює previous.

```csharp
var previous = UO.FindDistance();
try
{
    UO.FindDistance(5);
    UO.Print(Convert.ToString(UO.FindDistance()));
    UO.FindDistance(1000);
    UO.Print(Convert.ToString(UO.FindDistance()));
}
finally
{
    UO.FindDistance(previous);
}
```

<a name="uo-finddistance-2-тимчасовий-пошук-на-землі--функція-сценарію"></a>
#### 2. Тимчасовий пошук на землі – функція сценарію

**Параметри та порядок виконання:**

- previous зберігає налаштування коду, що викликає. 5 змінює тільки FindDistance; друга межа залишається незмінною. "0x0EED" - графіка золота, - "1" - будь-який "hue", Container = - "1" - світ, "false" - без рекурсії контейнерів. id - один serial; != 0 перевіряє наявність. FindCount вважає цілі об'єкти/стопки. Finally відновлює налаштування, а не перелік результатів.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindDistance();
    try
    {
        UO.FindDistance(5);
        var id = UO.FindTypeEx(0x0EED, -1, -1, false);
        if (Truth(id != 0))
        {
            UO.Print(Hex(id) + ":" + Convert.ToString(UO.FindCount()));
        }
        else
        {
            UO.Print("0");
        }
    }
    finally
    {
        UO.FindDistance(previous);
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-finddistance-3-повна-функція-countgroundinrange---клас-сценарію"></a>
#### 3. Повна функція CountGroundInRange - клас сценарію

**Параметри та порядок виконання:**

- CountGroundInRange(graphic, radius, height) зберігає обидві межі, задає radius=5 і height=10, шукає graphic=0x0EED і повертає FindCount(). Стопка вважається одним об'єктом. Повна функція наведена після Main. Finally відновлює обидві межі навіть у виході через return; результат пошуку залишається доступним.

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
        var count = CountGroundInRange(0x0EED, 5, 10);
        UO.Print(Convert.ToString(count));
        return null;
    }

    dynamic CountGroundInRange(dynamic graphic, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypeEx(graphic, -1, -1, false);
            return UO.FindCount();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }
}
```

---

<a name="uo-findfullquantity"></a>
## UO.FindFullQuantity

[Українська](UO-Topic-search#uo-findfullquantity) · [Русский](RU-UO-Topic-search#uo-findfullquantity) · [English](EN-UO-Topic-search#uo-findfullquantity) · [Deutsch](DE-UO-Topic-search#uo-findfullquantity) · [Français](FR-UO-Topic-search#uo-findfullquantity) · [Italiano](IT-UO-Topic-search#uo-findfullquantity) · [Español](ES-UO-Topic-search#uo-findfullquantity) · [繁體中文](ZH-TW-UO-Topic-search#uo-findfullquantity) · [日本語](JA-UO-Topic-search#uo-findfullquantity) · [한국어](KO-UO-Topic-search#uo-findfullquantity)

<a name="uo-findfullquantity-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.FindFullQuantity();
```

Читає загальну кількість одиниць у знімку останнього пошуку.

<a name="uo-findfullquantity-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-findfullquantity-повернене-значення"></a>
### Повернене значення

int - сума max(1, Amount) знайдених предметів; кожен знайдений персонаж додає 1. 0 без збігів. Дві стоси по 50 дають 100, а FindCount дасть ?2?. Це знімок на момент пошуку, не завжди оновлювана сума.

<a name="uo-findfullquantity-поведінка"></a>
### Поведінка

- Дані належать до останнього звичайного пошуку цього скрипта. FindType з 1–5 аргументами, FindTypeEx, Count/CountEx/CountGround замінюють результати. Розширені фільтровані команди персонажів не повинні змінювати цей знімок.
- Новий пошук без збігів обнуляє FindItem, FindCount та FindFullQuantity та очищує GetFoundItems. Читання результату саме собою новий пошук не запускає.

<a name="uo-findfullquantity-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-findfullquantity-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.FindFullQuantity();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findfullquantity-1-виміряти-результат-пошуку-золота--прямий-скрипт"></a>
#### 1. Виміряти результат пошуку золота – прямий скрипт

**Параметри та порядок виконання:**

- type=0x0EED - золото; color=-1 - будь-який hue; backpack — лише прямий вміст рюкзака у цій формі FindType.
- int - сума max(1, Amount) знайдених предметів; кожен знайдений персонаж додає 1. 0 без збігів. Дві стоси по 50 дають 100, а FindCount дасть ?2?. Це знімок на момент пошуку, не завжди оновлювана сума.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindFullQuantity();
UO.Print(Convert.ToString(value));
```

<a name="uo-findfullquantity-2-порівняти-предмети-та-одиниці---функція-сценарію"></a>
#### 2. Порівняти предмети та одиниці - функція сценарію

**Параметри та порядок виконання:**

- Усі чотири читання відносяться до одного пошуку, доки між ними не викликано іншого пошуку.
- Наприклад, дві стопки по 50: Items = 2, First stack = 50, All units = 100; First ID містить унікальний ID однієї стопки.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findfullquantity-3-зберегти-результат-до-наступного-пошуку--клас-сценарію"></a>
#### 3. Зберегти результат до наступного пошуку – клас сценарію

**Параметри та порядок виконання:**

- Перший type - золото, другий 0x0F7A - окремий тип реагенту. Нова команда змінює спільний знімок.
- saved залишається числом із першого пошуку. Друге читання відноситься до реагента навіть за відсутності збігів.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindFullQuantity();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindFullQuantity()));
        return null;
    }
}
```

---

<a name="uo-finditem"></a>
## UO.FindItem

[Українська](UO-Topic-search#uo-finditem) · [Русский](RU-UO-Topic-search#uo-finditem) · [English](EN-UO-Topic-search#uo-finditem) · [Deutsch](DE-UO-Topic-search#uo-finditem) · [Français](FR-UO-Topic-search#uo-finditem) · [Italiano](IT-UO-Topic-search#uo-finditem) · [Español](ES-UO-Topic-search#uo-finditem) · [繁體中文](ZH-TW-UO-Topic-search#uo-finditem) · [日本語](JA-UO-Topic-search#uo-finditem) · [한국어](KO-UO-Topic-search#uo-finditem)

<a name="uo-finditem-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.FindItem();
```

Читає serial першого результату останнього звичайного пошуку.

<a name="uo-finditem-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-finditem-повернене-значення"></a>
### Повернене значення

int — serial/ID першого знайденого об'єкта, 0 за відсутності результату. Це числовий serial, тоді як FindType повертає hex-рядок або порожній рядок. Чи не повертає type.

<a name="uo-finditem-поведінка"></a>
### Поведінка

- Дані належать до останнього звичайного пошуку цього скрипта. FindType з 1–5 аргументами, FindTypeEx, Count/CountEx/CountGround замінюють результати. Розширені фільтровані команди персонажів не повинні змінювати цей знімок.
- Новий пошук без збігів обнуляє FindItem, FindCount та FindFullQuantity та очищує GetFoundItems. Читання результату саме собою новий пошук не запускає.

<a name="uo-finditem-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-finditem-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.FindItem();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-finditem-1-виміряти-результат-пошуку-золота--прямий-скрипт"></a>
#### 1. Виміряти результат пошуку золота – прямий скрипт

**Параметри та порядок виконання:**

- type=0x0EED - золото; color=-1 - будь-який hue; backpack — лише прямий вміст рюкзака у цій формі FindType.
- int — serial/ID першого знайденого об'єкта, 0 за відсутності результату. Це числовий serial, тоді як FindType повертає hex-рядок або порожній рядок. Чи не повертає type.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindItem();
UO.Print(Convert.ToString(value));
```

<a name="uo-finditem-2-порівняти-предмети-та-одиниці---функція-сценарію"></a>
#### 2. Порівняти предмети та одиниці - функція сценарію

**Параметри та порядок виконання:**

- Усі чотири читання відносяться до одного пошуку, доки між ними не викликано іншого пошуку.
- Наприклад, дві стопки по 50: Items = 2, First stack = 50, All units = 100; First ID містить унікальний ID однієї стопки.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-finditem-3-зберегти-результат-до-наступного-пошуку--клас-сценарію"></a>
#### 3. Зберегти результат до наступного пошуку – клас сценарію

**Параметри та порядок виконання:**

- Перший type - золото, другий 0x0F7A - окремий тип реагенту. Нова команда змінює спільний знімок.
- saved залишається числом із першого пошуку. Друге читання відноситься до реагента навіть за відсутності збігів.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindItem();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindItem()));
        return null;
    }
}
```

---

<a name="uo-findlist"></a>
## UO.FindList

[Українська](UO-Topic-search#uo-findlist) · [Русский](RU-UO-Topic-search#uo-findlist) · [English](EN-UO-Topic-search#uo-findlist) · [Deutsch](DE-UO-Topic-search#uo-findlist) · [Français](FR-UO-Topic-search#uo-findlist) · [Italiano](IT-UO-Topic-search#uo-findlist) · [Español](ES-UO-Topic-search#uo-findlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-findlist) · [日本語](JA-UO-Topic-search#uo-findlist) · [한국어](KO-UO-Topic-search#uo-findlist)

<a name="uo-findlist-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.FindList(object? arg0);
string UO.FindList(object? arg0, object? arg1);
string UO.FindList(object? arg0, object? arg1, object? arg2);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Шукає завантажені предмети або mobiles за декількома type/hue. Повертає перший serial рядком та зберігає весь упорядкований результат для FindItem, FindCount та GetFoundItems.

<a name="uo-findlist-параметри"></a>
### Параметри

- `list` — Ім'я непустого набору AddFindList; або плоский масив числових type; або рядок типів з роздільниками |, кома, точка з комою або пробіл, наприклад "0x0EED|0x0F7A". Масив/рядок типів використовують будь-який hue. Пари [type,hue] всередині масиву не підтримуються; для hue створіть іменований набір. Порядок записів визначає пріоритет. Graphic/type предмета чи body mobile, а чи не його serial. Зазвичай int 0..65535, включаючи 0x0EED; -1 або 0xFFFF означають будь-який type при пошуку. Вказуйте значення на запис. Декілька типів додаються окремими дзвінками.
- `container` — За замовчуванням -1: речі, чий кореневий контейнер — персонаж (у тому числі вкладені сумки та екіпірування). "my" = -1. ground, "ground", UO.Ground(), числові 0 або 1 вибирають світ: предмети на землі та mobiles, крім self. "backpack" або serial контейнера > 1 шукають тільки прямий вміст, без рекурсії. Об'єктний аліас дозволяється як serial; невірний аліас може дати 0, тому перевірте його через GetSerial заздалегідь.
- `distance` - Невід'ємний радіус клітин по max(abs(dx),abs(dy)); діагональ - одна клітина. Чинить на пошук ground; прямий вміст контейнера на відстані не обмежується. За замовчуванням та за негативного аргументу береться UO.FindDistance(). 0 - ті ж X/Y.
- `notoriety` — За замовчуванням1будь-який код. Одне число, рядок "5|6або плоский масив чисел задають дозволені коди mobiles; при такому фільтрі Items виключені. 0 невідомо, 1 innocent, 2 ally, 3 gray, 4 criminal, 5 enemy, 6 murderer, 7 invulnerable; сенс відносин ставить сервер. Порожня маска/any/-1 без конкретних кодів не обмежує. При змішуванні wildcard і кодів конкретні коди залишаються обмеженням. Нечислові токени ігноруються поруч із коректними; маска тільки з помилкових токенів не знаходить нічого.
- `nearest` — За замовчуванням false. false/0: спочатку пріоритет запису list, потім менший serial. true/1: спочатку відстань, потім пріоритет запису, потім serial. Це порядок, а чи не додатковий фільтр.
- `maxZ` — Допустима абсолютна відмінність Z від персонажа включно. За умовчанням або за негативного аргументу використовується UO.FindVertical(); 0 допускає лише однакову Z. Для явного serial контейнера >1 береться Z завантаженого контейнера (якщо його немає - Z речі); для інших режимів - Z кандидата. Координати речі в Gump не є висотою світу.
- `includeIgnored` — За замовчуванням false: serial з Ignore даного runtime виключаються. true/1 включає їх тільки в цей пошук і не очищує Ignore.

<a name="uo-findlist-повернене-значення"></a>
### Повернене значення

string: hex-serial першого результату (наприклад "0x40000011") або порожній рядок "" за відсутності збігів. Це ID, не type, кількість і не bool: перевіряйте result != "", а не result == true. При нормальному непустому запиті "FindItem" зберігає той же "ID" числом, "FindCount" () - число distinct об'єктів, "GetFoundItems" () - масив їх числових "serial".

<a name="uo-findlist-поведінка"></a>
### Поведінка

- Від 1 до 7 позиційних аргументів; пропускати можна лише хвіст. Щоб встановити maxZ, явно передайте попередні аргументи. Пошук синхронний за локально завантаженим станом: не відкриває контейнер, не підвантажує вміст, не перевіряє лінію огляду/доступність та не атакує.
- Кожен об'єкт включається один раз, навіть якщо збігся з кількома правилами. Його пріоритет - перший збіг запис. Невідоме ім'я намагається розбиратися як рядок типів; нечитаний type/hue викликає помилку перетворення.
- Непустий запит очищає попередні FindItem/FindCount/GetFoundItems до відбору; відсутність збігів залишає порожні результати. Виняток: порожній масив або порожній рядок list повертають до звернення до пошуку і зберігають колишні результати. Не рахуйте FindCount після такого виклику новим результатом.
- Зміна визначень AddFindList/ClearFindList/DeleteFindList не змінює знайдений набір. Інший пошук у цьому runtime замінює FindItem та загальний масив, тому зберігайте GetFoundItems перед вкладеним пошуком.
- Визначення перебувають у стані даного скриптового runtime. Самостійний інший runtime має свій набір; закриття вікна IDE не є очищенням цих правил. Це не файл налаштувань та не список глобальних об'єктів гри.
- AddFindList дописує запис до кінця; повторення не видаляються. Для повторної підготовки свого набору спершу викликайте ClearFindList("ім'я"). Зміна визначень не очищає вже отримані FindItem/FindCount/GetFoundItems.
- Запис зберігає текстові поля. Числовий літерал "0x0EED" зберігається як "3821", рядок "0x0EED" - як "0x0EED". Пошук перетворює обидва варіанти на число, а DeleteFindList порівнює саме збережений текст. Використовуйте однакову форму при додаванні та видаленні.
- Невідоме ім'я в FindList не є порожнім зареєстрованим набором: двигун намагається розібрати його як список числових типів. Число ім'я викликає помилку перетворення. Після видалення останнього запису створіть новий набір до пошуку цього імені.

<a name="uo-findlist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-findlist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.FindList(new[] { 0x0EED }, "backpack");
UO.Print("FindList: " + Convert.ToString(result));
```

<a name="uo-findlist-1-вибрати-ресурс-за-пріоритетом-і-перенести-один-стос---прямий-скрипт"></a>
#### 1. Вибрати ресурс за пріоритетом і перенести один стос - прямий скрипт

**Параметри та порядок виконання:**

- За false золото має пріоритет перед другим type навіть на більшій відстані. Радіус 2 і maxZ=5 обмежують кандидатів; вони не гарантують права підняти річ.
- Це реальна ігрова дія: переноситься лише перший знайдений об'єкт. Результат MoveItem не означає підтвердження сервером всього переміщення.

```csharp
BuildLoot();
var item = UO.FindList("loot", "ground", 2, -1, false, 5);
if (Truth(item == ""))
{
    return null;
}
var accepted = UO.MoveItem(item, 0, "backpack");
if (Truth(accepted == 0))
{
    UO.Print("Move was not accepted");
}

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findlist-2-зберегти-найближчого-mobile-із-двох-notoriety--функція-сценарію"></a>
#### 2. Зберегти найближчого mobile із двох notoriety — функція сценарію

**Параметри та порядок виконання:**

- Сім параметрів: два body, світ, радіус 12, коди 5 або 6, найближчий першим, різниця Z не більше 10, ігноровані виключені. Тут лише вибір та збереження; атакуючий скрипт повинен окремо перевірити відповідні умови.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.FindList("0x0190|0x0191", "ground", 12, "5|6", true, 10, false);
    if (Truth(target != ""))
    {
        UO.AddObject("candidate", target);
        UO.Print("Candidate: " + UO.GetName(target));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findlist-3-порахувати-запаси-кількох-типів-із-масиву--клас-сценарію"></a>
#### 3. Порахувати запаси кількох типів із масиву – клас сценарію

**Параметри та порядок виконання:**

- оголошення змінної types[1] створює індекси 0 і 1 у цьому движку. Підсумовуються одиниці двох видів, а чи не число стосів. backpack обмежений прямим вмістом; вкладені сумки сюди не входять.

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
        types[0] = 0x0EED;
        types[1] = 0x0F7A;
        var first = UO.FindList(types, "backpack");
        var total = 0;
        if (Truth(first != ""))
        {
            var items = UO.GetFoundItems();
            foreach (var item in items)
            {
                total += UO.FindCount(item);
            }
        }

        if (Truth(total < 100))
        {
            UO.Print("Stock below limit: " + Convert.ToString(total));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findman"></a>
## UO.FindMan

[Українська](UO-Topic-search#uo-findman) · [Русский](RU-UO-Topic-search#uo-findman) · [English](EN-UO-Topic-search#uo-findman) · [Deutsch](DE-UO-Topic-search#uo-findman) · [Français](FR-UO-Topic-search#uo-findman) · [Italiano](IT-UO-Topic-search#uo-findman) · [Español](ES-UO-Topic-search#uo-findman) · [繁體中文](ZH-TW-UO-Topic-search#uo-findman) · [日本語](JA-UO-Topic-search#uo-findman) · [한국어](KO-UO-Topic-search#uo-findman)

<a name="uo-findman-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.FindMan();
dynamic UO.FindMan(object? arg0);
dynamic UO.FindMan(object? arg0, object? arg1);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Знаходить один serial по notoriety, відстані, висоті, тілу та hue. Застосовується попереднього вибору мети без автоматичної атаки.

<a name="uo-findman-параметри"></a>
### Параметри

- `notoriety` - Статус відношення до персонажа, отриманий від сервера: 0 - Невідомий, 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 - Invulnerable. Число означає один статус; "5|6або масив чисел - будь-який з перерахованих. Це не колір одягу і не клас. Негативне число (зазвичай -1), 0xFFFF, "any", порожній рядок або порожній масив окремо відключають цей фільтр. Некоректний рядок без допустимих чисел не знаходить нікого. Порядок статусів пріоритет не задає. Фільтр 5 вибирає Enemy, а не автоматично будь-якого NPC/монстра; реальні значення залежить від сервера.
- `distance` — Горизонтальний радіус у клітинах включно: 5 допускає відстань 0..5. Відстань — max(abs(dx),abs(dy)), тому сусідня діагональ теж 1. За замовчуванням або за негативного числа береться UO.FindDistance(), а не безлімітний пошук. 0 залишає ту ж клітину X/Y. Чи не довжина маршруту; перешкоди та поверхи цим параметром не перевіряються.
- `nearest` - true/1 за замовчуванням - найближчий, при рівній дистанції менший serial; false/0 - перший у списку клієнта, не найдальший.
- `maxZ` — максимальна abs(Z цілі - Z власного персонажа) включно, в одиницях Z світу. Це не кількість поверхів і не клітинки X/Y. maxZ=4 за Z гравця 10 допускає Z цілі 6..14; 0 вимагає однакової висоти. За замовчуванням/за від’ємного числа використовується UO.FindVertical(). На сходах однакова Z може виключити потрібну ціль. Навіть мала різниця Z не доводить доступність поверху.
- `body` — Graphic тіла персонажа/NPC, не ID конкретного персонажа і не type одягненої броні. Число, hex-рядок, рядок 0x0190|0x0191" або масив чисел. 0x0190 (400) - чоловік-людина; 0x0191 (401) - жінка-людина. Маска поєднує обидва тіла. Список автоматично не включає інші раси, привидів або перетворення; таблиці стандартних графічних типів тіла. Негативне число (-1 за умовчанням), 0xFFFF, "any", порожній рядок або порожній масив окремо - будь-яке тіло. Невідомий текст без допустимого числа дає результат.
- `color` — Hue самого mobile: int або числове/hex-рядок. Негативне число (-1 за умовчанням) і 0xFFFF - будь-який hue; 0 - саме hue 0, а не будь-яке значення. Чи не колір смужки notoriety і не відтінок одягу. Колір одягненої речі цей параметр не перевіряє.
- `includeSelf` - true/1 дозволяє self при дотриманні інших фільтрів; false/0 за умовчанням виключає. Ignore діє і для self.

<a name="uo-findman-повернене-значення"></a>
### Повернене значення

int serial, або 0 без результату. Перевіряйте id != 0; це не bool і не кількість. Не змінює FindItem/FindCount/GetFoundItems і не починає атаку.

<a name="uo-findman-поведінка"></a>
### Поведінка

- Пошук локальний: тільки вже завантажені mobiles. Враховується Ignore; self виключений, крім явного includeSelf=true у командах, що його підтримують. Контейнери та предмети не є мобільними.
- Умови застосовуються разом (AND). Допустимі альтернативи всередині body/notoriety об'єднані через OR. Пошук не змінює FindItem, FindCount та GetFoundItems.
- У body/notoriety маска з допустимими числами використовує саме їх: "any|5" однаково обмежує значенням 5. Порожні/невірні елементи поруч із допустимими числами ігноруються. Для відсутності обмеження передайте окремо -1. Не переносіть це правило на classMask: невідоме ім'я класу відхиляє весь список.
- Команди не відкривають область світу, не біжать до мети та не перевіряють прохідність маршруту. Між вибором та обробкою сервером стан світу може змінитися.
- Передача true та 1 рівнозначна для прапорів, false та 0 також. Інші ненульові числа теж перетворюються на true, але 8/9 не є окремими режимами; використовуйте зрозумілі true/false.
- Точний порядок: notoriety, distance, nearest, maxZ, body, color, includeSelf. Відрізняється від AttackNearest та GetMobiles.
- Немає параметрів classMask, aliveOnly або visibleOnly. За потреби перевіряйте знайдений ID окремо; для вибору серед усіх живих/видимих ​​використовуйте GetMobiles, щоб мертвий найближчий не заступав інших.

<a name="uo-findman-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-findman-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.FindMan(2, 12);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findman-1-знайти-та-зберегти-найближчого-союзника--прямий-скрипт"></a>
#### 1. Знайти та зберегти найближчого союзника — прямий скрипт

**Параметри та порядок виконання:**

- 2 - Ally, 12 - радіус. Решта: nearest=true, maxZ=FindVertical(), будь-яке body/hue, self виключено. Команда лише зберігає ціль, не атакує.

```csharp
var ally = UO.FindMan(2, 12);
if (Truth(ally == 0))
{
    return null;
}
UO.AddObject("ally_nearby", ally);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findman-2-вказати-кожну-умову-перед-подальшою-дією--функція-сценарію"></a>
#### 2. Вказати кожну умову перед подальшою дією – функція сценарію

**Параметри та порядок виконання:**

- Перевірка IsDead виконана окремо. body ставить тіла; bodyHue=-1 не обмежує їх hue. По одязі ця команда не класифікує.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = 5;
    var radius = 8;
    dynamic nearest = true;
    var height = 4;
    var bodies = "0x0190|0x0191";
    var bodyHue = -1;
    dynamic includeMe = false;
    var enemy = UO.FindMan(status, radius, nearest, height, bodies, bodyHue, includeMe);
    if (Truth(enemy != 0))
    {
        if (Truth(UO.IsDead(enemy) == 0))
        {
            UO.Attack(enemy);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findman-3-знайти-перший-mobile-з-конкретним-hue---клас-сценарію"></a>
#### 3. Знайти перший mobile з конкретним hue - клас сценарію

**Параметри та порядок виконання:**

- Перший -1 відключає notoriety, другий -1 відключає body. false у третій позиції вимикає сортування; останній false виключає self. Hue одяг не перевіряється.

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
        var chosenHue = 0x0455;
        var mobile = UO.FindMan(-1, 10, false, 8, -1, chosenHue, false);
        if (Truth(mobile == 0))
        {
            return null;
        }

        UO.AddObject("body_hue_match", mobile);
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findmobile"></a>
## UO.FindMobile

[Українська](UO-Topic-search#uo-findmobile) · [Русский](RU-UO-Topic-search#uo-findmobile) · [English](EN-UO-Topic-search#uo-findmobile) · [Deutsch](DE-UO-Topic-search#uo-findmobile) · [Français](FR-UO-Topic-search#uo-findmobile) · [Italiano](IT-UO-Topic-search#uo-findmobile) · [Español](ES-UO-Topic-search#uo-findmobile) · [繁體中文](ZH-TW-UO-Topic-search#uo-findmobile) · [日本語](JA-UO-Topic-search#uo-findmobile) · [한국어](KO-UO-Topic-search#uo-findmobile)

<a name="uo-findmobile-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.FindMobile();
int UO.FindMobile(object? arg0);
int UO.FindMobile(object? arg0, object? arg1);
int UO.FindMobile(object? arg0, object? arg1, object? arg2);
int UO.FindMobile(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.FindMobile(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Знаходить одного найближчого завантаженого персонажа/істота за спільними рядковими фільтрами. Самого гравця виключає.

<a name="uo-findmobile-параметри"></a>
### Параметри

- `stateFilter` - Зазвичай all / alive / dead; необов'язковий. Всі аргументи в реалізації є рядками фільтрів, тому можна об'єднати кілька слів в одному аргументі.
- `rangeFilter` — Зазвичай all/near (0..4) / medium (5..9) / far (від 10 до загального радіусу). Числовий радіус у цій позиції не приймається; загальна межа змінюється через UO.FindDistance(value).
- `verticalFilter` - all / above / below. above: candidate.Z > self.Z, нижче: candidate.Z < self.Z. Це не поверх і не числовий допуск Z.
- `directionOrKind` — Четверта позиція форми з чотирма аргументами: all, north/south/east/west чи human/npc/mob. Може бути складовим рядком.
- `directionFilter` — Четверта позиція форми з п'ятьма аргументами: all або порівняння X/Y north/south/east/west. Це розташування відносно self, а не напрям погляду.
- `kindFilter` - П'ята позиція: all / human / npc / mob. human включає чоловічі та жіночі тіла: 0x0190 — чоловік-людина, 0x0191 — жінка-людина, а також стандартні тіла ельфів/горгулій та привидів. Повний перелік: human. npc - IsNpc і human; mob - IsNpc і НЕ human. Слова monster та female не приймаються.

<a name="uo-findmobile-повернене-значення"></a>
### Повернене значення

int: serial одного mobile, або 0, якщо збігів немає. Це не кількість, не масив, не type і не bool. Перевірка found != 0 означає наявність результату; порівняння found == true неприпустимо в C#: int не порівнюється з bool.

<a name="uo-findmobile-поведінка"></a>
### Поведінка

- Застосовується в UO.FindMobile: від 0 до 5 аргументів. Пропущені хвостові аргументи дорівнюють all. Кожен аргумент може містити одне слово або кілька слів, розділених пробілом, табуляцією, комою, крапкою з комою, | або +. Усі умови об'єднуються через AND; символ | тут не означає OR.
- Пошук переглядає тільки завантажені mobiles, виключає self і обмежує відстань величиною max(1, UO.FindDistance()). Відстань вимірюється за правилом max(abs(dx), abs(dy)); діагональна клітина вважається однією. Для об'єктів, що рухаються, дистанція може враховувати чергу кроків, а порівняння X/Y/Z читають поточні координати.
- З потрібних вибирається найближчий; при рівній дистанції – менший serial. Повертається int serial або 0, а не true/false, кількість чи масив.
- UO.FindMobile не змінює FindItem/FindCount/GetFoundItems, не застосовує Ignore та UO.FindVertical, не перевіряє видимість, прохідність або лінію огляду. Він не виконує переміщення, вибір target чи завантаження віддалених об’єктів.
- Числові радіуси/Z/напрями, слова monster, northeast, northwest, southeast, southwest не є фільтрами. Невідоме слово викликає помилку під час перевірки кандидата; якщо кандидатів немає, ця ділянка може не виконатися. Для діагональної області об'єднуйте north east тощо; для числової перевірки використовуйте властивості знайдених об'єктів або UO.GetMobiles().

<a name="uo-findmobile-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-findmobile-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.FindMobile("all", "all", "above");
UO.Print("FindMobile: " + Convert.ToString(result));
```

<a name="uo-findmobile-1-пошук-та-перевірка-результату--прямий-скрипт"></a>
#### 1. Пошук та перевірка результату – прямий скрипт

**Параметри та порядок виконання:**

- Передано all, all, above: Висота об'єкта строго більша за Z персонажа. Рівна Z не підходить.
- 0 обробляється до читання властивостей. Print показує ID, ім'я та висоти; ніяка ігрова дія не запускається.

```csharp
var found = UO.FindMobile("all", "all", "above");
if (Truth(found == 0))
{
    UO.Print("No matching mobile");
    return null;
}
UO.Print("ID: " + Convert.ToString(found) + " | Name: " + UO.GetName(found));
UO.Print("Z: " + Convert.ToString(UO.GetZ(found)) + " | Self Z: " + Convert.ToString(UO.GetZ("self")));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findmobile-2-поєднання-умов-з-тимчасовим-радіусом--функція-сценарію"></a>
#### 2. Поєднання умов з тимчасовим радіусом – функція сценарію

**Параметри та порядок виконання:**

- 18 - зовнішня межа; alive, near, all, all, mob задає спільні умови. near залишається діапазоном до 4, medium - 5..9, far - від ?10?.
- Finally повертає колишній радіус при звичайному завершенні або помилці, що обробляється. Скрипт не розширює завантаження світу.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindDistance();
    try
    {
        UO.FindDistance(18);
        var found = UO.FindMobile("alive", "near", "all", "all", "mob");
        if (Truth(found != 0))
        {
            UO.Print("Match: " + Convert.ToString(found));
            UO.Print("Distance: " + Convert.ToString(UO.GetDistance(found)));
        }
        else
        {
            UO.Print("No match in the loaded area");
        }
    }
    finally
    {
        UO.FindDistance(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findmobile-3-повна-функція-для-композитного-фільтра---клас-сценарію"></a>
#### 3. Повна функція для композитного фільтра - клас сценарію

**Параметри та порядок виконання:**

- У Helper передається рядок "north east". Це кілька умов одного запиту, а чи не послідовний пошук різних цілей.
- FindAndDescribe оголошена повністю. Вона повертає ID/0, не змінюючи target чи персонажа.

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
        var id = FindAndDescribe("north east");
        UO.Print("Returned ID: " + Convert.ToString(id));
        return null;
    }

    dynamic FindAndDescribe(dynamic filters)
    {
        var id = UO.FindMobile(filters);
        if (Truth(id == 0))
        {
            UO.Print("Nothing matched: " + filters);
            return 0;
        }

        UO.Print(UO.GetName(id) + " | " + Convert.ToString(id));
        return id;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-findmobile-4-знайти-істоту-та-окремо-перевірити-точну-дистанцію--прямий-скрипт"></a>
#### 4. Знайти істоту та окремо перевірити точну дистанцію — прямий скрипт

**Параметри та порядок виконання:**

- alive/all/all/all/mob — п'ять позицій, що підтримуються. Дистанція 2 перевіряється після отримання найближчого результату.
- Такий скрипт не перевіряє шлях до істоти й не починає рух.

```csharp
var found = UO.FindMobile("alive", "all", "all", "all", "mob");
if (Truth(found == 0))
{
    UO.Print("No loaded creature");
    return null;
}
if (Truth(UO.GetDistance(found) <= 2))
{
    UO.Print("Creature within two tiles: " + Convert.ToString(found));
}
else
{
    UO.Print("Nearest creature is farther away");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

---

<a name="uo-findnotoriety"></a>
## UO.FindNotoriety

[Українська](UO-Topic-search#uo-findnotoriety) · [Русский](RU-UO-Topic-search#uo-findnotoriety) · [English](EN-UO-Topic-search#uo-findnotoriety) · [Deutsch](DE-UO-Topic-search#uo-findnotoriety) · [Français](FR-UO-Topic-search#uo-findnotoriety) · [Italiano](IT-UO-Topic-search#uo-findnotoriety) · [Español](ES-UO-Topic-search#uo-findnotoriety) · [繁體中文](ZH-TW-UO-Topic-search#uo-findnotoriety) · [日本語](JA-UO-Topic-search#uo-findnotoriety) · [한국어](KO-UO-Topic-search#uo-findnotoriety)

<a name="uo-findnotoriety-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.FindNotoriety(object? arg0, object? arg1);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Шукає іншого mobile по одному body/type та дозволеної notoriety. Підходить, коли потрібний певний вид персонажа з необхідним ставленням; розширені форми дозволяють обмежити радіус, висоту та hue. Це лише вибір об'єкта, не атака.

<a name="uo-findnotoriety-параметри"></a>
### Параметри

- `type` - Один числовий graphic тіла або hex-рядок; не serial, не type одягненої речі та не масив. 0x0190 (400) - чоловік-людина, 0x0191 (401) - жінка-людина; це різні точні фільтри. Для двох body потрібні окремі дзвінки або GetMobiles з маскою. -1 або 0xFFFF - будь-яке тіло.
- `notoriety` — статус ставлення до персонажа, отриманий від сервера: 0 — невідомий, 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 — Invulnerable. Число означає один статус; "5|6" або масив чисел — будь-який із перелічених. Це не колір одягу й не клас. Від’ємне число (зазвичай -1), 0xFFFF, "any", порожній рядок або окремий порожній масив вимикають цей фільтр. Некоректний рядок без допустимих чисел не знаходить нікого. Порядок статусів не визначає пріоритет. Фільтр 5 вибирає Enemy, а не автоматично будь-якого NPC/монстра; реальні значення залежать від сервера. Кілька значень об’єднуються як OR: число 5, рядок "5|6" або плоский масив чисел/числових рядків. Можна поєднати плоский масив та окремі аргументи. Порядок значень не визначає пріоритет. Нечислові токени виключаються; повністю помилкова маска не знаходить нічого. Вкладені масиви не є числами й ігноруються як помилкові елементи; багатовимірні маски не підтримуються. Особливість числової форми з двома аргументами: лише від’ємний код вимикає фільтр, числовий 0xFFFF вважається буквальним кодом і зазвичай не знаходить нікого.
- `distance` — Горизонтальний радіус у клітинах включно: 5 допускає відстань 0..5. Відстань — max(abs(dx),abs(dy)), тому сусідня діагональ теж 1. За замовчуванням або за негативного числа береться UO.FindDistance(), а не безлімітний пошук. 0 залишає ту ж клітину X/Y. Чи не довжина маршруту; перешкоди та поверхи цим параметром не перевіряються.
- `nearest` — false/0 за замовчуванням: перший, що відповідає порядку перерахування світу, без гарантії найближчого або меншого ID. true/1: найближчий, при рівності менший serial.
- `maxZ` — максимальна abs(Z цілі - Z власного персонажа) включно, в одиницях Z світу. Це не кількість поверхів і не клітинки X/Y. maxZ=4 за Z гравця 10 допускає Z цілі 6..14; 0 вимагає однакової висоти. За замовчуванням/за від’ємного числа використовується UO.FindVertical(). На сходах однакова Z може виключити потрібну ціль. Навіть мала різниця Z не доводить доступність поверху.
- `color` — Hue самого mobile: int або числове/hex-рядок. Негативне число (-1 за умовчанням) і 0xFFFF - будь-який hue; 0 - саме hue 0, а не будь-яке значення. Чи не колір смужки notoriety і не відтінок одягу. Колір одягненої речі цей параметр не перевіряє.
- `container` — Відсутнє за промовчанням: світ. При вказівці допустимі ground/"ground"/UO.Ground(), числа 0/1, а також -1/"my" як сумісні позначення світу саме в цій команді. Явний serial контейнер або "backpack" повертає 0: всередині контейнера немає mobiles. Чи не додає пошук речей.

<a name="uo-findnotoriety-повернене-значення"></a>
### Повернене значення

int — serial обраного mobile або 0, якщо потрібного немає. Це ID, і ні graphic/type, кількість знайдених об'єктів або true/false: використовуйте if (found != 0) { ... }, не знайдено == true. Знайдений ID можна передати UO.AddObject, UO.Attack або UO.Follow, але кожна ігрова дія викликається окремо.

<a name="uo-findnotoriety-поведінка"></a>
### Поведінка

- Пошук читає тільки мобільні, вже завантажені клієнтом; знищені записи та Ignore виключені. Сам виклик не відкриває target, не атакує, не йде до мети і не просить сервера віддалені об'єкти.
- Відстань - геометрична max (abs (dx), abs (dy)), не довжина маршруту. Близькість не гарантує відсутність стіни чи доступність іншого поверху. Стан може змінитися після повернення.
- Життя, скритність та лінія огляду автоматично не перевіряються. Якщо вони важливі, використовуйте GetMobiles з aliveOnly/visibleOnly або свої перевірки. Наявність сервера статусу Enemy не робить будь-якого NPC відповідним.
- Від 2 до 7 аргументів. Для передачі maxZ потрібно вказати попередні distance та nearest. Для кількох notoriety в цій команді використовуйте одну маску "5"|6" або плоский масив у другому аргументі; Третій аргумент - distance, не другий статус.
- Важлива відмінність форм: два аргументи з ЧИСЛОВОЮ notoriety викликають bridge.FindNotoriety, скидають старі FindItem/FindCount/GetFoundItems і записують всі збіги. Два аргументи зі РЯДКОЮ/МАСИВОМ, а також будь-які форми з 3..7 аргументами повертають тільки ID, зберігаючи колишні поля Find*. Не читайте FindCount як результат розширеного запиту.
- Усі форми виключають self та Ignore, використовують межу Z; фільтри живий/бачимо та лінія огляду відсутні. Відсутність збігів повертає 0. Нечитаний type/distance/maxZ/color викликає помилку перетворення.

<a name="uo-findnotoriety-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-findnotoriety-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.FindNotoriety(0x0190, 5);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findnotoriety-1-порахувати-чоловіків-та-жінок-з-репутацією-enemy---прямий-скрипт"></a>
#### 1. Порахувати чоловіків та жінок з репутацією Enemy - прямий скрипт

**Параметри та порядок виконання:**

- 0x0190 (400) - чоловіче людське тіло, 0x0191 (401) - жіноче. 5 - Enemy. Кожен виклик приймає один body; рядок 0x0190|0x0191 у цій позиції не підтримується. Використовуються поточні FindDistance/FindVertical.
- Після другого виклику FindItem/FindCount/GetFoundItems відносяться лише до жіночих тел; перше кількість збережено в menCount. Повернені man/woman - перший serial або 0, не кількість. NPC з такими тілами теж можуть потрапити до результату; привиди та інші раси у ці два body не входять.

```csharp
var man = UO.FindNotoriety(0x0190, 5);
var menCount = UO.FindCount();
var woman = UO.FindNotoriety(0x0191, 5);
var womenCount = UO.FindCount();
UO.Print("Male humans: " + Convert.ToString(menCount));
UO.Print("Female humans: " + Convert.ToString(womenCount));
UO.Print("Total humans: " + Convert.ToString(menCount + womenCount));
```

<a name="uo-findnotoriety-2-найближчий-із-двох-статусів-з-обмеженням-висоти--функція-сценарію"></a>
#### 2. Найближчий із двох статусів з обмеженням висоти — функція сценарію

**Параметри та порядок виконання:**

- -1 у першому параметрі - будь-яке тіло; -1 у шостому - будь-який hue. ground - світ. FindCount після цієї форми не оновлено; використовуйте found.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindNotoriety(-1, "5|6", 12, true, 4, -1, "ground");
    if (Truth(found != 0))
    {
        UO.AddObject("near_enemy", found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findnotoriety-3-масив-статусів-у-другому-параметрі--клас-сценарію"></a>
#### 3. Масив статусів у другому параметрі – клас сценарію

**Параметри та порядок виконання:**

- Масив містить два коди. Відсутні хвостові аргументи означають поточний радіус/Z, nearest=false та будь-який hue. Це не запис UO.FindNotoriety(type,5,6): там 6 було б радіусом.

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
        dynamic[] allowed = new dynamic[checked((int)(1) + 1)];
        allowed[0] = 5;
        allowed[1] = 6;
        var found = UO.FindNotoriety(0x0191, allowed);
        if (Truth(found != 0))
        {
            UO.AddObject("allowed_mobile", found);
            UO.Print("Selected ID: " + Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findquantity"></a>
## UO.FindQuantity

[Українська](UO-Topic-search#uo-findquantity) · [Русский](RU-UO-Topic-search#uo-findquantity) · [English](EN-UO-Topic-search#uo-findquantity) · [Deutsch](DE-UO-Topic-search#uo-findquantity) · [Français](FR-UO-Topic-search#uo-findquantity) · [Italiano](IT-UO-Topic-search#uo-findquantity) · [Español](ES-UO-Topic-search#uo-findquantity) · [繁體中文](ZH-TW-UO-Topic-search#uo-findquantity) · [日本語](JA-UO-Topic-search#uo-findquantity) · [한국어](KO-UO-Topic-search#uo-findquantity)

<a name="uo-findquantity-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.FindQuantity();
```

Читає поточну кількість у першому результаті пошуку.

<a name="uo-findquantity-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-findquantity-повернене-значення"></a>
### Повернене значення

int — поточний Amount предмета з serial FindItem, 1 для існуючого персонажа, 0 для відсутнього/віддаленого об'єкта. Інші знайдені стоси не підсумовуються. На відміну від FindFullQuantity, кількість читається з поточного об'єкта під час виклику.

<a name="uo-findquantity-поведінка"></a>
### Поведінка

- Дані належать до останнього звичайного пошуку цього скрипта. FindType з 1–5 аргументами, FindTypeEx, Count/CountEx/CountGround замінюють результати. Розширені фільтровані команди персонажів не повинні змінювати цей знімок.
- Новий пошук без збігів обнуляє FindItem, FindCount та FindFullQuantity та очищує GetFoundItems. Читання результату саме собою новий пошук не запускає.

<a name="uo-findquantity-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-findquantity-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.FindQuantity();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findquantity-1-виміряти-результат-пошуку-золота--прямий-скрипт"></a>
#### 1. Виміряти результат пошуку золота – прямий скрипт

**Параметри та порядок виконання:**

- type=0x0EED - золото; color=-1 - будь-який hue; backpack — лише прямий вміст рюкзака у цій формі FindType.
- int — поточний Amount предмета з serial FindItem, 1 для існуючого персонажа, 0 для відсутнього/віддаленого об'єкта. Інші знайдені стоси не підсумовуються. На відміну від FindFullQuantity, кількість читається з поточного об'єкта під час виклику.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindQuantity();
UO.Print(Convert.ToString(value));
```

<a name="uo-findquantity-2-порівняти-предмети-та-одиниці---функція-сценарію"></a>
#### 2. Порівняти предмети та одиниці - функція сценарію

**Параметри та порядок виконання:**

- Усі чотири читання відносяться до одного пошуку, доки між ними не викликано іншого пошуку.
- Наприклад, дві стопки по 50: Items = 2, First stack = 50, All units = 100; First ID містить унікальний ID однієї стопки.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findquantity-3-зберегти-результат-до-наступного-пошуку--клас-сценарію"></a>
#### 3. Зберегти результат до наступного пошуку – клас сценарію

**Параметри та порядок виконання:**

- Перший type - золото, другий 0x0F7A - окремий тип реагенту. Нова команда змінює спільний знімок.
- saved залишається числом із першого пошуку. Друге читання відноситься до реагента навіть за відсутності збігів.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindQuantity();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindQuantity()));
        return null;
    }
}
```

---

<a name="uo-findtype"></a>
## UO.FindType

[Українська](UO-Topic-search#uo-findtype) · [Русский](RU-UO-Topic-search#uo-findtype) · [English](EN-UO-Topic-search#uo-findtype) · [Deutsch](DE-UO-Topic-search#uo-findtype) · [Français](FR-UO-Topic-search#uo-findtype) · [Italiano](IT-UO-Topic-search#uo-findtype) · [Español](ES-UO-Topic-search#uo-findtype) · [繁體中文](ZH-TW-UO-Topic-search#uo-findtype) · [日本語](JA-UO-Topic-search#uo-findtype) · [한국어](KO-UO-Topic-search#uo-findtype)

<a name="uo-findtype-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.FindType(object? arg0);
string UO.FindType(object? arg0, object? arg1);
string UO.FindType(object? arg0, object? arg1, object? arg2);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
```

Шукає серед уже завантажених клієнтом предметів та персонажів. Можна шукати за типом, кольором, контейнером, відстанню та додатковими фільтрами. Результат - hex-рядок serial вибраного об'єкта; порожній рядок означає відсутність збігу. Команда сама не відкриває контейнери, не підбирає предмет та не атакує знайдену мету.

<a name="uo-findtype-параметри"></a>
### Параметри

- `type` - Один graphic предмета або body персонажа: ціле число або числове рядок. 0x0EED - золото; 0x0190 (400) - чоловік-людина; 0x0191 (401) - жінка-людина. Один type 0x0190 не включає 0x0191. Для списку персонажів обох статей використовуйте GetMobiles з body="0x0190|0x0191"; маска в цей одиночний аргумент FindType не передається. Негативне значення або 0xFFFF знімає фільтр типу.
- `color` - Hue/колір: ціле число або числове рядок. -1 або 0xFFFF означає будь-який колір; 0 - конкретно hue 0. Особливість двоаргументної форми: рядки "ground", "backpack", "my" на другій позиції вибирають область пошуку замість кольору. "my" включає обхід завантажених підконтейнерів.
- `container` - Область пошуку: "ground" - світ, "backpack" - верхній рівень свого рюкзака, "my" - рюкзак із завантаженими підконтейнерами в короткій формі; також можна передати serial контейнера або збережене ім'я об'єкта. Контейнери не відкриваються автоматично. Розширені форми 7–14 аргументів перебирають прямий вміст заданого контейнера та не мають прапора recursive.
- `range` — Четвертий аргумент чотирихаргументної форми: відстань у клітинах. Негативне значення використовує загальне налаштування FindDistance; 0 залишає тільки збіги на тій самій клітині. У предмета в контейнері враховується положення контейнера у світі.
- `distance` — Відстань у клітинах на позиції 4 у формах від п'яти аргументів. -1 використовує FindDistance; число 0 і вище ставить явну межу. Це радіус пошуку, а чи не довжина прокладеного маршруту.
- `recursive` — ТІЛЬКИ п'ятий аргумент форми з п'яти аргументів: 1/true — шукати також у завантажених підконтейнерах, 0/false — лише верхній рівень. Це не notoriety. Перехід до форми із шести аргументів змінює сенс позиції 5.
- `notoriety` — Позиція 5 у формах із 6–14 аргументами. Репутація персонажа: 0 unknown, 1 innocent, 2 ally, 3 attackable, 4 criminal, 5 enemy, 6 murderer, 7 invulnerable. Можна передати число, рядок "3|6" або масив чисел. -1, 0xFFFF або "any" вимикає фільтр. За активного фільтра предмети виключаються, оскільки не мають notoriety.
- `nearest` — Позиція 6: 1/true — вибирати найближчого відповідного персонажа, а в розширеній формі 7–14 — найближчого кандидата будь-якого дозволеного виду; при рівній дистанції використовується serial. 0/false зберігає порядок перебору. У вигляді шести аргументів під час переходу до пошуку предметів використовується звичайний порядок пошуку предметів.
- `maxZ` — Позиція 7: максимальна абсолютна різниця висоти Z із власним персонажем. 0 - та ж висота; - 1 бере FindVertical. Для предметів усередині контейнера перевіряється висота контейнера. Це не номер поверху.
- `mobileOnly` — Позиція 8: 1/true — залишити лише персонажів та мобів; 0/false - дозволити також предмети. Якщо аргументу немає, false.
- `itemOnly` — Позиція 9: 1/true — залишити лише предмети; 0/false - дозволити також персонажів. Якщо відсутня, false. Одночасні mobileOnly=true та itemOnly=true дають порожній результат.
- `includeIgnored` — Позиція 10: 1/true — дозволити об'єкти з IgnoreList; 0/false - виключити їх. За замовчуванням false. Сам IgnoreList команда не змінює.
- `includeSelf` — Позиція 11: 1/true — дозволити власного персонажа серед кандидатів mobile; 0/false - виключити. За замовчуванням false. На предмети не впливає.
- `aliveOnly` — Позиція 12: 1/true — виключити мертвих персонажів; 0/false — дозволити обидва стани. За замовчуванням false. Цей фільтр не перевіряє здоров'я предметів.
- `visibleOnly` — Позиція 13: 1/true — вимагати позитивну перевірку IsVisible; 0/false - не застосовувати її. За замовчуванням false. Команда все одно працює лише з об'єктами, відомими клієнту.
- `nameMask` — Позиція 14: текстова частина імені без урахування регістру. Рядок "orc|troll" дозволяє будь-який з двох збігів; роздільниками також можуть бути кома і крапка з комою. Порожній рядок "any" або "-1" знімає фільтр. Це пошук підрядка, а не регулярний вираз і не маска з *. Якщо аргумент відсутній, фільтр вимкнено.

<a name="uo-findtype-повернене-значення"></a>
### Повернене значення

string: наприклад, "0x40001234". Якщо нічого не знайдено - "". Перевіряйте результат порівняння з порожнім рядком. Не плутайте його з кількістю знайдених об'єктів або з кроками до них.

<a name="uo-findtype-поведінка"></a>
### Поведінка

- Існують форми з 1–14 аргументами, але це не одна довга сигнатура з параметрами, що довільно пропускаються. Виберіть точний рядок синтаксису; аргументи передаються позиційно.
- Форми 1–5 використовують звичайний пошук та оновлюють FindItem / FindCount / список результатів. Для форм 6–14 використовуйте безпосередньо повернутий рядок: фільтрація персонажів виконується окремим шляхом і не обіцяє оновлення цих загальних значень.
- У коротких форм за замовчуванням пошук у світі, будь-який колір, відстань FindDistance, без рекурсії. Рядок "my" - спеціальна скорочена форма для рюкзака з підконтейнерами.
- Форма із шести аргументів спочатку шукає відповідного персонажа; за відсутності фільтра notoriety та відповідного персонажа можливий пошук предметів. Форми 7–14 об'єднують дозволених кандидатів та застосовують додаткові фільтри.
- Зміна кількості аргументів з п'яти на шість особливо важлива: recursive замінюється на notoriety, а nearest стає шостим аргументом. Значення 1 на позиції 5 тоді означає innocent, а не рекурсивний обхід.

<a name="uo-findtype-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-findtype-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.FindType(0x0EED, -1, "backpack");
UO.Print("FindType: " + Convert.ToString(result));
```

<a name="uo-findtype-1-знайти-золото-у-верхньому-рівні-рюкзака-та-обробити-відсутність-результату--прямий-скрипт"></a>
#### 1. Знайти золото у верхньому рівні рюкзака та обробити відсутність результату — прямий скрипт

**Параметри та порядок виконання:**

- 1: type=0x0EED - шукаємо золото.
- 2: color=-1 - будь-який hue.
- 3: container="backpack" - тільки прямий вміст свого рюкзака.
- gold отримує рядок serial. Перевірка "gold="" відокремлює відсутність предмета від знайденого об'єкта. Info(gold) виводить інформацію; золото не переміщується.

```csharp
var gold = UO.FindType(0x0EED, -1, "backpack");
if (Truth(gold == ""))
{
    UO.Print("Gold was not found in the loaded backpack");
}
else
{
    UO.Print("Gold serial: " + gold);
    UO.Info(gold);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findtype-2-рекурсивно-шукати-предмет-у-завантажених-сумках-рюкзака--функція-сценарію"></a>
#### 2. Рекурсивно шукати предмет у завантажених сумках рюкзака – функція сценарію

**Параметри та порядок виконання:**

- 1: wantedType містить graphic 0x0EED.
- 2: -1 знімає колірний фільтр.
- 3: "backpack" вибирає кореневий контейнер.
- 4: -1 використовує поточний FindDistance.
- 5: recursive=1 включає обхід підконтейнерів; це п'ятиаргументна форма. Вміст закритої сумки, який сервер ще не надіслав, не завантажується.
- AddObject зберігає знайдений serial під ім'ям found_gold лише після перевірки результату.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var wantedType = 0x0EED;
    var recursive = 1;
    var found = UO.FindType(wantedType, -1, "backpack", -1, recursive);
    if (Truth(found != ""))
    {
        UO.AddObject("found_gold", found);
        UO.Print("Saved object: " + found);
    }
    else
    {
        UO.Print("No matching item in loaded containers");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findtype-3-знайти-найближчого-персонажа-з-однією-з-двох-репутацій--клас-сценарію"></a>
#### 3. Знайти найближчого персонажа з однією з двох репутацій – клас сценарію

**Параметри та порядок виконання:**

- 1: body=-1 дозволяє будь-який body.
- 2: color=-1 дозволяє будь-який колір.
- 3: "ground" означає завантажені світові об'єкти.
- 4: radius=10 обмежує відстань десятьма клітинами.
- 5: reputation="3|6" - attackable або murderer. Це notoriety, не recursive.
- 6: nearest=1 просить обрати найближчого. Фільтр репутації виключає предмети. Приклад лише показує інформацію та не атакує мету.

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
        var body = -1;
        var radius = 10;
        var reputation = "3|6";
        var nearest = 1;
        var found = UO.FindType(body, -1, "ground", radius, reputation, nearest);
        if (Truth(found != ""))
        {
            UO.Print("Matching mobile: " + found);
            UO.Info(found);
        }
        else
        {
            UO.Print("No matching mobile within the radius");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-findtype-4-усі-чотирнадцять-параметрів-живий-видимий-моб-з-відповідним-імям--прямий-скрипт"></a>
#### 4. Усі чотирнадцять параметрів: живий видимий моб з відповідним ім'ям – прямий скрипт

**Параметри та порядок виконання:**

- 1 body=-1 та 2 hue=-1 не обмежують тип і колір.
- 3 scope="ground" - пошук у світі; 4 radius = 5 - не далі п'яти клітин.
- 5 reputation=-1 дозволяє будь-яку notoriety; 6 nearest=1 вибирає найближчого.
- 7 maxZ=16 допускає абсолютну різницю висоти до 16 одиниць.
- 8 mobileOnly=1 виключає предмети; 9 itemOnly=0 не забороняє мобів.
- 10 includeIgnored=0 зберігає дію IgnoreList.
- 11 includeSelf=0 виключає свого персонажа.
- 12 aliveOnly=1 та 13 visibleOnly=1 залишають живих видимих ​​кандидатів.
- 14 names="orc|troll" вимагає підрядку orc або troll у вже відомому клієнту імені. Усі фільтри повинні виконуватись одночасно.

```csharp
var body = -1;
var hue = -1;
var scope = "ground";
var radius = 5;
var reputation = -1;
var nearest = 1;
var maxZ = 16;
var mobileOnly = 1;
var itemOnly = 0;
var includeIgnored = 0;
var includeSelf = 0;
var aliveOnly = 1;
var visibleOnly = 1;
var names = "orc|troll";
var found = UO.FindType(body, hue, scope, radius, reputation, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly, visibleOnly, names);
if (Truth(found == ""))
{
    UO.Print("No loaded mobile satisfies every filter");
}
else
{
    UO.Print("Selected serial: " + found);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findtype-5-скорочена-форма-пошуку-в-рюкзаку--функція-сценарію"></a>
#### 5. Скорочена форма пошуку в рюкзаку – функція сценарію

**Параметри та порядок виконання:**

- 1 wantedType=0x0EED — золото.
- 2 "my" — спеціальний рядок двоаргументної форми: вибирає рюкзак, включає рекурсію та будь-який колір. Тут другий аргумент не є hue.
- Для верхнього рівня замість "my" передайте "backpack"; для світу - "ground". Число на другій позиції, навпаки, буде кольоровим фільтром.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var wantedType = 0x0EED;
    var found = UO.FindType(wantedType, "my");
    if (Truth(found != ""))
    {
        UO.Print("Found in backpack or a loaded subcontainer: " + found);
    }
    else
    {
        UO.Print("Nothing found");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

---

<a name="uo-findtypeex"></a>
## UO.FindTypeEx

[Українська](UO-Topic-search#uo-findtypeex) · [Русский](RU-UO-Topic-search#uo-findtypeex) · [English](EN-UO-Topic-search#uo-findtypeex) · [Deutsch](DE-UO-Topic-search#uo-findtypeex) · [Français](FR-UO-Topic-search#uo-findtypeex) · [Italiano](IT-UO-Topic-search#uo-findtypeex) · [Español](ES-UO-Topic-search#uo-findtypeex) · [繁體中文](ZH-TW-UO-Topic-search#uo-findtypeex) · [日本語](JA-UO-Topic-search#uo-findtypeex) · [한국어](KO-UO-Topic-search#uo-findtypeex)

<a name="uo-findtypeex-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.FindTypeEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

Шукає одну графіку і колір у контейнері або землі і повертає один знайдений ID.

<a name="uo-findtypeex-параметри"></a>
### Параметри

- `ObjType` - Graphic/body, не serial предмета. 0..65534 - конкретна графіка; -1 або 0xFFFF - будь-яка. Інші негативні int у цьому клієнті також знімають фільтр.
- `Color` - Hue, не кількість предметів. 0 - незабарвлений предмет; -1 або 0xFFFF - будь-який hue. Інші негативні int теж знімають кольоровий фільтр.
- `Container` - Земля: ?UO.Ground()?, ?0?, -?1?, ?0xFFFFFFFF? або рядок ground. Рюкзак: рядок backpack або його serial. Приймаються десятковий/hex serial та ім'я AddObject. my вибирає весь інвентар свого персонажа, включаючи екіпірування та вкладені сумки. Невідоме ім'я спричиняє помилку скрипта. Перевіряйте отриманий serial: явний 0 вибирає землю. Імена ground/backpack зрозуміліші числових позначень, які різняться між сімействами команд.
- `InSub` — Обов'язковий true/false (1/0). false - прямий вміст конкретного контейнера; true — також завантажені вкладені сумки. Для землі рекурсія нічого не змінює. my вже вибирає весь інвентар, що належить персонажу.

<a name="uo-findtypeex-повернене-значення"></a>
### Повернене значення

int: serial першого збігу в локальному порядку обходу; 0, якщо збігів немає. Не graphic, кількість, масив або bool. Перевіряйте result = 0, а не result == true або result == 1. Стоп вважається одним об'єктом; Mobile – одним об'єктом та однією одиницею. Порядок не означає близькості та не гарантований між пошуками.

<a name="uo-findtypeex-поведінка"></a>
### Поведінка

- Потрібні всі чотири позиційні аргументи. Необов'язкових аргументів немає.
- Земля використовує FindDistance та FindVertical цього скрипту, виключає self і включає відповідні Item та Mobile. Пошук у конкретному контейнері ці межі відстані/висоти не застосовує. В обох випадках виключаються Ignore та знищені об'єкти.
- До обходу очищаються FindItem, FindCount, FindFullQuantity і GetFoundItems. Потім вони належать до цього пошуку; порожній пошук залишає нулі та порожній масив. FindFullQuantity підсумовує max(1, Amount) предметів та по 1 для Mobile. FindQuantity читає поточну кількість FindItem. Збережіть GetFoundItems, якщо після пошуку ще потрібний список.
- Bridge один раз обходить завантажені предмети, потім Mobile, якщо вибрано землю. Повинні збігатися тип, колір і хоча б один контейнер. Один об'єкт враховується один раз, навіть якщо він відповідає кільком умовам. Повторного повного обходу світу кожної комбінації немає.
- Читаються лише дані, отримані клієнтом. Контейнери не відкриваються, клітини картки не завантажуються, перенесення немає. Порожній результат не доводить порожнечу скрині на сервері. Якщо потрібний активний зв'язок, перевіряйте Connected: сам пошук читає локальний стан.
- Тут зберігається перший локальний збіг; невідоме ім'я не перемикає пошук на рюкзак. Ground також приймає 0; свій FindDistance за замовчуванням 18, максимум 255. Це особливості даного клієнта.

<a name="uo-findtypeex-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-findtypeex-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.FindTypeEx(0x0EED, -1, "backpack", false);
UO.Print("FindTypeEx: " + Convert.ToString(result));
```

<a name="uo-findtypeex-1-прямий-вміст-рюкзака---прямий-скрипт"></a>
#### 1. Прямий вміст рюкзака - прямий скрипт

**Параметри та порядок виконання:**

- 0x0EED - золото, - 1 - будь-який hue; backpack/false виключає вкладені сумки. Три рядки виводять перший ID у hex без 0x, кількість об'єктів та суму одиниць. Дві стоси по 20 і 50: об'єктів 2, одиниць 70.

```csharp
var item = UO.FindTypeEx(0x0EED, -1, "backpack", false);
UO.Print(Hex(item));
UO.Print(Convert.ToString(UO.FindCount()));
UO.Print(Convert.ToString(UO.FindFullQuantity()));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findtypeex-2-повна-функція-тимчасового-пошуку-землі--функція-сценарію"></a>
#### 2. Повна функція тимчасового пошуку землі — функція сценарію

**Параметри та порядок виконання:**

- radius = 5 і height = 10 діють всередині FindGoldNearSelf. Finally відновлює обидві межі навіть у return або помилці. Функція повертає serial золота чи 0; Main перевіряє != 0 перед виведенням.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = FindGoldNearSelf(5, 10);
    if (Truth(item != 0))
    {
        UO.Print(Hex(item));
    }
    else
    {
        UO.Print("Empty");
    }

    return null;
}

dynamic FindGoldNearSelf(dynamic radius, dynamic height)
{
    var oldDistance = UO.FindDistance();
    var oldVertical = UO.FindVertical();
    try
    {
        UO.FindDistance(radius);
        UO.FindVertical(height);
        return UO.FindTypeEx(0x0EED, -1, UO.Ground(), false);
    }
    finally
    {
        UO.FindDistance(oldDistance);
        UO.FindVertical(oldVertical);
    }
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findtypeex-3-імя-контейнера-та-вкладені-сумки--клас-сценарію"></a>
#### 3. Ім'я контейнера та вкладені сумки – клас сценарію.

**Параметри та порядок виконання:**

- GetSerial дозволяє backpack; перевірка на нуль не дозволяє випадково вибрати землю. AddObject зберігає ID як search_bag. true включає вкладені сумки. GetFoundItems зберігає окремий масив; IsObjectExists повторно перевіряє кожен ID.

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
        var bag = UO.GetSerial("backpack");
        if (Truth(bag != "0x00000000"))
        {
            UO.AddObject("search_bag", bag);
            UO.FindTypeEx(0x0EED, -1, "search_bag", true);
            var items = UO.GetFoundItems();
            foreach (var item in items)
            {
                if (Truth(UO.IsObjectExists(item)))
                {
                    UO.Print(Hex(item));
                }
            }
        }

        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findtypesarrayex"></a>
## UO.FindTypesArrayEx

[Українська](UO-Topic-search#uo-findtypesarrayex) · [Русский](RU-UO-Topic-search#uo-findtypesarrayex) · [English](EN-UO-Topic-search#uo-findtypesarrayex) · [Deutsch](DE-UO-Topic-search#uo-findtypesarrayex) · [Français](FR-UO-Topic-search#uo-findtypesarrayex) · [Italiano](IT-UO-Topic-search#uo-findtypesarrayex) · [Español](ES-UO-Topic-search#uo-findtypesarrayex) · [繁體中文](ZH-TW-UO-Topic-search#uo-findtypesarrayex) · [日本語](JA-UO-Topic-search#uo-findtypesarrayex) · [한국어](KO-UO-Topic-search#uo-findtypesarrayex)

<a name="uo-findtypesarrayex-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.FindTypesArrayEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

За один обхід шукає різні графіки, кольори та контейнери та повертає один знайдений ID. Повний список читається через GetFoundItems.

<a name="uo-findtypesarrayex-параметри"></a>
### Параметри

- `ObjTypes` - Graphic/body, не serial предмета. 0..65534 - конкретна графіка; -1 або 0xFFFF - будь-яка. Інші негативні int у цьому клієнті також знімають фільтр.
- `Colors` - Hue, не кількість предметів. 0 - незабарвлений предмет; -1 або 0xFFFF - будь-який hue. Інші негативні int теж знімають кольоровий фільтр.
- `Containers` - Земля: ?UO.Ground()?, ?0?, -?1?, ?0xFFFFFFFF? або рядок ground. Рюкзак: рядок backpack або його serial. Приймаються десятковий/hex serial та ім'я AddObject. my вибирає весь інвентар свого персонажа, включаючи екіпірування та вкладені сумки. Невідоме ім'я спричиняє помилку скрипта. Перевіряйте отриманий serial: явний 0 вибирає землю. Імена ground/backpack зрозуміліші числових позначень, які різняться між сімействами команд.
- `InSub` — Обов'язковий true/false (1/0). false - прямий вміст конкретного контейнера; true — також завантажені вкладені сумки. Для землі рекурсія нічого не змінює. my вже вибирає весь інвентар, що належить персонажу.

<a name="uo-findtypesarrayex-повернене-значення"></a>
### Повернене значення

int: serial першого збігу в локальному порядку обходу; 0, якщо збігів немає. Не graphic, кількість, масив або bool. Перевіряйте result = 0, а не result == true або result == 1. Стоп вважається одним об'єктом; Mobile – одним об'єктом та однією одиницею. Порядок не означає близькості та не гарантований між пошуками.

<a name="uo-findtypesarrayex-поведінка"></a>
### Поведінка

- Передається Array; окреме значення також приймається як масив з одного елемента. оголошення змінної values[1] створює індекси 0 та 1: заповніть кожен. Типи та кольори – незалежні варіанти, а не пари за індексом. Маска «будь-який» у будь-якій позиції або порожній масив типів/квітів знімають цей фільтр. Порожній масив контейнерів вибирає інструмент персонажа. Повтори та перетину контейнерів не дублюють ID.
- Потрібні всі чотири позиційні аргументи. Необов'язкових аргументів немає.
- Земля використовує FindDistance та FindVertical цього скрипту, виключає self і включає відповідні Item та Mobile. Пошук у конкретному контейнері ці межі відстані/висоти не застосовує. В обох випадках виключаються Ignore та знищені об'єкти.
- До обходу очищаються FindItem, FindCount, FindFullQuantity і GetFoundItems. Потім вони належать до цього пошуку; порожній пошук залишає нулі та порожній масив. FindFullQuantity підсумовує max(1, Amount) предметів та по 1 для Mobile. FindQuantity читає поточну кількість FindItem. Збережіть GetFoundItems, якщо після пошуку ще потрібний список.
- Bridge один раз обходить завантажені предмети, потім Mobile, якщо вибрано землю. Повинні збігатися тип, колір і хоча б один контейнер. Один об'єкт враховується один раз, навіть якщо він відповідає кільком умовам. Повторного повного обходу світу кожної комбінації немає.
- Читаються лише дані, отримані клієнтом. Контейнери не відкриваються, клітини картки не завантажуються, перенесення немає. Порожній результат не доводить порожнечу скрині на сервері. Якщо потрібний активний зв'язок, перевіряйте Connected: сам пошук читає локальний стан.
- Тут зберігається перший локальний збіг; невідоме ім'я не перемикає пошук на рюкзак. Ground також приймає 0; свій FindDistance за замовчуванням 18, максимум 255. Це особливості даного клієнта.

<a name="uo-findtypesarrayex-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-findtypesarrayex-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.FindTypesArrayEx(new[] { 0x0EED }, new[] { -1 }, new[] { "backpack" }, false);
UO.Print("FindTypesArrayEx: " + Convert.ToString(result));
```

<a name="uo-findtypesarrayex-1-дві-графіки-на-землі--прямий-скрипт"></a>
#### 1. Дві графіки на землі – прямий скрипт

**Параметри та порядок виконання:**

- types містить золото 0x0EED і чорні перли 0x0F7A; один color=-1 - будь-який hue, один Ground - земля. false на землі нічого не змінює. Діють поточні межі пошуку. Виводяться ID, кількість об'єктів та сума одиниць.

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0EED;
types[1] = 0x0F7A;
dynamic[] colors = new dynamic[checked((int)(0) + 1)];
colors[0] = -1;
dynamic[] containers = new dynamic[checked((int)(0) + 1)];
containers[0] = UO.Ground();
var first = UO.FindTypesArrayEx(types, colors, containers, false);
UO.Print(Hex(first));
UO.Print(Convert.ToString(UO.FindCount()));
UO.Print(Convert.ToString(UO.FindFullQuantity()));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findtypesarrayex-2-золото-в-рюкзаку-та-на-землі---функція-сценарію"></a>
#### 2. Золото в рюкзаку та на землі - функція сценарію

**Параметри та порядок виконання:**

- types - лише золото; colors - будь-який hue. Containers - backpack та земля; true включає вкладені сумки. Виводяться об'єкти/стопки та одиниці з обох областей, кожен об'єкт враховується один раз.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] types = new dynamic[checked((int)(0) + 1)];
    types[0] = 0x0EED;
    dynamic[] colors = new dynamic[checked((int)(0) + 1)];
    colors[0] = -1;
    dynamic[] containers = new dynamic[checked((int)(1) + 1)];
    containers[0] = "backpack";
    containers[1] = UO.Ground();
    UO.FindTypesArrayEx(types, colors, containers, true);
    UO.Print(Convert.ToString(UO.FindCount()));
    UO.Print(Convert.ToString(UO.FindFullQuantity()));
    return null;
}
```

<a name="uo-findtypesarrayex-3-повна-функція-зі-списком-результату--клас-сценарію"></a>
#### 3. Повна функція зі списком результату – клас сценарію

**Параметри та порядок виконання:**

- SearchTypesIn(container,firstType,secondType) повертає Array<int>, тоді як вбудована команда повертає один int ID. Цілком наведена функція заповнює масиви, шукає рекурсивно і відразу копіює GetFoundItems. Main перевіряє кожен збережений ID та виводить його.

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
        var items = SearchTypesIn("backpack", 0x0EED, 0x0F7A);
        foreach (var item in items)
        {
            if (Truth(UO.IsObjectExists(item)))
            {
                UO.Print(Hex(item));
            }
        }

        return null;
    }

    dynamic SearchTypesIn(dynamic container, dynamic firstType, dynamic secondType)
    {
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = firstType;
        types[1] = secondType;
        dynamic[] colors = new dynamic[checked((int)(0) + 1)];
        colors[0] = -1;
        dynamic[] containers = new dynamic[checked((int)(0) + 1)];
        containers[0] = container;
        UO.FindTypesArrayEx(types, colors, containers, true);
        return UO.GetFoundItems();
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findvertical"></a>
## UO.FindVertical

[Українська](UO-Topic-search#uo-findvertical) · [Русский](RU-UO-Topic-search#uo-findvertical) · [English](EN-UO-Topic-search#uo-findvertical) · [Deutsch](DE-UO-Topic-search#uo-findvertical) · [Français](FR-UO-Topic-search#uo-findvertical) · [Italiano](IT-UO-Topic-search#uo-findvertical) · [Español](ES-UO-Topic-search#uo-findvertical) · [繁體中文](ZH-TW-UO-Topic-search#uo-findvertical) · [日本語](JA-UO-Topic-search#uo-findvertical) · [한국어](KO-UO-Topic-search#uo-findvertical)

<a name="uo-findvertical-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.FindVertical();
void UO.FindVertical(object? arg0);
```

Читає або змінює допустиму різницю висоти під час пошуку за промовчанням.

<a name="uo-findvertical-параметри"></a>
### Параметри

- `value` - Необов'язковий int. Без аргументу читання; value - встановлення. Значення обмежується діапазоном 0..120; негативне стає 0, а не безлімітом. У новому runtime: 2; відновлений стан може містити інше значення. Дробова кількість усікається до нуля; допустимі також числові рядки double/0x. Використовуйте int, щоб уникнути неявного перетворення.

<a name="uo-findvertical-повернене-значення"></a>
### Повернене значення

Без аргументів: int — поточна межа (різниця в одиницях світової Z), не знайдена ID, кількість об'єктів або bool. 0 означає нульову межу, а не невдачу. З value: void - значення немає; це не true/false і не колишнє налаштування. Після встановлення прочитайте FindVertical(), щоб дізнатися збережене значення.

<a name="uo-findvertical-поведінка"></a>
### Поведінка

- Висота: abs(object.Z - player.Z), по обидва боки, включаючи кордон. При 0 підходить лише однакова Z. Це не номер поверху та не число горизонтальних клітин.
- Налаштування зберігається в runtime поточного скрипта; Його процедури використовують одне значення. У незалежних runtime налаштування окремі. Читання та запис не запускають пошук, не очищають FindItem/FindCount/GetFoundItems, не відправляють пакет, не рухають персонажа та не завантажують дальні об'єкти.
- FindTypeEx та FindTypesArrayEx використовують ці межі при пошуку на землі, але не всередині контейнера. Залишаються фільтри type, hue, Ignore та наявність завантаженого об'єкта. FindAtCoord ігнорує обидві межі. У розширених командах явні distance/maxZ можуть замінити налаштування; -1 у таких параметрах означає взяти налаштування, на відміну від установки самого налаштування -1. FindList також фільтрує Z під час пошуку в контейнерах; зазначений виняток контейнерів на нього не поширюється.
- Перед тимчасовим пошуком збережіть значення та відновіть його у Finally. Встановлення автоматично не скасовується. Finally працює при звичайному завершенні та перехоплюваній помилці скрипту; аварійну зупинку не можна використовувати як механізм очищення.

<a name="uo-findvertical-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-findvertical-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.FindVertical();
UO.Print("FindVertical: " + Convert.ToString(result));
```

<a name="uo-findvertical-1-читання-встановлення-та-обмеження-діапазону--прямий-скрипт"></a>
#### 1. Читання, встановлення та обмеження діапазону – прямий скрипт

**Параметри та порядок виконання:**

- previous зберігає фактичне налаштування. value:=10 задає звичайну межу; 1000 показує обмеження до 120. Print читає результат окремим дзвінком без аргументу. Finally відновлює previous.

```csharp
var previous = UO.FindVertical();
try
{
    UO.FindVertical(10);
    UO.Print(Convert.ToString(UO.FindVertical()));
    UO.FindVertical(1000);
    UO.Print(Convert.ToString(UO.FindVertical()));
}
finally
{
    UO.FindVertical(previous);
}
```

<a name="uo-findvertical-2-тимчасовий-пошук-на-землі--функція-сценарію"></a>
#### 2. Тимчасовий пошук на землі – функція сценарію

**Параметри та порядок виконання:**

- previous зберігає налаштування коду, що викликає. 10 змінює тільки FindVertical; друга межа залишається незмінною. "0x0EED" - графіка золота, - "1" - будь-який "hue", Container = - "1" - світ, "false" - без рекурсії контейнерів. id - один serial; != 0 перевіряє наявність. FindCount вважає цілі об'єкти/стопки. Finally відновлює налаштування, а не перелік результатів.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindVertical();
    try
    {
        UO.FindVertical(10);
        var id = UO.FindTypeEx(0x0EED, -1, -1, false);
        if (Truth(id != 0))
        {
            UO.Print(Hex(id) + ":" + Convert.ToString(UO.FindCount()));
        }
        else
        {
            UO.Print("0");
        }
    }
    finally
    {
        UO.FindVertical(previous);
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findvertical-3-повна-функція-countgroundinrange---клас-сценарію"></a>
#### 3. Повна функція CountGroundInRange - клас сценарію

**Параметри та порядок виконання:**

- CountGroundInRange(graphic, radius, height) зберігає обидві межі, задає radius=5 і height=10, шукає graphic=0x0EED і повертає FindCount(). Стопка вважається одним об'єктом. Повна функція наведена після Main. Finally відновлює обидві межі навіть у виході через return; результат пошуку залишається доступним.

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
        var count = CountGroundInRange(0x0EED, 5, 10);
        UO.Print(Convert.ToString(count));
        return null;
    }

    dynamic CountGroundInRange(dynamic graphic, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypeEx(graphic, -1, -1, false);
            return UO.FindCount();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }
}
```

---

<a name="uo-getfindedlist"></a>
## UO.GetFindedList

[Українська](UO-Topic-search#uo-getfindedlist) · [Русский](RU-UO-Topic-search#uo-getfindedlist) · [English](EN-UO-Topic-search#uo-getfindedlist) · [Deutsch](DE-UO-Topic-search#uo-getfindedlist) · [Français](FR-UO-Topic-search#uo-getfindedlist) · [Italiano](IT-UO-Topic-search#uo-getfindedlist) · [Español](ES-UO-Topic-search#uo-getfindedlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-getfindedlist) · [日本語](JA-UO-Topic-search#uo-getfindedlist) · [한국어](KO-UO-Topic-search#uo-getfindedlist)

<a name="uo-getfindedlist-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetFindedList(object? arg0);
```

Створює копію списку ID останнього звичайного пошуку.

<a name="uo-getfindedlist-параметри"></a>
### Параметри

- `UserList` - Обов'язковий аргумент сумісності. У поточній реалізації не заповнюється та не змінюється: список повертається результатом команди. Можна передати 0. Для форми без аргументів використовуйте GetFoundItems.

<a name="uo-getfindedlist-повернене-значення"></a>
### Повернене значення

Array<int> - окремий масив serial/ID у порядку останнього пошуку. Порожній Array, якщо збігів не було. Не містить graphic, hue або Amount. Зміна поверненого масиву не редагує збережений список пошуку.

<a name="uo-getfindedlist-поведінка"></a>
### Поведінка

- Читаються дані, які вже завантажені клієнтом. Команда не відкриває контейнер, не переміщає предмети та не завантажує об'єкти з усього сервера.
- Array - масив з індексами від 0. Зберігайте його у var, перевіряйте ArrayLength перед доступом. Елементи можуть зникнути зі світу після зйомки: перед дією перевіряйте Exists(serial).
- Дані належать до останнього звичайного пошуку цього скрипта. FindType з 1–5 аргументами, FindTypeEx, Count/CountEx/CountGround замінюють результати. Розширені фільтровані команди персонажів не повинні змінювати цей знімок.
- Новий пошук без збігів обнуляє FindItem, FindCount та FindFullQuantity та очищує GetFoundItems. Читання результату саме собою новий пошук не запускає.

<a name="uo-getfindedlist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getfindedlist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.GetFindedList(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getfindedlist-1-отримати-розмір-списку--прямий-скрипт"></a>
#### 1. Отримати розмір списку – прямий скрипт

**Параметри та порядок виконання:**

- Попередньо виконаний звичайний FindType для золота в рюкзаку. UserList=0 — не вихідний параметр.
- Довжина – число записів/ID. Це не сума Amount у стопках. Порожній список дає 0.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var items = UO.GetFindedList(0);
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getfindedlist-2-обійти-всі-знайдені-id--функція-сценарію"></a>
#### 2. Обійти всі знайдені ID — функція сценарію

**Параметри та порядок виконання:**

- Попередньо виконаний звичайний FindType для золота в рюкзаку. UserList=0 — не вихідний параметр.
- items[i] - числовий serial. Hex використовується лише для виведення. Цикл не звертається за останнім індексом.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    var items = UO.GetFindedList(0);
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getfindedlist-3-перевірити-перший-запис-перед-читанням--клас-сценарію"></a>
#### 3. Перевірити перший запис перед читанням – клас сценарію

**Параметри та порядок виконання:**

- Попередньо виконаний звичайний FindType для золота в рюкзаку. UserList=0 — не вихідний параметр.
- Перевіряються дві різні речі: запис у знімку та існування об'єкту зараз. Порядок без явного сортування означає близькість.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var items = UO.GetFindedList(0);
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getfounditems"></a>
## UO.GetFoundItems

[Українська](UO-Topic-search#uo-getfounditems) · [Русский](RU-UO-Topic-search#uo-getfounditems) · [English](EN-UO-Topic-search#uo-getfounditems) · [Deutsch](DE-UO-Topic-search#uo-getfounditems) · [Français](FR-UO-Topic-search#uo-getfounditems) · [Italiano](IT-UO-Topic-search#uo-getfounditems) · [Español](ES-UO-Topic-search#uo-getfounditems) · [繁體中文](ZH-TW-UO-Topic-search#uo-getfounditems) · [日本語](JA-UO-Topic-search#uo-getfounditems) · [한국어](KO-UO-Topic-search#uo-getfounditems)

<a name="uo-getfounditems-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetFoundItems();
```

Створює копію списку ID останнього звичайного пошуку.

<a name="uo-getfounditems-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-getfounditems-повернене-значення"></a>
### Повернене значення

Array<int> - окремий масив serial/ID у порядку останнього пошуку. Порожній Array, якщо збігів не було. Не містить graphic, hue або Amount. Зміна поверненого масиву не редагує збережений список пошуку.

<a name="uo-getfounditems-поведінка"></a>
### Поведінка

- Читаються дані, які вже завантажені клієнтом. Команда не відкриває контейнер, не переміщає предмети та не завантажує об'єкти з усього сервера.
- Array - масив з індексами від 0. Зберігайте його у var, перевіряйте ArrayLength перед доступом. Елементи можуть зникнути зі світу після зйомки: перед дією перевіряйте Exists(serial).
- Дані належать до останнього звичайного пошуку цього скрипта. FindType з 1–5 аргументами, FindTypeEx, Count/CountEx/CountGround замінюють результати. Розширені фільтровані команди персонажів не повинні змінювати цей знімок.
- Новий пошук без збігів обнуляє FindItem, FindCount та FindFullQuantity та очищує GetFoundItems. Читання результату саме собою новий пошук не запускає.

<a name="uo-getfounditems-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getfounditems-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.GetFoundItems();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getfounditems-1-отримати-розмір-списку--прямий-скрипт"></a>
#### 1. Отримати розмір списку – прямий скрипт

**Параметри та порядок виконання:**

- Попередньо виконаний звичайний FindType для золота в рюкзаку. Параметрів немає.
- Довжина – число записів/ID. Це не сума Amount у стопках. Порожній список дає 0.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var items = UO.GetFoundItems();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getfounditems-2-обійти-всі-знайдені-id--функція-сценарію"></a>
#### 2. Обійти всі знайдені ID — функція сценарію

**Параметри та порядок виконання:**

- Попередньо виконаний звичайний FindType для золота в рюкзаку. Параметрів немає.
- items[i] - числовий serial. Hex використовується лише для виведення. Цикл не звертається за останнім індексом.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    var items = UO.GetFoundItems();
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getfounditems-3-перевірити-перший-запис-перед-читанням--клас-сценарію"></a>
#### 3. Перевірити перший запис перед читанням – клас сценарію

**Параметри та порядок виконання:**

- Попередньо виконаний звичайний FindType для золота в рюкзаку. Параметрів немає.
- Перевіряються дві різні речі: запис у знімку та існування об'єкту зараз. Порядок без явного сортування означає близькість.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var items = UO.GetFoundItems();
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getignorelist"></a>
## UO.GetIgnoreList

[Українська](UO-Topic-search#uo-getignorelist) · [Русский](RU-UO-Topic-search#uo-getignorelist) · [English](EN-UO-Topic-search#uo-getignorelist) · [Deutsch](DE-UO-Topic-search#uo-getignorelist) · [Français](FR-UO-Topic-search#uo-getignorelist) · [Italiano](IT-UO-Topic-search#uo-getignorelist) · [Español](ES-UO-Topic-search#uo-getignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-getignorelist) · [日本語](JA-UO-Topic-search#uo-getignorelist) · [한국어](KO-UO-Topic-search#uo-getignorelist)

<a name="uo-getignorelist-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetIgnoreList();
```

Показує конкретні ID, додані у serial-фільтр через Ignore. Допомагає перевірити, які вже оброблені предмети виключено із повторного пошуку. Іменовані правила type/hue з AddIgnoreList до цього масиву не входять.

<a name="uo-getignorelist-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-getignorelist-повернене-значення"></a>
### Повернене значення

Array<int> - serial з Ignore-списку за зростанням числового ID. Порожній Array у порожньому списку. ID можуть уже не існувати у світі; це правила пошуку, не список видимих ​​предметів.

<a name="uo-getignorelist-поведінка"></a>
### Поведінка

- Читаються дані, які вже завантажені клієнтом. Команда не відкриває контейнер, не переміщає предмети та не завантажує об'єкти з усього сервера.
- Array - масив з індексами від 0. Зберігайте його у var, перевіряйте ArrayLength перед доступом. Елементи можуть зникнути зі світу після зйомки: перед дією перевіряйте Exists(serial).
- У клієнті набір належить до загального стану скриптів профілю. Масив є копією: IgnoreOff(serial) знімає один виняток, IgnoreReset очищає все serial. Вони не вимикають вибрані правила type/hue; для них потрібні SelectIgnoreList, DeleteIgnoreList або ClearIgnoreList. GetContent/GetEquipment та GetWorldItems без аргументів самі цей фільтр не застосовують.

<a name="uo-getignorelist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getignorelist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetIgnoreList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getignorelist-1-отримати-розмір-списку--прямий-скрипт"></a>
#### 1. Отримати розмір списку – прямий скрипт

**Параметри та порядок виконання:**

- Параметрів немає; читається знімок явних serial-виключень. Порожній масив не означає, що іменовані правила type/hue відсутні.
- Довжина – число записів/ID. Це не сума Amount у стопках. Порожній список дає 0.

```csharp
var items = UO.GetIgnoreList();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getignorelist-2-обійти-всі-знайдені-id--функція-сценарію"></a>
#### 2. Обійти всі знайдені ID — функція сценарію

**Параметри та порядок виконання:**

- Параметрів немає; читається знімок явних serial-виключень. Порожній масив не означає, що іменовані правила type/hue відсутні.
- items[i] - числовий serial. Hex використовується лише для виведення. Цикл не звертається за останнім індексом.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetIgnoreList();
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getignorelist-3-перевірити-перший-запис-перед-читанням--клас-сценарію"></a>
#### 3. Перевірити перший запис перед читанням – клас сценарію

**Параметри та порядок виконання:**

- Параметрів немає; читається знімок явних serial-виключень. Порожній масив не означає, що іменовані правила type/hue відсутні.
- Перевіряються дві різні речі: запис у знімку та існування об'єкту зараз. Порядок без явного сортування означає близькість.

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
        var items = UO.GetIgnoreList();
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getworlditems"></a>
## UO.GetWorldItems

[Українська](UO-Topic-search#uo-getworlditems) · [Русский](RU-UO-Topic-search#uo-getworlditems) · [English](EN-UO-Topic-search#uo-getworlditems) · [Deutsch](DE-UO-Topic-search#uo-getworlditems) · [Français](FR-UO-Topic-search#uo-getworlditems) · [Italiano](IT-UO-Topic-search#uo-getworlditems) · [Español](ES-UO-Topic-search#uo-getworlditems) · [繁體中文](ZH-TW-UO-Topic-search#uo-getworlditems) · [日本語](JA-UO-Topic-search#uo-getworlditems) · [한국어](KO-UO-Topic-search#uo-getworlditems)

<a name="uo-getworlditems-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetWorldItems();
dynamic UO.GetWorldItems(object? arg0);
dynamic UO.GetWorldItems(object? arg0, object? arg1);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Повертає масив ID предметів світу чи обраного контейнера.

<a name="uo-getworlditems-параметри"></a>
### Параметри

- `type` - Перший аргумент фільтрованої форми: graphic/type, -1 або 0xFFFF - будь-який. Це не serial. Без будь-яких аргументів використовується окрема форма без фільтрації.
- `color` - Hue; за замовчуванням -1, будь-який колір. 0xFFFF також допускає будь-який hue.
- `distance` — Радіус у клітинах X/Y. Негативне значення або відсутність використовують FindDistance; 0 означає ту ж клітину. Для контейнера перевіряється відстань до контейнера, чи не його внутрішні X/Y.
- `container` — За умовчанням земля. ground, числові 0/1 та їх рядки - земля. backpack, my та числовий -1 - прямий вміст рюкзака. Serial/hex-рядок/аліас контейнера - його прямий вміст; self вибирає предмети, чий батьківський персонаж. Невідоме ім'я та відсутній рюкзак дають порожній масив, не землю.
- `nearest` — За замовчуванням false. true сортує по відстані, потім по числовому serial. Для одного контейнера відстань у всіх результатів однакова.
- `maxZ` — Допустима різниця висот щодо self. Негативне значення або відсутність використовують FindVertical; 0 вимагає таку ж висоту. У контейнері береться висота контейнера.

<a name="uo-getworlditems-повернене-значення"></a>
### Повернене значення

Array<int> - serial/ID предметів, не type, координати або Amount. Порожній Array без збігів. GetWorldItems() повертає всі завантажені предмети поза контейнерами без Ignore/дальності/висоти; GetWorldItems(type,...) використовує перелічені фільтри та Ignore. NPC/гравці не включаються до жодної форми.

<a name="uo-getworlditems-поведінка"></a>
### Поведінка

- Читаються дані, які вже завантажені клієнтом. Команда не відкриває контейнер, не переміщає предмети та не завантажує об'єкти з усього сервера.
- Array - масив з індексами від 0. Зберігайте його у var, перевіряйте ArrayLength перед доступом. Елементи можуть зникнути зі світу після зйомки: перед дією перевіряйте Exists(serial).
- Знімок FindItem/FindCount/GetFoundItems не змінюється. Команда не відкриває контейнер і не оминає вкладені сумки.
- Для вимкнення обмежень недостатньо -1: це вибір поточного налаштування, а не нескінченного радіусу. Вкажіть необхідну невід'ємну distance/maxZ або використовуйте форму без аргументів для всіх завантажених предметів землі.

<a name="uo-getworlditems-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getworlditems-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetWorldItems();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getworlditems-1-порахувати-всі-завантажені-предмети-землі--прямий-скрипт"></a>
#### 1. Порахувати всі завантажені предмети землі – прямий скрипт

**Параметри та порядок виконання:**

- Параметрів немає: спеціальна форма без фільтрів.
- Результат не означає всі предмети картки чи сервера. Ignore тут не застосовується.

```csharp
var items = UO.GetWorldItems();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getworlditems-2-знайти-найближчу-стопку-потрібного-типу-та-кольору--функція-сценарію"></a>
#### 2. Знайти найближчу стопку потрібного типу та кольору – функція сценарію

**Параметри та порядок виконання:**

- type=0x0EED - золото, color=-1 - будь-який; distance=5, container=ground, nearest=true, maxZ=3.
- Перший запис — найближчий предмет, що не ігнорується; відстань не перевіряє стіни чи доступність перенесення.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetWorldItems(0x0EED, -1, 5, "ground", true, 3);
    if (Truth(ArrayLength(items) > 0))
    {
        var item = items[0];
        if (Truth(UO.Exists(item)))
        {
            UO.Print("Nearest ID: 0x" + Hex(item));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getworlditems-3-порахувати-прямий-вміст-рюкзака---клас-сценарію"></a>
#### 3. Порахувати прямий вміст рюкзака - клас сценарію

**Параметри та порядок виконання:**

- Будь-які type/color; my вибирає рюкзак. Відстань 20 та перепад Z 255 відносяться до контейнера. false зберігає вихідний порядок.
- Вважаються прямі items, не одиниці в стосах і вміст вкладених сумок. Без рюкзака вертається порожній Array.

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
        var items = UO.GetWorldItems(-1, -1, 20, "my", false, 255);
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
