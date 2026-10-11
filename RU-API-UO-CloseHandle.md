[Українська](API-UO-CloseHandle) · [Русский](RU-API-UO-CloseHandle) · [English](EN-API-UO-CloseHandle) · [Deutsch](DE-API-UO-CloseHandle) · [Français](FR-API-UO-CloseHandle) · [Italiano](IT-API-UO-CloseHandle) · [Español](ES-API-UO-CloseHandle) · [繁體中文](ZH-TW-API-UO-CloseHandle) · [日本語](JA-API-UO-CloseHandle) · [한국어](KO-API-UO-CloseHandle)

# UO.CloseHandle

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.CloseHandle();
```

Запрашивает выход текущего приложения клиента через Client.Game.Exit.

## Параметры

Параметров нет.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- CloseUO направляется в тот же bridge.CloseHandle. Exit выполняется на игровом потоке; если Client.Game отсутствует, действие отсутствует. Команда не является закрытием отдельного gump.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Завершить клиент — прямой скрипт

**Параметры и ход выполнения:**

- Вызов запрашивает завершение приложения клиента.

```csharp
UO.CloseHandle();
```

### 2. Явное условие завершения — функция сценария

**Параметры и ход выполнения:**

- Пример показывает управляемое условие; значение 0 сохраняет клиент открытым.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var finishClient = 0;
    if (Truth(finishClient))
    {
        UO.CloseHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Процедура завершения — класс сценария

**Параметры и ход выполнения:**

- Полностью объявленный helper допускает явное включение выхода.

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
        FinishClient(0);
        return null;
    }

    void FinishClient(dynamic enabled)
    {
        if (Truth(enabled))
        {
            UO.CloseHandle();
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
