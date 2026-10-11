[Українська](API-UO-CountGround) · [Русский](RU-API-UO-CountGround) · [English](EN-API-UO-CountGround) · [Deutsch](DE-API-UO-CountGround) · [Français](FR-API-UO-CountGround) · [Italiano](IT-API-UO-CountGround) · [Español](ES-API-UO-CountGround) · [繁體中文](ZH-TW-API-UO-CountGround) · [日本語](JA-API-UO-CountGround) · [한국어](KO-API-UO-CountGround)

# UO.CountGround

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.CountGround(object? arg0);
int UO.CountGround(object? arg0, object? arg1);
```

Виконує пошук та підсумовує одиниці знайдених предметів.

## Параметри

- `type` — Graphic/type предмета (наприклад 0x0EED), не serial. -1 або 0xFFFF - будь-який type.
- `ObjType` — Graphic/type предмета (наприклад 0x0EED), не serial. -1 або 0xFFFF - будь-який type.
- `color` - Hue предмета; -1 або 0xFFFF - будь-який колір. У Count(type) і CountGround(type) за замовчуванням -1.
- `Color` - Hue предмета; -1 або 0xFFFF - будь-який колір. У Count(type) і CountGround(type) за замовчуванням -1.

## Повернене значення

int - сума max (1, Amount) знайдених предметів; кожен Mobile додає 1. 0 без збігів. Це число одиниць, не число стопок. Одночасно оновлюються "FindItem", "FindCount", "FindFullQuantity" і "GetFoundItems".

## Поведінка

- Count з одним або двома аргументами шукає належать self предмети, включаючи екіпірування та вкладені сумки. CountGround завжди шукає землю, включаючи відповідні Mobile, але виключаючи self.
- Count(type,color,serial) обходить вкладені сумки, CountEx(type,color,serial) — лише прямий вміст. Обмеження FindDistance/FindVertical застосовуються до землі; Ignore застосовується до знайдених об'єктів.
- Результат залежить від отриманого вмісту контейнерів. Автоматичного відкриття та серверного запиту повного інвентарю немає.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Порахувати одиниці золота - прямий скрипт

**Параметри та порядок виконання:**

- type=0x0EED, color=-1. Область - земля поруч із персонажем.
- Один фут від 1000 dast одиниць=1000, а не 1.

```csharp
var units = UO.CountGround(0x0EED, -1);
UO.Print("Units: " + Convert.ToString(units));
```

### 2. Показати одиниці та кількість об'єктів окремо — функція сценарію

**Параметри та порядок виконання:**

- FindCount читається відразу після Count, до іншого пошуку.
- Дві стоси по 50 дають 2 items і 100 units.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var units = UO.CountGround(0x0EED, -1);
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

### 3. Продовжувати лише за достатньої кількості — клас сценарію

**Параметри та порядок виконання:**

- 100 - поріг одиниць у цьому прикладі.
- Це перевірка знімка даних, не резервування предметів. Між перевіркою та перенесенням кількість може змінитися.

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
        var units = UO.CountGround(0x0EED, -1);
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
