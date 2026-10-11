[Українська](API-UO-AddGate) · [Русский](RU-API-UO-AddGate) · [English](EN-API-UO-AddGate) · [Deutsch](DE-API-UO-AddGate) · [Français](FR-API-UO-AddGate) · [Italiano](IT-API-UO-AddGate) · [Español](ES-API-UO-AddGate) · [繁體中文](ZH-TW-API-UO-AddGate) · [日本語](JA-API-UO-AddGate) · [한국어](KO-API-UO-AddGate)

# UO.AddGate

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.AddGate(object? arg0);
```

## Параметри

- `bookSerial` — значення-ідентифікатор, яке сумісний скрипт зберігає як запис legacy-списку. У поточному runtime значення серіалізується в рядок; команда не перевіряє наявність об'єкта у світі.

## Повернене значення

`void`. Команда не підтверджує наявність книги або створення ігрового порталу.

## Поведінка

- Значення додається до списку `AddGate` поточного стану runtime. У ClassicUO цей compatibility-list не викликає ігрову дію і немає документованого публічного getter для читання.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Зберегти ідентифікатор як legacy-дані, не відкриваючи ворота. - Прямий скрипт

**Параметри та порядок виконання:**

- Збережіть ідентифікатор як застарілі дані, не відкриваючи ворота.

```csharp
UO.AddGate("0x40012345");
```

### 2. Використовувати значення з рядка передане сумісному скрипту. - Функція сценарію

**Параметри та порядок виконання:**

- Використовувати значення з рядка передане сумісному скрипту.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bookSerial = "0x40012345";
    UO.AddGate(bookSerial);
    return null;
}
```

### 3. Записати значення в runtime-список AddGate. - Клас сценарію

**Параметри та порядок виконання:**

- Записати значення в runtime-список AddGate.
- Виклик зберігає compatibility-дані; він не використовує книгу у світі.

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
        RememberGateBook("0x40012345");
        return null;
    }

    void RememberGateBook(dynamic bookSerial)
    {
        UO.AddGate(bookSerial);
    }
}
```
