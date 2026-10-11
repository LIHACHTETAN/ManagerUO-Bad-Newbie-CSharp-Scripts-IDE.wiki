[Українська](API-UO-SetSilentMode) · [Русский](RU-API-UO-SetSilentMode) · [English](EN-API-UO-SetSilentMode) · [Deutsch](DE-API-UO-SetSilentMode) · [Français](FR-API-UO-SetSilentMode) · [Italiano](IT-API-UO-SetSilentMode) · [Español](ES-API-UO-SetSilentMode) · [繁體中文](ZH-TW-API-UO-SetSilentMode) · [日本語](JA-API-UO-SetSilentMode) · [한국어](KO-API-UO-SetSilentMode)

# UO.SetSilentMode

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.SetSilentMode(object? arg0);
```

Змінює локальний прапор SilentMode runtime.

## Параметри

- `Value` — 0 вимикає; будь-яке ненульове ціле включає.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Зберігає SilentMode як 0/1. GumpLinesResult читає прапор: при 0 непусті результати GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription додатково друкуються у текстове вікно та відкривають його; при 1 цей додатковий показ пригнічується. Повертається масив не змінюється. Інші Print, звуки та повідомлення сервера не придушуються.
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Зберігає SilentMode як 0/1. GumpLinesResult читає прапор: при 0 непусті результати GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription додатково друкуються у текстове вікно та відкривають його; при 1 цей додатковий показ пригнічується. Повертається масив не змінюється. Інші Print, звуки та повідомлення сервера не придушуються.

```csharp
UO.SetSilentMode(1);
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Зберігає SilentMode як 0/1. GumpLinesResult читає прапор: при 0 непусті результати GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription додатково друкуються у текстове вікно та відкривають його; при 1 цей додатковий показ пригнічується. Повертається масив не змінюється. Інші Print, звуки та повідомлення сервера не придушуються.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSilentMode(0);
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Зберігає SilentMode як 0/1. GumpLinesResult читає прапор: при 0 непусті результати GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription додатково друкуються у текстове вікно та відкривають його; при 1 цей додатковий показ пригнічується. Повертається масив не змінюється. Інші Print, звуки та повідомлення сервера не придушуються.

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
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetSilentMode(value);
    }
}
```
