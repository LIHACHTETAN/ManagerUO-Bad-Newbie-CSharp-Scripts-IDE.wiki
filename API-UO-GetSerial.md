[Українська](API-UO-GetSerial) · [Русский](RU-API-UO-GetSerial) · [English](EN-API-UO-GetSerial) · [Deutsch](DE-API-UO-GetSerial) · [Français](FR-API-UO-GetSerial) · [Italiano](IT-API-UO-GetSerial) · [Español](ES-API-UO-GetSerial) · [繁體中文](ZH-TW-API-UO-GetSerial) · [日本語](JA-API-UO-GetSerial) · [한국어](KO-API-UO-GetSerial)

# UO.GetSerial

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
string UO.GetSerial();
string UO.GetSerial(object? arg0);
```

Дозволяє ім'я об'єкта в його serial і форматує serial як hex-рядок.

## Параметри

- `id` — Необов'язковий рядок: стандартний аліас, ім'я AddObject або числовий текст (десятковий/hex). Без аргументу використовується serial поточного персонажа.

## Повернене значення

string виду "0x40001234" - унікальний serial/ID об'єкта, вісім hex-цифр після 0x. Не дозволене ім'я дає "0x00000000". Це не type. Числовий текст форматується, навіть якщо такий об'єкт не завантажений; GetSerial сам по собі не перевіряє Exists.

## Поведінка

- Імена аліасів читаються з поточного стану скрипта/клієнта. Збережений рядок serial не змінюється автоматично, якщо аліас згодом вказує на інший об'єкт.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Отримати ID свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Параметрів немає, вибрано self.
- serial - hex-рядок. Значення 0x00000000 означає відсутність serial персонажа.

```csharp
var serial = UO.GetSerial();
UO.Print(serial);
```

### 2. Безпечно використовувати останнє обране ім'я – функція сценарію

**Параметри та порядок виконання:**

- id="lasttarget" дозволяється у serial останньої мети.
- Exists перевіряє наявність об'єкта, GetName читає його відоме ім'я клієнта.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var serial = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(serial)))
    {
        UO.Print(UO.GetName(serial));
    }
    else
    {
        UO.Print("Target is not loaded");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Порівняти числові уявлення - клас сценарію

**Параметри та порядок виконання:**

- id - рядок з десятковим serial 1073746484.
- Результат 0x40001234 показує форматування. Це приклад числа; він не створює об’єкт і не гарантує його наявність.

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
        var serial = UO.GetSerial("1073746484");
        UO.Print(serial);
        return null;
    }
}
```
