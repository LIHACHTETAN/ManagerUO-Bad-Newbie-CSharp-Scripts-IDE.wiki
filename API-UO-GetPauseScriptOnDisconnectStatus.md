[Українська](API-UO-GetPauseScriptOnDisconnectStatus) · [Русский](RU-API-UO-GetPauseScriptOnDisconnectStatus) · [English](EN-API-UO-GetPauseScriptOnDisconnectStatus) · [Deutsch](DE-API-UO-GetPauseScriptOnDisconnectStatus) · [Français](FR-API-UO-GetPauseScriptOnDisconnectStatus) · [Italiano](IT-API-UO-GetPauseScriptOnDisconnectStatus) · [Español](ES-API-UO-GetPauseScriptOnDisconnectStatus) · [繁體中文](ZH-TW-API-UO-GetPauseScriptOnDisconnectStatus) · [日本語](JA-API-UO-GetPauseScriptOnDisconnectStatus) · [한국어](KO-API-UO-GetPauseScriptOnDisconnectStatus)

# UO.GetPauseScriptOnDisconnectStatus

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.GetPauseScriptOnDisconnectStatus();
```

Читає налаштування паузи скриптів при вимкненні менеджера.

## Параметри

Параметрів немає.

## Повернене значення

int 1 — PauseScriptsOnDisconnect включений; 0 — вимкнено.

## Поведінка

- Читає прапор менеджера, що не поточну паузу окремого скрипта. Сам виклик не ставить та не знімає паузу.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прочитати налаштування — прямий скрипт

**Параметри та порядок виконання:**

- Значення визначає налаштування менеджера.

```csharp
var enabled = UO.GetPauseScriptOnDisconnectStatus();
UO.Print(Convert.ToString(enabled));
```

### 2. Окремо перевірити з'єднання – функція сценарію

**Параметри та порядок виконання:**

- Прапор налаштування та з'єднання читаються незалежно.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var pauseOnDisconnect = UO.GetPauseScriptOnDisconnectStatus();
    var online = UO.Connected();
    UO.Print(Convert.ToString(pauseOnDisconnect) + " " + Convert.ToString(online));
    return null;
}
```

### 3. Зберегти значення – клас сценарію

**Параметри та порядок виконання:**

- Змінна містить знімок налаштування на момент читання.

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
        var saved = UO.GetPauseScriptOnDisconnectStatus();
        await Delay(100);
        UO.Print(Convert.ToString(saved));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
