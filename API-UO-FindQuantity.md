[Українська](API-UO-FindQuantity) · [Русский](RU-API-UO-FindQuantity) · [English](EN-API-UO-FindQuantity) · [Deutsch](DE-API-UO-FindQuantity) · [Français](FR-API-UO-FindQuantity) · [Italiano](IT-API-UO-FindQuantity) · [Español](ES-API-UO-FindQuantity) · [繁體中文](ZH-TW-API-UO-FindQuantity) · [日本語](JA-API-UO-FindQuantity) · [한국어](KO-API-UO-FindQuantity)

# UO.FindQuantity

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.FindQuantity();
```

Читає поточну кількість у першому результаті пошуку.

## Параметри

Параметрів немає.

## Повернене значення

int — поточний Amount предмета з serial FindItem, 1 для існуючого персонажа, 0 для відсутнього/віддаленого об'єкта. Інші знайдені стоси не підсумовуються. На відміну від FindFullQuantity, кількість читається з поточного об'єкта під час виклику.

## Поведінка

- Дані належать до останнього звичайного пошуку цього скрипта. FindType з 1–5 аргументами, FindTypeEx, Count/CountEx/CountGround замінюють результати. Розширені фільтровані команди персонажів не повинні змінювати цей знімок.
- Новий пошук без збігів обнуляє FindItem, FindCount та FindFullQuantity та очищує GetFoundItems. Читання результату саме собою новий пошук не запускає.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Виміряти результат пошуку золота – прямий скрипт

**Параметри та порядок виконання:**

- type=0x0EED - золото; color=-1 - будь-який hue; backpack — лише прямий вміст рюкзака у цій формі FindType.
- int — поточний Amount предмета з serial FindItem, 1 для існуючого персонажа, 0 для відсутнього/віддаленого об'єкта. Інші знайдені стоси не підсумовуються. На відміну від FindFullQuantity, кількість читається з поточного об'єкта під час виклику.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindQuantity();
UO.Print(Convert.ToString(value));
```

### 2. Порівняти предмети та одиниці - функція сценарію

**Параметри та порядок виконання:**

- Усі чотири читання відносяться до одного пошуку, доки між ними не викликано іншого пошуку.
- Наприклад, дві стопки по 50: Items = 2, First stack = 50, All units = 100; First ID містить унікальний ID однієї стопки.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 3. Зберегти результат до наступного пошуку – клас сценарію

**Параметри та порядок виконання:**

- Перший type - золото, другий 0x0F7A - окремий тип реагенту. Нова команда змінює спільний знімок.
- saved залишається числом із першого пошуку. Друге читання відноситься до реагента навіть за відсутності збігів.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindQuantity();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindQuantity()));
        return null;
    }
}
```
