# Команди UO 18

<a name="entry-api-uo-getworlditems"></a>

[Українська](UO-Commands-18#entry-api-uo-getworlditems) · [Русский](RU-UO-Commands-18#entry-api-uo-getworlditems) · [English](EN-UO-Commands-14#entry-api-uo-getworlditems) · [Deutsch](DE-UO-Commands-15#entry-api-uo-getworlditems) · [Français](FR-UO-Commands-15#entry-api-uo-getworlditems) · [Italiano](IT-UO-Commands-14#entry-api-uo-getworlditems) · [Español](ES-UO-Commands-15#entry-api-uo-getworlditems) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getworlditems) · [日本語](JA-UO-Commands-16#entry-api-uo-getworlditems) · [한국어](KO-UO-Commands-15#entry-api-uo-getworlditems)

<a name="entry-api-uo-getworlditems-uogetworlditems"></a>
## UO.GetWorldItems

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getworlditems-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetWorldItems();
dynamic UO.GetWorldItems(object? @type);
dynamic UO.GetWorldItems(object? @type, object? color);
dynamic UO.GetWorldItems(object? @type, object? color, object? distance);
dynamic UO.GetWorldItems(object? @type, object? color, object? distance, object? container);
dynamic UO.GetWorldItems(object? @type, object? color, object? distance, object? container, object? nearest);
dynamic UO.GetWorldItems(object? @type, object? color, object? distance, object? container, object? nearest, object? maxZ);
```

Повертає масив ID предметів світу чи обраного контейнера.

<a name="entry-api-uo-getworlditems-параметри"></a>
### Параметри

- `type` - Перший аргумент фільтрованої форми: graphic/type, -1 або 0xFFFF - будь-який. Це не serial. Без будь-яких аргументів використовується окрема форма без фільтрації.
- `color` - Hue; за замовчуванням -1, будь-який колір. 0xFFFF також допускає будь-який hue.
- `distance` — Радіус у клітинах X/Y. Негативне значення або відсутність використовують FindDistance; 0 означає ту ж клітину. Для контейнера перевіряється відстань до контейнера, чи не його внутрішні X/Y.
- `container` — За умовчанням земля. ground, числові 0/1 та їх рядки - земля. backpack, my та числовий -1 - прямий вміст рюкзака. Serial/hex-рядок/аліас контейнера - його прямий вміст; self вибирає предмети, чий батьківський персонаж. Невідоме ім'я та відсутній рюкзак дають порожній масив, не землю.
- `nearest` — За замовчуванням false. true сортує по відстані, потім по числовому serial. Для одного контейнера відстань у всіх результатів однакова.
- `maxZ` — Допустима різниця висот щодо self. Негативне значення або відсутність використовують FindVertical; 0 вимагає таку ж висоту. У контейнері береться висота контейнера.

<a name="entry-api-uo-getworlditems-повернене-значення"></a>
### Повернене значення

Array<int> - serial/ID предметів, не type, координати або Amount. Порожній Array без збігів. GetWorldItems() повертає всі завантажені предмети поза контейнерами без Ignore/дальності/висоти; GetWorldItems(type,...) використовує перелічені фільтри та Ignore. NPC/гравці не включаються до жодної форми.

<a name="entry-api-uo-getworlditems-поведінка"></a>
### Поведінка

- Читаються дані, які вже завантажені клієнтом. Команда не відкриває контейнер, не переміщає предмети та не завантажує об'єкти з усього сервера.
- Array - масив з індексами від 0. Зберігайте його у var, перевіряйте ArrayLength перед доступом. Елементи можуть зникнути зі світу після зйомки: перед дією перевіряйте Exists(serial).
- Знімок FindItem/FindCount/GetFoundItems не змінюється. Команда не відкриває контейнер і не оминає вкладені сумки.
- Для вимкнення обмежень недостатньо -1: це вибір поточного налаштування, а не нескінченного радіусу. Вкажіть необхідну невід'ємну distance/maxZ або використовуйте форму без аргументів для всіх завантажених предметів землі.

<a name="entry-api-uo-getworlditems-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getworlditems-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetWorldItems();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getworlditems-1-порахувати-всі-завантажені-предмети-землі--прямий-скрипт"></a>
#### 1. Порахувати всі завантажені предмети землі – прямий скрипт

**Параметри та порядок виконання:**

- Параметрів немає: спеціальна форма без фільтрів.
- Результат не означає всі предмети картки чи сервера. Ignore тут не застосовується.

```csharp
var items = UO.GetWorldItems();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getworlditems-2-знайти-найближчу-стопку-потрібного-типу-та-кольору--функція-сценарію"></a>
#### 2. Знайти найближчу стопку потрібного типу та кольору – функція сценарію

**Параметри та порядок виконання:**

- type=0x0EED - золото, color=-1 - будь-який; distance=5, container=ground, nearest=true, maxZ=3.
- Перший запис — найближчий предмет, що не ігнорується; відстань не перевіряє стіни чи доступність перенесення.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-getworlditems-3-порахувати-прямий-вміст-рюкзака---клас-сценарію"></a>
#### 3. Порахувати прямий вміст рюкзака - клас сценарію

**Параметри та порядок виконання:**

- Будь-які type/color; my вибирає рюкзак. Відстань 20 та перепад Z 255 відносяться до контейнера. false зберігає вихідний порядок.
- Вважаються прямі items, не одиниці в стосах і вміст вкладених сумок. Без рюкзака вертається порожній Array.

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
        var items = UO.GetWorldItems(-1, -1, 20, "my", false, 255);
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<a name="entry-api-uo-getworlditems-uo-getworlditems-execution"></a>
<a name="entry-api-uo-getworlditems-виконання-в-рушії"></a>
### Виконання в рушії

- [`CompactGetWorldItems`](Runtime-Helpers-7#helper-7b246506ce8aa342). Збирає ідентифікатори завантажених предметів. Застосовує фільтри й Ignore, один раз вимірює відстань до кожного потрібного предмета або перевіряє відстань і висоту контейнера для всього вмісту.

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getworlditems-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getworlditems-uogetworlditems--uogetworlditems"></a>
#### `UO.GetWorldItems()` — `UO.GetWorldItems()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-3#helper-3ee46aa96884a1b4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](Runtime-Helpers-2#helper-23d42981a758d0ff): `bridge.GetWorldItems()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getworlditems":

                    return new InjectionValue(bridge.GetWorldItems().Select(serial => new InjectionValue(serial)).ToArray());
```

<a name="entry-api-uo-getworlditems-uogetworlditemstype--uogetworlditemsany"></a>
#### `UO.GetWorldItems(type)` — `UO.GetWorldItems(Any)`

**Параметри:** `type` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`](Runtime-Helpers-A#helper-a64048af6a052cfa).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](Runtime-Helpers-7#helper-7b246506ce8aa342): `CompactGetWorldItems(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<a name="entry-api-uo-getworlditems-uogetworlditemstype-color--uogetworlditemsanyany"></a>
#### `UO.GetWorldItems(type, color)` — `UO.GetWorldItems(Any,Any)`

**Параметри:** `type` (Any), `color` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`](Runtime-Helpers-A#helper-a64048af6a052cfa).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](Runtime-Helpers-7#helper-7b246506ce8aa342): `CompactGetWorldItems(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<a name="entry-api-uo-getworlditems-uogetworlditemstype-color-distance--uogetworlditemsanyanyany"></a>
#### `UO.GetWorldItems(type, color, distance)` — `UO.GetWorldItems(Any,Any,Any)`

**Параметри:** `type` (Any), `color` (Any), `distance` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`](Runtime-Helpers-A#helper-a64048af6a052cfa).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](Runtime-Helpers-7#helper-7b246506ce8aa342): `CompactGetWorldItems(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<a name="entry-api-uo-getworlditems-uogetworlditemstype-color-distance-container--uogetworlditemsanyanyanyany"></a>
#### `UO.GetWorldItems(type, color, distance, container)` — `UO.GetWorldItems(Any,Any,Any,Any)`

**Параметри:** `type` (Any), `color` (Any), `distance` (Any), `container` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`](Runtime-Helpers-A#helper-a64048af6a052cfa).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](Runtime-Helpers-7#helper-7b246506ce8aa342): `CompactGetWorldItems(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<a name="entry-api-uo-getworlditems-uogetworlditemstype-color-distance-container-nearest--uogetworlditemsanyanyanyanyany"></a>
#### `UO.GetWorldItems(type, color, distance, container, nearest)` — `UO.GetWorldItems(Any,Any,Any,Any,Any)`

**Параметри:** `type` (Any), `color` (Any), `distance` (Any), `container` (Any), `nearest` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`](Runtime-Helpers-A#helper-a64048af6a052cfa).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](Runtime-Helpers-7#helper-7b246506ce8aa342): `CompactGetWorldItems(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<a name="entry-api-uo-getworlditems-uogetworlditemstype-color-distance-container-nearest-maxz--uogetworlditemsanyanyanyanyanyany"></a>
#### `UO.GetWorldItems(type, color, distance, container, nearest, maxZ)` — `UO.GetWorldItems(Any,Any,Any,Any,Any,Any)`

**Параметри:** `type` (Any), `color` (Any), `distance` (Any), `container` (Any), `nearest` (Any), `maxZ` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`](Runtime-Helpers-A#helper-a64048af6a052cfa).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](Runtime-Helpers-7#helper-7b246506ce8aa342): `CompactGetWorldItems(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getworldnum"></a>

[Українська](UO-Commands-18#entry-api-uo-getworldnum) · [Русский](RU-UO-Commands-18#entry-api-uo-getworldnum) · [English](EN-UO-Commands-14#entry-api-uo-getworldnum) · [Deutsch](DE-UO-Commands-15#entry-api-uo-getworldnum) · [Français](FR-UO-Commands-15#entry-api-uo-getworldnum) · [Italiano](IT-UO-Commands-14#entry-api-uo-getworldnum) · [Español](ES-UO-Commands-15#entry-api-uo-getworldnum) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getworldnum) · [日本語](JA-UO-Commands-16#entry-api-uo-getworldnum) · [한국어](KO-UO-Commands-15#entry-api-uo-getworldnum)

<a name="entry-api-uo-getworldnum-uogetworldnum"></a>
## UO.GetWorldNum

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getworldnum-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetWorldNum();
```

Читає номер поточної картки із моделі клієнта.

<a name="entry-api-uo-getworldnum-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getworldnum-повернене-значення"></a>
### Повернене значення

int — індекс поточної картки клієнта, зазвичай 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas, 4=Tokuno, 5=Ter Mur. Сервер користувача може використовувати інший набір карт. 0 - повноцінна карта, не ознака помилки.

<a name="entry-api-uo-getworldnum-поведінка"></a>
### Поведінка

- Читаються вже отримані локальні дані. Запит не відкриває статус і не змушує сервер надіслати оновлення. Після смерті, переходу на карту або видалення об'єкта значення можуть змінитися між двома викликами.
- C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getworldnum-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getworldnum-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetWorldNum();
UO.Print("GetWorldNum: " + Convert.ToString(result));
```

<a name="entry-api-uo-getworldnum-1-вивести-поточне-значення-свого-персонажа---прямий-скрипт"></a>
#### 1. Вивести поточне значення свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Виклик без аргументів відноситься до self. Номер поточної картки зберігається у value.
- Convert.ToString перетворює число для виведення і не змінює значення результату.

```csharp
var value = UO.GetWorldNum();
UO.Print("GetWorldNum: " + Convert.ToString(value));
```

<a name="entry-api-uo-getworldnum-2-використовувати-значення-у-прикладній-перевірці--функція-сценарію"></a>
#### 2. Використовувати значення у прикладній перевірці – функція сценарію

**Параметри та порядок виконання:**

- Значення читається одного разу без аргументів. Номер поточної картки використовується у наведеному розрахунку або за умови.
- Числові пороги — приклад умов скрипту, а чи не нові межі клієнта. Поле зберігає серверні одиниці та обмеження, описані вище.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetWorldNum();
    var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), value);
    UO.Print("Land record length: " + Convert.ToString(ArrayLength(land)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getworldnum-3-спостерігати-зміну-за-одну-секунду--клас-сценарію"></a>
#### 3. Спостерігати зміну за одну секунду – клас сценарію

**Параметри та порядок виконання:**

- Обидва дзвінки без аргументу читають своє поточне значення. UO.Wait(1000) дає паузу в мілісекундах між знімками.
- Порівняється зміна: номер поточної картки. Приклад нічого не змінює у світі і не чекає нескінченно. Події всередині цієї секунди можуть бути пропущені.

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
        var before = UO.GetWorldNum();
        await Delay(1000);
        var after = UO.GetWorldNum();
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getworldnum-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getworldnum-uogetworldnum--uogetworldnum"></a>
#### `UO.GetWorldNum()` — `UO.GetWorldNum()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetWorldNum]`](Runtime-Helpers-3#helper-3e83ff8d4824923d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.WorldNumber
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getworldtilesarray"></a>

[Українська](UO-Commands-18#entry-api-uo-getworldtilesarray) · [Русский](RU-UO-Commands-18#entry-api-uo-getworldtilesarray) · [English](EN-UO-Commands-14#entry-api-uo-getworldtilesarray) · [Deutsch](DE-UO-Commands-15#entry-api-uo-getworldtilesarray) · [Français](FR-UO-Commands-15#entry-api-uo-getworldtilesarray) · [Italiano](IT-UO-Commands-15#entry-api-uo-getworldtilesarray) · [Español](ES-UO-Commands-15#entry-api-uo-getworldtilesarray) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getworldtilesarray) · [日本語](JA-UO-Commands-16#entry-api-uo-getworldtilesarray) · [한국어](KO-UO-Commands-15#entry-api-uo-getworldtilesarray)

<a name="entry-api-uo-getworldtilesarray-uogetworldtilesarray"></a>
## UO.GetWorldTilesArray

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getworldtilesarray-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetWorldTilesArray(object? minX, object? minY, object? maxX, object? maxY, object? map);
```

Читає розширені записи землі, записів над землею та завантажених світових предметів у вибраній галузі.

<a name="entry-api-uo-getworldtilesarray-параметри"></a>
### Параметри

- `minX` - Перша межа X прямокутника, включена; 0…65535.
- `minY` - Перша межа Y прямокутника, включена; 0…65535.
- `maxX` - Друга включена межа X; менша/велика із двох X вибираються автоматично.
- `maxY` - Друга включена межа Y; менша/велика із двох Y вибираються автоматично.
- `map` — Номер картки. Якщо цей аргумент відсутній у вибраній формі, використовується поточна карта. Справжній клієнт читає лише плитки з поточної завантаженої карти.

<a name="entry-api-uo-getworldtilesarray-повернене-значення"></a>
### Повернене значення

Array записи. Кожен елемент result[i] має такий формат:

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

ArrayLength(result) - число записів, не число клітин і не число кроків маршруту. Результат може бути пустим. Один x/y може мати кілька записів з різними Z. Запис "object" має serial; запис "static" немає придатного serial.

<a name="entry-api-uo-getworldtilesarray-поведінка"></a>
### Поведінка

- Дані належать до поточної завантаженої картки. Інша карта чи недоступна клітина дають порожній масив. Прямі запити тайлів можуть додатково повідомляти про розбіжність картки; GetWorldCell та GetWorldTilesArray відразу повертають порожній масив без такого повідомлення.
- Індекси масивів починаються з 0. Перед читанням поля перевіряйте ArrayLength. Z означає висоту у світі; layer – властивість екіпірування з tiledata, а index – порядковий номер запису клітини.
- Статична частина використовує GetStaticTiles: його поточна вибірка включає також Multi/Item. Світовий Item може додатково бути присутнім як "object" з serial; не рахуйте кожен запис унікальним предметом.
- GetWorldTilesArray обмежує область 1 000 000 клітин. Перевищення або координати поза 0…65535/map поза 0…255 викликають помилку команди, а не частковий масив. Для найчастішого опитування вибирайте невелику область.

<a name="entry-api-uo-getworldtilesarray-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getworldtilesarray-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getworldtilesarray-1-порахувати-та-перерахувати-записи--прямий-скрипт"></a>
#### 1. Порахувати та перерахувати записи — прямий скрипт

**Параметри та порядок виконання:**

- GetWorldCell читає одну клітинку; GetWorldTilesArray у цьому прикладі читає квадрат 3×3 з включеними межами.
- cells[i] - вкладений масив. tile[0] - категорія, [2] - graphic, [5] - Z.

```csharp
var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
var i = 0;
while (Truth(i < ArrayLength(cells)))
{
    var tile = cells[i];
    UO.Print(tile[0] + ": " + Convert.ToString(tile[2]) + ", Z=" + Convert.ToString(tile[5]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getworldtilesarray-2-показати-тільки-записи-з-serial-предмета--функція-сценарію"></a>
#### 2. Показати тільки записи з serial предмета – функція сценарію

**Параметри та порядок виконання:**

- Область вибирається координатами, а чи не контейнером.
- Перевірка kind="object" відокремлює серійні предмети від землі/статики; [1] містить serial.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
    var i = 0;
    while (Truth(i < ArrayLength(cells)))
    {
        var tile = cells[i];
        if (Truth(tile[0] == "object"))
        {
            UO.Print("Object serial: " + Convert.ToString(tile[1]));
        }

        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getworldtilesarray-3-відібрати-записи-на-висоті-персонажа--клас-сценарію"></a>
#### 3. Відібрати записи на висоті персонажа – клас сценарію

**Параметри та порядок виконання:**

- tile[5] та GetZ() порівнюються в однакових одиницях світової висоти.
- Рівність Z фільтрує основу, але не означає прохідність або збіг поверху цілком.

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
        var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
        var i = 0;
        while (Truth(i < ArrayLength(cells)))
        {
            var tile = cells[i];
            if (Truth(tile[5] == UO.GetZ()))
            {
                UO.Print(tile[8]);
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getworldtilesarray-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getworldtilesarray-uogetworldtilesarrayminx-miny-maxx-maxy-map--uogetworldtilesarrayanyanyanyanyany"></a>
#### `UO.GetWorldTilesArray(minX, minY, maxX, maxY, map)` — `UO.GetWorldTilesArray(Any,Any,Any,Any,Any)`

**Параметри:** `minX` (Any), `minY` (Any), `maxX` (Any), `maxY` (Any), `map` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetWorldTilesArray`](Runtime-Helpers-5#helper-57e10f21715db6b6).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(minX)`.
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldCell`](Runtime-Helpers-9#helper-91dd49cbf390ebea): `BuildWorldCell(cellX, cellY, world, false)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](Runtime-Helpers-2#helper-23d42981a758d0ff): `bridge.GetWorldItems()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldTileRecord`](Runtime-Helpers-3#helper-326cd9f5f9963fb3): `BuildWorldTileRecord("object", serial, bridge.GetGraphics(serial), objectX, objectY, bridge.GetZ(serial), bridge.GetColor(serial), 1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetWorldTilesArray(InjectionValue minX, InjectionValue minY, InjectionValue maxX, InjectionValue maxY, InjectionValue map)

        {

            int firstX = Math.Min(NumberConversions.ToInt(minX), NumberConversions.ToInt(maxX));

            int lastX = Math.Max(NumberConversions.ToInt(minX), NumberConversions.ToInt(maxX));

            int firstY = Math.Min(NumberConversions.ToInt(minY), NumberConversions.ToInt(maxY));

            int lastY = Math.Max(NumberConversions.ToInt(minY), NumberConversions.ToInt(maxY));

            int world = NumberConversions.ToInt(map);

            if (firstX < 0 || firstY < 0 || lastX > ushort.MaxValue || lastY > ushort.MaxValue

                || world < 0 || world > byte.MaxValue)

                throw new NativeSubrutineException("World tile coordinates must be 0..65535 and the map must be 0..255.");

            if (((long)lastX - firstX + 1) * ((long)lastY - firstY + 1) > 1_000_000L)

                throw new NativeSubrutineException("World tile array is limited to 1,000,000 cells per call.");

            // Live world items have no per-result map field. Never combine the

            // current world's items with a request for a different map, or scan

            // every cell only to report the same unloaded-map failure repeatedly.

            if (world != bridge.WorldNumber)

                return new InjectionValue(Array.Empty<InjectionValue>());



            var result = new List<InjectionValue>();

            for (int cellX = firstX; cellX <= lastX; cellX++)

            for (int cellY = firstY; cellY <= lastY; cellY++)

            {

                InjectionValue cell = BuildWorldCell(cellX, cellY, world, false);

                if (cell.Kind == InjectionValueKind.Array)

                    result.AddRange(cell.Array);

            }



            foreach (int serial in bridge.GetWorldItems() ?? Array.Empty<int>())

            {

                int objectX = bridge.GetX(serial);

                int objectY = bridge.GetY(serial);

                if (objectX >= firstX && objectX <= lastX && objectY >= firstY && objectY <= lastY)

                    result.Add(BuildWorldTileRecord("object", serial, bridge.GetGraphics(serial), objectX, objectY,

                        bridge.GetZ(serial), bridge.GetColor(serial), 1));

            }

            return new InjectionValue(result.ToArray());

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getx"></a>

[Українська](UO-Commands-18#entry-api-uo-getx) · [Русский](RU-UO-Commands-18#entry-api-uo-getx) · [English](EN-UO-Commands-14#entry-api-uo-getx) · [Deutsch](DE-UO-Commands-15#entry-api-uo-getx) · [Français](FR-UO-Commands-15#entry-api-uo-getx) · [Italiano](IT-UO-Commands-15#entry-api-uo-getx) · [Español](ES-UO-Commands-15#entry-api-uo-getx) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getx) · [日本語](JA-UO-Commands-16#entry-api-uo-getx) · [한국어](KO-UO-Commands-15#entry-api-uo-getx)

<a name="entry-api-uo-getx-uogetx"></a>
## UO.GetX

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getx-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetX();
int UO.GetX(object? id);
```

Читає поле X завантаженого об'єкта чи поточного персонажа.

<a name="entry-api-uo-getx-параметри"></a>
### Параметри

- `id` — Serial/ID об'єкта, а не graphic/type. Число, hex-рядок, стандартне ім'я self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse або ім'я AddObject. Аліас має бути встановлений; існування перевіряється Exists. У зареєстрованій формі без аргументів використається self.

<a name="entry-api-uo-getx-повернене-значення"></a>
### Повернене значення

int — координата X. Для невідомого об'єкта повертається 0. Нуль також є допустимою координатою. Вимірюється у клітинах для об'єктів світу; це не екранні пікселі.

<a name="entry-api-uo-getx-поведінка"></a>
### Поведінка

- Читаються останні дані, які вже відомі клієнту; запит на оновлення серверу не надсилається.
- Невідомий об'єкт та ще не отримана властивість можуть мати нульове/порожнє значення. Перевіряйте Exists та умови конкретної дії.
- Для персонажа чи предмета землі це координата світу. У предмета всередині контейнера X/Y задають положення всередині гампа; команда не переводить їх у світові координати власника.
- Читається поточна координата об'єкта. Очікуючі підтвердження кроки не перетворюються цією командою на розрахунок маршруту.

<a name="entry-api-uo-getx-приклад-csx"></a>
### Приклад .csx

```csharp
int x = UO.GetX();
UO.Print($"X = {x}");
```

<a name="entry-api-uo-getx-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getx-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetX();
UO.Print("GetX: " + Convert.ToString(result));
```

<a name="entry-api-uo-getx-1-прочитати-свою-координату--прямий-скрипт"></a>
#### 1. Прочитати свою координату — прямий скрипт

**Параметри та порядок виконання:**

- Форма без аргументу вибирає self, поточного персонажа.
- position містить координати X, а не serial.

```csharp
var position = UO.GetX();
UO.Print("X: " + Convert.ToString(position));
```

<a name="entry-api-uo-getx-2-порівняти-з-вибраним-персонажем--функція-сценарію"></a>
#### 2. Порівняти з вибраним персонажем – функція сценарію

**Параметри та порядок виконання:**

- lasttarget повинен вказувати на завантаженого персонажа чи предмет землі.
- delta - Різниця по одній осі. Вона не є довжиною маршруту; Значення може бути негативним.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var other = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(other)))
    {
        var delta = UO.GetX(other) - UO.GetX();
        UO.Print("Difference: " + Convert.ToString(delta));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getx-3-запамятати-точку-та-порівняти-пізніше--клас-сценарію"></a>
#### 3. Запам'ятати точку та порівняти пізніше – клас сценарію

**Параметри та порядок виконання:**

- id="self" - явна форма вибору персонажа. UO.Wait=500 мілісекунд.
- Порівняння показує зміну тільки осі X. Зміна іншої осі або поворот тут не враховуються.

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
        var before = UO.GetX("self");
        await Delay(500);
        var after = UO.GetX("self");
        if (Truth(before != after))
        {
            UO.Print("Coordinate changed");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getx-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getx-uogetx--uogetx"></a>
#### `UO.GetX()` — `UO.GetX()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](Runtime-Helpers-3#helper-387ce7e60dc28bc5).
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](Runtime-Helpers-2#helper-27cc446e7a443f4f): `GetX("self")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetX() => GetX("self");
```

<a name="entry-api-uo-getx-uogetxid--uogetxany"></a>
#### `UO.GetX(id)` — `UO.GetX(Any)`

**Параметри:** `id` (Any/Integer/String)

**Результат:** `int` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-A#helper-a1c6fff6233af7f7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getx": return new InjectionValue(bridge.GetX(Arg(0, bridge.Self)));
```

<a name="entry-api-uo-getx-uogetxid--uogetxinteger"></a>
#### `UO.GetX(id)` — `UO.GetX(Integer)`

**Параметри:** `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](Runtime-Helpers-D#helper-d2824ca78fc824ed).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetX(int id) => bridge.GetX(id);
```

<a name="entry-api-uo-getx-uogetxid--uogetxstring"></a>
#### `UO.GetX(id)` — `UO.GetX(String)`

**Параметри:** `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](Runtime-Helpers-2#helper-27cc446e7a443f4f).
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](Runtime-Helpers-D#helper-d2824ca78fc824ed): `GetX(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetX(string id) => GetX(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gety"></a>

[Українська](UO-Commands-18#entry-api-uo-gety) · [Русский](RU-UO-Commands-18#entry-api-uo-gety) · [English](EN-UO-Commands-14#entry-api-uo-gety) · [Deutsch](DE-UO-Commands-15#entry-api-uo-gety) · [Français](FR-UO-Commands-15#entry-api-uo-gety) · [Italiano](IT-UO-Commands-15#entry-api-uo-gety) · [Español](ES-UO-Commands-15#entry-api-uo-gety) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gety) · [日本語](JA-UO-Commands-16#entry-api-uo-gety) · [한국어](KO-UO-Commands-15#entry-api-uo-gety)

<a name="entry-api-uo-gety-uogety"></a>
## UO.GetY

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-gety-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetY();
int UO.GetY(object? id);
```

Читає поле Y завантаженого об'єкта чи поточного персонажа.

<a name="entry-api-uo-gety-параметри"></a>
### Параметри

- `id` — Serial/ID об'єкта, а не graphic/type. Число, hex-рядок, стандартне ім'я self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse або ім'я AddObject. Аліас має бути встановлений; існування перевіряється Exists. У зареєстрованій формі без аргументів використається self.

<a name="entry-api-uo-gety-повернене-значення"></a>
### Повернене значення

int — координата Y. Для невідомого об'єкта повертається 0. Нуль також є допустимою координатою. Вимірюється у клітинах для об'єктів світу; це не екранні пікселі.

<a name="entry-api-uo-gety-поведінка"></a>
### Поведінка

- Читаються останні дані, які вже відомі клієнту; запит на оновлення серверу не надсилається.
- Невідомий об'єкт та ще не отримана властивість можуть мати нульове/порожнє значення. Перевіряйте Exists та умови конкретної дії.
- Для персонажа чи предмета землі це координата світу. У предмета всередині контейнера X/Y задають положення всередині гампа; команда не переводить їх у світові координати власника.
- Читається поточна координата об'єкта. Очікуючі підтвердження кроки не перетворюються цією командою на розрахунок маршруту.

<a name="entry-api-uo-gety-приклад-csx"></a>
### Приклад .csx

```csharp
int y = UO.GetY();
UO.Print($"Y = {y}");
```

<a name="entry-api-uo-gety-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-gety-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetY();
UO.Print("GetY: " + Convert.ToString(result));
```

<a name="entry-api-uo-gety-1-прочитати-свою-координату--прямий-скрипт"></a>
#### 1. Прочитати свою координату — прямий скрипт

**Параметри та порядок виконання:**

- Форма без аргументу вибирає self, поточного персонажа.
- position містить координати Y, а не serial.

```csharp
var position = UO.GetY();
UO.Print("Y: " + Convert.ToString(position));
```

<a name="entry-api-uo-gety-2-порівняти-з-вибраним-персонажем--функція-сценарію"></a>
#### 2. Порівняти з вибраним персонажем – функція сценарію

**Параметри та порядок виконання:**

- lasttarget повинен вказувати на завантаженого персонажа чи предмет землі.
- delta - Різниця по одній осі. Вона не є довжиною маршруту; Значення може бути негативним.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var other = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(other)))
    {
        var delta = UO.GetY(other) - UO.GetY();
        UO.Print("Difference: " + Convert.ToString(delta));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gety-3-запамятати-точку-та-порівняти-пізніше--клас-сценарію"></a>
#### 3. Запам'ятати точку та порівняти пізніше – клас сценарію

**Параметри та порядок виконання:**

- id="self" - явна форма вибору персонажа. UO.Wait=500 мілісекунд.
- Порівняння показує зміну тільки осі Y. Зміна іншої осі або поворот тут не враховуються.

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
        var before = UO.GetY("self");
        await Delay(500);
        var after = UO.GetY("self");
        if (Truth(before != after))
        {
            UO.Print("Coordinate changed");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gety-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-gety-uogety--uogety"></a>
#### `UO.GetY()` — `UO.GetY()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](Runtime-Helpers-2#helper-20df63e0a5a77e91).
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](Runtime-Helpers-6#helper-69f7ecfa59f9715b): `GetY("self")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetY() => GetY("self");
```

<a name="entry-api-uo-gety-uogetyid--uogetyany"></a>
#### `UO.GetY(id)` — `UO.GetY(Any)`

**Параметри:** `id` (Any/Integer/String)

**Результат:** `int` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-B#helper-b926ee20c50367db).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "gety": return new InjectionValue(bridge.GetY(Arg(0, bridge.Self)));
```

<a name="entry-api-uo-gety-uogetyid--uogetyinteger"></a>
#### `UO.GetY(id)` — `UO.GetY(Integer)`

**Параметри:** `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](Runtime-Helpers-E#helper-ec5432aa9ed31e8a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetY(int id) => bridge.GetY(id);
```

<a name="entry-api-uo-gety-uogetyid--uogetystring"></a>
#### `UO.GetY(id)` — `UO.GetY(String)`

**Параметри:** `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](Runtime-Helpers-6#helper-69f7ecfa59f9715b).
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](Runtime-Helpers-E#helper-ec5432aa9ed31e8a): `GetY(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetY(string id) => GetY(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getyellowbar"></a>

[Українська](UO-Commands-18#entry-api-uo-getyellowbar) · [Русский](RU-UO-Commands-18#entry-api-uo-getyellowbar) · [English](EN-UO-Commands-14#entry-api-uo-getyellowbar) · [Deutsch](DE-UO-Commands-15#entry-api-uo-getyellowbar) · [Français](FR-UO-Commands-15#entry-api-uo-getyellowbar) · [Italiano](IT-UO-Commands-15#entry-api-uo-getyellowbar) · [Español](ES-UO-Commands-15#entry-api-uo-getyellowbar) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getyellowbar) · [日本語](JA-UO-Commands-16#entry-api-uo-getyellowbar) · [한국어](KO-UO-Commands-15#entry-api-uo-getyellowbar)

<a name="entry-api-uo-getyellowbar-uogetyellowbar"></a>
## UO.GetYellowBar

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getyellowbar-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetYellowBar(object? id);
```

Перевіряє прапор жовтої смуги mobile здоров'я.

<a name="entry-api-uo-getyellowbar-параметри"></a>
### Параметри

- `id` — Обов'язковий serial/ID конкретного об'єкта: int, hex-рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відкриває. Аргумент обов'язковий; для себе передайте self.

<a name="entry-api-uo-getyellowbar-повернене-значення"></a>
### Повернене значення

int 1 — завантажений mobile має ознаку IsYellowHits. int 0 — ознака відсутня, об'єкт не є mobile, невідомий чи видалений. Це серверний/сумісний прапор, а не колір теми IDE і не кількість HP. Відсутність прапора не доводить уразливість: сервер може позначати захист інакше.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-getyellowbar-поведінка"></a>
### Поведінка

- Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.
- Результат відноситься до моменту читання. Після UO.Wait або іншої дії об'єкт та його прапори можуть змінитися.
- Це серверний/сумісний прапор, а не колір теми IDE і не кількість HP. Відсутність прапора не доводить уразливість: сервер може позначати захист інакше.

<a name="entry-api-uo-getyellowbar-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getyellowbar-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetYellowBar("self");
UO.Print("GetYellowBar: " + Convert.ToString(result));
```

<a name="entry-api-uo-getyellowbar-1-перевірити-власний-стан--прямий-скрипт"></a>
#### 1. Перевірити власний стан – прямий скрипт

**Параметри та порядок виконання:**

- Аргумент self явно вибирає свого персонажа. state — лише 1/0.
- Це серверний/сумісний прапор, а не колір теми IDE і не кількість HP. Відсутність прапора не доводить уразливість: сервер може позначати захист інакше.

```csharp
var state = UO.GetYellowBar("self");
var hp = UO.GetHP("self");
UO.Print("Yellow flag: " + Convert.ToString(state));
UO.Print("Known HP: " + Convert.ToString(hp));
```

<a name="entry-api-uo-getyellowbar-2-перевірити-вибраного-mobile---функція-сценарію"></a>
#### 2. Перевірити вибраного mobile - функція сценарію

**Параметри та порядок виконання:**

- IsNpc виключає предмет та невідомий об'єкт. target зберігає один serial, а не живе посилання на змінний lasttarget.
- Результат відноситься до поля IsYellowHits. Дані оновлюються лише після отримання відповідного стану клієнтом.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetYellowBar(target);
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

<a name="entry-api-uo-getyellowbar-3-порівняти-стан-до-та-після-паузи--клас-сценарію"></a>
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
            var before = UO.GetYellowBar(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.GetYellowBar(target);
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
<a name="entry-api-uo-getyellowbar-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getyellowbar-uogetyellowbarid--uogetyellowbarany"></a>
#### `UO.GetYellowBar(id)` — `UO.GetYellowBar(Any)`

**Параметри:** `id` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetYellowBar`](Runtime-Helpers-A#helper-a959b48bda6cece1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetYellowBar`](Runtime-Helpers-4#helper-4df1b57a54e32332): `bridge.GetYellowBar(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetYellowBar(InjectionValue id) => bridge.GetYellowBar(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getz"></a>

[Українська](UO-Commands-18#entry-api-uo-getz) · [Русский](RU-UO-Commands-18#entry-api-uo-getz) · [English](EN-UO-Commands-14#entry-api-uo-getz) · [Deutsch](DE-UO-Commands-15#entry-api-uo-getz) · [Français](FR-UO-Commands-15#entry-api-uo-getz) · [Italiano](IT-UO-Commands-15#entry-api-uo-getz) · [Español](ES-UO-Commands-15#entry-api-uo-getz) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getz) · [日本語](JA-UO-Commands-16#entry-api-uo-getz) · [한국어](KO-UO-Commands-15#entry-api-uo-getz)

<a name="entry-api-uo-getz-uogetz"></a>
## UO.GetZ

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getz-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetZ();
int UO.GetZ(object? id);
```

Читає поле Z завантаженого об'єкта чи поточного персонажа.

<a name="entry-api-uo-getz-параметри"></a>
### Параметри

- `id` — Serial/ID об'єкта, а не graphic/type. Число, hex-рядок, стандартне ім'я self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse або ім'я AddObject. Аліас має бути встановлений; існування перевіряється Exists. У зареєстрованій формі без аргументів використається self.

<a name="entry-api-uo-getz-повернене-значення"></a>
### Повернене значення

int — висота Z. Для невідомого об’єкта повертається 0. Нуль також є допустимою координатою. Висота може бути від’ємною; це не шар екіпірування й не індекс статики.

<a name="entry-api-uo-getz-поведінка"></a>
### Поведінка

- Читаються останні дані, які вже відомі клієнту; запит на оновлення серверу не надсилається.
- Невідомий об'єкт та ще не отримана властивість можуть мати нульове/порожнє значення. Перевіряйте Exists та умови конкретної дії.
- Для персонажа чи предмета землі це координата світу. У предмета всередині контейнера X/Y задають положення всередині гампа; команда не переводить їх у світові координати власника.
- Читається поточна координата об'єкта. Очікуючі підтвердження кроки не перетворюються цією командою на розрахунок маршруту.

<a name="entry-api-uo-getz-приклад-csx"></a>
### Приклад .csx

```csharp
int z = UO.GetZ();
UO.Print($"Z = {z}");
```

<a name="entry-api-uo-getz-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getz-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetZ();
UO.Print("GetZ: " + Convert.ToString(result));
```

<a name="entry-api-uo-getz-1-прочитати-свою-координату--прямий-скрипт"></a>
#### 1. Прочитати свою координату — прямий скрипт

**Параметри та порядок виконання:**

- Форма без аргументу вибирає self, поточного персонажа.
- position містить висота Z, а не serial.

```csharp
var position = UO.GetZ();
UO.Print("Z: " + Convert.ToString(position));
```

<a name="entry-api-uo-getz-2-порівняти-з-вибраним-персонажем--функція-сценарію"></a>
#### 2. Порівняти з вибраним персонажем – функція сценарію

**Параметри та порядок виконання:**

- lasttarget повинен вказувати на завантаженого персонажа чи предмет землі.
- delta - Різниця по одній осі. Вона не є довжиною маршруту; Значення може бути негативним.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var other = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(other)))
    {
        var delta = UO.GetZ(other) - UO.GetZ();
        UO.Print("Difference: " + Convert.ToString(delta));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getz-3-запамятати-точку-та-порівняти-пізніше--клас-сценарію"></a>
#### 3. Запам'ятати точку та порівняти пізніше – клас сценарію

**Параметри та порядок виконання:**

- id="self" - явна форма вибору персонажа. UO.Wait=500 мілісекунд.
- Порівняння показує зміну тільки осі Z. Зміна іншої осі або поворот тут не враховуються.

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
        var before = UO.GetZ("self");
        await Delay(500);
        var after = UO.GetZ("self");
        if (Truth(before != after))
        {
            UO.Print("Coordinate changed");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getz-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getz-uogetz--uogetz"></a>
#### `UO.GetZ()` — `UO.GetZ()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](Runtime-Helpers-7#helper-7c2c437d03dd3523).
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](Runtime-Helpers-F#helper-fec2024fe8a09d3d): `GetZ("self")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetZ() => GetZ("self");
```

<a name="entry-api-uo-getz-uogetzid--uogetzany"></a>
#### `UO.GetZ(id)` — `UO.GetZ(Any)`

**Параметри:** `id` (Any/Integer/String)

**Результат:** `int` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-7#helper-7d4fbd6a2829aca8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getz": return new InjectionValue(bridge.GetZ(Arg(0, bridge.Self)));
```

<a name="entry-api-uo-getz-uogetzid--uogetzinteger"></a>
#### `UO.GetZ(id)` — `UO.GetZ(Integer)`

**Параметри:** `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](Runtime-Helpers-7#helper-752272810a7d883a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetZ(int id) => bridge.GetZ(id);
```

<a name="entry-api-uo-getz-uogetzid--uogetzstring"></a>
#### `UO.GetZ(id)` — `UO.GetZ(String)`

**Параметри:** `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](Runtime-Helpers-F#helper-fec2024fe8a09d3d).
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](Runtime-Helpers-7#helper-752272810a7d883a): `GetZ(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetZ(string id) => GetZ(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-globalchatactivechannel"></a>

[Українська](UO-Commands-18#entry-api-uo-globalchatactivechannel) · [Русский](RU-UO-Commands-18#entry-api-uo-globalchatactivechannel) · [English](EN-UO-Commands-14#entry-api-uo-globalchatactivechannel) · [Deutsch](DE-UO-Commands-15#entry-api-uo-globalchatactivechannel) · [Français](FR-UO-Commands-15#entry-api-uo-globalchatactivechannel) · [Italiano](IT-UO-Commands-15#entry-api-uo-globalchatactivechannel) · [Español](ES-UO-Commands-15#entry-api-uo-globalchatactivechannel) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-globalchatactivechannel) · [日本語](JA-UO-Commands-16#entry-api-uo-globalchatactivechannel) · [한국어](KO-UO-Commands-15#entry-api-uo-globalchatactivechannel)

<a name="entry-api-uo-globalchatactivechannel-uoglobalchatactivechannel"></a>
## UO.GlobalChatActiveChannel

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-globalchatactivechannel-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GlobalChatActiveChannel();
```

Читає ChatManager.CurrentChannelName.

<a name="entry-api-uo-globalchatactivechannel-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-globalchatactivechannel-повернене-значення"></a>
### Повернене значення

string - CurrentChannelName або порожній рядок, якщо канал не обраний.

<a name="entry-api-uo-globalchatactivechannel-поведінка"></a>
### Поведінка

- Читає ChatManager.CurrentChannelName. Порожній рядок - відсутність імені, не код помилки; вхід у канал сам не виконується.
- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

<a name="entry-api-uo-globalchatactivechannel-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-globalchatactivechannel-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GlobalChatActiveChannel();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-globalchatactivechannel-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Читає ChatManager.CurrentChannelName.

```csharp
UO.Print(UO.GlobalChatActiveChannel());
```

<a name="entry-api-uo-globalchatactivechannel-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Читає ChatManager.CurrentChannelName. Порожній рядок - відсутність імені, не код помилки; вхід у канал сам не виконується.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var channel = UO.GlobalChatActiveChannel();
    if (Truth(Len(channel) > 0))
    {
        UO.Print(channel);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-globalchatactivechannel-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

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
        var before = UO.GlobalChatActiveChannel();
        UO.Wait(500);
        var after = UO.GlobalChatActiveChannel();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-globalchatactivechannel-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-globalchatactivechannel-uoglobalchatactivechannel--uoglobalchatactivechannel"></a>
#### `UO.GlobalChatActiveChannel()` — `UO.GlobalChatActiveChannel()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-F#helper-f699f03db152709c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatActiveChannel`](Runtime-Helpers-1#helper-1d3bf3541ea9ea75): `bridge.GlobalChatActiveChannel()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "globalchatactivechannel": return new InjectionValue(bridge.GlobalChatActiveChannel());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-globalchatchannelslist"></a>

[Українська](UO-Commands-18#entry-api-uo-globalchatchannelslist) · [Русский](RU-UO-Commands-18#entry-api-uo-globalchatchannelslist) · [English](EN-UO-Commands-14#entry-api-uo-globalchatchannelslist) · [Deutsch](DE-UO-Commands-15#entry-api-uo-globalchatchannelslist) · [Français](FR-UO-Commands-15#entry-api-uo-globalchatchannelslist) · [Italiano](IT-UO-Commands-15#entry-api-uo-globalchatchannelslist) · [Español](ES-UO-Commands-15#entry-api-uo-globalchatchannelslist) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-globalchatchannelslist) · [日本語](JA-UO-Commands-16#entry-api-uo-globalchatchannelslist) · [한국어](KO-UO-Commands-15#entry-api-uo-globalchatchannelslist)

<a name="entry-api-uo-globalchatchannelslist-uoglobalchatchannelslist"></a>
## UO.GlobalChatChannelsList

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-globalchatchannelslist-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GlobalChatChannelsList();
```

Bridge повертає ChatManager.Channels.Keys.OrderBy(name => name).

<a name="entry-api-uo-globalchatchannelslist-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-globalchatchannelslist-повернене-значення"></a>
### Повернене значення

Array рядків імен каналів, відсортований на ім'я. Порожня локальна таблиця дає порожній масив.

<a name="entry-api-uo-globalchatchannelslist-поведінка"></a>
### Поведінка

- Bridge повертає ChatManager.Channels.Keys.OrderBy(name => name). Список відомий клієнту та може бути неповним до серверного оновлення.
- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

<a name="entry-api-uo-globalchatchannelslist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-globalchatchannelslist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GlobalChatChannelsList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-globalchatchannelslist-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Bridge повертає ChatManager.Channels.Keys.OrderBy(name => name).

```csharp
var channels = UO.GlobalChatChannelsList();
UO.Print(UO.GetArrayLength(channels));
```

<a name="entry-api-uo-globalchatchannelslist-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Bridge повертає ChatManager.Channels.Keys.OrderBy(name => name). Список відомий клієнту та може бути неповним до серверного оновлення.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var channels = UO.GlobalChatChannelsList();
    if (Truth(UO.GetArrayLength(channels) > 0))
    {
        UO.Print(channels[0]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-globalchatchannelslist-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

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
        var before = UO.GlobalChatChannelsList();
        UO.Wait(500);
        var after = UO.GlobalChatChannelsList();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-globalchatchannelslist-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-globalchatchannelslist-uoglobalchatchannelslist--uoglobalchatchannelslist"></a>
#### `UO.GlobalChatChannelsList()` — `UO.GlobalChatChannelsList()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-A#helper-ab8887dbb9e34da5).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GlobalChatChannels())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatChannels`](Runtime-Helpers-1#helper-118ee599099eb245): `bridge.GlobalChatChannels()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "globalchatchannelslist": return StringArray(bridge.GlobalChatChannels());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-globalchatjoinchannel"></a>

[Українська](UO-Commands-18#entry-api-uo-globalchatjoinchannel) · [Русский](RU-UO-Commands-18#entry-api-uo-globalchatjoinchannel) · [English](EN-UO-Commands-14#entry-api-uo-globalchatjoinchannel) · [Deutsch](DE-UO-Commands-15#entry-api-uo-globalchatjoinchannel) · [Français](FR-UO-Commands-15#entry-api-uo-globalchatjoinchannel) · [Italiano](IT-UO-Commands-15#entry-api-uo-globalchatjoinchannel) · [Español](ES-UO-Commands-15#entry-api-uo-globalchatjoinchannel) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-globalchatjoinchannel) · [日本語](JA-UO-Commands-16#entry-api-uo-globalchatjoinchannel) · [한국어](KO-UO-Commands-15#entry-api-uo-globalchatjoinchannel)

<a name="entry-api-uo-globalchatjoinchannel-uoglobalchatjoinchannel"></a>
## UO.GlobalChatJoinChannel

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-globalchatjoinchannel-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.GlobalChatJoinChannel(object? chName);
```

Запитує вхід до каналу глобального чату.

<a name="entry-api-uo-globalchatjoinchannel-параметри"></a>
### Параметри

- `chName` — Текст через ToString; зберігається як переданий.

<a name="entry-api-uo-globalchatjoinchannel-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-globalchatjoinchannel-поведінка"></a>
### Поведінка

- Відправляє Send_ChatJoinCommand із переданим ім'ям каналу. Наявність каналу та роздільна здатність входу визначає сервер. Ім'я локального активного каналу читається окремо.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

<a name="entry-api-uo-globalchatjoinchannel-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-globalchatjoinchannel-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.GlobalChatJoinChannel");
UO.GlobalChatJoinChannel("General");
```

<a name="entry-api-uo-globalchatjoinchannel-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує вхід до каналу глобального чату.

```csharp
UO.GlobalChatJoinChannel("General");
```

<a name="entry-api-uo-globalchatjoinchannel-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Відправляє Send_ChatJoinCommand із переданим ім'ям каналу. Наявність каналу та роздільна здатність входу визначає сервер. Ім'я локального активного каналу читається окремо.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "General";
    if (Truth(UO.IsOnline()))
    {
        UO.GlobalChatJoinChannel(message);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-globalchatjoinchannel-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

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
        SendText("General");
        return null;
    }

    void SendText(dynamic message)
    {
        if (Truth(Len(message) > 0))
        {
            UO.GlobalChatJoinChannel(message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-globalchatjoinchannel-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-globalchatjoinchannel-uoglobalchatjoinchannelchname--uoglobalchatjoinchannelany"></a>
#### `UO.GlobalChatJoinChannel(chName)` — `UO.GlobalChatJoinChannel(Any)`

**Параметри:** `chName` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-2#helper-22e59a9eced3b948).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatJoin`](Runtime-Helpers-8#helper-8dde0acad3ce0eab): `bridge.GlobalChatJoin(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "globalchatjoinchannel": bridge.GlobalChatJoin(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-globalchatleavechannel"></a>

[Українська](UO-Commands-18#entry-api-uo-globalchatleavechannel) · [Русский](RU-UO-Commands-18#entry-api-uo-globalchatleavechannel) · [English](EN-UO-Commands-14#entry-api-uo-globalchatleavechannel) · [Deutsch](DE-UO-Commands-15#entry-api-uo-globalchatleavechannel) · [Français](FR-UO-Commands-15#entry-api-uo-globalchatleavechannel) · [Italiano](IT-UO-Commands-15#entry-api-uo-globalchatleavechannel) · [Español](ES-UO-Commands-15#entry-api-uo-globalchatleavechannel) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-globalchatleavechannel) · [日本語](JA-UO-Commands-16#entry-api-uo-globalchatleavechannel) · [한국어](KO-UO-Commands-15#entry-api-uo-globalchatleavechannel)

<a name="entry-api-uo-globalchatleavechannel-uoglobalchatleavechannel"></a>
## UO.GlobalChatLeaveChannel

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-globalchatleavechannel-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.GlobalChatLeaveChannel();
```

Запитує вихід із каналу глобального чату.

<a name="entry-api-uo-globalchatleavechannel-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-globalchatleavechannel-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-globalchatleavechannel-поведінка"></a>
### Поведінка

- GlobalChatLeave відправляє Send_ChatLeaveChannelCommand. Локальна назва каналу зміниться після обробки даних чату.
- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

<a name="entry-api-uo-globalchatleavechannel-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-globalchatleavechannel-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.GlobalChatLeaveChannel");
UO.GlobalChatLeaveChannel();
```

<a name="entry-api-uo-globalchatleavechannel-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує вихід із каналу глобального чату.

```csharp
UO.GlobalChatLeaveChannel();
```

<a name="entry-api-uo-globalchatleavechannel-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- GlobalChatLeave відправляє Send_ChatLeaveChannelCommand. Локальна назва каналу зміниться після обробки даних чату.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.GlobalChatActiveChannel());
    UO.GlobalChatLeaveChannel();
    return null;
}
```

<a name="entry-api-uo-globalchatleavechannel-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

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
        UO.GlobalChatLeaveChannel();
        UO.Wait(500);
        UO.Print(UO.GlobalChatActiveChannel());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-globalchatleavechannel-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-globalchatleavechannel-uoglobalchatleavechannel--uoglobalchatleavechannel"></a>
#### `UO.GlobalChatLeaveChannel()` — `UO.GlobalChatLeaveChannel()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-F#helper-f22f86662f5910e3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatLeave`](Runtime-Helpers-A#helper-a07dd956e0152d3b): `bridge.GlobalChatLeave()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "globalchatleavechannel": bridge.GlobalChatLeave(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-globalchatsendmsg"></a>

[Українська](UO-Commands-18#entry-api-uo-globalchatsendmsg) · [Русский](RU-UO-Commands-18#entry-api-uo-globalchatsendmsg) · [English](EN-UO-Commands-14#entry-api-uo-globalchatsendmsg) · [Deutsch](DE-UO-Commands-15#entry-api-uo-globalchatsendmsg) · [Français](FR-UO-Commands-15#entry-api-uo-globalchatsendmsg) · [Italiano](IT-UO-Commands-15#entry-api-uo-globalchatsendmsg) · [Español](ES-UO-Commands-15#entry-api-uo-globalchatsendmsg) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-globalchatsendmsg) · [日本語](JA-UO-Commands-16#entry-api-uo-globalchatsendmsg) · [한국어](KO-UO-Commands-15#entry-api-uo-globalchatsendmsg)

<a name="entry-api-uo-globalchatsendmsg-uoglobalchatsendmsg"></a>
## UO.GlobalChatSendMsg

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-globalchatsendmsg-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.GlobalChatSendMsg(object? msgText);
```

Надсилає повідомлення до глобального чату.

<a name="entry-api-uo-globalchatsendmsg-параметри"></a>
### Параметри

- `msgText` — Текст через ToString; зберігається як переданий.

<a name="entry-api-uo-globalchatsendmsg-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-globalchatsendmsg-поведінка"></a>
### Поведінка

- Надсилає Send_ChatMessageCommand з переданим текстом. Канал використовує стан чату клієнта/сервера; команда не вибирає канал сама.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

<a name="entry-api-uo-globalchatsendmsg-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-globalchatsendmsg-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.GlobalChatSendMsg");
UO.GlobalChatSendMsg("Hello");
```

<a name="entry-api-uo-globalchatsendmsg-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Надсилає повідомлення до глобального чату.

```csharp
UO.GlobalChatSendMsg("Hello");
```

<a name="entry-api-uo-globalchatsendmsg-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Надсилає Send_ChatMessageCommand з переданим текстом. Канал використовує стан чату клієнта/сервера; команда не вибирає канал сама.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "Hello";
    if (Truth(UO.IsOnline()))
    {
        UO.GlobalChatSendMsg(message);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-globalchatsendmsg-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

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
        SendText("Hello");
        return null;
    }

    void SendText(dynamic message)
    {
        if (Truth(Len(message) > 0))
        {
            UO.GlobalChatSendMsg(message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-globalchatsendmsg-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-globalchatsendmsg-uoglobalchatsendmsgmsgtext--uoglobalchatsendmsgany"></a>
#### `UO.GlobalChatSendMsg(msgText)` — `UO.GlobalChatSendMsg(Any)`

**Параметри:** `msgText` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-6#helper-6a1f49a0b42e2c49).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatSend`](Runtime-Helpers-F#helper-f754b355dd89436c): `bridge.GlobalChatSend(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "globalchatsendmsg": bridge.GlobalChatSend(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gold"></a>

[Українська](UO-Commands-18#entry-api-uo-gold) · [Русский](RU-UO-Commands-18#entry-api-uo-gold) · [English](EN-UO-Commands-14#entry-api-uo-gold) · [Deutsch](DE-UO-Commands-15#entry-api-uo-gold) · [Français](FR-UO-Commands-15#entry-api-uo-gold) · [Italiano](IT-UO-Commands-15#entry-api-uo-gold) · [Español](ES-UO-Commands-15#entry-api-uo-gold) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-gold) · [日本語](JA-UO-Commands-16#entry-api-uo-gold) · [한국어](KO-UO-Commands-15#entry-api-uo-gold)

<a name="entry-api-uo-gold-uogold"></a>
## UO.Gold

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-gold-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.Gold();
```

Читає кількість золота із статусу поточного персонажа.

<a name="entry-api-uo-gold-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-gold-повернене-значення"></a>
### Повернене значення

int/double - невід'ємна сума 0..4294967295. До 2147483647 включно повертається int, вище - double (Double), що точно представляє будь-яке 32-бітне беззнакове ціле. 0 також означає відсутність поточного невіддаленого Player або отриманої суми. Це не bool, ID, кількість стопок або обхід рюкзака/банку.

<a name="entry-api-uo-gold-поведінка"></a>
### Поведінка

- Параметрів немає. Читає кеш Player.Gold з CharacterStatus (0x11). Сервер визначає, яке золото входить у його лічильник; команда не перебирає вкладені сумки і запитує банківський баланс. Ні/знищений Player - 0; Привид може зберігати суму статусу.
- ReadGoldValue один раз читає bridge.Gold. Старий C# bridge зберігає сигнатуру Int32 і передає біти UInt32. unchecked-перетворення відновлює беззнакову суму; Мінімальна сума обертається в int, велика — в double. Старший біт більше не перетворює баланс на негативний. Перетворення локальне, пакетів немає.
- Кожен дзвінок читає локальні дані заново. Змінна зберігає знімок; окремі читання можуть отримати різні оновлення сервера. Ненульовий результат не перевіряє підключення. Нуль може бути значенням чи відсутністю даних.

<a name="entry-api-uo-gold-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-gold-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.Gold();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gold-1-вивести-отриману-суму---прямий-скрипт"></a>
#### 1. Вивести отриману суму - прямий скрипт

**Параметри та порядок виконання:**

- amount зберігає один результат; Convert.ToString форматує його для журналу. Золото не шукається, не переноситься та не витрачається.

```csharp
var amount = UO.Gold();
UO.Print("Status gold: " + Convert.ToString(amount));
```

<a name="entry-api-uo-gold-2-повна-функція-canafford-з-великою-ціною---функція-сценарію"></a>
#### 2. Повна функція CanAfford з великою ціною - функція сценарію

**Параметри та порядок виконання:**

- price = 3000000000.0 - приклад ціни, не межа. CanAfford(price) відкидає негативну ціну або відсутність Player, один раз читає суму та повертає bool: true або false за умовою amount >= price. Сама сума не bool. Функцію повністю визначено нижче.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var price = 3000000000.0;
    if (Truth(Truth(CanAfford(price)) == true))
    {
        UO.Print("Local balance is sufficient");
    }
    else
    {
        UO.Print("Local check failed");
    }

    return null;
}

dynamic CanAfford(dynamic price)
{
    if (Truth(price < 0) || Truth(UO.Self() == 0))
    {
        return false;
    }

    var amount = UO.Gold();
    return amount >= price;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gold-3-спостерігати-за-зміною-балансу--клас-сценарію"></a>
#### 3. Спостерігати за зміною балансу — клас сценарію

**Параметри та порядок виконання:**

- before/after поділяє UO.Wait(500) мілісекунд. difference=after-before може бути негативною у разі зменшення балансу; це не виправлене переповнення беззнакового лічильника. Проміжні оновлення та зміна персонажа можуть бути пропущені.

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
        var before = UO.Gold();
        await Delay(500);
        var after = UO.Gold();
        var difference = after - before;
        UO.Print("Balance change: " + Convert.ToString(difference));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gold-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-gold-uogold--uogold"></a>
#### `UO.Gold()` — `UO.Gold()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#helper-054b00a5265161b6).
- [`InjectionScript.Runtime.InjectionApiUO.ReadGoldValue`](Runtime-Helpers-A#helper-a0aed13176f44d44): `ReadGoldValue()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "gold": return ReadGoldValue();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-grab"></a>

[Українська](UO-Commands-18#entry-api-uo-grab) · [Русский](RU-UO-Commands-18#entry-api-uo-grab) · [English](EN-UO-Commands-14#entry-api-uo-grab) · [Deutsch](DE-UO-Commands-15#entry-api-uo-grab) · [Français](FR-UO-Commands-16#entry-api-uo-grab) · [Italiano](IT-UO-Commands-15#entry-api-uo-grab) · [Español](ES-UO-Commands-15#entry-api-uo-grab) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-grab) · [日本語](JA-UO-Commands-16#entry-api-uo-grab) · [한국어](KO-UO-Commands-16#entry-api-uo-grab)

<a name="entry-api-uo-grab-uograb"></a>
## UO.Grab

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-grab-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Grab();
int UO.Grab(object? id);
int UO.Grab(object? amount, object? id);
int UO.Grab(object? amount, object? item, object? container);
int UO.Grab(object? amount, object? item, object? container, object? timeout);
```

Переносить предмет у заданий/приймальний контейнер або відкриває вибір предмета.

<a name="entry-api-uo-grab-параметри"></a>
### Параметри

- `id` — Serial/аліас предмета. Без аргументів розпочинається інтерактивний вибір; з одним аргументом береться рівно 1 одиниця цього предмета.
- `item` — Serial/аліас предмета. Без аргументів розпочинається інтерактивний вибір; з одним аргументом береться рівно 1 одиниця цього предмета.
- `id / item` — Serial/аліас предмета. Без аргументів розпочинається інтерактивний вибір; з одним аргументом береться рівно 1 одиниця цього предмета.
- `amount` - У формах 2..4 - кількість першим аргументом, потім item. 0 означає весь стек за правилами MoveItem; не змінюйте порядок із формою Grab(item).
- `container` — Тільки форми 3/4: явне призначення. Без нього — state. ReceivingContainer, якщо > 0, інакше backpack. Рядки self/my/backpack у призначенні означають рюкзак; ground - Землю.
- `timeout` — Тільки форма 4, мілісекунди. Передається в CompactMoveItem з очікуванням на підтвердження; координати ground беруться з self, контейнера - 0xFFFF/0xFFFF/0.

<a name="entry-api-uo-grab-повернене-значення"></a>
### Повернене значення

Числовий прапор int: 1 — інтерактивний вибір прийнятий, або перенесення прийнято/підтверджено відповідно до обраної форми; 0 — невдача/немає відповідного предмета. Безаргументний результат не означає, що предмет уже перенесено.

<a name="entry-api-uo-grab-поведінка"></a>
### Поведінка

- CompactGrab зберігає історичну форму Grab(item)=1 одиниця. Форми без timeout використовують CompactMoveItem без примусового очікування підтвердження; форма з timeout задає UO.Wait=true.
- Serial 0 відразу дає 0. Недозволені/невідповідні об'єкти перевіряються далі шляхом MoveItem. Серверні правила, stack amount та поточний контейнер впливають на результат. Три/чотири аргументи не є координатами drop.
- amount<=0 запитує весь стек. У формі з timeout негативна пауза стає 0, але виконується мінімум одна локальна перевірка; між перевірками UO.Wait(10). Часткове перенесення підтверджується зменшенням вихідної кількості, повне призначенням і для ground X/Y/Z. Це спостереження стану світу, не свіжа відповідь протоколу з ID запиту; вже підходящий стан може дати 1 відразу. Timeout дає 0, хоча запит вже міг бути надісланий.

<a name="entry-api-uo-grab-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-grab-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Grab();
UO.Print("Grab: " + Convert.ToString(result));
```

<a name="entry-api-uo-grab-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Переносить предмет у заданий/приймальний контейнер або відкриває вибір предмета.

```csharp
var accepted = UO.Grab();
UO.Print(accepted);
```

<a name="entry-api-uo-grab-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- CompactGrab зберігає історичну форму Grab(item)=1 одиниця. Форми без timeout використовують CompactMoveItem без примусового очікування підтвердження; форма з timeout задає UO.Wait=true.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lastobject")))
    {
        UO.Print(UO.Grab("lastobject"));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-grab-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Serial 0 відразу дає 0. Недозволені/невідповідні об'єкти перевіряються далі шляхом MoveItem. Серверні правила, stack amount та поточний контейнер впливають на результат. Три/чотири аргументи не є координатами drop.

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
        if (Truth(UO.Exists("lastobject")))
        {
            UO.Print(UO.Grab(0, "lastobject", "backpack", 2000));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-grab-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-grab-uograb--uograb"></a>
#### `UO.Grab()` — `UO.Grab()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](Runtime-Helpers-1#helper-1f5633265a73bcf9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveGrabTarget`](Runtime-Helpers-9#helper-94efdc1846dbdcf6): `bridge.RequestInteractiveGrabTarget()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Grab() => bridge.RequestInteractiveGrabTarget();
```

<a name="entry-api-uo-grab-uograbid--uograbany"></a>
#### `UO.Grab(id)` — `UO.Grab(Any)`

**Параметри:** `id` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](Runtime-Helpers-7#helper-788f5e1f7de35554).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { id })`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Grab(InjectionValue id) => CompactGrab(new[] { id });
```

<a name="entry-api-uo-grab-uograbamount-id--uograbanyany"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(Any,Any)`

**Параметри:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**Результат:** `int` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-1#helper-122342286e4d804c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(arguments)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "grab": return new InjectionValue(CompactGrab(arguments));
```

<a name="entry-api-uo-grab-uograbamount-id--uograbintegerinteger"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(Integer,Integer)`

**Параметри:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](Runtime-Helpers-9#helper-9de25da214ad407a).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Grab(int amount, int id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```

<a name="entry-api-uo-grab-uograbamount-id--uograbintegerstring"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(Integer,String)`

**Параметри:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](Runtime-Helpers-2#helper-2a5f4d88b41ec552).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Grab(int amount, string id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```

<a name="entry-api-uo-grab-uograbamount-id--uograbstringstring"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(String,String)`

**Параметри:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](Runtime-Helpers-C#helper-cb7addcb2c79b773).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Grab(string amount, string id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```

<a name="entry-api-uo-grab-uograbamount-item-container--uograbanyanyany"></a>
#### `UO.Grab(amount, item, container)` — `UO.Grab(Any,Any,Any)`

**Параметри:** `amount` (Any), `item` (Any), `container` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Grab]`](Runtime-Helpers-A#helper-aecfe80af7fdacd9).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactGrab(values))
```

<a name="entry-api-uo-grab-uograbamount-item-container-timeout--uograbanyanyanyany"></a>
#### `UO.Grab(amount, item, container, timeout)` — `UO.Grab(Any,Any,Any,Any)`

**Параметри:** `amount` (Any), `item` (Any), `container` (Any), `timeout` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Grab]`](Runtime-Helpers-A#helper-aecfe80af7fdacd9).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactGrab(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ground"></a>

[Українська](UO-Commands-18#entry-api-uo-ground) · [Русский](RU-UO-Commands-18#entry-api-uo-ground) · [English](EN-UO-Commands-14#entry-api-uo-ground) · [Deutsch](DE-UO-Commands-15#entry-api-uo-ground) · [Français](FR-UO-Commands-16#entry-api-uo-ground) · [Italiano](IT-UO-Commands-15#entry-api-uo-ground) · [Español](ES-UO-Commands-15#entry-api-uo-ground) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-ground) · [日本語](JA-UO-Commands-16#entry-api-uo-ground) · [한국어](KO-UO-Commands-16#entry-api-uo-ground)

<a name="entry-api-uo-ground-uoground"></a>
## UO.Ground

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-ground-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Ground();
```

Повертає спеціальне позначення землі для параметра контейнера пошуку або призначення перенесення.

<a name="entry-api-uo-ground-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-ground-повернене-значення"></a>
### Повернене значення

int, завжди 0. Цей нуль — допустиме позначення землі, а не false, не помилка пошуку, не ID предмета, graphic, номер карти або координати. Не перевіряйте Ground() як ознаку успіху; перевіряйте результат пошуку або перенесення, якому передали це значення.

<a name="entry-api-uo-ground-поведінка"></a>
### Поведінка

- Параметрів немає. Сам виклик Ground() нічого не шукає, не переміщає, не відкриває target, не відправляє пакети та не змінює результати попереднього пошуку. До входу в гру теж повертає 0.
- Передавайте в позицію container/destination команд "FindType", "FindList", Count, "FindTypeEx", "FindTypesArrayEx", "CountEx" або "MoveItem". Пошук бачить завантажені об'єкти світу, але не завантажує далекі клітки. Для перенесення на землю X/Y/Z — координати світу, які не пікселі вікна контейнера.
- FindType(type, color), як і раніше, шукає в інвентарі: другий параметр — колір. Для землі пишіть FindType(type, color, UO.Ground()). У старих компактних FindType/MoveItem число -1 позначає інвентар; у сумісних FindTypeEx/FindTypesArrayEx/CountEx -1 також допускається як земля. Використовуйте UO.Ground() або явне ім'я ground, не переносіть числові позначення між різними командами без перевірки.
- Відмінності позначень між командами та приклади вище описують цей клієнт.

<a name="entry-api-uo-ground-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-ground-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Ground();
UO.Print("Ground: " + Convert.ToString(result));
```

<a name="entry-api-uo-ground-1-прочитати-позначення-землі--прямий-скрипт"></a>
#### 1. Прочитати позначення землі — прямий скрипт

**Параметри та порядок виконання:**

- destination отримує int 0, Print виводить це число. Сам виклик нічого не викидає.

```csharp
var destination = UO.Ground();
UO.Print(Convert.ToString(destination));
```

<a name="entry-api-uo-ground-2-знайти-стопку-золота-на-землі---функція-сценарію"></a>
#### 2. Знайти стопку золота на землі - функція сценарію

**Параметри та порядок виконання:**

- 0x0EED - графіка золота; другий -1 означає будь-який hue. Ground() задає пошук у світі, false відключає рекурсію контейнерів. FindTypeEx повертає один serial або 0 за відсутності результату. != 0 перевіряє цей serial. Використовуються поточні FindDistance/FindVertical та список Ignore.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.FindTypeEx(0x0EED, -1, UO.Ground(), false);
    if (Truth(id != 0))
    {
        UO.Print(Hex(id));
    }
    else
    {
        UO.Print("0");
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ground-3-повна-функція-для-пошуку-двох-графіків-на-землі--клас-сценарію"></a>
#### 3. Повна функція для пошуку двох графіків на землі — клас сценарію

**Параметри та порядок виконання:**

- FindGroundTypes(firstType, secondType, radius, height) шукає золото 0x0EED і чорні перли 0x0F7A з radius=5 та height=10. оголошення змінної types[1] створює два осередки; colors[0] та containers[0] - по одній. Ціла стопка вважається одним результатом; типи/кольори — альтернативи, що перетинаються контейнери не дублюють ID. Функція повертає збережений масив serial; Finally відновлює обидві межі. Main виводить кожен ID. Код функції наведено повністю.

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
        var ids = FindGroundTypes(0x0EED, 0x0F7A, 5, 10);
        foreach (var id in ids)
        {
            UO.Print(Hex(id));
        }

        return null;
    }

    dynamic FindGroundTypes(dynamic firstType, dynamic secondType, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = firstType;
        types[1] = secondType;
        dynamic[] colors = new dynamic[checked((int)(0) + 1)];
        colors[0] = -1;
        dynamic[] containers = new dynamic[checked((int)(0) + 1)];
        containers[0] = UO.Ground();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypesArrayEx(types, colors, containers, false);
            return UO.GetFoundItems();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

<a name="entry-api-uo-ground-4-перенести-відомий-предмет-на-клітину-персонажа---прямий-скрипт"></a>
#### 4. Перенести відомий предмет на клітину персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Замініть 0x40001001 на serial доступного предмета. IsObjectExists спочатку перевіряє завантажений об'єкт. MoveItem(item, amount, destination, X, Y, Z): amount=0 - весь стос, Ground() - земля, GetX/GetY/GetZ - світова клітина персонажа. result дорівнює 1, якщо клієнт прийняв запит перенесення, інакше 0. Це результат MoveItem, а не Ground() і не підтвердження доставки від сервера.

```csharp
var item = 0x40001001;
if (Truth(UO.IsObjectExists(item)))
{
    var result = UO.MoveItem(item, 0, UO.Ground(), UO.GetX("self"), UO.GetY("self"), UO.GetZ("self"));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ground-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-ground-uoground--uoground"></a>
#### `UO.Ground()` — `UO.Ground()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-1#helper-1da3669ea6f4da62).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "ground": return new InjectionValue(0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gumpautocheckbox"></a>

[Українська](UO-Commands-18#entry-api-uo-gumpautocheckbox) · [Русский](RU-UO-Commands-18#entry-api-uo-gumpautocheckbox) · [English](EN-UO-Commands-14#entry-api-uo-gumpautocheckbox) · [Deutsch](DE-UO-Commands-15#entry-api-uo-gumpautocheckbox) · [Français](FR-UO-Commands-16#entry-api-uo-gumpautocheckbox) · [Italiano](IT-UO-Commands-15#entry-api-uo-gumpautocheckbox) · [Español](ES-UO-Commands-15#entry-api-uo-gumpautocheckbox) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-gumpautocheckbox) · [日本語](JA-UO-Commands-16#entry-api-uo-gumpautocheckbox) · [한국어](KO-UO-Commands-16#entry-api-uo-gumpautocheckbox)

<a name="entry-api-uo-gumpautocheckbox-uogumpautocheckbox"></a>
## UO.GumpAutoCheckBox

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-gumpautocheckbox-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.GumpAutoCheckBox(object? checkBoxID, object? value);
```

Одноразово задає значення елемента у першому відповідному серверному гампі; якщо елемент ще немає, зберігає очікування.

<a name="entry-api-uo-gumpautocheckbox-параметри"></a>
### Параметри

- `checkBoxID` — int — точний ID елемент відповідного типу. Це не індекс, не GumpID та не serial вікна; 0 є звичайним ID, без підстановки першого елемента.
- `value` — int — 1 увімкнути, 0 вимкнути. Ненульові числові значення також включають; рекомендуються 0/1. Вибір радіокнопки знімає вибір сусідніх радіокнопок групи.

<a name="entry-api-uo-gumpautocheckbox-повернене-значення"></a>
### Повернене значення

void - нічого не повертає: ні успіх, ні нове значення, ні підтвердження сервера.

<a name="entry-api-uo-gumpautocheckbox-поведінка"></a>
### Поведінка

- Спочатку перевіряє існуючі вікна в поточному порядку інтерфейсу, а потім нові або оновлені серверні розмітки. Спрацьовує один раз на першому збігу типу та ID. Для конкретного вікна використовуйте NumGump* з індексом.
- Всі поля, що очікують, застосовуються до автоматичних відповідей кнопками. Повтор того ж типу та ID в одному скрипті замінює ще не виконане значення. Ліміт - 1024 очікують поля клієнта; перевищення викликає помилку скрипта.
- Звичайне завершення процедури зберігає очікування. Скасування власника або Terminate з його ім'ям видаляє його очікування; TerminateAll видаляє всі, включаючи процедури, що залишилися після завершення. Зміна світу очищає чергу. Очікування не зберігаються у профіль.

<a name="entry-api-uo-gumpautocheckbox-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-gumpautocheckbox-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.GumpAutoCheckBox");
UO.GumpAutoCheckBox(33, 1);
```

<a name="entry-api-uo-gumpautocheckbox-1-негайне-заповнення--прямий-скрипт"></a>
#### 1. Негайне заповнення – прямий скрипт

**Параметри та порядок виконання:**

- Перший параметр 33 - приклад ID потрібного елемента; замініть його реальним ID з InfoGump. Другий - значення, що встановлюється. Якщо елемента немає, дія залишається очікуваною.

```csharp
UO.GumpAutoCheckBox(33, 1);
```

<a name="entry-api-uo-gumpautocheckbox-2-заповнення-до-відкриття--функція-сценарію"></a>
#### 2. Заповнення до відкриття – функція сценарію

**Параметри та порядок виконання:**

- 33 - ID елемента, 100 - приклад ButtonID підтвердження, 0x40001234 - serial об'єкта, що відкриває форму. Замініть усі три значення своїми. Поле заповниться до відповіді, навіть якщо вікно надійшло пізніше.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GumpAutoCheckBox(33, 1);
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="entry-api-uo-gumpautocheckbox-3-заміна-очікуваного-значення--клас-сценарію"></a>
#### 3. Заміна очікуваного значення – клас сценарію

**Параметри та порядок виконання:**

- Обидва виклики використовують ID 33. Якщо елемент не з'явився, діє останнє значення. Якщо вікно вже відкрито, обидві зміни виконуються одразу по порядку.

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
        UO.GumpAutoCheckBox(33, 1);
        UO.GumpAutoCheckBox(33, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gumpautocheckbox-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-gumpautocheckbox-uogumpautocheckboxcheckboxid-value--uogumpautocheckboxanyany"></a>
#### `UO.GumpAutoCheckBox(checkBoxID, value)` — `UO.GumpAutoCheckBox(Any,Any)`

**Параметри:** `checkBoxID` (Any), `value` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-2#helper-28cfda0722e95f0b).
- [`InjectionScript.Runtime.InjectionApiUO.QueueGumpControl`](Runtime-Helpers-D#helper-dd5498a9e1de6347): `QueueGumpControl("checkbox", Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "gumpautocheckbox": QueueGumpControl("checkbox", Arg(0), Text(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gumpautoradiobutton"></a>

[Українська](UO-Commands-18#entry-api-uo-gumpautoradiobutton) · [Русский](RU-UO-Commands-18#entry-api-uo-gumpautoradiobutton) · [English](EN-UO-Commands-14#entry-api-uo-gumpautoradiobutton) · [Deutsch](DE-UO-Commands-15#entry-api-uo-gumpautoradiobutton) · [Français](FR-UO-Commands-16#entry-api-uo-gumpautoradiobutton) · [Italiano](IT-UO-Commands-15#entry-api-uo-gumpautoradiobutton) · [Español](ES-UO-Commands-15#entry-api-uo-gumpautoradiobutton) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-gumpautoradiobutton) · [日本語](JA-UO-Commands-17#entry-api-uo-gumpautoradiobutton) · [한국어](KO-UO-Commands-16#entry-api-uo-gumpautoradiobutton)

<a name="entry-api-uo-gumpautoradiobutton-uogumpautoradiobutton"></a>
## UO.GumpAutoRadiobutton

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-gumpautoradiobutton-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.GumpAutoRadiobutton(object? radiobuttonID, object? value);
```

Одноразово задає значення елемента у першому відповідному серверному гампі; якщо елемент ще немає, зберігає очікування.

<a name="entry-api-uo-gumpautoradiobutton-параметри"></a>
### Параметри

- `radiobuttonID` — int — точний ID елемент відповідного типу. Це не індекс, не GumpID та не serial вікна; 0 є звичайним ID, без підстановки першого елемента.
- `value` — int — 1 увімкнути, 0 вимкнути. Ненульові числові значення також включають; рекомендуються 0/1. Вибір радіокнопки знімає вибір сусідніх радіокнопок групи.

<a name="entry-api-uo-gumpautoradiobutton-повернене-значення"></a>
### Повернене значення

void - нічого не повертає: ні успіх, ні нове значення, ні підтвердження сервера.

<a name="entry-api-uo-gumpautoradiobutton-поведінка"></a>
### Поведінка

- Спочатку перевіряє існуючі вікна в поточному порядку інтерфейсу, а потім нові або оновлені серверні розмітки. Спрацьовує один раз на першому збігу типу та ID. Для конкретного вікна використовуйте NumGump* з індексом.
- Всі поля, що очікують, застосовуються до автоматичних відповідей кнопками. Повтор того ж типу та ID в одному скрипті замінює ще не виконане значення. Ліміт - 1024 очікують поля клієнта; перевищення викликає помилку скрипта.
- Звичайне завершення процедури зберігає очікування. Скасування власника або Terminate з його ім'ям видаляє його очікування; TerminateAll видаляє всі, включаючи процедури, що залишилися після завершення. Зміна світу очищає чергу. Очікування не зберігаються у профіль.

<a name="entry-api-uo-gumpautoradiobutton-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-gumpautoradiobutton-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.GumpAutoRadiobutton");
UO.GumpAutoRadiobutton(33, 1);
```

<a name="entry-api-uo-gumpautoradiobutton-1-негайне-заповнення--прямий-скрипт"></a>
#### 1. Негайне заповнення – прямий скрипт

**Параметри та порядок виконання:**

- Перший параметр 33 - приклад ID потрібного елемента; замініть його реальним ID з InfoGump. Другий - значення, що встановлюється. Якщо елемента немає, дія залишається очікуваною.

```csharp
UO.GumpAutoRadiobutton(33, 1);
```

<a name="entry-api-uo-gumpautoradiobutton-2-заповнення-до-відкриття--функція-сценарію"></a>
#### 2. Заповнення до відкриття – функція сценарію

**Параметри та порядок виконання:**

- 33 - ID елемента, 100 - приклад ButtonID підтвердження, 0x40001234 - serial об'єкта, що відкриває форму. Замініть усі три значення своїми. Поле заповниться до відповіді, навіть якщо вікно надійшло пізніше.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GumpAutoRadiobutton(33, 1);
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="entry-api-uo-gumpautoradiobutton-3-заміна-очікуваного-значення--клас-сценарію"></a>
#### 3. Заміна очікуваного значення – клас сценарію

**Параметри та порядок виконання:**

- Обидва виклики використовують ID 33. Якщо елемент не з'явився, діє останнє значення. Якщо вікно вже відкрито, обидві зміни виконуються одразу по порядку.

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
        UO.GumpAutoRadiobutton(33, 1);
        UO.GumpAutoRadiobutton(33, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gumpautoradiobutton-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-gumpautoradiobutton-uogumpautoradiobuttonradiobuttonid-value--uogumpautoradiobuttonanyany"></a>
#### `UO.GumpAutoRadiobutton(radiobuttonID, value)` — `UO.GumpAutoRadiobutton(Any,Any)`

**Параметри:** `radiobuttonID` (Any), `value` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-F#helper-fd308f0d26dad287).
- [`InjectionScript.Runtime.InjectionApiUO.QueueGumpControl`](Runtime-Helpers-D#helper-dd5498a9e1de6347): `QueueGumpControl("radio", Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "gumpautoradiobutton": QueueGumpControl("radio", Arg(0), Text(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gumpautotextentry"></a>

[Українська](UO-Commands-18#entry-api-uo-gumpautotextentry) · [Русский](RU-UO-Commands-18#entry-api-uo-gumpautotextentry) · [English](EN-UO-Commands-14#entry-api-uo-gumpautotextentry) · [Deutsch](DE-UO-Commands-15#entry-api-uo-gumpautotextentry) · [Français](FR-UO-Commands-16#entry-api-uo-gumpautotextentry) · [Italiano](IT-UO-Commands-15#entry-api-uo-gumpautotextentry) · [Español](ES-UO-Commands-15#entry-api-uo-gumpautotextentry) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-gumpautotextentry) · [日本語](JA-UO-Commands-17#entry-api-uo-gumpautotextentry) · [한국어](KO-UO-Commands-16#entry-api-uo-gumpautotextentry)

<a name="entry-api-uo-gumpautotextentry-uogumpautotextentry"></a>
## UO.GumpAutoTextEntry

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-gumpautotextentry-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.GumpAutoTextEntry(object? textEntryID, object? value);
```

Одноразово задає значення елемента у першому відповідному серверному гампі; якщо елемент ще немає, зберігає очікування.

<a name="entry-api-uo-gumpautotextentry-параметри"></a>
### Параметри

- `textEntryID` — int — точний ID елемент відповідного типу. Це не індекс, не GumpID та не serial вікна; 0 є звичайним ID, без підстановки першого елемента.
- `value` - string - текст поля, включаючи порожній рядок для очищення. Обмеження довжини та допустимих символів самого поля зберігаються.

<a name="entry-api-uo-gumpautotextentry-повернене-значення"></a>
### Повернене значення

void - нічого не повертає: ні успіх, ні нове значення, ні підтвердження сервера.

<a name="entry-api-uo-gumpautotextentry-поведінка"></a>
### Поведінка

- Спочатку перевіряє існуючі вікна в поточному порядку інтерфейсу, а потім нові або оновлені серверні розмітки. Спрацьовує один раз на першому збігу типу та ID. Для конкретного вікна використовуйте NumGump* з індексом.
- Всі поля, що очікують, застосовуються до автоматичних відповідей кнопками. Повтор того ж типу та ID в одному скрипті замінює ще не виконане значення. Ліміт - 1024 очікують поля клієнта; перевищення викликає помилку скрипта.
- Звичайне завершення процедури зберігає очікування. Скасування власника або Terminate з його ім'ям видаляє його очікування; TerminateAll видаляє всі, включаючи процедури, що залишилися після завершення. Зміна світу очищає чергу. Очікування не зберігаються у профіль.
- Обмежений полем текст може бути скорочено або відхилено; знайдений елемент все одно витрачає одноразову дію. Команда не надсилає відповідь кнопки і не чекає на сервер. Для перевірки використовуйте GetGumpInfo/NumGumpTextEntry.

<a name="entry-api-uo-gumpautotextentry-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-gumpautotextentry-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.GumpAutoTextEntry");
UO.GumpAutoTextEntry(33, "500");
```

<a name="entry-api-uo-gumpautotextentry-1-негайне-заповнення--прямий-скрипт"></a>
#### 1. Негайне заповнення – прямий скрипт

**Параметри та порядок виконання:**

- Перший параметр 33 - приклад ID потрібного елемента; замініть його реальним ID з InfoGump. Другий - значення, що встановлюється. Якщо елемента немає, дія залишається очікуваною.

```csharp
UO.GumpAutoTextEntry(33, "500");
```

<a name="entry-api-uo-gumpautotextentry-2-заповнення-до-відкриття--функція-сценарію"></a>
#### 2. Заповнення до відкриття – функція сценарію

**Параметри та порядок виконання:**

- 33 - ID елемента, 100 - приклад ButtonID підтвердження, 0x40001234 - serial об'єкта, що відкриває форму. Замініть усі три значення своїми. Поле заповниться до відповіді, навіть якщо вікно надійшло пізніше.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GumpAutoTextEntry(33, "500");
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="entry-api-uo-gumpautotextentry-3-заміна-очікуваного-значення--клас-сценарію"></a>
#### 3. Заміна очікуваного значення – клас сценарію

**Параметри та порядок виконання:**

- Обидва виклики використовують ID 33. Якщо елемент не з'явився, діє останнє значення. Якщо вікно вже відкрито, обидві зміни виконуються одразу по порядку.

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
        UO.GumpAutoTextEntry(33, "500");
        UO.GumpAutoTextEntry(33, "");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gumpautotextentry-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-gumpautotextentry-uogumpautotextentrytextentryid-value--uogumpautotextentryanyany"></a>
#### `UO.GumpAutoTextEntry(textEntryID, value)` — `UO.GumpAutoTextEntry(Any,Any)`

**Параметри:** `textEntryID` (Any), `value` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-B#helper-b811916c34614a7a).
- [`InjectionScript.Runtime.InjectionApiUO.QueueGumpControl`](Runtime-Helpers-D#helper-dd5498a9e1de6347): `QueueGumpControl("textentry", Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "gumpautotextentry": QueueGumpControl("textentry", Arg(0), Text(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gumpexists"></a>

[Українська](UO-Commands-18#entry-api-uo-gumpexists) · [Русский](RU-UO-Commands-18#entry-api-uo-gumpexists) · [English](EN-UO-Commands-14#entry-api-uo-gumpexists) · [Deutsch](DE-UO-Commands-15#entry-api-uo-gumpexists) · [Français](FR-UO-Commands-16#entry-api-uo-gumpexists) · [Italiano](IT-UO-Commands-15#entry-api-uo-gumpexists) · [Español](ES-UO-Commands-15#entry-api-uo-gumpexists) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-gumpexists) · [日本語](JA-UO-Commands-17#entry-api-uo-gumpexists) · [한국어](KO-UO-Commands-16#entry-api-uo-gumpexists)

<a name="entry-api-uo-gumpexists-uogumpexists"></a>
## UO.GumpExists

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-gumpexists-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GumpExists(object? id);
int UO.GumpExists(object? firstId, object? secondId);
```

Перевіряє наявність серверного гампа по одному селектору або точній парі serial/GumpID.

<a name="entry-api-uo-gumpexists-параметри"></a>
### Параметри

- `id` - Одноаргументна форма: числовий serial, GumpID або індекс з 0. -1 тут не вибирає останній гамп.
- `firstId` — Двохаргументна форма: числовий 32-бітний serial, включаючи негативний int зі старшим бітом.
- `secondId` — Двохаргументна форма: точний 32-бітний GumpID. 0 - точне число, не wildcard. Тільки -1 перемикає назад на одноаргументну перевірку firstId як serial/GumpID/індексу.

<a name="entry-api-uo-gumpexists-повернене-значення"></a>
### Повернене значення

int - 1, якщо відповідне вікно існує зараз; 0 інакше. Не повертає індекс, serial чи число збігів.

<a name="entry-api-uo-gumpexists-поведінка"></a>
### Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні дзвінки можуть побачити різні стани списку.
- Перевірка не вибирає вікно та не резервує його. Пара ID перевіряється повністю; ID зі старшим бітом не відключає фільтр.

<a name="entry-api-uo-gumpexists-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-gumpexists-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GumpExists(0x87654321);
UO.Print("GumpExists: " + Convert.ToString(result));
```

<a name="entry-api-uo-gumpexists-1-перевірити-відомий-id--прямий-скрипт"></a>
#### 1. Перевірити відомий ID — прямий скрипт

**Параметри та порядок виконання:**

- 0x87654321 - шуканий GumpID або serial. Один аргумент не розрізняє ці простори ID.

```csharp
var exists = UO.GumpExists(0x87654321);
UO.Print(Convert.ToString(exists));
```

<a name="entry-api-uo-gumpexists-2-перевірити-точну-пару--функція-сценарію"></a>
#### 2. Перевірити точну пару – функція сценарію

**Параметри та порядок виконання:**

- Перше число – serial, друге – GumpID. Обидва негативні в знаковому int, але порівняння зберігає все 32 біта.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var exists = UO.GumpExists(0x87654321, 0x98765432);
    if (Truth(exists))
    {
        UO.Print("Matching pair exists");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gumpexists-3-перевірити-збережені-ідентифікатори--клас-сценарію"></a>
#### 3. Перевірити збережені ідентифікатори – клас сценарію

**Параметри та порядок виконання:**

- info[0]/info[1] належать одному знімку. exists=1 означає наявність пари зараз; повторно відкрите вікно з тією самою парою не відрізняється від попереднього.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var exists = UO.GumpExists(info[0], info[1]);
            UO.Print(Convert.ToString(exists));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gumpexists-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-gumpexists-uogumpexistsid--uogumpexistsany"></a>
#### `UO.GumpExists(id)` — `UO.GumpExists(Any)`

**Параметри:** `id` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GumpExists`](Runtime-Helpers-D#helper-d270ddca2ddf12db).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GumpExists`](Runtime-Helpers-E#helper-e77a925469838189): `bridge.GumpExists(NumberConversions.ToInt(id), -1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GumpExists(InjectionValue id) => bridge.GumpExists(NumberConversions.ToInt(id), -1);
```

<a name="entry-api-uo-gumpexists-uogumpexistsfirstid-secondid--uogumpexistsanyany"></a>
#### `UO.GumpExists(firstId, secondId)` — `UO.GumpExists(Any,Any)`

**Параметри:** `firstId` (Any), `secondId` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GumpExists`](Runtime-Helpers-7#helper-77759895f17add8d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GumpExists`](Runtime-Helpers-E#helper-e77a925469838189): `bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(firstId)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GumpExists(InjectionValue firstId, InjectionValue secondId)

            => bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gumpobject"></a>

[Українська](UO-Commands-18#entry-api-uo-gumpobject) · [Русский](RU-UO-Commands-19#entry-api-uo-gumpobject) · [English](EN-UO-Commands-14#entry-api-uo-gumpobject) · [Deutsch](DE-UO-Commands-15#entry-api-uo-gumpobject) · [Français](FR-UO-Commands-16#entry-api-uo-gumpobject) · [Italiano](IT-UO-Commands-15#entry-api-uo-gumpobject) · [Español](ES-UO-Commands-15#entry-api-uo-gumpobject) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-gumpobject) · [日本語](JA-UO-Commands-17#entry-api-uo-gumpobject) · [한국어](KO-UO-Commands-16#entry-api-uo-gumpobject)

<a name="entry-api-uo-gumpobject-uogumpobject"></a>
## UO.GumpObject

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-gumpobject-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.GumpObject(object? gumpId);
```

Вибір існуючого серверного gump для подальших звернень.

<a name="entry-api-uo-gumpobject-параметри"></a>
### Параметри

- `gumpId` — int: спочатку зіставляється LocalSerial або ServerSerial, потім нульовий індекс у поточному списку gumps. Це не ID кнопки.

<a name="entry-api-uo-gumpobject-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-gumpobject-поведінка"></a>
### Поведінка

- Bridge.SelectGump зберігає _selectedServerGump. Якщо serial не збігся, приймає індекс 0..count-1. Не знайдено – вибраний gump стає null і виводиться повідомлення.
- Gump не відкривається і відповідь серверу не надсилається. Індекси змінюються під час відкриття/закриття вікон; для stable вибору скористайтеся актуальним serial/id.

<a name="entry-api-uo-gumpobject-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-gumpobject-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.GumpObject");
UO.GumpObject(0);
```

<a name="entry-api-uo-gumpobject-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Вибір існуючого серверного gump для подальших звернень.

```csharp
if (Truth(UO.GumpExists(0)))
{
    UO.GumpObject(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gumpobject-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Bridge.SelectGump зберігає _selectedServerGump. Якщо serial не збігся, приймає індекс 0..count-1. Не знайдено – вибраний gump стає null і виводиться повідомлення.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var serial = UO.GetGumpSerial(0);
        UO.GumpObject(serial);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gumpobject-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Gump не відкривається і відповідь серверу не надсилається. Індекси змінюються під час відкриття/закриття вікон; для stable вибору скористайтеся актуальним serial/id.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.GumpObject(0);
            UO.Print(UO.LastGump("gumpid"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gumpobject-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-gumpobject-uogumpobjectgumpid--uogumpobjectany"></a>
#### `UO.GumpObject(gumpId)` — `UO.GumpObject(Any)`

**Параметри:** `gumpId` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-7#helper-7332653f8ee70df2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump`](Runtime-Helpers-7#helper-75060c8b443810f6): `bridge.SelectGump(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "gumpobject": bridge.SelectGump(Arg(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-hp"></a>

[Українська](UO-Commands-18#entry-api-uo-hp) · [Русский](RU-UO-Commands-19#entry-api-uo-hp) · [English](EN-UO-Commands-14#entry-api-uo-hp) · [Deutsch](DE-UO-Commands-15#entry-api-uo-hp) · [Français](FR-UO-Commands-16#entry-api-uo-hp) · [Italiano](IT-UO-Commands-15#entry-api-uo-hp) · [Español](ES-UO-Commands-15#entry-api-uo-hp) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-hp) · [日本語](JA-UO-Commands-17#entry-api-uo-hp) · [한국어](KO-UO-Commands-16#entry-api-uo-hp)

<a name="entry-api-uo-hp-uohp"></a>
## UO.HP

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-hp-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.HP();
```

Читає здоров'я з локальної моделі.

<a name="entry-api-uo-hp-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-hp-повернене-значення"></a>
### Повернене значення

int — значення поля Hits, не відсоток і не bool. 0 буває справжнім значенням або ознакою відсутніх даних. Нульовий максимум не можна використовувати як дільник. У чужого mobile значення можуть бути невідомі. HP/HitsMax можуть містити відносну шкалу сервера замість точних очок. HP=0 не доводить смерть; для цього є Dead/IsDead.

<a name="entry-api-uo-hp-поведінка"></a>
### Поведінка

- Команда не відкриває status і не вимагає оновлення сервера. Клієнт лише читає вже завантажені дані. Не змінює характеристики та не відправляє пакети.
- Результат – окреме читання. Світ може змінитися між Exists та наступним викликом; Кілька запитів не утворюють атомарний знімок.
- Під час читання об'єкта World.Get відкидає відсутній або IsDestroyed і виходить 0. HP/HitsMax читаються в Entity, включаючи предмети з цими полями; Mana/Stamina – тільки у Mobile. Без аргументу читається self. Однойменний варіант без параметрів не обов'язково має варіант з ID: дивіться сигнатури.
- Читання без аргументів теж повертає 0 для відсутнього чи знищеного Player. Це стосується і прямих Mana/Stamina та їх максимумів, а не тільки форм через World.Get. Присутній мертвий персонаж може зберігати значення.

<a name="entry-api-uo-hp-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-hp-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.HP();
UO.Print("HP: " + Convert.ToString(result));
```

<a name="entry-api-uo-hp-1-вивести-значення-свого-персонажа---прямий-скрипт"></a>
#### 1. Вивести значення свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Виклик без аргументів читає self. value зберігає одне число, Convert.ToString перетворює його лише повідомлення.

```csharp
var value = UO.HP();
UO.Print("HP: " + Convert.ToString(value));
```

<a name="entry-api-uo-hp-2-застосувати-значення-у-перевірці-чи-розрахунку--функція-сценарію"></a>
#### 2. Застосувати значення у перевірці чи розрахунку – функція сценарію

**Параметри та порядок виконання:**

- Показано прикладний поріг або розрахунок цього поля. Числа в умові – налаштування прикладу, не межі сервера. Перед розподілом на максимум перевіряється його позитивність.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.HP();
    var maximum = UO.GetMaxHP();
    if (Truth(maximum > 0) && Truth(value * 100 / maximum < 50))
    {
        UO.Print("Health below half of the known maximum");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-hp-3-повна-допоміжна-функція-readvalue---клас-сценарію"></a>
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
        return UO.HP();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-hp-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-hp-uohp--uohp"></a>
#### `UO.HP()` — `UO.HP()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [HP]`](Runtime-Helpers-C#helper-c761fc769fa9a1d3).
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


<a name="entry-api-uo-http_body"></a>

[Українська](UO-Commands-18#entry-api-uo-http_body) · [Русский](RU-UO-Commands-19#entry-api-uo-http_body) · [English](EN-UO-Commands-14#entry-api-uo-http_body) · [Deutsch](DE-UO-Commands-15#entry-api-uo-http_body) · [Français](FR-UO-Commands-16#entry-api-uo-http_body) · [Italiano](IT-UO-Commands-15#entry-api-uo-http_body) · [Español](ES-UO-Commands-15#entry-api-uo-http_body) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-http_body) · [日本語](JA-UO-Commands-17#entry-api-uo-http_body) · [한국어](KO-UO-Commands-16#entry-api-uo-http_body)

<a name="entry-api-uo-http_body-uohttp_body"></a>
## UO.HTTP_Body

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-http_body-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.HTTP_Body();
```

Читає текст останнього HTTP-відповіді цього скрипта. Наприклад, після HTTP_Get можна розібрати JSON з налаштуваннями або порівняти відповідь свого сервісу з очікуваним рядком. Саме читання не звертається до мережі.

<a name="entry-api-uo-http_body-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-http_body-повернене-значення"></a>
### Повернене значення

string - збережений текст. До першого запиту цього runtime, після GET в потік і після мережевої помилки — порожній рядок. Порожнє тіло також буває у нормальної відповіді, наприклад HTTP 204. Не порівнюйте результат із true/false як ознака доставки.

<a name="entry-api-uo-http_body-поведінка"></a>
### Поведінка

- Остання відповідь зберігається тільки в поточному скрипті runtime. Наступний GET/POST це runtime замінює його; інші одночасно працюючі скрипти його не змінюють. Відповідь не зберігається у профіль. Якщо він потрібен після наступного запиту, заздалегідь скопіюйте тіло та заголовки у змінні.
- GET/POST чекають відповіді в потоці скрипту. Загальний термін запиту та читання тіла - 20 секунд. Зупинка скрипта скасовує очікування; HTTP_Body/HTTP_Header нічого не чекають. Все тіло завантажується в пам'ять навіть під час передачі FileStream; це не потокове завантаження великих файлів.
- Текст декодується за charset відповіді, за відсутності/невідомого кодування - UTF-8. Відповіді HTTP 4xx/5xx також читаються. При мережній помилці або таймуут клієнт пише помилку, тіло та заголовки стають порожніми; Try/Catch не замінює перевірку очікуваної відповіді. Скасування скрипта поширюється далі. Помилка локального запису файлу або неправильного аргументу може бути перехоплена Try/Catch.
- HTTP_Body тільки читає останній буфер: не повторює запит, не очищає відповідь та не видає дані іншого скрипту. Після двійкового GET використовуйте MemoryStream.ToArray() або збережений файл, а не цей текстовий буфер.

<a name="entry-api-uo-http_body-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-http_body-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
UO.HTTP_Get("https://example.com/");
object? result = UO.HTTP_Body();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-http_body-1-дозволити-дію-лише-за-очікуваного-тексту--прямий-скрипт"></a>
#### 1. Дозволити дію лише за очікуваного тексту — прямий скрипт

**Параметри та порядок виконання:**

- Сервіс повинен повернути allow. Інша відповідь, включаючи порожню, дає false. Приклад лише обчислює дозвіл; не запускає рух чи бій.
- Адреси example.com ілюстративні та не надають такий сервіс. Замініть їх своїми; запуск прикладу робить реальний HTTP-запит. Ігрових дій приклад не виконує.

```csharp
UO.HTTP_Get("https://example.com/C#-permission");
var permission = TrimText(UO.HTTP_Body());
return Truth(permission == "allow");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

<a name="entry-api-uo-http_body-2-зібрати-опис-із-двох-відповідей--функція-сценарію"></a>
#### 2. Зібрати опис із двох відповідей — функція сценарію

**Параметри та порядок виконання:**

- Спочатку зберігається назва маршруту, потім запитується опис. Без routeName другий GET замінив би першу відповідь.
- Адреси example.com ілюстративні та не надають такий сервіс. Замініть їх своїми; запуск прикладу робить реальний HTTP-запит. Ігрових дій приклад не виконує.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.HTTP_Get("https://example.com/route-name");
    var routeName = UO.HTTP_Body();
    UO.HTTP_Get("https://example.com/route-description");
    return routeName + ": " + UO.HTTP_Body();
    return null;
}
```

<a name="entry-api-uo-http_body-3-відокремити-бінарний-потік-від-текстового-буфера--клас-сценарію"></a>
#### 3. Відокремити бінарний потік від текстового буфера – клас сценарію.

**Параметри та порядок виконання:**

- Після GET з System.IO.MemoryStream байти знаходяться в потоці, а HTTP_Body порожній. Це діє і для коректної бінарної відповіді; порожній текст означає відсутність байтів.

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
        using (var data = new System.IO.MemoryStream())
        {
            UO.HTTP_Get("https://example.com/route-data.bin", data);
            string body = Convert.ToString(UO.HTTP_Body()) ?? "";
            UO.Print($"Binary bytes: {data.Length}; text-body characters: {body.Length}");
            return body;
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-http_body-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-http_body-uohttp_body--uohttp_body"></a>
#### `UO.HTTP_Body()` — `UO.HTTP_Body()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-2#helper-2ea1efdd7dc33b9b).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "http_body": return new InjectionValue(httpBody);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


