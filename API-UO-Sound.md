[Українська](API-UO-Sound) · [Русский](RU-API-UO-Sound) · [English](EN-API-UO-Sound) · [Deutsch](DE-API-UO-Sound) · [Français](FR-API-UO-Sound) · [Italiano](IT-API-UO-Sound) · [Español](ES-API-UO-Sound) · [繁體中文](ZH-TW-API-UO-Sound) · [日本語](JA-API-UO-Sound) · [한국어](KO-API-UO-Sound)

# UO.Sound

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.Sound(object? arg0);
```

Відтворює звук по ID із ресурсів клієнта.

## Параметри

- `soundId` — int ID звуку ресурсів UO; не шлях до WAV та не duration.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- ExecuteLegacyManualAlias викликає bridge.PlaySound, де RequireGameView("PlaySound").Audio.PlaySound(sound) виконується на ігровому потоці.
- Потрібне відчинене графічне вікно з audio. Помилка відсутності GUI може перервати виклик; результат відтворення ця void-команда не повертає. Для локального файлу використовуйте PlayWav.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Відтворює звук по ID із ресурсів клієнта.

```csharp
UO.Sound(0x0040);
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteLegacyManualAlias викликає bridge.PlaySound, де RequireGameView("PlaySound").Audio.PlaySound(sound) виконується на ігровому потоці.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var soundId = 0x0040;
    UO.Sound(soundId);
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Потрібне відчинене графічне вікно з audio. Помилка відсутності GUI може перервати виклик; результат відтворення ця Unit-команда не повертає. Для локального файлу використовуйте PlayWav.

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
