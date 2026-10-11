[Українська](API-UO-GetPrice) · [Русский](RU-API-UO-GetPrice) · [English](EN-API-UO-GetPrice) · [Deutsch](DE-API-UO-GetPrice) · [Français](FR-API-UO-GetPrice) · [Italiano](IT-API-UO-GetPrice) · [Español](ES-API-UO-GetPrice) · [繁體中文](ZH-TW-API-UO-GetPrice) · [日本語](JA-API-UO-GetPrice) · [한국어](KO-API-UO-GetPrice)

# UO.GetPrice

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.GetPrice(object? arg0);
```

Читає відому клієнту Item.Price для serial предмета.

## Параметри

- `ObjID` — Serial об'єкта або підтримуване ім'я self/backpack/lasttarget/збереженого об'єкта; числові рядки та 0x-рядки дозволяються runtime.

## Повернене значення

int - unchecked-перетворення uint Item.Price в int. Відсутній предмет дає 0; ціни вище 2147483647 відображаються як негативний int.

## Поведінка

- Команда не просить пропозицію вендора. Значення залежить від раніше отриманих клієнтом даних. Нуль може означати невідому/нульову ціну чи відсутність предмета; Щоб перевірити об'єкт, використовуйте Exists.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Ціна обраного предмета – прямий скрипт

**Параметри та порядок виконання:**

- Результат є кешованим Item.Price.

```csharp
var item = UO.LastTarget();
if (Truth(UO.Exists(item)))
{
    var price = UO.GetPrice(item);
    UO.Print(Convert.ToString(price));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Нульовий serial - функція сценарію

**Параметри та порядок виконання:**

- Відсутній предмет дає 0.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var price = UO.GetPrice(0);
    UO.Print(Convert.ToString(price));
    return null;
}
```

### 3. Знімок ціни – клас сценарію

**Параметри та порядок виконання:**

- Тільки новий виклик перечитує модель; пауза сама не просить ціни.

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
        var item = UO.LastTarget();
        var before = UO.GetPrice(item);
        await Delay(500);
        var after = UO.GetPrice(item);
        UO.Print(Convert.ToString(before) + " " + Convert.ToString(after));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
