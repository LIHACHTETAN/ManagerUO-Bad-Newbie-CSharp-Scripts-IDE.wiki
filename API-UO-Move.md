[Українська](API-UO-Move) · [Русский](RU-API-UO-Move) · [English](EN-API-UO-Move) · [Deutsch](DE-API-UO-Move) · [Français](FR-API-UO-Move) · [Italiano](IT-API-UO-Move) · [Español](ES-API-UO-Move) · [繁體中文](ZH-TW-API-UO-Move) · [日本語](JA-API-UO-Move) · [한국어](KO-API-UO-Move)

# UO.Move

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.Move();
```

Читає, чи є автоматичний маршрут, чи ще не завершені кроки персонажа.

## Параметри

Параметрів немає.

## Повернене значення

int 1 - активний Pathfinder або в черзі анімації персонажа залишаються кроки; 0 — обидва відсутні або персонаж не завантажений. Не число кроків, результат досягнення попередньої мети і ознака утримання миші.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

## Поведінка

- Команда лише читає стан. При ненульовому результаті оновлюється сумісний таймер TicksAnim. Враховуються й кроки, запитані мишею/клавішами, доки вони залишаються у черзі.
- Для зупинки автоматичного маршруту використовуйте MoverStop. MoveOff керує іншими, клавішними кроками.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Показати стан - прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає.
- 0 не доводить, що мети досягнуто: маршрут міг бути скасований.

```csharp
UO.Print("Movement active or queued: " + Convert.ToString(UO.Move()));
```

### 2. Обмежено дочекатися зупинки – функція сценарію

**Параметри та порядок виконання:**

- 100 очікувань по 50 мс задають приблизну межу 5 секунд.
- Виконання цієї перевірки саме не запускає та не зупиняє рух.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var attempts = 0;
    while (Truth(UO.Move()) && Truth(attempts < 100))
    {
        await Delay(50);
        attempts = attempts + 1;
    }

    UO.Print("Still moving: " + Convert.ToString(UO.Move()));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Зупинити активний маршрут – клас сценарію

**Параметри та порядок виконання:**

- Move() перевіряє активність, MoverStop() знімає маршрут.
- Вже надіслані пакети можуть ще підтверджуватись сервером.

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
        if (Truth(UO.Move()))
        {
            UO.MoverStop();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
