[Українська](API-UO-DropItem) · [Русский](RU-API-UO-DropItem) · [English](EN-API-UO-DropItem) · [Deutsch](DE-API-UO-DropItem) · [Français](FR-API-UO-DropItem) · [Italiano](IT-API-UO-DropItem) · [Español](ES-API-UO-DropItem) · [繁體中文](ZH-TW-API-UO-DropItem) · [日本語](JA-API-UO-DropItem) · [한국어](KO-API-UO-DropItem)

# UO.DropItem

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.DropItem(object? arg0, object? arg1, object? arg2, object? arg3);
```

Скидає предмет, раніше успішно взятий Drag/DragItem у тому же runtime.

## Параметри

- `MoveIntoID` - Serial призначення, backpack або встановлене ім'я AddObject. Число 0 означає землю. Використовуйте backpack, а не self: цей низькорівневий аргумент дозволяє self у serial персонажа.
- `X` - Для контейнера - місце всередині гампа (-1/65535 автоматично); для землі – світова X.
- `Y` - Для контейнера - місце всередині гампа (-1/65535 автоматично); для землі – світова Y.
- `Z` - Висота скидання; у контейнері зазвичай 0, на землі фактична Z точки.

## Повернене значення

int 1 - скидання відправлено і курсор відзначений Dropped; 0 — не було успішного DragItem, курсор змінився/недоступний або призначення неприпустиме. Метадату object? сумісності не змінює цей результат. Це не кількість і не serial.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

## Поведінка

- Потрібні всі чотири аргументи. Цей варіант не бере предмет наново; Drop і MoveItem виконують повне перенесення по serial.
- Перевіряється, що утримується саме предмет, запам'ятаний цим runtime. Чужий чи вручну взятий предмет нічого не винні скидатися випадково.
- Після надсилання пам'ять захоплення очищається. Встановлений GrabDelay додає паузу у потоці скрипту. Серверна відмова можлива після повернення.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Автоматичне місце в рюкзаку – прямий скрипт

**Параметри та порядок виконання:**

- MoveIntoID=backpack, X/Y=-1, Z=0.
- Перевіряється успішне захоплення до скидання.

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Місце всередині скрині - функція сценарію

**Параметри та порядок виконання:**

- chest заданий через AddObject. X = 60 / Y = 70 - координати в його гампі.
- amount=10 відноситься до Drag, у DropItem власної кількості немає.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Drag("loot", 10)))
    {
        var ok = UO.DropItem("chest", 60, 70, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Покласти на землю під персонажем – клас сценарію

**Параметри та порядок виконання:**

- MoveIntoID=0 явно вибирає землю.
- X/Y/Z – точка світу, а не координати контейнера.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var z = UO.GetZ();
        if (Truth(UO.DragItem("loot", 0)))
        {
            var ok = UO.DropItem(0, x, y, z);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
