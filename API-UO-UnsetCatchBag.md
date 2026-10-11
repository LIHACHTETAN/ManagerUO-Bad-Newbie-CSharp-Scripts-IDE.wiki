[Українська](API-UO-UnsetCatchBag) · [Русский](RU-API-UO-UnsetCatchBag) · [English](EN-API-UO-UnsetCatchBag) · [Deutsch](DE-API-UO-UnsetCatchBag) · [Français](FR-API-UO-UnsetCatchBag) · [Italiano](IT-API-UO-UnsetCatchBag) · [Español](ES-API-UO-UnsetCatchBag) · [繁體中文](ZH-TW-API-UO-UnsetCatchBag) · [日本語](JA-API-UO-UnsetCatchBag) · [한국어](KO-API-UO-UnsetCatchBag)

# UO.UnsetCatchBag

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.UnsetCatchBag();
```

Очищує контейнер для прийому Grab.

## Параметри

Параметрів немає.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- ExecuteLegacyManualAlias викликає UnsetReceivingContainer; bridge надає ReceivingContainer=0. Наступний Grab використовує рюкзак. Це не видалення сумки.
- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Очищує контейнер для прийому Grab.

```csharp
UO.UnsetCatchBag();
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteLegacyManualAlias викликає UnsetReceivingContainer; bridge надає ReceivingContainer=0. Наступний Grab використовує рюкзак. Це не видалення сумки.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetCatchBag("backpack");
    UO.UnsetCatchBag();
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.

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
        UO.UnsetCatchBag();
        UO.Print(UO.Backpack());
        return null;
    }
}
```
