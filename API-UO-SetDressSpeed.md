[Українська](API-UO-SetDressSpeed) · [Русский](RU-API-UO-SetDressSpeed) · [English](EN-API-UO-SetDressSpeed) · [Deutsch](DE-API-UO-SetDressSpeed) · [Français](FR-API-UO-SetDressSpeed) · [Italiano](IT-API-UO-SetDressSpeed) · [Español](ES-API-UO-SetDressSpeed) · [繁體中文](ZH-TW-API-UO-SetDressSpeed) · [日本語](JA-API-UO-SetDressSpeed) · [한국어](KO-API-UO-SetDressSpeed)

# UO.SetDressSpeed

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.SetDressSpeed(object? arg0);
```

Задає паузу між запитами перевдягання.

## Параметри

- `delayms` - int, мілісекунди. Значення обмежується до 10..10000 включно.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- SetDressSpeed зберігає state.DressSpeed = max (10, min(10000, delayms)). Цим користуються операції збережених комплектів; швидкість дозволених сервером дій не змінюється.
- Значення менше 10 стає 10, більше 10000 — 10000. Команда не вдягає та не знімає предмети.
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Задає паузу між запитами перевдягання.

```csharp
UO.SetDressSpeed(250);
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- SetDressSpeed зберігає state.DressSpeed = max (10, min(10000, delayms)). Цим користуються операції збережених комплектів; швидкість дозволених сервером дій не змінюється.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetDressSpeed(0);
    UO.Print(UO.DressSpeed());
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Значення менше 10 стає 10, більше 10000 — 10000. Команда не вдягає та не знімає предмети.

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
        UO.SetDressSpeed(20000);
        UO.Print(UO.DressSpeed());
        return null;
    }
}
```
