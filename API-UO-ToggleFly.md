[Українська](API-UO-ToggleFly) · [Русский](RU-API-UO-ToggleFly) · [English](EN-API-UO-ToggleFly) · [Deutsch](DE-API-UO-ToggleFly) · [Français](FR-API-UO-ToggleFly) · [Italiano](IT-API-UO-ToggleFly) · [Español](ES-API-UO-ToggleFly) · [繁體中文](ZH-TW-API-UO-ToggleFly) · [日本語](JA-API-UO-ToggleFly) · [한국어](KO-API-UO-ToggleFly)

# UO.ToggleFly

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.ToggleFly();
```

Запитує перемикання польоту свого Gargoyle: із землі — у політ, із польоту — на землю. Це дія, а UO.Flying() тільки перевіряє стан. Команда стане в нагоді перед маршрутом, що вимагає певного режиму.

## Параметри

Параметрів немає.

## Повернене значення

void - значення немає. Це не true/false і не підтвердження сервера. Фактичний результат перевіряйте через UO.Flying() після обробки серверної відповіді.

## Поведінка

- Єдина форма - UO.ToggleFly(), без ID, координат і параметра true/false. Належить до свого персонажа; політ іншого mobile змінити не можна.
- Відправляє запит 0xBF з підкомандою 0x0032. Сам виклик не перевіряє расу, версію протоколу, дозволу сервера та поточний режим; вибирайте його для свого Gargoyle на сервері з підтримкою польоту.
- Сервер може відмовити, а оновлення стану надходить пізніше. Не викликайте ToggleFly у циклі очікування: повторний запит може скасувати попереднє перемикання. Надішліть один запит і читайте Flying до тайм-ауту.
- Висота Z та ознака польоту - різні дані. UO.Flying() повертає int 1/true або 0/false; false також можливий за відсутності персонажа або старого протоколу.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Увімкнути політ за потреби та перевірити результат — прямий скрипт

**Параметри та порядок виконання:**

- Приклад призначений для свого Gargoyle на сервері, що підтримує політ. EnsureFlight(timeoutMs) повертає 1/true, якщо спостерігається політ, інакше 0/false. 2000 - межа очікування в мілісекундах; перевірки кожні 50 мс. Якщо вже летить, ToggleFly не викликається. Відправляється не більше одного запиту, потім перевіряється стан у відповідь. Пауза скрипта/затримка планувальника може збільшити реальний час.

```csharp
if (Truth(await EnsureFlight(2000)))
{
    UO.Print("Flight confirmed; ready for the next stage");
}
else
{
    UO.Print("Flight not confirmed; route was not started");
}

async Task<dynamic> EnsureFlight(dynamic timeoutMs)
{
    if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
    {
        return false;
    }
    if (Truth(UO.Flying()))
    {
        return true;
    }
    UO.ToggleFly();
    var waited = 0;
    while (Truth(waited < timeoutMs))
    {
        if (!(Truth(UO.Connected())))
        {
            return false;
        }
        if (Truth(UO.Flying()))
        {
            return true;
        }
        await Delay(50);
        waited += 50;
    }
    return UO.Flying();
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Запросити посадку лише під час польоту – функція сценарію

**Параметри та порядок виконання:**

- До 40 очікувань по 50 мс, лише один запит. Перевірка Connected не дає прийняти вимкнення за успішну посадку. Пауза скрипта може збільшити час.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()) && Truth(UO.Flying()))
    {
        UO.ToggleFly();
        var checks = 0;
        while (Truth(UO.Connected()) && Truth(UO.Flying()) && Truth(checks < 40))
        {
            await Delay(50);
            checks += 1;
        }

        if (Truth(UO.Connected()) && !(Truth(UO.Flying())))
        {
            UO.Print("Landing state observed");
        }
        else
        {
            UO.Print("Landing not confirmed");
        }
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Команда ручного перемикання для гарячої клавіші – клас сценарію

**Параметри та порядок виконання:**

- Призначте Main на клавішу одного запиту перемикання. Це не EnsureFlight: повторне натискання під час польоту запитує посадку. Повторні клавіші або два паралельні скрипти можуть надіслати кілька запитів; обмежувач тут не встановлюється.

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
        if (Truth(UO.Connected()) && !(Truth(UO.Dead())))
        {
            UO.ToggleFly();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
