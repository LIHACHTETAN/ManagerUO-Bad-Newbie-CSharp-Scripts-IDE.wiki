[Українська](API-UO-ShutdownWindows) · [Русский](RU-API-UO-ShutdownWindows) · [English](EN-API-UO-ShutdownWindows) · [Deutsch](DE-API-UO-ShutdownWindows) · [Français](FR-API-UO-ShutdownWindows) · [Italiano](IT-API-UO-ShutdownWindows) · [Español](ES-API-UO-ShutdownWindows) · [繁體中文](ZH-TW-API-UO-ShutdownWindows) · [日本語](JA-API-UO-ShutdownWindows) · [한국어](KO-API-UO-ShutdownWindows)

# UO.ShutdownWindows

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.ShutdownWindows(object? arg0);
```

Всегда отклоняет попытку выключения Windows из скрипта.

## Параметры

- `state` — Legacy-аргумент сохранён в сигнатуре, но не используется: любой вызов блокируется.

## Возвращает

Нормального результата нет: NativeSubrutineException с сообщением "shutdownwindows is intentionally blocked: scripts may not shut down Windows."

## Поведение

- ExecuteLegacyManualAlias сразу бросает исключение. Ни выключения, ни перезагрузки, ни запуска внешнего процесса не выполняется.
- Все три примера намеренно показывают запрещённые вызовы и при запуске завершаются ошибкой. Их нельзя использовать как условие успешного выключения.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Всегда отклоняет попытку выключения Windows из скрипта.

```csharp
UO.ShutdownWindows(0);
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- ExecuteLegacyManualAlias сразу бросает исключение. Ни выключения, ни перезагрузки, ни запуска внешнего процесса не выполняется.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ShutdownWindows(1);
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Все три примера намеренно показывают запрещённые вызовы и при запуске завершаются ошибкой. Их нельзя использовать как условие успешного выключения.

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
        UO.Print("The next command is expected to fail");
        UO.ShutdownWindows(0);
        return null;
    }
}
```
