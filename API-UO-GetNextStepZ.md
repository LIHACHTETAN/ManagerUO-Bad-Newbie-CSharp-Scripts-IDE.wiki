[Українська](API-UO-GetNextStepZ) · [Русский](RU-API-UO-GetNextStepZ) · [English](EN-API-UO-GetNextStepZ) · [Deutsch](DE-API-UO-GetNextStepZ) · [Français](FR-API-UO-GetNextStepZ) · [Italiano](IT-API-UO-GetNextStepZ) · [Español](ES-API-UO-GetNextStepZ) · [繁體中文](ZH-TW-API-UO-GetNextStepZ) · [日本語](JA-API-UO-GetNextStepZ) · [한국어](KO-API-UO-GetNextStepZ)

# UO.GetNextStepZ

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.GetNextStepZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Обчислює передбачувану висоту наступного кроку у вказаному напрямку.

## Параметри

- `CurrX` — Вихідна світова X, зазвичай UO.GetX().
- `CurrY` — Вихідна світова Y, зазвичай UO.GetY().
- `DestX` - X призначення. Для перевірки одного кроку передавайте сусідню клітину.
- `DestY` - Y призначення; разом з DestX задає напрямок одного кроку, а не повний маршрут.
- `WorldNum` - Номер карти/фасета; використовуйте UO.WorldNum(). Читається лише поточна завантажена картка.
- `CurrZ` - Вихідна висота Z, зазвичай UO.GetZ(); геометричний розрахунок використовує діапазон -128..127.

## Повернене значення

int — розрахована Z наступного кроку; 0 і від’ємні числа є допустимою висотою. Якщо персонаж відключений або карта інша, повертається 0. Метод повертає компонент Z перевірки навіть за непрохідності; саме число не підтверджує можливість проходу. Для прапорця та висоти разом використовуйте IsWorldCellPassable і читайте [0]/[1].

## Поведінка

- Команда читає локальну карту та не запускає рух або target. Клітина поза розмірами карти не підміняється клітиною сусіднього стовпця.
- Висота Z, graphic/type, колір hue, прапори та шар екіпіровки мають різний сенс. Нульовий graphic або Z = 0 можуть бути допустимими даними; перевіряйте форму результату.
- Розрахунок не робить крок і не відчиняє двері. Він перевіряє локальну геометрію; сервер може відхилити реальний рух. Якщо Bridge не повернув Z, використовується CurrZ.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Дізнатися передбачувану висоту східного кроку – прямий скрипт

**Параметри та порядок виконання:**

- Шість параметрів: вихідні X/Y, сусідні X/Y, карта та вихідна Z. nextZ – висота, не true/false.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z);
UO.Print("Candidate Z: " + Convert.ToString(nextZ));
```

### 2. Відокремити відключення від справжньої висоти 0 — функція сценарію

**Параметри та порядок виконання:**

- Виклик здійснюється лише за відомого підключення. Між перевіркою та читанням з'єднання може зникнути; Z=0 все одно не є кодом успіху.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(Truth(UO.Connected()) == true))
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var z = UO.GetNextStepZ(x, y, x, y + 1, UO.WorldNum(), UO.GetZ());
        UO.Print("South candidate Z: " + Convert.ToString(z));
    }
    else
    {
        UO.Print("Character disconnected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Перевірити наступний крок з поточної висоти клас сценарію

**Параметри та порядок виконання:**

- Координати вихідної та цільової клітин передаються окремо. Результат - передбачувана висота, навіть за непрохідності; прапор проходу окремо дає IsWorldCellPassable.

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
        int x = UO.GetX();
        int y = UO.GetY();
        int z = UO.GetZ();
        int nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z);
        UO.Print($"Current height: {z}; next-step result: {nextZ}");
        return null;
    }
}
```
