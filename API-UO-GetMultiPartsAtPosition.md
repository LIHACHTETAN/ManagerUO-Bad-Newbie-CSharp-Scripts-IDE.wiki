[Українська](API-UO-GetMultiPartsAtPosition) · [Русский](RU-API-UO-GetMultiPartsAtPosition) · [English](EN-API-UO-GetMultiPartsAtPosition) · [Deutsch](DE-API-UO-GetMultiPartsAtPosition) · [Français](FR-API-UO-GetMultiPartsAtPosition) · [Italiano](IT-API-UO-GetMultiPartsAtPosition) · [Español](ES-API-UO-GetMultiPartsAtPosition) · [繁體中文](ZH-TW-API-UO-GetMultiPartsAtPosition) · [日本語](JA-API-UO-GetMultiPartsAtPosition) · [한국어](KO-API-UO-GetMultiPartsAtPosition)

# UO.GetMultiPartsAtPosition

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.GetMultiPartsAtPosition(object? arg0, object? arg1);
```

Читає компоненти будинків у зазначеній світовій клітині.

## Параметри

- `X` — Світова координата X клітинки поточної карти, не зміщення всередині будинку.
- `Y` - Світова координата Y клітини. Повертаються компоненти всіх завантажених будинків у цій клітині, всіх висотах Z.

## Повернене значення

Array<Array<int>>. Кожен рядок містить 9 полів: [0] graphic/type компоненти, [1] hue, [2] світовий X, [3] світовий Y, [4] світовий Z, [5] multiOffsetX - Зміщення X від multi, [6] multiOffsetY - Зміщення Y, [7] multiOffsetZ - Зміщення Z, [8] multiSerial — serial вдома. Немає компонентів - порожній Array. Graphic не є ID; в окремих статичних компонентів тут немає власного serial.

## Поведінка

- Читаються дані, які вже завантажені клієнтом. Команда не відкриває контейнер, не переміщає предмети та не завантажує об'єкти з усього сервера.
- Array - масив з індексами від 0. Зберігайте його у var, перевіряйте ArrayLength перед доступом. Елементи можуть зникнути зі світу після зйомки: перед дією перевіряйте Exists(serial).
- Повертаються відомі, не видалені компоненти HouseManager. Окрема статика карти та land до цього списку не входять. Рядки є знімком; фіксований порядок або сортування за Z не обіцяються.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Порахувати компоненти – прямий скрипт

**Параметри та порядок виконання:**

- X/Y - поточна позиція персонажа.
- Довжина - число компонентів, не їх висота і не число будинків.

```csharp
var parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
UO.Print(Convert.ToString(ArrayLength(parts)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Прочитати graphic та положення першої компоненти – функція сценарію

**Параметри та порядок виконання:**

- parts[0] - перший рядок масиву. Її [0] - type, [2]/[3]/[4] - світові X/Y/Z.
- Індекси [5]/[6]/[7] натомість містять відносні зміщення.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
    if (Truth(ArrayLength(parts) > 0))
    {
        var part = parts[0];
        UO.Print("Type: 0x" + Hex(part[0]));
        UO.Print(Convert.ToString(part[2]) + "," + Convert.ToString(part[3]) + "," + Convert.ToString(part[4]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Обійти компоненти та вивести власників – клас сценарію

**Параметри та порядок виконання:**

- [8] - serial будинку, [7] - усунення Z компоненти.
- Не передавайте part[0] у команду, що очікує serial вдома: це graphic окремої компоненти.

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
        var parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
        var i = 0;
        while (Truth(i < ArrayLength(parts)))
        {
            var part = parts[i];
            UO.Print("Multi: 0x" + Hex(part[8]) + ", offset Z: " + Convert.ToString(part[7]));
            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
