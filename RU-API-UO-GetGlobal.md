[Українська](API-UO-GetGlobal) · [Русский](RU-API-UO-GetGlobal) · [English](EN-API-UO-GetGlobal) · [Deutsch](DE-API-UO-GetGlobal) · [Français](FR-API-UO-GetGlobal) · [Italiano](IT-API-UO-GetGlobal) · [Español](ES-API-UO-GetGlobal) · [繁體中文](ZH-TW-API-UO-GetGlobal) · [日本語](JA-API-UO-GetGlobal) · [한국어](KO-API-UO-GetGlobal)

# UO.GetGlobal

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
string UO.GetGlobal(object? arg0);
dynamic UO.GetGlobal(object? arg0, object? arg1);
```

## Параметры

- `name` — Имя в короткой форме. Регистр важен: "Loot" и "loot" — разные ключи. Это не путь к файлу.
- `GlobalRegion` — GlobalRegion — пользовательская метка области, VarName — имя внутри неё; оба преобразуются в строки. В этой форме регистр обеих частей не важен. Метки 0 и 1 допустимы, но НЕ включают обмен между профилями и НЕ выбирают серверное хранилище. Не используйте управляющий разделитель U+001F в этих именах.
- `VarName` — GlobalRegion — пользовательская метка области, VarName — имя внутри неё; оба преобразуются в строки. В этой форме регистр обеих частей не важен. Метки 0 и 1 допустимы, но НЕ включают обмен между профилями и НЕ выбирают серверное хранилище. Не используйте управляющий разделитель U+001F в этих именах.

## Возвращает

Всегда string: GetGlobal(name) возвращает сохранённую строку или "N/A", если ключ отсутствует. GetGlobal(GlobalRegion, VarName) фактически возвращает строку или "" при отсутствии, хотя зарегистрирована как object?. Это не bool и не автоматически восстановленное число.

## Поведение

- Короткая форма и форма с регионом — два независимых хранилища в текущем состоянии runtime. SetGlobal("x", value) не записывает в GetGlobal(0, "x"). Снимок состояния включает оба хранилища, однако сам вызов не сохраняет файл: запись на диск выполняет механизм сохранения профиля. Другой профиль не получает эти значения автоматически. Глобальные var/объявление переменной и GList — отдельные механизмы.
- Сохранённые "N/A" (короткая форма) и "" (форма с регионом) неотличимы от отсутствия по одному GetGlobal. Для настроек выбирайте допустимые значения, отличные от маркера отсутствия, либо заведите отдельный ключ наличия. Сначала проверяйте строку, затем преобразуйте число.
- [UO.GetGlobal](RU-API-UO-GetGlobal) · [UO.SetGlobal](RU-API-UO-SetGlobal) · [UO.GListGet](RU-API-UO-GListGet)

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. GetGlobal — 1 — прямой скрипт

**Параметры и ход выполнения:**

- Задержка: manual.delay — имя; 350/600 — миллисекунды. GetGlobal читает строку, IsNumeric проверяет её перед Val. UO.Wait приостанавливает только этот скрипт. Пример не меняет скорость сети.

```csharp
var text = UO.GetGlobal("manual.delay");
var delayMs = 350;
if (Truth(text != "N/A") && Truth(IsNumeric(text)))
{
    var parsed = Val(text);
    if (Truth(parsed >= 50) && Truth(parsed <= 5000))
    {
        delayMs = checked((int)parsed);
    }
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

### 2. GetGlobal — 2 — функция сценария

**Параметры и ход выполнения:**

- Режим: manual и gather — разные метки области; mode — ключ. Чтение MANUAL/MODE находит manual/mode. Только режим hide вызывает навык Hiding; сам SetGlobal ничего в игре не выполняет.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetGlobal("manual", "mode", "hide");
    UO.SetGlobal("gather", "mode", "idle");
    var mode = UO.GetGlobal("MANUAL", "MODE");
    if (Truth(mode == "hide"))
    {
        UO.UseSkill("Hiding");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. GetGlobal — 3 — класс сценария

**Параметры и ход выполнения:**

- ReadDelay(name, fallback) показана целиком: возвращает запасные 350 мс при отсутствующей, нечисловой или выходящей за диапазон 50–5000 настройке. Цикл ограничен тремя попытками ожидания, не бесконечный.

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
