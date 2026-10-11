[Українська](API-UO-EquipT) · [Русский](RU-API-UO-EquipT) · [English](EN-API-UO-EquipT) · [Deutsch](DE-API-UO-EquipT) · [Français](FR-API-UO-EquipT) · [Italiano](IT-API-UO-EquipT) · [Español](ES-API-UO-EquipT) · [繁體中文](ZH-TW-API-UO-EquipT) · [日本語](JA-API-UO-EquipT) · [한국어](KO-API-UO-EquipT)

# UO.EquipT

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.EquipT(object? arg0, object? arg1);
```

## Параметри

- `layer` — Шар екіпірування. Рядок "Rhand" - права рука (1), "Lhand" - ліва рука (2); числовий номер також допустимо. Усі імена, що розпізнаються, наведені в таблиці шарів. Рядок "1" не замінює число 1: невідоме рядкове ім'я викликає помилку. Вибирайте реальний прошарок самої речі: команда не змінює її допустимий слот.
- `type` - Один graphic предмета, наприклад 0x0F51 - кинжал. Це не serial конкретної речі та не graphic тіла mobile. Число або числове hex-рядок. Колір не встановлюється: шукається будь-який hue; пошук рекурсивно включає завантажені вкладені контейнери рюкзака. -1/0xFFFF як wildcard пошуку тут практично непотрібні для вибору зброї: буде взята перша річ, яка може не відповідати шару.

## Повернене значення

void: ця C#-форма не повертає значення. Не надавайте її виклик змінній і не використовуйте його в if. Для перевірки прийняття запиту з двома цілими аргументами використовуйте UO.Equipt. В обох випадках фактичне екіпірування після відповіді сервера перевіряйте через ObjAtLayer та GetType.

## Поведінка

- Обидва аргументи є обов'язковими. Спочатку FindType шукає річ у рюкзаку, потім Equip перевіряє її придатність. Пошук оновлює загальні результати FindItem/FindCount/GetFoundItems. При кількох збігах вибирається перша потрібна для пошуку річ; окремого вибору за якістю, hue чи імені немає.
- Клієнт перевіряє wearable-прапор, фактичний шар речі (1..29) та можливість підняти її. Предмет має бути завантажений. Сервер додатково вирішує, чи дозволено його надіти; прийнятий локальний запит не доводить успіху.
- За відсутності речі форма void виводить повідомлення No item found; числова форма повертає 0. При необхідності підібрати конкретну річ за кольором/serial використовуйте окремі FindType та Equip. [UO.Equip](API-UO-Equip) приймає ID знайденої речі.
- В очікуванні відповіді не запускайте одночасно інше перенесення предметів. Перевіряйте зміну шару, а не повторюйте дію нескінченно.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Одягніть кинджал за назвою рядкового шару - прямий сценарій

**Параметри та порядок виконання:**

- Рядок Rhand вибирає шар правої руки. Кинжал має бути доступний у завантаженому рюкзаку. Колір будь-який; кількість аргументів завжди два.

```csharp
if (Truth(UO.Connected()))
{
    UO.EquipT("Rhand", 0x0F51);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Обробити відмову числової форми – функція сценарію

**Параметри та порядок виконання:**

- 1 - шар, 0x0F51 - type. Рядкова C#-форма EquipT повертає void; прийняття запиту за результатом перевірити не можна. 300 мс - коротке очікування прикладу; відсутність речі після нього не доводить остаточну відмову сервера.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.EquipT("Rhand", 0x0F51);
    await Delay(300);
    var worn = UO.ObjAtLayer(1);
    if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
    {
        UO.AddObject("equipped_dagger", worn);
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Повна функція: одягнути та дочекатися потрібного type – клас сценарію

**Параметри та порядок виконання:**

- timeoutMs=2000 задає максимум очікування в мілісекундах. Перевірка кожні 50 мс не надсилає повторне екіпірування. true цієї функції користувача означає, що клієнт вже бачить потрібний type на шарі; це сильніша перевірка, ніж повертається Equipt прийняття запиту.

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
        if (Truth(UO.Connected()) && !(Truth(await EnsureDagger(2000))))
        {
            UO.Print("Dagger was not confirmed within the timeout");
        }

        return null;
    }

    async Task<dynamic> EnsureDagger(dynamic timeoutMs)
    {
        var worn = UO.ObjAtLayer(1);
        if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
        {
            return true;
        }

        UO.EquipT("Rhand", 0x0F51);
        var started = Now();
        while (Truth(Now() - started < timeoutMs))
        {
            await Delay(50);
            worn = UO.ObjAtLayer(1);
            if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
            {
                return true;
            }
        }

        return false;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```
