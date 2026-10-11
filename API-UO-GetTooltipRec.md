[Українська](API-UO-GetTooltipRec) · [Русский](RU-API-UO-GetTooltipRec) · [English](EN-API-UO-GetTooltipRec) · [Deutsch](DE-API-UO-GetTooltipRec) · [Français](FR-API-UO-GetTooltipRec) · [Italiano](IT-API-UO-GetTooltipRec) · [Español](ES-API-UO-GetTooltipRec) · [繁體中文](ZH-TW-API-UO-GetTooltipRec) · [日本語](JA-API-UO-GetTooltipRec) · [한국어](KO-API-UO-GetTooltipRec)

# UO.GetTooltipRec

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.GetTooltipRec(object? arg0);
```

Читає структуровані властивості: cliloc ID та параметри кожного запису OPL.

## Параметри

- `ObjID` — Обов'язковий serial/ID об'єкта, не type і не cliloc. Допускається int, десятковий/hex-рядок, self, backpack, lasttarget, finditem або ім'я AddObject. 0 означає відсутність об'єкта.

## Повернене значення

Array - окремий знімок рядків властивостей. Кожен рядок дорівнює [clilocID:int, parameters:Array<string>]. rows[i][0] - номер локалізованого повідомлення, rows[i][1] - масив параметрів. ArrayLength(rows) - кількість властивостей; ArrayLength(parameters) — кількість параметрів однієї властивості. Порожній масив при ObjID = 0 або відсутності отриманих записів. Це не список ID предметів та не готовий текст.

## Поведінка

- Запис із кешу повертається одразу. За відсутності OPL запитуються властивості з очікуванням до 120 мс; скасування процедури перериває очікування. Відома порожня OPL не викликає очікування.
- Початкові службові табуляції пропускаються як у ClilocLoader. Порожні внутрішні характеристики зберігають позиції; число зберігається рядком для подальшої локалізації. Невідомі параметри дають порожній масив.
- Зміна поверненого масиву не змінює кеш клієнта. Для тексту використовуйте GetTooltip/GetCliloc; для перекладу одного рядка - GetClilocByID(clilocID, parameters).

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Подивитись номери всіх властивостей — прямий скрипт

**Параметри та порядок виконання:**

- ObjID=lasttarget – об'єкт. rows містить властивості, i - індекс від 0. row[0] є cliloc, а не serial.
- Цикл не виконується для пустого масиву. Кожен запис обробляється один раз.

```csharp
var rows = UO.GetTooltipRec("lasttarget");
var i = 0;
while (Truth(i < ArrayLength(rows)))
{
    var row = rows[i];
    UO.Print("Cliloc: " + Convert.ToString(row[0]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Переклад кожного запису з його параметрами - функція сценарію

**Параметри та порядок виконання:**

- GetClilocByID отримує clilocID=row[0] та масив підстановок=row[1].
- Параметри зберігають порядок. Не передавайте весь ряд замість масиву параметрів.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var rows = UO.GetTooltipRec("lasttarget");
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        var text = UO.GetClilocByID(row[0], row[1]);
        UO.Print(text);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Отримати числовий параметр відомої властивості – клас сценарію

**Параметри та порядок виконання:**

- wanted - приклад ID властивості; замініть потрібним cliloc. args[0] - перший параметр, вихідний string.
- Перед Val перевіряються число параметрів та числовий формат. Параметр може бути текстом або посиланням #cliloc.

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
        var rows = UO.GetTooltipRec("lasttarget");
        var wanted = 1060401;
        var i = 0;
        while (Truth(i < ArrayLength(rows)))
        {
            var row = rows[i];
            var args = row[1];
            if (Truth(row[0] == wanted) && Truth(ArrayLength(args) > 0))
            {
                if (Truth(IsNumeric(args[0])))
                {
                    UO.Print("Value: " + Convert.ToString(Val(args[0])));
                }
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```
