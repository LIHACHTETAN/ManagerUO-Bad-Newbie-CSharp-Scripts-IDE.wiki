[Українська](API-UO-SetReceivingContainer) · [Русский](RU-API-UO-SetReceivingContainer) · [English](EN-API-UO-SetReceivingContainer) · [Deutsch](DE-API-UO-SetReceivingContainer) · [Français](FR-API-UO-SetReceivingContainer) · [Italiano](IT-API-UO-SetReceivingContainer) · [Español](ES-API-UO-SetReceivingContainer) · [繁體中文](ZH-TW-API-UO-SetReceivingContainer) · [日本語](JA-API-UO-SetReceivingContainer) · [한국어](KO-API-UO-SetReceivingContainer)

# UO.SetReceivingContainer

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.SetReceivingContainer();
void UO.SetReceivingContainer(object? arg0);
```

Задає контейнер для майбутнього Grab.

## Параметри

- `id` - Необов'язковий serial/аліас. "my"/"backpack" - поточний рюкзак. Позитивний ID зберігається без перевірки існування; 0/негативний/немає аргументу очищує налаштування.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Рядок дозволяється GetObject, крім спеціальних my/backpack. Bridge.SetReceivingContainer присвоює State.ReceivingContainer. Перенесення предмета цим викликом не виконується.
- Після чищення Grab без явного призначення використовує рюкзак. Позитивний ID сам не підтверджує, що контейнер завантажений або доступний серверу.
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Задає контейнер для майбутнього Grab.

```csharp
UO.SetReceivingContainer("backpack");
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Рядок дозволяється GetObject, крім спеціальних my/backpack. Bridge.SetReceivingContainer присвоює State.ReceivingContainer. Перенесення предмета цим викликом не виконується.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetReceivingContainer();
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Після чищення Grab без явного призначення використовує рюкзак. Позитивний ID сам не підтверджує, що контейнер завантажений або доступний серверу.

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
        var bag = UO.GetSerial("lastcontainer");
        if (Truth(UO.IsContainer(bag)))
        {
            UO.SetReceivingContainer(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
