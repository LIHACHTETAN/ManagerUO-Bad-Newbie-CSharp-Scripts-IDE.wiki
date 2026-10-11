[Українська](API-UO-GetAutoSellDelay) · [Русский](RU-API-UO-GetAutoSellDelay) · [English](EN-API-UO-GetAutoSellDelay) · [Deutsch](DE-API-UO-GetAutoSellDelay) · [Français](FR-API-UO-GetAutoSellDelay) · [Italiano](IT-API-UO-GetAutoSellDelay) · [Español](ES-API-UO-GetAutoSellDelay) · [繁體中文](ZH-TW-API-UO-GetAutoSellDelay) · [日本語](JA-API-UO-GetAutoSellDelay) · [한국어](KO-API-UO-GetAutoSellDelay)

# UO.GetAutoSellDelay

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.GetAutoSellDelay();
```

Читає поточну затримку автоматичного продажу із профілю клієнта.

## Параметри

Параметрів немає.

## Повернене значення

int — поточна затримка у мілісекундах. Значення записані setter обмежені 0…65535. 0 означає відсутність додаткової затримки; це помилка. За відсутності завантаженого профілю повертається 3. Читання не повертає кількість товарів та не підтверджує угоду.

## Поведінка

- Настройка загальна для поточного профілю: зміни в іншому скрипті або UI помітні при наступному читанні. Нуль — настройка, що діє, не ознака відсутності даних і не привід повертати старий кеш скрипта.
- Значення за умовчанням - 3 мс. Після надсилання автоматичної операції менеджер задає час наступної дозволеної операції. Списки вендора, що прийшли раніше, не обробляються цим проходом; getter не запускає очікування і сам не надсилає купівлю/продаж.
- Це не затримка MassMove, Drag/Drop чи ручної торгівлі. Нове значення застосовується під час планування наступної затримки; вже призначений момент не перераховується.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Вивести діючу затримку - прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає. delay - час у мілісекундах.
- Значення відображає профіль на момент дзвінка. Збережена var пізніше сама не оновиться.

```csharp
var delay = UO.GetAutoSellDelay();
UO.Print("Delay ms: " + Convert.ToString(delay));
```

### 2. Змінити налаштування та прочитати обмежене значення – функція сценарію

**Параметри та порядок виконання:**

- setter отримує 70000 мс; допустимий максимум - 65535. Приклад змінює налаштування профілю.
- actual повинен містити 65535 при завантаженому профілі. Getter повертає фактичне обмежене значення, а чи не вихідний аргумент 70000.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetAutoSellDelay(70000);
    var actual = UO.GetAutoSellDelay();
    UO.Print(Convert.ToString(actual));
    return null;
}
```

### 3. Розрізнити нульову та ненульову затримку – клас сценарію

**Параметри та порядок виконання:**

- Нуль перевіряється явно. Цей приклад не змінює профіль.
- Нульова затримка не означає, що операцію було виконано. Для результату операції перевіряйте ігрові об'єкти.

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
        var current = UO.GetAutoSellDelay();
        if (Truth(current == 0))
        {
            UO.Print("No additional delay");
        }
        else
        {
            UO.Print("Delay: " + Convert.ToString(current) + " ms");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
