[Українська](API-UO-GetPlayerStatusText) · [Русский](RU-API-UO-GetPlayerStatusText) · [English](EN-API-UO-GetPlayerStatusText) · [Deutsch](DE-API-UO-GetPlayerStatusText) · [Français](FR-API-UO-GetPlayerStatusText) · [Italiano](IT-API-UO-GetPlayerStatusText) · [Español](ES-API-UO-GetPlayerStatusText) · [繁體中文](ZH-TW-API-UO-GetPlayerStatusText) · [日本語](JA-API-UO-GetPlayerStatusText) · [한국어](KO-API-UO-GetPlayerStatusText)

# UO.GetPlayerStatusText

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.GetPlayerStatusText(object? arg0);
```

Формує короткий текст імені та здоров'я об'єкта.

## Параметри

- `ObjID` — Serial/ID конкретного об'єкта: int, десятковий/hex-рядок або встановлений аліас self, backpack, lasttarget, lastobject або ім'я AddObject. Це не graphic/type.

## Повернене значення

string у форматі "імя HP/MaxHP". Наприклад "Raven 75/100". Для невідомого об'єкта зазвичай " 0/0" з початковим пробілом. Це текст, а не структура, bool чи відкритий статус-гамп.

## Поведінка

- Читаються GetName/GetHP/GetMaxHP без запиту на оновлення. Не розбирайте текст за пробілом для отримання ID або HP: ім'я може містити пробіли, використовуйте для чисел окремі getter-команди.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Показати своє здоров'я – прямий скрипт

**Параметри та порядок виконання:**

- ObjID = self - поточний персонаж.
- Print показує готовий текст у журналі.

```csharp
UO.Print(UO.GetPlayerStatusText("self"));
```

### 2. Перевірити ціль перед показом – функція сценарію

**Параметри та порядок виконання:**

- ObjID=serial останньої мети.
- Exists запобігає виведенню невідомого об’єкта, наприклад 0/0.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        UO.Print(UO.GetPlayerStatusText(target));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Зберегти два знімки – клас сценарію

**Параметри та порядок виконання:**

- 500 — мілісекунди між читаннями.
- Порівнюється текст імені/HP, а не всі характеристики персонажа.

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
        var before = UO.GetPlayerStatusText("self");
        await Delay(500);
        var after = UO.GetPlayerStatusText("self");
        if (Truth(before != after))
        {
            UO.Print(after);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
