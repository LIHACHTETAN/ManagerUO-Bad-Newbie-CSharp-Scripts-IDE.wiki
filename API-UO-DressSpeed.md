[Українська](API-UO-DressSpeed) · [Русский](RU-API-UO-DressSpeed) · [English](EN-API-UO-DressSpeed) · [Deutsch](DE-API-UO-DressSpeed) · [Français](FR-API-UO-DressSpeed) · [Italiano](IT-API-UO-DressSpeed) · [Español](ES-API-UO-DressSpeed) · [繁體中文](ZH-TW-API-UO-DressSpeed) · [日本語](JA-API-UO-DressSpeed) · [한국어](KO-API-UO-DressSpeed)

# UO.DressSpeed

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.DressSpeed();
dynamic UO.DressSpeed(object? arg0);
```

Читає або задає паузу між операціями вдягання/роздягання у поточному runtime. Допомагає не надсилати серію дій надто швидко для правил сервера.

## Параметри

- `value` — Необов'язкові мілісекунди. Без аргументу читання; з аргументом значення обмежується 10..10000. Вихідне значення runtime може бути 0, якщо затримка ще не задавалася; записати 0 через цю команду не можна.

## Повернене значення

Без аргументу: int, поточні мілісекунди. З аргументом: null, значення, що повертається немає; потім окремо прочитайте UO.DressSpeed(). Це не bool.

## Поведінка

- EquipItems/UnequipItems застосовують DressSpeed після прийнятої операції перед наступним елементом; Disarm/Undress – після кожного зайнятого шару. Зняття додатково дотримується DropDelay при прийнятому перенесенні. Однойменні налаштування інших runtime не змінюються; прискорення не скасовує обмеження сервера.
- [UO.EquipItems](API-UO-EquipItems) · [UO.UnequipItems](API-UO-UnequipItems) · [UO.DressSpeed](API-UO-DressSpeed) · [UO.DropDelay](API-UO-DropDelay) · [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx)

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. DressSpeed - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Прочитати поточну паузу та вибрати мінімум для наступного набору; 0 означає ще не задану затримку.

```csharp
var delay = UO.DressSpeed();
if (Truth(delay < 350))
{
    UO.DressSpeed(350);
}
return UO.DressSpeed();

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. DressSpeed — 2 — функція сценарію

**Параметри та порядок виконання:**

- Задати 350 мс та окремо перевірити збережене значення. Надавати результат setter змінної не можна: setter повертає Unit.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.DressSpeed(350);
    return UO.DressSpeed();
    return null;
}
```

### 3. DressSpeed - 3 - клас сценарію

**Параметри та порядок виконання:**

- ConfigureDressDelay приймає налаштування скрипта. 15000 обмежується до 10000 мс; помічник повертає реально збережені мілісекунди.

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
        return ConfigureDressDelay(15000);
        return null;
    }

    dynamic ConfigureDressDelay(dynamic requested)
    {
        UO.DressSpeed(requested);
        return UO.DressSpeed();
    }
}
```
