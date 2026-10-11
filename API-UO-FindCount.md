[Українська](API-UO-FindCount) · [Русский](RU-API-UO-FindCount) · [English](EN-API-UO-FindCount) · [Deutsch](DE-API-UO-FindCount) · [Français](FR-API-UO-FindCount) · [Italiano](IT-API-UO-FindCount) · [Español](ES-API-UO-FindCount) · [繁體中文](ZH-TW-API-UO-FindCount) · [日本語](JA-API-UO-FindCount) · [한국어](KO-API-UO-FindCount)

# UO.FindCount

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.FindCount();
int UO.FindCount(object? arg0);
```

Читає кількість одиниць у зазначеній стопці, якщо передано ID. Форма без аргументів зберігає окреме значення: кількість об'єктів останнього пошуку.

## Параметри

- `id` — Serial/ID конкретного об'єкта: int, десятковий/hex-рядок або встановлений аліас self, backpack, lasttarget, lastobject або ім'я AddObject. Це не graphic/type. Необов'язковий аргумент. При переданому ID читається поточний Amount цього предмета. Аліас finditem явно вибирає перший результат пошуку. Без аргументу повертається кількість знайдених об'єктів.

## Повернене значення

int: FindCount(id) - кількість одиниць у зазначеній стопці (Amount); звичайний одиночний предмет дає 1, невідомий/віддалений предмет, помилковий аліас або Mobile дають 0. FindCount() без ID - кількість об'єктів в останньому пошуку: один стос вважається одним об'єктом незалежно від Amount. Наприклад, три стоси по 20, 50 і 100: FindCount()=3, FindCount(ID другий стоси) =50, FindFullQuantity()=170.

## Поведінка

- FindCount(id) еквівалентна читання GetQuantity(id), не запускає пошук і не змінює FindItem/FindCount()/FindFullQuantity/GetFoundItems.
- ID означає serial конкретного предмета, не type. Зміна кількості відображається за наступного виклику FindCount(id). Кількість у віддаленому предметі дорівнює 0; це не автоматичний пошук іншої стопки.
- Вихідна сумісність без аргументів збережена: FindCount() рахує об'єкти. FindQuantity() читає один знайдений стос, FindFullQuantity() підсумовує одиниці за останнім пошуком.
- Дані належать до останнього звичайного пошуку цього скрипта. FindType з 1–5 аргументами, FindTypeEx, Count/CountEx/CountGround замінюють результати. Розширені фільтровані команди персонажів не повинні змінювати цей знімок.
- Новий пошук без збігів обнуляє FindItem, FindCount та FindFullQuantity та очищує GetFoundItems. Читання результату саме собою новий пошук не запускає.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Кількість у конкретній стопці по ID — прямий скрипт

**Параметри та порядок виконання:**

- id=0x40001234 - приклад serial стоси. Замініть своїм ID предмета.
- Стопка з 50 одиниць поверне 50; одиночний предмет - 1; невідомий ID - 0.

```csharp
var amount = UO.FindCount("0x40001234");
UO.Print("Units: " + Convert.ToString(amount));
```

### 2. Знайти предмет та прочитати його кількість – функція сценарію

**Параметри та порядок виконання:**

- FindType отримує type золота 0x0EED, будь-який hue=-1, область backpack і повертає serial.
- У FindCount передається повернутий serial item. Сам type 0x0EED сюди передавати не можна.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var units = UO.FindCount(item);
        UO.Print(Convert.ToString(units));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Кількість в останній меті та в збереженому імені – клас сценарію

**Параметри та порядок виконання:**

- lasttarget повинен вказувати на предмет. AddObject зберігає цей serial під ім'ям selected_stack.
- FindCount дозволяє ім'я в ID і читає Amount. Якщо вибрано ціль-персонаж, повертається 0.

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
        var item = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(item)))
        {
            UO.AddObject("selected_stack", item);
            UO.Print(Convert.ToString(UO.FindCount("selected_stack")));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Виміряти результат пошуку золота – прямий скрипт

**Параметри та порядок виконання:**

- type=0x0EED - золото; color=-1 - будь-який hue; backpack — лише прямий вміст рюкзака у цій формі FindType.
- int — кількість знайдених items/персонажів, 0 без збігів. Одна стопка з 1000 одиниць вважається одним об'єктом. Не сума одиниць, нею потрібен FindFullQuantity.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindCount();
UO.Print(Convert.ToString(value));
```

### 5. Порівняти предмети та одиниці - функція сценарію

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

### 6. Зберегти результат до наступного пошуку – клас сценарію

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
        var saved = UO.FindCount();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindCount()));
        return null;
    }
}
```
