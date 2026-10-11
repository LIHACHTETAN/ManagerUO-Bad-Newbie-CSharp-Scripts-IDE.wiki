[Українська](API-UO-SetGlobal) · [Русский](RU-API-UO-SetGlobal) · [English](EN-API-UO-SetGlobal) · [Deutsch](DE-API-UO-SetGlobal) · [Français](FR-API-UO-SetGlobal) · [Italiano](IT-API-UO-SetGlobal) · [Español](ES-API-UO-SetGlobal) · [繁體中文](ZH-TW-API-UO-SetGlobal) · [日本語](JA-API-UO-SetGlobal) · [한국어](KO-API-UO-SetGlobal)

# UO.SetGlobal

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.SetGlobal(object? arg0, object? arg1);
void UO.SetGlobal(object? arg0, object? arg1, object? arg2);
```

Записує іменоване налаштування скрипта для подальшого читання через UO.GetGlobal. Повторний запис замінює значення того самого ключа.

## Параметри

- `name` - Ім'я в короткій формі. Регістр важливий: "Loot" та "loot" - різні ключі. Це не шлях до файлу.
- `GlobalRegion` - GlobalRegion - користувальницька мітка області, VarName - ім'я всередині неї; обидва перетворюються на рядки. У цій формі регістр обох частин не є важливим. Мітки 0 та 1 допустимі, але НЕ включають обмін між профілями та НЕ вибирають серверне сховище. Не використовуйте роздільник U+001F у цих іменах.
- `VarName` - GlobalRegion - користувальницька мітка області, VarName - ім'я всередині неї; обидва перетворюються на рядки. У цій формі регістр обох частин не є важливим. Мітки 0 та 1 допустимі, але НЕ включають обмін між профілями та НЕ вибирають серверне сховище. Не використовуйте роздільник U+001F у цих іменах.

## Повернене значення

void — значення, що повертається, немає. Викликайте окремим рядком, без надання результату та порівняння з true.

## Поведінка

- Коротка форма та форма з регіоном — два незалежні сховища у поточному стані runtime. SetGlobal("x", value) не записує в GetGlobal(0, "x"). Знімок стану включає обидва сховища, однак сам виклик не зберігає файл: запис на диск виконує механізм збереження профілю. Інший профіль не одержує ці значення автоматично. Глобальні var/оголошення змінної та GList - окремі механізми.
- Збережені "N/A" (коротка форма) та "" (форма з регіоном) не відрізняються від відсутності по одному GetGlobal. Для налаштувань виберіть допустимі значення, відмінні від маркера відсутності, або заведіть окремий ключ наявності. Спочатку перевіряйте рядок, а потім перетворіть число.
- [UO.GetGlobal](API-UO-GetGlobal) · [UO.SetGlobal](API-UO-SetGlobal) · [UO.GListGet](API-UO-GListGet)
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. SetGlobal - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Затримка: manual.delay - ім'я; 350/600 - мілісекунди. GetGlobal читає рядок, IsNumeric перевіряє його перед Val. UO.Wait призупиняє лише цей скрипт. Приклад не змінює швидкість мережі.

```csharp
UO.SetGlobal("manual.delay", 350);
UO.SetGlobal("manual.delay", 600);
var text = UO.GetGlobal("manual.delay");
if (Truth(IsNumeric(text)))
{
    await Delay(Val(text));
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

### 2. SetGlobal — 2 — функція сценарію

**Параметри та порядок виконання:**

- Режим: manual та gather - різні мітки області; mode – ключ. Читання MANUAL/MODE знаходить manual/mode. Тільки режим hide викликає навичку Hiding; сам SetGlobal нічого у грі не виконує.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetGlobal("manual", "mode", "idle");
    UO.SetGlobal("gather", "mode", "hide");
    UO.SetGlobal("MANUAL", "MODE", "hide");
    if (Truth(UO.GetGlobal("manual", "mode") == "hide"))
    {
        UO.UseSkill("Hiding");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. SetGlobal - 3 - клас сценарію

**Параметри та порядок виконання:**

- ReadDelay(name, fallback) показана цілком: повертає запасні 350 мс за відсутнього, нечислового або вихідного за діапазон 50–5000 налаштування. Цикл обмежений трьома спробами очікування, нескінченний.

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
        UO.SetGlobal("manual.delay", "invalid");
        for (int attempt = (int)(1); attempt <= 3; attempt += (int)(1))
        {
            await Delay(ReadDelay("manual.delay", 350));
        }

        return null;
    }

    dynamic ReadDelay(dynamic name, dynamic fallback)
    {
        var text = UO.GetGlobal(name);
        if (Truth(text == "N/A"))
        {
            return fallback;
        }

        if (!(Truth(IsNumeric(text))))
        {
            return fallback;
        }

        var value = Val(text);
        if (Truth(value < 50) || Truth(value > 5000))
        {
            return fallback;
        }

        return value;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```
