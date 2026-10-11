[Українська](API-UO-GetTileHeight) · [Русский](RU-API-UO-GetTileHeight) · [English](EN-API-UO-GetTileHeight) · [Deutsch](DE-API-UO-GetTileHeight) · [Français](FR-API-UO-GetTileHeight) · [Italiano](IT-API-UO-GetTileHeight) · [Español](ES-API-UO-GetTileHeight) · [繁體中文](ZH-TW-API-UO-GetTileHeight) · [日本語](JA-API-UO-GetTileHeight) · [한국어](KO-API-UO-GetTileHeight)

# UO.GetTileHeight

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.GetTileHeight(object? arg0, object? arg1);
```

Читає висоту graphic із запису tiledata.

## Параметри

- `group` - 0 - таблиця землі (land); 1 - таблиця статичних graphic. Реалізація вважає будь-яку ненульову групу другою таблицею; використовуйте 0 або 1.
- `tileId` — Graphic/type запису в tiledata, зазвичай ціле 0…65535. Це не serial предмет та не індекс статики всередині клітини.

## Повернене значення

int - висота графіки в одиницях Z з tiledata. Це розмір графіки по висоті, а чи не світова координата її підстави Z. Для землі, відсутньої записи чи нульової висоти повертається 0. Висота сама собою не доводить прохідність.

## Поведінка

- Ця команда читає довідковий запис graphic; координати світу не потрібні. group=0 і group=1 вибирають різні таблиці навіть за однакового tileId.
- Властивість читається з даних graphic, а чи не з поточного стану конкретного предмета.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прочитати властивість відомого static graphic - прямий скрипт

**Параметри та порядок виконання:**

- group=1 вибирає static tiledata; tileId=0x0CCA - graphic дерева.
- value містить результат, описаний у розділі "Повертає"; його сенс не збігається з serial.

```csharp
var value = UO.GetTileHeight(1, 0x0CCA);
UO.Print("Tiledata height: " + Convert.ToString(value));
```

### 2. Прочитати властивість graphic знайденого предмета – функція сценарію

**Параметри та порядок виконання:**

- FindType повертає serial. GetType перетворює його на числовий graphic.
- group=1 використовується для предметів; у tileId передається graphic, не item.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileHeight(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Прочитати властивість землі під персонажем - клас сценарію

**Параметри та порядок виконання:**

- Перші два аргументи GetLandscapeTile - поточні світові X/Y; третій – поточна карта.
- land[0] містить graphic землі. group=0 вибирає land tiledata. Для GetTileLayer/GetTileHeight земля дає 0.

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
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileHeight(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
