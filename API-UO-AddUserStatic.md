[Українська](API-UO-AddUserStatic) · [Русский](RU-API-UO-AddUserStatic) · [English](EN-API-UO-AddUserStatic) · [Deutsch](DE-API-UO-AddUserStatic) · [Français](FR-API-UO-AddUserStatic) · [Italiano](IT-API-UO-AddUserStatic) · [Español](ES-API-UO-AddUserStatic) · [繁體中文](ZH-TW-API-UO-AddUserStatic) · [日本語](JA-API-UO-AddUserStatic) · [한국어](KO-API-UO-AddUserStatic)

# UO.AddUserStatic

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.AddUserStatic(object? arg0, object? arg1);
int UO.AddUserStatic(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Додає запис користувача статика в локальний стан скриптів. Числовий graphic використовується для локальної перевірки перешкод pathfinder'ом; об'єкт на сервері не створюється. Двоххаргументний виклик з ненумерованим текстом зберігає legacy-значення і не додає статик у pathfinder.

## Параметри

- `StaticItem` - числовий graphic або legacy-текстове значення.
- `WorldNum` - індекс картки для запису або локального статика.
- `graphic` — ID статичний від `0` до `65535`.
- `z` - висота. При додаванні pathfinder значення обмежується діапазоном signed byte.
- `hue` - hue; при додаванні обмежується діапазоном від `0` до `65535`.
- `map` - індекс картки; для обробки менеджером діапазон обмежений `0`–`255`.
- `x` - Світова X користувача статика; int. Менеджер приймає координати всередині поточної завантаженої картки.
- `y` - Світова Y користувача статика; int. Менеджер приймає координати всередині поточної завантаженої картки.

## Повернене значення

Позитивний ID створеного запису. Для шестипараметричної форми негативні "`graphic`", "`x`", "`y`" або "`map`", а також "`graphic`" вище "`65535`" приводять до "`-1`". ID можна передати в `UO.UserStaticExists`, `UO.RemoveUserStatic` або використовувати для перевірки/видалення legacy-запису. Сам по собі повернутий ID не підтверджує, що статик буде видно або застосовано на сервері.

## Поведінка

- - `UO.AddUserStatic('tree', 0)` - оскільки `tree` не є числом, зберігає пару вихідних значень як legacy-запис у стані runtime; pathfinder її не використовує.
- Двопараметричний виклик з числовим graphic додає статик цього graphic на поточні координати персонажа, з `z` персонажа та hue `0`.
- Шестипараметричний виклик додає статик із заданими graphic, координатами, висотою, hue та картою. Pathfinding враховує його тільки на активній карті і відповідно до прапорів graphic в клієнтських tiledata.

Ці записи локальні для клієнта скриптів: вони не створюють ігровий об'єкт, не надсилають запит на мережу і не змінюють дані shard'а.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Зберегти пару як legacy-дані; текстовий StaticItem не створює перешкоди pathfinder'у. - Прямий скрипт

**Параметри та порядок виконання:**

- Зберегти пару як legacy-дані; текстовий StaticItem не створює перешкоди pathfinder'у.

```csharp
var legacyId = UO.AddUserStatic("tree", 0);
UO.Print(Convert.ToString(legacyId));
```

### 2. Числовий graphic додається до позиції персонажа на поточній карті. - Функція сценарію

**Параметри та порядок виконання:**

- Числовий graphic додається до позиції персонажа на поточній карті.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var staticId = UO.AddUserStatic(0x0CCA, UO.GetWorldNum());
    UO.Print(Convert.ToString(staticId));
    return null;
}
```

### 3. Явно додати локальний static graphic у вказану позицію та на вказану карту. - Клас сценарію

**Параметри та порядок виконання:**

- Явно додати локальний static graphic у вказану позицію та на вказану карту.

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
        var staticId = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.GetWorldNum());
        UO.Print(Convert.ToString(staticId));
        return null;
    }
}
```
