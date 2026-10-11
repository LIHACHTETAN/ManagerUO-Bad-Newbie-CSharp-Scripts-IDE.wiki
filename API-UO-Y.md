[Українська](API-UO-Y) · [Русский](RU-API-UO-Y) · [English](EN-API-UO-Y) · [Deutsch](DE-API-UO-Y) · [Français](FR-API-UO-Y) · [Italiano](IT-API-UO-Y) · [Español](ES-API-UO-Y) · [繁體中文](ZH-TW-API-UO-Y) · [日本語](JA-API-UO-Y) · [한국어](KO-API-UO-Y)

# UO.Y

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.Y();
```

Читає координату Y із моделі клієнта.

## Параметри

Параметрів немає.

## Повернене значення

int - координата Y завантаженого об'єкта. У персонажа/предмета світу це світова клітина, предмет у сумці — позиція всередині контейнера. Невідомий об'єкт дає 0.

## Поведінка

- Читаються вже отримані локальні дані. Запит не відкриває статус і не змушує сервер надіслати оновлення. Після смерті, переходу на карту або видалення об'єкта значення можуть змінитися між двома викликами.
- Це функції читання: надання результату змінної зберігає знімок. Воно не змінює характеристику персонажа. Імена нечутливі до регістру; використовуйте саме показану форму з необхідною кількістю аргументів.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Вивести поточне значення свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Виклик без аргументів відноситься до self. Координату y зберігається у значення.
- Convert.ToString перетворює число для виведення і не змінює значення результату.

```csharp
var value = UO.Y();
UO.Print("Y: " + Convert.ToString(value));
```

### 2. Використовувати значення у прикладній перевірці – функція сценарію

**Параметри та порядок виконання:**

- Значення читається одного разу без аргументів. Координату y використовується у наведеному розрахунку або умові.
- Числові пороги — приклад умов скрипту, а чи не нові межі клієнта. Поле зберігає серверні одиниці та обмеження, описані вище.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Y();
    UO.Print("Two tiles south would be Y=" + Convert.ToString(value + 2));
    return null;
}
```

### 3. Спостерігати зміну за одну секунду – клас сценарію

**Параметри та порядок виконання:**

- Обидва дзвінки без аргументу читають своє поточне значення. UO.Wait(1000) дає паузу в мілісекундах між знімками.
- Порівнюється зміна: координату Y. Приклад нічого не змінює у світі і не чекає нескінченно. Події всередині цієї секунди можуть бути пропущені.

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
        var before = UO.Y();
        await Delay(1000);
        var after = UO.Y();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
