[Українська](API-UO-GetQuestArrow) · [Русский](RU-API-UO-GetQuestArrow) · [English](EN-API-UO-GetQuestArrow) · [Deutsch](DE-API-UO-GetQuestArrow) · [Français](FR-API-UO-GetQuestArrow) · [Italiano](IT-API-UO-GetQuestArrow) · [Español](ES-API-UO-GetQuestArrow) · [繁體中文](ZH-TW-API-UO-GetQuestArrow) · [日本語](JA-API-UO-GetQuestArrow) · [한국어](KO-API-UO-GetQuestArrow)

# UO.GetQuestArrow

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.GetQuestArrow();
dynamic UO.GetQuestArrow(object? arg0);
```

Читає положення серверної стрілки завдання. Дозволяє скрипту дізнатися, куди вказує стрілка, отримана від сервера; команду Track вона не читає.

## Параметри

- `point` — Застарілий необов'язковий заповнювач. Форма UO.GetQuestArrow(point) залишена для сумісності; аргумент не читається та не змінюється. Використовуйте UO.GetQuestArrow() та його масив, що повертається.

## Повернене значення

Array [exists, x, y], рівно три цілих числа. [0] - 1 (true), якщо є серверна стрілка, інакше 0 (false); [1] - X, [2] - Y. Без стрілки [0, 0, 0]. Тільки поле [0] є логічною ознакою; весь масив не bool. Якщо стрілок кілька, читається перша збережена, вибору ID немає.

## Поведінка

- Серверні та локальні стрілки зберігаються окремо. Track(0) не видаляє серверну стрілку. Без графіки маркер зберігається та з'являється під час відкриття вікна. Закриття вікна не видаляє маркери; розрив з'єднання очищає їх. Сервер може перемістити або усунути свою стрілку. Координати не доводять, що ціль досяжна.
- Координати клітини на поточній карті, не пікселі вікна. Z та номер картки не приймаються. Виберіть існуючу точку картки; команда не перевіряє прохідність, не прокладає маршрут і не слідує за метою, що рухається.
- Застарілий необов'язковий заповнювач. Форма UO.GetQuestArrow(point) залишена для сумісності; аргумент не читається та не змінюється. Використовуйте UO.GetQuestArrow() та його масив, що повертається.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Пряме застосування – прямий скрипт

**Параметри та порядок виконання:**

- Спочатку перевіряється [0]; потім [1]/[2] можна читати як X/Y. Не передавайте весь масив як serial або bool.

```csharp
var arrow = UO.GetQuestArrow();
if (Truth(Truth(arrow[0]) == true))
{
    UO.Print(Convert.ToString(arrow[1]) + ", " + Convert.ToString(arrow[2]));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Ігрова умова – функція сценарію

**Параметри та порядок виконання:**

- Копіює координати серверної стрілки у локальний маркер Track. Це не рух. Якщо сервер пізніше перемістить стрілку, локальна залишиться на колишній точці.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var arrow = UO.GetQuestArrow();
    if (Truth(arrow[0] == 1))
    {
        UO.Track(1, arrow[1], arrow[2]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- ArrowDistance повертає дистанцію UO.GetDistance(x,y) до серверної точки або −1, якщо стрілки немає. При відстані до двох клітин забирається лише локальний Track, серверна стрілка залишається.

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
        var distance = ArrowDistance();
        if (Truth(distance >= 0) && Truth(distance <= 2))
        {
            UO.Track(0);
        }

        return null;
    }

    dynamic ArrowDistance()
    {
        var arrow = UO.GetQuestArrow();
        if (Truth(arrow[0] == 0))
        {
            return -1;
        }

        return UO.GetDistance(arrow[1], arrow[2]);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
