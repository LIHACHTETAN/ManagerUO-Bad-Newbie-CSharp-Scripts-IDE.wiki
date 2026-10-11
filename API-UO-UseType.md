[Українська](API-UO-UseType) · [Русский](RU-API-UO-UseType) · [English](EN-API-UO-UseType) · [Deutsch](DE-API-UO-UseType) · [Français](FR-API-UO-UseType) · [Italiano](IT-API-UO-UseType) · [Español](ES-API-UO-UseType) · [繁體中文](ZH-TW-API-UO-UseType) · [日本語](JA-API-UO-UseType) · [한국어](KO-API-UO-UseType)

# UO.UseType

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.UseType(object? arg0);
int UO.UseType(object? arg0, object? arg1);
int UO.UseType(object? arg0, object? arg1, object? arg2);
int UO.UseType(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.UseType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.UseType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Знаходить один предмет потрібного graphic/type та застосовує його. Наприклад, випити зілля з рюкзака, відкрити поряд рюкзак або використовувати річ з вибраного контейнера. Персонажу ця команда не шукає та не переміщає. Якщо предмет вимагає приціл, ціль потрібно підготувати окремо.

## Параметри

- `type` - Graphic предмета: число або hex-рядок; наприклад 0x0F0C - тип лікувального зілля, 0x0E75 - рюкзака. Це не serial і не body персонажа. Негативне число або 0xFFFF дозволяють будь-який type; для осмисленої дії краще точний graphic.
- `ObjType` - Graphic предмета: число або hex-рядок; наприклад 0x0F0C - тип лікувального зілля, 0x0E75 - рюкзака. Це не serial і не body персонажа. Негативне число або 0xFFFF дозволяють будь-який type; для осмисленої дії краще точний graphic.
- `color` — Hue предмета, за замовчуванням -1 (будь-який). Будь-яке негативне число або 0xFFFF знімає фільтр; 0 вибирає саме незабарвлену річ. Чи не notoriety і не колір тексту.
- `Color` — Hue предмета, за замовчуванням -1 (будь-який). Будь-яке негативне число або 0xFFFF знімає фільтр; 0 вибирає саме незабарвлену річ. Чи не notoriety і не колір тексту.
- `container` — За замовчуванням -1: свій рюкзак та завантажені вкладені контейнери. "my" означає те саме. "backpack" або явний serial контейнера задають корінь рекурсивного обходу. ground/"ground"/UO.Ground(), числові 0/1 позначають лише предмети світу. Self не є синонімом backpack; Використовуйте явний рюкзак. Невідомий/нульовий об'єктний аліас може дозволитися як рюкзак: контейнер, що передається, попередньо перевіряйте через Exists.
- `distance` - Максимальна геометрична дальність X/Y, не довжина шляху. За замовчуванням або за негативного аргументу - FindDistance. 0 означає ту ж клітину. У речей у контейнері клієнт враховує відстань до власника.
- `nearest` — За замовчуванням true: вибрати найближчу річ, при рівності менший serial. false: перший знайдений при обході без сортування. Чи не кількість предметів і не режим бігу.
- `maxZ` - Максимальна абсолютна різниця світової висоти Z з персонажем. За замовчуванням або за негативного аргументу - FindVertical. 0 вимагає однакову Z. Для речі у сумці використовується висота зовнішнього контейнера землі або персонажа-власника; внутрішні координати гампа не вважають світовими. Це фільтр висоти, не перевірка прохідності чи лінії огляду.

## Повернене значення

int — serial предмета, для якого викликаний UseObject; 0, якщо збігів немає. Навіть реєстрація з ReturnKind object? фактично повертає число. Це не true/false і не підтвердження застосування сервером: перевіряйте used != 0, а не used == true. Для успіху ефекту потрібна окрема перевірка стану, вмісту чи журналу.

## Поведінка

- Від 1 до 6 аргументів. Щоб встановити дальність, вкажіть також color і container. Щоб встановити maxZ, заповніть усі шість позицій. Масив type, маска через | та додаткових цілей цією командою не приймаються.
- Звичайні форми з int/string та розширені форми використовують CompactUseType: тільки items, Ignore, відстань та висота; контейнери обходяться рекурсивно вже завантаженим вмістом. Контейнер для завантаження автоматично не відкривається. FindItem/FindCount/GetFoundItems цією гілкою не оновлюються.
- Висота спільних власників та контейнерів обчислюється один раз за виклик, щоб не повторювати обхід для кожної стопки. Циклічний або надмірно глибокий ланцюжок контейнерів (128 ланок без знайденого кореня) не використовується як збіг по висоті.
- Збережена загальна сумісна реєстрація двох object?: вона спрямовує виклик у bridge.UseType, який використовує FindType по рюкзаку, що оновлює Find* та вибирає перший результат. Для передбачуваної компактної форми використовуйте int/string, а не неявні перетворення невідповідних видів значень.
- UseObject відправляє дію застосування, але команда не чекає на target, зцілення, випивання, відкриття вікна або серверної відмови. Дальність пошуку не розширює допустиму сервером дальність використання.
- За відсутності збігу компактна форма друкує повідомлення та повертає 0. За відсутності персонажа/зв'язку результат слід вважати дозволом на дію. Для точного ID використовуйте [UO.UseObject](API-UO-UseObject).

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Застосувати лікувальне зілля з рюкзака – прямий скрипт

**Параметри та порядок виконання:**

- 0x0F0C - приклад стандартного типу лікувального зілля. Сервер може відхилити дію через стан персонажа, затримки чи власних правил. Колір та дальність окремо не задані: діють defaults.

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
{
    return null;
}
var used = UO.UseType(0x0F0C);
if (Truth(used == 0))
{
    UO.Print("No matching healing potion in the loaded backpack");
}
else
{
    UO.Print("Potion use requested; check health and the game message");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Відкрити найближчий рюкзак на землі в межах двох клітин – функція сценарію

**Параметри та порядок виконання:**

- 0x0E75 - type рюкзака, - 1 - будь-який hue, ground - предмети світу. 2 — клітини X/Y, true — найближчий, 4 — різниця Z. Повернення bag — ID. Доступ до вмісту визначає сервер; команда не вибирає рюкзак.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bag = UO.UseType(0x0E75, -1, "ground", 2, true, 4);
    if (Truth(bag != 0))
    {
        UO.AddObject("nearby_bag", bag);
    }
    else
    {
        UO.Print("No suitable ground backpack within the selected bounds");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Використовувати предмет із заздалегідь вибраного контейнера – клас сценарію

**Параметри та порядок виконання:**

- itemType - graphic речі, source - окремий serial контейнера. Помічник повертає serial/0 так само, як UseType. Навіть знайдену річ сервер може забороняти використовувати із чужого чи віддаленого контейнера.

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
        var source = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(source == 0) || !(Truth(UO.Exists(source))))
        {
            return null;
        }

        UO.AddObject("supply", source);
        var used = UseFromNamedSupply(0x0F0C);
        if (Truth(used == 0))
        {
            UO.Print("Supply item was not found with these filters");
        }

        return null;
    }

    dynamic UseFromNamedSupply(dynamic itemType)
    {
        var source = Asc(UO.GetSerial("supply"), 0);
        if (Truth(source == 0) || !(Truth(UO.Exists(source))))
        {
            return 0;
        }

        return UO.UseType(itemType, 0, source, 2, false, 16);
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
