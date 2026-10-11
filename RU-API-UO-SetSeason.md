[Українська](API-UO-SetSeason) · [Русский](RU-API-UO-SetSeason) · [English](EN-API-UO-SetSeason) · [Deutsch](DE-API-UO-SetSeason) · [Français](FR-API-UO-SetSeason) · [Italiano](IT-API-UO-SetSeason) · [Español](ES-API-UO-SetSeason) · [繁體中文](ZH-TW-API-UO-SetSeason) · [日本語](JA-API-UO-SetSeason) · [한국어](KO-API-UO-SetSeason)

# UO.SetSeason

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.SetSeason(object? arg0);
```

Локально меняет отображаемый сезон.

## Параметры

- `season` — int: 0..4; значения ниже 0/выше 4 ограничиваются ближайшей границей. Номер соответствует enum Season клиента.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Bridge.SetSeason вызывает _world.ChangeSeason((Season)clamp(season,0,4), -1). Это отображение мира клиента, а не запрос смены серверного времени года.
- Данные сервера могут позднее изменить сезон снова. Команда не изменяет карту, погоду сервера или календарную дату.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Локально меняет отображаемый сезон.

```csharp
UO.SetSeason(0);
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Bridge.SetSeason вызывает _world.ChangeSeason((Season)clamp(season,0,4), -1). Это отображение мира клиента, а не запрос смены серверного времени года.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSeason(4);
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Данные сервера могут позднее изменить сезон снова. Команда не изменяет карту, погоду сервера или календарную дату.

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
        UO.SetSeason(99);
        UO.Print("Season clamped to 4");
        return null;
    }
}
```
