[Українська](API-UO-SetPauseScriptOnDisconnectStatus) · [Русский](RU-API-UO-SetPauseScriptOnDisconnectStatus) · [English](EN-API-UO-SetPauseScriptOnDisconnectStatus) · [Deutsch](DE-API-UO-SetPauseScriptOnDisconnectStatus) · [Français](FR-API-UO-SetPauseScriptOnDisconnectStatus) · [Italiano](IT-API-UO-SetPauseScriptOnDisconnectStatus) · [Español](ES-API-UO-SetPauseScriptOnDisconnectStatus) · [繁體中文](ZH-TW-API-UO-SetPauseScriptOnDisconnectStatus) · [日本語](JA-API-UO-SetPauseScriptOnDisconnectStatus) · [한국어](KO-API-UO-SetPauseScriptOnDisconnectStatus)

# UO.SetPauseScriptOnDisconnectStatus

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.SetPauseScriptOnDisconnectStatus(object? arg0);
```

Меняет правило паузы скриптов при потере соединения.

## Параметры

- `Value` — 0 выключает; любое ненулевое целое включает.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- SetPauseScriptOnDisconnectStatus задаёт _manager.PauseScriptsOnDisconnect = enabled != 0. Уже запущенные скрипты не получают здесь команду PauseResumeScript.
- Меняет настройку клиента. Значение не является результатом проверки соединения и не подтверждает обработку сервером.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Меняет правило паузы скриптов при потере соединения.

```csharp
UO.SetPauseScriptOnDisconnectStatus(1);
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- SetPauseScriptOnDisconnectStatus задаёт _manager.PauseScriptsOnDisconnect = enabled != 0. Уже запущенные скрипты не получают здесь команду PauseResumeScript.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetPauseScriptOnDisconnectStatus(0);
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Меняет настройку клиента. Значение не является результатом проверки соединения и не подтверждает обработку сервером.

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
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.SetPauseScriptOnDisconnectStatus(mode);
    }
}
```
