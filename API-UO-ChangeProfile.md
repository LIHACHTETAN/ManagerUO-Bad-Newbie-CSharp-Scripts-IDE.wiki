[Українська](API-UO-ChangeProfile) · [Русский](RU-API-UO-ChangeProfile) · [English](EN-API-UO-ChangeProfile) · [Deutsch](DE-API-UO-ChangeProfile) · [Français](FR-API-UO-ChangeProfile) · [Italiano](IT-API-UO-ChangeProfile) · [Español](ES-API-UO-ChangeProfile) · [繁體中文](ZH-TW-API-UO-ChangeProfile) · [日本語](JA-API-UO-ChangeProfile) · [한국어](KO-API-UO-ChangeProfile)

# UO.ChangeProfile

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.ChangeProfile(object? arg0);
```

Змінює вибраний профіль наступного підключення самостійного клієнта, коли сесія вимкнена.

## Параметри

- `ProfileName` — Ім'я збереженого профілю/персонажу, що дозволяється TryResolveProfileCharacter для вибраного shard. Порожнє/невідоме ім'я дає -4.
- `Name` — Ім'я збереженого профілю/персонажу, що дозволяється TryResolveProfileCharacter для вибраного shard. Порожнє/невідоме ім'я дає -4.

## Повернене значення

int: 0 - вибір підготовлений; -2 - менеджерська сесія або підключення / ігровий світ активні; -3 - виконується більше одного скрипта; -4 - ім'я профілю/shard не дозволяється.

## Поведінка

- ChangeProfile передає порожні shard/character; ExtChangeProfile допускає явний shard та character. У менеджерській сесії потрібно вибрати іншу сесію в ClassicUO Manager — сесія, що працює, зберігає свій профіль.
- При успіху зберігає та вивантажує поточний профіль, змінює LastServerName, зберігає налаштування та призначає наступний character. Саме підключення не починається; для нього окремо викликається Connect.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Перевірити код відмови - прямий скрипт

**Параметри та порядок виконання:**

- Використовуйте збережене ім'я профілю; негативний код визначає відмову.

```csharp
var status = UO.ChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

### 2. Порожнє ім'я – функція сценарію

**Параметри та порядок виконання:**

- Відключений standalone клієнт без іншого порушення повертає -4 для порожнього імені.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = UO.ChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

### 3. Підключення після успішного вибору – клас сценарію

**Параметри та порядок виконання:**

- Connect викликається лише після коду 0; відповідь сервера ще не підтверджена.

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
        var status = UO.ChangeProfile("ExampleProfile");
        if (Truth(status == 0))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
