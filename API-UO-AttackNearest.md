[Українська](API-UO-AttackNearest) · [Русский](RU-API-UO-AttackNearest) · [English](EN-API-UO-AttackNearest) · [Deutsch](DE-API-UO-AttackNearest) · [Français](FR-API-UO-AttackNearest) · [Italiano](IT-API-UO-AttackNearest) · [Español](ES-API-UO-AttackNearest) · [繁體中文](ZH-TW-API-UO-AttackNearest) · [日本語](JA-API-UO-AttackNearest) · [한국어](KO-API-UO-AttackNearest)

# UO.AttackNearest

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.AttackNearest(object? arg0);
int UO.AttackNearest(object? arg0, object? arg1);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
```

Вибирає одну потрібну бойову мету і передає її обробникові атаки. Фільтри обмежують допустимі персонажі; користувальницький classMask задає екіпірування та пріоритет класів, nearest - вибір усередині класу.

## Параметри

- `notoriety` - Статус відношення до персонажа, отриманий від сервера: 0 - Невідомий, 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 - Invulnerable. Число означає один статус; "5|6або масив чисел - будь-який з перерахованих. Це не колір одягу і не клас. Негативне число (зазвичай -1), 0xFFFF, "any", порожній рядок або порожній масив окремо відключають цей фільтр. Некоректний рядок без допустимих чисел не знаходить нікого. Порядок статусів пріоритет не задає. Фільтр 5 вибирає Enemy, а не автоматично будь-якого NPC/монстра; реальні значення залежить від сервера.
- `distance` — Горизонтальний радіус у клітинах включно: 5 допускає відстань 0..5. Відстань — max(abs(dx),abs(dy)), тому сусідня діагональ теж 1. За замовчуванням або за негативного числа береться UO.FindDistance(), а не безлімітний пошук. 0 залишає ту ж клітину X/Y. Чи не довжина маршруту; перешкоди та поверхи цим параметром не перевіряються.
- `body` — Graphic тіла персонажа/NPC, не ID конкретного персонажа і не type одягненої броні. Число, hex-рядок, рядок 0x0190|0x0191" або масив чисел. 0x0190 (400) - чоловік-людина; 0x0191 (401) - жінка-людина. Маска поєднує обидва тіла. Список автоматично не включає інші раси, привидів або перетворення; таблиці стандартних графічних типів тіла. Негативне число (-1 за умовчанням), 0xFFFF, "any", порожній рядок або порожній масив окремо - будь-яке тіло. Невідомий текст без допустимого числа дає результат.
- `maxZ` — максимальна abs(Z цілі - Z власного персонажа) включно, в одиницях Z світу. Це не кількість поверхів і не клітинки X/Y. maxZ=4 за Z гравця 10 допускає Z цілі 6..14; 0 вимагає однакової висоти. За замовчуванням/за від’ємного числа використовується UO.FindVertical(). На сходах однакова Z може виключити потрібну ціль. Навіть мала різниця Z не доводить доступність поверху.
- `nearest` — true/1 за умовчанням вибирає найближчого відповідного персонажа; рівну відстань дозволяється меншим serial. false/0 зберігає перший відповідний об'єкт у порядку списку клієнта, не вибирає найдальшого. При classMask спочатку діє пріоритет класу, потім відстань усередині класу.
- `color` — Hue самого mobile: int або числове/hex-рядок. Негативне число (-1 за умовчанням) і 0xFFFF - будь-який hue; 0 - саме hue 0, а не будь-яке значення. Чи не колір смужки notoriety і не відтінок одягу. Колір одягненої речі цей параметр не перевіряє.
- `classMask` - Імена правил, заздалегідь визначених UO.SetClassMask в цьому ж скриптовому ході. Наприклад "DTMH|мисливець|запасний" - пріоритет зліва направо; також допускається масив рядків. Назви будь-які, регістр не важливий. Розділювачі рядка: |, кома або;. Будь-яке невідоме ім'я/порожній елемент у списку скасовує вибір повністю: результат 0, Атаки немає. Це не числова бітова маска: 7 не означає три класи. Пропущений аргумент, -1, "-1Magne/Tank/Archer не вбудовано: без реєстрації таких правил збігів не буде.
- `aliveOnly` — true/1 виключає mobiles з IsDead != 0; false/0 за умовчанням не додає цієї умови. Не порівняння HP з нулем, не пошук трупів-предметів і не гарантія, що ціль залишиться живою після виклику.
- `visibleOnly` — true/1 вимагає IsVisible=1 за поточним станом ClassicUO; false/0 за умовчанням не додає умову. Це видимість завантаженого об'єкта клієнту, а чи не перевірка стін/лінії огляду. Для геометричної перевірки є окрема UO.CheckLOS з координатами; сервер все одно може відхилити дію.

## Повернене значення

int — serial вибраного mobile, або 0, коли потрібної мети немає або classMask недійсний. Це не 1/0-прапор, не body/type, не відстань і не підтвердження удару. Перевіряйте enemy != 0; enemy == true неприпустимо в C#: int не порівнюється з bool. При ненульовому ID обробник ClassicUO ще може показати підтвердження атаки Innocent; сервер може відхилити дію.

## Поведінка

- Пошук локальний: тільки вже завантажені mobiles. Враховується Ignore; self виключений, крім явного includeSelf=true у командах, що його підтримують. Контейнери та предмети не є мобільними.
- Умови застосовуються разом (AND). Допустимі альтернативи всередині body/notoriety об'єднані через OR. Пошук не змінює FindItem, FindCount та GetFoundItems.
- У body/notoriety маска з допустимими числами використовує саме їх: "any|5" однаково обмежує значенням 5. Порожні/невірні елементи поруч із допустимими числами ігноруються. Для відсутності обмеження передайте окремо -1. Не переносіть це правило на classMask: невідоме ім'я класу відхиляє весь список.
- Команди не відкривають область світу, не біжать до мети та не перевіряють прохідність маршруту. Між вибором та обробкою сервером стан світу може змінитися.
- Передача true та 1 рівнозначна для прапорів, false та 0 також. Інші ненульові числа теж перетворюються на true, але 8/9 не є окремими режимами; використовуйте зрозумілі true/false.
- Ім'я — мітка користувача, а не серверна професія. Можна назвати правило DTMH, мою групу або будь-яким іншим словом. Двигун не визначає навички/клас на сервері на ім'я персонажа.
- Required один type або плоский масив означає хоча б одну річ зі списку. Масив груп означає: потрібна хоча б одна річ із КОЖНОЇ групи. Наприклад [шкіра, палиці] вимагає шкіру І палицю. Це набір альтернатив, а не вимога одягнути весь перерахований гардероб.
- Будь-яка одягнена річ з forbidden виключає персонажа з цього правила, навіть у виконаних required. Шкіра плюс заборонений chain не проходить правило шкіри. Інші правила продовжують перевірятись.
- Враховуються лише завантажені речі, одягнені на шарах 1..24 крім рюкзака 21. Вміст рюкзака/скрині, маунт 25, магазин 26..28 та банк 29 не вважаються одягом. Порівнюється graphic/type; serial, ім'я та hue речі тут не використовуються.
- Список без завантаженого відповідного екіпірування не збігається. Відсутність забороненої речі в локальних даних не доводить її відсутність на сервері, якщо сервер ще не надіслав екіпірування. Клієнт не вгадує приховані дані.
- Правила належать одному runtime скрипту, включаючи його функції та Include; не передаються іншим самостійним запускам та не зберігаються у профіль. При новому запуску визначте їх знову, наприклад, загальною процедурою налаштування. Повторний SetClassMask замінює правило з тим самим ім'ям тільки після повної перевірки нових даних.
- Масиви копіюються під час реєстрації. Зміна вихідного масиву не змінює правило: повторіть SetClassMask. Кілька правил, що збіглися, дозволяються порядком імен в classMask. Жодних стандартних таблиць одягу сервера немає.
- Підтримуються 1..9 позиційних аргументів. Пропускати можна хвіст; щоб задати classMask, потрібно передати перші шість аргументів. Використовуйте іменовані var, щоб бачити зміст кожної позиції.
- Вибирається одна ціль, атака відправляється один раз. Це не автоматичний цикл бою. Без classMask фільтр екіпірування та читання речей не виконуються.
- Спочатку загальні фільтри, потім пріоритет ліворуч, потім nearest. nearest=false все одно зберігає пріоритет класів, але всередині першого класу вибирає перший mobile у списку клієнта.
- Стара спроба пошуку підрядка в імені/титулі замінена правилами екіпірування. Перенесіть такі скрипти на явний SetClassMask; Ім'я персонажа більше не видає його за певний клас.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Найближчий Enemy у п'яти клітинах: коротка форма – прямий скрипт

**Параметри та порядок виконання:**

- body=-1, maxZ=FindVertical(), nearest=true, color=-1, classMask відключений, aliveOnly=false, visibleOnly=false. Для обов'язкового виключення мертвих використовуйте повну форму нижче.

```csharp
var enemy = UO.AttackNearest(5, 5);
if (Truth(enemy == 0))
{
    return null;
}
UO.AddObject("combat_target", enemy);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Тільки задані тіла та сама висота: всі прапори без класів — функція сценарію

