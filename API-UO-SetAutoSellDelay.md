[Українська](API-UO-SetAutoSellDelay) · [Русский](RU-API-UO-SetAutoSellDelay) · [English](EN-API-UO-SetAutoSellDelay) · [Deutsch](DE-API-UO-SetAutoSellDelay) · [Français](FR-API-UO-SetAutoSellDelay) · [Italiano](IT-API-UO-SetAutoSellDelay) · [Español](ES-API-UO-SetAutoSellDelay) · [繁體中文](ZH-TW-API-UO-SetAutoSellDelay) · [日本語](JA-API-UO-SetAutoSellDelay) · [한국어](KO-API-UO-SetAutoSellDelay)

# UO.SetAutoSellDelay

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.SetAutoSellDelay(object? arg0);
```

Встановлює затримку автоматичного продажу та зберігає поточний профіль.

## Параметри

- `Value` — Обов'язкова кількість мілісекунд. Негативне значення обмежується ?0?, значення більше ?65535? — числом ?65535?. 0 відключає додаткову затримку, але не відключає саму автоматичну торгівлю.

## Повернене значення

void - немає значення, що повертається. Викликайте окремим рядком, потім використовуйте GetAutoSellDelay() для читання чинного налаштування. За відсутності профілю setter нічого не зберігає; getter у цьому стані дає стандартні 3 мс.

## Поведінка

- Настройка загальна для поточного профілю: зміни в іншому скрипті або UI помітні при наступному читанні. Нуль — настройка, що діє, не ознака відсутності даних і не привід повертати старий кеш скрипта.
- Значення за умовчанням - 3 мс. Після надсилання автоматичної операції менеджер задає час наступної дозволеної операції. Списки вендора, що прийшли раніше, не обробляються цим проходом; getter не запускає очікування і сам не надсилає купівлю/продаж.
- Це не затримка MassMove, Drag/Drop чи ручної торгівлі. Нове значення застосовується під час планування наступної затримки; вже призначений момент не перераховується.
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Встановити інтервал 350 мс - прямий скрипт

**Параметри та порядок виконання:**

- Value=350 — мілісекунди між дозволеними автоматичними операціями.
- Налаштування зберігається у поточному профілі та видно іншим скриптам.

```csharp
UO.SetAutoSellDelay(350);
UO.Print(Convert.ToString(UO.GetAutoSellDelay()));
```

### 2. Прибрати додаткову затримку – функція сценарію

**Параметри та порядок виконання:**

- Value=0 має самостійний зміст; не підміняється попереднім ненульовим значенням.
- Змінюється лише затримка. Правила, списки та загальний вимикач автоматичної торгівлі задаються окремо.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetAutoSellDelay(0);
    var actual = UO.GetAutoSellDelay();
    if (Truth(actual == 0))
    {
        UO.Print("Delay disabled");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Застосувати розраховане значення – клас сценарію

**Параметри та порядок виконання:**

- requested=70000 перевищує максимум. applied читає профіль після обмеження setter.
- При завантаженому профілі вийде 65535. Для повернення до стандартної затримки явно викличте setter з 3.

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
        var requested = 70000;
        UO.SetAutoSellDelay(requested);
        var applied = UO.GetAutoSellDelay();
        UO.Print("Requested: " + Convert.ToString(requested));
        UO.Print("Applied: " + Convert.ToString(applied));
        return null;
    }
}
```
