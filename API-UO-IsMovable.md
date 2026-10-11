[Українська](API-UO-IsMovable) · [Русский](RU-API-UO-IsMovable) · [English](EN-API-UO-IsMovable) · [Deutsch](DE-API-UO-IsMovable) · [Français](FR-API-UO-IsMovable) · [Italiano](IT-API-UO-IsMovable) · [Español](ES-API-UO-IsMovable) · [繁體中文](ZH-TW-API-UO-IsMovable) · [日本語](JA-API-UO-IsMovable) · [한국어](KO-API-UO-IsMovable)

# UO.IsMovable

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.IsMovable(object? arg0);
```

Перевіряє локальні ознаки переносимості відомого предмета за правилами підбору Classic UO.

## Параметри

- `ObjID` — Обов'язковий serial/ID конкретного об'єкта: int, hex-рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відкриває.

## Повернене значення

int 1 — предмет не видалений, не multi та не заблокований локальним правилом ваги/Movable для предметів на землі. int 0 - mobile, multi, невідомий/віддалений предмет або заблокований предмет на землі. 1 не гарантує успішний Drag/MoveItem: дальність, доступ, стан курсору та остаточне рішення сервера перевіряються окремо.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

## Поведінка

- Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.
- Результат відноситься до моменту читання. Після UO.Wait або іншої дії об'єкт та його прапори можуть змінитися.
- На землі предмет вважається заблокованим, коли вага його запису tiledata більша за 90 і відсутній серверний прапор Можувальний. Вага 90 і менше не вимагає цього прапора.
- Всередині контейнера правило блокування предмета землі не застосовується. Вага tiledata тут службова ознака, а не GetQuantity і не поточна вага персонажа.
- У документації інших клієнтів опис ваги може бути різним. Тут описано фактичне правило GameActions.PickUp цього клієнта.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Перевірити останній предмет без переміщення – прямий скрипт

**Параметри та порядок виконання:**

- item - serial останнього використаного предмета. Число movable не є його кількістю.
- Приклад нічого не піднімає та не відправляє серверу.

```csharp
var item = UO.GetSerial("lastobject");
var movable = UO.IsMovable(item);
UO.Print("Locally movable 1/0: " + Convert.ToString(movable));
```

### 2. Окремо оцінити ознаку та відстань — функція сценарію

**Параметри та порядок виконання:**

- Для предмета землі GetDistance показує відому клієнту дальність.
- Навіть у разі movable=1 предмет може бути надто далеко. Позитивний результат не є роздільною здатністю сервера на перенесення.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(item)))
    {
        var movable = UO.IsMovable(item);
        var distance = UO.GetDistance(item);
        UO.Print("Movable: " + Convert.ToString(movable));
        UO.Print("Distance: " + Convert.ToString(distance));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Перевірити цілий знайдений стек – клас сценарію

**Параметри та порядок виконання:**

- FindType вибирає один serial золота будь-якого кольору в рюкзаку.
- IsMovable перевіряє предмет повністю. GetQuantity окремо читає число одиниць; результат IsMovable не замінює цей лічильник.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            if (Truth(UO.IsMovable(item)))
            {
                var units = UO.GetQuantity(item);
                UO.Print("Selected stack units: " + Convert.ToString(units));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
