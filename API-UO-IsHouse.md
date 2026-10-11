[Українська](API-UO-IsHouse) · [Русский](RU-API-UO-IsHouse) · [English](EN-API-UO-IsHouse) · [Deutsch](DE-API-UO-IsHouse) · [Français](FR-API-UO-IsHouse) · [Italiano](IT-API-UO-IsHouse) · [Español](ES-API-UO-IsHouse) · [繁體中文](ZH-TW-API-UO-IsHouse) · [日本語](JA-API-UO-IsHouse) · [한국어](KO-API-UO-IsHouse)

# UO.IsHouse

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.IsHouse(object? arg0);
```

Перевіряє ознаку multi у завантаженого об'єкта: будинку, корабля або іншої багатотайлової конструкції.

## Параметри

- `ObjID` — Обов'язковий serial/ID конкретного об'єкта: int, hex-рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відкриває.

## Повернене значення

int 1 - предмет з ознакою IsMulti. int 0 — звичайний предмет, mobile, невідомий чи віддалений об'єкт. Назва не обмежує результат будинками: корабель також може дати 1. Команда не повертає власника будинку, регіону чи площі.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

## Поведінка

- Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.
- Результат відноситься до моменту читання. Після UO.Wait або іншої дії об'єкт та його прапори можуть змінитися.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Перевірити вибрану конструкцію – прямий скрипт

**Параметри та порядок виконання:**

- target повинен містити serial об'єкта multi, а не graphic окремої стіни.
- 1 означає клас multi; це не доказ, що конструкція є саме житловим будинком.

```csharp
var target = UO.GetSerial("lasttarget");
if (Truth(UO.IsHouse(target)))
{
    UO.Print("Loaded multi structure");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Відокремити multi від звичайного предмета – функція сценарію

**Параметри та порядок виконання:**

- Спочатку перевіряється наявність, потім виключаються mobile.
- Нуль без Exists міг би означати відсутність об'єкта, а чи не звичайний предмет.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        if (Truth(UO.IsNPC(target) == 0))
        {
            if (Truth(UO.IsHouse(target)))
            {
                UO.Print("Multi");
            }
            else
            {
                UO.Print("Ordinary item");
            }
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Не плутати становище персонажа з об'єктом будинку – клас сценарію

**Параметри та порядок виконання:**

- self - mobile, тому перший результат дорівнює 0 навіть усередині будинку.
- Щоб перевірити конструкцію, передайте її власний serial; команда не шукає будинок навколо персонажа.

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
        var selfIsMulti = UO.IsHouse("self");
        var selectedIsMulti = UO.IsHouse("lasttarget");
        UO.Print("Self: " + Convert.ToString(selfIsMulti));
        UO.Print("Selected object: " + Convert.ToString(selectedIsMulti));
        return null;
    }
}
```
