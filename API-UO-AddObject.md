[Українська](API-UO-AddObject) · [Русский](RU-API-UO-AddObject) · [English](EN-API-UO-AddObject) · [Deutsch](DE-API-UO-AddObject) · [Français](FR-API-UO-AddObject) · [Italiano](IT-API-UO-AddObject) · [Español](ES-API-UO-AddObject) · [繁體中文](ZH-TW-API-UO-AddObject) · [日本語](JA-API-UO-AddObject) · [한국어](KO-API-UO-AddObject)

# UO.AddObject

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.AddObject(object? arg0);
void UO.AddObject(object? arg0, object? arg1);
```

Зберігає названий serial об'єкта для подальшого використання скриптами. Двоххаргументна форма ставить об'єкт відразу; одноаргументна запускає вибір об'єкта курсором.

## Параметри

- `name` — непусте ім'я, яким об'єкт буде доступний в runtime.
- `objectRawId` - serial або вже збережене ім'я об'єкта. Одноаргументне навантаження цей параметр не приймає, а запитує вибір об'єкта.

## Повернене значення

`void`. Перевіряйте збережену прив'язку читанням об'єкта на ім'я; виклик не повертає serial.

## Поведінка

- За двох аргументів runtime визначає об’єкт за `objectRawId` і зберігає serial під `name`. За одного аргументу клієнт запитує вибір об’єкта: можна вибрати предмет або mobile, але не клітинку карти. Перед вибором попередня прив’язка з таким іменем видаляється; скасування/втрата курсору не відновлює її.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Зберегти serial відомого предмета під зручним ім'ям. - Прямий скрипт

**Параметри та порядок виконання:**

- Зберегти serial відомого предмета під зручним ім'ям.

```csharp
UO.AddObject("supplyBox", "0x40012345");
```

### 2. Запросити вибір предмета або mobile курсором та назвати його target. - Функція сценарію

**Параметри та порядок виконання:**

- Запросити вибір предмета або mobile курсором та назвати його target.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddObject("target");
    return null;
}
```

### 3. Повторне збереження імені замінює прив'язку на новий serial. - Клас сценарію

**Параметри та порядок виконання:**

- Повторне збереження імені замінює прив'язку на новий serial.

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
        var selectedSerial = "0x40012345";
        UO.AddObject("supplyBox", selectedSerial);
        return null;
    }
}
```
