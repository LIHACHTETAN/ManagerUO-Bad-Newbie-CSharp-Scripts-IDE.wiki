[Українська](API-UO-Dist) · [Русский](RU-API-UO-Dist) · [English](EN-API-UO-Dist) · [Deutsch](DE-API-UO-Dist) · [Français](FR-API-UO-Dist) · [Italiano](IT-API-UO-Dist) · [Español](ES-API-UO-Dist) · [繁體中文](ZH-TW-API-UO-Dist) · [日本語](JA-API-UO-Dist) · [한국어](KO-API-UO-Dist)

# UO.Dist

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.Dist(object? arg0, object? arg1, object? arg2, object? arg3);
```

Обчислює відстань у клітинах між двома світовими точками: найбільшу з абсолютних різниць X та Y.

## Параметри

- `Xfrom` - Координата X вихідної точки.
- `Yfrom` - Координата Y вихідної точки.
- `Xto` - Координата X призначення.
- `Yto` - Координата Y призначення.

## Повернене значення

int — відстань у клітинах, невід'ємна для допустимих координат. 0 означає однакові XY, 1 — одну клітинку. Це кількість, а чи не ознака успіху. Окреме порівняння distance <= 2 повертає bool true або false; сама відстань залишається int.

## Поведінка

- Тільки обчислення координат: без пакетів, очікувань, завантаження карти, перевірки перешкод, Z та карти світу. Команда не шукає прохідного маршруту і не гарантує досягнення мети. Крапки повинні відноситися до однієї системи координат; обхід перешкод може збільшити шлях.
- Потрібні всі чотири параметри. Передавайте світові координати int у документованому діапазоні 0..65535. object? у сигнатурі позначає універсальний адаптер, а не ID предмета. Значень за умовчанням координат всередині скрині, п'ятого Z і перевантаження з одним об'єктом у цих команд немає.
- Формула: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Якщо поміняти точки місцями, результат буде той самий. Це не евклідова відстань, не сума різниць і не кількість кроків під час обходу перешкоди.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Пряме обчислення – прямий скрипт

**Параметри та порядок виконання:**

- Від (?100,100?) до (?103,104?): абсолютні різниці рівні ?3? і ?4?, максимум — ?4?. Main повертає int 4.
- int — відстань у клітинах, невід'ємна для допустимих координат. 0 означає однакові XY, 1 — одну клітинку. Це кількість, а чи не ознака успіху. Окреме порівняння distance <= 2 повертає bool true або false; сама відстань залишається int.
- Формула: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Якщо поміняти точки місцями, результат буде той самий. Це не евклідова відстань, не сума різниць і не кількість кроків під час обходу перешкоди.

```csharp
return UO.Dist(100,100,103,104);
```

### 2. Правильна перевірка результату – функція сценарію

**Параметри та порядок виконання:**

- Від (100,100) до (101,99) відстань дорівнює ?1?. Окреме порівняння distance<=2 дає true=1. Main повертає "1:1": перша одиниця - відстань, друга - логічний результат порівняння.
- int — відстань у клітинах, невід'ємна для допустимих координат. 0 означає однакові XY, 1 — одну клітинку. Це кількість, а чи не ознака успіху. Окреме порівняння distance <= 2 повертає bool true або false; сама відстань залишається int.
- Формула: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Якщо поміняти точки місцями, результат буде той самий. Це не евклідова відстань, не сума різниць і не кількість кроків під час обходу перешкоди.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var distance = UO.Dist(100, 100, 101, 99);
    var close = distance <= 2;
    return Convert.ToString(distance) + ":" + Convert.ToString(close);
    return null;
}
```

### 3. Повний аналіз сценарію - клас сценарію

**Параметри та порядок виконання:**

- UO.Dist повертає 4. RebuildTileDistance обчислює різниці через Abs, порівнює їх і повертає велику, також 4. Main повертає "4:4". Помічник повністю наведений у прикладі і не є ще однією командою двигуна.
- int — відстань у клітинах, невід'ємна для допустимих координат. 0 означає однакові XY, 1 — одну клітинку. Це кількість, а чи не ознака успіху. Окреме порівняння distance <= 2 повертає bool true або false; сама відстань залишається int.
- Формула: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Якщо поміняти точки місцями, результат буде той самий. Це не евклідова відстань, не сума різниць і не кількість кроків під час обходу перешкоди.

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
        var actual = UO.Dist(100, 100, 103, 104);
        var rebuilt = RebuildTileDistance(100, 100, 103, 104);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildTileDistance(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Math.Abs(Xto - Xfrom);
        var dy = Math.Abs(Yto - Yfrom);
        if (Truth(dx > dy))
        {
            return dx;
        }

        return dy;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
