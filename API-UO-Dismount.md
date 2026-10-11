[Українська](API-UO-Dismount) · [Русский](RU-API-UO-Dismount) · [English](EN-API-UO-Dismount) · [Deutsch](DE-API-UO-Dismount) · [Français](FR-API-UO-Dismount) · [Italiano](IT-API-UO-Dismount) · [Español](ES-API-UO-Dismount) · [繁體中文](ZH-TW-API-UO-Dismount) · [日本語](JA-API-UO-Dismount) · [한국어](KO-API-UO-Dismount)

# UO.Dismount

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.Dismount();
```

Запитує поспішання, якщо персонаж зараз верхи.

## Параметри

Параметрів немає.

## Повернене значення

void — значення, що повертається, немає. Викликайте окремим рядком, не порівнюйте результат з 1/true. Перевіряйте шар 25 після відповіді сервера.

## Поведінка

- Команда надсилає запит використання об'єкта протоколу UO (0x06), без емуляції миші. Вона обходить загальний обробник double-click інтерфейсу: у war mode запит не замінюється атакою.
- Стан верхової тварини читається із шару 25. Воно змінюється після даних сервера; повернення з команди не підтверджує завершення посадки/спішування.
- Повторні mount/dismount запити тимчасово поєднуються: до зміни шару, зміни персонажа або закінчення 5 секунд новий запит не надсилається. Це захищає від дублювання між скриптами.
- За відсутності персонажа, поза грою або для мертвого персонажа, запит не надсилається. Остаточні правила володіння, доступності та посадки визначає сервер.
- Якщо шар 25 порожній, запиту немає і paperdoll не відкривається. Службовий boat item з graphic 0x3E96 не вважається звичайною верховою твариною для цієї команди.
- UO.Exec("dismount") викликає той самий обробник і використовує той самий захист від повторних запитів. У рядку dismount не можна передавати параметри: зайвий аргумент викликає помилку і надсилає запит.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Запитати поспішання – прямий скрипт

**Параметри та порядок виконання:**

- Параметрів немає. Значення, що повертається, теж немає.

```csharp
UO.Dismount();
```

### 2. Перевірити наявність верхового предмета до запиту – функція сценарію

**Параметри та порядок виконання:**

- ridden — ID шару, не мета для повторного виклику Mount. Dismount приймає нуль аргументів.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ridden = UO.ObjAtLayer(25);
    if (Truth(ridden == 0))
    {
        UO.Print("No loaded mount layer");
        return null;
    }

    UO.Print("Mounted item ID: " + Convert.ToString(ridden));
    UO.Dismount();
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Повна функція очікування порожнього шару – клас сценарію

**Параметри та порядок виконання:**

- Допоміжна функція повертає true, якщо шар уже порожній або став порожнім у межах часу очікування. Вона надсилає не більше одного запиту.
- Це перевірка стану клієнта після відповіді сервера, а не повертається значення UO.Dismount.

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
        var dismounted = await TryDismount();
        UO.Print("Mount layer empty: " + Convert.ToString(dismounted));
        return null;
    }

    async Task<dynamic> TryDismount()
    {
        if (Truth(UO.ObjAtLayer(25) == 0))
        {
            return true;
        }

        UO.Dismount();
        var attempts = 0;
        while (Truth(attempts < 20))
        {
            if (Truth(UO.ObjAtLayer(25) == 0))
            {
                return true;
            }

            await Delay(50);
            attempts = attempts + 1;
        }

        return false;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
