[Українська](API-UO-GetQuantity) · [Русский](RU-API-UO-GetQuantity) · [English](EN-API-UO-GetQuantity) · [Deutsch](DE-API-UO-GetQuantity) · [Français](FR-API-UO-GetQuantity) · [Italiano](IT-API-UO-GetQuantity) · [Español](ES-API-UO-GetQuantity) · [繁體中文](ZH-TW-API-UO-GetQuantity) · [日本語](JA-API-UO-GetQuantity) · [한국어](KO-API-UO-GetQuantity)

# UO.GetQuantity

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.GetQuantity(object? arg0);
```

Читає кількість одиниць у одному стеку предмета.

## Параметри

- `id` — Serial/ID об'єкта, а не graphic/type. Число, hex-рядок, стандартне ім'я self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse або ім'я AddObject. Аліас має бути встановлений; існування перевіряється Exists. У зареєстрованій формі без аргументів використається self. Для цієї команди id обов'язковий.
- `ObjID` — Serial/ID об'єкта, а не graphic/type. Число, hex-рядок, стандартне ім'я self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse або ім'я AddObject. Аліас має бути встановлений; існування перевіряється Exists. У зареєстрованій формі без аргументів використається self. Для цієї команди id обов'язковий.

## Повернене значення

int – поле Amount конкретного предмета. Стек із 1000 одиниць зазвичай повертає 1000; одиночний предмет - 1. Для невідомого serial і персонажа повертається 0. Це не число дочірніх предметів скрині і не ліміт елементів команди MassMove.

## Поведінка

- Читаються останні дані, які вже відомі клієнту; запит на оновлення серверу не надсилається.
- Невідомий об'єкт та ще не отримана властивість можуть мати нульове/порожнє значення. Перевіряйте Exists та умови конкретної дії.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Подивитися розмір знайденої стопки - прямий скрипт

**Параметри та порядок виконання:**

- FindType шукає type золота будь-якого кольору в рюкзаку.
- gold містить один serial, тому amount відноситься тільки до одного знайденого стосу.

```csharp
var gold = UO.FindType(0x0EED, -1, "backpack");
if (Truth(gold != ""))
{
    var amount = UO.GetQuantity(gold);
    UO.Print("Units in this stack: " + Convert.ToString(amount));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Перевірити мінімальну кількість – функція сценарію

**Параметри та порядок виконання:**

- id=sample - останній використаний предмет.
- 50 означає одиниці в даному стеку. Тут не підраховуються 50 окремих items.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sample = UO.GetSerial("lastobject");
    if (Truth(UO.Exists(sample)))
    {
        if (Truth(UO.GetQuantity(sample) >= 50))
        {
            UO.Print("At least 50 units in this item");
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Відрізнити кількість стопок від одиниць – клас сценарію

**Параметри та порядок виконання:**

- FindCount відноситься до результатів останнього пошуку; GetQuantity - до одного serial.
- Числа можуть відрізнятися. MassMove quantity обмежує цілі items, включаючи стоси.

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
        var stacks = UO.FindCount();
        if (Truth(item != ""))
        {
            var units = UO.GetQuantity(item);
            UO.Print("Matching items: " + Convert.ToString(stacks));
            UO.Print("Units in selected item: " + Convert.ToString(units));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
