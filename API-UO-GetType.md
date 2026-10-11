[Українська](API-UO-GetType) · [Русский](RU-API-UO-GetType) · [English](EN-API-UO-GetType) · [Deutsch](DE-API-UO-GetType) · [Français](FR-API-UO-GetType) · [Italiano](IT-API-UO-GetType) · [Español](ES-API-UO-GetType) · [繁體中文](ZH-TW-API-UO-GetType) · [日本語](JA-API-UO-GetType) · [한국어](KO-API-UO-GetType)

# UO.GetType

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.GetType(object? arg0);
```

Читає числові graphic предмет або body персонажа.

## Параметри

## Повернене значення

int — graphic/type предмета чи body персонажа, наприклад 0x0EED (3821) для золота. Значення 0 повертається, якщо об'єкт не знайдено. GetType не повертає serial або текст "0x..."; строкову форму дає GetGraphic.

## Поведінка

- Команда читає локальні дані клієнта. Вона не надсилає target і не змінює об'єкт на сервері.
- Число 0 може бути допустимим значенням даних. Відсутність об'єкта перевіряйте Exists(serial), а чи не лише значенням його властивості.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Порівняти числовий type з константою - прямий скрипт

**Параметри та порядок виконання:**

- ObjID="lastobject" - аліас конкретного об'єкта.
- 0x0EED є числом graphic; порівняння не шукає об'єкта з таким serial.

```csharp
var graphic = UO.GetType("lastobject");
if (Truth(graphic == 0x0EED))
{
    UO.Print("Gold graphic");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Отримати type власного рюкзака - функція сценарію

**Параметри та порядок виконання:**

- ObjID="backpack" - поточний рюкзак.
- Convert.ToString форматує повернене число для виведення.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var graphic = UO.GetType("backpack");
    UO.Print("Backpack type: " + Convert.ToString(graphic));
    return null;
}
```

### 3. Перевірити існування об'єкта до читання type – клас сценарію

**Параметри та порядок виконання:**

- Порожній рядок FindType перевіряється до Exists.
- Exists повертає логічне 1/0; GetType повертає номер graphic.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            if (Truth(UO.Exists(item)))
            {
                UO.Print("Type: " + Convert.ToString(UO.GetType(item)));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
