[Українська](API-UO-Sound) · [Русский](RU-API-UO-Sound) · [English](EN-API-UO-Sound) · [Deutsch](DE-API-UO-Sound) · [Français](FR-API-UO-Sound) · [Italiano](IT-API-UO-Sound) · [Español](ES-API-UO-Sound) · [繁體中文](ZH-TW-API-UO-Sound) · [日本語](JA-API-UO-Sound) · [한국어](KO-API-UO-Sound)

# UO.Sound

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.Sound(object? arg0);
```

Воспроизводит звук по ID из ресурсов клиента.

## Параметры

- `soundId` — int ID звука ресурсов UO; не путь к WAV и не duration.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteLegacyManualAlias вызывает bridge.PlaySound, где RequireGameView("PlaySound").Audio.PlaySound(sound) выполняется на игровом потоке.
- Требуется открытое графическое окно с audio. Ошибка отсутствия GUI может прервать вызов; результат воспроизведения эта void-команда не возвращает. Для локального файла используйте PlayWav.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Воспроизводит звук по ID из ресурсов клиента.

```csharp
UO.Sound(0x0040);
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- ExecuteLegacyManualAlias вызывает bridge.PlaySound, где RequireGameView("PlaySound").Audio.PlaySound(sound) выполняется на игровом потоке.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var soundId = 0x0040;
    UO.Sound(soundId);
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Требуется открытое графическое окно с audio. Ошибка отсутствия GUI может прервать вызов; результат воспроизведения эта Unit-команда не возвращает. Для локального файла используйте PlayWav.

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
        UO.Sound(0x0040);
        UO.Wait(250);
        UO.Print("Sound request made");
        return null;
    }
}
```
