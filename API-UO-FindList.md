[Українська](API-UO-FindList) · [Русский](RU-API-UO-FindList) · [English](EN-API-UO-FindList) · [Deutsch](DE-API-UO-FindList) · [Français](FR-API-UO-FindList) · [Italiano](IT-API-UO-FindList) · [Español](ES-API-UO-FindList) · [繁體中文](ZH-TW-API-UO-FindList) · [日本語](JA-API-UO-FindList) · [한국어](KO-API-UO-FindList)

# UO.FindList

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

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

## Параметри

- `list` — Ім'я непустого набору AddFindList; або плоский масив числових type; або рядок типів з роздільниками |, кома, точка з комою або пробіл, наприклад "0x0EED|0x0F7A". Масив/рядок типів використовують будь-який hue. Пари [type,hue] всередині масиву не підтримуються; для hue створіть іменований набір. Порядок записів визначає пріоритет. Graphic/type предмета чи body mobile, а чи не його serial. Зазвичай int 0..65535, включаючи 0x0EED; -1 або 0xFFFF означають будь-який type при пошуку. Вказуйте значення на запис. Декілька типів додаються окремими дзвінками.
- `container` — За замовчуванням -1: речі, чий кореневий контейнер — персонаж (у тому числі вкладені сумки та екіпірування). "my" = -1. ground, "ground", UO.Ground(), числові 0 або 1 вибирають світ: предмети на землі та mobiles, крім self. "backpack" або serial контейнера > 1 шукають тільки прямий вміст, без рекурсії. Об'єктний аліас дозволяється як serial; невірний аліас може дати 0, тому перевірте його через GetSerial заздалегідь.
- `distance` - Невід'ємний радіус клітин по max(abs(dx),abs(dy)); діагональ - одна клітина. Чинить на пошук ground; прямий вміст контейнера на відстані не обмежується. За замовчуванням та за негативного аргументу береться UO.FindDistance(). 0 - ті ж X/Y.
- `notoriety` — За замовчуванням1будь-який код. Одне число, рядок "5|6або плоский масив чисел задають дозволені коди mobiles; при такому фільтрі Items виключені. 0 невідомо, 1 innocent, 2 ally, 3 gray, 4 criminal, 5 enemy, 6 murderer, 7 invulnerable; сенс відносин ставить сервер. Порожня маска/any/-1 без конкретних кодів не обмежує. При змішуванні wildcard і кодів конкретні коди залишаються обмеженням. Нечислові токени ігноруються поруч із коректними; маска тільки з помилкових токенів не знаходить нічого.
- `nearest` — За замовчуванням false. false/0: спочатку пріоритет запису list, потім менший serial. true/1: спочатку відстань, потім пріоритет запису, потім serial. Це порядок, а чи не додатковий фільтр.
- `maxZ` — Допустима абсолютна відмінність Z від персонажа включно. За умовчанням або за негативного аргументу використовується UO.FindVertical(); 0 допускає лише однакову Z. Для явного serial контейнера >1 береться Z завантаженого контейнера (якщо його немає - Z речі); для інших режимів - Z кандидата. Координати речі в Gump не є висотою світу.
- `includeIgnored` — За замовчуванням false: serial з Ignore даного runtime виключаються. true/1 включає їх тільки в цей пошук і не очищує Ignore.

## Повернене значення

string: hex-serial першого результату (наприклад "0x40000011") або порожній рядок "" за відсутності збігів. Це ID, не type, кількість і не bool: перевіряйте result != "", а не result == true. При нормальному непустому запиті "FindItem" зберігає той же "ID" числом, "FindCount" () - число distinct об'єктів, "GetFoundItems" () - масив їх числових "serial".

## Поведінка

- Від 1 до 7 позиційних аргументів; пропускати можна лише хвіст. Щоб встановити maxZ, явно передайте попередні аргументи. Пошук синхронний за локально завантаженим станом: не відкриває контейнер, не підвантажує вміст, не перевіряє лінію огляду/доступність та не атакує.
- Кожен об'єкт включається один раз, навіть якщо збігся з кількома правилами. Його пріоритет - перший збіг запис. Невідоме ім'я намагається розбиратися як рядок типів; нечитаний type/hue викликає помилку перетворення.
- Непустий запит очищає попередні FindItem/FindCount/GetFoundItems до відбору; відсутність збігів залишає порожні результати. Виняток: порожній масив або порожній рядок list повертають до звернення до пошуку і зберігають колишні результати. Не рахуйте FindCount після такого виклику новим результатом.
- Зміна визначень AddFindList/ClearFindList/DeleteFindList не змінює знайдений набір. Інший пошук у цьому runtime замінює FindItem та загальний масив, тому зберігайте GetFoundItems перед вкладеним пошуком.
- Визначення перебувають у стані даного скриптового runtime. Самостійний інший runtime має свій набір; закриття вікна IDE не є очищенням цих правил. Це не файл налаштувань та не список глобальних об'єктів гри.
- AddFindList дописує запис до кінця; повторення не видаляються. Для повторної підготовки свого набору спершу викликайте ClearFindList("ім'я"). Зміна визначень не очищає вже отримані FindItem/FindCount/GetFoundItems.
- Запис зберігає текстові поля. Числовий літерал "0x0EED" зберігається як "3821", рядок "0x0EED" - як "0x0EED". Пошук перетворює обидва варіанти на число, а DeleteFindList порівнює саме збережений текст. Використовуйте однакову форму при додаванні та видаленні.
- Невідоме ім'я в FindList не є порожнім зареєстрованим набором: двигун намагається розібрати його як список числових типів. Число ім'я викликає помилку перетворення. Після видалення останнього запису створіть новий набір до пошуку цього імені.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Вибрати ресурс за пріоритетом і перенести один стос - прямий скрипт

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

### 2. Зберегти найближчого mobile із двох notoriety — функція сценарію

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

### 3. Порахувати запаси кількох типів із масиву – клас сценарію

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
