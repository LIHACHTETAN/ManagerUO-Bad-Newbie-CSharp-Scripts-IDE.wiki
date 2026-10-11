[Українська](API-UO-SetGlobal) · [Русский](RU-API-UO-SetGlobal) · [English](EN-API-UO-SetGlobal) · [Deutsch](DE-API-UO-SetGlobal) · [Français](FR-API-UO-SetGlobal) · [Italiano](IT-API-UO-SetGlobal) · [Español](ES-API-UO-SetGlobal) · [繁體中文](ZH-TW-API-UO-SetGlobal) · [日本語](JA-API-UO-SetGlobal) · [한국어](KO-API-UO-SetGlobal)

# UO.SetGlobal

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.SetGlobal(object? arg0, object? arg1);
void UO.SetGlobal(object? arg0, object? arg1, object? arg2);
```

Записывает именованную настройку скрипта для последующего чтения через UO.GetGlobal. Повторная запись заменяет значение того же ключа.

## Параметры

- `name` — Имя в короткой форме. Регистр важен: "Loot" и "loot" — разные ключи. Это не путь к файлу.
- `GlobalRegion` — GlobalRegion — пользовательская метка области, VarName — имя внутри неё; оба преобразуются в строки. В этой форме регистр обеих частей не важен. Метки 0 и 1 допустимы, но НЕ включают обмен между профилями и НЕ выбирают серверное хранилище. Не используйте управляющий разделитель U+001F в этих именах.
- `VarName` — GlobalRegion — пользовательская метка области, VarName — имя внутри неё; оба преобразуются в строки. В этой форме регистр обеих частей не важен. Метки 0 и 1 допустимы, но НЕ включают обмен между профилями и НЕ выбирают серверное хранилище. Не используйте управляющий разделитель U+001F в этих именах.

## Возвращает

void — возвращаемого значения нет. Вызывайте отдельной строкой, без присваивания результата и сравнения с true.

## Поведение

- Короткая форма и форма с регионом — два независимых хранилища в текущем состоянии runtime. SetGlobal("x", value) не записывает в GetGlobal(0, "x"). Снимок состояния включает оба хранилища, однако сам вызов не сохраняет файл: запись на диск выполняет механизм сохранения профиля. Другой профиль не получает эти значения автоматически. Глобальные var/объявление переменной и GList — отдельные механизмы.
- Сохранённые "N/A" (короткая форма) и "" (форма с регионом) неотличимы от отсутствия по одному GetGlobal. Для настроек выбирайте допустимые значения, отличные от маркера отсутствия, либо заведите отдельный ключ наличия. Сначала проверяйте строку, затем преобразуйте число.
- [UO.GetGlobal](RU-API-UO-GetGlobal) · [UO.SetGlobal](RU-API-UO-SetGlobal) · [UO.GListGet](RU-API-UO-GListGet)
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. SetGlobal — 1 — прямой скрипт

**Параметры и ход выполнения:**

- Задержка: manual.delay — имя; 350/600 — миллисекунды. GetGlobal читает строку, IsNumeric проверяет её перед Val. UO.Wait приостанавливает только этот скрипт. Пример не меняет скорость сети.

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

### 2. SetGlobal — 2 — функция сценария

**Параметры и ход выполнения:**

- Режим: manual и gather — разные метки области; mode — ключ. Чтение MANUAL/MODE находит manual/mode. Только режим hide вызывает навык Hiding; сам SetGlobal ничего в игре не выполняет.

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

### 3. SetGlobal — 3 — класс сценария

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
