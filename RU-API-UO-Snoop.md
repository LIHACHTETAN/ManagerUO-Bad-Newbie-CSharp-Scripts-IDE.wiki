[Українська](API-UO-Snoop) · [Русский](RU-API-UO-Snoop) · [English](EN-API-UO-Snoop) · [Deutsch](DE-API-UO-Snoop) · [Français](FR-API-UO-Snoop) · [Italiano](IT-API-UO-Snoop) · [Español](ES-API-UO-Snoop) · [繁體中文](ZH-TW-API-UO-Snoop) · [日本語](JA-API-UO-Snoop) · [한국어](KO-API-UO-Snoop)

# UO.Snoop

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.Snoop();
void UO.Snoop(object? arg0);
```

Использует контейнер/объект, обычно запрашивая его открытие.

## Параметры

- `container` — Необязательный serial/алиас. По умолчанию bridge.LastTarget. Команда не проверяет IsContainer или принадлежность.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteLegacyManualAlias вызывает bridge.UseObject(Arg(0,bridge.LastTarget)). Это обычный double-click запрос, а не отдельный клиентский алгоритм навыка Snooping.
- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Использует контейнер/объект, обычно запрашивая его открытие.

```csharp
UO.Snoop();
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- ExecuteLegacyManualAlias вызывает bridge.UseObject(Arg(0,bridge.LastTarget)). Это обычный double-click запрос, а не отдельный клиентский алгоритм навыка Snooping.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsContainer("lasttarget")))
    {
        UO.Snoop("lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.Snoop(id);
            UO.Wait(500);
            UO.Print(UO.GetContent(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
