[Українська](API-UO-FilterWeather) · [Русский](RU-API-UO-FilterWeather) · [English](EN-API-UO-FilterWeather) · [Deutsch](DE-API-UO-FilterWeather) · [Français](FR-API-UO-FilterWeather) · [Italiano](IT-API-UO-FilterWeather) · [Español](ES-API-UO-FilterWeather) · [繁體中文](ZH-TW-API-UO-FilterWeather) · [日本語](JA-API-UO-FilterWeather) · [한국어](KO-API-UO-FilterWeather)

# UO.FilterWeather

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.FilterWeather();
void UO.FilterWeather(object? arg0);
```

Включает или выключает клиентский фильтр погоды.

## Параметры

- `enabled` — Необязательное значение: без аргумента фильтр включается; 0 выключает, ненулевое int включает.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- Записывает нормализованный флаг в runtime state и передаёт его менеджеру. Фильтр влияет на обработку клиентом; серверные события и остальные настройки журнала остаются отдельными.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Включить без аргумента — прямой скрипт

**Параметры и ход выполнения:**

- Нулевое число аргументов означает включение, а не чтение.

```csharp
UO.FilterWeather();
```

### 2. Выключить — функция сценария

**Параметры и ход выполнения:**

- Явный 0 выключает клиентский фильтр.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.FilterWeather(0);
    return null;
}
```

### 3. Включить и затем выключить — класс сценария

**Параметры и ход выполнения:**

- Фильтр включается и явно возвращается в выключенное состояние.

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
        UO.FilterWeather(1);
        UO.FilterWeather(0);
        return null;
    }
}
```
