[Українська](API-UO-Light) · [Русский](RU-API-UO-Light) · [English](EN-API-UO-Light) · [Deutsch](DE-API-UO-Light) · [Français](FR-API-UO-Light) · [Italiano](IT-API-UO-Light) · [Español](ES-API-UO-Light) · [繁體中文](ZH-TW-API-UO-Light) · [日本語](JA-API-UO-Light) · [한국어](KO-API-UO-Light)

# UO.Light

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.Light();
void UO.Light(object? arg0);
```

Локально задаёт общую освещённость клиента.

## Параметры

- `value` — Необязательное целое: 0..30, ограничивается до этого диапазона. Форма без аргументов использует 0; это запись, не чтение.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteLegacyManualAlias передаёт Arg(0), где отсутствующий аргумент равен 0. SetLight присваивает Light.Overall и Light.RealOverall ограниченное значение byte.
- Не меняет освещённость у других игроков и не запрашивает её у сервера. Следующий серверный пакет освещения может заменить значение.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Локально задаёт общую освещённость клиента.

```csharp
UO.Light();
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- ExecuteLegacyManualAlias передаёт Arg(0), где отсутствующий аргумент равен 0. SetLight присваивает Light.Overall и Light.RealOverall ограниченное значение byte.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Light(15);
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Не меняет освещённость у других игроков и не запрашивает её у сервера. Следующий серверный пакет освещения может заменить значение.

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
        UO.Light(99);
        UO.Print("Light clamped to 30");
        return null;
    }
}
```
