# Команди UO 10

<a name="entry-api-uo-followersmax"></a>

[Українська](UO-Commands-10#entry-api-uo-followersmax) · [Русский](RU-UO-Commands-10#entry-api-uo-followersmax) · [English](EN-UO-Commands-07#entry-api-uo-followersmax) · [Deutsch](DE-UO-Commands-08#entry-api-uo-followersmax) · [Français](FR-UO-Commands-08#entry-api-uo-followersmax) · [Italiano](IT-UO-Commands-08#entry-api-uo-followersmax) · [Español](ES-UO-Commands-08#entry-api-uo-followersmax) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-followersmax) · [日本語](JA-UO-Commands-09#entry-api-uo-followersmax) · [한국어](KO-UO-Commands-08#entry-api-uo-followersmax)

<a name="entry-api-uo-followersmax-uofollowersmax"></a>
## UO.FollowersMax

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-followersmax-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.FollowersMax();
```

Допомагає заздалегідь вирішити, чи вистачить персонажу місця для наступної прирученої чи покликаної істоти. Followers показує зайняті слоти управління, FollowersMax — їхня спільна межа. Це не число тварин поряд і не команда руху Follow.
Читає лічильник статусу свого персонажа: максимум слотів управління вихованцями.

<a name="entry-api-uo-followersmax-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-followersmax-повернене-значення"></a>
### Повернене значення

int — максимум слотів управління вихованцями, 0..255 у моделі клієнта. 0 може бути реальним значенням, відсутністю даних або відсутнім/знищеним Player. Ця кількість не bool, ID або type: 1 означає одну одиницю, а не успіх. Команда не перебирає об'єкти та не повертає масив.

<a name="entry-api-uo-followersmax-поведінка"></a>
### Поведінка

- Наприклад, зайнято «3» з «5» — вільно «2» слота. Значення 4 може означати чотири істоти по одному слоту, одне на чотири або іншу комбінацію. Для істоти на 2 слота перевірки «зайнято < максимум» недостатньо: потрібно maximum - current> = 2. Вартість конкретної істоти та ліміт визначає сервер; не підставляйте постійне 5 замість FollowersMax.
- 0 не доводить, що вихованець втрачений, помер або відпущений: це може бути порожнім або ще не оновленим статусом. Збільшення лічильника – лише додаткова ознака зміни контролю; воно не визначає, яка істота приручена. Перевіряйте також повідомлення сервера та самого вихованця. Ці слоти не рівні місцям у стайні.
- Команда не сприймає аргументів. Використовуйте точні сигнатури вище.
- Читання в ігровому потоці бере Player. FollowersMax, якщо поточний Player існує і не знищений; інакше 0. Екіпірування не перебирається, бонуси не перераховуються, статус не запитується, очікування поновлення немає. Присутня примара не дорівнює знищеному Player.
- PetsMax/FollowersMax повідомляє загальну дозволену сервером межу слотів зі статусу type >= 3, а не вільні слоти. Зайнятих слотів може бути більше межі. Вільну ємність рахуйте як maximum - current, замінюючи негативний результат на 0. Команда нічого не відпускає, не приручає та не закликає.
- CharacterStatus перевіряє обов'язкове тіло до оновлення. Weight є у своєму розширеному статусі, слоти - з type 3, Luck - з type 4, серверний WeightMax - з type 5. Компактний/старий пакет без необов'язкового лічильника залишає його попередній кеш. Новий Player починає з нулів; дзвінок не доводить отримання свіжого статусу.
- Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди. C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.
- Кожен дзвінок читає локальні дані заново. Змінна зберігає знімок; окремі читання можуть отримати різні оновлення сервера. Ненульовий результат не перевіряє підключення. Нуль може бути значенням чи відсутністю даних.

<a name="entry-api-uo-followersmax-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-followersmax-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.FollowersMax();
UO.Print("FollowersMax: " + Convert.ToString(result));
```

<a name="entry-api-uo-followersmax-1-порахувати-доступні-слоти-перед-виходом--прямий-скрипт"></a>
#### 1. Порахувати доступні слоти перед виходом – прямий скрипт

**Параметри та порядок виконання:**

- current - зайнято, maximum - межа, freeSlots - різниця. При невідомій/нульовій межі або суперечливих даних приклад припиняється, не стверджуючи, що місце є вільним. Команда лише читає останній статус, не вимагає нове оновлення.

```csharp
var current = UO.Followers();
var maximum = UO.FollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-followersmax-2-перевірити-місткість-перед-animal-taming--функція-сценарію"></a>
#### 2. Перевірити місткість перед Animal Taming – функція сценарію

**Параметри та порядок виконання:**

- Спочатку виберіть потрібну тварину, щоб її ID був у lasttarget. requiredSlots=2 — налаштування прикладу, замініть її реальною вартістю цієї істоти на вашому сервері. При нестачі місця не ставиться target і не викликається навички. Інакше черга мети готується до єдиного аргументу UseSkill("Animal Taming"). Початок спроби не гарантує успіху: важливі навички, дальність, приручення та відповідь сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.FollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-followersmax-3-перевикористовувати-перевірку-для-різної-вартості--клас-сценарію"></a>
#### 3. Перевикористовувати перевірку для різної вартості — клас сценарію

**Параметри та порядок виконання:**

- CanAddFollower — повністю оголошений помічник користувача, не нова UO-команда. Він повертає 1/true за достатнього кешованого ліміту, інакше 0/false. Параметр extraSlots — вартість істоти, що додається, не її type/ID. 2 - приклад; функція не приручає та не закликає. Перевірку слід повторити безпосередньо перед дії.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.FollowersMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-followersmax-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-followersmax-uofollowersmax--uofollowersmax"></a>
#### `UO.FollowersMax()` — `UO.FollowersMax()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [FollowersMax]`](Runtime-Helpers-0#helper-0105e30390d979e5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](Runtime-Helpers-1#helper-1c8085a541f4961e): `bridge.FollowersMax`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.FollowersMax
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-fontcolor"></a>

[Українська](UO-Commands-10#entry-api-uo-fontcolor) · [Русский](RU-UO-Commands-10#entry-api-uo-fontcolor) · [English](EN-UO-Commands-07#entry-api-uo-fontcolor) · [Deutsch](DE-UO-Commands-08#entry-api-uo-fontcolor) · [Français](FR-UO-Commands-08#entry-api-uo-fontcolor) · [Italiano](IT-UO-Commands-08#entry-api-uo-fontcolor) · [Español](ES-UO-Commands-08#entry-api-uo-fontcolor) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-fontcolor) · [日本語](JA-UO-Commands-09#entry-api-uo-fontcolor) · [한국어](KO-UO-Commands-08#entry-api-uo-fontcolor)

<a name="entry-api-uo-fontcolor-uofontcolor"></a>
## UO.FontColor

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-fontcolor-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.FontColor(object? color);
```

Встановлює hue наступних локальних UO.UOAMessage цього скрипту. Не змінює колір мови персонажа, звичайного «UO.Print», «InfoFindList» або тему «IDE».

<a name="entry-api-uo-fontcolor-параметри"></a>
### Параметри

- `color` — Обов'язковий числовий індекс hue 0..65535, наприклад 0x0044. Це не RGB. Всередині зберігається int, при виведенні наводиться до ushort; -1 НЕ означає скидання і перетворюється на 65535. Початкове значення нового runtime - 0x03B2. Форми без аргументів немає.

<a name="entry-api-uo-fontcolor-повернене-значення"></a>
### Повернене значення

void: немає результату, старого кольору чи ознаки успіху. Щоб пізніше повернути своє налаштування, зберігайте вибраний hue у змінній скрипті.

<a name="entry-api-uo-fontcolor-поведінка"></a>
### Поведінка

- Змінює лише state.FontColor, не друкує повідомлення та не надсилає мережевий пакет.
- Діє до наступного FontColor у тому ж runtime. Інший самостійний скрипт має власний стан. UO.Print(text,color) задає колір безпосередньо і не читає FontColor.

<a name="entry-api-uo-fontcolor-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-fontcolor-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.FontColor");
UO.FontColor(0x0021);
```

<a name="entry-api-uo-fontcolor-1-виділити-попередження-про-запаси--прямий-скрипт"></a>
#### 1. Виділити попередження про запаси – прямий скрипт

**Параметри та порядок виконання:**

- 0x0021 - індекс hue; підсумковий відтінок залежить від файлів hues клієнта. Повідомлення видно локально; його не вимовляє персонаж.

```csharp
UO.FontColor(0x0021);
var first = UO.FindList("0x0EED", "backpack");
if (Truth(first == ""))
{
    UO.UOAMessage("No gold in the loaded backpack");
}
else
{
    UO.UOAMessage("Gold units: " + Convert.ToString(UO.FindFullQuantity()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-fontcolor-2-загальна-процедура-кольорового-повідомлення--функція-сценарію"></a>
#### 2. Загальна процедура кольорового повідомлення – функція сценарію

**Параметри та порядок виконання:**

- Повна Notice приймає текст та hue. Останній встановлений hue залишається для наступного UOAMessage цього runtime. Вбудованого FontColor() для читання тут немає.

```csharp
return  RunScenario();
 object? RunScenario()
{
    Notice("Supplies checked", 0x0044);
    Notice("Restock needed", 0x0021);
    return null;
}

void Notice(dynamic text, dynamic hue)
{
    UO.FontColor(hue);
    UO.UOAMessage(text);
}
```

<a name="entry-api-uo-fontcolor-3-повернутися-до-відомого-базового-кольору--клас-сценарію"></a>
#### 3. Повернутися до відомого базового кольору – клас сценарію

**Параметри та порядок виконання:**

- 0x03B2 - початкове значення FontColor нового runtime. Finally повертає саме обрану базу при звичайному завершенні/оброблюваної помилки; воно не відновлює невідоме колишнє значення.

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
        var baseHue = 0x03B2;
        try
        {
            UO.FontColor(0x0021);
            UO.UOAMessage("Check the route before moving");
        }
        finally
        {
            UO.FontColor(baseHue);
        }

        UO.UOAMessage("Ready");
        UO.Print("Regular Print keeps its own color");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-fontcolor-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-fontcolor-uofontcolorcolor--uofontcolorany"></a>
#### `UO.FontColor(color)` — `UO.FontColor(Any)`

**Параметри:** `color` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-8#helper-89671fd2258300b2).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, state.FontColor)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "fontcolor": state.FontColor = Arg(0, state.FontColor); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-forget"></a>

[Українська](UO-Commands-10#entry-api-uo-forget) · [Русский](RU-UO-Commands-10#entry-api-uo-forget) · [English](EN-UO-Commands-07#entry-api-uo-forget) · [Deutsch](DE-UO-Commands-08#entry-api-uo-forget) · [Français](FR-UO-Commands-08#entry-api-uo-forget) · [Italiano](IT-UO-Commands-08#entry-api-uo-forget) · [Español](ES-UO-Commands-08#entry-api-uo-forget) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-forget) · [日本語](JA-UO-Commands-09#entry-api-uo-forget) · [한국어](KO-UO-Commands-08#entry-api-uo-forget)

<a name="entry-api-uo-forget-uoforget"></a>
## UO.Forget

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-forget-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Forget(object? name);
```

Без повідомлення видаляє збережене ім'я Runtime Objects.

<a name="entry-api-uo-forget-параметри"></a>
### Параметри

- `name` — Ім'я запису, що перетворюється на string.

<a name="entry-api-uo-forget-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="entry-api-uo-forget-поведінка"></a>
### Поведінка

- Гілка викликає state.Objects.Remove. На відміну від DeleteObject, ця форма не друкує підтвердження та не повідомляє про відсутнє ім'я. Об'єкт ігрового світу не видаляється.

<a name="entry-api-uo-forget-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-forget-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.Forget");
UO.Forget("temporary");
```

<a name="entry-api-uo-forget-1-видалити-тимчасове-імя--прямий-скрипт"></a>
#### 1. Видалити тимчасове ім'я – прямий скрипт

**Параметри та порядок виконання:**

- Видаляється лише зв'язок імені з serial.

```csharp
UO.EasyObject("temporary",UO.Self());
UO.Forget("temporary");
```

<a name="entry-api-uo-forget-2-відсутнє-імя--функція-сценарію"></a>
#### 2. Відсутнє ім'я – функція сценарію

**Параметри та порядок виконання:**

- Відсутнє ім'я не допускається.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Forget("missing-example-name");
    return null;
}
```

<a name="entry-api-uo-forget-3-імя-зі-змінної--клас-сценарію"></a>
#### 3. Ім'я зі змінної – клас сценарію

**Параметри та порядок виконання:**

- Видалення відноситься до точного рядка name.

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
        var name = "temporary";
        UO.EasyObject(name, UO.Self());
        UO.Forget(name);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-forget-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-forget-uoforgetname--uoforgetany"></a>
#### `UO.Forget(name)` — `UO.Forget(Any)`

**Параметри:** `name` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-D#helper-d3a33f11dfa9fd9d).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](Runtime-Helpers-C#helper-c398e54996674988): `state.Objects.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "forget": if (arguments.Length > 0) state.Objects.Remove(Text(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-foundedparamid"></a>

[Українська](UO-Commands-10#entry-api-uo-foundedparamid) · [Русский](RU-UO-Commands-10#entry-api-uo-foundedparamid) · [English](EN-UO-Commands-08#entry-api-uo-foundedparamid) · [Deutsch](DE-UO-Commands-08#entry-api-uo-foundedparamid) · [Français](FR-UO-Commands-08#entry-api-uo-foundedparamid) · [Italiano](IT-UO-Commands-08#entry-api-uo-foundedparamid) · [Español](ES-UO-Commands-08#entry-api-uo-foundedparamid) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-foundedparamid) · [日本語](JA-UO-Commands-09#entry-api-uo-foundedparamid) · [한국어](KO-UO-Commands-08#entry-api-uo-foundedparamid)

<a name="entry-api-uo-foundedparamid-uofoundedparamid"></a>
## UO.FoundedParamId

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-foundedparamid-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.FoundedParamId();
```

Повертає номер альтернативи пошукового шаблону.

<a name="entry-api-uo-foundedparamid-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-foundedparamid-повернене-значення"></a>
### Повернене значення

int — індекс від 0 у списку непустих альтернатив через |: success|failed дає 0 для success та 1 для failed. За кількох відповідних альтернатив береться перша в шаблоні. Без збігу або після прямого Journal також 0. Це не serial автора, не номер рядка і не type повідомлення.

<a name="entry-api-uo-foundedparamid-поведінка"></a>
### Поведінка

- Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.
- Спочатку перевіряйте результат пошуку > 0. Значення 0 саме собою не підтверджує успіх. Прогалини по краях та порожні альтернативи видаляються до нумерації.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  . У цій адаптації ID означає альтернативу, поля автора та типу доступні окремо через LineID/LineMsgType.

<a name="entry-api-uo-foundedparamid-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-foundedparamid-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.FoundedParamId();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-foundedparamid-1-два-результати--прямий-скрипт"></a>
#### 1. Два результати – прямий скрипт

**Параметри та порядок виконання:**

- success - альтернатива 0, failed - альтернатива 1. Успіх пошуку перевіряється окремо.
- Це аналіз тексту, а чи не підтвердження ігрової операції сервером.

```csharp
if (Truth(UO.InJournal("success|failed") > 0))
{
    var outcome = UO.FoundedParamId();
    if (Truth(outcome == 0))
    {
        UO.Print("Success text");
    }
    else
    {
        UO.Print("Failure text");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-foundedparamid-2-три-результати-без-регістру---функція-сценарію"></a>
#### 2. Три результати без регістру - функція сценарію

**Параметри та порядок виконання:**

- -1 відключає регістр. Результати «0», «1», «2» відповідають порядку альтернатив.
- Якщо рядок містить кілька варіантів, повертається перший відповідний шаблон.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.InJournal("mining|ore|empty", -1) > 0))
    {
        var kind = UO.FoundedParamId();
        UO.Print("Alternative: " + Convert.ToString(kind));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-foundedparamid-3-зберегти-вихід-перед-читанням-іншого-рядка--клас-сценарію"></a>
#### 3. Зберегти вихід перед читанням іншого рядка – клас сценарію

**Параметри та порядок виконання:**

- Journal(0) змінює вибір і скидає ID альтернативи, тому outcome зберігається заздалегідь.
- Новий виклик getter після Journal не описує попередній шаблон.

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
        if (Truth(UO.InJournal("success|failed") > 0))
        {
            var outcome = UO.FoundedParamId();
            var latest = UO.Journal(0);
            UO.Print("Saved outcome: " + Convert.ToString(outcome));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-foundedparamid-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-foundedparamid-uofoundedparamid--uofoundedparamid"></a>
#### `UO.FoundedParamId()` — `UO.FoundedParamId()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-E#helper-e2e42de373948061).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "foundedparamid":

                    return new InjectionValue(foundedTextId >= 0 ? foundedTextId : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-frozen"></a>

[Українська](UO-Commands-10#entry-api-uo-frozen) · [Русский](RU-UO-Commands-10#entry-api-uo-frozen) · [English](EN-UO-Commands-08#entry-api-uo-frozen) · [Deutsch](DE-UO-Commands-08#entry-api-uo-frozen) · [Français](FR-UO-Commands-08#entry-api-uo-frozen) · [Italiano](IT-UO-Commands-08#entry-api-uo-frozen) · [Español](ES-UO-Commands-08#entry-api-uo-frozen) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-frozen) · [日本語](JA-UO-Commands-09#entry-api-uo-frozen) · [한국어](KO-UO-Commands-08#entry-api-uo-frozen)

<a name="entry-api-uo-frozen-uofrozen"></a>
## UO.Frozen

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-frozen-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Frozen();
int UO.Frozen(object? value);
```

Перевіряє відомий клієнт прапор паралічу персонажа.

<a name="entry-api-uo-frozen-параметри"></a>
### Параметри

- `value` — Необов'язковий serial/ID mobile: число, hex-рядок, self, lasttarget або інше стандартне ім'я об'єкта або ім'я AddObject. Це не graphic/type. Без аргументу використається self. Невідоме ім'я дозволяється у 0; target не відкривається.

<a name="entry-api-uo-frozen-повернене-значення"></a>
### Повернене значення

Числовий прапор "int": "1" (умова виконано) - завантажений "mobile" має прапор "IsParalyzed"; 0 (умова не виконано) - прапора немає, mobile невідомий, вилучений або об'єкт є предметом. Це не час паралічу і не гарантія можливості руху в результаті 0.

<a name="entry-api-uo-frozen-поведінка"></a>
### Поведінка

- Використовуйте Paralyzed для перевірки прапора паралічу. Варіанти Is/Get, GetParalisa, Frozen і GetLocked читають той же прапор.
- Команда лише читає локальні дані. Вона не накладає і не знімає параліч, не чекає його закінчення і не надсилає запит на оновлення серверу.
- Результат цієї команди має тип int: використовуйте if (value != 0) або if (value == 0). Пряме порівняння з true/false та if (value) у C# неприпустимі. Значення зберігає сенс прапора, а чи не кількості чи ID.

<a name="entry-api-uo-frozen-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-frozen-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Frozen();
UO.Print("Frozen: " + Convert.ToString(result));
```

<a name="entry-api-uo-frozen-1-перевірити-себе-через-true---прямий-скрипт"></a>
#### 1. Перевірити себе через true - прямий скрипт

**Параметри та порядок виконання:**

- Порожні дужки вибирають self. state зберігає один знімок прапора; true - числова константа 1.
- Результат false не виключає стіни, відсутність витривалості або іншу причину зупинки.

```csharp
var state = UO.Frozen();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-frozen-2-перевірити-вибраного-mobile---функція-сценарію"></a>
#### 2. Перевірити вибраного mobile - функція сценарію

**Параметри та порядок виконання:**

- target зберігає hex-рядок serial останньої мети. IsNpc перевіряє, що це завантажений mobile, включаючи гравців.
- Команда з аргументом читає саме target. Вона не вибирає нового персонажа і не змінює lasttarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.Frozen(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-frozen-3-обмежене-очікування-для-усунення-паралічу--клас-сценарію"></a>
#### 3. Обмежене очікування для усунення паралічу – клас сценарію

**Параметри та порядок виконання:**

- Не більше 10 пауз по 100 мс. Кожен виклик без аргументу наново читає self.
- Після циклу окремо перевіряється наявність self. Це спостереження приблизно на секунду плюс виконання команд, а не гарантоване зняття паралічу.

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
        var attempts = 0;
        while (Truth(Truth(UO.Frozen()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.Frozen()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-frozen-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-frozen-uofrozen--uofrozen"></a>
#### `UO.Frozen()` — `UO.Frozen()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Frozen]`](Runtime-Helpers-4#helper-431cdec450491481).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](Runtime-Helpers-0#helper-045fc96bd5074114).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-frozen-uofrozenvalue--uofrozenany"></a>
#### `UO.Frozen(value)` — `UO.Frozen(Any)`

**Параметри:** `value` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Frozen]`](Runtime-Helpers-4#helper-431cdec450491481).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](Runtime-Helpers-A#helper-a062bbe7c25d344e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-funrunning"></a>

[Українська](UO-Commands-10#entry-api-uo-funrunning) · [Русский](RU-UO-Commands-10#entry-api-uo-funrunning) · [English](EN-UO-Commands-08#entry-api-uo-funrunning) · [Deutsch](DE-UO-Commands-08#entry-api-uo-funrunning) · [Français](FR-UO-Commands-09#entry-api-uo-funrunning) · [Italiano](IT-UO-Commands-08#entry-api-uo-funrunning) · [Español](ES-UO-Commands-08#entry-api-uo-funrunning) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-funrunning) · [日本語](JA-UO-Commands-09#entry-api-uo-funrunning) · [한국어](KO-UO-Commands-09#entry-api-uo-funrunning)

<a name="entry-api-uo-funrunning-uofunrunning"></a>
## UO.FunRunning

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-funrunning-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.FunRunning(object? subrutineName);
```

Перевіряє, чи виконується зареєстрований C#-callback із зазначеним ім'ям. Результат 1 включає ручну паузу; завершена чи скасовується завдання дає 0.

<a name="entry-api-uo-funrunning-параметри"></a>
### Параметри

- `subrutineName` — рядкове ім’я, задане RegisterRoutine. Пробіли по краях видаляються; пошук зареєстрованого імені не залежить від регістру.

<a name="entry-api-uo-funrunning-повернене-значення"></a>
### Повернене значення

int: 1 — умова виконана, 0 — не виконано. Збережіть результат одного виклику, якщо він потрібний кількох перевірок.

<a name="entry-api-uo-funrunning-поведінка"></a>
### Поведінка

Значення `UO.FunRunning(name) == 0` також можливе одразу після запиту скасування. Воно не означає, що блок `finally` попереднього callback уже завершився. Повторний `CallSub` або `Exec` того самого локального імені пропускається, поки попередній обробник фактично не завершить роботу.

- Реєстрація та завдання належать одному виконанню. Інший персонаж, профіль чи наступний запуск має власний реєстр.
- ?RegisterRoutine? приймає ?`Action`?, ?`Func<Task>`? або делегат з масивом рядкових аргументів для ?Exec?. Видалення реєстрації не запускає код і унеможливлює подальший пошук імені.
- Основний скрипт повинен залишатися активним, поки потрібні його помічники: після закінчення завдання скасовуються, а реєстрації та підписки звільняються.
- FunRunning не є індексом менеджера. GetScriptsList та GetScriptState описують самостійні запуски файлів; локальний callback окремого індексу не отримує.
- Помилка callback передається основному скрипту на наступній перевірці. WaitAsync, UO.Wait та інструментовані C#-цикли підтримують паузу, скасування та обробку черги подій.

<a name="entry-api-uo-funrunning-завантажені-c-файли"></a>
### Завантажені C#-файли

Крім локальних делегатів, поточний менеджер підтримує явно завантажені C#-входи з ключем на кшталт Child.csx::Main. SubExists та FunRunning приймають такий ключ; CallSub запускає файл без Args, а Exec("exec Child.csx::Main 'north gate' 42") передає Args. Ключ із пробілами полягає в лапки всередині Exec. Унікальне коротке ім'я припустимо, неоднозначне ім'я не вибирає випадкового файлу. Локальна реєстрація має пріоритет. Файловий запуск отримує власний контекст та час життя у поточному світі/менеджері; локальні делегати належать до виконання, яке їх зареєструвало.

<a name="entry-api-uo-funrunning-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-funrunning-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

```csharp
RegisterRoutine("Hello", async () => await WaitAsync(100));
UO.CallSub("Hello");
UO.Print("Running flag: " + UO.FunRunning("Hello"));
while (UO.FunRunning("Hello") != 0) await WaitAsync(25);
```

<a name="entry-api-uo-funrunning-1-запустити-зареєстрований-спостерігач-без-накладання--прямий-скрипт"></a>
#### 1. Запустити зареєстрований спостерігач без накладання – прямий скрипт

**Параметри та порядок виконання:**

- Спочатку RegisterRoutine пов'язує ім'я з C#-функцією. FunRunning перевіряє завдання цього виконання, включаючи паузу. Основний скрипт залишається активним до завершення помічника.

```csharp
var registration = RegisterRoutine("WeightWatch", WatchWeight);
if (UO.FunRunning("WeightWatch") == 0) UO.CallSub("WeightWatch");
while (UO.FunRunning("WeightWatch") != 0) await WaitAsync(25);

async Task WatchWeight()
{
    for (int sample = 0; sample < 3; sample++)
    {
        UO.Print($"Weight: {UO.Weight()}");
        await WaitAsync(250);
    }
}
```

<a name="entry-api-uo-funrunning-2-дочекатися-завершення-та-прочитати-результат-фонової-роботи--функція-сценарію"></a>
#### 2. Дочекатися завершення та прочитати результат фонової роботи – функція сценарію

**Параметри та порядок виконання:**

- Async-делегат змінює загальний лічильник через `Interlocked`. Після FunRunning=0 результат читається через `Volatile`. Це локальний callback; окремого індексу GetScriptsList у нього немає.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int completed = 0;
    var registration = RegisterRoutine("Worker", async () =>
    {
        await WaitAsync(150);
        Interlocked.Exchange(ref completed, 1);
    });
    UO.CallSub("Worker");
    UO.Print($"Worker active: {UO.FunRunning("Worker") != 0}");
    while (UO.FunRunning("Worker") != 0)
        await WaitAsync(25);
    return Volatile.Read(ref completed) == 1;
    return null;
}
```

<a name="entry-api-uo-funrunning-3-скасувати-зареєстрований-async-помічник--клас-сценарію"></a>
#### 3. Скасувати зареєстрований async-помічник – клас сценарію

**Параметри та порядок виконання:**

- Terminate вибирає зареєстроване завдання поточного виконання. Очікування WaitAsync використовує її токен скасування. `finally` виконує очищення; подальші ігрові дії скасованого завдання не допускаються.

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
        int cleanupDone = 0;
        var registration = RegisterRoutine("Worker", async () =>
        {
            try
            {
                await WaitAsync(5000);
            }
            finally
            {
                Interlocked.Exchange(ref cleanupDone, 1);
            }
        });
        UO.CallSub("Worker");
        await WaitAsync(100);
        if (UO.FunRunning("Worker") != 0)
            UO.Terminate("Worker");
        while (UO.FunRunning("Worker") != 0)
            await WaitAsync(25);
        while (Volatile.Read(ref cleanupDone) == 0)
            await WaitAsync(25);
        return true;
        return null;
    }

    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-funrunning-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-funrunning-uofunrunningsubrutinename--uofunrunningstring"></a>
#### `UO.FunRunning(subrutineName)` — `UO.FunRunning(String)`

**Параметри:** `subrutineName` (String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](Runtime-Helpers-7#helper-70d5a8bfb8058b88).
- [`InjectionScript.Runtime.InjectionApiUO.FunRunning`](Runtime-Helpers-E#helper-e59ef452343e10c2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FunRunning`](Runtime-Helpers-5#helper-5e623a5fe213fe14): `bridge.FunRunning(subrutineName)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "FunRunning":
                string runningName = Convert.ToString(arguments[0]) ?? "";
                result = IsRunning(runningName) || events is ICSharpScriptHost runningHost && runningHost.IsCSharpScriptRunning(runningName) ? 1 : 0;
                return true;
```

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int FunRunning(string subrutineName) => bridge.FunRunning(subrutineName) ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-glistclear"></a>

[Українська](UO-Commands-10#entry-api-uo-glistclear) · [Русский](RU-UO-Commands-10#entry-api-uo-glistclear) · [English](EN-UO-Commands-08#entry-api-uo-glistclear) · [Deutsch](DE-UO-Commands-08#entry-api-uo-glistclear) · [Français](FR-UO-Commands-09#entry-api-uo-glistclear) · [Italiano](IT-UO-Commands-08#entry-api-uo-glistclear) · [Español](ES-UO-Commands-08#entry-api-uo-glistclear) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-glistclear) · [日本語](JA-UO-Commands-09#entry-api-uo-glistclear) · [한국어](KO-UO-Commands-09#entry-api-uo-glistclear)

<a name="entry-api-uo-glistclear-uoglistclear"></a>
## UO.GListClear

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-glistclear-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.GListClear();
```

Очищає весь тимчасовий перелік перед новою серією дій.

<a name="entry-api-uo-glistclear-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-glistclear-повернене-значення"></a>
### Повернене значення

void - результату немає. Після очищення GListSize() повертає 0.

<a name="entry-api-uo-glistclear-поведінка"></a>
### Поведінка

- Список належить екземпляру runtime. Інші запуски скриптів мають списки. GList не є спільним міжпрофільним сховищем; ці команди не записують файл і не входять до збереженого стану профілю. Новому runtime дістається порожній список. Це також не var/оголошення змінної і не UO.SetGlobal.
- Нове ім'я додається до кінця. Повторне ім'я без урахування регістру замінює значення та написання імені на попередньому місці. Читання нічого не видаляє. Не можна очищати чи додавати записи серед перебору, якщо потрібні стабільні індекси.
- Операції локальні: без пакетів, пошуку об'єктів та затримки. Set/Get шукають ім'я послідовно; для великих наборів використовуйте Dictionary. Окремої команди видалення одного ключа у цій родині немає; Clear очищає усі записи.

<a name="entry-api-uo-glistclear-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-glistclear-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.GListClear");
UO.GListClear();
```

<a name="entry-api-uo-glistclear-1-glistclear---1---прямий-скрипт"></a>
#### 1. GListClear - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Clear видаляє обидва правила, Size підтверджує порожнечу. Предмети персонажа залишаються дома.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
UO.GListClear();
if (Truth(UO.GListSize() == 0))
{
    UO.Print("Batch rules cleared");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistclear-2-glistclear--2--функція-сценарію"></a>
#### 2. GListClear — 2 — функція сценарію

**Параметри та порядок виконання:**

- Старі правила видаляються перед додаванням ore; перебір показує лише нове правило з graphic 0x19B9.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    UO.GListClear();
    UO.GListSet("ore", 0x19B9);
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        var name = UO.GListPosName(i);
        var graphic = UO.GListPosValue(i);
        UO.Print(name + " | graphic: " + Convert.ToString(graphic));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistclear-3-glistclear---3---клас-сценарію"></a>
#### 3. GListClear - 3 - клас сценарію

**Параметри та порядок виконання:**

- Число, раніше прочитане в retained, залишається доступним після очищення списку. Список містить 0 записів.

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
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        var retained = UO.GListGet("bandage");
        UO.GListClear();
        UO.Print("Retained graphic: " + Convert.ToString(retained));
        UO.Print("Remaining entries: " + Convert.ToString(UO.GListSize()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-glistclear-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-glistclear-uoglistclear--uoglistclear"></a>
#### `UO.GListClear()` — `UO.GListClear()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GListClear`](Runtime-Helpers-0#helper-0185522eca3ac0ef).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void GListClear() => globalList.Clear();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-glistget"></a>

[Українська](UO-Commands-10#entry-api-uo-glistget) · [Русский](RU-UO-Commands-10#entry-api-uo-glistget) · [English](EN-UO-Commands-08#entry-api-uo-glistget) · [Deutsch](DE-UO-Commands-08#entry-api-uo-glistget) · [Français](FR-UO-Commands-09#entry-api-uo-glistget) · [Italiano](IT-UO-Commands-08#entry-api-uo-glistget) · [Español](ES-UO-Commands-08#entry-api-uo-glistget) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-glistget) · [日本語](JA-UO-Commands-09#entry-api-uo-glistget) · [한국어](KO-UO-Commands-09#entry-api-uo-glistget)

<a name="entry-api-uo-glistget-uoglistget"></a>
## UO.GListGet

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-glistget-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GListGet(object? nameValue);
```

Читає значення з тимчасового списку на ім'я правила або лічильника.

<a name="entry-api-uo-glistget-параметри"></a>
### Параметри

- `nameValue` - object? перетворюється на рядок. Імена порівнюються без урахування регістру: "bandage" та "BANDAGE" - один ключ. Рекомендується непусте рядкове ім'я; порожнє ім'я також припустимо.

<a name="entry-api-uo-glistget-повернене-значення"></a>
### Повернене значення

object? - Збережене значення з колишнім типом. Якщо ключа немає, int 0. Збережений 0 не відрізняється від відсутності по одному GListGet; перевіряйте імена.

<a name="entry-api-uo-glistget-поведінка"></a>
### Поведінка

- Список належить екземпляру runtime. Інші запуски скриптів мають списки. GList не є спільним міжпрофільним сховищем; ці команди не записують файл і не входять до збереженого стану профілю. Новому runtime дістається порожній список. Це також не var/оголошення змінної і не UO.SetGlobal.
- Нове ім'я додається до кінця. Повторне ім'я без урахування регістру замінює значення та написання імені на попередньому місці. Читання нічого не видаляє. Не можна очищати чи додавати записи серед перебору, якщо потрібні стабільні індекси.
- Операції локальні: без пакетів, пошуку об'єктів та затримки. Set/Get шукають ім'я послідовно; для великих наборів використовуйте Dictionary. Окремої команди видалення одного ключа у цій родині немає; Clear очищає усі записи.

<a name="entry-api-uo-glistget-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-glistget-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
UO.GListSet("simple_value", 42);
object? result = UO.GListGet("simple_value");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-glistget-1-glistget---1---прямий-скрипт"></a>
#### 1. GListGet - 1 - прямий скрипт

**Параметри та порядок виконання:**

- BANDAGE знаходить ключ bandage. 0x0E21 - graphic бинта, не його унікальний serial.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
var graphic = UO.GListGet("BANDAGE");
if (Truth(graphic == 0x0E21))
{
    UO.Print("Bandage rule selected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistget-2-glistget--2--функція-сценарію"></a>
#### 2. GListGet — 2 — функція сценарію

**Параметри та порядок виконання:**

- Повна функція HasEntry перебирає імена; так 0 у processed відрізняється від відсутнього missing. Для власних ключів тут використані ASCII-імена.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    if (Truth(HasEntry("processed")))
    {
        var count = UO.GListGet("processed");
        UO.Print("Recorded count: " + Convert.ToString(count));
    }

    if (!(Truth(HasEntry("missing"))))
    {
        UO.Print("No entry named missing");
    }

    return null;
}

dynamic HasEntry(dynamic name)
{
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        if (Truth(Convert.ToString(UO.GListPosName(i)) == Convert.ToString(name)))
        {
            return true;
        }

        i = i + 1;
    }

    return false;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistget-3-glistget---3---клас-сценарію"></a>
#### 3. GListGet - 3 - клас сценарію

**Параметри та порядок виконання:**

- delay - Число мілісекунд; UO.Wait викликається тільки для значення в діапазоні 50–5000. Приклад чекає 350 мс.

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
        UO.GListClear();
        UO.GListSet("delay", 350);
        var delayMs = UO.GListGet("delay");
        if (Truth(delayMs >= 50) && Truth(delayMs <= 5000))
        {
            await Delay(delayMs);
        }
        else
        {
            UO.Print("Delay outside the accepted range");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-glistget-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-glistget-uoglistgetnamevalue--uoglistgetany"></a>
#### `UO.GListGet(nameValue)` — `UO.GListGet(Any)`

**Параметри:** `nameValue` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GListGet`](Runtime-Helpers-0#helper-07e0ea2a2ee1cbee).
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `nameValue.ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GListGet(InjectionValue nameValue)

        {

            string name = nameValue.ToString();

            int index = globalList.FindIndex(pair => pair.Key.Equals(name, StringComparison.OrdinalIgnoreCase));

            return index >= 0 ? globalList[index].Value : InjectionValue.Zero;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-glistposname"></a>

[Українська](UO-Commands-10#entry-api-uo-glistposname) · [Русский](RU-UO-Commands-10#entry-api-uo-glistposname) · [English](EN-UO-Commands-08#entry-api-uo-glistposname) · [Deutsch](DE-UO-Commands-08#entry-api-uo-glistposname) · [Français](FR-UO-Commands-09#entry-api-uo-glistposname) · [Italiano](IT-UO-Commands-08#entry-api-uo-glistposname) · [Español](ES-UO-Commands-08#entry-api-uo-glistposname) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-glistposname) · [日本語](JA-UO-Commands-09#entry-api-uo-glistposname) · [한국어](KO-UO-Commands-09#entry-api-uo-glistposname)

<a name="entry-api-uo-glistposname-uoglistposname"></a>
## UO.GListPosName

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-glistposname-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.GListPosName(object? index);
```

Читає ім'я запису за її позицією для перебору правил.

<a name="entry-api-uo-glistposname-параметри"></a>
### Параметри

- `index` — int: індекс від 0 до GListSize()-1 включно. Це не serial, graphic або кількість одиниць у стопці.

<a name="entry-api-uo-glistposname-повернене-значення"></a>
### Повернене значення

string - ім'я в останній записаній формі регістру. Неприпустимий індекс повертає ""; порожній ключ теж повертає "".

<a name="entry-api-uo-glistposname-поведінка"></a>
### Поведінка

- Список належить екземпляру runtime. Інші запуски скриптів мають списки. GList не є спільним міжпрофільним сховищем; ці команди не записують файл і не входять до збереженого стану профілю. Новому runtime дістається порожній список. Це також не var/оголошення змінної і не UO.SetGlobal.
- Нове ім'я додається до кінця. Повторне ім'я без урахування регістру замінює значення та написання імені на попередньому місці. Читання нічого не видаляє. Не можна очищати чи додавати записи серед перебору, якщо потрібні стабільні індекси.
- Операції локальні: без пакетів, пошуку об'єктів та затримки. Set/Get шукають ім'я послідовно; для великих наборів використовуйте Dictionary. Окремої команди видалення одного ключа у цій родині немає; Clear очищає усі записи.

<a name="entry-api-uo-glistposname-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-glistposname-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
UO.GListClear();
UO.GListSet("simple_value", 42);
var result = UO.GListPosName(0);
UO.Print("GListPosName: " + Convert.ToString(result));
```

<a name="entry-api-uo-glistposname-1-glistposname---1---прямий-скрипт"></a>
#### 1. GListPosName - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Індекс 0 означає перше правило. Перед читанням перевіряється, що список не порожній.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
if (Truth(UO.GListSize() > 0))
{
    var first = UO.GListPosName(0);
    UO.Print("First rule: " + first);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistposname-2-glistposname--2--функція-сценарію"></a>
#### 2. GListPosName — 2 — функція сценарію

**Параметри та порядок виконання:**

- HasEntry повертає true для записаного нульового лічильника та false для відсутнього імені.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    if (Truth(HasEntry("processed")))
    {
        var count = UO.GListGet("processed");
        UO.Print("Recorded count: " + Convert.ToString(count));
    }

    if (!(Truth(HasEntry("missing"))))
    {
        UO.Print("No entry named missing");
    }

    return null;
}

dynamic HasEntry(dynamic name)
{
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        if (Truth(Convert.ToString(UO.GListPosName(i)) == Convert.ToString(name)))
        {
            return true;
        }

        i = i + 1;
    }

    return false;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistposname-3-glistposname---3---клас-сценарію"></a>
#### 3. GListPosName - 3 - клас сценарію

**Параметри та порядок виконання:**

- Повторний запис BANDAGE змінює написання імені на першій позиції; gold залишається другий.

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
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        UO.GListSet("BANDAGE", 0x0E21);
        var i = 0;
        while (Truth(i < UO.GListSize()))
        {
            var name = UO.GListPosName(i);
            var graphic = UO.GListPosValue(i);
            UO.Print(name + " | graphic: " + Convert.ToString(graphic));
            i = i + 1;
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-glistposname-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-glistposname-uoglistposnameindex--uoglistposnameinteger"></a>
#### `UO.GListPosName(index)` — `UO.GListPosName(Integer)`

**Параметри:** `index` (Integer)

**Результат:** `string` / `String`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GListPosName`](Runtime-Helpers-1#helper-149313f30e67ae7e).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GListPosName(int index) => index >= 0 && index < globalList.Count ? globalList[index].Key : string.Empty;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-glistposvalue"></a>

[Українська](UO-Commands-10#entry-api-uo-glistposvalue) · [Русский](RU-UO-Commands-10#entry-api-uo-glistposvalue) · [English](EN-UO-Commands-08#entry-api-uo-glistposvalue) · [Deutsch](DE-UO-Commands-08#entry-api-uo-glistposvalue) · [Français](FR-UO-Commands-09#entry-api-uo-glistposvalue) · [Italiano](IT-UO-Commands-08#entry-api-uo-glistposvalue) · [Español](ES-UO-Commands-08#entry-api-uo-glistposvalue) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-glistposvalue) · [日本語](JA-UO-Commands-09#entry-api-uo-glistposvalue) · [한국어](KO-UO-Commands-09#entry-api-uo-glistposvalue)

<a name="entry-api-uo-glistposvalue-uoglistposvalue"></a>
## UO.GListPosValue

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-glistposvalue-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GListPosValue(object? index);
```

Читає значення запису за позицією, наприклад graphic із заздалегідь заповненого списку.

<a name="entry-api-uo-glistposvalue-параметри"></a>
### Параметри

- `index` — int: індекс від 0 до GListSize()-1 включно. Це не serial, graphic або кількість одиниць у стопці.

<a name="entry-api-uo-glistposvalue-повернене-значення"></a>
### Повернене значення

object? - Значення зі збереженим типом; неприпустимий індекс повертає int 0. Перевіряйте межі, оскільки справжній 0 допустимо.

<a name="entry-api-uo-glistposvalue-поведінка"></a>
### Поведінка

- Список належить екземпляру runtime. Інші запуски скриптів мають списки. GList не є спільним міжпрофільним сховищем; ці команди не записують файл і не входять до збереженого стану профілю. Новому runtime дістається порожній список. Це також не var/оголошення змінної і не UO.SetGlobal.
- Нове ім'я додається до кінця. Повторне ім'я без урахування регістру замінює значення та написання імені на попередньому місці. Читання нічого не видаляє. Не можна очищати чи додавати записи серед перебору, якщо потрібні стабільні індекси.
- Операції локальні: без пакетів, пошуку об'єктів та затримки. Set/Get шукають ім'я послідовно; для великих наборів використовуйте Dictionary. Окремої команди видалення одного ключа у цій родині немає; Clear очищає усі записи.

<a name="entry-api-uo-glistposvalue-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-glistposvalue-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
UO.GListClear();
UO.GListSet("simple_value", 42);
object? result = UO.GListPosValue(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-glistposvalue-1-glistposvalue---1---прямий-скрипт"></a>
#### 1. GListPosValue - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Індекс 1 вибирає друге правило gold. Перевірка кордонів передує читання значення.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
var index = 1;
if (Truth(index >= 0) && Truth(index < UO.GListSize()))
{
    var graphic = UO.GListPosValue(index);
    UO.Print("Second rule graphic: " + Convert.ToString(graphic));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistposvalue-2-glistposvalue--2--функція-сценарію"></a>
#### 2. GListPosValue — 2 — функція сценарію

**Параметри та порядок виконання:**

- Перебір шукає graphic бинта у правилах, а не предмет у світі; жодних ігрових запитів не надсилається.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    var total = UO.GListSize();
    var i = 0;
    while (Truth(i < total))
    {
        var graphic = UO.GListPosValue(i);
        if (Truth(graphic == 0x0E21))
        {
            UO.Print("Bandage rule at index " + Convert.ToString(i));
        }

        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistposvalue-3-glistposvalue---3---клас-сценарію"></a>
#### 3. GListPosValue - 3 - клас сценарію

**Параметри та порядок виконання:**

- Індекс 0 існує, тому значення 0 є дійсним лічильником; перевірка значення на ненульове тут була б помилкою.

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
        UO.GListClear();
        UO.GListSet("processed", 0);
        var index = 0;
        if (Truth(index < UO.GListSize()))
        {
            var count = UO.GListPosValue(index);
            UO.Print("Valid zero count: " + Convert.ToString(count));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-glistposvalue-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-glistposvalue-uoglistposvalueindex--uoglistposvalueinteger"></a>
#### `UO.GListPosValue(index)` — `UO.GListPosValue(Integer)`

**Параметри:** `index` (Integer)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GListPosValue`](Runtime-Helpers-A#helper-ae7ded435b32a801).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GListPosValue(int index) => index >= 0 && index < globalList.Count ? globalList[index].Value : InjectionValue.Zero;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-glistset"></a>

[Українська](UO-Commands-10#entry-api-uo-glistset) · [Русский](RU-UO-Commands-10#entry-api-uo-glistset) · [English](EN-UO-Commands-08#entry-api-uo-glistset) · [Deutsch](DE-UO-Commands-08#entry-api-uo-glistset) · [Français](FR-UO-Commands-09#entry-api-uo-glistset) · [Italiano](IT-UO-Commands-08#entry-api-uo-glistset) · [Español](ES-UO-Commands-08#entry-api-uo-glistset) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-glistset) · [日本語](JA-UO-Commands-09#entry-api-uo-glistset) · [한국어](KO-UO-Commands-09#entry-api-uo-glistset)

<a name="entry-api-uo-glistset-uoglistset"></a>
## UO.GListSet

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-glistset-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.GListSet(object? nameValue, object? value);
```

Записує іменоване значення у тимчасовий список: наприклад, graphic правила лута чи лічильник оброблених предметів.

<a name="entry-api-uo-glistset-параметри"></a>
### Параметри

- `nameValue` - object? перетворюється на рядок. Імена порівнюються без урахування регістру: "bandage" та "BANDAGE" - один ключ. Рекомендується непусте рядкове ім'я; порожнє ім'я також припустимо.

<a name="entry-api-uo-glistset-повернене-значення"></a>
### Повернене значення

void - результату немає; окрема команда, без присвоєння.

<a name="entry-api-uo-glistset-поведінка"></a>
### Поведінка

- Список належить екземпляру runtime. Інші запуски скриптів мають списки. GList не є спільним міжпрофільним сховищем; ці команди не записують файл і не входять до збереженого стану профілю. Новому runtime дістається порожній список. Це також не var/оголошення змінної і не UO.SetGlobal.
- Нове ім'я додається до кінця. Повторне ім'я без урахування регістру замінює значення та написання імені на попередньому місці. Читання нічого не видаляє. Не можна очищати чи додавати записи серед перебору, якщо потрібні стабільні індекси.
- Операції локальні: без пакетів, пошуку об'єктів та затримки. Set/Get шукають ім'я послідовно; для великих наборів використовуйте Dictionary. Окремої команди видалення одного ключа у цій родині немає; Clear очищає усі записи.

<a name="entry-api-uo-glistset-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-glistset-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.GListSet");
UO.GListSet("gold", 0x0EED);
```

<a name="entry-api-uo-glistset-1-glistset---1---прямий-скрипт"></a>
#### 1. GListSet - 1 - прямий скрипт

**Параметри та порядок виконання:**

- bandage та gold - імена правил, числа - graphic. BANDAGE замінює перший запис, не створює третій; висновок показує порядок.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
UO.GListSet("BANDAGE", 0x0E21);
var i = 0;
while (Truth(i < UO.GListSize()))
{
    var name = UO.GListPosName(i);
    var graphic = UO.GListPosValue(i);
    UO.Print(name + " | graphic: " + Convert.ToString(graphic));
    i = i + 1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistset-2-glistset--2--функція-сценарію"></a>
#### 2. GListSet — 2 — функція сценарію

**Параметри та порядок виконання:**

- processed починається з 0. Три кроки збільшують збережений лічильник до 3; ігрові предмети тут не переміщуються.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    for (int i = (int)(1); i <= 3; i += (int)(1))
    {
        UO.GListSet("processed", UO.GListGet("processed") + 1);
    }

    UO.Print("Recorded count: " + Convert.ToString(UO.GListGet("processed")));
    return null;
}
```

<a name="entry-api-uo-glistset-3-glistset---3---клас-сценарію"></a>
#### 3. GListSet - 3 - клас сценарію

**Параметри та порядок виконання:**

- mode – рядок, limit – число 2. Режим вибирає гілку, число обмежує обробку двома кроками.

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
        UO.GListClear();
        UO.GListSet("mode", "inspect");
        UO.GListSet("limit", 2);
        if (Truth(UO.GListGet("mode") == "inspect"))
        {
            for (int i = (int)(1); i <= UO.GListGet("limit"); i += (int)(1))
            {
                UO.Print("Inspect batch: " + Convert.ToString(i));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-glistset-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-glistset-uoglistsetnamevalue-value--uoglistsetanyany"></a>
#### `UO.GListSet(nameValue, value)` — `UO.GListSet(Any,Any)`

**Параметри:** `nameValue` (Any), `value` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GListSet`](Runtime-Helpers-C#helper-c6196ee8d35de5e7).
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `nameValue.ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void GListSet(InjectionValue nameValue, InjectionValue value)

        {

            string name = nameValue.ToString();

            int index = globalList.FindIndex(pair => pair.Key.Equals(name, StringComparison.OrdinalIgnoreCase));

            var entry = new KeyValuePair<string, InjectionValue>(name, value);

            if (index >= 0)

                globalList[index] = entry;

            else

                globalList.Add(entry);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-glistsize"></a>

[Українська](UO-Commands-10#entry-api-uo-glistsize) · [Русский](RU-UO-Commands-10#entry-api-uo-glistsize) · [English](EN-UO-Commands-08#entry-api-uo-glistsize) · [Deutsch](DE-UO-Commands-08#entry-api-uo-glistsize) · [Français](FR-UO-Commands-09#entry-api-uo-glistsize) · [Italiano](IT-UO-Commands-08#entry-api-uo-glistsize) · [Español](ES-UO-Commands-08#entry-api-uo-glistsize) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-glistsize) · [日本語](JA-UO-Commands-09#entry-api-uo-glistsize) · [한국어](KO-UO-Commands-09#entry-api-uo-glistsize)

<a name="entry-api-uo-glistsize-uoglistsize"></a>
## UO.GListSize

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-glistsize-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GListSize();
```

Вважає іменовані записи тимчасового списку, щоб перевірити порожнечу або обмежити перебір.

<a name="entry-api-uo-glistsize-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-glistsize-повернене-значення"></a>
### Повернене значення

int >= 0 — кількість унікальних імен, не кількість предметів чи одиниць у стосах.

<a name="entry-api-uo-glistsize-поведінка"></a>
### Поведінка

- Список належить екземпляру runtime. Інші запуски скриптів мають списки. GList не є спільним міжпрофільним сховищем; ці команди не записують файл і не входять до збереженого стану профілю. Новому runtime дістається порожній список. Це також не var/оголошення змінної і не UO.SetGlobal.
- Нове ім'я додається до кінця. Повторне ім'я без урахування регістру замінює значення та написання імені на попередньому місці. Читання нічого не видаляє. Не можна очищати чи додавати записи серед перебору, якщо потрібні стабільні індекси.
- Операції локальні: без пакетів, пошуку об'єктів та затримки. Set/Get шукають ім'я послідовно; для великих наборів використовуйте Dictionary. Окремої команди видалення одного ключа у цій родині немає; Clear очищає усі записи.

<a name="entry-api-uo-glistsize-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-glistsize-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GListSize();
UO.Print("GListSize: " + Convert.ToString(result));
```

<a name="entry-api-uo-glistsize-1-glistsize---1---прямий-скрипт"></a>
#### 1. GListSize - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Порожній набір припиняє процедуру до обробки правил.

```csharp
UO.GListClear();
if (Truth(UO.GListSize() == 0))
{
    UO.Print("No batch rules; stop here");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistsize-2-glistsize--2--функція-сценарію"></a>
#### 2. GListSize — 2 — функція сценарію

**Параметри та порядок виконання:**

- Два правила перебираються за індексами 0 та 1; умова i < Size не допускає звернення до індексу 2.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        var name = UO.GListPosName(i);
        var graphic = UO.GListPosValue(i);
        UO.Print(name + " | graphic: " + Convert.ToString(graphic));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-glistsize-3-glistsize---3---клас-сценарію"></a>
#### 3. GListSize - 3 - клас сценарію

**Параметри та порядок виконання:**

- Заміна BANDAGE не збільшує кількість імен; до та після Size дорівнює 2.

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
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        var before = UO.GListSize();
        UO.GListSet("BANDAGE", 0x0E21);
        if (Truth(UO.GListSize() == before))
        {
            UO.Print("Existing rule updated without an extra entry");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-glistsize-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-glistsize-uoglistsize--uoglistsize"></a>
#### `UO.GListSize()` — `UO.GListSize()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GListSize`](Runtime-Helpers-D#helper-d377d3de4a07781d).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GListSize() => globalList.Count;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gameserveripstring"></a>

[Українська](UO-Commands-10#entry-api-uo-gameserveripstring) · [Русский](RU-UO-Commands-10#entry-api-uo-gameserveripstring) · [English](EN-UO-Commands-08#entry-api-uo-gameserveripstring) · [Deutsch](DE-UO-Commands-08#entry-api-uo-gameserveripstring) · [Français](FR-UO-Commands-09#entry-api-uo-gameserveripstring) · [Italiano](IT-UO-Commands-08#entry-api-uo-gameserveripstring) · [Español](ES-UO-Commands-08#entry-api-uo-gameserveripstring) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-gameserveripstring) · [日本語](JA-UO-Commands-09#entry-api-uo-gameserveripstring) · [한국어](KO-UO-Commands-09#entry-api-uo-gameserveripstring)

<a name="entry-api-uo-gameserveripstring-uogameserveripstring"></a>
## UO.GameServerIPString

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-gameserveripstring-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GameServerIPString();
```

Читає настроєну адресу сервера із глобальних налаштувань клієнта.

<a name="entry-api-uo-gameserveripstring-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-gameserveripstring-повернене-значення"></a>
### Повернене значення

string — Settings.GlobalSettings.IP або порожній рядок, якщо значення відсутнє.

<a name="entry-api-uo-gameserveripstring-поведінка"></a>
### Поведінка

- GameServerAddress у поточному bridge читає глобальне налаштування IP. Це не DNS/мережевий запит та не перевірка адреси фактичного peer; менеджерська сесія може мати власні параметри з'єднання.

<a name="entry-api-uo-gameserveripstring-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-gameserveripstring-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GameServerIPString();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gameserveripstring-1-прочитати-адресу--прямий-скрипт"></a>
#### 1. Прочитати адресу — прямий скрипт

**Параметри та порядок виконання:**

- Повертається поточне глобальне налаштування IP.

```csharp
var address = UO.GameServerIPString();
UO.Print(address);
```

<a name="entry-api-uo-gameserveripstring-2-перевірити-порожню-адресу--функція-сценарію"></a>
#### 2. Перевірити порожню адресу — функція сценарію

**Параметри та порядок виконання:**

- Порожнє значення означає відсутність налаштування, а не виміряну мережну відмову.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var address = UO.GameServerIPString();
    if (Truth(Len(address) == 0))
    {
        UO.Print("no configured address");
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gameserveripstring-3-зберегти-знімок--клас-сценарію"></a>
#### 3. Зберегти знімок – клас сценарію

**Параметри та порядок виконання:**

- Змінна зберігає рядок, отриманий першим дзвінком.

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
        var address = UO.GameServerIPString();
        await Delay(100);
        UO.Print(address);
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gameserveripstring-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-gameserveripstring-uogameserveripstring--uogameserveripstring"></a>
#### `UO.GameServerIPString()` — `UO.GameServerIPString()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-B#helper-b50592c00ec700c3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerAddress`](Runtime-Helpers-0#helper-0b4808ae21b970c2): `bridge.GameServerAddress`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "gameserveripstring": return new InjectionValue(bridge.GameServerAddress);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getarstatus"></a>

[Українська](UO-Commands-10#entry-api-uo-getarstatus) · [Русский](RU-UO-Commands-10#entry-api-uo-getarstatus) · [English](EN-UO-Commands-08#entry-api-uo-getarstatus) · [Deutsch](DE-UO-Commands-08#entry-api-uo-getarstatus) · [Français](FR-UO-Commands-09#entry-api-uo-getarstatus) · [Italiano](IT-UO-Commands-08#entry-api-uo-getarstatus) · [Español](ES-UO-Commands-08#entry-api-uo-getarstatus) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getarstatus) · [日本語](JA-UO-Commands-09#entry-api-uo-getarstatus) · [한국어](KO-UO-Commands-09#entry-api-uo-getarstatus)

<a name="entry-api-uo-getarstatus-uogetarstatus"></a>
## UO.GetARStatus

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getarstatus-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetARStatus();
```

Читає прапор автоматичного перепідключення поточної сесії менеджера або глобального клієнта.

<a name="entry-api-uo-getarstatus-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getarstatus-повернене-значення"></a>
### Повернене значення

int 1 — увімкнено автоматичне перепідключення; 0 — вимкнено.

<a name="entry-api-uo-getarstatus-поведінка"></a>
### Поведінка

- SessionControl.AutoReconnect має пріоритет. За відсутності SessionControl використовується Settings.GlobalSettings.Reconnect. Це налаштування, а не стан поточного з'єднання чи кількість спроб.

<a name="entry-api-uo-getarstatus-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getarstatus-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetARStatus();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getarstatus-1-прочитати-налаштування--прямий-скрипт"></a>
#### 1. Прочитати налаштування — прямий скрипт

**Параметри та порядок виконання:**

- Читання не здійснює підключення.

```csharp
var enabled = UO.GetARStatus();
UO.Print(Convert.ToString(enabled));
```

<a name="entry-api-uo-getarstatus-2-порівняти-зі-зєднанням--функція-сценарію"></a>
#### 2. Порівняти зі з'єднанням — функція сценарію

**Параметри та порядок виконання:**

- Налаштування AR та фактичне з'єднання — два окремі значення.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var enabled = UO.GetARStatus();
    var online = UO.Connected();
    UO.Print(Convert.ToString(enabled) + " " + Convert.ToString(online));
    return null;
}
```

<a name="entry-api-uo-getarstatus-3-підключення-вручну-при-вимкненому-ar--клас-сценарію"></a>
#### 3. Підключення вручну при вимкненому AR — клас сценарію

**Параметри та порядок виконання:**

- Connect вручну допускається при вимкненому автоматичному reconnect.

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
        if (Truth(UO.GetARStatus() == 0) && !(Truth(UO.Connected())))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getarstatus-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getarstatus-uogetarstatus--uogetarstatus"></a>
#### `UO.GetARStatus()` — `UO.GetARStatus()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-7#helper-75e69258751b6f16).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoReconnect`](Runtime-Helpers-9#helper-9f6ecc1ff0f77a59): `bridge.GetAutoReconnect()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getarstatus": return new InjectionValue(bridge.GetAutoReconnect());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getabilityid"></a>

[Українська](UO-Commands-10#entry-api-uo-getabilityid) · [Русский](RU-UO-Commands-10#entry-api-uo-getabilityid) · [English](EN-UO-Commands-08#entry-api-uo-getabilityid) · [Deutsch](DE-UO-Commands-08#entry-api-uo-getabilityid) · [Français](FR-UO-Commands-09#entry-api-uo-getabilityid) · [Italiano](IT-UO-Commands-08#entry-api-uo-getabilityid) · [Español](ES-UO-Commands-08#entry-api-uo-getabilityid) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getabilityid) · [日本語](JA-UO-Commands-09#entry-api-uo-getabilityid) · [한국어](KO-UO-Commands-09#entry-api-uo-getabilityid)

<a name="entry-api-uo-getabilityid-uogetabilityid"></a>
## UO.GetAbilityID

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getabilityid-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetAbilityID(object? abilityName);
```

Дозволяє ім'я здатності зброї або числовий рядок у ID каталогу клієнта.

<a name="entry-api-uo-getabilityid-параметри"></a>
### Параметри

- `abilityName` — string: ім'я AbilityData, ім'я enum Ability або десятковий ID. Прогалини/пунктуація видаляються при порівнянні імен, регістр не враховується.

<a name="entry-api-uo-getabilityid-повернене-значення"></a>
### Повернене значення

int 1..AbilityData.Abilities.Length - відома здатність; 0 — невідоме ім'я, порожній нормалізований рядок або числовий ID поза каталогом.

<a name="entry-api-uo-getabilityid-поведінка"></a>
### Поведінка

- ResolveClassicUOAbilityId спочатку розбирає десятковий int, потім порівнює нормалізовані імена каталогу та enum. Команда не активує здатність та не перевіряє відповідність поточній зброї.

<a name="entry-api-uo-getabilityid-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getabilityid-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetAbilityID("Armor Ignore");
UO.Print("GetAbilityID: " + Convert.ToString(result));
```

<a name="entry-api-uo-getabilityid-1-дозволити-імя--прямий-скрипт"></a>
#### 1. Дозволити ім'я – прямий скрипт

**Параметри та порядок виконання:**

- Число позначає ID каталогу, а не застосування можливості.

```csharp
var id = UO.GetAbilityID("Armor Ignore");
UO.Print(Convert.ToString(id));
```

<a name="entry-api-uo-getabilityid-2-числовий-рядок--функція-сценарію"></a>
#### 2. Числовий рядок – функція сценарію

**Параметри та порядок виконання:**

- Рядок 1 проходить числовий шлях резолвера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetAbilityID("1");
    UO.Print(Convert.ToString(id));
    return null;
}
```

<a name="entry-api-uo-getabilityid-3-невідоме-імя--клас-сценарію"></a>
#### 3. Невідоме ім'я – клас сценарію

**Параметри та порядок виконання:**

- Відсутнє ім'я повертає 0.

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
        var id = UO.GetAbilityID("unknown-example-ability");
        UO.Print(Convert.ToString(id));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getabilityid-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getabilityid-uogetabilityidabilityname--uogetabilityidstring"></a>
#### `UO.GetAbilityID(abilityName)` — `UO.GetAbilityID(String)`

**Параметри:** `abilityName` (String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetAbilityID`](Runtime-Helpers-0#helper-0e5061fdd3cabbf7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveAbility`](Runtime-Helpers-3#helper-3d375a1f8be97ca8): `bridge.ResolveAbility(abilityName)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetAbilityID(string abilityName) => bridge.ResolveAbility(abilityName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getabilityname"></a>

[Українська](UO-Commands-10#entry-api-uo-getabilityname) · [Русский](RU-UO-Commands-10#entry-api-uo-getabilityname) · [English](EN-UO-Commands-08#entry-api-uo-getabilityname) · [Deutsch](DE-UO-Commands-08#entry-api-uo-getabilityname) · [Français](FR-UO-Commands-09#entry-api-uo-getabilityname) · [Italiano](IT-UO-Commands-08#entry-api-uo-getabilityname) · [Español](ES-UO-Commands-08#entry-api-uo-getabilityname) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getabilityname) · [日本語](JA-UO-Commands-09#entry-api-uo-getabilityname) · [한국어](KO-UO-Commands-09#entry-api-uo-getabilityname)

<a name="entry-api-uo-getabilityname-uogetabilityname"></a>
## UO.GetAbilityName

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getabilityname-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.GetAbilityName(object? abilityId);
```

Повертає ім'я здатності зброї за її ID каталогу.

<a name="entry-api-uo-getabilityname-параметри"></a>
### Параметри

- `abilityId` — int: індексація ID починається з 1; bridge читає AbilityData.Abilities[abilityId-1].

<a name="entry-api-uo-getabilityname-повернене-значення"></a>
### Повернене значення

string імені каталогу. Для ID менше 1 або більше довжини каталогу повертається порожній рядок.

<a name="entry-api-uo-getabilityname-поведінка"></a>
### Поведінка

- Читання локальне та не активує здатність. ID каталогу не означає, що здатність присутня у поточної зброї.

<a name="entry-api-uo-getabilityname-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getabilityname-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetAbilityName(1);
UO.Print("GetAbilityName: " + Convert.ToString(result));
```

<a name="entry-api-uo-getabilityname-1-перше-імя--прямий-скрипт"></a>
#### 1. Перше ім'я – прямий скрипт

**Параметри та порядок виконання:**

- ID 1 відповідає першому елементу каталогу.

```csharp
var name = UO.GetAbilityName(1);
UO.Print(name);
```

<a name="entry-api-uo-getabilityname-2-зворотний-дозвіл--функція-сценарію"></a>
#### 2. Зворотний дозвіл – функція сценарію

**Параметри та порядок виконання:**

- Ім'я повертається по ID, знайденому резолвером.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetAbilityID("Armor Ignore");
    if (Truth(id > 0))
    {
        UO.Print(UO.GetAbilityName(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getabilityname-3-невірний-id---клас-сценарію"></a>
#### 3. Невірний ID - клас сценарію

**Параметри та порядок виконання:**

- ID 0 повертає рядок довжини 0.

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
        var name = UO.GetAbilityName(0);
        UO.Print(Convert.ToString(Len(name)));
        return null;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getabilityname-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getabilityname-uogetabilitynameabilityid--uogetabilitynameinteger"></a>
#### `UO.GetAbilityName(abilityId)` — `UO.GetAbilityName(Integer)`

**Параметри:** `abilityId` (Integer)

**Результат:** `string` / `String`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetAbilityName`](Runtime-Helpers-9#helper-9002e05dbd940310).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAbilityName`](Runtime-Helpers-B#helper-b4d930f8bd468b22): `bridge.GetAbilityName(abilityId)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetAbilityName(int abilityId) => bridge.GetAbilityName(abilityId);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getactiveability"></a>

[Українська](UO-Commands-10#entry-api-uo-getactiveability) · [Русский](RU-UO-Commands-10#entry-api-uo-getactiveability) · [English](EN-UO-Commands-08#entry-api-uo-getactiveability) · [Deutsch](DE-UO-Commands-08#entry-api-uo-getactiveability) · [Français](FR-UO-Commands-09#entry-api-uo-getactiveability) · [Italiano](IT-UO-Commands-08#entry-api-uo-getactiveability) · [Español](ES-UO-Commands-08#entry-api-uo-getactiveability) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getactiveability) · [日本語](JA-UO-Commands-09#entry-api-uo-getactiveability) · [한국어](KO-UO-Commands-09#entry-api-uo-getactiveability)

<a name="entry-api-uo-getactiveability-uogetactiveability"></a>
## UO.GetActiveAbility

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getactiveability-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetActiveAbility();
```

Читає ім'я активованої бойової здатності свого персонажа.

<a name="entry-api-uo-getactiveability-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getactiveability-повернене-значення"></a>
### Повернене значення

string - англійське ім'я активованої здібності, наприклад Armor Ignore. Рядок "0", якщо жодна здатність не активована або персонаж відсутня. Це не int 0, не ID здібності та не підтвердження успішного удару.

<a name="entry-api-uo-getactiveability-поведінка"></a>
### Поведінка

- Читаються прапори PrimaryAbility/SecondaryAbility поточного персонажа. Якщо обидва активні, вибирається первинна здатність. Прапор активності виключається із номера перед пошуком імені.
- Дані читаються локально; сам getter не активує здатність і не витрачає ману. Після атаки сервер може зняти активацію.

<a name="entry-api-uo-getactiveability-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getactiveability-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetActiveAbility();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getactiveability-1-показати-активну-здатність--прямий-скрипт"></a>
#### 1. Показати активну здатність – прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає; читається символ поточного клієнта.
- За відсутності активації друкується рядок 0.

```csharp
var name = UO.GetActiveAbility();
UO.Print(name);
```

<a name="entry-api-uo-getactiveability-2-активувати-первинну-здатність-лише-за-відсутності-активної--функція-сценарію"></a>
#### 2. Активувати первинну здатність лише за відсутності активної – функція сценарію

**Параметри та порядок виконання:**

- Порівняння виконується з рядком 0. UsePrimaryAbility викликається окремо.
- Це запит активації, а чи не доказ успішного удару. Доступність залежить від зброї та правил сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetActiveAbility() == "0"))
    {
        UO.UsePrimaryAbility();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getactiveability-3-перетворити-імя-на-id-здібності--клас-сценарію"></a>
#### 3. Перетворити ім'я на ID здібності — клас сценарію

**Параметри та порядок виконання:**

- GetAbilityID отримує ім'я, повернене getter.
- ID здібності не є serial зброї чи персонажа. Спочатку виключається відсутність активної спроможності.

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
        var name = UO.GetActiveAbility();
        if (Truth(name != "0"))
        {
            var id = UO.GetAbilityID(name);
            UO.Print("Ability ID: " + Convert.ToString(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getactiveability-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getactiveability-uogetactiveability--uogetactiveability"></a>
#### `UO.GetActiveAbility()` — `UO.GetActiveAbility()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-6#helper-6813cf6c5db7e5e1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetActiveAbility`](Runtime-Helpers-5#helper-5f723db2a74adbab): `bridge.GetActiveAbility()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getactiveability": return new InjectionValue(bridge.GetActiveAbility());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getalive"></a>

[Українська](UO-Commands-10#entry-api-uo-getalive) · [Русский](RU-UO-Commands-10#entry-api-uo-getalive) · [English](EN-UO-Commands-08#entry-api-uo-getalive) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getalive) · [Français](FR-UO-Commands-09#entry-api-uo-getalive) · [Italiano](IT-UO-Commands-08#entry-api-uo-getalive) · [Español](ES-UO-Commands-09#entry-api-uo-getalive) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getalive) · [日本語](JA-UO-Commands-09#entry-api-uo-getalive) · [한국어](KO-UO-Commands-09#entry-api-uo-getalive)

<a name="entry-api-uo-getalive-uogetalive"></a>
## UO.GetAlive

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getalive-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetAlive();
int UO.GetAlive(object? value);
```

Перевіряє наявність об'єкта без ознак смерті.

<a name="entry-api-uo-getalive-параметри"></a>
### Параметри

- `value` — Необов'язковий об'єкт у показаних формах: serial числом/hex-рядком, self, lasttarget або зареєстроване ім'я AddObject. Це не type. Без аргументу читається self. Невідомий текст у деяких формах викликає помилку перетворення; перевіряйте ім'я перед викликом.

<a name="entry-api-uo-getalive-повернене-значення"></a>
### Повернене значення

Числовий прапор int: 1 (умова виконана), 0 (умова не виконано). Це числовий прапор: в C# перевіряйте result != 0 або result == 0. Пряме порівняння int з true/false та if (result) неприпустимо. 1 — позитивний serial існує і не помічений мертвим. Відомий предмет теж дає 1: це не фільтр mobile. Мертвий/відсутній об'єкт дає 0.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-getalive-поведінка"></a>
### Поведінка

- Читає локальну модель: не відкриває target, не вимагає status, не змінює прапор і не відправляє пакет. Знищений об'єкт вважається відсутнім ще до видалення запису зі словника.
- Результат – окреме читання. Світ може змінитися між Exists та наступним викликом; Кілька запитів не утворюють атомарний знімок.

<a name="entry-api-uo-getalive-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getalive-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetAlive();
UO.Print("GetAlive: " + Convert.ToString(result));
```

<a name="entry-api-uo-getalive-1-перевірити-власний-стан--прямий-скрипт"></a>
#### 1. Перевірити власний стан – прямий скрипт

**Параметри та порядок виконання:**

- Порожні дужки читають self. active зберігає результат один раз; true і false задають дві гілки. Print лише виводить приклад повідомлення.

```csharp
var active = UO.GetAlive();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getalive-2-вибраний-обєкт-та-повна-функція-readstate--функція-сценарію"></a>
#### 2. Вибраний об'єкт та повна функція ReadState — функція сценарію

**Параметри та порядок виконання:**

- lasttarget — вибраний раніше об'єкт. Exists перевіряє його наявність. obj - єдиний параметр ReadState; функція повертає результат команди без зміни. Її визначення входить у код, що копіюється.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.GetAlive(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getalive-3-помітити-зміну-за-півсекунди---клас-сценарію"></a>
#### 3. Помітити зміну за півсекунди - клас сценарію

**Параметри та порядок виконання:**

- Два виклики без аргументів читають self, UO.Wait(500) задає 500 мілісекунд. Порівнюються два знімки; проміжні переходи можуть бути пропущені. Нескінченного очікування немає.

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
        var before = UO.GetAlive();
        await Delay(500);
        var after = UO.GetAlive();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getalive-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getalive-uogetalive--uogetalive"></a>
#### `UO.GetAlive()` — `UO.GetAlive()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetAlive]`](Runtime-Helpers-F#helper-f89966cadf85464b).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](Runtime-Helpers-8#helper-8da1f65e2c8e3fd4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-getalive-uogetalivevalue--uogetaliveany"></a>
#### `UO.GetAlive(value)` — `UO.GetAlive(Any)`

**Параметри:** `value` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetAlive]`](Runtime-Helpers-F#helper-f89966cadf85464b).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](Runtime-Helpers-5#helper-5c52139ed5d02e16).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getaltname"></a>

[Українська](UO-Commands-10#entry-api-uo-getaltname) · [Русский](RU-UO-Commands-10#entry-api-uo-getaltname) · [English](EN-UO-Commands-08#entry-api-uo-getaltname) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getaltname) · [Français](FR-UO-Commands-09#entry-api-uo-getaltname) · [Italiano](IT-UO-Commands-09#entry-api-uo-getaltname) · [Español](ES-UO-Commands-09#entry-api-uo-getaltname) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getaltname) · [日本語](JA-UO-Commands-09#entry-api-uo-getaltname) · [한국어](KO-UO-Commands-09#entry-api-uo-getaltname)

<a name="entry-api-uo-getaltname-uogetaltname"></a>
## UO.GetAltName

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getaltname-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetAltName(object? objID);
```

Читає відомий клієнту титул персонажа: наприклад, професію чи підпис після імені.

<a name="entry-api-uo-getaltname-параметри"></a>
### Параметри

- `objID` — Обов'язковий serial/ID об'єкта, не type і не cliloc. Допускається int, десятковий/hex-рядок, self, backpack, lasttarget, finditem або ім'я AddObject. 0 означає відсутність об'єкта.

<a name="entry-api-uo-getaltname-повернене-значення"></a>
### Повернене значення

string – текст поля Title у Mobile. Порожній рядок, якщо титул невідомий, об'єкт не є персонажем або ID відсутній. Це не serial, не повне ім'я та не масив властивостей. GetAltName використовує те саме поле, що GetTitle.

<a name="entry-api-uo-getaltname-поведінка"></a>
### Поведінка

- Сам виклик читає локальні дані, не чекає на сервер і не відправляє одиночний клік. Для запиту імені/титулу використовуйте ClickOnObject окремо; відповідь приходить асинхронно.
- Порожній рядок допустимий і у існуючого персонажа. Перевірка Exists відповідає на інше питання – чи завантажено об'єкт.
- У цій реалізації альтернативне ім'я зіставлено полю Title персонажа.

<a name="entry-api-uo-getaltname-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getaltname-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetAltName("self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getaltname-1-титул-свого-персонажа---прямий-скрипт"></a>
#### 1. Титул свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- ObjID = self - персонаж поточного клієнта.
- title містить лише титул; порожнє поле не означає помилку скрипта.

```csharp
var title = UO.GetAltName("self");
UO.Print(title);
```

<a name="entry-api-uo-getaltname-2-перевірити-вибраного-персонажа--функція-сценарію"></a>
#### 2. Перевірити вибраного персонажа – функція сценарію

**Параметри та порядок виконання:**

- ObjID = id - serial останньої мети. GetName та титул читаються окремо.
- Ціль-предмет не має поля Title і дасть порожній рядок.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-getaltname-3-запросити-імя-перед-читанням--клас-сценарію"></a>
#### 3. Запросити ім'я перед читанням – клас сценарію

**Параметри та порядок виконання:**

- 350 - приклад паузи в мілісекундах після одиночного кліка; це не параметр getter.
- Сервер може відповісти пізніше або не передати титул. Зберігайте обробку порожнього рядка.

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
            UO.Print(UO.GetAltName(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getaltname-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getaltname-uogetaltnameobjid--uogetaltnameany"></a>
#### `UO.GetAltName(objID)` — `UO.GetAltName(Any)`

**Параметри:** `objID` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#helper-05c7e88d15fedf6b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAltName`](Runtime-Helpers-2#helper-2fc6d2aa3b88d988): `bridge.GetAltName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getaltname": return new InjectionValue(bridge.GetAltName(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getarmor"></a>

[Українська](UO-Commands-10#entry-api-uo-getarmor) · [Русский](RU-UO-Commands-10#entry-api-uo-getarmor) · [English](EN-UO-Commands-08#entry-api-uo-getarmor) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getarmor) · [Français](FR-UO-Commands-09#entry-api-uo-getarmor) · [Italiano](IT-UO-Commands-09#entry-api-uo-getarmor) · [Español](ES-UO-Commands-09#entry-api-uo-getarmor) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getarmor) · [日本語](JA-UO-Commands-09#entry-api-uo-getarmor) · [한국어](KO-UO-Commands-09#entry-api-uo-getarmor)

<a name="entry-api-uo-getarmor-uogetarmor"></a>
## UO.GetArmor

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getarmor-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetArmor();
```

Читає поле опору поточного персонажа: фізична броня/опір.

<a name="entry-api-uo-getarmor-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getarmor-повернене-значення"></a>
### Повернене значення

int - знакове значення статусу, -32768..32767 у моделі клієнта. Негативне значення зберігається. 0 буває реальним опором, відсутністю даних чи відсутнім/знищеним Player; GetResist також дає 0 для невідомого селектора Це не bool, ID, навички або межі опору. 1 означає один пункт, а чи не успішне виконання.

<a name="entry-api-uo-getarmor-поведінка"></a>
### Поведінка

- Команда не сприймає аргументів. Використовуйте точні сигнатури вище.
- Читання в ігровому потоці бере Player. PhysicalResistance, якщо поточний Player існує і не знищений; інакше 0. Екіпірування не перебирається, бонуси не перераховуються, статус не запитується, очікування поновлення немає. Присутня примара не дорівнює знищеному Player.
- PhysicalResistance - серверне поле броні/статусу: класичний сервер може передавати рейтинг броні, а правила з опорами - фізичний опір. API не переводить одне в інше і не обчислює відсоток зниження шкоди. Armor та фізичні псевдоніми читають одне поле.
- CharacterStatus перевіряє обов'язкове тіло до зміни імені, здоров'я та власних характеристик, потім переводить кожне слово опору у знаковий Int16. Обрізане обов'язкове тіло не змінює попередні дані. Необов'язковий хвіст type 6 зберігає колишні правила; команди опорів не читають із нього максимальні межі.
- Кожен дзвінок читає локальні дані заново. Змінна зберігає знімок; окремі читання можуть отримати різні оновлення сервера. Ненульовий результат не перевіряє підключення. Нуль може бути значенням чи відсутністю даних.
- Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди. C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getarmor-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getarmor-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetArmor();
UO.Print("GetArmor: " + Convert.ToString(result));
```

<a name="entry-api-uo-getarmor-1-вивести-збережене-значення---прямий-скрипт"></a>
#### 1. Вивести збережене значення - прямий скрипт

**Параметри та порядок виконання:**

- value зберігає результат одного дзвінка. Convert.ToString форматує число для журналу. Аргументів нема: читається свій персонаж.

```csharp
var value = UO.GetArmor();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-getarmor-2-порівняти-два-знімки--функція-сценарію"></a>
#### 2. Порівняти два знімки – функція сценарію

**Параметри та порядок виконання:**

- Між before та after стоїть UO.Wait(500) мілісекунд; Відмінність може бути негативною. Проміжні оновлення можуть бути пропущені. Пауза відноситься, наприклад, не до затримки API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetArmor();
    await Delay(500);
    var after = UO.GetArmor();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getarmor-3-повна-функція-перевірки-мінімального-опору--клас-сценарію"></a>
#### 3. Повна функція перевірки мінімального опору – клас сценарію

**Параметри та порядок виконання:**

- minimum = 50 - приклад вимоги, не межа клієнта. ResistanceAtLeast відкидає відсутній Player, читає одне значення і повертає bool: true або false за умовою value >= minimum. Сам опір не bool. Функцію повністю оголошено нижче.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetArmor();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getarmor-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getarmor-uogetarmor--uogetarmor"></a>
#### `UO.GetArmor()` — `UO.GetArmor()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetArmor]`](Runtime-Helpers-C#helper-c5e273cf908a5395).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getarraylength"></a>

[Українська](UO-Commands-10#entry-api-uo-getarraylength) · [Русский](RU-UO-Commands-10#entry-api-uo-getarraylength) · [English](EN-UO-Commands-08#entry-api-uo-getarraylength) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getarraylength) · [Français](FR-UO-Commands-09#entry-api-uo-getarraylength) · [Italiano](IT-UO-Commands-09#entry-api-uo-getarraylength) · [Español](ES-UO-Commands-09#entry-api-uo-getarraylength) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getarraylength) · [日本語](JA-UO-Commands-09#entry-api-uo-getarraylength) · [한국어](KO-UO-Commands-09#entry-api-uo-getarraylength)

<a name="entry-api-uo-getarraylength-uogetarraylength"></a>
## UO.GetArrayLength

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getarraylength-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetArrayLength(object? arg);
```

Вважає безпосередні осередки масиву для обмеженого перебору та безпечного читання індексу.

<a name="entry-api-uo-getarraylength-параметри"></a>
### Параметри

<a name="entry-api-uo-getarraylength-повернене-значення"></a>
### Повернене значення

int >= 0. Порожній Array та значення іншого виду дають 0: тільки за результатом не можна перевірити тип. Це кількість, а не bool і останній індекс.

<a name="entry-api-uo-getarraylength-поведінка"></a>
### Поведінка

- Локальна перевірка: не надсилає запит серверу, не переміщує предмети та не змінює масив. У прикладах подано навчальні дані, а не живий інвентар.
- Перевіряє вигляд значення та читає Array.Length без обходу та підсумовування. оголошення змінної values(2) створює три осередки, індекси 0..2, включаючи незаповнені.
- Вкладені елементи рекурсивно не рахуються. Для рядка є Len, для List/Dictionary - їх Count. UO.GetArrayLength - сумісне ім'я тієї ж локальної перевірки.

<a name="entry-api-uo-getarraylength-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getarraylength-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetArrayLength(new[] { 10, 20, 30 });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getarraylength-1-скласти-кількості-з-обмеженого-списку--прямий-скрипт"></a>
#### 1. Скласти кількості з обмеженого списку – прямий скрипт

**Параметри та порядок виконання:**

- оголошення змінної amounts(2) створює три записи. Цикл обходить індекси 0..2 і повертає 150. Кількості складає цикл, а не ArrayLength.
- Локальна перевірка: не надсилає запит серверу, не переміщує предмети та не змінює масив. У прикладах подано навчальні дані, а не живий інвентар.

```csharp
dynamic[] amounts = new dynamic[checked((int)(2) + 1)];
amounts[0] = 50;
amounts[1] = 75;
amounts[2] = 25;
var total = 0;
for (int index = (int)(0); index <= UO.GetArrayLength(amounts) - 1; index += (int)(1))
{
    total += amounts[index];
}
return total;
```

<a name="entry-api-uo-getarraylength-2-окремо-порахувати-точки-та-поля-координат--функція-сценарію"></a>
#### 2. Окремо порахувати точки та поля координат – функція сценарію.

**Параметри та порядок виконання:**

- У route дві точки Array, у кожній по три осередки координат. Результат 2|3, а не шість. Персонаж не рухається.
- Локальна перевірка: не надсилає запит серверу, не переміщує предмети та не змінює масив. У прикладах подано навчальні дані, а не живий інвентар.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] first = new dynamic[checked((int)(2) + 1)];
    first[0] = 100;
    first[1] = 200;
    first[2] = 0;
    dynamic[] second = new dynamic[checked((int)(2) + 1)];
    second[0] = 101;
    second[1] = 200;
    second[2] = 0;
    dynamic[] route = new dynamic[checked((int)(1) + 1)];
    route[0] = first;
    route[1] = second;
    return Convert.ToString(UO.GetArrayLength(route)) + "|" + Convert.ToString(UO.GetArrayLength(route[0]));
    return null;
}
```

<a name="entry-api-uo-getarraylength-3-перевірити-перший-індекс---клас-сценарію"></a>
#### 3. Перевірити перший індекс - клас сценарію

**Параметри та порядок виконання:**

- Рядок дає 0; Main повертає no route до звернення до індексу. Перевірка підходить для порожнього Array, але не розрізняє ці випадки.
- Локальна перевірка: не надсилає запит серверу, не переміщує предмети та не змінює масив. У прикладах подано навчальні дані, а не живий інвентар.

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
        var route = "not an array";
        if (Truth(UO.GetArrayLength(route) == 0))
        {
            return "no route";
        }

        return route[0];
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getarraylength-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getarraylength-uogetarraylengtharg--uogetarraylengthany"></a>
#### `UO.GetArrayLength(arg)` — `UO.GetArrayLength(Any)`

**Параметри:** `arg` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InternalSubrutines.GetArrayLength`](Runtime-Helpers-E#helper-ee0f76bf3ef1645f).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public static InjectionValue GetArrayLength(InjectionValue arg) => arg.Kind==InjectionValueKind.Array?new InjectionValue(arg.Array.Length):InjectionValue.Zero;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getautobuydelay"></a>

<a name="entry-api-uo-getautobuydelay-uo-getautobuydelay"></a>
<a name="entry-api-uo-getautobuydelay-uogetautobuydelay"></a>
## UO.GetAutoBuyDelay

[Код точки входу](Runtime-Entry-Points#entry-uo-getautobuydelay)

[Українська](UO-Topic-shops-vendors#uo-getautobuydelay) · [English](EN-UO-Topic-shops-vendors#uo-getautobuydelay) · [Русский](RU-UO-Topic-shops-vendors#uo-getautobuydelay) · [Deutsch](DE-UO-Topic-shops-vendors#uo-getautobuydelay) · [Français](FR-UO-Topic-shops-vendors#uo-getautobuydelay) · [Italiano](IT-UO-Topic-shops-vendors#uo-getautobuydelay) · [Español](ES-UO-Topic-shops-vendors#uo-getautobuydelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-getautobuydelay) · [日本語](JA-UO-Topic-shops-vendors#uo-getautobuydelay) · [한국어](KO-UO-Topic-shops-vendors#uo-getautobuydelay)

<a name="entry-api-uo-getautobuydelay-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetAutoBuyDelay();
```

<a name="entry-api-uo-getautobuydelay-призначення"></a>
### Призначення

затримка автоматичної купівлі.

<a name="entry-api-uo-getautobuydelay-параметри"></a>
### Параметри

Немає параметрів.

<a name="entry-api-uo-getautobuydelay-повернене-значення"></a>
### Повернене значення

`dynamic` → CLR `int`.

Початкове значення: `3`.

<a name="entry-api-uo-getautobuydelay-область-дії"></a>
### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="entry-api-uo-getautobuydelay-реальна-поведінка"></a>
### Реальна поведінка

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

Контролер обробляє фактичну пропозицію продавця, отриману від сервера, обмежує кількість і ціну та надсилає запит купівлі/продажу. Getter не відкриває торгівлю. Затримка планується після запиту, не є Wait і не змінює вже запланований час. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

<a name="entry-api-uo-getautobuydelay-самостійні-приклади"></a>
### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
int delay = Convert.ToInt32(UO.GetAutoBuyDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoBuyDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoBuyDelay());
UO.SetAutoBuyDelay(0);
UO.Print("No extra delay: " + UO.GetAutoBuyDelay());
```

<a name="entry-api-uo-getautobuydelay-через-чат"></a>
### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,GetAutoBuyDelay
```


<a name="entry-api-uo-getautoselldelay"></a>

<a name="entry-api-uo-getautoselldelay-uo-getautoselldelay"></a>
<a name="entry-api-uo-getautoselldelay-uogetautoselldelay"></a>
## UO.GetAutoSellDelay

[Код точки входу](Runtime-Entry-Points#entry-uo-getautoselldelay)

[Українська](UO-Topic-shops-vendors#uo-getautoselldelay) · [English](EN-UO-Topic-shops-vendors#uo-getautoselldelay) · [Русский](RU-UO-Topic-shops-vendors#uo-getautoselldelay) · [Deutsch](DE-UO-Topic-shops-vendors#uo-getautoselldelay) · [Français](FR-UO-Topic-shops-vendors#uo-getautoselldelay) · [Italiano](IT-UO-Topic-shops-vendors#uo-getautoselldelay) · [Español](ES-UO-Topic-shops-vendors#uo-getautoselldelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-getautoselldelay) · [日本語](JA-UO-Topic-shops-vendors#uo-getautoselldelay) · [한국어](KO-UO-Topic-shops-vendors#uo-getautoselldelay)

<a name="entry-api-uo-getautoselldelay-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetAutoSellDelay();
```

<a name="entry-api-uo-getautoselldelay-призначення"></a>
### Призначення

затримка автоматичного продажу.

<a name="entry-api-uo-getautoselldelay-параметри"></a>
### Параметри

Немає параметрів.

<a name="entry-api-uo-getautoselldelay-повернене-значення"></a>
### Повернене значення

`dynamic` → CLR `int`.

Початкове значення: `3`.

<a name="entry-api-uo-getautoselldelay-область-дії"></a>
### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="entry-api-uo-getautoselldelay-реальна-поведінка"></a>
### Реальна поведінка

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

Контролер обробляє фактичну пропозицію продавця, отриману від сервера, обмежує кількість і ціну та надсилає запит купівлі/продажу. Getter не відкриває торгівлю. Затримка планується після запиту, не є Wait і не змінює вже запланований час. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

<a name="entry-api-uo-getautoselldelay-самостійні-приклади"></a>
### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
int delay = Convert.ToInt32(UO.GetAutoSellDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoSellDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoSellDelay());
UO.SetAutoSellDelay(0);
UO.Print("No extra delay: " + UO.GetAutoSellDelay());
```

<a name="entry-api-uo-getautoselldelay-через-чат"></a>
### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,GetAutoSellDelay
```


<a name="entry-api-uo-getbuffbarinfo"></a>

[Українська](UO-Commands-10#entry-api-uo-getbuffbarinfo) · [Русский](RU-UO-Commands-10#entry-api-uo-getbuffbarinfo) · [English](EN-UO-Commands-08#entry-api-uo-getbuffbarinfo) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getbuffbarinfo) · [Français](FR-UO-Commands-09#entry-api-uo-getbuffbarinfo) · [Italiano](IT-UO-Commands-09#entry-api-uo-getbuffbarinfo) · [Español](ES-UO-Commands-09#entry-api-uo-getbuffbarinfo) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getbuffbarinfo) · [日本語](JA-UO-Commands-09#entry-api-uo-getbuffbarinfo) · [한국어](KO-UO-Commands-09#entry-api-uo-getbuffbarinfo)

<a name="entry-api-uo-getbuffbarinfo-uogetbuffbarinfo"></a>
## UO.GetBuffBarInfo

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getbuffbarinfo-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetBuffBarInfo();
```

Повертає знімок buff icons поточного персонажа.

<a name="entry-api-uo-getbuffbarinfo-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getbuffbarinfo-повернене-значення"></a>
### Повернене значення

Array рядків формату type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 для Timer=uint.MaxValue; інакше max(0,Timer-Time.Ticks). Немає персонажа/іконок – порожній масив.

<a name="entry-api-uo-getbuffbarinfo-поведінка"></a>
### Поведінка

- Дані беруться з Player.BuffIcons.Values, без запиту на сервер. Значення remainingMilliseconds відноситься до клієнтського таймера і може бути застарілим; -1 означає необмежений таймер, а не помилку. Text може містити символи |, тому передбачається рівно чотири простих слова.

<a name="entry-api-uo-getbuffbarinfo-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getbuffbarinfo-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetBuffBarInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getbuffbarinfo-1-вивести-знімок-buff-bar--прямий-скрипт"></a>
#### 1. Вивести знімок buff bar — прямий скрипт

**Параметри та порядок виконання:**

- Кожен рядок містить type, graphic, залишок таймера та текст.

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getbuffbarinfo-2-число-відомих-buffs---функція-сценарію"></a>
#### 2. Число відомих buffs - функція сценарію

**Параметри та порядок виконання:**

- Розмір відбиває поточні клієнтські іконки.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var buffs = UO.GetBuffBarInfo();
    UO.Print(Convert.ToString(ArrayLength(buffs)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getbuffbarinfo-3-свіжий-знімок-після-паузи--клас-сценарію"></a>
#### 3. Свіжий знімок після паузи – клас сценарію

**Параметри та порядок виконання:**

- Новий дзвінок перечитує поточний набір; Старий масив залишається знімком.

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
        var before = UO.GetBuffBarInfo();
        await Delay(1000);
        var after = UO.GetBuffBarInfo();
        UO.Print(Convert.ToString(ArrayLength(before)) + " " + Convert.ToString(ArrayLength(after)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getbuffbarinfo-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getbuffbarinfo-uogetbuffbarinfo--uogetbuffbarinfo"></a>
#### `UO.GetBuffBarInfo()` — `UO.GetBuffBarInfo()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#helper-02a5ab52bd6b37e4).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetBuffBarInfo())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetBuffBarInfo`](Runtime-Helpers-3#helper-37c73cf1b3760623): `bridge.GetBuffBarInfo()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getbuffbarinfo": return StringArray(bridge.GetBuffBarInfo());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getcharslistforshard"></a>

[Українська](UO-Commands-10#entry-api-uo-getcharslistforshard) · [Русский](RU-UO-Commands-10#entry-api-uo-getcharslistforshard) · [English](EN-UO-Commands-08#entry-api-uo-getcharslistforshard) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getcharslistforshard) · [Français](FR-UO-Commands-09#entry-api-uo-getcharslistforshard) · [Italiano](IT-UO-Commands-09#entry-api-uo-getcharslistforshard) · [Español](ES-UO-Commands-09#entry-api-uo-getcharslistforshard) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getcharslistforshard) · [日本語](JA-UO-Commands-09#entry-api-uo-getcharslistforshard) · [한국어](KO-UO-Commands-09#entry-api-uo-getcharslistforshard)

<a name="entry-api-uo-getcharslistforshard-uogetcharslistforshard"></a>
## UO.GetCharsListForShard

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getcharslistforshard-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetCharsListForShard();
```

Повертає відомі клієнту імена персонажів поточного shard.

<a name="entry-api-uo-getcharslistforshard-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-getcharslistforshard-повернене-значення"></a>
### Повернене значення

Array рядків. Немає відомих імен та поточного персонажа – порожній масив.

<a name="entry-api-uo-getcharslistforshard-поведінка"></a>
### Поведінка

- У менеджерській сесії читається SessionControl. Characters. У standalone спочатку використовуються LastCharacterManager для account/server; якщо список порожній, читається LoginScene. Characters без порожніх імен; потім використовується поточний Player.Name як єдиний елемент.
- Це відомі локальні імена; команда не запитує повний список сервера і не гарантує свіжість кеша.

<a name="entry-api-uo-getcharslistforshard-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getcharslistforshard-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetCharsListForShard();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getcharslistforshard-1-вивести-імена---прямий-скрипт"></a>
#### 1. Вивести імена - прямий скрипт

**Параметри та порядок виконання:**

- Цикл працює із фактичним масивом відомих імен.

```csharp
var names = UO.GetCharsListForShard();
for (int i = (int)(0); i <= ArrayLength(names)-1; i += (int)(1))
{
    UO.Print(names[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getcharslistforshard-2-перше-відоме-імя--функція-сценарію"></a>
#### 2. Перше відоме ім'я – функція сценарію

**Параметри та порядок виконання:**

- Індекс 0 використовується лише для непустого масиву.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var names = UO.GetCharsListForShard();
    if (Truth(ArrayLength(names) > 0))
    {
        UO.Print(names[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getcharslistforshard-3-число-імен---клас-сценарію"></a>
#### 3. Число імен - клас сценарію

**Параметри та порядок виконання:**

- Розмір списку не повідомляє кількість слотів облікового запису на сервері.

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
        var names = UO.GetCharsListForShard();
        UO.Print(Convert.ToString(ArrayLength(names)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getcharslistforshard-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getcharslistforshard-uogetcharslistforshard--uogetcharslistforshard"></a>
#### `UO.GetCharsListForShard()` — `UO.GetCharsListForShard()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-5#helper-5f02184f796848f3).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetCharactersForCurrentShard())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetCharactersForCurrentShard`](Runtime-Helpers-B#helper-b37c85b903c71b6b): `bridge.GetCharactersForCurrentShard()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getcharslistforshard": return StringArray(bridge.GetCharactersForCurrentShard());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getcliloc"></a>

[Українська](UO-Commands-10#entry-api-uo-getcliloc) · [Русский](RU-UO-Commands-11#entry-api-uo-getcliloc) · [English](EN-UO-Commands-08#entry-api-uo-getcliloc) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getcliloc) · [Français](FR-UO-Commands-09#entry-api-uo-getcliloc) · [Italiano](IT-UO-Commands-09#entry-api-uo-getcliloc) · [Español](ES-UO-Commands-09#entry-api-uo-getcliloc) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getcliloc) · [日本語](JA-UO-Commands-09#entry-api-uo-getcliloc) · [한국어](KO-UO-Commands-09#entry-api-uo-getcliloc)

<a name="entry-api-uo-getcliloc-uogetcliloc"></a>
## UO.GetCliloc

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getcliloc-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetCliloc(object? objID);
```

Читає готовий текст властивостей об'єкта з OPL. GetTooltip та GetCliloc є синонімами.

<a name="entry-api-uo-getcliloc-параметри"></a>
### Параметри

- `objID` — Обов'язковий serial/ID об'єкта, не type і не cliloc. Допускається int, десятковий/hex-рядок, self, backpack, lasttarget, finditem або ім'я AddObject. 0 означає відсутність об'єкта.

<a name="entry-api-uo-getcliloc-повернене-значення"></a>
### Повернене значення

string - ім'я та текст властивостей, розділені перекладом рядка, або лише непуста частина. Порожній рядок при ObjID=0 або якщо властивості не отримані. Це готовий текст; числові ID cliloc та параметри повертає GetTooltipRec.

<a name="entry-api-uo-getcliloc-поведінка"></a>
### Поведінка

- Якщо запис вже є в OPL, його текст повертається відразу. За відсутності запису надсилається запит властивостей і очікується відповідь до 200 мс з перевіркою кожні 10 мс. Пауза означає гарантоване отримання відповіді.
- Потрібний доступний об'єкт та підтримка властивостей сервером. Порожній результат не є доказом відсутності об'єкта: використовуйте окремо Exists.
- Текст може містити розмітку сервера. Чи не розбирайте числові властивості по позиції рядка; для цього використовуйте GetTooltipRec.

<a name="entry-api-uo-getcliloc-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getcliloc-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetCliloc("backpack");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getcliloc-1-властивості-предмета-в-рюкзаку--прямий-скрипт"></a>
#### 1. Властивості предмета в рюкзаку – прямий скрипт

**Параметри та порядок виконання:**

- FindType: золото 0x0EED, будь-який hue=-1, прямий вміст backpack. ObjID=item - знайдений serial.
- Результат getter – текст, а не кількість золота. Для кількості використовуйте FindCount(item).

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetCliloc(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getcliloc-2-обробити-відсутність-відповіді--функція-сценарію"></a>
#### 2. Обробити відсутність відповіді – функція сценарію

**Параметри та порядок виконання:**

- ObjID=lasttarget має вказувати на потрібний об'єкт.
- Порожній рядок обробляється окремо; автоматично повторювати запит у нескінченному циклі не потрібно.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.GetCliloc("lasttarget");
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

<a name="entry-api-uo-getcliloc-3-зберегти-текст-до-наступної-дії--клас-сценарію"></a>
#### 3. Зберегти текст до наступної дії – клас сценарію

**Параметри та порядок виконання:**

- id та saved — окремі змінні: унікальний ID об'єкта та знімок його тексту.
- saved не зміниться автоматично, якщо властивості на сервері пізніше зміняться.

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
        var saved = UO.GetCliloc(id);
        UO.Print("Object: 0x" + Hex(id));
        UO.Print(saved);
        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getcliloc-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getcliloc-uogetclilocobjid--uogetclilocany"></a>
#### `UO.GetCliloc(objID)` — `UO.GetCliloc(Any)`

**Параметри:** `objID` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-C#helper-c73e33b424a5fa35).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip`](Runtime-Helpers-A#helper-a6274cedb9841759): `bridge.GetTooltip(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getcliloc":

                case "gettooltip":

                    return new InjectionValue(bridge.GetTooltip(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getclilocbyid"></a>

[Українська](UO-Commands-10#entry-api-uo-getclilocbyid) · [Русский](RU-UO-Commands-11#entry-api-uo-getclilocbyid) · [English](EN-UO-Commands-08#entry-api-uo-getclilocbyid) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getclilocbyid) · [Français](FR-UO-Commands-09#entry-api-uo-getclilocbyid) · [Italiano](IT-UO-Commands-09#entry-api-uo-getclilocbyid) · [Español](ES-UO-Commands-09#entry-api-uo-getclilocbyid) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getclilocbyid) · [日本語](JA-UO-Commands-09#entry-api-uo-getclilocbyid) · [한국어](KO-UO-Commands-09#entry-api-uo-getclilocbyid)

<a name="entry-api-uo-getclilocbyid-uogetclilocbyid"></a>
## UO.GetClilocByID

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-getclilocbyid-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetClilocByID(object? clilocID, object? @params);
```

Перекладає шаблон cliloc з ігрових файлів та підставляє передані параметри.

<a name="entry-api-uo-getclilocbyid-параметри"></a>
### Параметри

- `clilocID` - Обов'язковий int - ID локалізованого повідомлення, не serial об'єкта і не graphic. Наприклад, номер із row[0] результату GetTooltipRec.
- `params` — Обов'язковий Array<string> підстановок у порядку ~1_...~, ~2_...~. Допускається одне скалярне значення: воно перетворюється на масив із одного рядка. Для шаблону без параметрів можна передати порожній рядок. Елемент #число посилається на інший cliloc. Елементи перетворюються на рядки; краще передавати рядки явно.

<a name="entry-api-uo-getclilocbyid-повернене-значення"></a>
### Повернене значення

string — переведений шаблон із підстановками з Params. За відсутності завантажувача cliloc повертається порожній рядок. При невідомому ID завантажений ClilocLoader повертає діагностичний текст MegaCliloc: missing із цим номером та підставленими параметрами. Не повертає cliloc ID чи ознака успіху.

<a name="entry-api-uo-getclilocbyid-поведінка"></a>
### Поведінка

- Для властивостей об'єкта спочатку GetTooltipRec(ObjID): номер повідомлення та об'єкт — різні ID. Для готового тексту всіх властивостей використовуйте GetTooltip(ObjID).

<a name="entry-api-uo-getclilocbyid-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-getclilocbyid-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetClilocByID(1042971, "");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getclilocbyid-1-шаблон-без-символів-підстановки---прямий-скрипт"></a>
#### 1. Шаблон без символів підстановки - прямий скрипт

**Параметри та порядок виконання:**

- ClilocID=1042971 - приклад номера; замініть потрібним. Params — порожній рядок, який передається як єдине порожнє значення.
- Для шаблону без маркерів встановлення порожній параметр не змінює текст. Якщо шаблон чекає на дані, передайте масив як у наступному прикладі.

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```

<a name="entry-api-uo-getclilocbyid-2-передати-два-значення--функція-сценарію"></a>
#### 2. Передати два значення – функція сценарію

**Параметри та порядок виконання:**

- ClilocID=1042971 є прикладом шаблону. args[0] і args[1] займають позиції першого та другого параметрів.
- Індекс оголошення змінної [1] створює два елементи: від 0 до 1. Використовуйте ID шаблону, який очікує на відповідні параметри.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] args = new dynamic[checked((int)(1) + 1)];
    args[0] = "iron";
    args[1] = "ingot";
    UO.Print(UO.GetClilocByID(1042971, args));
    return null;
}
```

<a name="entry-api-uo-getclilocbyid-3-перекласти-першу-реальну-властивість--клас-сценарію"></a>
#### 3. Перекласти першу реальну властивість — клас сценарію

**Параметри та порядок виконання:**

- Перший аргумент - clilocID властивості; другий - його готовий масив Params.
- Перевіряється наявність хоча б одного запису. Усі параметри отримані від сервера і передаються разом з ID.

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
        if (Truth(ArrayLength(rows) > 0))
        {
            var row = rows[0];
            UO.Print(UO.GetClilocByID(row[0], row[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getclilocbyid-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-getclilocbyid-uogetclilocbyidclilocid-params--uogetclilocbyidanyany"></a>
#### `UO.GetClilocByID(clilocID, params)` — `UO.GetClilocByID(Any,Any)`

**Параметри:** `clilocID` (Any), `params` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-9#helper-95f80075846420fe).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetClilocById`](Runtime-Helpers-D#helper-d453afc01b0c4f48): `bridge.GetClilocById(Arg(0), StringArrayArg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::StringArrayArg`](Runtime-Helpers-F#helper-f89f9eff6553a20c): `StringArrayArg(1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getclilocbyid":

                    return new InjectionValue(bridge.GetClilocById(Arg(0), StringArrayArg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