**Параметри та порядок виконання:**

- maxZ=0 корисний для суворого порівняння висоти, але може відсікнути мету на сходинці. visibleOnly не перевіряє стіну. Усі дев'ять аргументів підписано; повертається ID, не true.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = "5|6";
    var radius = 8;
    var bodies = "0x0190|0x0191";
    var heightTolerance = 0;
    dynamic chooseNearest = true;
    var bodyHue = -1;
    var equipmentClasses = -1;
    dynamic requireAlive = true;
    dynamic requireVisible = true;
    var enemy = UO.AttackNearest(status, radius, bodies, heightTolerance, chooseNearest, bodyHue, equipmentClasses, requireAlive, requireVisible);
    if (Truth(enemy != 0))
    {
        UO.AddObject("enemy_same_height", enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Свої назви, свої речі та порядок атаки – клас сценарію

**Параметри та порядок виконання:**

- Спочатку вибирається DTMH; тільки якщо підходящих DTMH немає - важкий, потім мисливець. DTMH на 10 клітинах має пріоритет над важким на 2 клітинах. Для зворотного порядку поміняйте рядок classMask. З двох DTMH вибирається найближчий.
- Gear — повністю наведена функція користувача C#, не окрема команда UO. Два масиву Gear(leather, staves) утворюють дві обов'язкові групи. Додавання типу у leather розширює альтернативи; не вимагає вдягати дві шкіряні речі.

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
        var leather = Gear(0x13C4, 0x13C7);
        var staves = Gear(0x0DF0, 0x0E81);
        var chain = Gear(0x13BF, 0x13C0);
        var plate = Gear(0x1415, 0x1411);
        var bows = Gear(0x13B2, 0x0F50);
        UO.SetClassMask("DTMH", Gear(leather, staves), chain);
        UO.SetClassMask("охотник", bows);
        UO.SetClassMask("тяжёлый", plate);
        var notoriety = "5|6";
        var distance = 12;
        var body = -1;
        var maxZ = 8;
        dynamic nearest = true;
        var color = -1;
        var classMask = "DTMH|тяжёлый|охотник";
        dynamic aliveOnly = true;
        dynamic visibleOnly = true;
        var enemy = UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly);
        if (Truth(enemy == 0))
        {
            UO.Print("No matching enemy; no attack sent");
            return null;
        }

        UO.AddObject("selected_enemy", enemy);
        return null;
    }

    dynamic Gear(params dynamic[] values)
    {
        return values;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. nearest = false: перший у списку, а не найдальший - прямий скрипт

**Параметри та порядок виконання:**

- 10 - радіус, 4 - допустима різниця Z, обидва -1 після прапора відключають color і classMask. Порядок списку клієнтів не гарантовано між оновленнями світу. Для передбачуваної близькості скористайтеся true.

```csharp
dynamic sortByDistance = false;
var target = UO.AttackNearest(5, 10, -1, 4, sortByDistance, -1, -1, true, true);
if (Truth(target == 0))
{
    return null;
}
UO.AddObject("current_enemy", target);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 5. Перевпорядкувати власні групи — функція сценарію

**Параметри та порядок виконання:**

- Змінюється лише порядок позначок: жодних нових таблиць одягу чи назв у клієнті додавати не потрібно. Щоб заборонити fallback на важкий, видаліть його з priority.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var leather = Gear(0x13C4, 0x13C7);
    var staves = Gear(0x0DF0, 0x0E81);
    var chain = Gear(0x13BF, 0x13C0);
    var plate = Gear(0x1415, 0x1411);
    var bows = Gear(0x13B2, 0x0F50);
    UO.SetClassMask("DTMH", Gear(leather, staves), chain);
    UO.SetClassMask("охотник", bows);
    UO.SetClassMask("тяжёлый", plate);
    var priority = "охотник|DTMH|тяжёлый";
    var enemy = UO.AttackNearest(5, 12, -1, 8, true, -1, priority, true, true);
    if (Truth(enemy != 0))
    {
        UO.AddObject("priority_enemy", enemy);
    }

    return null;
}

dynamic Gear(params dynamic[] values)
{
    return values;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
