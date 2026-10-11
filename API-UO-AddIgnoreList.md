[Українська](API-UO-AddIgnoreList) · [Русский](RU-API-UO-AddIgnoreList) · [English](EN-API-UO-AddIgnoreList) · [Deutsch](DE-API-UO-AddIgnoreList) · [Français](FR-API-UO-AddIgnoreList) · [Italiano](IT-API-UO-AddIgnoreList) · [Español](ES-API-UO-AddIgnoreList) · [繁體中文](ZH-TW-API-UO-AddIgnoreList) · [日本語](JA-API-UO-AddIgnoreList) · [한국어](KO-API-UO-AddIgnoreList)

# UO.AddIgnoreList

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.AddIgnoreList(object? arg0, object? arg1);
void UO.AddIgnoreList(object? arg0, object? arg1, object? arg2);
```

Готує іменований набір речей, які треба пропускати під час пошуку: наприклад, не підбирати золото або не вибирати речі певного кольору. Правило задається за type і hue, тому поширюється на всі відповідні об’єкти, включно з тими, що з’являться пізніше. Після налаштування ввімкніть набір через SelectIgnoreList.

## Параметри

- `list` - Довільне непусте ім'я, наприклад "loot_skip". Ім'я не враховує регістру. Це не назва предмета, не serial контейнера і не назва FindList.
- `type` - Graphic/type предмета або body mobile. Наприклад 0x0EED — золото, 0x0191 — жіноче людське тіло. Число або числовий рядок ("0x0EED", "3821"); -1/інше негативне/0xFFFF - будь-який type. Значення більше 65535 неприпустимі. Для кількох type додайте кілька правил.
- `color` - Hue: 0 - тільки незабарвлені, 0x0044 - приклад точного кольору; негативне або 0xFFFF - будь-який. Значення більше 65535 неприпустимі. У Add за замовчуванням - 1. Type і hue всередині одного правила з'єднуються умовою І; різні правила - АБО.

## Повернене значення

void - значення немає. Використовуйте окремий рядок без var result = і без перевірки = true. Команда змінює локальний фільтр; не повертає кількість предметів і не надсилає серверу.

## Поведінка

- Додає до списку, вказаного ПЕРШИМ аргументом, незалежно від обраного списку. Повторна чисельно однакова пара не дублюється.
- Іменований список містить правила graphic/type + hue, а звичайний Ignore містить конкретні serial. Це різні фільтри: вони об'єднуються при підтримуючому їх пошуку. Об'єкти залишаються видимими та доступними прямому UseObject/MoveItem; це не Hide і не заборона дій.
- Ім'я списку не враховує регістр; пробіли з обох боків видаляються. Активний один іменований список, спочатку default. AddIgnoreList не вибирає його автоматично. SelectIgnoreList("") вимикає лише іменований фільтр.
- Правила діють нові пошуки, включаючи предмети, завантажені ПІСЛЯ їх додавання. Вже отриманий масив та попередній результат FindCount не перераховуються до нового пошуку. Не вибирайте список із правилом -1, -1, якщо не хочете виключити все.
- Фільтр враховують FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx та розширені вибірки GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, де його передбачено, обходить і serial, і type/hue. Повний перелік GetContent/GetEquipment, GetWorldItems() без аргументів та словесний FindMobile(Human, near, ...) не використовують ці правила.
- GetIgnoreList повертає тільки явно додані serial; рядки іменованого списку до цього масиву не входять. IgnoreReset очищає весь serial-фільтр, IgnoreOff(serial) знімає одне serial-виключення; іменовані правила зберігаються. ClearIgnoreList() без аргументів очищає обидва види.
- Стан належить загальному стану скриптів профілю клієнта; зміна впливає інші скрипти з цим станом. Установки входять у знімок, що зберігається. Після зміни правил інший скрипт може вже виконувати пошук зі знятим раніше знімком наступний пошук побачить оновлення.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Пропускати всі чарки золота при пошуку на землі - прямий скрипт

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

### 2. Виключити лише одне забарвлення роби – функція сценарію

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

### 3. Створити два незалежні набори та включити один – клас сценарію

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
