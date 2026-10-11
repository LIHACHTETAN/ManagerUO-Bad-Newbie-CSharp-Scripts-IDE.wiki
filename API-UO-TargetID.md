[Українська](API-UO-TargetID) · [Русский](RU-API-UO-TargetID) · [English](EN-API-UO-TargetID) · [Deutsch](DE-API-UO-TargetID) · [Français](FR-API-UO-TargetID) · [Italiano](IT-API-UO-TargetID) · [Español](ES-API-UO-TargetID) · [繁體中文](ZH-TW-API-UO-TargetID) · [日本語](JA-API-UO-TargetID) · [한국어](KO-API-UO-TargetID)

# UO.TargetID

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.TargetID();
```

Читає ідентифікатор поточного курсору цілі.

## Параметри

Параметрів немає.

## Повернене значення

int - 32 біта ID курсора, а не serial останнього об'єкта. За відсутності курсору повертається 0. Якщо старший біт встановлено, int негативний; Int2Hex зберігає його біти. Реальний cursorID=0 та локальний приціл також можуть давати 0: перевіряйте TargetPresent для визначення активності. У цьому клієнті спеціальна ненульова підстановка для нульового ID не використовується.

## Поведінка

- LastTarget/GetSerial("lasttarget") відносяться до вибраного об'єкта, TargetID - до запиту мети. Ці значення не можна замінювати одне одним.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Вивести ID активного курсору - прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає.
- Int2Hex дозволяє бачити всі біти ID, включаючи старший біт.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.Print(UO.Int2Hex(UO.TargetID()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Розрізнити два види ID - функція сценарію

**Параметри та порядок виконання:**

- cursor - ID прицілу, object - serial об'єкта.
- У TargetToObject передають object, а не cursor.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var cursor = UO.TargetID();
    var targetSerial = UO.GetSerial("lasttarget");
    UO.Print("Cursor: " + UO.Int2Hex(cursor));
    UO.Print("Object: " + targetSerial);
    return null;
}
```

### 3. Перевірити після очікування – клас сценарію

**Параметри та порядок виконання:**

- 1000 - тайм-аут очікування в мілісекундах.
- Ознакою появи є результат WaitForTarget; знак cursor для цього не перевіряється.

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
        if (Truth(UO.WaitForTarget(1000)))
        {
            var cursor = UO.TargetID();
            UO.Print("Request: " + UO.Int2Hex(cursor));
        }
        else
        {
            UO.Print("No cursor arrived");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
