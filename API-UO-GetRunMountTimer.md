[Українська](API-UO-GetRunMountTimer) · [Русский](RU-API-UO-GetRunMountTimer) · [English](EN-API-UO-GetRunMountTimer) · [Deutsch](DE-API-UO-GetRunMountTimer) · [Français](FR-API-UO-GetRunMountTimer) · [Italiano](IT-API-UO-GetRunMountTimer) · [Español](ES-API-UO-GetRunMountTimer) · [繁體中文](ZH-TW-API-UO-GetRunMountTimer) · [日本語](JA-API-UO-GetRunMountTimer) · [한국어](KO-API-UO-GetRunMountTimer)

# UO.GetRunMountTimer

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.GetRunMountTimer();
```

Показує налаштований інтервал одного кроку бігу верхи в мілісекундах. Корисна для перевірки режиму, оцінки часу та збереження налаштувань перед тимчасовим уповільненням.

## Параметри

Параметрів немає.

## Повернене значення

int від 100 до 2000 включно — налаштований інтервал у мілісекундах. За замовчуванням 100. Це число часу, не true/false, не ID і не кількість пройдених клітин.

## Поведінка

- Налаштування відноситься до режиму бігу верхи. Стандартне та мінімально дозволене значення - 100 мс; верхня межа - 2000 мс. Інші три режими мають окремі налаштування.
- Це локальний інтервал руху персонажа, а не ping, FPS, тайм-аут пошуку шляху або виміряна тривалість серверного кроку. Збільшення числа уповільнює рух; Зменшення нижче стандартного інтервалу не прискорює надсилання пакетів.
- Команда сама не починає рух, не сідає на їздову тварину і не змінює режим ходьби/бігу. Режим вибирається під час руху; заданий сервером режим швидкості та політ також враховуються клієнтом.
- Налаштування є загальним для руху цього клієнта: його можуть використовувати ручне керування, маршрут карти та інші скрипти. Тимчасово змінюючи її, збережіть колишнє значення та відновіть після операції; не змінюйте один режим одночасно з кількох процедур.
- Поворот та відхилений крок відрізняються від звичайного переміщення. Серверне підтвердження, затримки зв'язку та перешкоди можуть збільшити фактичний час. Клієнт не відправляє серію прискорених кроків, щоб наздогнати пропущені кадри.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Перевірити поточний інтервал – прямий скрипт

**Параметри та порядок виконання:**

- UO.GetRunMountTimer() викликається без аргументів. delayMs - інтервал саме бігу верхи; інші режими тут не вимірюються.

```csharp
var delayMs = UO.GetRunMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

### 2. Оцінити внесок затримок у короткий маршрут – функція сценарію

**Параметри та порядок виконання:**

- steps = 5 - кількість кроків для оцінки, а не параметр команди. Множення дає лише вклад налаштованих затримок; це не обіцянка часу прибуття та не тайм-аут маршруту.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var steps = 5;
    var delayMs = UO.GetRunMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

### 3. Прибрати додане уповільнення - клас сценарію

**Параметри та порядок виконання:**

- previous порівнюється з 100 мс. Встановлюється стандартний інтервал, три інші режими зберігаються. Персонаж нікуди не рухається від виклику.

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
        var previous = UO.GetRunMountTimer();
        if (Truth(previous > 100))
        {
            UO.SetRunMountTimer(100);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
