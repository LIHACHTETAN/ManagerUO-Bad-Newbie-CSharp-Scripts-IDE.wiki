[Українська](API-UO-IgnoreReset) · [Русский](RU-API-UO-IgnoreReset) · [English](EN-API-UO-IgnoreReset) · [Deutsch](DE-API-UO-IgnoreReset) · [Français](FR-API-UO-IgnoreReset) · [Italiano](IT-API-UO-IgnoreReset) · [Español](ES-API-UO-IgnoreReset) · [繁體中文](ZH-TW-API-UO-IgnoreReset) · [日本語](JA-API-UO-IgnoreReset) · [한국어](KO-API-UO-IgnoreReset)

# UO.IgnoreReset

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.IgnoreReset();
```

Очищає звичайний список ігнорованих serial.

## Параметри

Параметрів немає.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Bridge.IgnoreReset викликає State.IgnoredSerials.Clear. Видаляє всі serial з цього фільтра, включаючи додані іншим пошуком у загальній bridge-сесії.
- Не очищає іменовані AddIgnoreList, не видаляє об'єкти та не скидає результати FindType.
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Очищає звичайний список ігнорованих serial.

```csharp
UO.IgnoreReset();
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Bridge.IgnoreReset викликає State.IgnoredSerials.Clear. Видаляє всі serial з цього фільтра, включаючи додані іншим пошуком у загальній bridge-сесії.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.GetIgnoreList());
    UO.IgnoreReset();
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Не очищає іменовані AddIgnoreList, не видаляє об'єкти та не скидає результати FindType.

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
        UO.Ignore("lasttarget");
        UO.IgnoreReset();
        UO.Print(UO.GetIgnoreList());
        return null;
    }
}
```
