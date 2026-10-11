[Українська](API-UO-LastTarget) · [Русский](RU-API-UO-LastTarget) · [English](EN-API-UO-LastTarget) · [Deutsch](DE-API-UO-LastTarget) · [Français](FR-API-UO-LastTarget) · [Italiano](IT-API-UO-LastTarget) · [Español](ES-API-UO-LastTarget) · [繁體中文](ZH-TW-API-UO-LastTarget) · [日本語](JA-API-UO-LastTarget) · [한국어](KO-API-UO-LastTarget)

# UO.LastTarget

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.LastTarget();
```

Читає serial останньої збереженої мети-об'єкта.

## Параметри

Параметрів немає.

## Повернене значення

"int" - "serial"/ "ID", не "type" і не "bool". 0 означає відсутність мети-об'єкта; земля та статика теж мають serial 0, хоча координати можуть бути збережені. Усі 32 біта зберігаються. Для перевірки ненульового ID використовуйте != 0, не > 0 або == true.

## Поведінка

- Без параметрів. Не включає приціл, не вибирає нову мету, не атакує та не відправляє пакети. LastTarget відрізняється від LastAttack та LastStatus. Звичайний вибір self не замінює останню мету; явний ClientMarkChar може змінити її.
- При SetEntity зберігаються відомі Entity.X/Y; для предмета в контейнері можуть бути координати вмісту. SetLand/SetStatic зберігають світові X/Y вибраної точки. Подальший рух/видалення об'єкта не змінює збережені координати. Для поточної позиції використовуйте GetX/GetY(serial).
- Clear та World.Clear скидають запис, у тому числі коли скрипти зберігаються. Невідомий serial у явній установці не успадковує попередні X/Y: вони стають 0. Це не гарантує існування цілі на сервері.
- Читання serial та X/Y окремими командами не атомарне. Для мети-об'єкта LastTile зберігає мережеві X/Y=65535; це не збережена позиція об'єкта. Для землі/статики LastTile(1)/(2) читають вибрані X/Y. lasttarget без дужок - вбудоване живе значення, якщо не перекрито змінною.
- Виклики World.Clear ClearWorldState: скидає активний зворотний виклик, збережену ціль і пакет повтору. Звичайне скидання зберігає історію. Внутрішній TargetLast надсилає збережений пакет лише на активний цільовий сервер; без історії або для локального зворотного виклику, він нічого не надсилає та зберігає ціль. Активний зворотний виклик клієнта отримує значення null один раз як скасування: ClientTargetResponsePresent стає 1, коли відповідь порожня. Повторне повідомлення про завершений вибір не надсилається.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прочитати збережене значення – прямий скрипт

**Параметри та порядок виконання:**

- value - єдиний результат команди; HEX показує ID, Convert.ToString - координату. Виклик нічого не вибирає.

```csharp
var value = UO.LastTarget();
UO.Print("Saved value: " + Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2. Порівняти збережену та поточну позицію – функція сценарію

**Параметри та порядок виконання:**

- id - збережений serial. Exists перевіряє наявність об'єкта перед GetX/GetY. Збережені координати та поточні можуть відрізнятися. При serial=0 приклад друкує вибрану точку, але сама 0 не доводить, що точку було обрано.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Повний помічник ReadTargetValue - клас сценарію

**Параметри та порядок виконання:**

- minimum/maximum задають допустимий діапазон результату помічника, не параметри API. Помічник повністю визначений; -1 - його власна ознака виходу за діапазон. Для ID перевірка замість діапазону зберігає будь-який ненульовий serial, включаючи старший біт.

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
        var value = ReadTargetValue();
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue()
    {
        var value = UO.LastTarget();
        if (Truth(value == 0))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
