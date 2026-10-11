[Українська](UO-Topic-items) · [Русский](RU-UO-Topic-items) · [English](EN-UO-Topic-items) · [Deutsch](DE-UO-Topic-items) · [Français](FR-UO-Topic-items) · [Italiano](IT-UO-Topic-items) · [Español](ES-UO-Topic-items) · [繁體中文](ZH-TW-UO-Topic-items) · [日本語](JA-UO-Topic-items) · [한국어](KO-UO-Topic-items)

# Предмети

[Головна](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [Команди UO](UO-API-by-Topic) · [За абеткою](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Мови](Languages)

Читання властивостей, використання, фарбування та перенесення предметів. Параметр serial визначає конкретний предмет, а type або graphic — його графічний тип. Кількість одиниць у стосі та кількість окремих предметів розрізняються.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Властивості предметів | [UO.GetSerial](UO-Topic-items#uo-getserial) · [UO.GetType](UO-Topic-items#uo-gettype) · [UO.GetGraphic](UO-Topic-items#uo-getgraphic) · [UO.GetColor](UO-Topic-items#uo-getcolor) · [UO.GetQuantity](UO-Topic-items#uo-getquantity) · [UO.GetName](UO-Topic-items#uo-getname) · [UO.GetTooltip](UO-Topic-items#uo-gettooltip) · [UO.ContainerOf](UO-Topic-containers#uo-containerof) · [UO.GetParent](UO-Topic-containers#uo-getparent) · [UO.GetLayer](UO-Topic-items#uo-getlayer) · [UO.IsMovable](UO-Topic-items#uo-ismovable) · [UO.GetX](UO-Topic-world-geometry#uo-getx) · [UO.GetY](UO-Topic-world-geometry#uo-gety) · [UO.GetZ](UO-Topic-world-geometry#uo-getz) |
| Пошук предметів | [UO.FindType](UO-Topic-search#uo-findtype) · [UO.FindTypeEx](UO-Topic-search#uo-findtypeex) · [UO.FindTypesArrayEx](UO-Topic-search#uo-findtypesarrayex) · [UO.FindItem](UO-Topic-search#uo-finditem) · [UO.FindAnyType](UO-Topic-search#uo-findanytype) · [UO.FindAtCoord](UO-Topic-search#uo-findatcoord) · [UO.FindList](UO-Topic-search#uo-findlist) · [UO.FindDistance](UO-Topic-search#uo-finddistance) · [UO.FindVertical](UO-Topic-search#uo-findvertical) |
| Використання предметів | [UO.UseObject](UO-Topic-items-Part-2#uo-useobject) · [UO.UseType](UO-Topic-items-Part-2#uo-usetype) · [UO.UseFromGround](UO-Topic-items#uo-usefromground) · [UO.UseWorldObject](UO-Topic-items-Part-2#uo-useworldobject) · [UO.UseItemOnMobile](UO-Topic-items-Part-2#uo-useitemonmobile) |
| Перенесення предметів | [UO.Grab](UO-Topic-items#uo-grab) · [UO.Drag](UO-Topic-items#uo-drag) · [UO.Drop](UO-Topic-items#uo-drop) · [UO.MoveItem](UO-Topic-items#uo-moveitem) · [UO.MoveItems](UO-Topic-items#uo-moveitems) · [UO.MassMove](UO-Topic-items#uo-massmove) · [UO.EmptyContainer](UO-Topic-items#uo-emptycontainer) |
| Предмети на землі | [UO.GetWorldItems](UO-Topic-search#uo-getworlditems) · [UO.FindType](UO-Topic-search#uo-findtype) · [UO.CountGround](UO-Topic-search#uo-countground) · [UO.MoveItem](UO-Topic-items#uo-moveitem) |
| Предмети в контейнері | [UO.GetContent](UO-Topic-containers#uo-getcontent) · [UO.FindTypeEx](UO-Topic-search#uo-findtypeex) · [UO.OpenContainer](UO-Topic-containers#uo-opencontainer) |
| Предмети, створені лише в клієнті | [UO.MakeFakeItem](UO-Topic-items#uo-makefakeitem) · [UO.DeleteObject](UO-Topic-items#uo-deleteobject) |
| Фарбування | [UO.Dye](UO-Topic-items#uo-dye) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Властивості предметів

[UO.Exists](UO-Topic-items#uo-exists) · [UO.IsObjectExists](UO-Topic-items#uo-isobjectexists) · [UO.GetSerial](UO-Topic-items#uo-getserial) · [UO.GetType](UO-Topic-items#uo-gettype) · [UO.GetGraphic](UO-Topic-items#uo-getgraphic) · [UO.GetColor](UO-Topic-items#uo-getcolor) · [UO.GetQuantity](UO-Topic-items#uo-getquantity) · [UO.Name](UO-Topic-items#uo-name) · [UO.GetName](UO-Topic-items#uo-getname) · [UO.GetAltName](UO-Topic-items#uo-getaltname) · [UO.GetTooltip](UO-Topic-items#uo-gettooltip) · [UO.GetTooltipRec](UO-Topic-items#uo-gettooltiprec) · [UO.GetLayer](UO-Topic-items#uo-getlayer) · [UO.GetLocked](UO-Topic-items#uo-getlocked) · [UO.IsMovable](UO-Topic-items#uo-ismovable) · [UO.GetFlags](UO-Topic-items#uo-getflags) · [UO.ReceiveObjectName](UO-Topic-items#uo-receiveobjectname) · [UO.UpdateObject](UO-Topic-items#uo-updateobject)

### Використання предметів

[UO.UseObject](UO-Topic-items-Part-2#uo-useobject) · [UO.UseType](UO-Topic-items-Part-2#uo-usetype) · [UO.UseFromGround](UO-Topic-items#uo-usefromground) · [UO.UseWorldObject](UO-Topic-items-Part-2#uo-useworldobject) · [UO.UseItemOnMobile](UO-Topic-items-Part-2#uo-useitemonmobile) · [UO.ClickOnObject](UO-Topic-items#uo-clickonobject) · [UO.TicksUse](UO-Topic-items#uo-ticksuse)

### Перенесення предметів

[UO.Grab](UO-Topic-items#uo-grab) · [UO.Drag](UO-Topic-items#uo-drag) · [UO.DragItem](UO-Topic-items#uo-dragitem) · [UO.Drop](UO-Topic-items#uo-drop) · [UO.DropHere](UO-Topic-items#uo-drophere) · [UO.DropItem](UO-Topic-items#uo-dropitem) · [UO.MoveItem](UO-Topic-items#uo-moveitem) · [UO.MoveItems](UO-Topic-items#uo-moveitems) · [UO.MassMove](UO-Topic-items#uo-massmove) · [UO.EmptyContainer](UO-Topic-items#uo-emptycontainer) · [UO.DropDelay](UO-Topic-items#uo-dropdelay) · [UO.DropCheckCoord](UO-Topic-items#uo-dropcheckcoord) · [UO.Picking](UO-Topic-items#uo-picking)

### Предмети, створені лише в клієнті

[UO.MakeFakeItem](UO-Topic-items#uo-makefakeitem) · [UO.DeleteObject](UO-Topic-items#uo-deleteobject)

### Фарбування

[UO.Dye](UO-Topic-items#uo-dye)

### Збережені об'єкти

[UO.AddObject](UO-Topic-items#uo-addobject) · [UO.AddType](UO-Topic-items#uo-addtype) · [UO.EasyObject](UO-Topic-items#uo-easyobject) · [UO.UserObject](UO-Topic-items-Part-2#uo-userobject) · [UO.LastObject](UO-Topic-items#uo-lastobject) · [UO.Forget](UO-Topic-items#uo-forget)

## Приклади на тему

Нижче наведено короткі приклади. У повному описі кожної команди є параметри, результат, обмеження та кілька самостійних скриптів: прямий код, варіант із функцією та варіант із класом.

### UO.MoveItem

[Параметри, результат та всі сценарії](UO-Topic-items#uo-moveitem)

```csharp
var ok = UO.MoveItem("loot");
UO.Print("Move request: " + Convert.ToString(ok));
```

### UO.MassMove

[Параметри, результат та всі сценарії](UO-Topic-items#uo-massmove)

```csharp
UO.MassMove(350, 0);
UO.Print("Drag one sample item to the destination container");
```

## Частини довідника

[1](UO-Topic-items) · [2](UO-Topic-items-Part-2)

## Повний опис команд

---

<a name="uo-addobject"></a>
## UO.AddObject

[Українська](UO-Topic-items#uo-addobject) · [Русский](RU-UO-Topic-items#uo-addobject) · [English](EN-UO-Topic-items#uo-addobject) · [Deutsch](DE-UO-Topic-items#uo-addobject) · [Français](FR-UO-Topic-items#uo-addobject) · [Italiano](IT-UO-Topic-items#uo-addobject) · [Español](ES-UO-Topic-items#uo-addobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-addobject) · [日本語](JA-UO-Topic-items#uo-addobject) · [한국어](KO-UO-Topic-items#uo-addobject)

<a name="uo-addobject-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.AddObject(object? arg0);
void UO.AddObject(object? arg0, object? arg1);
```

Зберігає названий serial об'єкта для подальшого використання скриптами. Двоххаргументна форма ставить об'єкт відразу; одноаргументна запускає вибір об'єкта курсором.

<a name="uo-addobject-параметри"></a>
### Параметри

- `name` — непусте ім'я, яким об'єкт буде доступний в runtime.
- `objectRawId` - serial або вже збережене ім'я об'єкта. Одноаргументне навантаження цей параметр не приймає, а запитує вибір об'єкта.

<a name="uo-addobject-повернене-значення"></a>
### Повернене значення

`void`. Перевіряйте збережену прив'язку читанням об'єкта на ім'я; виклик не повертає serial.

<a name="uo-addobject-поведінка"></a>
### Поведінка

- За двох аргументів runtime визначає об’єкт за `objectRawId` і зберігає serial під `name`. За одного аргументу клієнт запитує вибір об’єкта: можна вибрати предмет або mobile, але не клітинку карти. Перед вибором попередня прив’язка з таким іменем видаляється; скасування/втрата курсору не відновлює її.

<a name="uo-addobject-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-addobject-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.AddObject");
UO.AddObject("target");
```

<a name="uo-addobject-1-зберегти-serial-відомого-предмета-під-зручним-імям---прямий-скрипт"></a>
#### 1. Зберегти serial відомого предмета під зручним ім'ям. - Прямий скрипт

**Параметри та порядок виконання:**

- Зберегти serial відомого предмета під зручним ім'ям.

```csharp
UO.AddObject("supplyBox", "0x40012345");
```

<a name="uo-addobject-2-запросити-вибір-предмета-або-mobile-курсором-та-назвати-його-target---функція-сценарію"></a>
#### 2. Запросити вибір предмета або mobile курсором та назвати його target. - Функція сценарію

**Параметри та порядок виконання:**

- Запросити вибір предмета або mobile курсором та назвати його target.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddObject("target");
    return null;
}
```

<a name="uo-addobject-3-повторне-збереження-імені-замінює-привязку-на-новий-serial---клас-сценарію"></a>
#### 3. Повторне збереження імені замінює прив'язку на новий serial. - Клас сценарію

**Параметри та порядок виконання:**

- Повторне збереження імені замінює прив'язку на новий serial.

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
        var selectedSerial = "0x40012345";
        UO.AddObject("supplyBox", selectedSerial);
        return null;
    }
}
```

---

<a name="uo-addtype"></a>
## UO.AddType

[Українська](UO-Topic-items#uo-addtype) · [Русский](RU-UO-Topic-items#uo-addtype) · [English](EN-UO-Topic-items#uo-addtype) · [Deutsch](DE-UO-Topic-items#uo-addtype) · [Français](FR-UO-Topic-items#uo-addtype) · [Italiano](IT-UO-Topic-items#uo-addtype) · [Español](ES-UO-Topic-items#uo-addtype) · [繁體中文](ZH-TW-UO-Topic-items#uo-addtype) · [日本語](JA-UO-Topic-items#uo-addtype) · [한국어](KO-UO-Topic-items#uo-addtype)

<a name="uo-addtype-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.AddType(object? arg0);
void UO.AddType(object? arg0, object? arg1);
```

Зберігає зрозуміле ім'я для графічного типу предмета або mobile тіла. Наприклад, після UO.AddType("bandage", 0x0E21) можна шукати або використовувати бинти через ім'я "bandage", не повторюючи числовий type у кожному рядку. Це налаштування відповідності ім'я → Graphic, а не створення предмета та не запам'ятовування одного конкретного ID.

<a name="uo-addtype-параметри"></a>
### Параметри

- `name` — Обов'язковий рядок у лапках — ваше ім'я типу. Прогалини по краях видаляються, регістр не важливий: "Bandage" та "bandage" - один запис. Порожній рядок, числове ім'я, слово any, символ | та керуючі символи заборонені. Це значення параметра, а не нова змінна або UO-команда: у наступних дзвінках також потрібні лапки.
- `type` — Необов'язковий int 0..65535: Graphic/type, наприклад 0x0E21 або 3617. Допустима рядок з десятковим/шістнадцятковим числом або ім'я вже збереженого типу; останнє копіює його поточне число, не створює зв'язок між іменами. ID виду 0x40001001, від'ємне число, дріб та невідоме ім'я не приймаються. Якщо аргумент відсутній, з'являється курсор вибору: клацніть на завантаженому предметі, у тому числі всередині контейнера, або mobile. Зберігається Graphic вибраного об'єкта; поверхня землі та статичний тайл не підходять.

<a name="uo-addtype-повернене-значення"></a>
### Повернене значення

void — значення, що повертається, немає. Пишіть окремим рядком, без var result = і без порівняння з true/1. Команда не повертає вибраний type, serial або ознака успішного вибору. При скасуванні мишею старий запис зберігається; якщо імені раніше не було, воно залишається невизначеним. Наступний рядок скрипта виконується і після звичайного скасування, тому не запускайте дію автоматично, припускаючи, що користувач обов'язково вибрав новий предмет.

<a name="uo-addtype-поведінка"></a>
### Поведінка

- Форма AddType(name, type) зберігає число відразу, без курсору та без мережевої дії. Повтор із тим самим ім'ям замінює його тип. Помилкове значення не знищує попередній запис. Форма AddType(name) чекає вибору; Esc, заміна курсора іншою дією або невідповідна мета залишають запис без зміни. Примусова зупинка скрипта перериває очікування і звільняє курсор, який йому належить.
- Імена типів зберігаються окремо від AddObject: однакове слово може позначати type в FindType і serial в UseObject. AddType("supply", 0x0E21) саме по собі не робить UseObject("supply") допустимим. Для конкретного предмета застосовуйте AddObject/GetSerial; для сімейства предметів - AddType і параметр type.
- Імена дозволяються у параметрах type у FindType (Всі форми), FindTypeEx, FindTypesArrayEx, FindList, FindNotoriety, GetWorldItems, UseType, UseFromGround, Count, CountGround, CountEx, EquipT, WaitTargetType, WaitTargetGround і WaitTargetObjectType. У масках типів GetMobiles/FindAnyType/WaitTarget можна комбінувати імена через | або масив; правила notoriety залишаються окремими. Слова human/near та інші фільтри FindMobile не перевизначаються.
- Зберігається лише Graphic, без кольору, кількості, контейнера, імені предмета, шару або властивостей. Два предмети одного типу різних кольорів вимагають окремого кольору у пошуку. Запис не підтверджує, що предмет існує, доступний або що сервер дозволить дію.

<a name="uo-addtype-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-addtype-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.AddType");
UO.AddType("my_tool");
```

<a name="uo-addtype-1-підняти-один-знайдений-стос-золота--прямий-скрипт"></a>
#### 1. Підняти один знайдений стос золота — прямий скрипт

**Параметри та порядок виконання:**

- gold_stack - ім'я; 0x0EED - Graphic золота. FindType: -1 - будь-який колір, ground - земля, 2 - радіус пошуку. Повертається рядок serial або порожній рядок.
- MoveItem отримує знайдений serial, 0 для всієї стопки та backpack як призначення. Це один стос, а не всі стоси в радіусі. Доступність перенесення та реальний результат залежить від сервера; визначення типу саме нічого не переносить.

```csharp
UO.AddType("gold_stack", 0x0EED);
var item = UO.FindType("gold_stack", -1, "ground", 2);
if (Truth(item == ""))
{
    UO.Print("No loaded gold stack within 2 tiles");
    return null;
}
var moved = UO.MoveItem(item, 0, "backpack");
if (Truth(moved == 0))
{
    UO.Print("Move request failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addtype-2-використовувати-бинт-тільки-за-браком-здоровя--функція-сценарію"></a>
#### 2. Використовувати бинт тільки за браком здоров'я — функція сценарію

**Параметри та порядок виконання:**

- Рядкове число 0x0E21 зберігається як int Graphic. Life/MaxHP порівнюють HP персонажа. FindType шукає будь-який колір рекурсивно у рюкзаку; -1 у distance використовує стандартну поведінку пошуку.
- self - мета застосування, bandage після FindType - змінна з serial. Черга націлення готується до використання предмета. Скрипт відправляє використання та не стверджує, що лікування вже завершилося; Таймер/правила лікування залежить від сервера.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddType("bandage", "0x0E21");
    if (Truth(UO.Life() >= UO.MaxHP()))
    {
        return null;
    }

    var bandage = UO.FindType("bandage", -1, "backpack", -1, true);
    if (Truth(bandage == ""))
    {
        UO.Print("No loaded bandages in backpack");
        return null;
    }

    UO.WaitTargetObject("self");
    UO.UseObject(bandage);
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addtype-3-призначити-свій-інструмент-мишею-застосовувати-окремою-процедурою-клас-сценарію"></a>
#### 3. Призначити свій інструмент мишею, застосовувати окремою процедурою клас сценарію

**Параметри та порядок виконання:**

- В Main вказаний тільки name, тому відкривається курсор. Зберігається тип інструменту, що не його ID і не колір. UseSavedTool — звичайна окрема процедура C#, а не вбудована команда.
- UseType шукає екземпляр збереженого типу будь-якого кольору в рюкзаку та використовує його; повертає int serial або 0 за відсутності. Якщо ім'я ніколи не було визначено, це помилка аргументу, а не результат 0. Після скасування призначення Main не викликає UseSavedTool.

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
        UO.AddType("my_tool");
        return null;
    }

    void UseSavedTool()
    {
        var used = UO.UseType("my_tool", -1, "backpack");
        if (Truth(used == 0))
        {
            UO.Print("No matching loaded tool in backpack");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-clickonobject"></a>
## UO.ClickOnObject

[Українська](UO-Topic-items#uo-clickonobject) · [Русский](RU-UO-Topic-items#uo-clickonobject) · [English](EN-UO-Topic-items#uo-clickonobject) · [Deutsch](DE-UO-Topic-items#uo-clickonobject) · [Français](FR-UO-Topic-items#uo-clickonobject) · [Italiano](IT-UO-Topic-items#uo-clickonobject) · [Español](ES-UO-Topic-items#uo-clickonobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-clickonobject) · [日本語](JA-UO-Topic-items#uo-clickonobject) · [한국어](KO-UO-Topic-items#uo-clickonobject)

<a name="uo-clickonobject-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.ClickOnObject(object? arg0);
```

Відправляє одиночне клацання по об'єкту через GameActions.SingleClick.

<a name="uo-clickonobject-параметри"></a>
### Параметри

- `ObjID` — Serial об'єкта або підтримуване ім'я self/backpack/lasttarget/збереженого об'єкта; числові рядки та 0x-рядки дозволяються runtime.

<a name="uo-clickonobject-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="uo-clickonobject-поведінка"></a>
### Поведінка

- Click дозволяє посилання через ObjectChecked. ClickOnObject спочатку використовує Arg для serial і викликає Click(int). Це запит підпису/інформації об'єкта, а не DoubleClick та не використання предмета. Серверна відповідь надходить асинхронно.

<a name="uo-clickonobject-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-clickonobject-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.ClickOnObject");
UO.ClickOnObject("self");
```

<a name="uo-clickonobject-1-клацнути-по-персонажу---прямий-скрипт"></a>
#### 1. Клацнути по персонажу - прямий скрипт

**Параметри та порядок виконання:**

- Одиночне клацання вирушає self.

```csharp
UO.ClickOnObject("self");
```

<a name="uo-clickonobject-2-натиснути-на-останню-мету--функція-сценарію"></a>
#### 2. Натиснути на останню мету — функція сценарію

**Параметри та порядок виконання:**

- Перед відправкою перевіряється локальне існування цілі.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-clickonobject-3-натиснути-на-рюкзак--клас-сценарію"></a>
#### 3. Натиснути на рюкзак — клас сценарію

**Параметри та порядок виконання:**

- Одиночне клацання по рюкзаку не відкриває його як подвійне клацання.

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

---

<a name="uo-deleteobject"></a>
## UO.DeleteObject

[Українська](UO-Topic-items#uo-deleteobject) · [Русский](RU-UO-Topic-items#uo-deleteobject) · [English](EN-UO-Topic-items#uo-deleteobject) · [Deutsch](DE-UO-Topic-items#uo-deleteobject) · [Français](FR-UO-Topic-items#uo-deleteobject) · [Italiano](IT-UO-Topic-items#uo-deleteobject) · [Español](ES-UO-Topic-items#uo-deleteobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-deleteobject) · [日本語](JA-UO-Topic-items#uo-deleteobject) · [한국어](KO-UO-Topic-items#uo-deleteobject)

<a name="uo-deleteobject-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.DeleteObject(object? arg0);
```

Видаляє збережене ім'я об'єкта з таблиці runtime.

<a name="uo-deleteobject-параметри"></a>
### Параметри

- `name` - string імені в таблиці Objects; видаляється лише цей запис.

<a name="uo-deleteobject-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="uo-deleteobject-поведінка"></a>
### Поведінка

- При знайденому імені видаляє запис та друкує підтвердження; у разі відсутнього імені друкує повідомлення not found. Серверний об'єкт та його вміст не видаляються.

<a name="uo-deleteobject-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-deleteobject-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.DeleteObject");
UO.DeleteObject("temporary");
```

<a name="uo-deleteobject-1-видалити-створене-імя--прямий-скрипт"></a>
#### 1. Видалити створене ім'я – прямий скрипт

**Параметри та порядок виконання:**

- Видаляється тільки зв'язок temporary з serial персонажа.

```csharp
UO.AddObject("temporary",UO.Self());
UO.DeleteObject("temporary");
```

<a name="uo-deleteobject-2-відсутнє-імя--функція-сценарію"></a>
#### 2. Відсутнє ім'я – функція сценарію

**Параметри та порядок виконання:**

- Відсутнє ім'я викликає діагностичне повідомлення.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.DeleteObject("missing-example-name");
    return null;
}
```

<a name="uo-deleteobject-3-зберегти-імя-у-змінній--клас-сценарію"></a>
#### 3. Зберегти ім'я у змінній – клас сценарію

**Параметри та порядок виконання:**

- string-змінна визначає точну запис, що видаляється.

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
        var name = "temporary";
        UO.AddObject(name, UO.Self());
        UO.DeleteObject(name);
        return null;
    }
}
```

---

<a name="uo-drag"></a>
## UO.Drag

[Українська](UO-Topic-items#uo-drag) · [Русский](RU-UO-Topic-items#uo-drag) · [English](EN-UO-Topic-items#uo-drag) · [Deutsch](DE-UO-Topic-items#uo-drag) · [Français](FR-UO-Topic-items#uo-drag) · [Italiano](IT-UO-Topic-items#uo-drag) · [Español](ES-UO-Topic-items#uo-drag) · [繁體中文](ZH-TW-UO-Topic-items#uo-drag) · [日本語](JA-UO-Topic-items#uo-drag) · [한국어](KO-UO-Topic-items#uo-drag)

<a name="uo-drag-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Drag(object? arg0);
int UO.Drag(object? arg0, object? arg1);
int UO.Drag(object? arg0, object? arg1, object? arg2);
void UO.Drag(object? arg0, object? arg1, object? arg2, object? arg3);
```

Піднімає конкретний предмет курсор; окрема чотирихаргументна форма перетягує мишу у вікні Windows.

<a name="uo-drag-параметри"></a>
### Параметри

- `id` — Serial конкретного предмета/персонажу: число, hex/десятковий рядок, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus або збережене ім'я AddObject. Це не type. Об'єкт має бути завантажений; перед дією перевіряйте Exists.
- `amount` — Кількість одиниць усередині одного стека. 0 або негативне значення означає весь стек; позитивне обмежується доступною кількістю. Це НЕ число стопок, яке обмежує MassMove. За відсутності дорівнює 0.
- `timeout` — Необов'язковий третій аргумент: очікування Picking до зазначеного числа мілісекунд; за замовчуванням 0. Негативне значення дорівнює 0.
- `fromX` - Тільки форма з чотирьох int: початковий X миші в пікселях клієнтського вікна.
- `fromY` - Початковий Y миші в пікселях клієнтського вікна.
- `toX` - Кінцевий X миші в пікселях.
- `toY` - Кінцевий Y миші в пікселях.

<a name="uo-drag-повернене-значення"></a>
### Повернене значення

При 1..3 аргументів int: 1 — запит підйому прийнятий клієнтом (при timeout>0 також спостерігався зайнятий курсор); 0 — підйом відхилений або сплив тайм-аут. При чотирьох аргументах null: значення, що повертається, немає. Це не ID предмета.

<a name="uo-drag-поведінка"></a>
### Поведінка

- Для ігрового перенесення переважна форма id [, amount [, timeout]] і наступний DropItem або єдиний MoveItem.
- Форма fromX/fromY/toX/toY використовує події миші Windows: переміщення, натискання, переміщення, відпускання. Вона не має підтвердження сервера і залежить від реального вмісту/фокусу вікна.
- Зайнятий курсор не рівнозначний успішному перенесенню призначення. Захоплення та скидання - окремі дії.

<a name="uo-drag-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-drag-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Drag("lasttarget");
UO.Print("Drag: " + Convert.ToString(result));
```

<a name="uo-drag-1-підняти-весь-стек-і-покласти-в-рюкзак---прямий-скрипт"></a>
#### 1. Підняти весь стек і покласти в рюкзак - прямий скрипт

**Параметри та порядок виконання:**

- loot - serial через AddObject. amount=0 означає весь стек; -1/-1 задає автоматичне місце в гампі.
- DropItem завершує захоплення тієї самої runtime. Одиниця означає надсилання запиту, а не підтвердження сервера.

```csharp
if (Truth(UO.Drag("loot", 0)))
{
    var dropped = UO.DropItem("backpack", -1, -1, 0);
    UO.Print("Drop request: " + Convert.ToString(dropped));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-drag-2-взяти-частину-стека-з-обмеженим-очікуванням--функція-сценарію"></a>
#### 2. Взяти частину стека з обмеженим очікуванням – функція сценарію

**Параметри та порядок виконання:**

- amount = 10 - до десяти одиниць одного стопки; timeout=500 мс.
- 44/55 - координати всередині рюкзака, не карти. Якщо предмет взяти не можна, DropItem не викликається.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Drag("loot", 10, 500)))
    {
        var dropped = UO.DropItem("backpack", 44, 55, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-drag-3-перевірити-зайняті-руки-до-захоплення--клас-сценарію"></a>
#### 3. Перевірити зайняті руки до захоплення – клас сценарію

**Параметри та порядок виконання:**

- Один аргумент Drag означає весь стек і timeout = 0.
- Picking перевіряє загальний курсор клієнта. Не запускайте два незалежні перенесення одночасно.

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
        if (Truth(UO.Picking() == 0))
        {
            if (Truth(UO.Drag("loot")))
            {
                var dropped = UO.DropItem("backpack", -1, -1, 0);
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-drag-4-чотири-координати-миші--прямий-скрипт"></a>
#### 4. Чотири координати миші – прямий скрипт

**Параметри та порядок виконання:**

- Це пікселі вікна: початок (100,120), кінець (260,180). Тут немає serial, amount або timeout.
- Використовуйте лише коли потрібні елементи знаходяться у цих місцях; для предметів надійніше адресація по serial.

```csharp
UO.Drag(100, 120, 260, 180);
```

---

<a name="uo-dragitem"></a>
## UO.DragItem

[Українська](UO-Topic-items#uo-dragitem) · [Русский](RU-UO-Topic-items#uo-dragitem) · [English](EN-UO-Topic-items#uo-dragitem) · [Deutsch](DE-UO-Topic-items#uo-dragitem) · [Français](FR-UO-Topic-items#uo-dragitem) · [Italiano](IT-UO-Topic-items#uo-dragitem) · [Español](ES-UO-Topic-items#uo-dragitem) · [繁體中文](ZH-TW-UO-Topic-items#uo-dragitem) · [日本語](JA-UO-Topic-items#uo-dragitem) · [한국어](KO-UO-Topic-items#uo-dragitem)

<a name="uo-dragitem-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.DragItem(object? arg0, object? arg1);
```

Піднімає конкретну річ та запам'ятовує її для DropItem цього runtime.

<a name="uo-dragitem-параметри"></a>
### Параметри

- `ObjID` — Serial конкретного предмета/персонажу: число, hex/десятковий рядок, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus або збережене ім'я AddObject. Це не type. Об'єкт має бути завантажений; перед дією перевіряйте Exists.
- `Count` — Кількість одиниць усередині одного стека. 0 або негативне значення означає весь стек; позитивне обмежується доступною кількістю. Це НЕ число стопок, яке обмежує MassMove.

<a name="uo-dragitem-повернене-значення"></a>
### Повернене значення

int 1 — клієнт прийняв підняття; 0 — предмет не знайдено або PickUp відмовив. Метадані сумісності object? не означають довільного типу результату. Це не serial.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-dragitem-поведінка"></a>
### Поведінка

- Обидва аргументи є обов'язковими. Вбудованого очікування доказу немає; форма Drag(id,amount,timeout) додає очікування локального Picking.
- Після успішного захоплення завершіть дію DropItem. Предмет, вручну взятий мишею, не встановлює пам'ять DragItem даного runtime.

<a name="uo-dragitem-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-dragitem-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.DragItem("lasttarget", 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-dragitem-1-підняти-весь-стек--прямий-скрипт"></a>
#### 1. Підняти весь стек – прямий скрипт

**Параметри та порядок виконання:**

- ObjID=loot через AddObject, Count=0 це весь стек.
- Друга команда скидає той самий піднятий предмет.

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dragitem-2-підняти-пять-одиниць--функція-сценарію"></a>
#### 2. Підняти п'ять одиниць – функція сценарію

**Параметри та порядок виконання:**

- Замініть ObjID своїм serial. Count=5 відноситься до одиниць одного стоси.
- Місце 44/55 знаходиться всередині гампа рюкзака.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.DragItem(0x40001234, 5)))
    {
        var ok = UO.DropItem("backpack", 44, 55, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dragitem-3-показати-невдале-захоплення--клас-сценарію"></a>
#### 3. Показати невдале захоплення – клас сценарію

**Параметри та порядок виконання:**

- picked — int 1/0.
- Не спричиняйте DropItem після невдалого захоплення: курсор може належати іншій дії.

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
        var picked = UO.DragItem("loot", 0);
        if (Truth(picked == 0))
        {
            UO.Print("Item was not picked up");
        }
        else
        {
            var ok = UO.DropItem("backpack", -1, -1, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-drop"></a>
## UO.Drop

[Українська](UO-Topic-items#uo-drop) · [Русский](RU-UO-Topic-items#uo-drop) · [English](EN-UO-Topic-items#uo-drop) · [Deutsch](DE-UO-Topic-items#uo-drop) · [Français](FR-UO-Topic-items#uo-drop) · [Italiano](IT-UO-Topic-items#uo-drop) · [Español](ES-UO-Topic-items#uo-drop) · [繁體中文](ZH-TW-UO-Topic-items#uo-drop) · [日本語](JA-UO-Topic-items#uo-drop) · [한국어](KO-UO-Topic-items#uo-drop)

<a name="uo-drop-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Drop(object? arg0);
int UO.Drop(object? arg0, object? arg1);
int UO.Drop(object? arg0, object? arg1, object? arg2);
dynamic UO.Drop(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Виконує повне перенесення зазначеного предмета за умовчанням на землю під персонажем.

<a name="uo-drop-параметри"></a>
### Параметри

- `object` — Serial конкретного предмета/персонажу: число, hex/десятковий рядок, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus або збережене ім'я AddObject. Це не type. Об'єкт має бути завантажений; перед дією перевіряйте Exists.
- `ObjID` — Serial конкретного предмета/персонажу: число, hex/десятковий рядок, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus або збережене ім'я AddObject. Це не type. Об'єкт має бути завантажений; перед дією перевіряйте Exists.
- `count` — Кількість одиниць усередині одного стека. 0 або негативне значення означає весь стек; позитивне обмежується доступною кількістю. Це НЕ число стопок, яке обмежує MassMove. У короткій формі без count дорівнює 0.
- `Count` — Кількість одиниць усередині одного стека. 0 або негативне значення означає весь стек; позитивне обмежується доступною кількістю. Це НЕ число стопок, яке обмежує MassMove. У короткій формі без count дорівнює 0.
- `destination` — Тільки у формі з трьома аргументами: Serial контейнера або встановлене ім'я AddObject; backpack/self/my вибирають рюкзак, receiving/catchbag - SetCatchBag, а без нього рюкзак. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus допустимі, коли дозволяються в потрібний контейнер. ground або 0 явно вибирає землю; -1 - колишній селектор рюкзака. Невідоме чи невстановлене ім'я викликає помилку до захоплення предмета. Без аргументу призначення використовується рюкзак.
- `X` — Тільки у формі із п'ятьма аргументами: світова X призначення на землі.
- `Y` - Світова Y для п'ятиаргументної форми.
- `Z` - Світова висота для п'ятиаргументної форми.

<a name="uo-drop-повернене-значення"></a>
### Повернене значення

int 1 - запит повного перенесення прийнятий клієнтом; 0 - не вдалося. П'ятиаргументна сумісна форма має метадату object?, але фактично повертає int 1/0. Це не скидання раніше взятого DragItem: для нього використовуйте DropItem.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-drop-поведінка"></a>
### Поведінка

- Зареєстровані форми з 1, 2, 3 та 5 аргументами. Форми із чотирма аргументами немає.
- Drop(item) переносить весь стек на землю під собою; Drop(item,count) задає одиниці; Drop(item,count,destination) дозволяє контейнер.
- Drop(item,count,X,Y,Z) завжди означає землю. Для контейнера з координатами гампа використовуйте MoveItem.
- Діють обмеження підйому, DropCheckCoord та перевірки сервера. Команда не чекає на окреме підтвердження доставки.

<a name="uo-drop-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-drop-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Drop("lasttarget");
UO.Print("Drop: " + Convert.ToString(result));
```

<a name="uo-drop-1-весь-стек-під-ноги--прямий-скрипт"></a>
#### 1. Весь стек під ноги – прямий скрипт

**Параметри та порядок виконання:**

- object=loot через AddObject, count=0 за замовчуванням.
- Призначення – поточна точка персонажа землі.

```csharp
var ok = UO.Drop("loot");
```

<a name="uo-drop-2-пять-одиниць-у-рюкзак--функція-сценарію"></a>
#### 2. П'ять одиниць у рюкзак – функція сценарію

**Параметри та порядок виконання:**

- count=5 одиниць однієї стопки; destination=backpack.
- Третій аргумент тут є контейнер, не X.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.Drop("loot", 5, "backpack");
    return null;
}
```

<a name="uo-drop-3-явна-точка-на-землі--клас-сценарію"></a>
#### 3. Явна точка на землі – клас сценарію

**Параметри та порядок виконання:**

- ObjID замініть своїм serial; Count=0 весь стек; X/Y/Z=1445/1690/0.
- Для цієї форми третє значення – X. Попередній Drag не потрібен.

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
        var ok = UO.Drop(0x40001234, 0, 1445, 1690, 0);
        return null;
    }
}
```

---

<a name="uo-dropcheckcoord"></a>
## UO.DropCheckCoord

[Українська](UO-Topic-items#uo-dropcheckcoord) · [Русский](RU-UO-Topic-items#uo-dropcheckcoord) · [English](EN-UO-Topic-items#uo-dropcheckcoord) · [Deutsch](DE-UO-Topic-items#uo-dropcheckcoord) · [Français](FR-UO-Topic-items#uo-dropcheckcoord) · [Italiano](IT-UO-Topic-items#uo-dropcheckcoord) · [Español](ES-UO-Topic-items#uo-dropcheckcoord) · [繁體中文](ZH-TW-UO-Topic-items#uo-dropcheckcoord) · [日本語](JA-UO-Topic-items#uo-dropcheckcoord) · [한국어](KO-UO-Topic-items#uo-dropcheckcoord)

<a name="uo-dropcheckcoord-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.DropCheckCoord();
dynamic UO.DropCheckCoord(object? arg0);
```

Читає або змінює перевірку дальності координат під час скидання предметів на землю.

<a name="uo-dropcheckcoord-параметри"></a>
### Параметри

- `value` — Необов'язкове значення: 0 вимикає, ненульовий int включає. Без аргументу стан лише читається.

<a name="uo-dropcheckcoord-повернене-значення"></a>
### Повернене значення

int 0/1 — поточний стан після можливого запису; обидві форми повертають число.

<a name="uo-dropcheckcoord-поведінка"></a>
### Поведінка

- MoveItemChecked при наземному призначенні та включеному прапорі відхиляє Chebyshev-відстань X/Y більше 2 клітин від персонажа. Перевірка не змінює координати та не перевіряє серверний дозвіл на перенесення. Контейнерні призначення не обмежуються цим прапором.

<a name="uo-dropcheckcoord-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-dropcheckcoord-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.DropCheckCoord();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-dropcheckcoord-1-прочитати-прапор--прямий-скрипт"></a>
#### 1. Прочитати прапор — прямий скрипт

**Параметри та порядок виконання:**

- Читання повертає поточне нормалізоване налаштування.

```csharp
var enabled = UO.DropCheckCoord();
UO.Print(Convert.ToString(enabled));
```

<a name="uo-dropcheckcoord-2-увімкнути-захист-дальності--функція-сценарію"></a>
#### 2. Увімкнути захист дальності – функція сценарію

**Параметри та порядок виконання:**

- Наземні передачі через MoveItemChecked тепер обмежені двома квадратами.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var enabled = UO.DropCheckCoord(1);
    UO.Print(Convert.ToString(enabled));
    return null;
}
```

<a name="uo-dropcheckcoord-3-відновити-налаштування--клас-сценарію"></a>
#### 3. Відновити налаштування – клас сценарію

**Параметри та порядок виконання:**

- Зберігається вихідне значення та відновлюється явно.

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
        var old = UO.DropCheckCoord();
        var temporary = UO.DropCheckCoord(0);
        var restored = UO.DropCheckCoord(old);
        return null;
    }
}
```

---

<a name="uo-dropdelay"></a>
## UO.DropDelay

[Українська](UO-Topic-items#uo-dropdelay) · [Русский](RU-UO-Topic-items#uo-dropdelay) · [English](EN-UO-Topic-items#uo-dropdelay) · [Deutsch](DE-UO-Topic-items#uo-dropdelay) · [Français](FR-UO-Topic-items#uo-dropdelay) · [Italiano](IT-UO-Topic-items#uo-dropdelay) · [Español](ES-UO-Topic-items#uo-dropdelay) · [繁體中文](ZH-TW-UO-Topic-items#uo-dropdelay) · [日本語](JA-UO-Topic-items#uo-dropdelay) · [한국어](KO-UO-Topic-items#uo-dropdelay)

<a name="uo-dropdelay-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.DropDelay();
dynamic UO.DropDelay(object? arg0);
```

Читає або змінює затримку GrabDelay runtime, яку використовують переноси предметів.

<a name="uo-dropdelay-параметри"></a>
### Параметри

- `value` - Необов'язкова затримка в мілісекундах; bridge обмежує до 50..10000.

<a name="uo-dropdelay-повернене-значення"></a>
### Повернене значення

Без аргументу int з поточною GrabDelay. Форма запису повертає null, хоча метадані обох форм містять object?.

<a name="uo-dropdelay-поведінка"></a>
### Поведінка

- SetDropDelay та GetDropDelay використовують State.GrabDelay. Налаштування задає клієнтську затримку переносів, а не підтвердження їх завершення сервером.

<a name="uo-dropdelay-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-dropdelay-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.DropDelay();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-dropdelay-1-прочитати-затримку--прямий-скрипт"></a>
#### 1. Прочитати затримку – прямий скрипт

**Параметри та порядок виконання:**

- Читання повертає мілісекунди.

```csharp
var ms = UO.DropDelay();
UO.Print(Convert.ToString(ms));
```

<a name="uo-dropdelay-2-встановити-затримку--функція-сценарію"></a>
#### 2. Встановити затримку – функція сценарію

**Параметри та порядок виконання:**

- Запис встановлює 250 мс.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.DropDelay(250);
    return null;
}
```

<a name="uo-dropdelay-3-кордон-знизу---клас-сценарію"></a>
#### 3. Кордон знизу - клас сценарію

**Параметри та порядок виконання:**

- Нуль обмежується до 50 мс, після чого відновлюється колишнє значення.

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
        var previous = UO.DropDelay();
        UO.DropDelay(0);
        UO.Print(Convert.ToString(UO.DropDelay()));
        UO.DropDelay(previous);
        return null;
    }
}
```

---

<a name="uo-drophere"></a>
## UO.DropHere

[Українська](UO-Topic-items#uo-drophere) · [Русский](RU-UO-Topic-items#uo-drophere) · [English](EN-UO-Topic-items#uo-drophere) · [Deutsch](DE-UO-Topic-items#uo-drophere) · [Français](FR-UO-Topic-items#uo-drophere) · [Italiano](IT-UO-Topic-items#uo-drophere) · [Español](ES-UO-Topic-items#uo-drophere) · [繁體中文](ZH-TW-UO-Topic-items#uo-drophere) · [日本語](JA-UO-Topic-items#uo-drophere) · [한국어](KO-UO-Topic-items#uo-drophere)

<a name="uo-drophere-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.DropHere(object? arg0);
```

Переносить весь вказаний предмет/стек на землю у поточну точку персонажа.

<a name="uo-drophere-параметри"></a>
### Параметри

- `object` — Serial конкретного предмета/персонажу: число, hex/десятковий рядок, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus або збережене ім'я AddObject. Це не type. Об'єкт має бути завантажений; перед дією перевіряйте Exists.

<a name="uo-drophere-повернене-значення"></a>
### Повернене значення

int 1 - запит перенесення прийнятий клієнтом; 0 - не виконаний. Це не serial і не підтвердження сервера.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-drophere-поведінка"></a>
### Поведінка

- Зареєстровано форму рівно з одним аргументом. Для частини стека використовуйте Drop(item,count) або MoveItem.
- X/Y/Z беруться у персонажа під час дзвінка. Попередній DragItem не потрібний.

<a name="uo-drophere-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-drophere-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.DropHere(UO.LastTarget());
UO.Print("DropHere: " + Convert.ToString(result));
```

<a name="uo-drophere-1-кинути-відомий-предмет---прямий-скрипт"></a>
#### 1. Кинути відомий предмет - прямий скрипт

**Параметри та порядок виконання:**

- object - serial, замініть реальним.
- Весь стек переноситься під персонажа.

```csharp
var ok = UO.DropHere(0x40001234);
```

<a name="uo-drophere-2-використовувати-збережене-імя--функція-сценарію"></a>
#### 2. Використовувати збережене ім'я – функція сценарію

**Параметри та порядок виконання:**

- loot заданий через AddObject.
- Exists перевіряє доступність, а не дозвіл сервера на перенесення.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("loot")))
    {
        var ok = UO.DropHere("loot");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-drophere-3-обробити-відмову-клієнта--клас-сценарію"></a>
#### 3. Обробити відмову клієнта – клас сценарію

**Параметри та порядок виконання:**

- ok — int 1/0.
- Для підтвердження серверного результату окремо перевіряйте положення та контейнер предмета.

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
        var ok = UO.DropHere("loot");
        if (Truth(ok == 0))
        {
            UO.Print("Drop request was not accepted");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-dropitem"></a>
## UO.DropItem

[Українська](UO-Topic-items#uo-dropitem) · [Русский](RU-UO-Topic-items#uo-dropitem) · [English](EN-UO-Topic-items#uo-dropitem) · [Deutsch](DE-UO-Topic-items#uo-dropitem) · [Français](FR-UO-Topic-items#uo-dropitem) · [Italiano](IT-UO-Topic-items#uo-dropitem) · [Español](ES-UO-Topic-items#uo-dropitem) · [繁體中文](ZH-TW-UO-Topic-items#uo-dropitem) · [日本語](JA-UO-Topic-items#uo-dropitem) · [한국어](KO-UO-Topic-items#uo-dropitem)

<a name="uo-dropitem-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.DropItem(object? arg0, object? arg1, object? arg2, object? arg3);
```

Скидає предмет, раніше успішно взятий Drag/DragItem у тому же runtime.

<a name="uo-dropitem-параметри"></a>
### Параметри

- `MoveIntoID` - Serial призначення, backpack або встановлене ім'я AddObject. Число 0 означає землю. Використовуйте backpack, а не self: цей низькорівневий аргумент дозволяє self у serial персонажа.
- `X` - Для контейнера - місце всередині гампа (-1/65535 автоматично); для землі – світова X.
- `Y` - Для контейнера - місце всередині гампа (-1/65535 автоматично); для землі – світова Y.
- `Z` - Висота скидання; у контейнері зазвичай 0, на землі фактична Z точки.

<a name="uo-dropitem-повернене-значення"></a>
### Повернене значення

int 1 - скидання відправлено і курсор відзначений Dropped; 0 — не було успішного DragItem, курсор змінився/недоступний або призначення неприпустиме. Метадату object? сумісності не змінює цей результат. Це не кількість і не serial.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-dropitem-поведінка"></a>
### Поведінка

- Потрібні всі чотири аргументи. Цей варіант не бере предмет наново; Drop і MoveItem виконують повне перенесення по serial.
- Перевіряється, що утримується саме предмет, запам'ятаний цим runtime. Чужий чи вручну взятий предмет нічого не винні скидатися випадково.
- Після надсилання пам'ять захоплення очищається. Встановлений GrabDelay додає паузу у потоці скрипту. Серверна відмова можлива після повернення.

<a name="uo-dropitem-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-dropitem-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.DropItem("backpack", -1, -1, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-dropitem-1-автоматичне-місце-в-рюкзаку--прямий-скрипт"></a>
#### 1. Автоматичне місце в рюкзаку – прямий скрипт

**Параметри та порядок виконання:**

- MoveIntoID=backpack, X/Y=-1, Z=0.
- Перевіряється успішне захоплення до скидання.

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dropitem-2-місце-всередині-скрині---функція-сценарію"></a>
#### 2. Місце всередині скрині - функція сценарію

**Параметри та порядок виконання:**

- chest заданий через AddObject. X = 60 / Y = 70 - координати в його гампі.
- amount=10 відноситься до Drag, у DropItem власної кількості немає.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Drag("loot", 10)))
    {
        var ok = UO.DropItem("chest", 60, 70, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dropitem-3-покласти-на-землю-під-персонажем--клас-сценарію"></a>
#### 3. Покласти на землю під персонажем – клас сценарію

**Параметри та порядок виконання:**

- MoveIntoID=0 явно вибирає землю.
- X/Y/Z – точка світу, а не координати контейнера.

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
        var z = UO.GetZ();
        if (Truth(UO.DragItem("loot", 0)))
        {
            var ok = UO.DropItem(0, x, y, z);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-dye"></a>
## UO.Dye

[Українська](UO-Topic-items#uo-dye) · [Русский](RU-UO-Topic-items#uo-dye) · [English](EN-UO-Topic-items#uo-dye) · [Deutsch](DE-UO-Topic-items#uo-dye) · [Français](FR-UO-Topic-items#uo-dye) · [Italiano](IT-UO-Topic-items#uo-dye) · [Español](ES-UO-Topic-items#uo-dye) · [繁體中文](ZH-TW-UO-Topic-items#uo-dye) · [日本語](JA-UO-Topic-items#uo-dye) · [한국어](KO-UO-Topic-items#uo-dye)

<a name="uo-dye-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Dye(object? arg0);
void UO.Dye(object? arg0, object? arg1);
```

Використовує переданий предмет фарбування; при другому аргументі заздалегідь ставить об'єктну UO.Wait-target.

<a name="uo-dye-параметри"></a>
### Параметри

- `dyeObject` — Serial об'єкта або підтримуване ім'я self/backpack/lasttarget/збереженого об'єкта; числові рядки та 0x-рядки дозволяються runtime.
- `target` — Необов'язковий об'єкт/serial наступної мети. Без другого аргументу нову мету не ставлять.

<a name="uo-dye-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="uo-dye-поведінка"></a>
### Поведінка

- Двохаргументна форма спочатку викликає WaitTargetObject(target), потім UseObject(dyeObject). Форма з одним аргументом лише використовує предмет. Це відправлення дій; колір, право забарвлення та результат визначаються сервером.

<a name="uo-dye-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-dye-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.Dye");
UO.Dye(UO.LastObject());
```

<a name="uo-dye-1-використовувати-предмет-фарбування--прямий-скрипт"></a>
#### 1. Використовувати предмет фарбування – прямий скрипт

**Параметри та порядок виконання:**

- Одноаргументний виклик не ставить за мету.

```csharp
var dye = UO.LastObject();
if (Truth(UO.Exists(dye)))
{
    UO.Dye(dye);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dye-2-пофарбувати-вибрану-мету---функція-сценарію"></a>
#### 2. Пофарбувати вибрану мету - функція сценарію

**Параметри та порядок виконання:**

- Target ставиться перед подвійним клацанням по dye.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var dye = UO.LastObject();
    var target = UO.LastTarget();
    if (Truth(UO.Exists(dye)) && Truth(UO.Exists(target)))
    {
        UO.Dye(dye, target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dye-3-збережені-імена--клас-сценарію"></a>
#### 3. Збережені імена – клас сценарію

**Параметри та порядок виконання:**

- Приклад використовує попередньо збережені імена dye та cloth.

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
        if (Truth(UO.Exists("dye")) && Truth(UO.Exists("cloth")))
        {
            UO.Dye("dye", "cloth");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-easyobject"></a>
## UO.EasyObject

[Українська](UO-Topic-items#uo-easyobject) · [Русский](RU-UO-Topic-items#uo-easyobject) · [English](EN-UO-Topic-items#uo-easyobject) · [Deutsch](DE-UO-Topic-items#uo-easyobject) · [Français](FR-UO-Topic-items#uo-easyobject) · [Italiano](IT-UO-Topic-items#uo-easyobject) · [Español](ES-UO-Topic-items#uo-easyobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-easyobject) · [日本語](JA-UO-Topic-items#uo-easyobject) · [한국어](KO-UO-Topic-items#uo-easyobject)

<a name="uo-easyobject-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.EasyObject(object? arg0);
void UO.EasyObject(object? arg0, object? arg1);
```

Зберігає ім'я об'єкта без інтерактивного запиту target.

<a name="uo-easyobject-параметри"></a>
### Параметри

- `name` — Ім'я запису runtime Objects, що перетворюється на string.
- `object` — Необов'язковий serial/посилання. Без нього зберігається GetLastObject.

<a name="uo-easyobject-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="uo-easyobject-поведінка"></a>
### Поведінка

- State.Objects.Set замінює запис імені. Одноаргументна форма використовує останній використаний об'єкт, а не LastTarget. Наявність об'єкта у світі окремо не перевіряється цією гілкою.

<a name="uo-easyobject-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-easyobject-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.EasyObject");
UO.EasyObject("last-used");
```

<a name="uo-easyobject-1-зберегти-останній-обєкт--прямий-сценарій"></a>
#### 1. Зберегти останній об'єкт — прямий сценарій

**Параметри та порядок виконання:**

- Ім'я отримує поточний LastObject.

```csharp
UO.EasyObject("last-used");
```

<a name="uo-easyobject-2-зберегти-себе--функція-сценарію"></a>
#### 2. Зберегти себе – функція сценарію

**Параметри та порядок виконання:**

- Двоххаргументна форма зберігає переданий serial.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.EasyObject("me", UO.Self());
    return null;
}
```

<a name="uo-easyobject-3-видалити-тимчасовий-запис---клас-сценарію"></a>
#### 3. Видалити тимчасовий запис - клас сценарію

**Параметри та порядок виконання:**

- Forget видаляє лише збережений зв'язок імені.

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
        UO.EasyObject("temporary", UO.Self());
        UO.Forget("temporary");
        return null;
    }
}
```

---

<a name="uo-emptycontainer"></a>
## UO.EmptyContainer

[Українська](UO-Topic-items#uo-emptycontainer) · [Русский](RU-UO-Topic-items#uo-emptycontainer) · [English](EN-UO-Topic-items#uo-emptycontainer) · [Deutsch](DE-UO-Topic-items#uo-emptycontainer) · [Français](FR-UO-Topic-items#uo-emptycontainer) · [Italiano](IT-UO-Topic-items#uo-emptycontainer) · [Español](ES-UO-Topic-items#uo-emptycontainer) · [繁體中文](ZH-TW-UO-Topic-items#uo-emptycontainer) · [日本語](JA-UO-Topic-items#uo-emptycontainer) · [한국어](KO-UO-Topic-items#uo-emptycontainer)

<a name="uo-emptycontainer-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.EmptyContainer(object? arg0);
int UO.EmptyContainer(object? arg0, object? arg1);
int UO.EmptyContainer(object? arg0, object? arg1, object? arg2);
```

Переносить весь прямий вміст скрині, сумки або трупа у заданий контейнер. Перший параметр завжди затримка у мілісекундах. Якщо джерело не вказано, з'являється локальний приціл: виберіть вихідний контейнер. За замовчуванням — рюкзак поточного персонажа.

<a name="uo-emptycontainer-параметри"></a>
### Параметри

- `delay` — Перший обов'язковий параметр: затримка між переносами в мілісекундах. Наприклад 350 - 0,35 секунди. Використовуються цілі значення; негативні наводяться до 0. GrabDelay окремо до цієї затримки не додається. Остання пауза зберігається, щоб наступний рядок не обганяв останній запит.
- `source` — Другий необов'язковий параметр: serial вихідного контейнера, числове/hex-рядок або збережене ім'я об'єкта. Підтримуються lastobject, lastcontainer, lasttarget, lastcorpse, backpack/my. Якщо параметр відсутній або дорівнює 0, з'являється приціл. Виберіть предмет-контейнер чи труп; Esc скасовує дію.
- `destination` — третій необов’язковий параметр: serial або збережене ім’я контейнера призначення. backpack/self/my вибирають рюкзак персонажа. receiving/catchbag вибирають установлений SetCatchBag контейнер (або рюкзак, якщо його не встановлено). lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus допустимі, якщо визначають доступний контейнер. Невідомий або не встановлений псевдонім спричиняє помилку. Якщо параметр не вказано, використовується рюкзак; налаштування receiving container не підміняє цей вибір. Контейнер призначення має існувати й відрізнятися від source. Земля/0 тут не є допустимим контейнером призначення.

<a name="uo-emptycontainer-повернене-значення"></a>
### Повернене значення

int: 1, якщо джерело було непустим і для кожного вибраного прямого предмета вдалося надіслати запит перенесення; 0 при порожньому джерелі, скасуванні прицілу, неправильному призначенні, тайм-ауті завантаження або частковій/повній невдачі відправки. Це результат запитів клієнта, не гарантія підтвердженого спустошення сервером.

<a name="uo-emptycontainer-поведінка"></a>
### Поведінка

- Точні форми: "EmptyContainer"(delay), "EmptyContainer"(delay, source), "EmptyContainer"(delay, source, destination). В ігровому чаті зі стандартним префіксом: emptycontainer 350; із скрипту: UO.EmptyContainer(350).
- При виборі прицілом команда чекає на вибір, скасування або аварійну зупинку. Клієнт продовжує оновлювати зображення та мережу. Esc не надсилає переносів, не використовує старий об'єкт і повертає 0. Якщо інший приціл замінив цей вибір, дія також скасовується.
- Якщо вміст ще не завантажений, клієнт відкриває джерело і чекає на відповідь сервера до 3000 мс. Прихований від клієнта вміст неможливо перенести без отримання сервера. Недоступна/занадто скриня або заборона сервера призводять до невдачі, а не до вибору іншого контейнера.
- Після отримання даних створюється перелік прямих предметів. Кожен стек переноситься повністю, за одним запитом захоплення та скидання. Вкладена сумка переноситься повністю; її вміст окремо не перебирається. Нові предмети, додані пізніше, не входять до поточного списку.
- Перед кожним запитом повторно перевіряється, що предмет у вихідному контейнері. Не можна вкласти контейнер у себе чи власного нащадка. Якщо курсор зайнятий іншим предметом, команда не скидає його з вашого імені.
- Відсутній контейнер призначення не замінюється на рюкзак. Результат 1 не означає, що сервер вжив усіх дій: за потреби перевірте вміст після оновлення сервера. Аварійна зупинка перериває очікування; вже надіслані дії не відкочуються.
- Невідоме збережене ім'я або неприпустимий формат аргументу викликає помилку API, а не повернення 0. Відрізняйте це від коректного serial відсутнього об'єкта: йому операція повертає 0.

<a name="uo-emptycontainer-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-emptycontainer-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.EmptyContainer(350);
UO.Print("EmptyContainer: " + Convert.ToString(result));
```

<a name="uo-emptycontainer-1-вибрати-скриню-чи-труп-прицілом-та-перенести-до-рюкзака--прямий-скрипт"></a>
#### 1. Вибрати скриню чи труп прицілом та перенести до рюкзака — прямий скрипт

**Параметри та порядок виконання:**

- Єдиний параметр delay = 350 задає інтервал 350 мс. source відсутня, тому з'являється приціл.
- destination також відсутня: вміст у рюкзак персонажа. Вибирайте сам контейнер/труп, а не один предмет усередині нього.
- sent отримує 1 або 0. Значення 0 поєднує скасування, порожнечу та невдачу; Подробиці також дивіться у журналі.

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-emptycontainer-2-з-відомої-скрині-до-рюкзака-без-прицілу--функція-сценарію"></a>
#### 2. З відомої скрині до рюкзака без прицілу — функція сценарію

**Параметри та порядок виконання:**

- delay=350; source - реальний serial скрині, замініть зразковий ID своїм. Приціл не з'являється.
- Третій параметр не вказано, тому destination=backpack. Всі типи прямих предметів та повні стеки включаються до перенесення.
- Print виводить клієнтський результат надсилання, не кількість предметів і не підтвердження сервера.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var source = "0x40001234";
    var sent = UO.EmptyContainer(350, source);
    UO.Print("Client request result: " + Convert.ToString(sent));
    return null;
}
```

<a name="uo-emptycontainer-3-між-двома-вибраними-контейнерами-клас-сценарію"></a>
#### 3. Між двома вибраними контейнерами клас сценарію

**Параметри та порядок виконання:**

- AddObject з одним параметром пропонує вибрати об'єкт та зберігає його ім'я. Два вибори виконуються послідовно.
- У EmptyContainer delay = 350; source=source_bag; destination=destination_bag. Третій параметр ставить конкретну сумку замість рюкзака.
- Імена повинні вказувати на різні контейнери. Скасований AddObject видаляє колишнє значення свого імені, тому стара сумка не використовується випадково.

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
        UO.Print("Select source");
        UO.AddObject("source_bag");
        UO.Print("Select destination");
        UO.AddObject("destination_bag");
        var sent = UO.EmptyContainer(350, "source_bag", "destination_bag");
        UO.Print("Client request result: " + Convert.ToString(sent));
        return null;
    }
}
```

<a name="uo-emptycontainer-4-з-останнього-відкритого-контейнера-в-задану-скриню---прямий-скрипт"></a>
#### 4. З останнього відкритого контейнера в задану скриню - прямий скрипт

**Параметри та порядок виконання:**

- delay = 500 - інтервал півсекунди. source=lastcontainer — останній контейнер, відкритий сервером цього клієнта.
- destination — явний ID вашої скрині; замініть приклад. lastcontainer та lastobject мають різний зміст: останній відкритий контейнер та останній використаний об'єкт.
- Перед запуском переконайтеся, що останнім відкрили саме джерело. Перенесення не відкриває його вкладені сумки рекурсивно.

```csharp
var destination = "0x40005678";
UO.EmptyContainer(500, "lastcontainer", destination);
```

<a name="uo-emptycontainer-5-вибрати-джерело-прицілом-призначення-вказати-заздалегідь--функція-сценарію"></a>
#### 5. Вибрати джерело прицілом, призначення вказати заздалегідь – функція сценарію

**Параметри та порядок виконання:**

- delay = 350; source=0 спеціально викликає приціл, зберігаючи можливість передати третій параметр.
- destination=storage вказує на заздалегідь збережену скриню. Після вибору джерела вміст переноситься туди.
- Esc повертає sent=0 без перенесення. Якщо storage невідомий або немає, інший контейнер автоматично не вибирається.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddObject("storage", "0x40005678");
    var sent = UO.EmptyContainer(350, 0, "storage");
    return null;
}
```

---

<a name="uo-exists"></a>
## UO.Exists

[Українська](UO-Topic-items#uo-exists) · [Русский](RU-UO-Topic-items#uo-exists) · [English](EN-UO-Topic-items#uo-exists) · [Deutsch](DE-UO-Topic-items#uo-exists) · [Français](FR-UO-Topic-items#uo-exists) · [Italiano](IT-UO-Topic-items#uo-exists) · [Español](ES-UO-Topic-items#uo-exists) · [繁體中文](ZH-TW-UO-Topic-items#uo-exists) · [日本語](JA-UO-Topic-items#uo-exists) · [한국어](KO-UO-Topic-items#uo-exists)

<a name="uo-exists-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Exists(object? arg0);
```

Перевіряє наявність невидаленого об’єкта в локальному світі клієнта.

<a name="uo-exists-параметри"></a>
### Параметри

- `id` — Обов'язковий serial/ID конкретного об'єкта: int, hex-рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відкриває.
- `ObjID` — Обов'язковий serial/ID конкретного об'єкта: int, hex-рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відкриває.

<a name="uo-exists-повернене-значення"></a>
### Повернене значення

int 1 - serial зараз дозволяється в завантажений предмет або mobile. int 0 - об'єкт невідомий клієнту, видалений або аліас не встановлений. Це не відповідь сервера про існування об'єкта: предмет поза видимою областю може існувати на сервері і давати 0 тут.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-exists-поведінка"></a>
### Поведінка

- Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.
- Результат відноситься до моменту читання. Після UO.Wait або іншої дії об'єкт та його прапори можуть змінитися.

<a name="uo-exists-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-exists-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Exists("backpack");
UO.Print("Exists: " + Convert.ToString(result));
```

<a name="uo-exists-1-перевірити-чи-доступний-рюкзак--прямий-скрипт"></a>
#### 1. Перевірити, чи доступний рюкзак — прямий скрипт

**Параметри та порядок виконання:**

- Аргумент backpack - аліас serial рюкзак власного персонажа.
- 1 не означає, що вміст рюкзака вже повністю отриманий або він відкритий.

```csharp
var present = UO.Exists("backpack");
if (Truth(present))
{
    UO.Print("Backpack is loaded");
}
else
{
    UO.Print("Backpack is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-exists-2-повторно-перевірити-збережений-serial---функція-сценарію"></a>
#### 2. Повторно перевірити збережений serial - функція сценарію

**Параметри та порядок виконання:**

- target зберігає конкретний serial. Нове значення lasttarget не підмінить його.
- Після паузи 500 мс об'єкт міг залишити видимість, тому перевірка виконується заново.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    await Delay(500);
    if (Truth(UO.Exists(target)))
    {
        UO.Print(UO.GetName(target));
    }
    else
    {
        UO.Print("Saved target is no longer loaded");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-exists-3-відрізнити-форматування-id-від-наявності-обєкта---клас-сценарію"></a>
#### 3. Відрізнити форматування ID від наявності об'єкта - клас сценарію

**Параметри та порядок виконання:**

- GetSerial форматує число 1073746484 як 0x40001234, навіть якщо об'єкта немає.
- Тільки наступна перевірка повідомляє про наявність цього serial у поточному локальному світі.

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
        var serial = UO.GetSerial("1073746484");
        UO.Print("Serial: " + serial);
        var present = UO.Exists(serial);
        UO.Print("Present 1/0: " + Convert.ToString(present));
        return null;
    }
}
```

---

<a name="uo-forget"></a>
## UO.Forget

[Українська](UO-Topic-items#uo-forget) · [Русский](RU-UO-Topic-items#uo-forget) · [English](EN-UO-Topic-items#uo-forget) · [Deutsch](DE-UO-Topic-items#uo-forget) · [Français](FR-UO-Topic-items#uo-forget) · [Italiano](IT-UO-Topic-items#uo-forget) · [Español](ES-UO-Topic-items#uo-forget) · [繁體中文](ZH-TW-UO-Topic-items#uo-forget) · [日本語](JA-UO-Topic-items#uo-forget) · [한국어](KO-UO-Topic-items#uo-forget)

<a name="uo-forget-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Forget(object? arg0);
```

Без повідомлення видаляє збережене ім'я Runtime Objects.

<a name="uo-forget-параметри"></a>
### Параметри

- `name` — Ім'я запису, що перетворюється на string.

<a name="uo-forget-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="uo-forget-поведінка"></a>
### Поведінка

- Гілка викликає state.Objects.Remove. На відміну від DeleteObject, ця форма не друкує підтвердження та не повідомляє про відсутнє ім'я. Об'єкт ігрового світу не видаляється.

<a name="uo-forget-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-forget-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.Forget");
UO.Forget("temporary");
```

<a name="uo-forget-1-видалити-тимчасове-імя--прямий-скрипт"></a>
#### 1. Видалити тимчасове ім'я – прямий скрипт

**Параметри та порядок виконання:**

- Видаляється лише зв'язок імені з serial.

```csharp
UO.EasyObject("temporary",UO.Self());
UO.Forget("temporary");
```

<a name="uo-forget-2-відсутнє-імя--функція-сценарію"></a>
#### 2. Відсутнє ім'я – функція сценарію

**Параметри та порядок виконання:**

- Відсутнє ім'я не допускається.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Forget("missing-example-name");
    return null;
}
```

<a name="uo-forget-3-імя-зі-змінної--клас-сценарію"></a>
#### 3. Ім'я зі змінної – клас сценарію

**Параметри та порядок виконання:**

- Видалення відноситься до точного рядка name.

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
        var name = "temporary";
        UO.EasyObject(name, UO.Self());
        UO.Forget(name);
        return null;
    }
}
```

---

<a name="uo-getaltname"></a>
## UO.GetAltName

[Українська](UO-Topic-items#uo-getaltname) · [Русский](RU-UO-Topic-items#uo-getaltname) · [English](EN-UO-Topic-items#uo-getaltname) · [Deutsch](DE-UO-Topic-items#uo-getaltname) · [Français](FR-UO-Topic-items#uo-getaltname) · [Italiano](IT-UO-Topic-items#uo-getaltname) · [Español](ES-UO-Topic-items#uo-getaltname) · [繁體中文](ZH-TW-UO-Topic-items#uo-getaltname) · [日本語](JA-UO-Topic-items#uo-getaltname) · [한국어](KO-UO-Topic-items#uo-getaltname)

<a name="uo-getaltname-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetAltName(object? arg0);
```

Читає відомий клієнту титул персонажа: наприклад, професію чи підпис після імені.

<a name="uo-getaltname-параметри"></a>
### Параметри

- `ObjID` — Обов'язковий serial/ID об'єкта, не type і не cliloc. Допускається int, десятковий/hex-рядок, self, backpack, lasttarget, finditem або ім'я AddObject. 0 означає відсутність об'єкта.

<a name="uo-getaltname-повернене-значення"></a>
### Повернене значення

string – текст поля Title у Mobile. Порожній рядок, якщо титул невідомий, об'єкт не є персонажем або ID відсутній. Це не serial, не повне ім'я та не масив властивостей. GetAltName використовує те саме поле, що GetTitle.

<a name="uo-getaltname-поведінка"></a>
### Поведінка

- Сам виклик читає локальні дані, не чекає на сервер і не відправляє одиночний клік. Для запиту імені/титулу використовуйте ClickOnObject окремо; відповідь приходить асинхронно.
- Порожній рядок допустимий і у існуючого персонажа. Перевірка Exists відповідає на інше питання – чи завантажено об'єкт.
- У цій реалізації альтернативне ім'я зіставлено полю Title персонажа.

<a name="uo-getaltname-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getaltname-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetAltName("self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getaltname-1-титул-свого-персонажа---прямий-скрипт"></a>
#### 1. Титул свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- ObjID = self - персонаж поточного клієнта.
- title містить лише титул; порожнє поле не означає помилку скрипта.

```csharp
var title = UO.GetAltName("self");
UO.Print(title);
```

<a name="uo-getaltname-2-перевірити-вибраного-персонажа--функція-сценарію"></a>
#### 2. Перевірити вибраного персонажа – функція сценарію

**Параметри та порядок виконання:**

- ObjID = id - serial останньої мети. GetName та титул читаються окремо.
- Ціль-предмет не має поля Title і дасть порожній рядок.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)))
    {
        var title = UO.GetAltName(id);
        if (Truth(title != ""))
        {
            UO.Print(UO.GetName(id) + " " + title);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getaltname-3-запросити-імя-перед-читанням--клас-сценарію"></a>
#### 3. Запросити ім'я перед читанням – клас сценарію

**Параметри та порядок виконання:**

- 350 - приклад паузи в мілісекундах після одиночного кліка; це не параметр getter.
- Сервер може відповісти пізніше або не передати титул. Зберігайте обробку порожнього рядка.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ClickOnObject(id);
            UO.Wait(350);
            UO.Print(UO.GetAltName(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getcolor"></a>
## UO.GetColor

[Українська](UO-Topic-items#uo-getcolor) · [Русский](RU-UO-Topic-items#uo-getcolor) · [English](EN-UO-Topic-items#uo-getcolor) · [Deutsch](DE-UO-Topic-items#uo-getcolor) · [Français](FR-UO-Topic-items#uo-getcolor) · [Italiano](IT-UO-Topic-items#uo-getcolor) · [Español](ES-UO-Topic-items#uo-getcolor) · [繁體中文](ZH-TW-UO-Topic-items#uo-getcolor) · [日本語](JA-UO-Topic-items#uo-getcolor) · [한국어](KO-UO-Topic-items#uo-getcolor)

<a name="uo-getcolor-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.GetColor();
string UO.GetColor(object? arg0);
```

Читає hue об'єкта і форматує його як шістнадцятковий рядок.

<a name="uo-getcolor-параметри"></a>
### Параметри

- `id` — Serial/ID об'єкта, а не graphic/type. Число, hex-рядок, стандартне ім'я self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse або ім'я AddObject. Аліас має бути встановлений; існування перевіряється Exists. У зареєстрованій формі без аргументів використається self.

<a name="uo-getcolor-повернене-значення"></a>
### Повернене значення

string виду "0x0481" - код hue/колір, чотири hex-цифри після 0x. Для відсутнього об'єкта повертається "0x0000"; цей же код буває біля незабарвленого предмета. Колір не є graphic/type або унікальним serial.

<a name="uo-getcolor-поведінка"></a>
### Поведінка

- Читаються останні дані, які вже відомі клієнту; запит на оновлення серверу не надсилається.
- Невідомий об'єкт та ще не отримана властивість можуть мати нульове/порожнє значення. Перевіряйте Exists та умови конкретної дії.

<a name="uo-getcolor-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getcolor-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetColor("lastobject");
UO.Print("GetColor: " + Convert.ToString(result));
```

<a name="uo-getcolor-1-дізнатись-колір-останнього-предмета--прямий-скрипт"></a>
#### 1. Дізнатись колір останнього предмета — прямий скрипт

**Параметри та порядок виконання:**

- id=lastobject - останній використаний об'єкт.
- Результат вже є hex-рядком і не потребує Int2Hex.

```csharp
var hue = UO.GetColor("lastobject");
UO.Print(hue);
```

<a name="uo-getcolor-2-шукати-предмет-того-ж-кольору--функція-сценарію"></a>
#### 2. Шукати предмет того ж кольору – функція сценарію

**Параметри та порядок виконання:**

- type та hue - різні ознаки зразка; FindType приймає обидва hex-подання.
- match - знайдений serial або порожній рядок. Колір не замінює type.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sample = UO.GetSerial("lastobject");
    if (Truth(UO.Exists(sample)))
    {
        var type = UO.GetGraphic(sample);
        var hue = UO.GetColor(sample);
        var match = UO.FindType(type, hue, "backpack");
        UO.Print(match);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getcolor-3-перекласти-hue-на-ціле-для-порівняння--клас-сценарію"></a>
#### 3. Перекласти hue на ціле для порівняння — клас сценарію

**Параметри та порядок виконання:**

- GetColor читає self; Hex2Int перетворює hex-текст на int.
- Нульовий hue сам по собі не повідомляє, чи є персонаж у світі.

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
        var hue = UO.Hex2Int(UO.GetColor("self"));
        if (Truth(hue == 0))
        {
            UO.Print("Hue is zero");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getflags"></a>
## UO.GetFlags

[Українська](UO-Topic-items#uo-getflags) · [Русский](RU-UO-Topic-items#uo-getflags) · [English](EN-UO-Topic-items#uo-getflags) · [Deutsch](DE-UO-Topic-items#uo-getflags) · [Français](FR-UO-Topic-items#uo-getflags) · [Italiano](IT-UO-Topic-items#uo-getflags) · [Español](ES-UO-Topic-items#uo-getflags) · [繁體中文](ZH-TW-UO-Topic-items#uo-getflags) · [日本語](JA-UO-Topic-items#uo-getflags) · [한국어](KO-UO-Topic-items#uo-getflags)

<a name="uo-getflags-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetFlags(object? arg0);
```

Читає бітову маску Entity.Flags з відомого локального об'єкта.

<a name="uo-getflags-параметри"></a>
### Параметри

- `id` — Serial об'єкта або підтримуване ім'я self/backpack/lasttarget/збереженого об'єкта; числові рядки та 0x-рядки дозволяються runtime.

<a name="uo-getflags-повернене-значення"></a>
### Повернене значення

int - вихідна Entity.Flags. Невідомий/відсутній Entity повертає 0; це маска, а чи не логічний результат.

<a name="uo-getflags-поведінка"></a>
### Поведінка

- GetObject дозволяє посилання, потім bridge.World.Get читає Entity.Flags на ігровому потоці. Нульове значення може означати об'єкт без прапорів чи відсутність моделі; Exists відокремлює ці випадки. Команда не вимагає оновлення статусу.

<a name="uo-getflags-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getflags-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetFlags("self");
UO.Print("GetFlags: " + Convert.ToString(result));
```

<a name="uo-getflags-1-прапори-себе--прямий-скрипт"></a>
#### 1. Прапори себе – прямий скрипт

**Параметри та порядок виконання:**

- Виводиться маска поточного персонажа.

```csharp
var flags = UO.GetFlags("self");
UO.Print(Convert.ToString(flags));
```

<a name="uo-getflags-2-прапори-відомої-мети--функція-сценарію"></a>
#### 2. Прапори відомої мети – функція сценарію

**Параметри та порядок виконання:**

- Перевірка Exists вирізняє відсутню модель.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.LastTarget();
    if (Truth(UO.Exists(id)))
    {
        var flags = UO.GetFlags(id);
        UO.Print(Convert.ToString(flags));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getflags-3-відсутній-serial--клас-сценарію"></a>
#### 3. Відсутній serial – клас сценарію

**Параметри та порядок виконання:**

- Нульовий serial зазвичай не відповідає Entity і повертає 0.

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
        var flags = UO.GetFlags(0);
        UO.Print(Convert.ToString(flags));
        return null;
    }
}
```

---

<a name="uo-getgraphic"></a>
## UO.GetGraphic

[Українська](UO-Topic-items#uo-getgraphic) · [Русский](RU-UO-Topic-items#uo-getgraphic) · [English](EN-UO-Topic-items#uo-getgraphic) · [Deutsch](DE-UO-Topic-items#uo-getgraphic) · [Français](FR-UO-Topic-items#uo-getgraphic) · [Italiano](IT-UO-Topic-items#uo-getgraphic) · [Español](ES-UO-Topic-items#uo-getgraphic) · [繁體中文](ZH-TW-UO-Topic-items#uo-getgraphic) · [日本語](JA-UO-Topic-items#uo-getgraphic) · [한국어](KO-UO-Topic-items#uo-getgraphic)

<a name="uo-getgraphic-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.GetGraphic();
string UO.GetGraphic(object? arg0);
```

Читає graphic предмет або body персонаж і повертає його в шістнадцятковому тексті.

<a name="uo-getgraphic-параметри"></a>
### Параметри

- `id` — Serial конкретного об'єкта або аліас, що дозволяється, наприклад "self", "backpack", "lasttarget" або ім'я, збережене AddObject. Graphic/type сюди не передається. У формі без аргументів використовується self.

<a name="uo-getgraphic-повернене-значення"></a>
### Повернене значення

string виду "0x0EED" - графічний type/body об'єкта. Це не унікальний ID/serial. Для невідомого об'єкта bridge повертає graphic 0, який форматується як 0x0000. Команда не повертає true/false.

<a name="uo-getgraphic-поведінка"></a>
### Поведінка

- Команда читає локальні дані клієнта. Вона не надсилає target і не змінює об'єкт на сервері.
- Число 0 може бути допустимим значенням даних. Відсутність об'єкта перевіряйте Exists(serial), а чи не лише значенням його властивості.

<a name="uo-getgraphic-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getgraphic-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetGraphic();
UO.Print("GetGraphic: " + Convert.ToString(result));
```

<a name="uo-getgraphic-1-перевірити-type-знайденого-предмета--прямий-скрипт"></a>
#### 1. Перевірити type знайденого предмета – прямий скрипт

**Параметри та порядок виконання:**

- FindType отримує type золота та повертає serial.
- GetGraphic(serial) повертає текст "0x0EED"; змінні item та graphic мають різний сенс.

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    var graphic = UO.GetGraphic(item);
    UO.Print("Graphic: " + graphic);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgraphic-2-прочитати-body-свого-персонажа--функція-сценарію"></a>
#### 2. Прочитати body свого персонажа – функція сценарію

**Параметри та порядок виконання:**

- Форма без аргументу використовує self.
- body — код зовнішнього вигляду персонажа, а чи не його serial.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var body = UO.GetGraphic();
    UO.Print("Body graphic: " + body);
    return null;
}
```

<a name="uo-getgraphic-3-передати-прочитаний-graphic-у-новий-пошук--клас-сценарію"></a>
#### 3. Передати прочитаний graphic у новий пошук – клас сценарію

**Параметри та порядок виконання:**

- lastobject - зразок; graphic — рядок hex, який FindType сприймає як type.
- -1 допускає будь-який колір, backpack задає область пошуку. sameType знову є serial.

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
        var graphic = UO.GetGraphic("lastobject");
        var sameType = UO.FindType(graphic, -1, "backpack");
        if (Truth(sameType != ""))
        {
            UO.Print("Matching serial: " + sameType);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getlayer"></a>
## UO.GetLayer

[Українська](UO-Topic-items#uo-getlayer) · [Русский](RU-UO-Topic-items#uo-getlayer) · [English](EN-UO-Topic-items#uo-getlayer) · [Deutsch](DE-UO-Topic-items#uo-getlayer) · [Français](FR-UO-Topic-items#uo-getlayer) · [Italiano](IT-UO-Topic-items#uo-getlayer) · [Español](ES-UO-Topic-items#uo-getlayer) · [繁體中文](ZH-TW-UO-Topic-items#uo-getlayer) · [日本語](JA-UO-Topic-items#uo-getlayer) · [한국어](KO-UO-Topic-items#uo-getlayer)

<a name="uo-getlayer-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.GetLayer();
string UO.GetLayer(object? arg0);
```

<a name="uo-getlayer-параметри"></a>
### Параметри

- `id` — Serial конкретного об'єкта або аліас, що дозволяється, наприклад "self", "backpack", "lasttarget" або ім'я, збережене AddObject. Graphic/type сюди не передається. У формі без аргументів використовується self.

<a name="uo-getlayer-повернене-значення"></a>
### Повернене значення

string - ім'я шару, наприклад "Rhand", "Lhand", "Hat", "Bpack" або "Mount". Повертається перше канонічне ім'я для номера шару, тому Helmet виводиться як "Hat", а Backpack як "Bpack". Нульовий шар, невідомий предмет або self дають "Invalid". Невідомий ненульовий номер форматується як "0xNN". Це не serial, не graphic та не висота Z.

<a name="uo-getlayer-поведінка"></a>
### Поведінка

- Команда читає локальні дані клієнта. Вона не надсилає target і не змінює об'єкт на сервері.
- Число 0 може бути допустимим значенням даних. Відсутність об'єкта перевіряйте Exists(serial), а чи не лише значенням його властивості.

<a name="uo-getlayer-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getlayer-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetLayer("backpack");
UO.Print("GetLayer: " + Convert.ToString(result));
```

<a name="uo-getlayer-1-визначити-шар-обєкта-в-правій-руці---прямий-скрипт"></a>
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

<a name="uo-getlayer-2-перевірити-імя-шару-рюкзака--функція-сценарію"></a>
#### 2. Перевірити ім'я шару рюкзака – функція сценарію

**Параметри та порядок виконання:**

- id="backpack" - serial рюкзак поточного персонажа.
- Перевіряється канонічне ім'я Bpack, а чи не аліас Backpack.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-getlayer-3-обробити-відсутність-екіпірування--клас-сценарію"></a>
#### 3. Обробити відсутність екіпірування – клас сценарію.

**Параметри та порядок виконання:**

- lastobject має бути актуальним аліасом предмета.
- Invalid означає нульовий шар. Саме собою це не доводить відсутність предмета: предмет у сумці теж не екіпірований.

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

---

<a name="uo-getlocked"></a>
## UO.GetLocked

[Українська](UO-Topic-items#uo-getlocked) · [Русский](RU-UO-Topic-items#uo-getlocked) · [English](EN-UO-Topic-items#uo-getlocked) · [Deutsch](DE-UO-Topic-items#uo-getlocked) · [Français](FR-UO-Topic-items#uo-getlocked) · [Italiano](IT-UO-Topic-items#uo-getlocked) · [Español](ES-UO-Topic-items#uo-getlocked) · [繁體中文](ZH-TW-UO-Topic-items#uo-getlocked) · [日本語](JA-UO-Topic-items#uo-getlocked) · [한국어](KO-UO-Topic-items#uo-getlocked)

<a name="uo-getlocked-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetLocked(object? arg0);
```

Перевіряє параліч mobile.

<a name="uo-getlocked-параметри"></a>
### Параметри

- `id` — Обов'язковий serial/ID конкретного об'єкта: int, hex-рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відкриває. Аргумент обов'язковий; для себе передайте self.
- `ObjID` — Обов'язковий serial/ID конкретного об'єкта: int, hex-рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відкриває. Аргумент обов'язковий; для себе передайте self.
- `MobID` — Обов'язковий serial/ID конкретного об'єкта: int, hex-рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відкриває. Аргумент обов'язковий; для себе передайте self.

<a name="uo-getlocked-повернене-значення"></a>
### Повернене значення

int 1 — завантажений mobile має ознаку IsParalyzed. int 0 — ознака відсутня, об'єкт не є mobile, невідомий чи видалений. Незважаючи на назву Locked, це не замок скрині, не закріпленість предмета та не будь-яка причина неможливості руху. Читається той самий прапор, що у Paralyzed.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-getlocked-поведінка"></a>
### Поведінка

- Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.
- Результат відноситься до моменту читання. Після UO.Wait або іншої дії об'єкт та його прапори можуть змінитися.
- Незважаючи на назву Locked, це не замок скрині, не закріпленість предмета та не будь-яка причина неможливості руху. Читається той самий прапор, що у Paralyzed.

<a name="uo-getlocked-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getlocked-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetLocked("self");
UO.Print("GetLocked: " + Convert.ToString(result));
```

<a name="uo-getlocked-1-перевірити-власний-стан--прямий-скрипт"></a>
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

<a name="uo-getlocked-2-перевірити-вибраного-mobile---функція-сценарію"></a>
#### 2. Перевірити вибраного mobile - функція сценарію

**Параметри та порядок виконання:**

- IsNpc виключає предмет та невідомий об'єкт. target зберігає один serial, а не живе посилання на змінний lasttarget.
- Результат відноситься до поля IsParalyzed. Дані оновлюються лише після отримання відповідного стану клієнтом.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-getlocked-3-порівняти-стан-до-та-після-паузи--клас-сценарію"></a>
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

---

<a name="uo-getname"></a>
## UO.GetName

[Українська](UO-Topic-items#uo-getname) · [Русский](RU-UO-Topic-items#uo-getname) · [English](EN-UO-Topic-items#uo-getname) · [Deutsch](DE-UO-Topic-items#uo-getname) · [Français](FR-UO-Topic-items#uo-getname) · [Italiano](IT-UO-Topic-items#uo-getname) · [Español](ES-UO-Topic-items#uo-getname) · [繁體中文](ZH-TW-UO-Topic-items#uo-getname) · [日本語](JA-UO-Topic-items#uo-getname) · [한국어](KO-UO-Topic-items#uo-getname)

<a name="uo-getname-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.GetName();
string UO.GetName(object? arg0);
```

Читає відоме клієнту ім'я предмета чи персонажа.

<a name="uo-getname-параметри"></a>
### Параметри

- `id` — Serial/ID об'єкта, а не graphic/type. Число, hex-рядок, стандартне ім'я self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse або ім'я AddObject. Аліас має бути встановлений; існування перевіряється Exists. У зареєстрованій формі без аргументів використається self.
- `ObjID` — Serial/ID об'єкта, а не graphic/type. Число, hex-рядок, стандартне ім'я self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse або ім'я AddObject. Аліас має бути встановлений; існування перевіряється Exists. У зареєстрованій формі без аргументів використається self.

<a name="uo-getname-повернене-значення"></a>
### Повернене значення

string - ім'я об'єкта. Невідомий об'єкт або ще не одержане ім'я дають порожній рядок "". Це не serial, не type і не повний список властивостей інструмента.

<a name="uo-getname-поведінка"></a>
### Поведінка

- Читаються останні дані, які вже відомі клієнту; запит на оновлення серверу не надсилається.
- Невідомий об'єкт та ще не отримана властивість можуть мати нульове/порожнє значення. Перевіряйте Exists та умови конкретної дії.

<a name="uo-getname-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getname-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetName();
UO.Print("GetName: " + Convert.ToString(result));
```

<a name="uo-getname-1-вивести-імя-персонажа---прямий-скрипт"></a>
#### 1. Вивести ім'я персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Без аргументу використається self.
- Результат – текст імені, його можна виводити безпосередньо.

```csharp
var name = UO.GetName();
UO.Print(name);
```

<a name="uo-getname-2-обробити-невідоме-імя-мети--функція-сценарію"></a>
#### 2. Обробити невідоме ім'я мети – функція сценарію

**Параметри та порядок виконання:**

- lasttarget - аліас об'єкта. GetName не відкриває новий target.
- Порожнє ім'я не доводить відсутність об'єкта: спочатку могла прийти інформація про serial без імені.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var name = UO.GetName("lasttarget");
    if (Truth(name == ""))
    {
        UO.Print("Name is not available");
    }
    else
    {
        UO.Print("Target: " + name);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getname-3-порівняти-імя-без-урахування-регістру---клас-сценарію"></a>
#### 3. Порівняти ім'я без урахування регістру - клас сценарію

**Параметри та порядок виконання:**

- ToLowerInvariant переводить рядок у нижній регістр для порівняння.
- Ім'я задає сервер і може бути локалізовано. Для відбору за графічним типом використовуйте FindType/GetGraphic.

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
        var name = UO.GetName("lastobject");
        if (Truth(Convert.ToString(name) == "gold"))
        {
            UO.Print("Known name matches");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getquantity"></a>
## UO.GetQuantity

[Українська](UO-Topic-items#uo-getquantity) · [Русский](RU-UO-Topic-items#uo-getquantity) · [English](EN-UO-Topic-items#uo-getquantity) · [Deutsch](DE-UO-Topic-items#uo-getquantity) · [Français](FR-UO-Topic-items#uo-getquantity) · [Italiano](IT-UO-Topic-items#uo-getquantity) · [Español](ES-UO-Topic-items#uo-getquantity) · [繁體中文](ZH-TW-UO-Topic-items#uo-getquantity) · [日本語](JA-UO-Topic-items#uo-getquantity) · [한국어](KO-UO-Topic-items#uo-getquantity)

<a name="uo-getquantity-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetQuantity(object? arg0);
```

Читає кількість одиниць у одному стеку предмета.

<a name="uo-getquantity-параметри"></a>
### Параметри

- `id` — Serial/ID об'єкта, а не graphic/type. Число, hex-рядок, стандартне ім'я self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse або ім'я AddObject. Аліас має бути встановлений; існування перевіряється Exists. У зареєстрованій формі без аргументів використається self. Для цієї команди id обов'язковий.
- `ObjID` — Serial/ID об'єкта, а не graphic/type. Число, hex-рядок, стандартне ім'я self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse або ім'я AddObject. Аліас має бути встановлений; існування перевіряється Exists. У зареєстрованій формі без аргументів використається self. Для цієї команди id обов'язковий.

<a name="uo-getquantity-повернене-значення"></a>
### Повернене значення

int – поле Amount конкретного предмета. Стек із 1000 одиниць зазвичай повертає 1000; одиночний предмет - 1. Для невідомого serial і персонажа повертається 0. Це не число дочірніх предметів скрині і не ліміт елементів команди MassMove.

<a name="uo-getquantity-поведінка"></a>
### Поведінка

- Читаються останні дані, які вже відомі клієнту; запит на оновлення серверу не надсилається.
- Невідомий об'єкт та ще не отримана властивість можуть мати нульове/порожнє значення. Перевіряйте Exists та умови конкретної дії.

<a name="uo-getquantity-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getquantity-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetQuantity("lastobject");
UO.Print("GetQuantity: " + Convert.ToString(result));
```

<a name="uo-getquantity-1-подивитися-розмір-знайденої-стопки---прямий-скрипт"></a>
#### 1. Подивитися розмір знайденої стопки - прямий скрипт

**Параметри та порядок виконання:**

- FindType шукає type золота будь-якого кольору в рюкзаку.
- gold містить один serial, тому amount відноситься тільки до одного знайденого стосу.

```csharp
var gold = UO.FindType(0x0EED, -1, "backpack");
if (Truth(gold != ""))
{
    var amount = UO.GetQuantity(gold);
    UO.Print("Units in this stack: " + Convert.ToString(amount));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getquantity-2-перевірити-мінімальну-кількість--функція-сценарію"></a>
#### 2. Перевірити мінімальну кількість – функція сценарію

**Параметри та порядок виконання:**

- id=sample - останній використаний предмет.
- 50 означає одиниці в даному стеку. Тут не підраховуються 50 окремих items.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sample = UO.GetSerial("lastobject");
    if (Truth(UO.Exists(sample)))
    {
        if (Truth(UO.GetQuantity(sample) >= 50))
        {
            UO.Print("At least 50 units in this item");
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getquantity-3-відрізнити-кількість-стопок-від-одиниць--клас-сценарію"></a>
#### 3. Відрізнити кількість стопок від одиниць – клас сценарію

**Параметри та порядок виконання:**

- FindCount відноситься до результатів останнього пошуку; GetQuantity - до одного serial.
- Числа можуть відрізнятися. MassMove quantity обмежує цілі items, включаючи стоси.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        var stacks = UO.FindCount();
        if (Truth(item != ""))
        {
            var units = UO.GetQuantity(item);
            UO.Print("Matching items: " + Convert.ToString(stacks));
            UO.Print("Units in selected item: " + Convert.ToString(units));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getserial"></a>
## UO.GetSerial

[Українська](UO-Topic-items#uo-getserial) · [Русский](RU-UO-Topic-items#uo-getserial) · [English](EN-UO-Topic-items#uo-getserial) · [Deutsch](DE-UO-Topic-items#uo-getserial) · [Français](FR-UO-Topic-items#uo-getserial) · [Italiano](IT-UO-Topic-items#uo-getserial) · [Español](ES-UO-Topic-items#uo-getserial) · [繁體中文](ZH-TW-UO-Topic-items#uo-getserial) · [日本語](JA-UO-Topic-items#uo-getserial) · [한국어](KO-UO-Topic-items#uo-getserial)

<a name="uo-getserial-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.GetSerial();
string UO.GetSerial(object? arg0);
```

Дозволяє ім'я об'єкта в його serial і форматує serial як hex-рядок.

<a name="uo-getserial-параметри"></a>
### Параметри

- `id` — Необов'язковий рядок: стандартний аліас, ім'я AddObject або числовий текст (десятковий/hex). Без аргументу використовується serial поточного персонажа.

<a name="uo-getserial-повернене-значення"></a>
### Повернене значення

string виду "0x40001234" - унікальний serial/ID об'єкта, вісім hex-цифр після 0x. Не дозволене ім'я дає "0x00000000". Це не type. Числовий текст форматується, навіть якщо такий об'єкт не завантажений; GetSerial сам по собі не перевіряє Exists.

<a name="uo-getserial-поведінка"></a>
### Поведінка

- Імена аліасів читаються з поточного стану скрипта/клієнта. Збережений рядок serial не змінюється автоматично, якщо аліас згодом вказує на інший об'єкт.

<a name="uo-getserial-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getserial-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetSerial();
UO.Print("GetSerial: " + Convert.ToString(result));
```

<a name="uo-getserial-1-отримати-id-свого-персонажа---прямий-скрипт"></a>
#### 1. Отримати ID свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Параметрів немає, вибрано self.
- serial - hex-рядок. Значення 0x00000000 означає відсутність serial персонажа.

```csharp
var serial = UO.GetSerial();
UO.Print(serial);
```

<a name="uo-getserial-2-безпечно-використовувати-останнє-обране-імя--функція-сценарію"></a>
#### 2. Безпечно використовувати останнє обране ім'я – функція сценарію

**Параметри та порядок виконання:**

- id="lasttarget" дозволяється у serial останньої мети.
- Exists перевіряє наявність об'єкта, GetName читає його відоме ім'я клієнта.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var serial = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(serial)))
    {
        UO.Print(UO.GetName(serial));
    }
    else
    {
        UO.Print("Target is not loaded");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getserial-3-порівняти-числові-уявлення---клас-сценарію"></a>
#### 3. Порівняти числові уявлення - клас сценарію

**Параметри та порядок виконання:**

- id - рядок з десятковим serial 1073746484.
- Результат 0x40001234 показує форматування. Це приклад числа; він не створює об’єкт і не гарантує його наявність.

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
        var serial = UO.GetSerial("1073746484");
        UO.Print(serial);
        return null;
    }
}
```

---

<a name="uo-gettooltip"></a>
## UO.GetTooltip

[Українська](UO-Topic-items#uo-gettooltip) · [Русский](RU-UO-Topic-items#uo-gettooltip) · [English](EN-UO-Topic-items#uo-gettooltip) · [Deutsch](DE-UO-Topic-items#uo-gettooltip) · [Français](FR-UO-Topic-items#uo-gettooltip) · [Italiano](IT-UO-Topic-items#uo-gettooltip) · [Español](ES-UO-Topic-items#uo-gettooltip) · [繁體中文](ZH-TW-UO-Topic-items#uo-gettooltip) · [日本語](JA-UO-Topic-items#uo-gettooltip) · [한국어](KO-UO-Topic-items#uo-gettooltip)

<a name="uo-gettooltip-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetTooltip(object? arg0);
```

Читає готовий текст властивостей об'єкта з OPL. GetTooltip та GetCliloc є синонімами.

<a name="uo-gettooltip-параметри"></a>
### Параметри

- `ObjID` — Обов'язковий serial/ID об'єкта, не type і не cliloc. Допускається int, десятковий/hex-рядок, self, backpack, lasttarget, finditem або ім'я AddObject. 0 означає відсутність об'єкта.

<a name="uo-gettooltip-повернене-значення"></a>
### Повернене значення

string - ім'я та текст властивостей, розділені перекладом рядка, або лише непуста частина. Порожній рядок при ObjID=0 або якщо властивості не отримані. Це готовий текст; числові ID cliloc та параметри повертає GetTooltipRec.

<a name="uo-gettooltip-поведінка"></a>
### Поведінка

- Якщо запис вже є в OPL, його текст повертається відразу. За відсутності запису надсилається запит властивостей і очікується відповідь до 200 мс з перевіркою кожні 10 мс. Пауза означає гарантоване отримання відповіді.
- Потрібний доступний об'єкт та підтримка властивостей сервером. Порожній результат не є доказом відсутності об'єкта: використовуйте окремо Exists.
- Текст може містити розмітку сервера. Чи не розбирайте числові властивості по позиції рядка; для цього використовуйте GetTooltipRec.

<a name="uo-gettooltip-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-gettooltip-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetTooltip("backpack");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gettooltip-1-властивості-предмета-в-рюкзаку--прямий-скрипт"></a>
#### 1. Властивості предмета в рюкзаку – прямий скрипт

**Параметри та порядок виконання:**

- FindType: золото 0x0EED, будь-який hue=-1, прямий вміст backpack. ObjID=item - знайдений serial.
- Результат getter – текст, а не кількість золота. Для кількості використовуйте FindCount(item).

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetTooltip(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettooltip-2-обробити-відсутність-відповіді--функція-сценарію"></a>
#### 2. Обробити відсутність відповіді – функція сценарію

**Параметри та порядок виконання:**

- ObjID=lasttarget має вказувати на потрібний об'єкт.
- Порожній рядок обробляється окремо; автоматично повторювати запит у нескінченному циклі не потрібно.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-gettooltip-3-зберегти-текст-до-наступної-дії--клас-сценарію"></a>
#### 3. Зберегти текст до наступної дії – клас сценарію

**Параметри та порядок виконання:**

- id та saved — окремі змінні: унікальний ID об'єкта та знімок його тексту.
- saved не зміниться автоматично, якщо властивості на сервері пізніше зміняться.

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
        var id = UO.GetSerial("lasttarget");
        var saved = UO.GetTooltip(id);
        UO.Print("Object: 0x" + Hex(id));
        UO.Print(saved);
        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

---

<a name="uo-gettooltiprec"></a>
## UO.GetTooltipRec

[Українська](UO-Topic-items#uo-gettooltiprec) · [Русский](RU-UO-Topic-items#uo-gettooltiprec) · [English](EN-UO-Topic-items#uo-gettooltiprec) · [Deutsch](DE-UO-Topic-items#uo-gettooltiprec) · [Français](FR-UO-Topic-items#uo-gettooltiprec) · [Italiano](IT-UO-Topic-items#uo-gettooltiprec) · [Español](ES-UO-Topic-items#uo-gettooltiprec) · [繁體中文](ZH-TW-UO-Topic-items#uo-gettooltiprec) · [日本語](JA-UO-Topic-items#uo-gettooltiprec) · [한국어](KO-UO-Topic-items#uo-gettooltiprec)

<a name="uo-gettooltiprec-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetTooltipRec(object? arg0);
```

Читає структуровані властивості: cliloc ID та параметри кожного запису OPL.

<a name="uo-gettooltiprec-параметри"></a>
### Параметри

- `ObjID` — Обов'язковий serial/ID об'єкта, не type і не cliloc. Допускається int, десятковий/hex-рядок, self, backpack, lasttarget, finditem або ім'я AddObject. 0 означає відсутність об'єкта.

<a name="uo-gettooltiprec-повернене-значення"></a>
### Повернене значення

Array - окремий знімок рядків властивостей. Кожен рядок дорівнює [clilocID:int, parameters:Array<string>]. rows[i][0] - номер локалізованого повідомлення, rows[i][1] - масив параметрів. ArrayLength(rows) - кількість властивостей; ArrayLength(parameters) — кількість параметрів однієї властивості. Порожній масив при ObjID = 0 або відсутності отриманих записів. Це не список ID предметів та не готовий текст.

<a name="uo-gettooltiprec-поведінка"></a>
### Поведінка

- Запис із кешу повертається одразу. За відсутності OPL запитуються властивості з очікуванням до 120 мс; скасування процедури перериває очікування. Відома порожня OPL не викликає очікування.
- Початкові службові табуляції пропускаються як у ClilocLoader. Порожні внутрішні характеристики зберігають позиції; число зберігається рядком для подальшої локалізації. Невідомі параметри дають порожній масив.
- Зміна поверненого масиву не змінює кеш клієнта. Для тексту використовуйте GetTooltip/GetCliloc; для перекладу одного рядка - GetClilocByID(clilocID, parameters).

<a name="uo-gettooltiprec-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-gettooltiprec-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetTooltipRec("lasttarget");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gettooltiprec-1-подивитись-номери-всіх-властивостей--прямий-скрипт"></a>
#### 1. Подивитись номери всіх властивостей — прямий скрипт

**Параметри та порядок виконання:**

- ObjID=lasttarget – об'єкт. rows містить властивості, i - індекс від 0. row[0] є cliloc, а не serial.
- Цикл не виконується для пустого масиву. Кожен запис обробляється один раз.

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

<a name="uo-gettooltiprec-2-переклад-кожного-запису-з-його-параметрами---функція-сценарію"></a>
#### 2. Переклад кожного запису з його параметрами - функція сценарію

**Параметри та порядок виконання:**

- GetClilocByID отримує clilocID=row[0] та масив підстановок=row[1].
- Параметри зберігають порядок. Не передавайте весь ряд замість масиву параметрів.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-gettooltiprec-3-отримати-числовий-параметр-відомої-властивості--клас-сценарію"></a>
#### 3. Отримати числовий параметр відомої властивості – клас сценарію

**Параметри та порядок виконання:**

- wanted - приклад ID властивості; замініть потрібним cliloc. args[0] - перший параметр, вихідний string.
- Перед Val перевіряються число параметрів та числовий формат. Параметр може бути текстом або посиланням #cliloc.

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

---

<a name="uo-gettype"></a>
## UO.GetType

[Українська](UO-Topic-items#uo-gettype) · [Русский](RU-UO-Topic-items#uo-gettype) · [English](EN-UO-Topic-items#uo-gettype) · [Deutsch](DE-UO-Topic-items#uo-gettype) · [Français](FR-UO-Topic-items#uo-gettype) · [Italiano](IT-UO-Topic-items#uo-gettype) · [Español](ES-UO-Topic-items#uo-gettype) · [繁體中文](ZH-TW-UO-Topic-items#uo-gettype) · [日本語](JA-UO-Topic-items#uo-gettype) · [한국어](KO-UO-Topic-items#uo-gettype)

<a name="uo-gettype-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetType(object? arg0);
```

Читає числові graphic предмет або body персонажа.

<a name="uo-gettype-параметри"></a>
### Параметри

<a name="uo-gettype-повернене-значення"></a>
### Повернене значення

int — graphic/type предмета чи body персонажа, наприклад 0x0EED (3821) для золота. Значення 0 повертається, якщо об'єкт не знайдено. GetType не повертає serial або текст "0x..."; строкову форму дає GetGraphic.

<a name="uo-gettype-поведінка"></a>
### Поведінка

- Команда читає локальні дані клієнта. Вона не надсилає target і не змінює об'єкт на сервері.
- Число 0 може бути допустимим значенням даних. Відсутність об'єкта перевіряйте Exists(serial), а чи не лише значенням його властивості.

<a name="uo-gettype-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-gettype-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetType("lastobject");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gettype-1-порівняти-числовий-type-з-константою---прямий-скрипт"></a>
#### 1. Порівняти числовий type з константою - прямий скрипт

**Параметри та порядок виконання:**

- ObjID="lastobject" - аліас конкретного об'єкта.
- 0x0EED є числом graphic; порівняння не шукає об'єкта з таким serial.

```csharp
var graphic = UO.GetType("lastobject");
if (Truth(graphic == 0x0EED))
{
    UO.Print("Gold graphic");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettype-2-отримати-type-власного-рюкзака---функція-сценарію"></a>
#### 2. Отримати type власного рюкзака - функція сценарію

**Параметри та порядок виконання:**

- ObjID="backpack" - поточний рюкзак.
- Convert.ToString форматує повернене число для виведення.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var graphic = UO.GetType("backpack");
    UO.Print("Backpack type: " + Convert.ToString(graphic));
    return null;
}
```

<a name="uo-gettype-3-перевірити-існування-обєкта-до-читання-type--клас-сценарію"></a>
#### 3. Перевірити існування об'єкта до читання type – клас сценарію

**Параметри та порядок виконання:**

- Порожній рядок FindType перевіряється до Exists.
- Exists повертає логічне 1/0; GetType повертає номер graphic.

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

---

<a name="uo-grab"></a>
## UO.Grab

[Українська](UO-Topic-items#uo-grab) · [Русский](RU-UO-Topic-items#uo-grab) · [English](EN-UO-Topic-items#uo-grab) · [Deutsch](DE-UO-Topic-items#uo-grab) · [Français](FR-UO-Topic-items#uo-grab) · [Italiano](IT-UO-Topic-items#uo-grab) · [Español](ES-UO-Topic-items#uo-grab) · [繁體中文](ZH-TW-UO-Topic-items#uo-grab) · [日本語](JA-UO-Topic-items#uo-grab) · [한국어](KO-UO-Topic-items#uo-grab)

<a name="uo-grab-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Grab();
int UO.Grab(object? arg0);
int UO.Grab(object? arg0, object? arg1);
int UO.Grab(object? arg0, object? arg1, object? arg2);
int UO.Grab(object? arg0, object? arg1, object? arg2, object? arg3);
```

Переносить предмет у заданий/приймальний контейнер або відкриває вибір предмета.

<a name="uo-grab-параметри"></a>
### Параметри

- `id` — Serial/аліас предмета. Без аргументів розпочинається інтерактивний вибір; з одним аргументом береться рівно 1 одиниця цього предмета.
- `item` — Serial/аліас предмета. Без аргументів розпочинається інтерактивний вибір; з одним аргументом береться рівно 1 одиниця цього предмета.
- `ObjID` — Serial/аліас предмета. Без аргументів розпочинається інтерактивний вибір; з одним аргументом береться рівно 1 одиниця цього предмета.
- `amount` - У формах 2..4 - кількість першим аргументом, потім item. 0 означає весь стек за правилами MoveItem; не змінюйте порядок із формою Grab(item).
- `Count` - У формах 2..4 - кількість першим аргументом, потім item. 0 означає весь стек за правилами MoveItem; не змінюйте порядок із формою Grab(item).
- `container` — Тільки форми 3/4: явне призначення. Без нього — state. ReceivingContainer, якщо > 0, інакше backpack. Рядки self/my/backpack у призначенні означають рюкзак; ground - Землю.
- `timeout` — Тільки форма 4, мілісекунди. Передається в CompactMoveItem з очікуванням на підтвердження; координати ground беруться з self, контейнера - 0xFFFF/0xFFFF/0.

<a name="uo-grab-повернене-значення"></a>
### Повернене значення

Числовий прапор int: 1 — інтерактивний вибір прийнятий, або перенесення прийнято/підтверджено відповідно до обраної форми; 0 — невдача/немає відповідного предмета. Безаргументний результат не означає, що предмет уже перенесено.

<a name="uo-grab-поведінка"></a>
### Поведінка

- CompactGrab зберігає історичну форму Grab(item)=1 одиниця. Форми без timeout використовують CompactMoveItem без примусового очікування підтвердження; форма з timeout задає UO.Wait=true.
- Serial 0 відразу дає 0. Недозволені/невідповідні об'єкти перевіряються далі шляхом MoveItem. Серверні правила, stack amount та поточний контейнер впливають на результат. Три/чотири аргументи не є координатами drop.
- amount<=0 запитує весь стек. У формі з timeout негативна пауза стає 0, але виконується мінімум одна локальна перевірка; між перевірками UO.Wait(10). Часткове перенесення підтверджується зменшенням вихідної кількості, повне призначенням і для ground X/Y/Z. Це спостереження стану світу, не свіжа відповідь протоколу з ID запиту; вже підходящий стан може дати 1 відразу. Timeout дає 0, хоча запит вже міг бути надісланий.

<a name="uo-grab-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-grab-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Grab();
UO.Print("Grab: " + Convert.ToString(result));
```

<a name="uo-grab-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Переносить предмет у заданий/приймальний контейнер або відкриває вибір предмета.

```csharp
var accepted = UO.Grab();
UO.Print(accepted);
```

<a name="uo-grab-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- CompactGrab зберігає історичну форму Grab(item)=1 одиниця. Форми без timeout використовують CompactMoveItem без примусового очікування підтвердження; форма з timeout задає UO.Wait=true.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lastobject")))
    {
        UO.Print(UO.Grab("lastobject"));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-grab-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Serial 0 відразу дає 0. Недозволені/невідповідні об'єкти перевіряються далі шляхом MoveItem. Серверні правила, stack amount та поточний контейнер впливають на результат. Три/чотири аргументи не є координатами drop.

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
        if (Truth(UO.Exists("lastobject")))
        {
            UO.Print(UO.Grab(0, "lastobject", "backpack", 2000));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-ismovable"></a>
## UO.IsMovable

[Українська](UO-Topic-items#uo-ismovable) · [Русский](RU-UO-Topic-items#uo-ismovable) · [English](EN-UO-Topic-items#uo-ismovable) · [Deutsch](DE-UO-Topic-items#uo-ismovable) · [Français](FR-UO-Topic-items#uo-ismovable) · [Italiano](IT-UO-Topic-items#uo-ismovable) · [Español](ES-UO-Topic-items#uo-ismovable) · [繁體中文](ZH-TW-UO-Topic-items#uo-ismovable) · [日本語](JA-UO-Topic-items#uo-ismovable) · [한국어](KO-UO-Topic-items#uo-ismovable)

<a name="uo-ismovable-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.IsMovable(object? arg0);
```

Перевіряє локальні ознаки переносимості відомого предмета за правилами підбору Classic UO.

<a name="uo-ismovable-параметри"></a>
### Параметри

- `ObjID` — Обов'язковий serial/ID конкретного об'єкта: int, hex-рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відкриває.

<a name="uo-ismovable-повернене-значення"></a>
### Повернене значення

int 1 — предмет не видалений, не multi та не заблокований локальним правилом ваги/Movable для предметів на землі. int 0 - mobile, multi, невідомий/віддалений предмет або заблокований предмет на землі. 1 не гарантує успішний Drag/MoveItem: дальність, доступ, стан курсору та остаточне рішення сервера перевіряються окремо.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-ismovable-поведінка"></a>
### Поведінка

- Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.
- Результат відноситься до моменту читання. Після UO.Wait або іншої дії об'єкт та його прапори можуть змінитися.
- На землі предмет вважається заблокованим, коли вага його запису tiledata більша за 90 і відсутній серверний прапор Можувальний. Вага 90 і менше не вимагає цього прапора.
- Всередині контейнера правило блокування предмета землі не застосовується. Вага tiledata тут службова ознака, а не GetQuantity і не поточна вага персонажа.
- У документації інших клієнтів опис ваги може бути різним. Тут описано фактичне правило GameActions.PickUp цього клієнта.

<a name="uo-ismovable-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-ismovable-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.IsMovable(UO.GetSerial("lastobject"));
UO.Print("IsMovable: " + Convert.ToString(result));
```

<a name="uo-ismovable-1-перевірити-останній-предмет-без-переміщення--прямий-скрипт"></a>
#### 1. Перевірити останній предмет без переміщення – прямий скрипт

**Параметри та порядок виконання:**

- item - serial останнього використаного предмета. Число movable не є його кількістю.
- Приклад нічого не піднімає та не відправляє серверу.

```csharp
var item = UO.GetSerial("lastobject");
var movable = UO.IsMovable(item);
UO.Print("Locally movable 1/0: " + Convert.ToString(movable));
```

<a name="uo-ismovable-2-окремо-оцінити-ознаку-та-відстань--функція-сценарію"></a>
#### 2. Окремо оцінити ознаку та відстань — функція сценарію

**Параметри та порядок виконання:**

- Для предмета землі GetDistance показує відому клієнту дальність.
- Навіть у разі movable=1 предмет може бути надто далеко. Позитивний результат не є роздільною здатністю сервера на перенесення.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(item)))
    {
        var movable = UO.IsMovable(item);
        var distance = UO.GetDistance(item);
        UO.Print("Movable: " + Convert.ToString(movable));
        UO.Print("Distance: " + Convert.ToString(distance));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ismovable-3-перевірити-цілий-знайдений-стек--клас-сценарію"></a>
#### 3. Перевірити цілий знайдений стек – клас сценарію

**Параметри та порядок виконання:**

- FindType вибирає один serial золота будь-якого кольору в рюкзаку.
- IsMovable перевіряє предмет повністю. GetQuantity окремо читає число одиниць; результат IsMovable не замінює цей лічильник.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            if (Truth(UO.IsMovable(item)))
            {
                var units = UO.GetQuantity(item);
                UO.Print("Selected stack units: " + Convert.ToString(units));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isobjectexists"></a>
## UO.IsObjectExists

[Українська](UO-Topic-items#uo-isobjectexists) · [Русский](RU-UO-Topic-items#uo-isobjectexists) · [English](EN-UO-Topic-items#uo-isobjectexists) · [Deutsch](DE-UO-Topic-items#uo-isobjectexists) · [Français](FR-UO-Topic-items#uo-isobjectexists) · [Italiano](IT-UO-Topic-items#uo-isobjectexists) · [Español](ES-UO-Topic-items#uo-isobjectexists) · [繁體中文](ZH-TW-UO-Topic-items#uo-isobjectexists) · [日本語](JA-UO-Topic-items#uo-isobjectexists) · [한국어](KO-UO-Topic-items#uo-isobjectexists)

<a name="uo-isobjectexists-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.IsObjectExists(object? arg0);
```

Перевіряє наявність невидаленого об’єкта в локальному світі клієнта.

<a name="uo-isobjectexists-параметри"></a>
### Параметри

- `id` — Обов'язковий serial/ID конкретного об'єкта: int, hex-рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відкриває.
- `ObjID` — Обов'язковий serial/ID конкретного об'єкта: int, hex-рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відкриває.

<a name="uo-isobjectexists-повернене-значення"></a>
### Повернене значення

int 1 - serial зараз дозволяється в завантажений предмет або mobile. int 0 - об'єкт невідомий клієнту, видалений або аліас не встановлений. Це не відповідь сервера про існування об'єкта: предмет поза видимою областю може існувати на сервері і давати 0 тут.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-isobjectexists-поведінка"></a>
### Поведінка

- Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.
- Результат відноситься до моменту читання. Після UO.Wait або іншої дії об'єкт та його прапори можуть змінитися.

<a name="uo-isobjectexists-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-isobjectexists-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.IsObjectExists("backpack");
UO.Print("IsObjectExists: " + Convert.ToString(result));
```

<a name="uo-isobjectexists-1-перевірити-чи-доступний-рюкзак--прямий-скрипт"></a>
#### 1. Перевірити, чи доступний рюкзак — прямий скрипт

**Параметри та порядок виконання:**

- Аргумент backpack - аліас serial рюкзак власного персонажа.
- 1 не означає, що вміст рюкзака вже повністю отриманий або він відкритий.

```csharp
var present = UO.IsObjectExists("backpack");
if (Truth(present))
{
    UO.Print("Backpack is loaded");
}
else
{
    UO.Print("Backpack is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isobjectexists-2-повторно-перевірити-збережений-serial---функція-сценарію"></a>
#### 2. Повторно перевірити збережений serial - функція сценарію

**Параметри та порядок виконання:**

- target зберігає конкретний serial. Нове значення lasttarget не підмінить його.
- Після паузи 500 мс об'єкт міг залишити видимість, тому перевірка виконується заново.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    await Delay(500);
    if (Truth(UO.IsObjectExists(target)))
    {
        UO.Print(UO.GetName(target));
    }
    else
    {
        UO.Print("Saved target is no longer loaded");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isobjectexists-3-відрізнити-форматування-id-від-наявності-обєкта---клас-сценарію"></a>
#### 3. Відрізнити форматування ID від наявності об'єкта - клас сценарію

**Параметри та порядок виконання:**

- GetSerial форматує число 1073746484 як 0x40001234, навіть якщо об'єкта немає.
- Тільки наступна перевірка повідомляє про наявність цього serial у поточному локальному світі.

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
        var serial = UO.GetSerial("1073746484");
        UO.Print("Serial: " + serial);
        var present = UO.IsObjectExists(serial);
        UO.Print("Present 1/0: " + Convert.ToString(present));
        return null;
    }
}
```

---

<a name="uo-lastobject"></a>
## UO.LastObject

[Українська](UO-Topic-items#uo-lastobject) · [Русский](RU-UO-Topic-items#uo-lastobject) · [English](EN-UO-Topic-items#uo-lastobject) · [Deutsch](DE-UO-Topic-items#uo-lastobject) · [Français](FR-UO-Topic-items#uo-lastobject) · [Italiano](IT-UO-Topic-items#uo-lastobject) · [Español](ES-UO-Topic-items#uo-lastobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-lastobject) · [日本語](JA-UO-Topic-items#uo-lastobject) · [한국어](KO-UO-Topic-items#uo-lastobject)

<a name="uo-lastobject-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.LastObject();
```

Читає serial останнього використаного об'єкта.

<a name="uo-lastobject-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-lastobject-повернене-значення"></a>
### Повернене значення

int - збережений serial; 0 означає, що serial не встановлено. Це не bool та не graphic/type; ненульовий ID може вже бути відсутнім у світі.

<a name="uo-lastobject-поведінка"></a>
### Поведінка

- Джерело поля: _world. LastObject. Команда не вибирає, не використовує та не атакує об'єкт.
- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

<a name="uo-lastobject-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-lastobject-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.LastObject();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-lastobject-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Читає serial останнього використаного об'єкта.

```csharp
var id = UO.LastObject();
UO.Print(Hex(id));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-lastobject-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Джерело поля: _world. LastObject. Команда не вибирає, не використовує та не атакує об'єкт.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.LastObject();
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print(UO.GetName(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-lastobject-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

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
        var before = UO.LastObject();
        UO.Wait(500);
        var after = UO.LastObject();
        UO.Print(before = after);
        return null;
    }
}
```

---

<a name="uo-makefakeitem"></a>
## UO.MakeFakeItem

[Українська](UO-Topic-items#uo-makefakeitem) · [Русский](RU-UO-Topic-items#uo-makefakeitem) · [English](EN-UO-Topic-items#uo-makefakeitem) · [Deutsch](DE-UO-Topic-items#uo-makefakeitem) · [Français](FR-UO-Topic-items#uo-makefakeitem) · [Italiano](IT-UO-Topic-items#uo-makefakeitem) · [Español](ES-UO-Topic-items#uo-makefakeitem) · [繁體中文](ZH-TW-UO-Topic-items#uo-makefakeitem) · [日本語](JA-UO-Topic-items#uo-makefakeitem) · [한국어](KO-UO-Topic-items#uo-makefakeitem)

<a name="uo-makefakeitem-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.MakeFakeItem(object? arg0);
void UO.MakeFakeItem(object? arg0, object? arg1);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Створює чи змінює лише локальний предмет клієнта.

<a name="uo-makefakeitem-параметри"></a>
### Параметри

- `type` — Обов'язковий graphic 1..65535; не іменований type через ResolveType: ця legacy-гілка використовує Arg/int.
- `serial` - Необов'язковий serial предмета. 0 (за замовчуванням) виділяє вільний ID з локального діапазону біля 0x7FFEFFFF; явний item serial може збігтися із вже завантаженим предметом та змінити його локальну модель.
- `count` — Необов'язкова кількість за промовчанням 1. Непозитивним стає 1; максимум 65535.
- `color` — Необов'язковий hue, за умовчанням 0; обмежується до 0..65535.
- `x` — Необов'язкові світові координати за промовчанням self; негативні використовують self, потім обмежуються 0..65535. Z завжди поточний Player.Z.
- `y` — Необов'язкові світові координати за промовчанням self; негативні використовують self, потім обмежуються 0..65535. Z завжди поточний Player.Z.

<a name="uo-makefakeitem-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-makefakeitem-поведінка"></a>
### Поведінка

- CreateFakeItem вимагає Player та допустимий graphic/item serial. GetOrCreateItem повертає локальну модель; якщо вона у контейнері, видаляє зв'язок. Призначає ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false та IsMulti=false.
- Legacy-команда відкидає повернутий serial. При 0 виводить повідомлення про помилку. Сервер предмет не створює: дія не дає реального предмета, видобутку чи права перенесення. Для прикладу, залишайте serial=0.

<a name="uo-makefakeitem-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-makefakeitem-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.MakeFakeItem");
UO.MakeFakeItem(0x0E21);
```

<a name="uo-makefakeitem-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Створює чи змінює лише локальний предмет клієнта.

```csharp
UO.MakeFakeItem(0x0E21);
```

<a name="uo-makefakeitem-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- CreateFakeItem вимагає Player та допустимий graphic/item serial. GetOrCreateItem повертає локальну модель; якщо вона у контейнері, видаляє зв'язок. Призначає ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false та IsMulti=false.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MakeFakeItem(0x0E21, 0, 5, 0);
    return null;
}
```

<a name="uo-makefakeitem-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Legacy-команда відкидає повернутий serial. При 0 виводить повідомлення про помилку. Сервер предмет не створює: дія не дає реального предмета, видобутку чи права перенесення. Для прикладу, залишайте serial=0.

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
        UO.MakeFakeItem(0x0E21, 0, 1, 0, UO.GetX(), UO.GetY());
        return null;
    }
}
```

---

<a name="uo-massmove"></a>
## UO.MassMove

[Українська](UO-Topic-items#uo-massmove) · [Русский](RU-UO-Topic-items#uo-massmove) · [English](EN-UO-Topic-items#uo-massmove) · [Deutsch](DE-UO-Topic-items#uo-massmove) · [Français](FR-UO-Topic-items#uo-massmove) · [Italiano](IT-UO-Topic-items#uo-massmove) · [Español](ES-UO-Topic-items#uo-massmove) · [繁體中文](ZH-TW-UO-Topic-items#uo-massmove) · [日本語](JA-UO-Topic-items#uo-massmove) · [한국어](KO-UO-Topic-items#uo-massmove)

<a name="uo-massmove-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.MassMove();
void UO.MassMove(object? arg0);
void UO.MassMove(object? arg0, object? arg1);
void UO.MassMove(object? arg0, object? arg1, object? arg2);
void UO.MassMove(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.MassMove(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Включає одноразове масове перенесення предметів обраного типу. Після Activate MassMove перетягніть один потрібний предмет мишею: з нього визначається вихідний контейнер. Інші предмети цього з того самого джерела слідують автоматично. Третій параметр - TYPE/Graphic, не ID предмета. Усі форми включають очікування першого ручного перенесення; явне призначення ставить, куди він піде.

<a name="uo-massmove-параметри"></a>
### Параметри

- `delay` — Перший параметр — затримка між запитами перенесення в мілісекундах, ціле число від 0 до 2147483647. 350 означає 0,35 секунди. При 0 відправляється не більше одного чергового перенесення за ігровий кадр. Затримка не додається до GrabDelay. Негативне значення вимикає режим та очищає чергу; для вимкнення переважна ясна запис UO.MassMove().
- `quantity` — Другий параметр — Загальна межа окремих предметів-об'єктів (items), включаючи перше ручне перенесення. Один стек/стопка вважається одним item незалежно від кількості усередині. 50 означає до ?50? цілих стосів або ?50? одиночних предметів. Стек за цим лімітом не поділяється. 0 або відсутність параметра – всі відповідні items. Негативні значення неприпустимі.
- `type` — Третій параметр — код типу предмета (Graphic/Type), ціле 0..65535, наприклад 0x0EED або рядок 0x0EED для золота. Це НЕ serial/ID і НЕ ім'я AddObject. 0 або відсутність визначає тип першого ручного переносу. При явному типі перетягування іншого типу не активує чергу; режим продовжує чекати потрібний предмет.
- `destination` — Четвертий параметр — призначення. Serial скрині (число/hex-рядок) або збережене ім'я AddObject вибирає контейнер; X/Y — місце всередині вікна. backpack, self та my вибирають рюкзак поточного персонажа, також з координатами всередині рюкзака. ground або 0 вибирає землю: X/Y/Z — абсолютна позиція на карті, всі три параметри обов'язкові. lastcontainer - останній відкритий контейнер; lastobject, lasttarget, lastcorpse, finditem, laststatus допустимі, якщо вказують на доступний контейнер. receiving та catchbag вибирають встановлений SetCatchBag контейнер, а якщо він не встановлений – рюкзак. self/my тут означають саме рюкзак, хоча GetX(self) читає позицію персонажа. Імена порівнюються без урахування регістру; невідоме чи ще встановлене ім'я дає помилку, а чи не скидає предмет землі. Без destination місце запам'ятовується з першого ручного скидання: можна покласти зразок як у контейнер, так і на землю. Для землі запам'ятовуються світові X/Y/Z першого скидання.
- `x` - П'ятий параметр. Для контейнера – координата всередині контейнера; -1 або 65535 означає автоматичне розміщення. Для землі - абсолютна координата карти, 0 до 65535. При формі без X/Y/Z у явному контейнері використовується -1.
- `y` — Шостий параметр. Для контейнера - координата всередині контейнера, - 1 - / 65535 - для автоматичного розміщення; для землі - абсолютна координата карти 0..65535. При формі без координат у явному контейнері використовується -1.
- `z` — Сьомий параметр — висота призначення, ціле -128..127. У контейнері зазвичай 0; на землі вкажіть реальну висоту. У короткій формі висота та X/Y беруться з ручного перенесення.

<a name="uo-massmove-повернене-значення"></a>
### Повернене значення

void: немає значення. Activate MassMove означає увімкнення очікування ручного перенесення. Підсумковий рядок повідомляє кількість окремих items, для яких надіслано запити, включаючи перший. Стек вважається одним item; результат не підтверджує ухвалення кожного запиту сервером.

<a name="uo-massmove-поведінка"></a>
### Поведінка

- Зареєстровані форми з "0", "1", "2", "3", "4" і "7" аргументами. X/Y/Z задаються лише разом. Форми з 5, 6 або 8 аргументами не підтримуються. Порядок: delay, quantity, type, destination, x, y, z.
- Активуйте режим ДО захоплення мишею. Перше ручне перенесення вважається одним item: стек з 1000 переноситься цілком і витрачає лише одне місце з ліміту 50. Увімкнений режим бере повні стеки без діалогу поділу. Якщо частина стека була взята до включення, таке перенесення відхиляється: покладіть частину назад і почніть заново.
- Одна активація відноситься до одного ручного перенесення. Після вибору зразка режим вибору вимикається; черга, що залишилася, обробляється автоматично. Звичайний виклик MoveItem з іншого скрипта не вважається ручним вибором зразка.
- Порівнюється тип Graphic. Колір цієї команди не фільтрується. Обробляється лише прямий вміст вихідного контейнера; вкладені сумки не розкриваються. Нові предмети, що з'явилися після створення черги, до неї не додаються. Якщо зразок лежав землі, враховуються завантажені предмети тієї ж типу у радіусі захоплення.
- Кількість – верхня межа запитів. Команда не повторює відкинуті сервером переноси автоматично. У разі відмови сервера, недоступному призначенні, смерті персонажа або неможливості взяти черговий предмет операція припиняється. При зайнятому курсорі черга чекає на звільнення до 5 секунд.
- UO.MassMove() вимикає режим і скасовує чергу, що залишилася. UO.TerminateAll() і вихід з персонажа також скасовують її. Вже надісланий запит скасуванням не відкочується. Черга виконується клієнтом після повернення команди; Наступний рядок скрипта не означає, що сервер вже завершив перенесення.
- Для повного перенесення вмісту різних типів використовуйте EmptyContainer. Для перенесення одного конкретного предмета - MoveItem. Вісім аргументів source, type, color, destination, x, y, z, delay відносяться до MoveItems, а не до MassMove.
- Повторний коректний виклик цієї команди, поки режим ще чекає першого перенесення мишею, вимикає очікування: Deactivate MassMove/MassPriceMove з'являється прямо у ігровому вікні. Наступний дзвінок знову вмикає режим. Після першого перенесення для зупинки черги, що залишилася, використовуйте форму без аргументів. Вже надіслані запити не відкочуються.

<a name="uo-massmove-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-massmove-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.MassMove");
UO.MassMove(350, 0);
```

<a name="uo-massmove-1-включити-перенесення-мишею-без-обмеження-кількості--прямий-скрипт"></a>
#### 1. Включити перенесення мишею без обмеження кількості – прямий скрипт

**Параметри та порядок виконання:**

- delay=350: наступні запити розділені мінімум 350 мс. quantity=0: верхнього ліміту користувача немає.
- type, destination та X/Y/Z не передані. Після Activate MassMove перетягніть зразок із сумки в скриню: тип та джерело беруться з нього, призначення – з місця скидання.
- Якщо зразок – золото, переміщуються завантажені стеки золота того самого вихідного контейнера. Предмети інших типів залишаються. Print лише пояснює наступну ручну дію.

```csharp
UO.MassMove(350, 0);
UO.Print("Drag one sample item to the destination container");
```

<a name="uo-massmove-2-перенести-50-цілих-стосів-з-100--функція-сценарію"></a>
#### 2. Перенести 50 цілих стосів з 100 — функція сценарію

**Параметри та порядок виконання:**

- delay ставить 350 мс. total передається до другого параметра quantity і обмежує ВСЮ операцію 50 окремими items.
- Якщо в джерелі лежать 100 стосів одного типу, будуть перенесені 50 стосів повністю: перша ручна і ще 49. У кожному стосі може бути різна кількість; воно не впливає на лічильник. Якщо це одиночні предмети, переносяться 50 одиночних предметів.
- Інші параметри відсутні: перше захоплення та призначення вибираються мишею після виклику.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var delay = 350;
    var total = 50;
    UO.MassMove(delay, total);
    return null;
}
```

<a name="uo-massmove-3-вибрати-тип-золота-і-задати-скриню-заздалегідь---клас-сценарію"></a>
#### 3. Вибрати тип золота і задати скриню заздалегідь - клас сценарію

**Параметри та порядок виконання:**

- goldType — TYPE золота, не ID окремої стопки. AddObject зберігає serial скрині в chest; замініть 0x40005678 своїм ID.
- delay=350 мс, quantity=50 окремих items, type=0x0EED, destination=chest. У ліміт входять перший стос і ще не більше 49; все цілком.
- x=-1 та y=-1 задають автоматичне розміщення в скрині, z=0. Це все сім параметрів.
- Черга почнеться після ручного перетягування золота. Його вихідна сумка стане джерелом. Явний chest замінює місце скидання миші; предмет іншого типу черга не запускає.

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
        var goldType = "0x0EED";
        UO.AddObject("chest", "0x40005678");
        UO.MassMove(350, 50, goldType, "chest", -1, -1, 0);
        UO.Print("Now drag one gold stack from the source bag");
        return null;
    }
}
```

<a name="uo-massmove-4-вибрати-зразок-мишею-але-заздалегідь-задати-землю--прямий-скрипт"></a>
#### 4. Вибрати зразок мишею, але заздалегідь задати землю – прямий скрипт

**Параметри та порядок виконання:**

- delay=350 мс, quantity=0 — всі відповідні items. type=0 бере тип із майбутнього ручного перенесення.
- destination=0 означає землю, тому вказано повну трійку x,y,z. GetX/GetY/GetZ повертають поточну позицію персонажа.
- Після виклику візьміть та скиньте мишею зразок. Команда відправить його та інші відповідні елементи на зазначені координати, навіть якщо миша була над контейнером. Сервер перевіряє доступність землі.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
UO.MassMove(350, 0, 0, 0, x, y, z);
```

<a name="uo-massmove-5-перенести-до-десяти-предметів-відомого-типу-в-рюкзак--функція-сценарію"></a>
#### 5. Перенести до десяти предметів відомого типу в рюкзак – функція сценарію

**Параметри та порядок виконання:**

- delay = 500 - півсекунди; quantity = 10 - десять окремих предметів / стеків за всю операцію.
- type = 0x0F7A - графічний тип предмета. Укажіть свій тип; серійний номер виду 0x40001234 тут неприпустимий.
- destination=backpack - рюкзак персонажа. Координати не передані, тому всередині нього використовуються x=-1, y=-1, z=0.
- Першим ручним перенесенням відповідного предмета вибирається джерело. Якщо джерело вже рюкзак, виберіть іншу вихідну сумку для корисного перенесення.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MassMove(500, 10, "0x0F7A", "backpack");
    UO.Print("Drag one matching item from the source chest");
    return null;
}
```

<a name="uo-massmove-6-вибрати-місце-всередині-скрині-по-предмету-що-вже-лежить--клас-сценарію"></a>
#### 6. Вибрати місце всередині скрині по предмету, що вже лежить, — клас сценарію

**Параметри та порядок виконання:**

- Спочатку вручну покладіть предмет у потрібне місце скрині. Перший AddObject вибирає саму скриню і зберігає її ID в chest. Другий вибирає предмет усередині нього та зберігає ID у position_sample.
- GetX/GetY для предмета всередині контейнера повертають його координати всередині цього контейнера. Вони не залежать від того, де на екрані розташоване вікно скрині.
- delay=350 мс, quantity=50 цілих items, type=0 визначається майбутнім ручним переносом з джерела, destination=chest.
- x і y задають обране місце всередині скрині, останній z = 0. Предмет position_sample служить лише читання координат; джерело і тип, що переноситься, визначаються наступним ручним переносом.
- Для рюкзака замініть chest на backpack або self. Для землі використовуйте ground та координати карти, наприклад UO.GetX(), UO.GetY(), UO.GetZ() без аргументів для поточної позиції персонажа.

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
        UO.Print("Select the destination chest");
        UO.AddObject("chest");
        UO.Print("Select an item already at the desired position inside that chest");
        UO.AddObject("position_sample");
        var x = UO.GetX("position_sample");
        var y = UO.GetY("position_sample");
        UO.MassMove(350, 50, 0, "chest", x, y, 0);
        UO.Print("Drag one source item to start the transfer");
        return null;
    }
}
```

<a name="uo-massmove-7-із-скрині-на-землю-вибрати-місце-мишею--прямий-скрипт"></a>
#### 7. Із скрині на землю: вибрати місце мишею — прямий скрипт

**Параметри та порядок виконання:**

- delay=350 — не менше 350 мс між наступними запитами. quantity=50 — до 50 окремих items/цілих стосів, включаючи зразок; це не 50 одиниць з одного стека.
- Після Activate MassMove візьміть предмет у відкритій скрині та покладіть мишею на землю. Його тип і вихідна скриня визначаються за зразком; світові X/Y/Z призначення запам'ятовуються за місцем цього скидання.
- Інші завантажені предмети того ж типу з цієї скрині прямують на ту саму точку землі. Вміст вкладених сумок та інші типи не торкаються. Для всіх відповідних items замість 50 вкажіть 0.
- У MassMove немає значення, що повертається. Процедура завершується після включення режиму, черга продовжує працювати у клієнті. Підсумкове повідомлення вважає надіслані запити, а не підтвердження сервера. Для скасування черги, що залишилася, викличте UO.MassMove().

```csharp
UO.MassMove(350, 50);
UO.Print("Drag one item from the chest onto the ground");
```

---

<a name="uo-moveitem"></a>
## UO.MoveItem

[Українська](UO-Topic-items#uo-moveitem) · [Русский](RU-UO-Topic-items#uo-moveitem) · [English](EN-UO-Topic-items#uo-moveitem) · [Deutsch](DE-UO-Topic-items#uo-moveitem) · [Français](FR-UO-Topic-items#uo-moveitem) · [Italiano](IT-UO-Topic-items#uo-moveitem) · [Español](ES-UO-Topic-items#uo-moveitem) · [繁體中文](ZH-TW-UO-Topic-items#uo-moveitem) · [日本語](JA-UO-Topic-items#uo-moveitem) · [한국어](KO-UO-Topic-items#uo-moveitem)

<a name="uo-moveitem-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.MoveItem(object? arg0);
int UO.MoveItem(object? arg0, object? arg1);
int UO.MoveItem(object? arg0, object? arg1, object? arg2);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
```

Переносить один конкретний предмет/стек по serial: захоплення і скидання у контейнер чи землю.

<a name="uo-moveitem-параметри"></a>
### Параметри

- `id` — Serial конкретного предмета/персонажу: число, hex/десятковий рядок, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus або збережене ім'я AddObject. Це не type. Об'єкт має бути завантажений; перед дією перевіряйте Exists.
- `item` — Serial конкретного предмета/персонажу: число, hex/десятковий рядок, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus або збережене ім'я AddObject. Це не type. Об'єкт має бути завантажений; перед дією перевіряйте Exists.
- `amount` — Кількість одиниць усередині одного стека. 0 або негативне значення означає весь стек; позитивне обмежується доступною кількістю. Це НЕ число стопок, яке обмежує MassMove. За замовчуванням 0.
- `targetContainer` — Serial контейнера або встановлене ім'я AddObject; backpack/self/my вибирають рюкзак, receiving/catchbag - SetCatchBag, а без нього рюкзак. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus допустимі, коли дозволяються в потрібний контейнер. ground або 0 явно вибирає землю; -1 - колишній селектор рюкзака. Невідоме чи невстановлене ім'я викликає помилку до захоплення предмета. Без аргументу призначення використовується рюкзак.
- `container` — Serial контейнера або встановлене ім'я AddObject; backpack/self/my вибирають рюкзак, receiving/catchbag - SetCatchBag, а без нього рюкзак. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus допустимі, коли дозволяються в потрібний контейнер. ground або 0 явно вибирає землю; -1 - колишній селектор рюкзака. Невідоме чи невстановлене ім'я викликає помилку до захоплення предмета. Без аргументу призначення використовується рюкзак.
- `x` — При контейнері — X у гампі, за замовчуванням 65535 (автоматично). При землі світова X, за умовчанням X персонажа.
- `y` - Y в гампі або світова Y; за промовчанням 65535 для контейнера або Y персонажа для землі.
- `z` — Висота, за умовчанням 0 у контейнері чи Z персонажа землі.
- `timeout` - Сьомий аргумент: максимум очікування в мс, за умовчанням 1000; негативне значення прирівнюється до 0. Використовується лише з восьмим waitConfirmation=true.
- `waitConfirmation` — Восьмий аргумент: true/1 включає очікування зміни світу, що спостерігається; false/0 (за промовчанням) повертає результат відправки запиту.

<a name="uo-moveitem-повернене-значення"></a>
### Повернене значення

int 1 - клієнт прийняв запит захоплення та скидання; 0 — Виконати запит не вдалося. При waitConfirmation=true одиниця додатково вимагає зміни контейнера/координат або зменшення вихідного стека. Це не serial нового стека і не число перенесених елементів. Сервер може відмовити у дії.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-moveitem-поведінка"></a>
### Поведінка

- Підтримуються всі довжини від 1 до 8 аргументів. При заданому x можна опустити y/z: для них застосовуються описані стандартні значення.
- Відоме ім'я призначення дозволяється до захоплення. Для землі використовуйте явно ground/0; друкарська помилка в імені не повинна скидати предмет на підлогу.
- Предмет може бути в скрині, сумці або рюкзаку: ground задає призначення на землі незалежно від вихідного контейнера. У першому аргументі вказується serial самого предмета, а не скрині і не type. Команда сама виконує захоплення; Попередньо брати предмет мишею не потрібно.
- При включеному DropCheckCoord скидання на землю далі двох клітин відхиляється. Сервер додатково перевіряє доступність місця. X/Y - клітини карти, а не пікселі гампа; Z — висота вибраної поверхні, зокрема негативна. Для контейнера X/Y, як і раніше, означають місце всередині його гампа.
- Очікування підтвердження використовує стан світу клієнта: для часткового стека — зменшення кількості, цілого — контейнер, землі ще X/Y/Z. Всередині контейнера точне місце гампа цим очікуванням не підтверджується; зникнення/злиття стека може ускладнити перевірку.
- Це не є підтвердженням окремого transaction ID. Якщо предмет вже був у тому самому контейнері, збіг контейнера не доводить нове переміщення всередині гампа.

<a name="uo-moveitem-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-moveitem-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.MoveItem("lasttarget");
UO.Print("MoveItem: " + Convert.ToString(result));
```

<a name="uo-moveitem-1-весь-предмет-у-рюкзак--прямий-скрипт"></a>
#### 1. Весь предмет у рюкзак – прямий скрипт

**Параметри та порядок виконання:**

- loot - ім'я AddObject; amount відсутня і дорівнює 0, призначення рюкзак.
- Передається один предмет/стос, а не всі предмети певного типу.

```csharp
var ok = UO.MoveItem("loot");
UO.Print("Move request: " + Convert.ToString(ok));
```

<a name="uo-moveitem-2-частина-стека-в-конкретне-місце-скрині---функція-сценарію"></a>
#### 2. Частина стека в конкретне місце скрині - функція сценарію

**Параметри та порядок виконання:**

- amount=10 одиниць одного стоси, chest - ім'я контейнера, x/y=60/70 усередині гампа, z=0.
- Кількість не має значення «десять стопок», прийнятого у MassMove.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.MoveItem("loot", 10, "chest", 60, 70, 0);
    return null;
}
```

<a name="uo-moveitem-3-земля-під-персонажем--клас-сценарію"></a>
#### 3. Земля під персонажем – клас сценарію

**Параметри та порядок виконання:**

- ground явно вибирає землю; відсутні X/Y/Z беруться у персонажа.
- Для іншої точки передайте її світові координати з огляду на дальність і DropCheckCoord.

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
        var ok = UO.MoveItem("loot", 0, "ground");
        return null;
    }
}
```

<a name="uo-moveitem-4-від-скрині-до-землі-поруч-з-персонажем---прямий-сценарій"></a>
#### 4. Від скрині до землі поруч з персонажем - прямий сценарій

**Параметри та порядок виконання:**

- ground_item - збережений serial вибраного предмета у відкритій скрині. Вихідна скриня окремим параметром не передається. amount=0 бере весь стек; наприклад, 10 візьме до десяти одиниць цього стека.
- ground явно вибирає землю. x/y - абсолютні координати клітини на одну клітину по X від персонажа; z береться у персонажа і підходить, якщо сусідня поверхня на тій самій висоті. На сходах, столі або іншому поверсі задайте фактичну Z потрібної поверхні.
- sent=1 означає надсилання запиту клієнтом; без восьмого параметра підтвердження сервера не очікується. Значення 0 означає, що виконати запит не вдалося. Це числовий прапор int 1/0: перевіряйте sent != 0 або sent == 0; порівняння з bool неприпустимо.
- Для скидання безпосередньо під ноги достатньо UO.MoveItem('ground_item', 0, 'ground'): всі три координати будуть взяті у персонажа. Для приміщення всередину скрині замість ground вкажіть serial/ім'я скрині та координати її гампа.

```csharp
UO.AddObject("ground_item");
var x = UO.GetX() + 1;
var y = UO.GetY();
var z = UO.GetZ();
var sent = UO.MoveItem("ground_item", 0, "ground", x, y, z);
if (Truth(sent == 1))
{
    UO.Print("Ground move request sent");
}
else
{
    UO.Print("Ground move request was not sent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-moveitem-5-запросити-підтвердження-що-спостерігається--функція-сценарію"></a>
#### 5. Запросити підтвердження, що спостерігається — функція сценарію

**Параметри та порядок виконання:**

- timeout=1500 мс використовується, тому що waitConfirmation=true. x/y=-1 - автоматичне місце.
- 0 може означати тайм-аут вже надісланого запиту. Не повторюйте перенесення наосліп; Перевірте поточний стан предмета.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.MoveItem("loot", 0, "backpack", -1, -1, 0, 1500, true);
    if (Truth(ok == 0))
    {
        UO.Print("Move was rejected or not confirmed");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

---

<a name="uo-moveitems"></a>
## UO.MoveItems

[Українська](UO-Topic-items#uo-moveitems) · [Русский](RU-UO-Topic-items#uo-moveitems) · [English](EN-UO-Topic-items#uo-moveitems) · [Deutsch](DE-UO-Topic-items#uo-moveitems) · [Français](FR-UO-Topic-items#uo-moveitems) · [Italiano](IT-UO-Topic-items#uo-moveitems) · [Español](ES-UO-Topic-items#uo-moveitems) · [繁體中文](ZH-TW-UO-Topic-items#uo-moveitems) · [日本語](JA-UO-Topic-items#uo-moveitems) · [한국어](KO-UO-Topic-items#uo-moveitems)

<a name="uo-moveitems-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.MoveItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
```

Перекладає всі відповідні предмети безпосередньо з одного контейнера в інший або землю. Предмети вибираються за graphic та hue; кожен стос переноситься цілком. Це перенесення речей, а чи не ходьба персонажа і інтерактивне включення MassMove.

<a name="uo-moveitems-параметри"></a>
### Параметри

- `Container` — Serial вихідного контейнера, наприклад backpack, "backpack", ім'я AddObject або hex-ID. Вміст має бути вже завантажений. 0 не є допустимим джерелом; ground не вибирає речі навколо персонажа. Для рюкзака вказуйте backpack, а не self.
- `ItemsType` — Graphic предмета, наприклад 0x0EED — золото. Чи не ID речі та не тіло mobile. Негативне число або 0xFFFF - всі типи. Масив/маска типів не приймається.
- `ItemsColor` - Hue речі. -1 (або інше від'ємне число) і 0xFFFF - будь-який; 0 — лише hue 0. Чи не serial і не notoriety.
- `MoveIntoID` — Serial контейнер призначення або об'єктний аліас. Для свого рюкзака – backpack. Для землі – число 0 (також ground/"ground"/UO.Ground()). Джерело та призначення повинні відрізнятися. -1 не є скороченням backpack у цій команді. Self - serial mobile, а не автоматичне встановлення його рюкзака.
- `X` — При ненульовому контейнері — позиція ВСЕРЕДИНІ його гампа; -1,-1 залишають розміщення серверу. При землі - світові координати 0..65535, обидві обов'язкові та невід'ємні. Чи не екранні пікселі ігрового світу і не кінцева точка маршруту.
- `Y` — При ненульовому контейнері — позиція ВСЕРЕДИНІ його гампа; -1,-1 залишають розміщення серверу. При землі - світові координати 0..65535, обидві обов'язкові та невід'ємні. Чи не екранні пікселі ігрового світу і не кінцева точка маршруту.
- `Z` - Висота світу при викладанні на землю; використовуйте реальну висоту місця (протокольний діапазон -128..127). У контейнерному прикладі вказують 0. Це не індекс шару екіпірування.
- `DelayMS` — Затримка між прийнятими запитами в мілісекундах. Реально застосовується max(?GrabDelay?, max(?0?, DelayMS)); очікування є також після останнього відправленого перенесення. 350 не означає 350 предметів і не гарантує підтвердження за 350 мс.

<a name="uo-moveitems-повернене-значення"></a>
### Повернене значення

Зареєструватись object? фактично повертає int 1/true, якщо прийнято хоча б один запит перенесення, інакше 0/false. Це не кількість предметів і не гарантія перенесення всіх збігів. Перевірте вміст після відповіді сервера. Аварійне скасування перериває процедуру і має повертати false.

<a name="uo-moveitems-поведінка"></a>
### Поведінка

- Усі вісім аргументів обов'язкові. Одноразово створюється перелік прямих дочірніх предметів вихідного контейнера; рекурсивного обходу немає. Вкладений мішок, що потрапив до списку, переміщається як один предмет разом із вмістом, а не розпаковується.
- Бере весь поточний стос кожного збігу. Межа кількості предметів чи одиниць цією командою не задається; для таких сценаріїв дивіться [UO.MassMove](UO-Topic-items#uo-massmove). Ignore не використовується як додатковий фільтр для цієї вибірки.
- Перед кожною дією повторно перевіряє, що предмет у вихідному контейнері. Заборона вкласти контейнер у себе/нащадок та недоступність предмета можуть призвести до пропуску. Черга не є транзакцією: вже надіслані дії не відкочуються.
- При source=0, однакових source/destination або землі з негативними X/Y повертає 0 і повідомляє помилку. Сервер визначає дозвіл, дальність, місткість та остаточний результат. Не виконуйте одночасно інші операції з піднятими речами.

<a name="uo-moveitems-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-moveitems-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.MoveItems("lasttarget", 0x0EED, -1, "backpack", -1, -1, 0, 350);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveitems-1-зібрати-золото-з-вибраної-скрині-в-рюкзак---прямий-скрипт"></a>
#### 1. Зібрати золото з вибраної скрині в рюкзак - прямий скрипт

**Параметри та порядок виконання:**

- 0x0EED - type золота; -1 в ItemsColor - будь-який hue. -1,-1 після backpack - автоматичне положення в гампі, а не земля. 350 мс - мінімальна бажана затримка, з урахуванням GrabDelay. Усі прямі стоси золота беруться цілком.

```csharp
var source = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(source == 0) || Truth(source == UO.Backpack()) || !(Truth(UO.Exists(source))))
{
    return null;
}
var sent = UO.MoveItems(source, 0x0EED, -1, "backpack", -1, -1, 0, 350);
if (Truth(Truth(sent) == false))
{
    UO.Print("No gold transfer request was accepted");
}

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-moveitems-2-покласти-бинти-в-задане-місце-гампа-скрині---функція-сценарію"></a>
#### 2. Покласти бинти в задане місце гампа скрині - функція сценарію

**Параметри та порядок виконання:**

- 0x0E21 - бинти, не тіло людини. backpack - джерело, destination - serial скрині. Усі збіги прямують в одну точку 30,40; сервер може об'єднати стоси або скоригувати положення.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var destination = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(destination == 0) || Truth(destination == UO.Backpack()) || !(Truth(UO.Exists(destination))))
    {
        return null;
    }

    var sent = UO.MoveItems("backpack", 0x0E21, -1, destination, 30, 40, 0, 350);
    if (Truth(sent != 0))
    {
        UO.Print("Transfer requested; verify the destination contents");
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

<a name="uo-moveitems-3-викласти-всі-прямі-стоси-вибраного-type-поряд-на-землю---клас-сценарію"></a>
#### 3. Викласти всі прямі стоси вибраного type поряд на землю - клас сценарію

**Параметри та порядок виконання:**

- itemType задає тип, не кількість; переносяться всі його прямі стоси в рюкзаку. X+1/Y/Z — приклад сусідньої точки на одній висоті: при схилі/стіні оберіть правильну координату. 0 призначення є обов'язковим для світового режиму. true говорить лише про прийнятий запит, не про звільнений рюкзак.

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
        if (!(Truth(DropTypeBesideMe(0x0EED))))
        {
            UO.Print("No ground drop request was accepted");
        }

        return null;
    }

    dynamic DropTypeBesideMe(dynamic itemType)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        var x = UO.GetX() + 1;
        var y = UO.GetY();
        var z = UO.GetZ();
        return UO.MoveItems("backpack", itemType, -1, 0, x, y, z, 350);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-name"></a>
## UO.Name

[Українська](UO-Topic-items#uo-name) · [Русский](RU-UO-Topic-items#uo-name) · [English](EN-UO-Topic-items#uo-name) · [Deutsch](DE-UO-Topic-items#uo-name) · [Français](FR-UO-Topic-items#uo-name) · [Italiano](IT-UO-Topic-items#uo-name) · [Español](ES-UO-Topic-items#uo-name) · [繁體中文](ZH-TW-UO-Topic-items#uo-name) · [日本語](JA-UO-Topic-items#uo-name) · [한국어](KO-UO-Topic-items#uo-name)

<a name="uo-name-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.Name();
```

Читає ім'я персонажа.

<a name="uo-name-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-name-повернене-значення"></a>
### Повернене значення

string – відоме клієнту ім'я. Порожній рядок означає порожнє/невідоме значення або відсутність об'єкта. Це не serial та не шлях профілю. Ігрове ім'я/титул не перекладається мовою IDE.

<a name="uo-name-поведінка"></a>
### Поведінка

- Читаються вже отримані локальні дані. Запит не відкриває статус і не змушує сервер надіслати оновлення. Після смерті, переходу на карту або видалення об'єкта значення можуть змінитися між двома викликами.
- Це функції читання: надання результату змінної зберігає знімок. Воно не змінює характеристику персонажа. Імена нечутливі до регістру; використовуйте саме показану форму з необхідною кількістю аргументів.

<a name="uo-name-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-name-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Name();
UO.Print("Name: " + Convert.ToString(result));
```

<a name="uo-name-1-показати-текст-після-входу--прямий-скрипт"></a>
#### 1. Показати текст після входу – прямий скрипт

**Параметри та порядок виконання:**

- Параметрів немає: читається self.
- Порожній рядок опрацьовується явно; це не текст "0".

```csharp
var text = UO.Name();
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

<a name="uo-name-2-додати-текст-до-повідомлення-журналу--функція-сценарію"></a>
#### 2. Додати текст до повідомлення журналу — функція сценарію

**Параметри та порядок виконання:**

- Читається свій персонаж, значення зберігається рядком.
- Оператор + з'єднує рядки; Convert.ToString для цього результату не потрібний.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.Name();
    UO.Print("Player имя: " + text);
    return null;
}
```

<a name="uo-name-3-порівняти-два-знімки--клас-сценарію"></a>
#### 3. Порівняти два знімки – клас сценарію

**Параметри та порядок виконання:**

- Обидва виклики відносяться до self; UO.Wait задає паузу 1000 мс.
- Різниця може означати оновлення даних або вихід зі світу. Приклад не змінює ім'я чи титул.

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
        var previous = UO.Name();
        await Delay(1000);
        var current = UO.Name();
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

---

<a name="uo-picking"></a>
## UO.Picking

[Українська](UO-Topic-items#uo-picking) · [Русский](RU-UO-Topic-items#uo-picking) · [English](EN-UO-Topic-items#uo-picking) · [Deutsch](DE-UO-Topic-items#uo-picking) · [Français](FR-UO-Topic-items#uo-picking) · [Italiano](IT-UO-Topic-items#uo-picking) · [Español](ES-UO-Topic-items#uo-picking) · [繁體中文](ZH-TW-UO-Topic-items#uo-picking) · [日本語](JA-UO-Topic-items#uo-picking) · [한국어](KO-UO-Topic-items#uo-picking)

<a name="uo-picking-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Picking();
```

Перевіряє, чи курсор клієнта зайнятий піднятим предметом.

<a name="uo-picking-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-picking-повернене-значення"></a>
### Повернене значення

int 1 - ItemHold.Enabled встановлений; 0 — не встановлено. Це стан клієнта, що не ID і не підтвердження серверної доставки. Враховується предмет, піднятий мишею чи іншим скриптом.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-picking-поведінка"></a>
### Поведінка

- Читання не піднімає та не скидає предмет.
- Для власного перенесення перевіряйте також результат Drag/DragItem; чужий зайнятий курсор не означає, що потрібний предмет успішно взято.

<a name="uo-picking-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-picking-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Picking();
UO.Print("Picking: " + Convert.ToString(result));
```

<a name="uo-picking-1-показати-стан---прямий-скрипт"></a>
#### 1. Показати стан - прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає.
- Виводиться 1 або 0.

```csharp
UO.Print(Convert.ToString(UO.Picking()));
```

<a name="uo-picking-2-перевірити-зайняті-руки-до-захоплення--функція-сценарію"></a>
#### 2. Перевірити зайняті руки до захоплення – функція сценарію

**Параметри та порядок виконання:**

- Один аргумент Drag означає весь стек і timeout = 0.
- Picking перевіряє загальний курсор клієнта. Не запускайте два незалежні перенесення одночасно.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Picking() == 0))
    {
        if (Truth(UO.Drag("loot")))
        {
            var dropped = UO.DropItem("backpack", -1, -1, 0);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-picking-3-дочекайтеся-вільного-курсору-з-обмеженням---клас-сценарію"></a>
#### 3. Дочекайтеся вільного курсору з обмеженням - клас сценарію

**Параметри та порядок виконання:**

- Перевірка повторюється до двадцяти разів з паузами по 50 мс.
- Команда не звільняє курсор і не скасовує чуже перенесення.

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
        var tries = 0;
        while (Truth(UO.Picking()) && Truth(tries < 20))
        {
            await Delay(50);
            tries = tries + 1;
        }

        if (Truth(UO.Picking()))
        {
            UO.Print("Cursor is still occupied");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-receiveobjectname"></a>
## UO.ReceiveObjectName

[Українська](UO-Topic-items#uo-receiveobjectname) · [Русский](RU-UO-Topic-items#uo-receiveobjectname) · [English](EN-UO-Topic-items#uo-receiveobjectname) · [Deutsch](DE-UO-Topic-items#uo-receiveobjectname) · [Français](FR-UO-Topic-items#uo-receiveobjectname) · [Italiano](IT-UO-Topic-items#uo-receiveobjectname) · [Español](ES-UO-Topic-items#uo-receiveobjectname) · [繁體中文](ZH-TW-UO-Topic-items#uo-receiveobjectname) · [日本語](JA-UO-Topic-items#uo-receiveobjectname) · [한국어](KO-UO-Topic-items#uo-receiveobjectname)

<a name="uo-receiveobjectname-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.ReceiveObjectName(object? arg0);
void UO.ReceiveObjectName(object? arg0, object? arg1);
```

Запитує ім'я single-click запитом.

<a name="uo-receiveobjectname-параметри"></a>
### Параметри

- `id` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `timeout` - Необов'язковий int, мілісекунди; за замовчуванням 0. Негативне значення не додає очікування.

<a name="uo-receiveobjectname-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-receiveobjectname-поведінка"></a>
### Поведінка

- Bridge.ReceiveObjectName викликає Click(id), потім чекає до max(0,timeout), поки GetName(id) порожньо; паузи не більше 25 ms. Вже відоме ім'я завершує очікування одразу.
- Без timeout виконується лише Click. Ім'я, що повертається, немає: прочитайте GetName окремо; Закінчення очікування може означати timeout.

<a name="uo-receiveobjectname-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-receiveobjectname-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.ReceiveObjectName");
UO.ReceiveObjectName("lasttarget");
```

<a name="uo-receiveobjectname-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує ім'я single-click запитом.

```csharp
UO.ReceiveObjectName("lasttarget");
```

<a name="uo-receiveobjectname-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Bridge.ReceiveObjectName викликає Click(id), потім чекає до max(0,timeout), поки GetName(id) порожньо; паузи не більше 25 ms. Вже відоме ім'я завершує очікування одразу.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.ReceiveObjectName("lasttarget", 1000);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-receiveobjectname-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Без timeout виконується лише Click. Ім'я, що повертається, немає: прочитайте GetName окремо; Закінчення очікування може означати timeout.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ReceiveObjectName(id, 1000);
            UO.Print(UO.GetName(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-ticksuse"></a>
## UO.TicksUse

[Українська](UO-Topic-items#uo-ticksuse) · [Русский](RU-UO-Topic-items#uo-ticksuse) · [English](EN-UO-Topic-items#uo-ticksuse) · [Deutsch](DE-UO-Topic-items#uo-ticksuse) · [Français](FR-UO-Topic-items#uo-ticksuse) · [Italiano](IT-UO-Topic-items#uo-ticksuse) · [Español](ES-UO-Topic-items#uo-ticksuse) · [繁體中文](ZH-TW-UO-Topic-items#uo-ticksuse) · [日本語](JA-UO-Topic-items#uo-ticksuse) · [한국어](KO-UO-Topic-items#uo-ticksuse)

<a name="uo-ticksuse-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.TicksUse();
```

Читає збережену позначку TicksUse.

<a name="uo-ticksuse-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-ticksuse-повернене-значення"></a>
### Повернене значення

int - позначка UO.Timer в десятих частках секунди від старту runtime. 0 - позначка ще не встановлена ​​або подія була в першу десяту секунди; це не мілісекунди та не календарний час.

<a name="uo-ticksuse-поведінка"></a>
### Поведінка

- Повертає поле ticksUse. Його оновлює UseObject; це не автоматичне відстеження всіх ручних/серверних дій. Сама команда позначку не змінює.
- UO.Timer() - позначка обчислює вік десятих секунди. Між різними runtime позначки не порівнюються.

<a name="uo-ticksuse-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-ticksuse-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.TicksUse();
UO.Print("TicksUse: " + Convert.ToString(result));
```

<a name="uo-ticksuse-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Читає збережену позначку TicksUse.

```csharp
var stamp = UO.TicksUse();
UO.Print(stamp);
```

<a name="uo-ticksuse-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Повертає поле ticksUse. Його оновлює UseObject; це не автоматичне відстеження всіх ручних/серверних дій. Сама команда позначку не змінює.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var stamp = UO.TicksUse();
    var ageTenths = UO.Timer() - stamp;
    UO.Print(ageTenths);
    return null;
}
```

<a name="uo-ticksuse-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- UO.Timer() - позначка обчислює вік десятих секунди. Між різними runtime позначки не порівнюються.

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
        var before = UO.TicksUse();
        UO.Wait(250);
        var after = UO.TicksUse();
        UO.Print(before = after);
        return null;
    }
}
```

---

<a name="uo-updateobject"></a>
## UO.UpdateObject

[Українська](UO-Topic-items#uo-updateobject) · [Русский](RU-UO-Topic-items#uo-updateobject) · [English](EN-UO-Topic-items#uo-updateobject) · [Deutsch](DE-UO-Topic-items#uo-updateobject) · [Français](FR-UO-Topic-items#uo-updateobject) · [Italiano](IT-UO-Topic-items#uo-updateobject) · [Español](ES-UO-Topic-items#uo-updateobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-updateobject) · [日本語](JA-UO-Topic-items#uo-updateobject) · [한국어](KO-UO-Topic-items#uo-updateobject)

<a name="uo-updateobject-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.UpdateObject(object? arg0);
```

Вимагає оновлення вже завантаженого об'єкта.

<a name="uo-updateobject-параметри"></a>
### Параметри

- `id` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `ObjID` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `serialOrName` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.

<a name="uo-updateobject-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-updateobject-поведінка"></a>
### Поведінка

- Для Mobile викликається RequestMobileStatus(..., true), для Item - SingleClick. Якщо serial немає в обох локальних таблицях, дії немає. Це не завантаження невідомого об'єкта та не підтвердження оновлення.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

<a name="uo-updateobject-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-updateobject-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.UpdateObject");
UO.UpdateObject(UO.GetSerial("lasttarget"));
```

<a name="uo-updateobject-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Вимагає оновлення вже завантаженого об'єкта.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UpdateObject(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-updateobject-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Для Mobile викликається RequestMobileStatus(..., true), для Item - SingleClick. Якщо serial немає в обох локальних таблицях, дії немає. Це не завантаження невідомого об'єкта та не підтвердження оновлення.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UpdateObject(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-updateobject-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.UpdateObject(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-usefromground"></a>
## UO.UseFromGround

[Українська](UO-Topic-items#uo-usefromground) · [Русский](RU-UO-Topic-items#uo-usefromground) · [English](EN-UO-Topic-items#uo-usefromground) · [Deutsch](DE-UO-Topic-items#uo-usefromground) · [Français](FR-UO-Topic-items#uo-usefromground) · [Italiano](IT-UO-Topic-items#uo-usefromground) · [Español](ES-UO-Topic-items#uo-usefromground) · [繁體中文](ZH-TW-UO-Topic-items#uo-usefromground) · [日本語](JA-UO-Topic-items#uo-usefromground) · [한국어](KO-UO-Topic-items#uo-usefromground)

<a name="uo-usefromground-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.UseFromGround(object? arg0);
int UO.UseFromGround(object? arg0, object? arg1);
```

Шукає об'єкт заданого graphic на землі/у світі та відразу викликає його застосування. Зазвичай використовується для предметів, що лежать поруч, наприклад для відкриття рюкзака. Важлива особливість цього runtime: пошук заснований на FindType та може знайти також mobile з таким body; це не суворо item-only вибірка. Для предметів із явним радіусом та вибором найближчого використовуйте UseType(..., ground, ...).

<a name="uo-usefromground-параметри"></a>
### Параметри

- `type` — Обов'язковий graphic. Наприклад 0x0E75 - рюкзак. Число або числове hex-рядок; від'ємне число/0xFFFF — будь-який graphic. Значення тіла, наприклад 0x0190 (чоловік) та 0x0191 (жінка), можуть вибрати mobile; не підставляйте їх замість type предмета. Одночасно два типи цією формою не передаються.
- `color` — Необов'язковий hue, за замовчуванням -1 (будь-який). Негативне число / 0xFFFF - будь-який, 0 - тільки hue 0. Інших параметрів немає: container, distance, nearest та maxZ у цю команду не додають.

<a name="uo-usefromground-повернене-значення"></a>
### Повернене значення

int — serial першого знайденого об'єкта, переданого UseObject, або 0. Це не кількість об'єктів, не graphic і не true/false. Об'єкт можна знайти, але сервер може заборонити застосування. Перевіряйте id != 0 та окремо очікуваний ігровий ефект.

<a name="uo-usefromground-поведінка"></a>
### Поведінка

- Використовує поточні FindDistance та FindVertical, враховує Ignore. Контейнер пошуку фіксований як ground, вкладений вміст не обходиться. Mobiles виключають self; по життю/видимості/notoriety окремого обмеження немає.
- Оновлює FindItem/FindCount/GetFoundItems всіма збігами пошуку, але застосовує лише перший результат. Найближчий не гарантований; світові предмети перевіряються раніше mobiles.
- Не підбирає предмет у рюкзак, не переміщає персонажа, не чекає на відповідь сервера або закінчення target. За відсутності збігу друкує повідомлення. Для пошуку без дії використовуйте [UO.FindType](UO-Topic-search#uo-findtype).

<a name="uo-usefromground-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-usefromground-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.UseFromGround(0x0E75);
UO.Print("UseFromGround: " + Convert.ToString(result));
```

<a name="uo-usefromground-1-відкрити-лежачий-рюкзак-стандартного-типу---прямий-скрипт"></a>
#### 1. Відкрити лежачий рюкзак стандартного типу - прямий скрипт

**Параметри та порядок виконання:**

- Тільки type; будь-який hue. Використовуються поточні FindDistance/FindVertical. bag - ID першого результату, а не обов'язково найближчого. Вміст відкриється, лише якщо сервер дозволить.

```csharp
var bag = UO.UseFromGround(0x0E75);
if (Truth(bag != 0))
{
    UO.AddObject("ground_bag", bag);
}
else
{
    UO.Print("No loaded ground backpack matches the search settings");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-usefromground-2-застосувати-рюкзак-потрібного-фарбування-поряд-на-тій-самій-висоті--функція-сценарію"></a>
#### 2. Застосувати рюкзак потрібного фарбування поряд на тій самій висоті – функція сценарію

**Параметри та порядок виконання:**

- Пошук обмежений двома клітинами та однаковою Z. Колір 0x0044 дано для прикладу: замініть на hue своєї речі. Параметри відновлюються навіть при помилці.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var oldDistance = UO.FindDistance();
    var oldZ = UO.FindVertical();
    try
    {
        UO.FindDistance(2);
        UO.FindVertical(0);
        var bag = UO.UseFromGround(0x0E75, 0x0044);
        if (Truth(bag != 0))
        {
            UO.AddObject("colored_ground_bag", bag);
        }
    }
    finally
    {
        UO.FindDistance(oldDistance);
        UO.FindVertical(oldZ);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-usefromground-3-повна-функція-з-явним-радіусом-пошуку--клас-сценарію"></a>
#### 3. Повна функція з явним радіусом пошуку – клас сценарію

**Параметри та порядок виконання:**

- radius задає FindDistance, а не третій аргумент UseFromGround. 3000 мс - час перегляду прикладу, не підтвердження відкриття; тип вікна 3 - контейнер. У Find* залишаються результати цього пошуку.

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
        var selected = OpenGroundBagWithin(2);
        if (Truth(selected != 0))
        {
            await Delay(3000);
            UO.CloseClientUIWindow(3, selected);
        }

        return null;
    }

    dynamic OpenGroundBagWithin(dynamic radius)
    {
        var previous = UO.FindDistance();
        try
        {
            UO.FindDistance(radius);
            return UO.UseFromGround(0x0E75, -1);
        }
        finally
        {
            UO.FindDistance(previous);
        }
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
