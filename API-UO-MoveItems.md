[Українська](API-UO-MoveItems) · [Русский](RU-API-UO-MoveItems) · [English](EN-API-UO-MoveItems) · [Deutsch](DE-API-UO-MoveItems) · [Français](FR-API-UO-MoveItems) · [Italiano](IT-API-UO-MoveItems) · [Español](ES-API-UO-MoveItems) · [繁體中文](ZH-TW-API-UO-MoveItems) · [日本語](JA-API-UO-MoveItems) · [한국어](KO-API-UO-MoveItems)

# UO.MoveItems

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.MoveItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
```

Перекладає всі відповідні предмети безпосередньо з одного контейнера в інший або землю. Предмети вибираються за graphic та hue; кожен стос переноситься цілком. Це перенесення речей, а чи не ходьба персонажа і інтерактивне включення MassMove.

## Параметри

- `Container` — Serial вихідного контейнера, наприклад backpack, "backpack", ім'я AddObject або hex-ID. Вміст має бути вже завантажений. 0 не є допустимим джерелом; ground не вибирає речі навколо персонажа. Для рюкзака вказуйте backpack, а не self.
- `ItemsType` — Graphic предмета, наприклад 0x0EED — золото. Чи не ID речі та не тіло mobile. Негативне число або 0xFFFF - всі типи. Масив/маска типів не приймається.
- `ItemsColor` - Hue речі. -1 (або інше від'ємне число) і 0xFFFF - будь-який; 0 — лише hue 0. Чи не serial і не notoriety.
- `MoveIntoID` — Serial контейнер призначення або об'єктний аліас. Для свого рюкзака – backpack. Для землі – число 0 (також ground/"ground"/UO.Ground()). Джерело та призначення повинні відрізнятися. -1 не є скороченням backpack у цій команді. Self - serial mobile, а не автоматичне встановлення його рюкзака.
- `X` — При ненульовому контейнері — позиція ВСЕРЕДИНІ його гампа; -1,-1 залишають розміщення серверу. При землі - світові координати 0..65535, обидві обов'язкові та невід'ємні. Чи не екранні пікселі ігрового світу і не кінцева точка маршруту.
- `Y` — При ненульовому контейнері — позиція ВСЕРЕДИНІ його гампа; -1,-1 залишають розміщення серверу. При землі - світові координати 0..65535, обидві обов'язкові та невід'ємні. Чи не екранні пікселі ігрового світу і не кінцева точка маршруту.
- `Z` - Висота світу при викладанні на землю; використовуйте реальну висоту місця (протокольний діапазон -128..127). У контейнерному прикладі вказують 0. Це не індекс шару екіпірування.
- `DelayMS` — Затримка між прийнятими запитами в мілісекундах. Реально застосовується max(?GrabDelay?, max(?0?, DelayMS)); очікування є також після останнього відправленого перенесення. 350 не означає 350 предметів і не гарантує підтвердження за 350 мс.

## Повернене значення

Зареєструватись object? фактично повертає int 1/true, якщо прийнято хоча б один запит перенесення, інакше 0/false. Це не кількість предметів і не гарантія перенесення всіх збігів. Перевірте вміст після відповіді сервера. Аварійне скасування перериває процедуру і має повертати false.

## Поведінка

- Усі вісім аргументів обов'язкові. Одноразово створюється перелік прямих дочірніх предметів вихідного контейнера; рекурсивного обходу немає. Вкладений мішок, що потрапив до списку, переміщається як один предмет разом із вмістом, а не розпаковується.
- Бере весь поточний стос кожного збігу. Межа кількості предметів чи одиниць цією командою не задається; для таких сценаріїв дивіться [UO.MassMove](API-UO-MassMove). Ignore не використовується як додатковий фільтр для цієї вибірки.
- Перед кожною дією повторно перевіряє, що предмет у вихідному контейнері. Заборона вкласти контейнер у себе/нащадок та недоступність предмета можуть призвести до пропуску. Черга не є транзакцією: вже надіслані дії не відкочуються.
- При source=0, однакових source/destination або землі з негативними X/Y повертає 0 і повідомляє помилку. Сервер визначає дозвіл, дальність, місткість та остаточний результат. Не виконуйте одночасно інші операції з піднятими речами.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Зібрати золото з вибраної скрині в рюкзак - прямий скрипт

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

### 2. Покласти бинти в задане місце гампа скрині - функція сценарію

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

### 3. Викласти всі прямі стоси вибраного type поряд на землю - клас сценарію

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
